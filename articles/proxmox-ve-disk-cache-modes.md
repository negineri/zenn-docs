---
title: "Proxmox VEのVMディスクキャッシュは同じwritebackでも別物だった"
emoji: "💾"
type: "tech"
topics: ["proxmox", "ceph", "qemu", "kvm", "performance"]
published: true
---

この記事は [Proxmox Advent Calendar 2026](https://qiita.com/advent-calendar/2026/proxmox) 3 日目の記事です。

Proxmox VE の VM ディスクでキャッシュモードを `writeback` に変えると、何が起きるでしょうか。
手元の 3 ノードクラスタ（Proxmox VE 9.2 / Ceph 20.2）で Ceph RBD とローカルの SATA SSD の両方を測ったところ、同じ `writeback` なのに振る舞いがまったく違いました。

Ceph RBD では 4 KiB ランダム書き込みの速度が約 14 倍に伸び、qemu を `kill -9` で 10 回強制終了しても fsync 済みのデータは 1 件も失われませんでした。
一方、Proxmox VE 既定の `local-lvm`（ホストの起動ディスクと同じ SATA SSD）で `writeback` を測ったときは事態が一変しました。ホストのメモリに未書き出しデータが溜まり続け、HA の watchdog が切れて**ノードごと再起動（fencing）された**のです。

結論から言うと、推奨はストレージで分かれます。

- **ローカル SSD**：既定の `none` を使う（`writeback` のツケはホスト全体に及ぶ）
- **Ceph RBD**：単一 VM 専用でアプリが fsync する前提なら `writeback` が有力（既定の `none` より効く場面が大きい）

なぜ同じ設定でここまで明暗が分かれるのか、QEMU の実装と実測からたどります。

## 同じ `writeback` でも、キャッシュの置き場所が違う

一番の違いは、書き込みを一時的に受けるキャッシュの場所と上限です。

- **ローカル SSD**：QEMU がホストのページキャッシュを使う。ホスト全体でメモリを共有し、読み返しにも使われる。
- **Ceph RBD**：ホストのページキャッシュは使わない。代わりに QEMU プロセス内の Ceph クライアントライブラリ（librbd）が、RBD イメージごとにキャッシュを持つ（未書き出し量のしきい値は既定で 24 MiB）。

QEMU の 5 つのキャッシュモードは、次の 3 フラグの組み合わせです（VM 起動時の qemu コマンドラインでも、この組み合わせになることを確認しました）。

| `cache=` | `cache.direct` | `cache.no-flush` | `write-cache` | 特徴 |
| --- | --- | --- | --- | --- |
| `none` | on | off | on | ホスト／librbd のキャッシュを通さず書く |
| `writeback` | off | off | on | キャッシュで書き込みを受け、flush で永続化を待つ |
| `writethrough` | off | off | off | キャッシュを有効にしつつ、書き込みごとに永続化を待つ |
| `directsync` | on | off | off | キャッシュを通さず、書き込みごとに永続化を待つ |
| `unsafe` | off | on | on | キャッシュで書き込みを受け、ゲストからの flush を無視する |

- `cache.direct`：ホストのページキャッシュを通さない（`O_DIRECT`）
- `cache.no-flush`：ゲストからの flush を無視する
- `write-cache`：ゲストに「揮発性の書き込みキャッシュがある」と見せる。off のときはゲストが flush を送らず、QEMU が書き込みごとに永続化を保証する

### RBD では QEMU が `rbd_cache` を上書きし、`writethrough` も実際に Ceph まで届く

RBD を使うとき、QEMU の rbd ドライバは `cache.direct` に応じて librbd のキャッシュを切り替えます。

```c
/* block/rbd.c (要約) */
rados_conf_set(cluster, "rbd_cache", (flags & BDRV_O_NOCACHE) ? "false" : "true");
```

`ceph.conf` に `rbd_cache` を書いても QEMU が上書きします。
Ceph Octopus 以降で導入された `rbd_cache_policy` の既定値は `writearound` であり、書き込みはキャッシュに置いてすぐ返す一方、読み取りはキャッシュから返しません（[Ceph のキャッシュ設定](https://docs.ceph.com/en/tentacle/rbd/rbd-config-ref/#cache-settings)）。
起動直後は最初の flush まで書き込みごとに Ceph へ書く `rbd_cache_writethrough_until_flush` も既定で有効です。ただ、現行のゲスト OS は起動直後に flush を送るため、通常運用には影響しません。

ここで、2021 年の先行記事「[OpenStackでCephを使う場合のディスクキャッシュ設定について](https://zenn.dev/tj/articles/0002-cache-settings-in-kvm-ceph)」（QEMU 4.2 / Ceph Nautilus）との食い違いにぶつかりました。同記事は 2 点を指摘しています。

1. QEMU のキャッシュモードが `ceph.conf` の `rbd_cache` を上書きする
2. QEMU の `write-cache` は librbd に渡らないので、RBD では `writeback` と `writethrough` の区別に本質的な意味はない

1 つ目は QEMU 11.1 でもそのままです。ところが 2 つ目は実測と合いませんでした。RBD の `writethrough` は `writeback` よりはるかに遅く、`directsync` とほぼ同じ速度しか出ないのです。

ソースを追うと理由が分かりました。確かに `write-cache` 自体は librbd に渡りません。しかし `write-cache` が off のとき、QEMU のブロック層は書き込みのたびに FUA（Force Unit Access）を付けます。rbd ドライバは FUA に対応していないため、QEMU（`block/io.c`）は「書き込みの直後に flush する」ことで FUA を代替します。flush は librbd のキャッシュを吐き出すため、`writethrough` は実際に書き込みごとに Ceph まで届いてから返っていたのです。

## Ceph RBD とローカル SSD で測り比べる

実測に使った環境は次の通りです。

| 項目 | 内容 |
| --- | --- |
| ハイパーバイザ | Proxmox VE 9.2（QEMU 11.1）、3 ノード、メモリ 251 GB |
| Ceph | 20.2（Tentacle）。OSD は SATA SSD 各ノード 4 本、EC（2+1）の RBD |
| ネットワーク | ノードごとに 10GbE × 2 本、BGP ECMP |
| ローカル SSD | SATA SSD（Micron 1100 2TB）をホストから丸ごと VM にパススルー |
| ゲスト | Ubuntu 26.04、8 コア、メモリ 4 GiB |
| VM ディスク | `virtio-scsi-single`、`aio=io_uring`、`iothread=1`（RBD は librbd 経由） |

ゲストからデータ用ディスクに `fio --direct=1` で直接アクセスし、モードを変えるたびに qemu を再起動しました。未使用領域の高速読み取りを避けるため、計測前にディスク全体をランダムデータで埋めています。全試行の生データとスクリプトは [計測データの一覧](https://github.com/negineri/zenn-docs/tree/main/data/proxmox-ve-disk-cache-modes#fio-の結果) に置きました。

### Ceph RBD：4K 書き込みは約 14 倍、毎回 fsync と読み返しは動かない

RBD の代表的な 4 パターン（4 KiB ランダム書き込み QD=1、同条件で毎回 fsync、1 MiB 連続書き込み QD=16、16 MiB 範囲の 4 KiB ランダム読み返し）の結果です。

| 設定 | 4K 書込 (IOPS) | 4K 毎回 fsync (IOPS) | 1M 連続 QD16 (MB/s) | 16M 読み返し (IOPS) |
| --- | ---: | ---: | ---: | ---: |
| `none` | 582 | 548 | 758 | 2,496 |
| `writeback` | 7,973 | 574 | 1,408 | 2,503 |
| `writethrough` | 590 | 581 | 478 | 2,529 |
| `directsync` | 557 | 571 | 503 | 2,515 |
| `unsafe` | 7,926 | 5,837 | 1,410 | 2,428 |

数字を見ると、先ほどの仕組みがそのまま表れています。

4K 書込（QD=1）は `none` から `writeback` で約 14 倍になりました。`none` は 1 件書くたびにネットワーク越しの Ceph（約 1.7 ms）を待ちますが、`writeback` は librbd が即座に完了を返します。なお 1M 連続書き込みでは、1 件ずつ（QD=1：169 → 1,091 MB/s、約 6.5 倍）より 16 件並行（758 → 1,408 MB/s、約 1.9 倍）の方が伸び幅は縮みます。並行すると `none` でも先の書き込みを待たずに次を出せるためです。

毎回 fsync すると `none`（548 IOPS）も `writeback`（574 IOPS）も横並びになります。どちらも Ceph への永続化を待つためで、`unsafe` だけが 5,837 IOPS なのは flush を無視しているからです。

`writethrough` は 4K 書込（590 vs 557 IOPS）も 1M 連続 QD16（478 vs 503 MB/s）も `directsync` に張り付き、`writeback`（1,408 MB/s）とは別物です。`block/io.c` の FUA→flush 代替が効いている証拠です。また、16M の読み返しは 5 モードすべて約 2,400〜2,500 IOPS で動きません。`rbd_cache_policy = writearound` のため、同じ範囲を 20 回読み返してもキャッシュからは返らないのです。

### ローカル SATA SSD：見かけの 3,600 MB/s に騙されない

同じ負荷をローカルの SATA SSD にかけた結果です。

| 設定 | 4K 書込 (IOPS) | 4K 毎回 fsync (IOPS) | 1M 連続 QD16 (MB/s) | 16M 読み返し (IOPS) |
| --- | ---: | ---: | ---: | ---: |
| `none` | 15,468 | 1,157 | 517 | 4,960 |
| `writeback` | 21,761 | 1,122 | 3,600 | 29,735 |
| `writethrough` | 1,187 | 1,153 | 460 | 31,581 |
| `directsync` | 1,226 | 1,196 | 489 | 4,964 |
| `unsafe` | 22,386 | 12,331 | 3,550 | 27,225 |

ローカル SSD の `none` はもともと手元の SSD（約 0.06 ms）を待つだけなので、4K 書込を `writeback` にしても約 1.4 倍（15,468 → 21,761 IOPS）にしかなりません。

一方で、1M 連続書き込みは **3,600 MB/s**、読み返しは **約 6 倍**（4,960 → 29,735 IOPS）と派手な数字が出ます。ただし読み返しは `--direct=1` でゲストのページキャッシュを迂回した計測であり、通常のファイル読み込みならゲスト自身がキャッシュするため、ホスト側でもキャッシュするとメモリを二重に消費します。

そして 3,600 MB/s という数字も、この SATA SSD の物理的な書き込み速度（約 500 MB/s）を大きく超えています。ゲストに「書き終わった」と返ったデータはどこにあるのでしょうか。

## ローカル SSD の `writeback` が残す 12 GiB のツケと、ノード再起動

正体を確かめるため、`writeback` で 12 GiB を一気に書き込み、ホストの `/proc/meminfo` の `Dirty`（未書き出しメモリ量）と qemu の RSS を 1 秒ごとに記録しました。

ゲスト側は約 3.5 GB/s で書き込みを終えましたが、その直後、**ホストの `Dirty` は約 12 GiB まで跳ね上がりました**。一方で qemu の RSS は約 1 GB のまま動きません。ゲストに割り当てたメモリではなく、ホストのページキャッシュに 12 GiB の未書き出しデータを押し付けていたのです。

そこから `Dirty` は SATA SSD の実力通り毎秒約 0.5 GB ずつしか減らず、元の水準に戻るまで約 25 秒かかりました。この吐き出しの最中に毎回 fsync する負荷を 30 秒流すと **175 IOPS** まで落ち込みます。90 秒待って落ち着いた後に同じ負荷をかけると **1,127 IOPS** でした。

ゲストが一瞬で大量に書けたように見えても、裏では SSD の待ち行列が約 25 秒間ふさがります。さらに未書き出し量がホストの `vm.dirty_ratio` に達すると、カーネルは書き込み元プロセスを止めて書き出しを担わせます（[Linux カーネルの説明](https://docs.kernel.org/admin-guide/sysctl/vm.html#dirty-ratio)）。この上限はホスト全体で共有されるため、同じディスクの別 VM だけでなく、ホスト自身のプロセスも巻き込まれます。またホストの電源が落ちれば、ページキャッシュ上の未書き出しデータは失われます。

なお、NFS をホストにマウントして仮想ディスクを置く場合も、ホストのファイルシステム経由で読み書きするため、`writeback` ではホストのページキャッシュを使うことになります。NFS での実測はしていませんが、ホストの `Dirty` が積み上がる点はローカル SSD と同様の問題が起きる可能性があります。

### 既定の `local-lvm` で測ったらホストが再起動した

この問題が一番深刻になるのが、ホストの起動ディスクと同じ SSD を使うときです。そして Proxmox VE の既定ストレージ `local-lvm` はまさに起動ディスクの上にあります。

実は最初、この `local-lvm`（安価な SATA SSD）で各モードの計測を順に流したところ、1 台の VM でベンチマークを回しただけでクラスタのノードごと巻き込まれ、強制再起動に至りました。`none` と `writeback` の回の記録を抜き出すと次の通りです。

| 時刻 | モード | 起きたこと |
| --- | --- | --- |
| 20:02〜 | `none` | 異常なし |
| 20:26〜20:37 | `writeback` | 毎回 fsync する書き込みが 0 IOPS。20:35 に HA サービス（`pve-ha-lrm`）の処理が 45 秒停止 |
| 21:00〜 | `none` | 異常なし |
| 21:12〜 | `writeback` | 21:21 に HA の watchdog が切れ、ノードが再起動（fencing）された |

`none` の 2 回はいずれも問題なく完走したのに対し、`writeback` では 1 回目で HA サービスが 45 秒止まり、2 回目でとうとう watchdog タイムアウトによる fencing に至りました。別 SSD で観測した `Dirty` の積み上がりから見ると、起動ディスクへの大量の書き出しとホスト側の I/O が競合し、HA の処理まで滞った可能性が高いと考えています。

同じ症状を疑うときは、VM ディスクとホストのルートが同じ物理ディスクに載っていないかを確認し、`Dirty` の推移と HA ログの時刻を突き合わせると切り分けられます。なお `none` でも物理帯域自体は共有するため、I/O の多い VM はそもそも起動ディスクから分けるのが無難です。

### それでもローカルで `writeback` を使うなら

一時ファイルを大量に書く用途などでローカルの `writeback` を使いたい場合は、ホストを巻き込まないガードを併用します。

- ホストの起動ディスクとは別の物理ディスクに置く
- ホストの `vm.dirty_bytes` / `vm.dirty_background_bytes` を小さくし、溜め込みを防ぐ（ホスト全体に効く）
- ホストの `Dirty` を監視する
- Proxmox VE のディスク設定で帯域や IOPS の上限（`mbps_wr`、`iops_wr` など）をかける

## RBD の `writeback` で qemu を `kill -9` してもデータは残るか

RBD の `writeback` は速いうえ、未書き出し量のしきい値がイメージごとに 24 MiB へ抑えられているため、ローカル SSD のようにホスト全体を巻き込みません（ネットワークと Ceph の帯域は他 VM と共有します）。

では、キャッシュを握っている qemu プロセスが突然死んだらどうなるでしょうか。ゲストが fsync で「保存できた」と判断したデータが、qemu の強制終了後にも残るかを RBD 上の ext4 で試しました。

ゲスト内で次の 2 つを同時に走らせ、20〜60 秒後にホストから qemu を `kill -9` で落とします（ホストと Ceph は稼働継続）。

- 4 KiB ほどのレコードに連番とチェックサムを付けてファイルへ追記し、1 件ごとに fsync する。fsync が返るたびに、その連番を SSH で外部マシンへ送って記録する
- 別ファイルに 50 MB/s でランダム書き込みを流し続け、librbd のキャッシュに未書き出しデータが常にある状態にする

VM を再起動し、外部マシンが受け取った最後の連番までファイルにそろっているかを全 5 モード計 30 回検査しました（一部の回での再起動直後の再検査手順や、参考として試した ZFS での記録は [計測データの一覧](https://github.com/negineri/zenn-docs/tree/main/data/proxmox-ve-disk-cache-modes#qemu-強制終了の試験) にまとめています）。

| `cache=` | 試行回数 | fsync 済みレコードを失った回数 |
| --- | ---: | ---: |
| `none` | 5 | 0 |
| `writethrough` | 5 | 0 |
| `writeback` | 10 | 0 |
| `directsync` | 5 | 0 |
| `unsafe` | 5 | 2 |

`writeback` は 10 回すべて、fsync が返ったレコードを 1 件も失いませんでした。

一方、`unsafe` は 5 回中 2 回で末尾の 1〜2 件が消えました。しかも厄介なことに、**レコードを失った 2 回とも `e2fsck` は異常なしで通りました**。ファイルシステムが壊れて起動できなくなるのではなく、アプリが保存済みとみなした最新データだけが痕跡なく消えます。`unsafe` はデータを失ってもよい一時的な VM に用途を限るべきです。

## RBD で `writeback` を選んでよい条件

以上の結果から、ローカル SSD は既定の `none` のまま、Ceph RBD は次の 3 条件がそろう VM なら `writeback` に変える価値があります。

1. その RBD イメージを使う VM が 1 台だけであること。複数 VM で共有すると、各 VM の librbd キャッシュが互いの書き込みを把握できない。
2. アプリケーションが永続化したい時点で fsync を呼ぶこと。たとえば PostgreSQL の `fsync` を無効にしていると、コミット済みでもキャッシュ上に残ったデータを障害で失い得る。
3. まとめて書いてから永続化する負荷があること。1 件ごとに fsync を待つ処理や読み取り中心の負荷では、`none` から変えてもほぼ速くならない。

Proxmox VE で設定を変えるには、対象 VM をシャットダウンした状態でディスクのキャッシュを「Write back」へ変更して起動します。すぐ隣にある「Write back (unsafe)」は flush を無視するため選ばないよう注意します。反映後はホスト側で `qm config <VMID> --current` を実行し、対象スロットの行に `cache=writeback` が付いていることを確認してください。

---
title: "Ubuntu 26.04 の cloud image で固定 IP が付かないバグと cloud-init 側の修正"
emoji: "💿"
type: "tech"
topics: ["proxmox", "ubuntu", "cloudinit", "linux"]
published: true
---

<!-- cspell:ignore cloudimg cloudinit dracut downable initramfs netplan networkd resolute systemd virt witenp -->

## はじめに

筆者は、Ubuntu 26.04 の cloud image を修正して配布するサイト [cloud-images.witenp.com](https://cloud-images.witenp.com/) を自宅の Proxmox VE 環境（os1）に作りました。
しかし、対象のバグに対する修正が cloud-init の上流にマージされたため、修正入りのイメージが配布されるようになれば、この配布サイトは不要になる見込みです。
本記事では、配布サイト側の回避策ではなく、バグそのものの仕組みと上流の修正内容を記録します。
読者は、固定 IP を指定したのに DHCP のアドレスで起動する現象を見たときに、ゲスト側の設定ミスか、起動順序の問題かを切り分けられるようになります。

確認した組み合わせは次のとおりです。

- Proxmox VE 上の VM で、cloud-init の network-config に固定 IP と `set-name: eth0` が入る構成である
- Ubuntu 26.04（resolute）の cloud image で、cloud-init 26.1 および 26.2、netplan 1.2、dracut 110 の組み合わせである
- 上流の Issue は [canonical/cloud-init#6887](https://github.com/canonical/cloud-init/issues/6887) で、修正は [PR #7085](https://github.com/canonical/cloud-init/pull/7085) である

## 症状

Proxmox VE では、VM の `ipconfig0` で固定 IP を指定できます。
指定した内容は cloud-init の network-config としてゲストに渡ります。
このバグがあるイメージでは、初回起動で次の症状が出ます。

- 固定 IP ではなく、DHCP で取得したアドレスが NIC に付く
- NIC の名前が `eth0` ではなく `ens18` のままになる
- `eth0` が現れないため、ネットワークのオンライン待ちで起動に約2分かかる
- cloud-init のログに `[busy] Error renaming mac=... from ens18 to eth0` が残る

ゲスト内の netplan の設定ファイルを確認すると、固定 IP と `set-name: eth0` は正しく生成されています。
Proxmox 側の設定にも、cloud-init の設定生成にも誤りはありません。
生成された設定が、実際の NIC に適用されないことが問題です。

## バグが発生する仕組み

### initramfs が先にアドレスを取得する

Ubuntu 26.04 の cloud image の initramfs は dracut で構成されています。
initramfs 内の systemd-networkd は、実ルートへ移る前に NIC を `ens18` として上げます。
この段階で、DHCP のアドレスやリンクローカルアドレス（169.254.x.x）を取得します。
ローカルディスクから起動する VM では、initramfs がネットワークを使う必要はありません。
それでもアドレスの取得だけが先に行われます。

### cloud-init がリネーム可否を判定する

実ルートの cloud-init は、network-config から netplan の設定を生成します。
設定には MAC アドレスによる一致と、`eth0` へのリネーム（`set-name`）が含まれます。
リネームの前に cloud-init は対象の NIC を停止できるか、つまり使用中でないかを判定します。
この判定をするのが `_get_current_rename_info()` です。
判定では `ip addr show` の出力を見て、NIC に付いているアドレスを確認します。

ここに IPv4 と IPv6 で非対称な実装がありました。
IPv6 の確認では `permanent scope global` で絞り込み、恒常的に割り当てられたアドレスだけを対象にしていました。
一方で IPv4 の確認には絞り込みがなく、自動で付いたアドレスも対象になっていました。

### 自動で付いたアドレスが「使用中」と判定される

initramfs が取得した DHCP のアドレスは `dynamic` なアドレスです。
リンクローカルアドレスは `scope link` のアドレスです。
どちらも利用者が割り当てたアドレスではありません。
しかし絞り込みのない IPv4 の確認では、この2種類が「アドレスが付いている」ことの根拠になります。
その結果、NIC は停止できない（downable ではない）と判定され、リネームは `[busy]` エラーで中止されます。

リネームが中止されると、後段の処理も連鎖して失敗します。

1. netplan が生成する systemd-networkd 向けの設定は `Name=eth0` への一致を要求する
2. NIC の名前は `ens18` のままなので、この設定はどの NIC にも一致しない
3. 固定 IP の設定は適用されず、initramfs が取得した DHCP の設定が残る
4. オンライン待ちは `eth0` を待ち続け、タイムアウトまで起動が進まない

## 上流の修正

PR #7085 は 2026年11月10日に cloud-init の `main` ブランチへマージされました。
修正は、IPv4 の確認にも IPv6 と同じ `permanent scope global` の絞り込みを加えるものです。
タイトルは `fix(net): ignore auto-assigned IPv4 addresses in rename downable check` です。

この絞り込みにより、アドレスの扱いは次のように変わります。

- `dynamic` な DHCP のアドレスは対象外になる
- `scope link` のリンクローカルアドレスは対象外になる
- `permanent` で `scope global` なアドレス、つまり静的に割り当てられたアドレスは対象のままになる

自動で付いたアドレスだけが付いている NIC は停止できると判定され、リネームが実行されます。
静的に割り当てられたアドレスがある場合は従来どおり停止できないと判定されるため、本来リネームすべきでないケースの保護は残ります。
修正には単体テストの追加も含まれ、DHCP、リンクローカル、静的割り当ての各ケースで判定が確認されています。
Issue #6887 はこの PR のマージでクローズされました。

### 修正が手元のイメージに届くまでの状態

2026年12月2日に確認した時点では、修正は上流の `main` に入った段階です。
Ubuntu 26.04 向けの cloud-init パッケージは 26.2 系で、この修正は含まれていません。
そのため、現在の Ubuntu 公式の cloud image を使う限り、症状は再現します。
修正を含むパッケージが cloud image に反映されれば、次に述べる回避策は不要になります。
反映の時期はパッケージ側の更新に依存するため、本記事では見込みとして扱います。

## 回避策として作った配布サイト

修正が届くまでの回避策は、initramfs で NIC を上げないことです。
GRUB の引数に次の2つを加え、initramfs 内の systemd-networkd だけを mask します。

- `rd.systemd.mask=systemd-networkd.service` を追加する
- `rd.systemd.mask=systemd-networkd.socket` を追加する

`rd.systemd.mask=` は initramfs 内でのみ有効な引数です。
実ルートの systemd には影響しないため、起動後のネットワーク設定は通常どおり行われます。
NIC が未使用のまま cloud-init に渡るため、`eth0` へのリネームが成功し、固定 IP が初回起動から付きます。
制約として、ルートファイルシステムが iSCSI や NFS の上にある構成では使えません。
initramfs のネットワーク自体が必要な構成だからです。

cloud-images.witenp.com では、この加工を上流の日次ビルドに対して自動で行っています。
処理は6時間ごとに上流を確認し、`virt-customize` でイメージを起動せずに加工してから公開します。
加工の内容は GRUB の引数の追加のほか、`qemu-guest-agent` のインストールと `/etc/machine-id` を空に戻すことです。
`machine-id` を空に戻すのは、`virt-customize` が加工時に ID を書き込むためです。
そのまま配布すると全クローンで ID が重なり、DHCP のクライアント ID まで重なります。

自前の VM 1台だけが対象であれば、配布サイトは不要です。
取得したイメージに同じ加工をしてテンプレート化すれば足ります。
配布サイトを作ったのは、日次ビルドに追従して複数の VM 作成経路で同じ修正版を使い回すためです。
上流の修正がイメージに反映された時点で、この追従と加工は役割を終えます。

## 現象を見たときの切り分け

固定 IP が付かない場合は、まずゲスト内で次の2点を確認します。

```bash
grep -r "set-name" /etc/netplan/
grep "Error renaming" /var/log/cloud-init.log
```

`set-name: eth0` を含む設定が生成されているのに `[busy]` のリネームエラーが残っていれば、本記事のバグに該当します。
設定自体が生成されていない場合は、Proxmox 側の cloud-init 設定や network-config の渡し方を先に確認する対象です。

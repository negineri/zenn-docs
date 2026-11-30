---
title: "計画停電の前に Proxmox VE と Ceph の 3 ノードクラスターを止め、起動し直す"
emoji: "🔌"
type: "tech"
topics: ["proxmox", "ceph", "unbound", "homelab"]
published: true
---

<!-- cspell:ignore homelab osds poweroff pvecm qmstop smbstatus Alertmanager HEALTH_OK IPMI LXC MariaDB Quorate VMID backfill crm ipmitool nobackfill nodown noout norebalance norecover onboot pct pdns pveceph pvesh qm qmshutdown quorate stub unbound vmid -->

計画停電のため、Proxmox VE と Ceph を同じ 3 台で動かすクラスターを、停電の開始までに止める必要がありました。
停電が終わったあとは起動し直しています。
止める順番、Ceph と HA の扱い、復旧の手順と、それぞれにかかった時間を記録します。

| 項目 | 内容 |
| --- | --- |
| ノード | 3 台 (IPMI 付きの小型サーバー)、Proxmox VE 9.2 |
| Ceph | 12 OSD、233 PG、使用量 8.8 TiB。VM のディスクはイレイジャーコーディングのプールに置く |
| ゲスト | 動いていたのは 56 台。HA の VM が 49 台、ノード固定の VM が 3 台 (FreeIPA)、LXC が 4 台 (権威 DNS と再帰 DNS を 2 台ずつ) |
| クラスターの外 | ルーター 1 台 (Debian、unbound)、GPU のサーバー 1 台、スイッチと AP |
| 作業 | 停電の当日 9 時に依頼を受け、13 時の停電までに止める |

## 止める前に分かった制約

### 作業している VM がクラスターの中にいる

停止の作業は、クラスター上の HA の VM (以下、作業用 VM) から Ansible で行いました。
外から入る経路 (VPN のルーター) もクラスター上の VM です。
そのため、最後の段階では手元から操作できなくなります。
最後の段階は、ノード 1 の上で `systemd-run` から起動したスクリプトに任せました。
作業用 VM が止まっても、スクリプトはノードの上で動き続けます。

### HA の既定のシャットダウンポリシーでは、VM がほかのノードへ移る

`/etc/pve/datacenter.cfg` に `ha: shutdown_policy=...` が無く、既定の `conditional` のままでした。
Proxmox VE のドキュメントによると、`conditional` のノードを電源オフ (再起動ではない) で止めると、LRM は HA のリソースを止め、ほかのノードが引き継ぎます。
ノードを 1 台ずつ止めると、残ったノードへ VM が集まってしまいます。

ここでは、ノードを止める前に HA のリソースをすべて止めました。
止めたのは次のコマンドです。

```bash
ha-manager crm-command stop vm:<VMID> <タイムアウト秒>
```

これで HA の要求状態が `stopped` になります。
ノードを止める時点で動いている HA のリソースが無いので、移る先がありません。
代わりに、起動し直しても VM は自動では起動しません。
止める前の状態を記録しておき、復旧のときに `started` へ戻します。

### IPMI の Power Restore Policy が previous になっている

`ipmitool chassis status` で、3 台とも次のように出ました。

```text
Power Restore Policy : previous
```

`previous` は、電源が戻ったときに、電源が落ちる直前の状態に戻すという設定です。
シャットダウンで電源を切ったサーバーは、停電が終わっても電源が切れたままです。
今回は停電の間も現地にいたので、設定は変えず、電源ボタンで起動しました。
遠隔で戻すなら、事前に `ipmitool chassis policy always-on` にするか、IPMI に届く経路を確保しておく必要があります。

## 止める前の準備

### 状態を記録する

`/etc/pve` はクラスターの全ノードで共有されます。
ここに置いた記録は、どのノードからも読めます。

```bash
pvesh get /cluster/resources --type vm --output-format json > /etc/pve/shutdown-resources.json
ha-manager config > /etc/pve/shutdown-ha-config.txt
ha-manager status > /etc/pve/shutdown-ha-status.txt
```

`resources.json` の `hastate` が `started` の VM が、復旧のときに起動し直す対象です。

### アラートのサイレンスから Watchdog を外す

Alertmanager に、全アラートを黙らせるサイレンスを入れました。
監視の系には、Alertmanager が外部の Dead Man's Switch へ `Watchdog` アラートを送り続ける仕組みがあります。
`Watchdog` まで黙らせると、外部のサービスが通知を出します。
サイレンスのマッチャーは次のようにしました。

```json
[
  {"name": "alertname", "value": ".+", "isRegex": true, "isEqual": true},
  {"name": "alertname", "value": "Watchdog", "isRegex": false, "isEqual": false}
]
```

Alertmanager は、すべてのマッチャーが空文字列に一致するサイレンスを受け付けません。
`alertname!="Watchdog"` は空文字列にも一致するので、1 行目で空文字列に一致しないマッチャーを足しています。

監視のサーバー自体もクラスター上にあるので、最後は Dead Man's Switch が鳴ります。
外部のサービスの側で、監視を一時停止しました。

## ゲストを止める

止めるのに使ったスクリプトを、簡略化して載せます。
HA のリソースは `ha-manager crm-command stop`、それ以外は API の `shutdown` で止め、すべて止まるまで待ちます。

```bash:stop-guests.sh
#!/bin/bash
# Usage: stop-guests.sh [-t timeout] <vmid>...
set -u
timeout=180
[ "${1:-}" = -t ] && { timeout=$2; shift 2; }
res() { pvesh get /cluster/resources --type vm --output-format json; }
for id in "$@"; do
  read -r node type st < <(res | python3 -c "
import json,sys
r=[x for x in json.load(sys.stdin) if x['vmid']==$id][0]
print(r['node'], r['type'], r['status'])")
  [ "$st" = running ] || continue
  if ha-manager config | grep -qE "^(vm|ct):$id\$"; then
    ha-manager crm-command stop "vm:$id" "$timeout"
  else
    pvesh create /nodes/$node/$type/$id/status/shutdown \
      --timeout "$timeout" --forceStop 1 >/dev/null &
  fi
done
deadline=$((SECONDS + timeout + 120))
ids=$(IFS=,; echo "$*")
while :; do
  left=$(res | python3 -c "
import json,sys
print(' '.join(str(x['vmid']) for x in json.load(sys.stdin)
               if x['vmid'] in {$ids} and x['status']=='running'))")
  [ -z "$left" ] && { wait; exit 0; }
  [ $SECONDS -gt $deadline ] && { echo "still running: $left"; exit 1; }
  sleep 10
done
```

止める順番は、依存される側を後にしました。
DNS を止めると作業用 VM から名前が引けなくなるので、DNS は最後のスクリプトに入れています。

| 時刻 | 止めたもの | 台数 | 要求から全台停止まで |
| --- | --- | --- | --- |
| 10:31 | ゲームサーバー、試験用などの VM | 9 | 57 秒 |
| 10:32 | 利用者向けのアプリ | 24 | 1 分 27 秒 |
| 11:16 | ファイルサーバー、TrueNAS、Proxmox Backup Server | 3 | 19 秒 |
| 11:16 | リバースプロキシ、利用者向けのルーター 2 台、Tailscale の出口、CI のランナー | 5 | 34 秒 |
| 11:46 | VPN の管理サーバー、メトリクス、ログ、監視 | 4 | 32 秒 |
| 11:47 | FreeIPA (ノード固定、HA ではない) | 3 | 27 秒 |
| 11:55 | 再帰 DNS、権威 DNS、VPN のルーター、作業用 VM | 7 | (最後のスクリプトの中) |

表の 55 台のほかに、スクリプトを試すために 9 時台に止めた試験用の VM が 1 台あります。
GPU のサーバーはクラスターの外の物理マシンなので、10:31 に `systemctl poweroff` で止めました。

ファイルサーバーには 8 TB のディスクが付いています。
止まるまでが速かったので、強制停止になっていないかを PVE のタスクの記録で確かめました。

```bash
pvesh get /nodes/<ノード>/tasks --vmid <VMID> --limit 3
```

3 台とも、`qmshutdown` が `OK` で 4 秒で終わっていました。
`qmstop` (強制停止) は出ていません。

ファイルサーバーを止める前には、Samba の接続とロックが無いことを `smbstatus -b` と `smbstatus -L` で確かめています。
Proxmox Backup Server で実行中のタスクが無いことも、`proxmox-backup-manager task list` で確かめました。

## Ceph のフラグを立ててノードを止める

最後のスクリプトです。
実際には DNS を止める部分を `systemd-run` のコマンドラインに書いていたので、ここでは 1 本にまとめています。
ノード 1 の上で `systemd-run` から起動しました。

```bash:final.sh
#!/bin/bash
set -u
exec >> /root/final.log 2>&1
# 再帰 DNS → 権威 DNS → VPN のルーターと作業用 VM
/root/stop-guests.sh -t 120 <再帰 DNS の VMID> && \
/root/stop-guests.sh -t 120 <権威 DNS の VMID> && \
/root/stop-guests.sh -t 180 <残りの VMID> || exit 1
running=$(pvesh get /cluster/resources --type vm --output-format json | python3 -c "
import json,sys
print(' '.join(x['name'] for x in json.load(sys.stdin) if x['status']=='running'))")
[ -n "$running" ] && { echo "abort: $running"; exit 1; }
for f in noout norecover norebalance nobackfill nodown pause; do ceph osd set $f; done
sync
for n in node3 node2; do pvesh create /nodes/$n/status --command shutdown; done
sleep 20
shutdown -h now
```

```bash
systemd-run --unit final-shutdown --collect /root/final.sh
```

フラグは、OSD が止まっていく間に Ceph がデータを動かし始めないようにするためのものです。

| フラグ | 止めること |
| --- | --- |
| `noout` | down になった OSD を out にすること |
| `norecover`、`nobackfill`、`norebalance` | PG の復旧とデータの移動 |
| `nodown` | OSD を down と判定すること |
| `pause` | クライアントの読み書き |

ほかのノードを止める方法は、最初は ssh で考えていました。
ところが、ノードの間で `ssh root@<ノード>` を試すと `Host key verification failed.` で失敗しました。
原因は調べていません。
API (`pvesh create /nodes/<ノード>/status --command shutdown`) ならクラスターの中で転送されるので、こちらにしました。

ログでは、スクリプトの起動から約 2 分で 3 台の停止まで進んでいました。

```text
11:56:20 shutdown node3
11:56:24 shutdown node2
11:56:49 shutdown node1
```

ノードが止まったのを現地で確かめてから、ルーターを電源ボタンで止めました。
スイッチと AP は停電で落ちるのに任せています。

## 起動し直す

順番はルーター、スイッチ、3 台のノードです。
3 台のクラスターが quorate に戻ってから、ノード 1 で次のスクリプトを流しました。

```bash:restore.sh
#!/bin/bash
set -u
pvecm status | grep -q 'Quorate:.*Yes' || { echo "not quorate"; exit 1; }
until [ "$(ceph osd stat -f json | python3 -c '
import json,sys
d=json.load(sys.stdin); print(d["num_up_osds"]==d["num_osds"])')" = True ]; do
  sleep 15
done
for f in pause nodown nobackfill norebalance norecover noout; do ceph osd unset $f; done
until ceph pg stat | grep -qE '^[0-9]+ pgs: [0-9]+ active\+clean;'; do sleep 15; done
start() {
  for id in "$@"; do
    ha-manager config | grep -qE "^(vm|ct):$id\$" && ha-manager set vm:$id --state started
  done
}
start <入口・監視・作業用の VMID>
sleep 60
start <ストレージの VMID>
sleep 60
start $(python3 -c "
import json
print(' '.join(str(x['vmid']) for x in json.load(open('/etc/pve/shutdown-resources.json'))
               if x.get('hastate')=='started'))")
```

フラグは、立てたときと逆の順に外しています。
最初に `pause` を外して読み書きを戻し、`noout` は最後です。
すでに `started` になった VM に `--state started` を送り直しても、何も起きません。

DNS と FreeIPA は HA ではなく `onboot` なので、ノードの起動と一緒に上がります。
HA の VM は、DNS が引けるようになってから起動したことになります。

| 時刻 | 出来事 |
| --- | --- |
| 19:31 | ルーターが起動 |
| 19:38〜19:41 | ノード 1〜3 が起動 |
| 19:39:56 | 権威 DNS が応答を始める |
| 19:42 ごろ | 12 OSD がすべて up |
| 20:03〜20:07 | HA の VM を起動 (スクリプト) |

起動し直したあと、止める前の記録と比べました。
動いている VM は 56 台で、止める前と同じでした。
Ceph は `HEALTH_OK`、233 PG がすべて `active+clean` で、立てたフラグはすべて外れていました。

## 前回のコールドスタートの対策が効いたか

このクラスターでは、以前のコールドスタートで、全台の名前解決が 4〜9 分止まりました。
主な原因は、ルーターの unbound の infra キャッシュです。
unbound は、応答しなかったサーバーを `infra-host-ttl` (既定 900 秒) の間覚えています。
権威 DNS が止まっている間に一度問い合わせて失敗すると、権威 DNS が起動しても最大 15 分は引けません。
権威 DNS の PowerDNS が、MariaDB より先に起動してクラッシュする問題もありました。

その後、次の対策を入れていました。

- ルーターと再帰 DNS の unbound で、`infra-host-ttl` を 120 秒にした
- Proxmox VE の起動順を、権威 DNS、再帰 DNS、それ以外の順にした
- PowerDNS の systemd ユニットで、MariaDB が 3306 で接続を受け付けるまで待つようにした (`ExecStartPre`)

今回、ルーターは権威 DNS より 8 分早く起動しました。
その間は、約 72 秒ごとに rsyslog の `cannot resolve hostname` が出ています。
前回の主因が起きたのと同じ条件です。

| | 前回 | 今回 |
| --- | --- | --- |
| 権威 DNS が応答を始めてから、ルーターで名前が引けるまで | 8 分 41 秒 | 7 秒 |
| ルーターだけを参照するノードで最後にエラーが出るまで | (計っていない) | 83 秒 |
| PowerDNS の起動時のクラッシュ | 毎回 1 回 | 0 回 |

ルーターは、権威 DNS が応答を始めたあとの最初の再試行で引けるようになりました。
ただし、今回は HA の VM を DNS が戻ってから起動しています。
前回のように、全ゲストが同時に起動する場面はまだ確かめられていません。
unbound のログは verbosity 1 なので、infra キャッシュの動きもログでは直接見ていません。

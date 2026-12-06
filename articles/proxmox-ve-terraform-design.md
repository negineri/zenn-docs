---
title: "Proxmox VE 3ノードクラスタの Terraform 設計 — bpg/proxmox の実運用ノウハウと回避策"
emoji: "🏗️"
type: "tech"
topics: ["proxmox", "terraform", "terramate", "iac", "homelab"]
published: true
---

3 ノードの Proxmox VE + Ceph クラスタ（約 50 台の VM / LXC）を Terraform（`bpg/proxmox` 0.124.0）と Terramate、NetBox、Ansible で運用している [negineri/ansible-witenp](https://github.com/negineri/ansible-witenp) の Terraform 設計を整理します。

この記事では、provider の公式ドキュメントには載らない実運用上の設計と判断理由に絞って扱います。具体的には、Terramate によるスタック分割、HA とノード固定の使い分け、cloud-init スニペットや `qemu-guest-agent` 待ちで踏んだ挙動の回避策、SDN とファイアウォールの扱い方を実際の HCL とあわせて示します。

## 対象環境と責務の分担

対象は Proxmox VE 3 ノード（`hvs01`〜`hvs03`）のハイパーコンバージド構成です。VM ディスクは Ceph RBD のイレイジャーコーディングプール（`cephecpool1`）、cloud image・LXC テンプレート・ISO・snippets は CephFS に置いています。ネットワークは Proxmox SDN（EVPN ゾーン 2 つ、VNet 5 つ）、IaC は `bpg/proxmox` 0.124.0・Terramate・OCI Object Storage backend・NetBox・Ansible の組み合わせです。

Terraform は Proxmox 上のリソース（VM / LXC / HA / ファイアウォール / SDN）、NetBox の台帳と IP、DNS やリバースプロキシの登録までを担当し、OS 内部の設定は Ansible に任せています。ハイパーバイザ本体には `node_exporter` も入れず、Proxmox 標準の External Metric Server と syslog 転送だけで監視しています。

## Terramate によるスタック分割と共通生成

state を 1 つにまとめると、VM を 1 台足すたびに全リソースの refresh が走り、plan の確認範囲も広がります。役割と参照順でスタックを分割し、実行順序を Terramate の `after` で宣言しています。

```mermaid
flowchart LR
  os1[os1: NetBox基礎・SDN・クラスタFW] --> p1[vm-phase1: DNS・FreeIPA・Traefik]
  pve[pve: メトリクス設定] --> p1
  p1 --> p2[vm-phase2: Authentik・NetBird・監視] --> p3[vm-phase3: 各種アプリ]
```

VM を `vm-phase1`〜`3` に分ける基準は「他の VM から参照されるものほど前の段に置く」ことです。たとえば `terraform/os1/vm-phase3/stack.tm.hcl` では次のように依存先を並べます。

```hcl
stack {
  name  = "vm-phase3"
  after = ["../vm-phase2", "../authentik", "../freeipa", "../netbird"]
}
```

全スタックで共通する `required_providers` と backend は、`terraform/generate.tm.hcl` から `_tm_gen_main.tf` として生成します。

```hcl
generate_hcl "_tm_gen_main.tf" {
  lets {
    tfstate = tm_replace("${terramate.stack.path.relative}.tfstate", "/", ".")
  }
  content {
    terraform {
      required_providers {
        proxmox = { source = "bpg/proxmox", version = "0.124.0" }
        netbox  = { source = "negineri/netbox", version = "0.24.0" }
        random  = { source = "hashicorp/random", version = "3.9.1" }
      }
      backend "oci" {
        bucket    = "<state-bucket>"
        namespace = "<oci-namespace>"
        key       = let.tfstate
      }
    }
  }
}
```

provider のバージョンを範囲指定（`~>` など）にすると `.terraform.lock.hcl` 任せになりスタック間でバージョンがずれるため、固定値を 1 か所に書いて `terramate generate` し、更新は Renovate の PR に集約しています。同様に `terraform/os1/generate.tm.hcl` から `_tm_gen_os1_network.tf` を生成し、セグメントごとの bridge・gateway・NetBox prefix ID・DNS サーバー配列（`resolv.conf` の上限 3 件に合わせて `rns01` / `rns02` / ゲートウェイの 3 段）を各 VM スタックへ配布しています。

## ゲストを 4 つのモジュールに分ける判断

| モジュール | 用途 | 主な違い |
| --- | --- | --- |
| `vm_ha_node` | 既定の VM | オンラインノードからランダム配置、HA 登録、PVE FW 有効 |
| `vm_node` | ノード固定 VM | `node_name` 明示、HA なし、PVE FW なし（FreeIPA 3 台など） |
| `lxc_node` | ノード固定 LXC | `proxmox_virtual_environment_container`、起動順（`startup`）指定 |
| `vm_iso_skeleton` | ISO / PXE 導入 VM | cloud image が無い OS 向け。PXE 用 MAC 事前生成や `boot_order` 制御 |

### 冗長構成をあえて HA にしない

FreeIPA（`ipa04`〜`06`）や権威 DNS（`mns01`〜`02`）、再帰 DNS（`rns01`〜`02`）のようにアプリ側で冗長化しているゲストは、HA にせず `vm_node` / `lxc_node` で別々の物理ノードへ固定しています。HA に任せると再配置の過程で冗長ペアが同一ノードに集まることがあり、単一ノード障害でサービス全体が止まるためです。

### 起動順指定とノード境界の制約

停電からの全台同時起動時に、再帰 DNS（`rns`）が権威 DNS（`mns`）より先に起動すると、Unbound が応答しない権威 DNS をインフラキャッシュに記録して名前解決が止まります。`lxc_node` では `startup` ブロック（`order = "2"`, `up_delay = "30"` など）で権威 DNS を先に起こす設定を入れています。

ただし Proxmox の起動順は**ノード単位でしか効きません**。別ノードの `mns02` と `rns01` の起動順までは保証されないため、前述の `resolv.conf` 3 段構えで吸収しています。

## `vm_ha_node` の実装と `bpg/proxmox` 特有の回避策

### 1. オンラインノード配置と `ignore_changes`

配置先を固定しない HA VM では、`data.proxmox_virtual_environment_nodes` からオンラインなノードだけを抽出し、`random_shuffle` で 1 台選びます。

```hcl
# terraform/os1/vm-phase1/main.tf（抜粋）
locals {
  online_nodes = [
    for i, name in data.proxmox_virtual_environment_nodes.all.names :
    name if data.proxmox_virtual_environment_nodes.all.online[i]
  ]
}
```

```hcl
# terraform/modules/vm_ha_node/main.tf（抜粋）
resource "random_shuffle" "node" {
  input        = var.node_name != null ? [var.node_name] : var.candidate_nodes
  result_count = 1
}

resource "proxmox_virtual_environment_vm" "main" {
  name      = var.name
  node_name = random_shuffle.node.result[0]
  migrate   = true

  lifecycle {
    ignore_changes = [node_name, initialization[0].user_data_file_id]
  }
  # ...
}
```

2 つの `ignore_changes` の意図は次のとおりです。

- `node_name`: HA やメンテナンスで VM が別ノードへ移動したあと、次の plan で元のノードへ戻そうとする差分を防ぐ。
- `initialization[0].user_data_file_id`: cloud-init スニペットを修正すると `proxmox_virtual_environment_file` が再作成され、apply まで ID が未確定になるため全 VM に更新が乗る。ノード固定の `vm_node` にも同じ指定を入れ、スニペット修正で FreeIPA 3 台が同時に更新される事故を防いでいる。

### 2. cloud-init の `ssh_deletekeys: false`

`proxmox_virtual_environment_file` で配る `#cloud-config` には `ssh_deletekeys: false` を明示しています。

```yaml
#cloud-config
hostname: ${local.shortname}
fqdn: ${var.name}
ssh_deletekeys: false
```

cloud-init の既定値（`true`）では `instance-id` が変わるたびに `/etc/ssh/ssh_host_*` が再生成されます。Proxmox は DNS などの cloud-init 設定から `instance-id` を算出するため、DNS 設定を変えただけで全 VM の SSH ホスト鍵が変わり、FreeIPA 登録鍵と不一致になる事象が実際に起きました（2026-09-23）。

### 3. スニペットの SSH 依存と `agent.enabled` の連動

Proxmox の HTTP API は `snippets` のアップロードに対応していないため、`proxmox_virtual_environment_file` は provider の `ssh {}` 経由でノードへ SSH して配置します。API トークンのみで動かしたいテスト環境向けに `var.use_snippet` で切り替えられるようにしています。

```hcl
# terraform/modules/vm_ha_node/main.tf（抜粋）
resource "proxmox_virtual_environment_vm" "main" {
  agent {
    enabled = var.use_snippet
    trim    = true
  }

  initialization {
    datastore_id = var.datastore_id
    dynamic "user_account" {
      for_each = var.use_snippet ? [] : [1]
      content {
        username = var.admin_user
        password = var.admin_password
        keys     = compact([for k in split("\n", var.ssh_authorized_keys) : trimspace(k)])
      }
    }
    user_data_file_id = var.use_snippet ? proxmox_virtual_environment_file.user_data_cloud_config[0].id : null
  }
}
```

スニペットを使わないときは `qemu-guest-agent` が自動導入されないため、`agent.enabled = true` のままだと `terraform apply` が応答待ちでタイムアウトまで止まります。`agent.enabled = var.use_snippet` と連動させて回避しています。

### 4. NetBox IP 払い出しと `local-exec` による初回構築

同じモジュール内の `netbox_available_ip` で空き IP を確保して `ip_config` に渡し、作成直後の `provisioner "local-exec"` で SSH（TCP 22）の到達を待ってから `ansible-playbook playbooks/init.yml -l ${var.name}` を実行します。NetBox のタグ（`node-exporter` や `forward-syslog`、各アプリタグ）を同時に登録しているため、動的インベントリ経由で初回からロール適用と監視登録まで終わります。

## ファイアウォールと SDN（EVPN）の癖

### ファイアウォールと provider 制約への割り切り

クラスタファイアウォールは `proxmox_virtual_environment_cluster_firewall` で `input_policy = "DROP"` にし、VM ごとの許可ルールは `vm_ha_node` に同居させています。`allow_member_ssh = true`（既定）のときは、NetBox から生成したクラスタ ipset（`+member-routers`）からの SSH 許可をモジュール側で自動付与します。

一方、ICMP / ICMPv6 の `echo-request` を許可するセキュリティグループ（`ping46`）は、`bpg/proxmox` の `icmp-type` 属性の不具合（[bpg/terraform-provider-proxmox#2574](https://github.com/bpg/terraform-provider-proxmox/issues/2574)）があるため、Terraform 定義をコメントアウトして Proxmox 上の手動定義を参照しています。

### `proxmox_sdn_applier` を 2 つ置く理由

Proxmox SDN は Zone や VNet を変更したあとに Apply が必要です。`terraform/os1/sdn.tf` では `applier` と `finalizer` の 2 つの `proxmox_sdn_applier` を置いています。

```hcl
# terraform/os1/sdn.tf（抜粋）
resource "proxmox_sdn_zone_evpn" "evpn9000" {
  id         = "evpn9000"
  controller = "evpnctl"
  vrf_vxlan  = 9002
  mtu        = 9000
  depends_on = [proxmox_sdn_applier.finalizer]
}

resource "proxmox_sdn_vnet" "vnet0150" {
  id         = "vnet0150"
  zone       = proxmox_sdn_zone_evpn.evpn9000.id
  alias      = "intra"
  tag        = 20150
  depends_on = [proxmox_sdn_applier.finalizer]
}

resource "proxmox_sdn_applier" "applier" {
  lifecycle {
    replace_triggered_by = [proxmox_sdn_zone_evpn.evpn9000, proxmox_sdn_vnet.vnet0150]
  }
  depends_on = [proxmox_sdn_zone_evpn.evpn9000, proxmox_sdn_vnet.vnet0150]
}

resource "proxmox_sdn_applier" "finalizer" {}
```

`applier` は作成・更新後に `replace_triggered_by` で必ず再実行されます。削除時は Terraform が依存の逆順で破棄するため、`applier` が先に消えて削除後の反映が走りません。全 Zone / VNet が `finalizer` に依存することで、削除後に `finalizer` が破棄されるタイミングで最終反映が実行されます。

## Cloud Image 取得と PXE 導入（`vm_iso_skeleton`）

cloud image や ISO は `proxmox_download_file` で CephFS へ直接取り込んでいます。共有ストレージなので `node_name` はオンラインノードからランダムに 1 台選ぶだけです。Ubuntu 26.04 のような `.img` 形式は、`content_type = "import"` で扱うため `file_name` に `.qcow2` を付けて保存します。

PXE で OS を入れる `vm_iso_skeleton` では、Proxmox の OUI（`bc:24:11`）で MAC を事前生成して NetBox へ登録し、PXE seed が配信されるまで `terraform_data` で待ってから VM を起動します。

```hcl
# terraform/modules/vm_iso_skeleton/main.tf（抜粋）
  boot_order = var.pxe_enabled ? ["scsi0", "net0"] : ["scsi0", "ide2"]

  agent {
    enabled = var.agent_enabled
    dynamic "wait_for_ip" {
      for_each = var.pxe_enabled ? [1] : []
      content { disabled = true }
    }
  }

  lifecycle {
    ignore_changes = [node_name, cdrom, boot_order, agent]
  }
```

`boot_order = ["scsi0", "net0"]` にしておけば空ディスク時だけ PXE に落ち、導入後はディスクから起動します。また `wait_for_ip { disabled = true }` を入れないと、インストーラー実行中に `bpg/proxmox` が `qemu-guest-agent` の IP 報告を 15 分待ち続けます。

## 実際の VM 1 台の定義

以上のモジュールを使うと、サービス用 VM 1 台の定義は `terraform/os1/vm-phase3/vm_web01.tf` のように収まります（一部引数は省略）。

```hcl
module "vm_web01" {
  source           = "../../modules/vm_ha_node"
  name             = "web01.os1.witenp.com"
  candidate_nodes  = local.online_nodes
  netbox_prefix_id = local.networks.dmz.prefix_id
  netbox_tags      = [local.netbox_tag_userweb_id, local.netbox_tag_forward_syslog_id, local.netbox_tag_node_exporter_id]
  bridge           = local.networks.dmz.bridge
  gateway          = local.networks.dmz.gateway
  dns_servers      = local.dns_servers.dmz
  datastore_id     = local.cephecpool
  cloud_image_id   = data.proxmox_file.debian13_cloud_image.id
  cpu_cores        = 2
  memory_dedicated = 2048
  disk_size        = 64
  allow_member_ssh = false
  firewall         = true
  firewall_rules = [
    { security_group = local.security_group_ping46_name },
    { type = "in", action = "ACCEPT", source = local.networks.mgmt.prefix, dport = "22", proto = "tcp" },
    { type = "in", action = "ACCEPT", source = local.tfk01_ip, dport = "443", proto = "tcp" },
  ]
}
```

この定義（および DNS・Traefik・監視を登録する `vm_services` モジュール）を PR でマージすると、self-hosted runner が `terraform apply` を実行し、IP 払い出し・VM 作成・HA 登録・ファイアウォール適用・Ansible による OS 内構築までが一続きで終わります。HA 移動やスニペット更新との競合、`qemu-guest-agent` 待ち、SDN Apply の順序といった provider 固有の回避策をモジュールと Terramate に閉じ込めることで、個別の VM 定義は宣言的な記述だけを保てます。

# How to Configure Trunk

[English](../04-How-to-Configure-Trunk.md) | [한국어](04-How-to-Configure-Trunk.ko.md) | **日本語** | [简体中文](04-How-to-Configure-Trunk.zh-CN.md) | [Español](04-How-to-Configure-Trunk.es.md) | [Français](04-How-to-Configure-Trunk.fr.md)

スイッチ間で VLAN トラフィックを転送するには **Trunk** が必要です。Cisco Catalyst スイッチ 2 台の間に Trunk を設定し、スイッチポートのモード(Access / Trunk / Dynamic)ごとの動作を確認します。

## トポロジ

![Trunk 設定ラボのトポロジ](../images/trunk-config-topology.svg)

| 機器 | 接続 | IP / 役割 |
|---|---|---|
| VPC3 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 (VLAN 50) |
| VPC4 | eth0 ↔ SW2 Gi0/1 | 192.168.1.2/24 (VLAN 50) |
| SW1 ↔ SW2 | Gi0/1 ↔ Gi0/0 | Trunk |

---

## 1. VLAN の作成(両方のスイッチ)

```
SW1(config)#vlan 50
SW1(config-vlan)#name Computers
SW1(config-vlan)#exit
```
```
SW2(config)#vlan 50
SW2(config-vlan)#name Computers
SW2(config-vlan)#exit
```

## 2. PC 接続ポートを VLAN 50 に割り当て

```
SW1(config)#interface g0/0
SW1(config-if)#switchport access vlan 50
```
```
SW2(config)#interface g0/1
SW2(config-if)#switchport access vlan 50
```

> 今は VLAN が 50 の 1 つだけなので、スイッチ間リンクを access のままにしても通信はできます。しかし VLAN が複数になると Trunk が必ず必要です。

## 3. Trunk の設定

### 3-1. カプセル化方式を先に決める必要がある場合

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
```

802.1Q と ISL の **両方に対応したスイッチ** はデフォルトのカプセル化が `negotiate(Auto)` なので、いきなり `mode trunk` を入れると拒否されます。先にカプセル化を指定します。

```
SW1(config-if)#switchport trunk encapsulation ?
  dot1q      Interface uses only 802.1q trunking encapsulation when trunking
  isl        Interface uses only ISL trunking encapsulation when trunking
  negotiate  Device will negotiate trunking encapsulation with peer on interface
```

| オプション | 意味 |
|---|---|
| `dot1q` | 802.1Q のみ使用(標準) |
| `isl` | ISL のみ使用(Cisco 独自) |
| `negotiate` | 相手とネゴシエーション(デフォルト) |

```
SW1(config-if)#switchport trunk encapsulation dot1q
SW2(config-if)#switchport trunk encapsulation dot1q
```

```
SW1#show interfaces g0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
```

カプセル化は `dot1q` に変わりましたが、モードがまだ `dynamic auto` なので、実際には access として動作しています。

> 802.1Q だけに対応したスイッチ(例:Catalyst 2960)には `switchport trunk encapsulation` コマンド自体がありません。そのまま `switchport mode trunk` を使えば済みます。

### 3-2. Trunk モードに変更

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw mo tr
```

```
SW1#show interfaces g0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
```

`Operational Mode: trunk`、`Operational Trunking Encapsulation: dot1q` → Trunk が正常に動作しています。

## 4. 検証

### 4-1. Ping

```
VPC3> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=3.364 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=2.847 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.015 ms
```

### 4-2. `show vlan` には Trunk ポートが表示されない

```
SW2#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/1
```

Gi0/0(Trunk)が一覧にありません。**`show vlan` はアクセスポートだけを表示するため** で、正常です。

### 4-3. `show interfaces trunk`

```
SW2#show interfaces g0/0 trunk

Port        Mode             Encapsulation  Status        Native vlan
Gi0/0       on               802.1q         trunking      1

Port        Vlans allowed on trunk
Gi0/0       1-4094

Port        Vlans allowed and active in management domain
Gi0/0       1,50

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/0       1,50
```

| 項目 | 意味 |
|---|---|
| `Mode: on` / `Status: trunking` | Trunk として動作中 |
| `Encapsulation: 802.1q` | 使用中の Trunk プロトコル |
| `Native vlan: 1` | タグなしで転送されるネイティブ VLAN |
| `Vlans allowed on trunk: 1-4094` | この Trunk で許可された VLAN(デフォルト:すべて) |
| `allowed and active` | 許可され、かつスイッチに実際に存在する VLAN → 1、50 |
| `spanning tree forwarding state` | STP でフォワーディング状態の VLAN |

---

## 5. スイッチポートのモード

```
SW2(config-if)#switchport mode ?
  access        Set trunking mode to ACCESS unconditionally
  dot1q-tunnel  set trunking mode to TUNNEL unconditionally
  dynamic       Set trunking mode to dynamically negotiate access or trunk mode
  private-vlan  Set private-vlan mode
  trunk         Set trunking mode to TRUNK unconditionally
```
```
SW2(config-if)#switchport mode dynamic ?
  auto       Set trunking mode dynamic negotiation parameter to AUTO
  desirable  Set trunking mode dynamic negotiation parameter to DESIRABLE
```

| モード | 動作 |
|---|---|
| `access` | 無条件に Access |
| `trunk` | 無条件に Trunk |
| `dynamic auto` | **受動的**。相手が Trunk を望めば Trunk、そうでなければ Access |
| `dynamic desirable` | **能動的**。自分から Trunk になろうと要求する |

`dynamic` モードは **DTP(Dynamic Trunking Protocol)** で相手スイッチとネゴシエーションし、Access/Trunk を自動で決めます。ラボのスイッチのデフォルトは `dynamic auto` でした。

## 6. モードの組み合わせ別の結果(SW1 Gi0/0 ↔ SW2 Gi0/0)

ラボで確認した組み合わせ:

| SW1 | SW2 | 結果(Operational Mode) |
|---|---|---|
| dynamic auto | dynamic auto | **Access**:両方とも待っているだけ |
| dynamic desirable | dynamic desirable | **Trunk** |
| dynamic desirable | dynamic auto | **Trunk**:desirable が要求し、auto が受け入れる |
| dynamic auto | trunk | **Trunk** |
| dynamic auto | access | **Access** |
| dynamic desirable | trunk | **Trunk** |
| access | trunk | ⚠️ 不一致:SW1 は access、SW2 は trunk |

### 全組み合わせ表

| | **Trunk** | **Access** | **Dynamic Auto** | **Dynamic Desirable** |
|---|---|---|---|---|
| **Trunk** | Trunk | ⚠️ Limited | Trunk | Trunk |
| **Access** | ⚠️ Limited | Access | Access | Access |
| **Dynamic Auto** | Trunk | Access | Access | Trunk |
| **Dynamic Desirable** | Trunk | Access | Trunk | Trunk |

> **Limited** = 一方が Access、もう一方が Trunk という **設定の不一致** 状態。タグ付きとタグなしのフレームが混ざって正常に通信できず、ループ防止プロトコルの **Spanning Tree** がこれを検出してポートをブロックすることがあります。実務では決してこのままにしません。

---

## まとめ

- スイッチ間で複数の VLAN を転送 → **Trunk**
- カプセル化が自動のスイッチでは `switchport trunk encapsulation dot1q` を先に、その後 `switchport mode trunk`
- `show vlan` には Trunk ポートが表示されない → **`show interfaces trunk`** で確認
- `dynamic auto` + `dynamic auto` = **Access**、どちらか一方でも `desirable`/`trunk` なら **Trunk**
- Access ↔ Trunk の混在は **不一致** → 必ず両側のモードを合わせる
- 実務では DTP に任せず、**`switchport mode trunk` / `access` を明示** するのが安全

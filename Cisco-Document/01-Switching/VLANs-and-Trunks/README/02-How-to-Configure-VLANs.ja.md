# How to Configure VLANs

[English](../02-How-to-Configure-VLANs.md) | [한국어](02-How-to-Configure-VLANs.ko.md) | **日本語** | [简体中文](02-How-to-Configure-VLANs.zh-CN.md) | [Español](02-How-to-Configure-VLANs.es.md) | [Français](02-How-to-Configure-VLANs.fr.md)

Cisco Catalyst スイッチで VLAN を作成し、インターフェイスを目的の VLAN に割り当てる手順をまとめます。

## トポロジ

![VLAN 設定ラボのトポロジ](../images/vlan-config-topology.svg)

| 機器 | インターフェイス | IP |
|---|---|---|
| H1 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 |
| H2 | eth0 ↔ SW1 Gi0/1 | 192.168.1.2/24 |

H1 と H2 は同じサブネット(192.168.1.0/24)にあります。

---

## 1. デフォルトの VLAN 状態を確認

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

- **VLAN 1 がデフォルト VLAN** で、すべてのアクティブなポートは最初 VLAN 1 に属しています。
- 1002〜1005 は FDDI・Token Ring 用のレガシー VLAN で、削除も使用もできません。

> **VLAN 情報は running-config / startup-config に保存されません。**
> フラッシュ上の別ファイル **`vlan.dat`** に保存されます。VLAN 情報を初期化するには、このファイルを削除します。
>
> ```
> Switch#delete flash:vlan.dat
> ```

## 2. デフォルト状態での通信を確認

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=2.163 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.094 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.265 ms
```

何も設定しなくても両方のポートが VLAN 1 なので、H1 ↔ H2 の通信ができます。

## 3. VLAN の作成

```
Switch(config)#vlan 50
Switch(config-vlan)#name Computers
Switch(config-vlan)#exit
```

- `vlan <番号>` で VLAN を作成
- `name` は **任意** (ここでは `Computers`)

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
50   Computers                        active
```

VLAN 50 は **active** 状態ですが、まだ **割り当てられたポートがありません。**

## 4. インターフェイスを VLAN に割り当てる

```
Switch(config)#interface g0/0
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 50
Switch(config-if)#exit
Switch(config)#interface g0/1
Switch(config-if)#sw mo ac
Switch(config-if)#sw ac vlan 50
```

| コマンド | 役割 |
|---|---|
| `switchport mode access` | ポートを **アクセスモード** に固定(VLAN を 1 つだけ転送) |
| `switchport access vlan 50` | そのポートを **VLAN 50** に割り当て |

> `sw mo ac`、`sw ac vlan 50` のように省略しても構いません。

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/0, Gi0/1
```

Gi0/0 と Gi0/1 が VLAN 1 から外れ、**VLAN 50** に移りました。

## 5. 検証

### 5-1. Ping

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=1.182 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.101 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.577 ms
```

同じ VLAN 50 の中にあるので、通信は正常です。

### 5-2. `show interfaces switchport`

```
Switch#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 50 (Computers)
Trunking Native Mode VLAN: 1 (default)
```

| 項目 | 意味 |
|---|---|
| `Operational Mode: static access` | 実際に **アクセスモード** で動作中 |
| `Negotiation of Trunking: Off` | DTP ネゴシエーションはオフ(mode access を指定したため) |
| `Access Mode VLAN: 50 (Computers)` | このポートは **VLAN 50** に所属 |

Gi0/1 も同じように確認できます。

---

## まとめ

- すべてのポートはデフォルトで **VLAN 1**
- VLAN 情報は config ではなく **`flash:vlan.dat`** に保存
- 作成:`vlan <ID>` →(任意)`name <名前>`
- 割り当て:`switchport mode access` → `switchport access vlan <ID>`
- 確認:`show vlan`、`show interfaces <if> switchport`
- 次のテーマ:スイッチ間で複数の VLAN を転送する **Trunk**

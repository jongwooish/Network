# How to Configure Trunk

[English](../04-How-to-Configure-Trunk.md) | [한국어](04-How-to-Configure-Trunk.ko.md) | [日本語](04-How-to-Configure-Trunk.ja.md) | **简体中文** | [Español](04-How-to-Configure-Trunk.es.md) | [Français](04-How-to-Configure-Trunk.fr.md)

要在交换机之间传送 VLAN 流量，需要 **Trunk**。本实验在两台 Cisco Catalyst 交换机之间配置 Trunk，并查看各种交换机端口模式（Access / Trunk / Dynamic）的行为。

## 拓扑

![Trunk 配置实验拓扑](../images/trunk-config-topology.svg)

| 设备 | 连接 | IP / 角色 |
|---|---|---|
| VPC3 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 (VLAN 50) |
| VPC4 | eth0 ↔ SW2 Gi0/1 | 192.168.1.2/24 (VLAN 50) |
| SW1 ↔ SW2 | Gi0/1 ↔ Gi0/0 | Trunk |

---

## 1. 创建 VLAN（两台交换机）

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

## 2. 把连接 PC 的端口分配到 VLAN 50

```
SW1(config)#interface g0/0
SW1(config-if)#switchport access vlan 50
```
```
SW2(config)#interface g0/1
SW2(config-if)#switchport access vlan 50
```

> 现在只有 VLAN 50 一个，所以交换机之间的链路即使保持 access 也能通信。但当 VLAN 变成多个时，就必须使用 Trunk。

## 3. 配置 Trunk

### 3-1. 需要先确定封装方式的情况

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
```

**同时支持 802.1Q 和 ISL 的交换机**，默认封装是 `negotiate(Auto)`，直接输入 `mode trunk` 会被拒绝。要先指定封装方式。

```
SW1(config-if)#switchport trunk encapsulation ?
  dot1q      Interface uses only 802.1q trunking encapsulation when trunking
  isl        Interface uses only ISL trunking encapsulation when trunking
  negotiate  Device will negotiate trunking encapsulation with peer on interface
```

| 选项 | 含义 |
|---|---|
| `dot1q` | 只使用 802.1Q（标准） |
| `isl` | 只使用 ISL（Cisco 私有） |
| `negotiate` | 与对端协商（默认） |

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

封装已变为 `dot1q`，但模式仍是 `dynamic auto`，所以实际上仍以 access 运行。

> 只支持 802.1Q 的交换机（例：Catalyst 2960）根本没有 `switchport trunk encapsulation` 命令，直接使用 `switchport mode trunk` 即可。

### 3-2. 改为 Trunk 模式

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

`Operational Mode: trunk`、`Operational Trunking Encapsulation: dot1q` → Trunk 工作正常。

## 4. 验证

### 4-1. Ping

```
VPC3> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=3.364 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=2.847 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.015 ms
```

### 4-2. `show vlan` 中看不到 Trunk 端口

```
SW2#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/1
```

列表中没有 Gi0/0（Trunk）。这是正常的，**因为 `show vlan` 只显示 Access 端口**。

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

| 项目 | 含义 |
|---|---|
| `Mode: on` / `Status: trunking` | 正以 Trunk 运行 |
| `Encapsulation: 802.1q` | 正在使用的 Trunk 协议 |
| `Native vlan: 1` | 不加标签传送的 Native VLAN |
| `Vlans allowed on trunk: 1-4094` | 该 Trunk 允许的 VLAN（默认：全部） |
| `allowed and active` | 既被允许又实际存在于交换机上的 VLAN → 1、50 |
| `spanning tree forwarding state` | 在 STP 中处于转发状态的 VLAN |

---

## 5. 交换机端口模式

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

| 模式 | 行为 |
|---|---|
| `access` | 无条件为 Access |
| `trunk` | 无条件为 Trunk |
| `dynamic auto` | **被动**。对端想成为 Trunk 就成为 Trunk，否则为 Access |
| `dynamic desirable` | **主动**。主动请求成为 Trunk |

`dynamic` 模式通过 **DTP（Dynamic Trunking Protocol）** 与对端交换机协商，自动决定 Access/Trunk。实验交换机的默认值是 `dynamic auto`。

## 6. 各模式组合的结果（SW1 Gi0/0 ↔ SW2 Gi0/0）

实验中验证过的组合：

| SW1 | SW2 | 结果（Operational Mode） |
|---|---|---|
| dynamic auto | dynamic auto | **Access**：双方都只是等待 |
| dynamic desirable | dynamic desirable | **Trunk** |
| dynamic desirable | dynamic auto | **Trunk**：desirable 请求，auto 接受 |
| dynamic auto | trunk | **Trunk** |
| dynamic auto | access | **Access** |
| dynamic desirable | trunk | **Trunk** |
| access | trunk | ⚠️ 不一致：SW1 为 access，SW2 为 trunk |

### 完整组合表

| | **Trunk** | **Access** | **Dynamic Auto** | **Dynamic Desirable** |
|---|---|---|---|---|
| **Trunk** | Trunk | ⚠️ Limited | Trunk | Trunk |
| **Access** | ⚠️ Limited | Access | Access | Access |
| **Dynamic Auto** | Trunk | Access | Access | Trunk |
| **Dynamic Desirable** | Trunk | Access | Trunk | Trunk |

> **Limited** = 一端为 Access、另一端为 Trunk 的 **配置不一致** 状态。带标签和不带标签的帧混在一起，无法正常通信，防环协议 **Spanning Tree** 可能检测到这种情况并阻塞端口。实际工作中绝不能这样放着不管。

---

## 总结

- 在交换机之间传送多个 VLAN → **Trunk**
- 封装为自动的交换机先执行 `switchport trunk encapsulation dot1q`，再执行 `switchport mode trunk`
- `show vlan` 中看不到 Trunk 端口 → 用 **`show interfaces trunk`** 查看
- `dynamic auto` + `dynamic auto` = **Access**，只要有一端是 `desirable`/`trunk` 就是 **Trunk**
- Access ↔ Trunk 混用属于 **不一致** → 一定要让两端模式一致
- 实际工作中不要交给 DTP，**明确指定 `switchport mode trunk` / `access`** 更安全

# How to Configure VLANs

[English](../02-How-to-Configure-VLANs.md) | [한국어](02-How-to-Configure-VLANs.ko.md) | [日本語](02-How-to-Configure-VLANs.ja.md) | **简体中文** | [Español](02-How-to-Configure-VLANs.es.md) | [Français](02-How-to-Configure-VLANs.fr.md)

本文整理在 Cisco Catalyst 交换机上创建 VLAN，并把接口分配到所需 VLAN 的过程。

## 拓扑

![VLAN 配置实验拓扑](../images/vlan-config-topology.svg)

| 设备 | 接口 | IP |
|---|---|---|
| H1 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 |
| H2 | eth0 ↔ SW1 Gi0/1 | 192.168.1.2/24 |

H1 和 H2 位于同一子网（192.168.1.0/24）。

---

## 1. 查看默认 VLAN 状态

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

- **VLAN 1 是默认 VLAN**，所有活动端口一开始都属于 VLAN 1。
- 1002~1005 是用于 FDDI、Token Ring 的遗留 VLAN，既不能删除也不能使用。

> **VLAN 信息不会保存在 running-config / startup-config 中。**
> 它保存在闪存中的独立文件 **`vlan.dat`** 里。要清除 VLAN 信息，删除这个文件即可。
>
> ```
> Switch#delete flash:vlan.dat
> ```

## 2. 在默认状态下测试通信

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=2.163 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.094 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.265 ms
```

即使不做任何配置，两个端口都在 VLAN 1 中，所以 H1 ↔ H2 可以通信。

## 3. 创建 VLAN

```
Switch(config)#vlan 50
Switch(config-vlan)#name Computers
Switch(config-vlan)#exit
```

- 用 `vlan <编号>` 创建 VLAN
- `name` 是 **可选的**（这里是 `Computers`）

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
50   Computers                        active
```

VLAN 50 处于 **active** 状态，但还 **没有分配任何端口。**

## 4. 把接口分配到 VLAN

```
Switch(config)#interface g0/0
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 50
Switch(config-if)#exit
Switch(config)#interface g0/1
Switch(config-if)#sw mo ac
Switch(config-if)#sw ac vlan 50
```

| 命令 | 作用 |
|---|---|
| `switchport mode access` | 把端口固定为 **Access 模式**（只传送一个 VLAN） |
| `switchport access vlan 50` | 把该端口分配到 **VLAN 50** |

> 也可以简写成 `sw mo ac`、`sw ac vlan 50`。

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/0, Gi0/1
```

Gi0/0、Gi0/1 已离开 VLAN 1，移到了 **VLAN 50**。

## 5. 验证

### 5-1. Ping

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=1.182 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.101 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.577 ms
```

它们都在同一个 VLAN 50 中，所以通信正常。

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

| 项目 | 含义 |
|---|---|
| `Operational Mode: static access` | 实际以 **Access 模式** 运行 |
| `Negotiation of Trunking: Off` | DTP 协商已关闭（因为指定了 mode access） |
| `Access Mode VLAN: 50 (Computers)` | 该端口属于 **VLAN 50** |

Gi0/1 也可以得到同样的结果。

---

## 总结

- 所有端口默认属于 **VLAN 1**
- VLAN 信息不保存在配置中，而是保存在 **`flash:vlan.dat`** 中
- 创建：`vlan <ID>` →（可选）`name <名称>`
- 分配：`switchport mode access` → `switchport access vlan <ID>`
- 查看：`show vlan`、`show interfaces <if> switchport`
- 下一主题：在交换机之间传送多个 VLAN 的 **Trunk**

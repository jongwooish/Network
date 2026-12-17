# Static Route Configuration

[English](../08-Static-Route-Configuration.md) | [한국어](08-Static-Route-Configuration.ko.md) | [日本語](08-Static-Route-Configuration.ja.md) | **简体中文** | [Español](08-Static-Route-Configuration.es.md) | [Français](08-Static-Route-Configuration.fr.md)

上一篇 [AD Configuration](../../07-AD-Configuration/README/07-AD-Configuration.zh-CN.md) 修改了每种路由来源的管理距离。这一次回到最基础的部分，从头配置一条 **静态路由**。我们会告诉路由器如何到达它不认识的网络，并创建一条一次性负责其他所有目的地的 **默认路由**。

## 静态路由一览

| 项目 | 内容 |
| --- | --- |
| 命令格式 | `ip route <目的网络> <子网掩码> <下一跳 IP>` |
| 示例 | `ip route 2.2.2.0 255.255.255.0 192.168.12.2` |
| 默认路由 | `ip route 0.0.0.0 0.0.0.0 <下一跳 IP>`，匹配所有网络 |
| 路由表中的显示 | `S 2.2.2.0 [1/0] via 192.168.12.2`（AD 1，度量值 0） |
| 路由选择规则 | 多个条目匹配时，使用 **最具体（前缀最长）的条目** |
| 缺点 | 路由器一多，要配置的路由就多，链路故障时也无法自动绕行 |

---

## 1. 实验拓扑

网络有两个站点：总部（HQ）和分支机构（Branch）。

![Static route lab: HQ and Branch](../images/srt-topology.svg)

HQ 和 Branch 通过 192.168.12.0/24 链路相连，Branch 后面是 **2.2.2.0/24** 网络。目标是让 HQ 到达 2.2.2.0/24。

> 原文拓扑图中 Branch 连接 2.2.2.0/24 的接口标为 `Fa1/0`，但截图中的配置和路由表使用的是 `FastEthernet0/1`。本文的图以截图为准。

---

## 2. 配置接口

首先在 HQ 上进入特权模式，再进入配置模式。

```
HQ#en
HQ#conf t
```

为接口配置 IP 地址。别忘了用 `no shutdown` 启用接口。

```
HQ(config)#int f0/0
HQ(config-if)#ip add 192.168.12.1 255.255.255.0
HQ(config-if)#no shut
```

Branch 也用同样的方法配置 192.168.12.0/24 一侧的接口。

```
BRANCH>en
BRANCH#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BRANCH(config)#int f0/0
BRANCH(config-if)#ip add 192.168.12.2 255.255.255.0
BRANCH(config-if)#no shut
```

再配置 Branch 连接 2.2.2.0/24 一侧的接口。

```
BRANCH(config-if)#int f0/1
BRANCH(config-if)#ip add 2.2.2.2 255.255.255.0
BRANCH(config-if)#no shut
```

---

## 3. 查看路由表

用 `show ip route` 命令查看两台路由器的路由表。路由器根据这张表决定把 IP 数据包发往哪里。默认情况下，路由器 **只知道直连网络**。由于我们在接口上配置了 IP 地址和子网掩码，路由器也就知道该接口所属的网络地址。

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

```
BRANCH#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       2.2.2.0/24 is directly connected, FastEthernet0/1
L       2.2.2.2/32 is directly connected, FastEthernet0/1
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

- HQ 只知道 192.168.12.0/24。
- Branch 知道 192.168.12.0/24 和 2.2.2.0/24。

HQ 的路由表中没有 2.2.2.0/24 的条目，所以 HQ 不知道如何到达这个网络。我们 ping 一下看看。

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

ping 失败了。HQ 在路由表中找不到 2.2.2.0/24，于是 **丢弃** 了数据包。

---

## 4. 添加静态路由

我们用静态路由告诉 HQ 如何到达 2.2.2.0/24。使用的命令是 `ip route`。

```
HQ(config)#ip route 2.2.2.0 255.255.255.0 192.168.12.2
HQ(config)#
```

- `2.2.2.0` 是要到达的目的网络。
- `255.255.255.0` 是该网络的子网掩码。
- `192.168.12.2` 是下一跳，也就是 Branch 路由器的 IP 地址。

意思是："发往 2.2.2.0/24 的流量交给 192.168.12.2（Branch）"。再看一下路由表。

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/24 is subnetted, 1 subnets
S       2.2.2.0/24 [1/0] via 192.168.12.2
```

现在出现了 2.2.2.0/24 条目。前面的 `S` 表示静态路由，`[1/0]` 表示管理距离 1、度量值 0。再 ping 一次。

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/1 ms
```

这次成功了。总结一下：IP 数据包到达路由器时，路由器会在路由表中查找目的网络。找到就朝那个方向转发，找不到就丢弃数据包。

---

## 5. 默认路由

静态路由还有一个用处。现在 HQ 连接到了 ISP（互联网服务提供商）。

![Default route: everything unknown goes to the ISP](../images/srt-default-route.svg)

互联网上有数不清的网络。需要把它们全部放进路由表吗？完全不需要，一条 **默认路由** 就够了。

> 原文图中 HQ 连接 ISP 的接口标为 `Fa1/0`，但正文和截图使用的是 `FastEthernet0/1`。本文的图以截图为准。

先为 HQ 的 FastEthernet 0/1 配置 IP 地址。

```
HQ(config)#int f0/1
HQ(config-if)#ip add 1.2.3.2 255.255.255.0
HQ(config-if)#no shut
```

养成检查连通性的习惯很有好处。我们 ping 一下 ISP 路由器。

```
HQ#ping 1.2.3.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.2.3.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

可以到达 ISP。现在 HQ 只知道直连的 1.2.3.0/24。

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     1.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       1.2.3.0/24 is directly connected, FastEthernet0/1
```

为了访问互联网，我们配置一条默认路由。

```
HQ(config)#ip route 0.0.0.0 0.0.0.0 1.2.3.1
```

- 第一个 `0.0.0.0` 是网络地址，这里表示 **任意网络**。
- 第二个 `0.0.0.0` 是子网掩码，全为 0 表示 **任意子网掩码**。
- `1.2.3.1` 是下一跳，也就是 ISP 路由器的 IP 地址。

这条路由匹配所有网络，所以称为 **默认路由**。当路由器不知道数据包该发往哪里时，就交给 ISP，之后的转发由 ISP 负责。

---

## 6. 最具体的路由优先

路由器在路由表中 **总是使用最具体的匹配条目**。以下面这台路由器为例。

```
HQ#sh ip route static
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
S       192.168.1.0/24 [1/0] via 10.2.2.2
S       192.168.1.128/25 [1/0] via 10.3.3.2
```

目的地址为 **192.168.1.140** 的数据包到达时，会发往 10.2.2.2 还是 10.3.3.2？

![The most specific route wins](../images/srt-longest-match.svg)

两个条目都包含 192.168.1.140，但 **192.168.1.128/25** 更具体（前缀更长）。因此数据包会发往 **10.3.3.2**。

---

## 7. 静态路由的缺点

静态路由也有缺点。来看下面这个路由器和网络都更多的例子。

![Static routes do not scale](../images/srt-many-routers.svg)

要让所有路由器都能互相到达，就得配置大量静态路由。而且 **没有备份**：一条链路断开后，管理员必须手动修改静态路由，把流量改走别的方向。这样的网络更适合使用 **动态路由**。

---

## 总结

- 默认情况下路由器 **只知道直连网络**，对路由表中没有的目的地，会丢弃数据包。
- 静态路由：`ip route <网络> <掩码> <下一跳>`。在路由表中显示为 `S ... [1/0] via <下一跳>`。
- 默认路由：`ip route 0.0.0.0 0.0.0.0 <下一跳>`。它匹配所有网络，用来把所有未知目的地发往一个地方，例如 ISP。
- 多个条目匹配时，选择 **最具体（前缀最长）的条目**。例：对 192.168.1.140，/25 优先于 /24。
- 在路由器很多的网络中，静态路由配置量大，故障时也无法自动绕行，因此更适合 **动态路由**。

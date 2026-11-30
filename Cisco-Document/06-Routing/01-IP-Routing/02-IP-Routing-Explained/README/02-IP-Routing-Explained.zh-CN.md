# IP Routing Explained

[한국어](../02-IP-Routing-Explained.md) | [English](02-IP-Routing-Explained.en.md) | [日本語](02-IP-Routing-Explained.ja.md) | **简体中文** | [Español](02-IP-Routing-Explained.es.md) | [Français](02-IP-Routing-Explained.fr.md)

路由器实际转发 IP 数据包的过程称为 **IP 路由**。它与通过静态路由或动态路由协议“学习”网络路由无关，讲的是路由器把 IP 数据包从一个接口 **转发到另一个接口时所经历的步骤**。本文用一个例子带你走完所有步骤。路由器与路由的基础请参考 [Introduction to Routers and Routing](../../01-Introduction-to-Routers-and-Routing/README/01-Introduction-to-Routers-and-Routing.zh-CN.md)。

## 各设备所做的工作一览

| 设备 | 所做的工作 |
| --- | --- |
| H1（源） | 判断目的地是本地还是远程 → 在 ARP 表中查找默认网关的 MAC → 发送帧 |
| R1、R2（路由器） | 检查 FCS → 检查目的 MAC → 取出 IP 数据包 → 检查头部校验和 → 查找路由表 → TTL 减 1 并重新计算校验和 → 查找 ARP → 用新帧发送 |
| H2（目的） | 检查 FCS → 确认目的 MAC 和 IP 是自己的 → 根据 Protocol 字段交给传输层 |

---

## 1. 实验拓扑

使用下面的拓扑。有两台主机和两台路由器，H1 发给 H2 的 IP 数据包必须由 R1 和 R2 路由。

![Lab topology: H1 - R1 - R2 - H2 with IP and MAC addresses](../images/ip-routing/00-lab-topology.png)

| 设备 | 接口 | IP 地址 | MAC 地址 |
| --- | --- | --- | --- |
| H1 | Fa0 | 192.168.1.1 | 0030.A31C.B34A |
| R1 | Gi0/0 | 192.168.1.254 | 000D.BD08.6801 |
| R1 | Gi0/1 | 192.168.12.1 | 000D.BD08.6802 |
| R2 | Gi0/1 | 192.168.12.2 | 0001.63CE.8E02 |
| R2 | Gi0/0 | 192.168.2.254 | 0001.63CE.8E01 |
| H2 | Fa0 | 192.168.2.2 | 0003.E459.E0B6 |

> 原文 PDF 的第一张图和帧地址图使用的是教材拓扑的 MAC 地址（fa16.3e…）和接口（Gi0/1、Gi0/2），而说明和截图都基于这个实验拓扑。本文统一使用实验拓扑的地址。

---

## 2. H1：目的地是本地还是远程？

我们按设备一步一步来看。先看 H1。H1 创建一个源 IP 地址为自己（192.168.1.1）、目的地为 H2（192.168.2.2）的 IP 数据包。H1 问自己的第一个问题是：

> **目的地是本地还是远程？**

H1 通过查看自己的 IP 地址、子网掩码和目的 IP 地址来回答这个问题。

![ipconfig on H1](../images/ip-routing/01-h1-ipconfig.png)

H1 位于 192.168.1.0/24 网络，所以 192.168.1.1~254 范围内的 IP 地址都是本地的。目的地（192.168.2.2）在本地子网之外，因此必须使用 **默认网关**。

接着 H1 创建以太网帧，填入源 MAC 地址，然后问第二个问题：**我知道默认网关的目的 MAC 地址吗？** 它查看 ARP 表来寻找答案。

![arp -a on H1](../images/ip-routing/02-h1-arp.png)

H1 有 192.168.1.254 的 ARP 条目。如果没有，它会发送 ARP 请求。现在我们得到一个装着 IP 数据包、地址如下的以太网帧：

![Frame from H1 to R1](../images/ipr-addr-h1.svg)

这个帧将发往 R1。

---

## 3. R1：检查帧并取出数据包

以太网帧到达 R1。R1 要做的事情比主机多。它首先检查以太网帧的 **FCS（Frame Check Sequence）** 是否正确。

![Step 1 on the router: check the FCS](../images/ipr-frame-fcs.svg)

如果 FCS 不正确，帧会被立即丢弃。以太网没有错误恢复，错误恢复由传输层 TCP 等上层协议负责。

如果 FCS 正确，在以下任一情况下处理该帧：

- 目的 MAC 地址是路由器接口的地址
- 目的 MAC 地址是路由器接口所连子网的广播地址
- 目的 MAC 地址是路由器正在监听的组播地址

在这个例子中，目的 MAC 地址与 R1 的 GigabitEthernet 0/0 接口的 MAC 地址相同，所以处理该帧。从以太网帧中 **取出（de-encapsulate）** IP 数据包，帧则被丢弃。

![Extract the IP packet, discard the frame](../images/ipr-frame-decap.svg)

路由器现在查看 IP 数据包。它首先检查 **头部校验和** 是否正确。

![IP header: check the header checksum](../images/ipr-ip-checksum.svg)

如果头部校验和不正确，IP 数据包会被立即丢弃。网络层同样没有错误恢复，这也依靠上层完成。如果头部校验和正确，就继续查看 **目的 IP 地址**。

![IP header: look at the destination address](../images/ipr-ip-destination.svg)

---

## 4. R1：查找路由表与 TTL

R1 检查路由表中是否有匹配的条目。

```
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.254/32 is directly connected, GigabitEthernet0/0
S    192.168.2.0/24 [1/0] via 192.168.12.2
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.1/32 is directly connected, GigabitEthernet0/1
```

R1 通过 `S 192.168.2.0/24 [1/0] via 192.168.12.2` 条目知道如何到达 192.168.2.0/24 网络，下一跳（next hop）IP 地址是 192.168.12.2。接着它 **再次查找** 路由表，看是否知道如何到达 192.168.12.2。这称为 **递归路由（recursive routing）**。存在 `C 192.168.12.0/24` 条目，所以出接口是 GigabitEthernet 0/1。

在转发 IP 数据包之前还有一件事要做。由于我们在进行路由，必须把 **TTL（Time to Live）字段减 1**。R1 减少 TTL 后 IP 头部发生了变化，因此必须 **重新计算头部校验和**。

![IP header after R1: TTL decreased, new checksum](../images/ipr-ip-ttl.svg)

---

## 5. R1：查找 ARP 与新帧

完成后，R1 检查 ARP 表中是否有 192.168.12.2 的条目。

```
R1#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.1.1            81   0030.A31C.B34A  ARPA   GigabitEthernet0/0
Internet  192.168.1.254           -   000D.BD08.6801  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            -   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            0   0001.63CE.8E02  ARPA   GigabitEthernet0/1
```

没问题，ARP 表中有这个条目（`192.168.12.2 → 0001.63CE.8E02`）。如果没有，R1 会发送 ARP 请求来查找 192.168.12.2 的 MAC 地址。R1 创建一个 **新的以太网帧**，源地址是自己 GigabitEthernet 0/1 接口的 MAC 地址，目的地址是 R2 的 MAC 地址，并把 IP 数据包封装在这个帧中。

![Frame from R1 to R2](../images/ipr-addr-r1.svg)

这个帧将发往 R2。

---

## 6. R2：重复同样的步骤

以太网帧到达 R2。R2 和 R1 一样，先做以下事情：

- 检查以太网帧的 FCS。
- 取出 IP 数据包并丢弃帧。
- 检查 IP 头部校验和。
- 检查目的 IP 地址。

在路由表中找到如下条目：

```
R2#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.12.1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.254/32 is directly connected, GigabitEthernet0/0
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.2/32 is directly connected, GigabitEthernet0/1
```

192.168.2.0/24 网络 **直连** 在 R2 的 GigabitEthernet 0/0 接口上。R2 把 IP 数据包的 TTL 从 254 减为 253，重新计算 IP 头部校验和，然后查看 ARP 表，确认是否知道如何到达 192.168.2.2。

```
R2#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.2.2             0   0003.E459.E0B6  ARPA   GigabitEthernet0/0
Internet  192.168.2.254           -   0001.63CE.8E01  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            4   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            -   0001.63CE.8E02  ARPA   GigabitEthernet0/1
R2#
```

ARP 条目存在。创建新的以太网帧并封装 IP 数据包，地址如下：

![Frame from R2 to H2](../images/ipr-addr-r2.svg)

这个帧被转发给 H2。

---

## 7. H2：接收数据包

H2 收到以太网帧后会：

- 检查 FCS。
- 确认目的 MAC 地址是自己的 MAC 地址。
- 从帧中取出 IP 数据包。
- 确认 IP 数据包的目的地址是自己的 IP 地址。

然后 H2 查看 **Protocol 字段**，判断使用的是哪种传输层协议。接下来发生什么取决于传输层协议。

---

## 总结

- **IP 路由** 不是学习路由的过程，而是路由器把 IP 数据包从一个接口 **转发** 到另一个接口的过程。
- 主机先判断目的地是否在 **本地子网**。如果是本地，就在 ARP 表中查找目的 IP 的 MAC 地址；如果是 **远程**，就查找 **默认网关** 的 MAC 地址，并把它填入以太网帧的目的字段。
- 路由器收到帧后 **检查 FCS**（错误则丢弃），确认目的 MAC 是自己的 MAC、子网广播或正在监听的组播，然后 **取出 IP 数据包并丢弃帧**。
- 根据与目的 IP 匹配的路由表条目找到 **出接口和下一跳**（必要时递归查找），然后 **TTL 减 1 并重新计算头部校验和**。
- 在 **ARP 表** 中查找目的 IP 或下一跳 IP 的 MAC 地址，把数据包封装进 **新的以太网帧** 发送。MAC 地址每一跳都会变化，IP 地址保持不变。

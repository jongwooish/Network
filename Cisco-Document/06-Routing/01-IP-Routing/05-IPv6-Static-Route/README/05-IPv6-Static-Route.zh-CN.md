# IPv6 Static Route

[한국어](../05-IPv6-Static-Route.md) | [English](05-IPv6-Static-Route.en.md) | [日本語](05-IPv6-Static-Route.ja.md) | **简体中文** | [Español](05-IPv6-Static-Route.es.md) | [Français](05-IPv6-Static-Route.fr.md)

如果你会配置 IPv4 静态路由，那么 **IPv6 静态路由** 也不难。命令和语法几乎相同，只有少数几处不同。本文将实际配置所有类型的 IPv6 静态路由。只把特定流量发往不同下一跳的方法，请参阅上一篇 [Policy Based Routing (PBR)](../../04-Policy-Based-Routing-PBR/README/04-Policy-Based-Routing-PBR.zh-CN.md)。

## IPv6 静态路由一览

| 路由类型 | 目的地示例 | 命令格式 |
| --- | --- | --- |
| 前缀静态路由 | `2001:DB8:2:2::/64` | `ipv6 route 2001:db8:2:2::/64 <下一跳>` |
| 静态默认路由 | `::/0` | `ipv6 route ::/0 <下一跳>` |
| 静态主机路由 | `2001:DB8:2:2::2/128` | `ipv6 route 2001:db8:2:2::2/128 <下一跳>` |
| 浮动静态路由 | `2001:DB8:23:23::/64` | `ipv6 route <前缀> <下一跳> <AD>` |

| `<下一跳>` 类型 | 示例 | 条件 |
| --- | --- | --- |
| 出接口 | `s0/0/0` | 只在点对点接口上有效 |
| 全局单播地址 | `2001:db8:12:12::2` | 路由器通过路由表找出出接口 |
| 链路本地地址 | `s0/0/0 FE80::2E0:B0FF:FE0B:8801` | 必须同时指定出接口 |

---

## 1. 实验拓扑

我们使用下面的拓扑。

![IPv6 static route lab topology](../images/ipv6-topology.svg)

R1 和 R2 通过串行链路相连。R2 有一个环回接口，IPv6 地址为 **2001:DB8:2:2::2/64**。我们来看看 R1 能否到达这个地址。

下一跳可以用下面三种方式指定。这三种方式同样适用于后面所有的路由类型。

![Three ways to point an IPv6 static route at R2](../images/ipv6-next-hop-types.svg)

---

## 2. 前缀静态路由

先从最简单的例子开始：为想要到达的前缀 **2001:DB8:2:2::/64** 创建一条静态路由。

### 2-1. 出接口

和 IPv4 一样，可以把接口用作下一跳。但这只在 **点对点接口** 上有效。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: C - Connected, L - Local, S - Static, R - RIP, B - BGP
       U - Per-user Static route, M - MIPv6
       I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect
       O - OSPF intra, OI - OSPF inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2
       D - EIGRP, EX - EIGRP external
S   2001:DB8:2:2::/64 [1/0]
     via Serial0/0/0, directly connected
```

看看是否可用：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 6/7/8 ms
```

ping 成功了。

如果在 FastEthernet 接口上做同样的配置，路由器会接受命令，但 ping 会失败。**多路访问接口不能使用这种方法。**

### 2-2. 全局单播下一跳

除了出接口，也可以把 **全局单播地址** 指定为下一跳。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via 2001:DB8:12:12::2
```

看看是否可用：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

完全没有问题。

也可以用 **唯一本地地址（unique local address）** 代替全局单播地址，它相当于 IPv4 的私有地址。

### 2-3. 链路本地下一跳

IPv4 和 IPv6 的区别之一是，IPv6 会 **为每个接口生成链路本地地址**。RIPng、EIGRP、OSPFv3 等路由协议也把这些链路本地地址用作下一跳地址。我们来查看 R2 的链路本地地址。

```
R2#sh ipv6 int serial 0/0/0
Serial0/0/0 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::2E0:B0FF:FE0B:8801
```

把它用作下一跳。使用全局单播地址作为下一跳时，路由器可以查看路由表，判断该用哪个出接口。但使用链路本地地址时，路由器无法知道该用哪个接口，因此必须 **同时指定出接口和链路本地地址**。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

保险起见，ping 一下：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

没有问题。

---

## 3. 静态默认路由

和 IPv4 一样，也可以创建 **静态默认路由**。默认路由的地址全为 0（`::`），前缀长度为 `/0`，相当于 IPv4 的 `0.0.0.0/0`。我们把出接口、全局单播和链路本地地址三种方式都试一遍。

### 3-1. 出接口

首先是出接口：

```
R1(config)#ipv6 route ::/0 s0/0/0
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via Serial0/0/0, directly connected
```

ping 一下：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 3-2. 全局单播下一跳

这次用全局单播下一跳地址代替出接口：

```
R1(config)#ipv6 route ::/0 2001:db8:12:12::2
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via 2001:DB8:12:12::2
```

ping 一下：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

接着看下一种方式。

### 3-3. 链路本地下一跳

把全局单播下一跳地址换成链路本地地址：

```
R1(config)#ipv6 route ::/0 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

ping 一下：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

ping 成功了。

---

## 4. 静态主机路由

还可以为单个 IPv6 地址创建静态路由，这称为 **静态主机路由**。示例和前面相同，但这次创建的是 **2001:DB8:2:2::2/128** 条目，类似于 IPv4 中使用 `/32` 子网掩码。

### 4-1. 出接口

首先是出接口：

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via Serial0/0/0, directly connected
```

ping 一下：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-2. 全局单播下一跳

把全局单播地址用作下一跳：

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 2001:db8:12:12::2
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via 2001:DB8:12:12::2
```

ping 一下：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-3. 链路本地下一跳

最后，把链路本地地址用作下一跳：

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

R1 的路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

再 ping 一次：

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

---

## 5. 浮动静态路由

也可以配置 **浮动静态路由**。要测试它，需要再添加一台路由器。

![IPv6 floating static route: R3 primary, R2 backup](../images/ipv6-floating.svg)

拓扑中加入了 R3，并在 R2 和 R3 上配置了相同的环回地址（2001:DB8:23:23::23）。平时把 **R3 作为主路径**，当这条链路断开时改用 **R2**。

> 原文把环回地址描述为 `2001:DB8:23:23::23/128`，但截图中的静态路由和路由表使用的是 `2001:DB8:23:23::/64` 前缀。本文以截图为准。

让 R3 成为主路径的静态路由如下：

```
R1(config)#ipv6 route 2001:db8:23:23::/64 2001:db8:13:13::3
R1(config)#
```

### 5-1. 出接口

先试试出接口。静态路由如下：

```
R1(config)#ipv6 route 2001:db8:23:23::/64 s0/0/0 2
R1(config)#
```

注意命令末尾指定了 **管理距离（AD）2**。两个接口都正常时，R1 把所有流量发往 R3：

```
R1#sh ipv6 route
IPv6 Routing Table - 6 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
C   2001:DB8:13:13::/64 [0/0]
     via FastEthernet0/0, directly connected
L   2001:DB8:13:13::1/128 [0/0]
     via FastEthernet0/0, receive
S   2001:DB8:23:23::/64 [1/0]
     via 2001:DB8:13:13::3
```

可以看到默认管理距离为 **1**。为了测试浮动静态路由，我们 shut 掉 FastEthernet 0/0 接口：

```
R1(config)#int f0/0
R1(config-if)#shut
```

再看一下路由表：

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
S   2001:DB8:23:23::/64 [2/0]
     via Serial0/0/0, directly connected
```

现在 **通往 R2 的条目已被安装**。路由表中也能看到管理距离值 **2**。

### 5-2. 全局单播下一跳

也可以用全局单播地址代替出接口作为下一跳：

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2 2
```

此时路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via 2001:DB8:12:12::2
```

### 5-3. 链路本地下一跳

也可以把链路本地地址用作下一跳：

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:F7FF:FE41:3E01 2
R1(config)#
```

路由表如下：

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via FE80::2E0:F7FF:FE41:3E01, Serial0/0/0
```

> 原文中 5-2 和 5-3 截图的目的地是 `2001:DB8:2:2::/64` 而不是 `2001:DB8:23:23::/64`，链路本地地址也是 `FE80::2E0:F7FF:FE41:3E01`，而不是第 2 节看到的 `FE80::2E0:B0FF:FE0B:8801`。命令格式（下一跳后面加 AD 2）相同，因此截图按原样收录。

---

## 总结

- IPv6 静态路由的格式为 `ipv6 route <前缀>/<长度> <下一跳> [AD]`，与 IPv4 的 `ip route` 几乎相同。
- 路由类型：**前缀路由**（`/64`）、**默认路由**（`::/0`，即 IPv4 的 `0.0.0.0/0`）、**主机路由**（`/128`，即 IPv4 的 `/32`）、**浮动路由**（末尾指定 AD）。
- 只指定 **出接口** 的方法只在点对点接口上有效。在 FastEthernet 等多路访问接口上，命令能输入，但 ping 会失败。
- 使用 **全局单播**（或唯一本地）下一跳时，路由器通过路由表找出出接口。
- **链路本地** 下一跳无法说明它属于哪条链路，因此必须像 `s0/0/0 FE80::...` 这样 **同时指定出接口**。链路本地地址可用 `show ipv6 interface` 查看。
- 浮动静态路由的 AD 要比主路由（默认 1）更高，例如 `2`。主路由消失后，它会以 `[2/0]` 安装到路由表中。

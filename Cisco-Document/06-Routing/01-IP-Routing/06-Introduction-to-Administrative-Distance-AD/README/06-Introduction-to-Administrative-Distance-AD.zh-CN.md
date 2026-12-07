# Introduction to Administrative Distance (AD)

[한국어](../06-Introduction-to-Administrative-Distance-AD.md) | [English](06-Introduction-to-Administrative-Distance-AD.en.md) | [日本語](06-Introduction-to-Administrative-Distance-AD.ja.md) | **简体中文** | [Español](06-Introduction-to-Administrative-Distance-AD.es.md) | [Français](06-Introduction-to-Administrative-Distance-AD.fr.md)

**管理距离（Administrative Distance，AD）** 是很多学习 CCNA 的人觉得难以理解的路由概念。本文将简要说明管理距离是什么以及它如何工作。上一篇 [IPv6 Static Route](../../05-IPv6-Static-Route/README/05-IPv6-Static-Route.zh-CN.md) 中为浮动静态路由指定的 AD 值，正是这个管理距离。

## 管理距离一览

| 项目 | 内容 |
| --- | --- |
| 是什么 | 当多个来源（路由协议、静态路由等）都提供到同一目的地的路由时，用来决定信任哪一个的值 |
| 比较规则 | **越低越好。** AD 最低的路由会进入路由表 |
| 典型值 | 直连 0、静态路由 1、EIGRP 90、OSPF 110、RIP 120 |
| 查看位置 | `show ip route` 中方括号 `[AD/度量值]` 里前面的数字 |

---

## 1. 为什么需要管理距离

来看一个例子。网络中同时运行着 **OSPF 和 EIGRP** 两种路由协议，二者都向 R1 提供路由信息。

![Two routing protocols, one destination: which path?](../images/ad-two-protocols.svg)

- EIGRP 告诉 R1 沿上方路径发送 IP 数据包。
- OSPF 告诉 R1 沿下方路径发送 IP 数据包。

应该使用哪条路由信息？两条都用？用 OSPF？还是用 EIGRP？

当两种路由协议提供关于 **同一目的网络** 的信息时，必须选择其中一个，因为不可能同时向左又向右走。这时要看的就是 **管理距离（AD）**。

---

## 2. 管理距离列表

典型的管理距离值如下：

| 路由来源 | 管理距离 |
| --- | --- |
| Directly connected（直连） | 0 |
| Static route（静态路由） | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

**管理距离越低越好。**

- **直连路由** 的 AD 为 **0**。没有什么比直接连在路由器上的网络更可靠了，这很合理。
- **静态路由** 的 AD 为 **1**，非常低，因为它是管理员手动配置的。所以有时会用静态路由来"推翻"路由协议的决定。
- **EIGRP** 为 **90**，作为 Cisco 自己的路由协议，这可以理解。**OSPF** 为 **110**，**RIP** 为 **120**。

在上面的例子中，EIGRP 的 AD 90 低于（优于）OSPF 的 AD 110，因此 **EIGRP 提供的信息** 会进入路由表。

---

## 3. 在真实路由器上查看

我们在真实路由器上看看。拓扑如下：

![Administrative distance lab topology](../images/ad-topology.svg)

R1 同时连接 R2 和 R3。R1 的路由表如下：

```
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is not set

      2.0.0.0/24 is subnetted, 1 subnets
R        2.2.2.0 [120/1] via 192.168.12.2, 00:00:15, GigabitEthernet0/1
      3.0.0.0/24 is subnetted, 1 subnets
S        3.3.3.0 [1/0] via 192.168.13.3
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
```

R1 通过 **RIP** 学到了 **2.2.2.0/24**。方括号中是 `[120/1]`：**120 是管理距离**，**1 是度量值**。RIP 的度量值是跳数。

R1 还有一条通往 R3 的 **3.3.3.0/24** 静态路由。方括号中是 `[1/0]`：**1 是管理距离**，静态路由没有度量值，所以是 **0**。

![Reading the brackets in show ip route](../images/ad-brackets.svg)

---

## 总结

- 当多个来源提供同一目的地时，路由器会把 **管理距离（AD）最低** 的路由放入路由表。
- 典型值：**直连 0、静态路由 1、EIGRP 90、OSPF 110、RIP 120**。
- 静态路由的 AD 为 1，优先于路由协议学到的路由，因此可以用来推翻路由协议的决定。
- 当 OSPF 和 EIGRP 都提供同一目的地时，会选择 AD 更低的 **EIGRP（90）** 路由。
- 在 `show ip route` 中，如 `[120/1]`，方括号里前面的数字是 **AD**，后面的数字是 **度量值**。静态路由显示为 `[1/0]`。

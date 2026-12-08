# AD Configuration

[한국어](../07-AD-Configuration.md) | [English](07-AD-Configuration.en.md) | [日本語](07-AD-Configuration.ja.md) | **简体中文** | [Español](07-AD-Configuration.es.md) | [Français](07-AD-Configuration.fr.md)

上一篇 [Introduction to Administrative Distance (AD)](../../06-Introduction-to-Administrative-Distance-AD/README/06-Introduction-to-Administrative-Distance-AD.zh-CN.md) 介绍了什么是管理距离。管理距离并不是固定值，而是 **可以修改的值**。本文将用 `distance` 命令修改 EIGRP、OSPF 和 RIP 的管理距离。

## AD 配置一览

| 修改范围 | 命令（路由器配置模式） | 结果示例 |
| --- | --- | --- |
| 全部内部/外部 EIGRP | `distance eigrp <内部> <外部>` | `distance eigrp 90 160` → 外部 EIGRP 170 → 160 |
| 从特定邻居学到的路由 | `distance <AD> <源地址> <通配符>` | `distance 160 192.168.13.3 0.0.0.255` |
| 按 OSPF 路由类型 | `distance ospf external <AD> inter-area <AD> intra-area <AD>` | 外部 150、区域间 80、区域内 80 |
| 仅特定前缀 | `distance <AD> <源> <通配符> <ACL>` | 匹配 `MY_PREFIXES` 的 1.1.1.0/24 → 70 |

---

## 1. 回顾管理距离

当两个或更多来源提供关于同一前缀的信息时，必须选择使用哪一个。例如，要到达网络 X，OSPF 可能让你走"左边"，而 EIGRP 让你走"右边"。不能把网络 X 的两条路由都放进路由表。

管理距离就是用来解决这个问题的。当两个来源提供完全相同网络的信息时，就看管理距离来决定。各来源的默认值如下：

| Source | Administrative Distance |
| --- | --- |
| Directly connected | 0 |
| Static route | 1 |
| EIGRP summary | 5 |
| External BGP | 20 |
| EIGRP | 90 |
| IGRP | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| ODR | 160 |
| External EIGRP | 170 |
| Internal BGP | 200 |
| Unknown | 255 |

**越低越好。** EIGRP（90）的管理距离低于 OSPF（110），所以上面的例子中使用 EIGRP。

有两点需要记住：

- 管理距离 **只在本地路由器有效**，每台路由器可以不同。
- 管理距离 **可以修改**。

特别是在使用重分发（redistribution）时，有时必须修改管理距离。修改范围可以分为下面三类。

![Three ways to change administrative distance](../images/adcfg-scopes.svg)

---

## 2. 修改 EIGRP 管理距离

在 EIGRP 配置模式下，用 `distance eigrp` 命令可以全局修改 EIGRP 的管理距离。

![distance eigrp 90 160](../images/adcfg/01-eigrp-distance.png)

第一个值是 **内部 EIGRP**，第二个值是 **外部 EIGRP**。内部 EIGRP 保持 AD 90，外部 EIGRP 使用 **160** 代替默认的 170。

也可以指定源地址，只修改 **从特定邻居学到的路由** 的管理距离。

![distance 160 192.168.13.3 0.0.0.255](../images/adcfg/02-eigrp-distance-source.png)

可以在路由表中看到变化：

![show ip route eigrp: AD 160](../images/adcfg/03-eigrp-route-160.png)

在 R1 的路由表中，经由 192.168.13.3 学到的路由 AD 变成了 **160**。

> 原文说"R1 上的外部网络现在 AD 为 160"，但截图中的两条路由是内部 EIGRP（`D`），而不是外部（`D EX`）。这个结果符合 `distance 160 192.168.13.3 0.0.0.255` 命令，即从该邻居学到的所有路由的 AD 都被修改。

---

## 3. 修改 OSPF 管理距离

其他路由协议的管理距离也可以修改。OSPF 可以分别修改 **外部、区域间（inter-area）和区域内（intra-area）** 的管理距离。

![distance ospf external 150 inter-area 80 intra-area 80](../images/adcfg/04-ospf-distance.png)

本例将外部距离（类型 5 和类型 7 外部 LSA）设为 **150**，区域间距离设为 **80**，区域内距离设为 **80**。这样该路由器会优先使用 OSPF 信息，而不是 EIGRP（AD 90）。

---

## 4. 仅修改特定前缀

前面两个例子的缺点是会作用于 **所有前缀**。也可以只修改特定前缀的管理距离。

![distance 70 ... MY_PREFIXES + standard ACL](../images/adcfg/05-rip-distance-acl.png)

`distance` 命令搭配了名为 **MY_PREFIXES** 的标准访问列表。源 `0.0.0.0 255.255.255.255` 表示任意邻居，只有匹配该访问列表的网络（1.1.1.0/24）的 AD 会改为 **70**。我们来查看路由表：

![show ip route rip: AD 70](../images/adcfg/06-rip-route-70.png)

可以看到网络 1.1.1.0/24 的管理距离变成了 **70**。

---

## 总结

- 管理距离是 **每台路由器各自生效的本地值**，可以用 `distance` 命令修改。使用重分发时尤其需要。
- EIGRP：`distance eigrp <内部> <外部>` 修改内部（默认 90）和外部（默认 170）的值。
- `distance <AD> <源> <通配符>` 只修改从该来源（邻居）学到的路由的 AD。
- OSPF：`distance ospf external/inter-area/intra-area` 按路由类型修改 AD。降到 80 后会优先于 EIGRP（90）。
- 加上访问列表（`distance 70 0.0.0.0 255.255.255.255 MY_PREFIXES`）就能 **只修改特定前缀** 的 AD。
- 用 `show ip route` 中 `[AD/度量值]` 前面的数字确认结果。

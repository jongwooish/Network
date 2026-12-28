# Introduction to Route-Maps

[English](../10-Introduction-to-Route-Maps.md) | [한국어](10-Introduction-to-Route-Maps.ko.md) | [日本語](10-Introduction-to-Route-Maps.ja.md) | **简体中文** | [Español](10-Introduction-to-Route-Maps.es.md) | [Français](10-Introduction-to-Route-Maps.fr.md)

上一篇 [Prefix-List Configuration](../../09-Prefix-List-Configuration/README/09-Prefix-List-Configuration.zh-CN.md) 用前缀列表决定允许哪些路由。**路由映射（route-map）** 更进一步：它在 Cisco 设备上像一个 **"if-then" 程序**，检查匹配条件，匹配时还可以 **设置（set）** 某个值。本文先看路由映射的处理方式，然后在实验中试遍所有 permit/deny 组合，再一次匹配多个条件，最后用 `set` 修改度量值。

## 路由映射一览

| 项目 | 内容 |
| --- | --- |
| 是什么 | 有顺序的 `permit`/`deny` 语句列表，每条语句可以带 `match` 和 `set` 命令 |
| 工作逻辑 | 如果某条语句的 `match` 条件为真（IF），就执行它的动作和 `set` 命令（THEN） |
| 处理顺序 | 从序号最小的语句开始，第一条匹配的语句决定结果，都不匹配则 **隐式拒绝** |
| 没有 `match` 的语句 | 匹配一切 |
| match 示例 | 访问列表、前缀列表、BGP AS 路径、本地优先级、数据包长度等 |
| set 示例 | 度量值、下一跳、BGP weight/community、重分发标记、DSCP 等 |
| 用途 | 路由过滤、重分发、BGP 属性、策略路由、QoS 标记 |

---

## 1. 路由映射的工作方式

看几个典型用法，就能理解"if-then"的思路：

- 只通告部分 EIGRP 路由：如果前缀匹配访问列表，就通告它。
- 设置 BGP 属性：如果前缀匹配 192.168.0.0/24，就把本地优先级设为 500。
- 有选择地重分发：如果前缀匹配 192.168.4.0/24，就把它从 OSPF 重分发到 EIGRP。
- 策略路由：如果数据包长于 500 字节，就把下一跳改为 192.168.1.254。

可以把路由映射看作功能强得多的访问列表：除了前缀，它还能匹配很多其他条件，并且能修改值。

和访问列表一样，路由映射也是 permit 和 deny 语句的列表，从上往下检查。

![Route-map statements are checked top to bottom](../images/rmap-flow.svg)

- **匹配（match）**：执行这条语句的动作，不再检查剩下的语句。
- **不匹配（no match）**：继续检查下一条语句。
- 所有语句都不匹配时，末尾看不见的 **隐式拒绝（implicit deny）** 生效。

每条语句可以有一个或多个 **match 条件**。没有 match 条件的语句匹配一切。

![Each statement can have match conditions](../images/rmap-match.svg)

语句还可以用 **set** 命令修改某些内容。这就是"then"部分：如果 match 条件为真（IF），就设置某个值（THEN）。

![IF the statement matches, THEN set something](../images/rmap-set.svg)

---

## 2. 实验拓扑

我们使用两台运行 EIGRP 的路由器。

![Route-map lab topology](../images/rmap-topology.svg)

R1 有 4 个环回接口，并通过 EIGRP 通告它们。

![R1 interfaces](../images/rmap/01-r1-interfaces.png)

R2 学到了全部 4 个网络。

![R2 routing table before filtering](../images/rmap/02-r2-routes-before.png)

我们在 **R2** 的 `router eigrp 1` 下用 `distribute-list route-map <名称> in` 应用每个路由映射，因此它过滤的是 R2 从 R1 接收的路由。

> 原文说路由映射过滤的是"R1 通告给 R2"的网络，但 `distribute-list … in` 命令配置在 R2 的入方向上。它过滤的是 R2 从 R1 接收的路由，在 R2 路由表中看到的结果是一样的。

---

## 3. 创建路由映射

路由映射需要一个名称。第一个路由映射叫 TEST_1。

![route-map name and sequence](../images/rmap/03-route-map-name.png)

和访问列表一样，每条语句要么是 `permit`，要么是 `deny`。我们选择序号 10 的 `permit`。路由映射中最重要的命令是 `match` 和 `set`。

![Route-map configuration commands](../images/rmap/04-route-map-options.png)

`match` 提供了很多可以检查的条件。

![match options](../images/rmap/05-match-options.png)

我们想用访问列表作为条件，它位于 `match ip address` 下。这个命令接受访问列表或前缀列表。

![match ip address](../images/rmap/06-match-ip.png)

我们引用名为 R1_L0_PERMIT 的访问列表。

![match ip address R1_L0_PERMIT](../images/rmap/07-match-acl.png)

路由映射已经有了，但还不起任何作用：访问列表还没创建，路由映射也还没应用到任何地方。

---

## 4. route-map permit + access-list permit

创建一个允许 192.168.0.0/24 的访问列表。

![access-list R1_L0_PERMIT](../images/rmap/08-acl-r1-l0-permit.png)

然后把路由映射作为 distribute-list 应用到 EIGRP。

![distribute-list route-map TEST_1 in](../images/rmap/09-distribute-list-test1.png)

EIGRP 的一个好处是，应用 distribute-list 后会与邻居重新同步（resync），测试起来更快。

![EIGRP resync message](../images/rmap/10-eigrp-resync.png)

现在的配置如下：

![TEST_1 and R1_L0_PERMIT](../images/rmap/11-test1-config.png)

![R2 routing table with TEST_1](../images/rmap/12-test1-result.png)

只剩下 192.168.0.0/24。为什么？

- 路由映射有一条 permit 语句，用访问列表作为 match 条件。
- 访问列表只允许 192.168.0.0/24，所以这个网络匹配并被允许。
- 其他网络不匹配访问列表（隐式拒绝），所以也不匹配语句 10。
- 没有其他语句，于是它们被路由映射的隐式拒绝拦下。

---

## 5. route-map permit + access-list deny

这次路由映射语句仍是 permit，但使用带 deny 语句的访问列表。

![access-list R1_L0_DENY](../images/rmap/13-acl-r1-l0-deny.png)

![route-map TEST_2](../images/rmap/14-test2-route-map.png)

![distribute-list route-map TEST_2 in](../images/rmap/15-test2-apply.png)

![R2 routing table with TEST_2](../images/rmap/16-test2-result.png)

一条路由都没有。为什么？

- 路由映射有一条 permit 语句，用访问列表作为 match 条件。
- 访问列表拒绝 192.168.0.0/24，而且没有 permit 语句，所以隐式拒绝把其他一切也拒绝了。
- 没有任何内容匹配语句 10，所有网络都被路由映射的隐式拒绝拦下。

如果目标是只阻止 192.168.0.0/24、允许其他网络，就要在访问列表里加上 `permit any`。

> 原文这里写的是"只拒绝 192.168.0.0/32"，但截图中的访问列表是 192.168.0.0 0.0.0.255，即 192.168.0.0/24。

---

## 6. route-map deny + access-list permit

把路由映射反过来，使用 deny 语句。继续使用第一个访问列表。

![show access-lists R1_L0_PERMIT](../images/rmap/17-show-acl-permit.png)

![route-map TEST_3 deny 10](../images/rmap/18-test3-route-map.png)

![distribute-list route-map TEST_3 in](../images/rmap/19-test3-apply.png)

![R2 routing table with TEST_3](../images/rmap/20-test3-result.png)

又是空的。为什么？

- 只有一条 deny 语句，它匹配访问列表允许的内容。
- 访问列表匹配 192.168.0.0/24，所以这个网络匹配并被 **拒绝**。
- 其他网络不匹配访问列表，于是继续往下，但没有其他语句，被路由映射的隐式拒绝拦下。

要拒绝 192.168.0.0/24 而允许其他网络，就添加第二条 **不带任何 match 条件** 的语句。空语句匹配一切。

![route-map TEST_3 permit 20](../images/rmap/21-test3-permit-20.png)

![R2 routing table with TEST_3 fixed](../images/rmap/22-test3-result-fixed.png)

其余 3 个网络回来了。最终配置中，语句 10 拒绝 192.168.0.0/24，语句 20 允许其他一切。

![TEST_3 configuration](../images/rmap/23-test3-config.png)

---

## 7. route-map deny + access-list deny

这个组合常常让人困惑。我们使用带 deny 语句的访问列表，以及只有一条 deny 语句的路由映射。

![show access-lists R1_L0_DENY](../images/rmap/24-show-acl-deny.png)

![route-map TEST_4 deny 10](../images/rmap/25-test4-route-map.png)

![distribute-list route-map TEST_4 in](../images/rmap/26-test4-apply.png)

![R2 routing table with TEST_4](../images/rmap/27-test4-result.png)

还是什么都没有。为什么？

- 访问列表拒绝 192.168.0.0/24，并通过隐式拒绝拒绝其他一切。所以 **没有任何内容匹配** 语句 10。
- 不匹配就进入下一条语句，但没有下一条，所有网络都被路由映射的隐式拒绝拦下。

路由映射的 deny 加上访问列表的 deny 这种"双重否定"**不会** 变成匹配。为了证明这一点，给 TEST_4 加一条空的 permit 语句，所有网络就都通过了。

![R2 routing table with TEST_4 and an empty permit](../images/rmap/28-test4-with-permit.png)

> 原文这一步只有路由表，添加的语句本身没有截图。它是一条空的 permit 语句，例如 `route-map TEST_4 permit 20`。

按语句类型和是否匹配整理结果如下：

| 路由映射语句 | match 条件 | 结果 |
| --- | --- | --- |
| permit | 匹配 | 允许，不再检查其他语句 |
| permit | 不匹配 | 继续检查下一条语句 |
| deny | 匹配 | 拒绝，不再检查其他语句 |
| deny | 不匹配 | 继续检查下一条语句 |

![Four permit/deny combinations from the lab](../images/rmap-cases.svg)

---

## 8. 多个 match 条件

一条语句也可以匹配多个条件。为 R1 的两个环回接口创建访问列表。

![access-lists R1_L1_PERMIT and R1_L2_PERMIT](../images/rmap/29-multiple-acls.png)

在一条语句中同时引用两个访问列表。

![route-map MULTIPLE_MATCH](../images/rmap/30-multiple-match-route-map.png)

![distribute-list route-map MULTIPLE_MATCH in](../images/rmap/31-multiple-match-apply.png)

![R2 routing table with MULTIPLE_MATCH](../images/rmap/32-multiple-match-result.png)

访问列表匹配的 192.168.1.0/24 和 192.168.2.0/24 都出现在路由表中。继续之前，先删除 distribute-list。

![Removing the distribute-list](../images/rmap/33-remove-distribute-list.png)

---

## 9. set 动作

到目前为止，路由映射只是在匹配，算是一个花哨一点的访问列表。路由映射真正的威力在于 **set** 命令。

distribute-list 不能使用 `set`，所以换一个例子：把新的环回接口重分发到 EIGRP。在 R1 上创建 Loopback4 和匹配它的访问列表。

![R1 Loopback4 and access-list R1_L4](../images/rmap/34-r1-loopback4.png)

创建一个只有一条 permit 语句的路由映射，用这个访问列表作为 match 条件。

![route-map SET](../images/rmap/35-set-route-map.png)

`set` 有很多选项。

![set options](../images/rmap/36-set-options.png)

因为是重分发到 EIGRP，我们设置度量值。EIGRP 使用复合度量，所以要指定 **带宽、延迟、可靠性、负载和 MTU**。

![set metric options](../images/rmap/37-set-metric-options.png)

![set metric 1500 10 255 255 1500](../images/rmap/38-set-metric.png)

现在通过路由映射把直连网络重分发到 EIGRP。

![redistribute connected route-map SET](../images/rmap/39-redistribute.png)

![R2 routing table: metric 1709312](../images/rmap/40-r2-metric-before.png)

R2 以外部路由（`D EX`）学到 172.16.1.0/24，度量值来自我们的路由映射。为了证明是路由映射在起作用，修改一下这些值。

![set metric 15000 1000 100 100 1500](../images/rmap/41-set-metric-new.png)

![R2 routing table: metric 426752](../images/rmap/42-r2-metric-after.png)

度量值变了。和 match 条件一样，一条语句里也可以有多个 set 命令。

---

## 总结

- 路由映射是 Cisco IOS 的 **"if-then"** 工具：检查 `match` 条件，必要时用 `set` 设置值。
- 语句从序号最小的开始检查，第一条匹配的语句决定结果；都不匹配时 **隐式拒绝** 生效。
- 没有 `match` 的语句匹配一切。要放行其余路由，在末尾加一条空的 `permit` 语句。
- permit + 匹配 = 允许，deny + 匹配 = 拒绝，不匹配 = 下一条语句。路由映射和访问列表都是 deny **不算** 匹配。
- 一条语句可以有多个 match 条件和多个 set 命令。
- 路由映射用于过滤（`distribute-list route-map`）、重分发（`redistribute … route-map`，例如 `set metric`）、BGP 属性、策略路由和 DSCP 标记。

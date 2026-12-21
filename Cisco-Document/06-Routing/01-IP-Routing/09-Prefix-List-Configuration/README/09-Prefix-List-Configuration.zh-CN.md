# Prefix-List Configuration

[English](../09-Prefix-List-Configuration.md) | [한국어](09-Prefix-List-Configuration.ko.md) | [日本語](09-Prefix-List-Configuration.ja.md) | **简体中文** | [Español](09-Prefix-List-Configuration.es.md) | [Français](09-Prefix-List-Configuration.fr.md)

上一篇 [Static Route Configuration](../../08-Static-Route-Configuration/README/08-Static-Route-Configuration.zh-CN.md) 中，我们手动告诉路由器有哪些网络。开始动态学习路由后，经常需要 **过滤** 其中一部分。访问列表也能匹配地址，但很难写出"在 10.0.0.0 范围内、掩码在 /24 到 /28 之间"这样的条件。**前缀列表（prefix-list）** 一行就能做到。本文把前缀列表用作 EIGRP 路由过滤器，并逐步讲解 `ge` 和 `le` 运算符。

## 前缀列表一览

| 项目 | 内容 |
| --- | --- |
| 命令格式 | `ip prefix-list <名称> [seq <序号>] permit\|deny <网络>/<长度> [ge <n>] [le <n>]` |
| 两项检查 | ① 地址是否在 `<网络>/<长度>` 范围内 ② 路由的掩码长度是否符合 `ge`/`le` 条件 |
| `ge` / `le` | 前缀长度大于等于 / 小于等于（`/20` 及以上、`/19` 及以下等） |
| 没有 `ge`/`le` | 长度必须与写出的完全相同（`0.0.0.0/0` 只匹配默认路由） |
| 匹配全部 | `permit 0.0.0.0/0 le 32`（作用同 `permit ip any any`） |
| 用作路由过滤器（EIGRP） | 在 `router eigrp` 下使用 `distribute-list prefix <名称> in` |
| 列表末尾 | 未匹配的一切都被隐式 **拒绝（deny）** |

---

## 1. 实验拓扑

我们使用两台运行 EIGRP 的路由器。

![Prefix-list lab topology](../images/pfx-topology.svg)

R2 上有多个环回接口，把它们通过 EIGRP 通告出去，让 R1 有足够多的前缀可以过滤。R1 只通告连接 R2 的链路。

![R1 EIGRP configuration](../images/pfx/01-eigrp-r1.png)

![R2 EIGRP configuration](../images/pfx/02-eigrp-r2.png)

EIGRP 运行后，R1 学到了 R2 的全部 4 个环回网络。

![R1 routing table before filtering](../images/pfx/03-route-before.png)

---

## 2. 第一个前缀列表：拒绝一个网络

从简单的开始：只过滤 **172.16.1.0/24**，其他全部允许。

![prefix-list FILTERTHIS](../images/pfx/04-prefix-list-filterthis.png)

- 用 `ip prefix-list` 命令创建列表。它看起来有点像访问列表，但不写通配符掩码，而是写 **位数**（`/24`）。
- `seq 5` 拒绝 172.16.1.0/24。
- `seq 10` 允许 `0.0.0.0/0 le 32`，即掩码为 /32 及以下的所有网络，换句话说就是 **所有网络**。作用和访问列表中的 `permit ip any any` 相同。

接着在 R1 的 `router eigrp 12` 下用 `distribute-list prefix FILTERTHIS in` 把它应用到入方向的 EIGRP 路由上。

> 原文中应用过滤器的截图没有显示 `distribute-list` 命令，而是又显示了一遍两行 `ip prefix-list`。实际命令可以在后面用 `no distribute-list prefix FILTERTHIS in` 删除它时（第 3 节）看到。

![R1 routing table with FILTERTHIS](../images/pfx/05-route-filterthis.png)

172.16.1.0/24 不见了，其他网络仍然存在。

---

## 3. `le` 运算符

前缀列表真正的威力在于 **`ge`（大于等于）** 和 **`le`（小于等于）**。它们在地址范围之外，还会检查路由的 **前缀长度**。

![Reading a prefix-list entry: range + prefix length](../images/pfx-ge-le.svg)

以 `permit 10.0.0.0/8 le 19` 为例。路由在 10.0.0.0/8 范围内，**并且** 掩码为 /19 及以下时才被允许。

- 10.0.0.0/21 → 在范围内，但 /21 比 /19 长 → **拒绝**
- 10.0.0.0/17 → 在范围内，且 /17 不超过 /19 → **允许**

在路由器上试一试。先在 R2 上添加掩码各不相同的环回接口。

![R2 new loopbacks](../images/pfx/06-r2-new-loopbacks.png)

然后通过 EIGRP 通告它们。

![R2 advertises 10.0.0.0](../images/pfx/07-eigrp-r2-network-10.png)

从 R1 上删除之前的过滤器。

![Removing FILTERTHIS](../images/pfx/08-remove-filterthis.png)

现在 R1 能看到 172.16.0.0/16 和 10.0.0.0/8 范围内的所有网络。

![R1 routing table with all networks](../images/pfx/09-route-all-networks.png)

应用新的前缀列表 RENETEST：

![distribute-list prefix RENETEST in](../images/pfx/10-apply-renetest.png)

![R1 routing table with RENETEST](../images/pfx/11-route-renetest.png)

只剩下 4 条路由。再看一下前缀列表：

![show ip prefix-list RENETEST](../images/pfx/12-show-renetest.png)

- **172.16.0.0/16** 范围内的网络全部被过滤。列表没有允许它们，于是被隐式拒绝。
- **10.1.0.0/16、10.2.0.0/17、10.3.0.0/18、10.4.0.0/19** 被允许：在 10.0.0.0/8 内，且掩码不超过 /19。
- **10.5.0.0/20** 和 **10.6.0.0/21** 被过滤：在范围内，但掩码比 /19 长。

> 原文写的是"10.4.0.0/16 … /19 子网掩码"，但截图中的路由表显示为 **10.4.0.0/19**。本文以截图为准。

---

## 4. `ge` 运算符

这次是 `permit 10.0.0.0/8 ge 20`：在 10.0.0.0/8 范围内，**并且** 掩码为 /20 及以上。

- 10.55.55.0/25 → 在范围内，/25 不小于 /20 → **允许**
- 10.60.0.0/19 → 在范围内，但 /19 比 /20 短 → **拒绝**
- 192.168.12.0/25 → 掩码符合，但不在 10.0.0.0/8 内 → **拒绝**

创建 RENETEST2，删除旧过滤器后应用新的过滤器。

![RENETEST2 ge 20](../images/pfx/13-renetest2.png)

![R1 routing table with RENETEST2](../images/pfx/14-route-renetest2.png)

- 172.16.0.0/16 这次同样被过滤。
- 10.0.0.0/8 范围内掩码短于 /20 的网络被过滤。
- 只剩下 /20 及以上的 **10.5.0.0/20** 和 **10.6.0.0/21**。

---

## 5. 组合使用 `ge` 和 `le`

两个运算符可以一起使用。`permit 10.0.0.0/8 ge 16 le 18` 允许 10.0.0.0/8 范围内掩码为 **/16、/17 或 /18** 的网络。

- 10.22.0.0/18 → **允许**
- 10.55.0.0/26 → /26 不在 16~18 之间 → **拒绝**
- 10.4.4.0/14 → /14 不在 16~18 之间 → **拒绝**
- 192.168.12.0/18 → 掩码符合，但不在 10.0.0.0/8 内 → **拒绝**

![RENETEST3 ge 16 le 18](../images/pfx/15-renetest3.png)

![R1 routing table with RENETEST3](../images/pfx/16-route-renetest3.png)

只剩下 **10.1.0.0/16、10.2.0.0/17、10.3.0.0/18**。把三个过滤器放在一起比较：

![Which routes pass each prefix-list?](../images/pfx-results.svg)

---

## 6. 更多示例

只用一行就能写出非常灵活的条件。再多练习几个读法：

![CLASSB](../images/pfx/17-classb.png)

`128.0.0.0/2 ge 17`：/2 只检查前两位（`10`），因此代表整个 **B 类** 地址范围（128~191）。它允许掩码为 **/17 及以上** 的所有 B 类子网。

![ALL](../images/pfx/18-all.png)

`0.0.0.0/0 le 32`：范围是整个地址空间，掩码可以是 /32 以内的任意值，因此匹配 **所有网络**。

![DEFAULTROUTE](../images/pfx/19-default-route.png)

没有 `ge`、`le` 的 `0.0.0.0/0`：长度必须正好是 /0，因此 **只匹配默认路由**。

![CLASSA](../images/pfx/20-classa.png)

`0.0.0.0/1 le 27`：/1 只检查第一位（`0`），因此代表整个 **A 类** 地址范围（0~127）。它允许掩码为 **/27 及以下** 的所有 A 类子网。

熟悉前缀列表最好的办法，是在自己的路由器上配置几个前缀列表，每次都查看一下路由表。

---

## 总结

- 前缀列表检查两件事：**地址范围**（`网络/长度`）和路由的 **前缀长度**（`ge`/`le`）。
- `le n`：掩码 /n 及以下。`ge n`：掩码 /n 及以上。`ge a le b`：掩码在 /a~/b 之间。
- 没有 `ge`/`le` 时长度必须完全一致：`0.0.0.0/0` = 只有默认路由，`0.0.0.0/0 le 32` = 全部。
- 条目按 `seq` 顺序检查，都不匹配的会被 **隐式拒绝**。要放行其余路由，加上 `permit 0.0.0.0/0 le 32`。
- 用作 EIGRP 路由过滤器：`distribute-list prefix <名称> in`。用 `show ip prefix-list` 查看列表，用 `show ip route eigrp` 查看结果。

# Bidirectional Forwarding Detection (BFD)

[English](../11-Bidirectional-Forwarding-Detection-BFD.md) | [한국어](11-Bidirectional-Forwarding-Detection-BFD.ko.md) | [日本語](11-Bidirectional-Forwarding-Detection-BFD.ja.md) | **简体中文** | [Español](11-Bidirectional-Forwarding-Detection-BFD.es.md) | [Français](11-Bidirectional-Forwarding-Detection-BFD.fr.md)

上一篇 [Introduction to Route-Maps](../../10-Introduction-to-Route-Maps/README/10-Introduction-to-Route-Maps.zh-CN.md) 决定了接受哪些路由以及如何修改它们。作为 IP Routing 的最后一篇，本文讨论路由器 **多快** 能发现路径已经断开。每种路由协议都有自己检测邻居失效的方法（OSPF 用 hello 和 dead interval，EIGRP 用 hello 和 hold time），但它们都不是为亚秒级切换设计的。**BFD（Bidirectional Forwarding Detection，双向转发检测）** 是一个轻量级协议，唯一的任务就是在毫秒级检测链路故障并通知其他协议。本文在实验中比较有无 BFD 时的 OSPF。

## BFD 一览

| 项目 | 内容 |
| --- | --- |
| 是什么 | 独立于路由协议的快速链路故障检测机制 |
| 为什么快 | 报文可以由接口模块或线卡处理，控制平面开销小 |
| 使用者 | OSPF、EIGRP、BGP、HSRP、MPLS LDP 等用 BFD 代替自己的故障检测 |
| 模式 | 异步（Cisco 使用）、查询（Cisco 不支持），以及回声功能 |
| 接口命令 | `bfd interval <ms> min_rx <ms> multiplier <n>` |
| 在 OSPF 中启用 | 在 `router ospf` 下使用 `bfd all-interfaces` |
| 查看 | `show bfd neighbors [details]` |
| 实验结果 | 只用 OSPF：约 28 秒才断开邻居；OSPF + BFD：不到 1 秒 |

---

## 1. 为什么需要 BFD

VoIP 等实时流量需要快速收敛。OSPF 和 EIGRP 失去邻居后可以很快切换到其他路径，但要 **发现** 邻居已经不在，却需要很长时间。可以调小计时器（例如把 OSPF dead interval 设为 1 秒），但 hello 由控制平面处理，计时器太短会增加负担，而且切换仍需约 1 秒。

BFD 独立运行，与任何路由协议无关。BFD 运行起来后，其他协议可以向它 **注册**，依靠 BFD 而不是自己的 hello 来判断故障。

![BFD runs next to OSPF and watches the link](../images/bfd-concept.svg)

R1 和 R2 互相发送 BFD 控制报文，OSPF 照常发送自己的报文。链路故障时会这样：

![When BFD control packets stop, BFD tells OSPF](../images/bfd-failure.svg)

BFD 收不到控制报文后，判断链路已断开并通知 OSPF。OSPF 随即拆除邻居关系。

---

## 2. 工作模式

![BFD operating modes](../images/bfd-modes.svg)

- **异步模式（Asynchronous）**：类似 hello 和 hold time。BFD 持续发送控制报文，丢失若干个后会话断开。
- **查询模式（Demand）**：找到邻居后不再持续发送控制报文，只在需要时轮询。可达性需要用其他方法检查（例如接口计数器）。Cisco 不支持查询模式。
- **回声功能（Echo）**：可以与两种模式配合使用。发送方的回声报文由邻居原样返回，不做处理。收不回来，发送方就拆除会话。

---

## 3. 没有 BFD 的 OSPF

先看看只用 OSPF 需要多久。两台路由器通过交换机相连。

![Lab topology](../images/bfd/01-lab-topology.png)

配置就是普通的 OSPF：

![R1 OSPF configuration](../images/bfd/02-ospf-r1.png)

![R2 OSPF configuration](../images/bfd/03-ospf-r2.png)

现在断开 R1 与交换机之间的链路。

![Simulating a link failure](../images/bfd-link-failure.svg)

> 原文图中的端口标为 `Fa0/0`、`Fa0/1`、`Fa0/2`，但实验拓扑和截图使用的是 `Gi0/0`、`Gi0/1`、`Gi0/2`。本文的图以实验为准。

故障发生在 R1 与交换机之间，所以路由器自身的接口仍然是 up。它们只有在收不到 hello 后才会发现：

![R1: dead timer expired](../images/bfd/04-r1-dead-timer.png)

![R2: dead timer expired](../images/bfd/05-r2-dead-timer.png)

dead interval 到期后，各路由器才判定邻居 down（`Dead timer expired`）。实验中大约用了 **28 秒**。即使调小 OSPF 计时器，也仍需约 1 秒。

---

## 4. 使用 BFD 的 OSPF

现在在同样的路由器上启用 BFD。

![Lab topology with BFD](../images/bfd/06-lab-topology-bfd.png)

> 原文第二张拓扑截图把交换机标为 `SW2`，但它和前面是同一台交换机，后面的截图中显示为 `SW1`。

接口下的 `bfd` 命令有几个选项：

![bfd options](../images/bfd/07-bfd-options.png)

`echo` 用于开关回声功能，默认已开启，保持不变。`interval` 是 **发送** BFD 报文的间隔，类似 hello 计时器：

![bfd interval](../images/bfd/08-bfd-interval.png)

下一个值 `min_rx` 是我们 **期望从邻居收到** BFD 报文的间隔：

![bfd interval 50 min_rx](../images/bfd/09-bfd-min-rx.png)

最后一个值 `multiplier` 是会话断开前允许丢失的报文数，类似 dead interval：

![bfd interval 50 min_rx 50 multiplier](../images/bfd/10-bfd-multiplier.png)

两个间隔都用最小值（50 ms），multiplier 设为 3。

![bfd interval 50 min_rx 50 multiplier 3](../images/bfd-timers.svg)

![R1 BFD configuration](../images/bfd/11-bfd-r1.png)

R2 上配置同样的值：

![R2 BFD configuration](../images/bfd/12-bfd-r2.png)

BFD 已经运行，但 OSPF 还没有使用它。`bfd all-interfaces` 让 OSPF 在所有 OSPF 接口上向 BFD 注册：

![R1 OSPF bfd all-interfaces](../images/bfd/13-ospf-bfd-r1.png)

![R2 OSPF bfd all-interfaces](../images/bfd/14-ospf-bfd-r2.png)

从现在起，一旦 BFD 报告故障，OSPF 就会立即拆除邻居关系。

---

## 5. 验证

`show bfd neighbors` 提供简要概览：

![show bfd neighbors](../images/bfd/15-show-bfd-neighbors.png)

在 Gi0/0 上找到了邻居 192.168.12.2，会话状态为 **Up**。再看详细信息：

![show bfd neighbors details](../images/bfd/16-show-bfd-details.png)

- `Session state is UP and using echo function with 50 ms interval`：快速检测由回声报文负责。
- `Registered protocols: OSPF`：OSPF 正在使用这个会话。
- Rx/Tx 计数器显示收发了多少 BFD 报文。
- `MinTxInt` 和 `MinRxInt` 显示为 1000000 µs（1 秒）：回声功能开启时，回声报文每 50 ms 检查一次路径，因此 Cisco 会放慢控制报文的发送间隔。

---

## 6. 测试链路故障

再次关闭交换机上连接 R1 的端口。

![SW1 shutdown Gi0/1](../images/bfd/17-sw1-shutdown.png)

几乎立刻，两台路由器都出现以下消息：

![R1: BFD session down](../images/bfd/18-r1-bfd-down.png)

![R2: BFD session down](../images/bfd/19-r2-bfd-down.png)

BFD 会话因 `ECHO FAILURE` 断开，OSPF 以 **`Neighbor Down: BFD node down`** 断开邻居，全部在同一秒内完成。

![How long until the neighbor goes down?](../images/bfd-timeline.svg)

---

## 总结

- BFD 是一个轻量级协议，只负责在毫秒级检测链路故障，并通知已注册的协议。
- 它独立于路由协议运行；OSPF、EIGRP、BGP、HSRP、MPLS LDP 等可以用它代替自己的 hello。
- 模式：**异步**（持续发送控制报文，Cisco 使用）、**查询**（Cisco 不支持），以及 **回声** 功能（报文被环回，默认开启）。
- 接口：`bfd interval 50 min_rx 50 multiplier 3` → 保持时间约 150 ms。两端配置相同的值。
- OSPF：在 `router ospf` 下使用 `bfd all-interfaces`。用 `show bfd neighbors [details]` 查看（`Registered protocols: OSPF`）。
- 实验中只用 OSPF 约需 28 秒才断开邻居；使用 BFD 后在 1 秒内断开（`BFD node down`）。

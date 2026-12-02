# Policy Based Routing (PBR)

[한국어](../04-Policy-Based-Routing-PBR.md) | [English](04-Policy-Based-Routing-PBR.en.md) | [日本語](04-Policy-Based-Routing-PBR.ja.md) | **简体中文** | [Español](04-Policy-Based-Routing-PBR.es.md) | [Français](04-Policy-Based-Routing-PBR.fr.md)

使用 **策略路由（Policy Based Routing，PBR）** 可以 **更改** 符合特定条件的流量的 **下一跳 IP 地址**。当你只想让某类流量不按路由表转发时，这非常有用。本文介绍 PBR 的配置方法。路由的管理距离和备份路由请参考 [Floating Static Route](../../03-Floating-Static-Route/README/03-Floating-Static-Route.zh-CN.md)。

## PBR 配置要素一览

| 步骤 | 命令 | 作用 |
| --- | --- | --- |
| 1. 选择流量 | `ip access-list extended <名称>` | 用 ACL 指定要应用策略的流量 |
| 2. 创建策略 | `route-map <名称> permit <序号>` + `match ip address` + `set ip next-hop` | 修改与 ACL 匹配的流量的下一跳 |
| 3-a. 应用于经过的流量 | `ip policy route-map <名称>`（接口） | 应用于从该接口进入的流量 |
| 3-b. 应用于路由器自身流量 | `ip local policy route-map <名称>`（全局） | 应用于路由器自己发出的流量 |
| 验证 | `debug ip policy`、`show route-map` | 确认是否被策略路由以及匹配次数 |

---

## 1. 实验拓扑

使用的拓扑如下：

![PBR lab topology (OSPF on all routers)](../images/pbr-topology.svg)

所有路由器都配置了 OSPF。由于所有接口都是千兆，从 R1 到 4.4.4.4 的流量本来会在 R2 和 R3 之间 **负载均衡**。不过我修改了 R1 的 GigabitEthernet 0/3 接口的开销（cost），让所有流量都走 **R1 → R2 → R4**。为此需要在 R1 的 Gi0/3 接口上配置 `ip ospf cost 1000`。

来验证一下：

![show ip ospf interface Gi0/2 and Gi0/3 cost](../images/pbr/01-ospf-cost.png)

可以看到 Gi0/2 的 Cost 是 1，Gi0/3 的 Cost 增加到了 1000。从 H1 做一次 traceroute：

![trace 4.4.4.4 from H1](../images/pbr/02-h1-trace.png)

第二跳是 192.168.12.2（R2）。

---

## 2. 为什么需要 PBR？

现在假设我想用 R1 与 R3 之间的链路到达 4.4.4.4。可以修改 OSPF 度量值，但那会作用于 **所有流量**。如果只想让 **某些流量** 使用这条链路呢？

我们可以让大部分流量走 R1/R2 链路，只让特定流量走 R1/R3 链路。这非常有用。例如，假设 R1/R3 链路是为 VoIP 流量提供 QoS 的专用链路。

![Normal routing vs policy-based routing](../images/pbr-paths.svg)

这正是 **PBR（Policy Based Routing）** 能做到的事情。下面来看怎么做！

---

## 3. 对经过的流量应用 PBR

现在所有流量都发往 R2：

![show ip route | inc 4.4.4.4](../images/pbr/03-route-4444.png)

现在假设我们只想让 H1 发往 4.4.4.4 的 **ICMP 流量** 走 R1/R3 链路。方法如下：

![ip access-list extended ICMP_H1](../images/pbr/04-acl-icmp-h1.png)

首先创建一个匹配这些流量的 **访问列表**。接着创建 **route-map**：

![route-map PBR_H1 permit 10](../images/pbr/05-route-map-pbr-h1.png)

只要流量与访问列表匹配，就把下一跳改为 **192.168.13.3（R3）**。

最后启用它。应用在流量进入的接口（连接 H1 的 Gi0/1）上：

![ip policy route-map PBR_H1 on g0/1](../images/pbr/06-ip-policy.png)

---

## 4. 验证

看看是否生效。为了观察效果，在 R1 上启用 debug：

![debug ip policy](../images/pbr/07-debug-ip-policy.png)

现在从 H1 发送 ping：

![FIB policy match, PBR Counted, FIB policy routed](../images/pbr/08-debug-policy-routed.png)

如上所示，依次出现 `FIB policy match` → `PBR Counted` → `FIB policy routed`，数据包被 **策略路由到 192.168.13.3**。也可以查看 route-map 来确认：

![show route-map PBR_H1](../images/pbr/09-show-route-map.png)

`Policy routing matches: 7 packets, 686 bytes` 显示了匹配的数据包数量。

再试试不匹配访问列表的流量，例如 telnet：

![telnet 4.4.4.4 from H1](../images/pbr/10-telnet.png)

H1 可以连接，但没有被策略路由：

![FIB policy rejected(no match) - normal forwarding](../images/pbr/11-debug-normal-forwarding.png)

如上所示，这个 telnet 流量显示 `FIB policy rejected(no match) - normal forwarding`，即按 **正常路径** 路由。

---

## 5. 对路由器自身产生的流量应用 PBR

还有一点想介绍。在 PBR 中，**经过路由器的流量** 和 **路由器自己产生的流量** 处理方式不同。

上面的例子是经过路由器的流量。如果想对 R1 自己产生的流量做策略路由呢？启用时必须使用 **另一个命令**。先再创建一个访问列表和 route-map：

![ip access-list extended ICMP_R1](../images/pbr/12-acl-icmp-r1.png)

![route-map PBR_R1 permit 10](../images/pbr/13-route-map-pbr-r1.png)

上面的 route-map 会把 R1 发往 4.4.4.4 的所有流量（源地址为 192.168.12.1、192.168.13.1 的 ICMP）都送往 R3。要启用它需要另一个命令：

![ip local policy route-map PBR_R1](../images/pbr/14-ip-local-policy.png)

这次要使用 **`ip local policy`** 命令。来测试一下：

![ping 4.4.4.4 from R1: local policy routed to Gi0/3](../images/pbr/15-r1-ping-local-policy.png)

`s=192.168.12.1 (local)` 的流量出现 `policy match`，并从 GigabitEthernet0/3（192.168.13.3）发出。R1 的流量被策略路由了。

---

## 总结

- **PBR** 对与访问列表匹配的流量 **忽略全局路由表**，修改下一跳。非常适合把特定应用的流量送往另一条路径。
- 配置顺序：用 **ACL** 指定流量 → 在 **route-map** 中 `match ip address` + `set ip next-hop` → 启用。
- **经过路由器的流量**，在流量进入的接口上用 **`ip policy route-map`** 启用。
- **路由器自己产生的流量**，用全局命令 **`ip local policy route-map`** 启用。
- 验证：`debug ip policy`（policy match / policy routed / rejected(no match) - normal forwarding）、`show route-map`（Policy routing matches）。不匹配的流量按正常路由转发。

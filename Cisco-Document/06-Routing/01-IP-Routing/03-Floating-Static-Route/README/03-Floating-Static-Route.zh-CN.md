# Floating Static Route

[한국어](../03-Floating-Static-Route.md) | [English](03-Floating-Static-Route.en.md) | [日本語](03-Floating-Static-Route.ja.md) | **简体中文** | [Español](03-Floating-Static-Route.es.md) | [Français](03-Floating-Static-Route.fr.md)

静态路由（static route）的 **管理距离（administrative distance，AD）为 1**，非常低。所以路由器会优先选择静态路由，而不是通过动态路由协议学到的路由。如果想把静态路由用作 **备份路由**，就必须修改它的管理距离。这称为 **浮动静态路由（floating static route）**。本文介绍配置方法。路由器转发数据包的过程请参考 [IP Routing Explained](../../02-IP-Routing-Explained/README/02-IP-Routing-Explained.zh-CN.md)。

## 管理距离一览

| 路由 | 管理距离（AD） | 在本实验中的作用 |
| --- | --- | --- |
| 直连（connected） | 0 | — |
| 静态路由（默认） | 1 | 会把 RIP 路由挤掉 |
| RIP | 120 | 主路由（经 R2） |
| 静态路由（AD 设为 121） | 121 | 备份路由（经 R3） |

---

## 1. 实验拓扑

使用下面的拓扑。R1 可以经 R2 或 R3 到达 192.168.23.0/24 网络。

![Lab topology: R1, R2, R3 in a triangle](../images/floating-static/00-lab-topology.png)

本实验的目标如下：平时使用通过 RIP 学到的经 R2 的路由，当这条路由消失时，由经 R3 的静态路由接替。

![Floating static route as a backup](../images/fsr-backup.svg)

---

## 2. 配置 RIP

在 R1 和 R2 上配置 RIP，让 R1 能到达这个网络。

```
R1(config)#router rip
R1(config-router)#ver 2
R1(config-router)#no auto
R1(config-router)#network 192.168.12.0
R1(config-router)#
```

```
R2(config)#router rip
R2(config-router)#ver 2
R2(config-router)#no auto
R2(config-router)#network 192.168.12.0
R2(config-router)#network 192.168.23.0
R2(config-router)#
```

现在 R1 应该能经 R2 到达这个网络。

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:08, GigabitEthernet0/0
```

好了，R1 有了一条路由（`R`，AD 120）。如果想把 R3 用作备份呢？R3 没有运行任何路由协议，所以必须使用 **静态路由**。当路由器不归你管理时，就会出现这种情况。

---

## 3. 用默认 AD 配置静态路由会怎样？

创建一条经 R3 到 192.168.23.0/24 的静态路由。

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

这条静态路由能工作，但有一个问题。看看路由表：

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [1/0] via 192.168.13.3
```

由于管理距离更低（静态路由为 1），**RIP 路由不见了**。删除这条静态路由。

```
R1(config)#no ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

---

## 4. 指定 AD 的浮动静态路由

诀窍是在配置静态路由时 **一起指定 AD**。方法如下：

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 ?
  <1-255>  Distance metric for this route
  <cr>
```

RIP 的管理距离是 120，所以选一个比它大的数字，静态路由就会作为备份。我们试试 **121**。

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 121
R1(config)#
```

现在查看路由表：

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:14, GigabitEthernet0/0
```

**又在使用 RIP 条目了**。静态路由仍在看不见的地方待命。

---

## 5. 验证备份路由

来验证一下是不是这样。为了测试，把 R2 的接口（g0/0）shut 掉。

```
R2(config)#int g0/0
R2(config-if)#shut
```

RIP 是相当慢的路由协议，所以要等一会儿路由才会消失。过一会儿就能看到 R1 的路由表发生了变化。

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [121/0] via 192.168.13.3
```

终于，**浮动静态路由被安装到了路由表中**，显示的 AD 是 121。如果把 R2 的接口 no shut，RIP 路由会再次被安装。

---

## 总结

- 静态路由的默认 **AD 为 1**，直接添加会挤掉通过动态路由协议（如 AD 120 的 RIP）学到的路由。
- **浮动静态路由** 是 AD 设置得比主路由 **更高** 的静态路由：`ip route <网络> <掩码> <下一跳> <AD>`（例如 `... 192.168.13.3 121`）。
- 平时 AD 较低的路由（RIP）在路由表中，当它消失时，浮动静态路由以 `S ... [121/0]` 的形式被安装。原路由恢复后，它又退到后面。
- 可以作为动态路由学到的路由，或 AD 更低的其他静态路由的 **备份**。
- 验证命令：`show ip route | begin <网络>`。像 RIP 这样慢的协议，路由变化需要一些时间。

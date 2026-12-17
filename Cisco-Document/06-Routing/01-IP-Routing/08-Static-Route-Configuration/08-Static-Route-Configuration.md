# Static Route Configuration

**English** | [한국어](README/08-Static-Route-Configuration.ko.md) | [日本語](README/08-Static-Route-Configuration.ja.md) | [简体中文](README/08-Static-Route-Configuration.zh-CN.md) | [Español](README/08-Static-Route-Configuration.es.md) | [Français](README/08-Static-Route-Configuration.fr.md)

In the previous lesson, [AD Configuration](../07-AD-Configuration/07-AD-Configuration.md), we changed the administrative distance attached to each route source. This time we go back to the basics and build a **static route** from scratch. We tell a router how to reach a network it doesn't know, and then create a **default route** that takes care of every other destination at once.

## Static routes at a glance

| Item | Details |
| --- | --- |
| Command form | `ip route <destination network> <subnet mask> <next-hop IP>` |
| Example | `ip route 2.2.2.0 255.255.255.0 192.168.12.2` |
| Default route | `ip route 0.0.0.0 0.0.0.0 <next-hop IP>`, matches every network |
| In the routing table | `S 2.2.2.0 [1/0] via 192.168.12.2` (AD 1, metric 0) |
| Route selection rule | If several entries match, the **most specific (longest prefix)** one is used |
| Drawback | Many routers mean many routes to configure, and nothing reroutes automatically when a link fails |

---

## 1. Lab topology

The network has two sites: headquarters (HQ) and a branch office (Branch).

![Static route lab: HQ and Branch](images/srt-topology.svg)

HQ and Branch share the 192.168.12.0/24 link, and the **2.2.2.0/24** network sits behind Branch. Our goal is to let HQ reach 2.2.2.0/24.

> The original topology figure labels Branch's interface towards 2.2.2.0/24 as `Fa1/0`, but the configuration and routing tables in the captures use `FastEthernet0/1`. The figure in this lesson follows the captures.

---

## 2. Configuring the interfaces

On HQ, we first move to privileged mode and then into configuration mode.

```
HQ#en
HQ#conf t
```

Next we give the interface an IP address. Remember the `no shutdown` that brings the interface up.

```
HQ(config)#int f0/0
HQ(config-if)#ip add 192.168.12.1 255.255.255.0
HQ(config-if)#no shut
```

Branch gets the same treatment on its 192.168.12.0/24 interface.

```
BRANCH>en
BRANCH#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BRANCH(config)#int f0/0
BRANCH(config-if)#ip add 192.168.12.2 255.255.255.0
BRANCH(config-if)#no shut
```

We also configure Branch's interface on the 2.2.2.0/24 side.

```
BRANCH(config-if)#int f0/1
BRANCH(config-if)#ip add 2.2.2.2 255.255.255.0
BRANCH(config-if)#no shut
```

---

## 3. Checking the routing tables

The `show ip route` command shows the routing table of each router. This table is what a router consults to decide where an IP packet should go. Out of the box, a router only knows its **directly connected networks**: because we set an IP address and subnet mask on an interface, the router also knows the network that interface belongs to.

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

- HQ knows only 192.168.12.0/24.
- Branch knows 192.168.12.0/24 and 2.2.2.0/24.

HQ has no entry for 2.2.2.0/24, so it has no way to get there. Let's send a ping and see what happens.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

The ping fails. HQ looked for 2.2.2.0/24 in its routing table, found nothing, and **dropped** the packets.

---

## 4. Adding the static route

We'll use a static route to show HQ the way to 2.2.2.0/24. The command is `ip route`.

```
HQ(config)#ip route 2.2.2.0 255.255.255.0 192.168.12.2
HQ(config)#
```

- `2.2.2.0` is the destination network.
- `255.255.255.0` is that network's subnet mask.
- `192.168.12.2` is the next hop: the IP address of the Branch router.

In plain words: "send traffic for 2.2.2.0/24 to 192.168.12.2 (Branch)". Let's look at the routing table again.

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

The 2.2.2.0/24 entry is now there. The `S` in front marks a static route, and `[1/0]` means administrative distance 1 and metric 0. Let's repeat the ping.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/1 ms
```

This time it succeeds. To sum up: when an IP packet reaches a router, the router looks up the destination network in its routing table. If it finds a match, it forwards the packet in that direction; if not, the packet is dropped.

---

## 5. Default route

Static routes are useful in one more situation. Now HQ is connected to an ISP (Internet Service Provider).

![Default route: everything unknown goes to the ISP](images/srt-default-route.svg)

The Internet contains a huge number of networks. Do they all need to be in our routing table? Not at all: a single **default route** is enough.

> The original figure labels HQ's interface towards the ISP as `Fa1/0`, while the text and captures use `FastEthernet0/1`. The figure in this lesson follows the captures.

We start by giving HQ's FastEthernet 0/1 an IP address.

```
HQ(config)#int f0/1
HQ(config-if)#ip add 1.2.3.2 255.255.255.0
HQ(config-if)#no shut
```

Checking connectivity is a good habit. Let's ping the ISP router.

```
HQ#ping 1.2.3.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.2.3.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

The ISP is reachable. Right now HQ only knows the directly connected 1.2.3.0/24.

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

To reach the Internet, we configure a default route.

```
HQ(config)#ip route 0.0.0.0 0.0.0.0 1.2.3.1
```

- The first `0.0.0.0` is the network address, here meaning **any network**.
- The second `0.0.0.0` is the subnet mask; all zeros means **any subnet mask**.
- `1.2.3.1` is the next hop: the IP address of the ISP router.

Because this route matches every network, it is called a **default route**. Whenever the router has no better idea where a packet should go, it hands the packet to the ISP, and delivering it further becomes the ISP's job.

---

## 6. The most specific route wins

A router **always uses the most specific matching entry** in its routing table. Take the following router as an example.

```
HQ#sh ip route static
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
S       192.168.1.0/24 [1/0] via 10.2.2.2
S       192.168.1.128/25 [1/0] via 10.3.3.2
```

A packet arrives with destination **192.168.1.140**. Does it go to 10.2.2.2 or to 10.3.3.2?

![The most specific route wins](images/srt-longest-match.svg)

Both entries contain 192.168.1.140, but **192.168.1.128/25** is more specific (its prefix is longer). The packet is therefore sent to **10.3.3.2**.

---

## 7. The drawback of static routes

Static routes have a downside too. Consider this network with more routers and networks.

![Static routes do not scale](images/srt-many-routers.svg)

Making every router reach every network takes a lot of static routes. On top of that, there is **no backup**: when a link fails, an administrator has to edit the static routes by hand to send traffic another way. A network like this is a better fit for **dynamic routing**.

---

## Key points

- By default a router knows only its **directly connected networks**, and drops packets for destinations missing from its routing table.
- Static route: `ip route <network> <mask> <next hop>`. It shows up in the routing table as `S ... [1/0] via <next hop>`.
- Default route: `ip route 0.0.0.0 0.0.0.0 <next hop>`. It matches every network, so it sends all unknown destinations to one place, such as an ISP.
- When several entries match, the **most specific (longest prefix)** one is chosen. Example: for 192.168.1.140, the /25 wins over the /24.
- In networks with many routers, static routes mean a lot of configuration and no automatic rerouting after a failure, so **dynamic routing** is a better fit.

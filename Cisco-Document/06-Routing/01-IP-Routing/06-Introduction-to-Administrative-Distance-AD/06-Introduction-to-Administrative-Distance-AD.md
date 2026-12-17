# Introduction to Administrative Distance (AD)

**English** | [한국어](README/06-Introduction-to-Administrative-Distance-AD.ko.md) | [日本語](README/06-Introduction-to-Administrative-Distance-AD.ja.md) | [简体中文](README/06-Introduction-to-Administrative-Distance-AD.zh-CN.md) | [Español](README/06-Introduction-to-Administrative-Distance-AD.es.md) | [Français](README/06-Introduction-to-Administrative-Distance-AD.fr.md)

**Administrative distance (AD)** is a routing concept that many CCNA students find hard to grasp. In this short lesson I'll explain what administrative distance is and how it works. The AD value we gave the floating static route in the previous lesson, [IPv6 Static Route](../05-IPv6-Static-Route/05-IPv6-Static-Route.md), is exactly this administrative distance.

## Administrative distance at a glance

| Item | Details |
| --- | --- |
| What it is | A value that decides which source to trust when several sources (routing protocols, static routes, …) offer a route to the same destination |
| Comparison rule | **Lower is better.** The route with the lowest AD goes into the routing table |
| Typical values | Directly connected 0, static route 1, EIGRP 90, OSPF 110, RIP 120 |
| Where to see it | The first number in the brackets `[AD/metric]` of `show ip route` |

---

## 1. Why we need administrative distance

Here's an example. A network runs two routing protocols at the same time, **OSPF and EIGRP**, and both give routing information to R1.

![Two routing protocols, one destination: which path?](images/ad-two-protocols.svg)

- EIGRP tells R1 to send IP packets along the top path.
- OSPF tells R1 to send IP packets along the bottom path.

Which routing information should we use? Both? OSPF? EIGRP?

When two routing protocols give us information about the **same destination network**, we have to choose one, because you can't go left and right at the same time. The value we look at is the **administrative distance (AD)**.

---

## 2. The administrative distance list

These are the typical administrative distance values:

| Route source | Administrative distance |
| --- | --- |
| Directly connected | 0 |
| Static route | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

**The lower the administrative distance, the better.**

- A **directly connected route** has an AD of **0**. That makes sense: nothing is more certain than a network connected to the router itself.
- A **static route** has a very low AD of **1**, because it is something you configure by hand. That's why a static route is sometimes used to "overrule" a routing protocol's decision.
- **EIGRP** has **90**, which makes sense for Cisco's own routing protocol. **OSPF** has **110** and **RIP** has **120**.

In the example above, EIGRP's AD of 90 is lower (better) than OSPF's 110, so **the information from EIGRP** goes into the routing table.

---

## 3. Checking it on a real router

Let's look at a real router. This is the topology:

![Administrative distance lab topology](images/ad-topology.svg)

R1 is connected to both R2 and R3. Here's R1's routing table:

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

R1 learned **2.2.2.0/24** through **RIP**. Between the brackets we find `[120/1]`: **120 is the administrative distance** and **1 is the metric**. For RIP, the metric is the hop count.

R1 also has a static route for **3.3.3.0/24** towards R3. Between the brackets we find `[1/0]`: **1 is the administrative distance**, and since a static route has no metric, the metric is **0**.

![Reading the brackets in show ip route](images/ad-brackets.svg)

---

## Key points

- When several sources offer the same destination, the router puts the route with the **lowest administrative distance (AD)** into the routing table.
- Typical values: **directly connected 0, static route 1, EIGRP 90, OSPF 110, RIP 120**.
- With an AD of 1, a static route wins over routes learned by routing protocols, which is why it can overrule a routing protocol's decision.
- When OSPF and EIGRP both offer the same destination, the route from **EIGRP (90)**, with the lower AD, is chosen.
- In `show ip route`, as in `[120/1]`, the first number in the brackets is the **AD** and the second is the **metric**. A static route shows `[1/0]`.

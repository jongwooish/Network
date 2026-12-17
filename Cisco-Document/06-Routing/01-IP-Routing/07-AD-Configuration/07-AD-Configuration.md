# AD Configuration

**English** | [한국어](README/07-AD-Configuration.ko.md) | [日本語](README/07-AD-Configuration.ja.md) | [简体中文](README/07-AD-Configuration.zh-CN.md) | [Español](README/07-AD-Configuration.es.md) | [Français](README/07-AD-Configuration.fr.md)

In the previous lesson, [Introduction to Administrative Distance (AD)](../06-Introduction-to-Administrative-Distance-AD/06-Introduction-to-Administrative-Distance-AD.md), we saw what administrative distance is. Administrative distance is not a fixed value: **it can be changed**. In this lesson we'll use the `distance` command to change the administrative distance of EIGRP, OSPF and RIP.

## AD configuration at a glance

| Scope of the change | Command (router configuration mode) | Example result |
| --- | --- | --- |
| All internal/external EIGRP | `distance eigrp <internal> <external>` | `distance eigrp 90 160` → external EIGRP 170 → 160 |
| Routes learned from a specific neighbor | `distance <AD> <source address> <wildcard>` | `distance 160 192.168.13.3 0.0.0.255` |
| Per OSPF route type | `distance ospf external <AD> inter-area <AD> intra-area <AD>` | External 150, inter-area 80, intra-area 80 |
| Specific prefixes only | `distance <AD> <source> <wildcard> <ACL>` | 1.1.1.0/24 matching `MY_PREFIXES` → 70 |

---

## 1. Administrative distance revisited

When two or more sources give you information about the same prefix, you have to choose which information to use. For example, to reach network X, OSPF might tell you to go "left" while EIGRP tells you to go "right". You can't put both routes for network X in the routing table.

Administrative distance solves this. When two sources give us information about exactly the same network, we decide by looking at the administrative distance. These are the default values per source:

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

**Lower is better.** EIGRP (90) has a lower administrative distance than OSPF (110), so in the example above we use EIGRP.

Keep two things in mind:

- The administrative distance is **only local** and can be different on each router.
- The administrative distance **can be changed**.

Especially when we use redistribution, we sometimes have to change the administrative distance. The scope of the change falls into the three groups below.

![Three ways to change administrative distance](images/adcfg-scopes.svg)

---

## 2. Changing the EIGRP administrative distance

In EIGRP configuration mode, the `distance eigrp` command changes the administrative distance of EIGRP globally.

![distance eigrp 90 160](images/adcfg/01-eigrp-distance.png)

The first value is for **internal EIGRP** and the second for **external EIGRP**. Internal EIGRP keeps its AD of 90, and external EIGRP uses **160** instead of the default 170.

Alternatively, you can give a source address and change the administrative distance only for **routes learned from a specific neighbor**.

![distance 160 192.168.13.3 0.0.0.255](images/adcfg/02-eigrp-distance-source.png)

You can see the change in the routing table:

![show ip route eigrp: AD 160](images/adcfg/03-eigrp-route-160.png)

In R1's routing table, the routes learned through 192.168.13.3 now have an AD of **160**.

> The original text says that "the external networks on R1 now have an AD of 160", but both routes in the capture are internal EIGRP (`D`), not external (`D EX`). The result fits the `distance 160 192.168.13.3 0.0.0.255` command, which changes the AD of every route learned from that neighbor.

---

## 3. Changing the OSPF administrative distance

You can change the administrative distance of other routing protocols as well. For OSPF, you can change the **external, inter-area and intra-area** administrative distance separately.

![distance ospf external 150 inter-area 80 intra-area 80](images/adcfg/04-ospf-distance.png)

In this example the external distance (type 5 and type 7 external LSAs) is set to **150**, the inter-area distance to **80** and the intra-area distance to **80**. This router will now prefer OSPF information over EIGRP (AD 90).

---

## 4. Changing specific prefixes only

The downside of the two examples above is that they apply to **all prefixes**. You can also change the administrative distance for certain prefixes only.

![distance 70 ... MY_PREFIXES + standard ACL](images/adcfg/05-rip-distance-acl.png)

The `distance` command is combined with a standard access-list called **MY_PREFIXES**. The source `0.0.0.0 255.255.255.255` means any neighbor, and only networks that match this access-list (1.1.1.0/24) have their AD changed to **70**. Let's check the routing table:

![show ip route rip: AD 70](images/adcfg/06-rip-route-70.png)

The administrative distance of network 1.1.1.0/24 is now **70**.

---

## Key points

- Administrative distance is a **local value on each router** and can be changed with the `distance` command. This is especially needed with redistribution.
- EIGRP: `distance eigrp <internal> <external>` changes the internal (default 90) and external (default 170) values.
- `distance <AD> <source> <wildcard>` changes the AD only for routes learned from that source (neighbor).
- OSPF: `distance ospf external/inter-area/intra-area` changes the AD per route type. Lowered to 80, OSPF wins over EIGRP (90).
- Adding an access-list (`distance 70 0.0.0.0 255.255.255.255 MY_PREFIXES`) changes the AD of **specific prefixes only**.
- Check the result with the first number in `[AD/metric]` in `show ip route`.

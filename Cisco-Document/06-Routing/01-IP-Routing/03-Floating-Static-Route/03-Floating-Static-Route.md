# Floating Static Route

**English** | [한국어](README/03-Floating-Static-Route.ko.md) | [日本語](README/03-Floating-Static-Route.ja.md) | [简体中文](README/03-Floating-Static-Route.zh-CN.md) | [Español](README/03-Floating-Static-Route.es.md) | [Français](README/03-Floating-Static-Route.fr.md)

Static routes have a very low **administrative distance (AD) of 1**, which means your router prefers a static route over any route learned through a dynamic routing protocol. If we want to use a static route as a **backup route**, we have to change its administrative distance. This is called a **floating static route**. In this lesson, I'll show you how to configure it. For how a router forwards packets, see [IP Routing Explained](../02-IP-Routing-Explained/02-IP-Routing-Explained.md).

## Administrative distance at a glance

| Route | Administrative distance (AD) | Role in this lab |
| --- | --- | --- |
| Connected | 0 | — |
| Static route (default) | 1 | Pushes the RIP route out |
| RIP | 120 | Primary route (through R2) |
| Static route (AD set to 121) | 121 | Backup route (through R3) |

---

## 1. Lab topology

We'll use the following topology. R1 can use R2 or R3 to get to the 192.168.23.0/24 network.

![Lab topology: R1, R2, R3 in a triangle](images/floating-static/00-lab-topology.png)

Here is the goal of this lab: normally R1 uses the route through R2 learned by RIP, and when that route disappears, a static route through R3 takes over.

![Floating static route as a backup](images/fsr-backup.svg)

---

## 2. Configuring RIP

Let's configure R1 and R2 to use RIP so that R1 can reach this network.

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

R1 should now be able to reach this network through R2.

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:08, GigabitEthernet0/0
```

There we go, R1 has a route (`R`, AD 120). What if we want to use R3 as a backup? R3 is not running any routing protocols, so we have to use a **static route**. This can happen when the router is outside of your control.

---

## 3. What happens with a static route at the default AD?

Let's create a static route for 192.168.23.0/24 through R3.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

This static route works, but there's one catch. Check the routing table:

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [1/0] via 192.168.13.3
```

Because of the lower administrative distance (1 for a static route), **our RIP route is now gone**. Let's remove this static route.

```
R1(config)#no ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

---

## 4. A floating static route with its own AD

The trick is to **configure an AD together with** the static route. Here's how:

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 ?
  <1-255>  Distance metric for this route
  <cr>
```

The administrative distance of RIP is 120, so if we pick a higher number, our static route will be used as a backup. Let's try **121**.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 121
R1(config)#
```

When we now check the routing table:

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:14, GigabitEthernet0/0
```

The **RIP entry is used again**. The static route is still there, waiting behind the scenes.

---

## 5. Testing the backup route

Let's see if that is true. To test this, I'll shut R2's interface (g0/0).

```
R2(config)#int g0/0
R2(config-if)#shut
```

RIP is a pretty slow routing protocol, so you have to wait a while for the route to disappear. After a while, you'll see the changes in R1's routing table.

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [121/0] via 192.168.13.3
```

There it is: **the floating static route is now installed in the routing table**. It shows an AD of 121. If you no shut R2's interface, the RIP route is installed again.

---

## Key points

- A static route has a default **AD of 1**, so adding one as-is pushes out routes learned by dynamic routing protocols (such as RIP with AD 120).
- A **floating static route** is a static route with an AD **higher** than the primary route: `ip route <network> <mask> <next hop> <AD>` (for example `... 192.168.13.3 121`).
- Normally the route with the lower AD (RIP) is in the routing table; when it disappears, the floating static route is installed as `S ... [121/0]`. When the original route returns, it steps back again.
- You can use it as a **backup** for routes learned through dynamic routing protocols, or for other static routes with a lower AD.
- Verify with `show ip route | begin <network>`. With a slow protocol like RIP, it takes a while for the route to change.

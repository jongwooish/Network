# IPv6 Static Route

**English** | [한국어](README/05-IPv6-Static-Route.ko.md) | [日本語](README/05-IPv6-Static-Route.ja.md) | [简体中文](README/05-IPv6-Static-Route.zh-CN.md) | [Español](README/05-IPv6-Static-Route.es.md) | [Français](README/05-IPv6-Static-Route.fr.md)

If you know how to configure an IPv4 static route, **IPv6 static routes** will not be hard. The commands and syntax are almost the same, with only a few differences. In this lesson we will configure every type of IPv6 static route. To send only certain traffic to a different next hop, see the previous lesson, [Policy Based Routing (PBR)](../04-Policy-Based-Routing-PBR/04-Policy-Based-Routing-PBR.md).

## IPv6 static routes at a glance

| Route type | Example destination | Command form |
| --- | --- | --- |
| Static route for a prefix | `2001:DB8:2:2::/64` | `ipv6 route 2001:db8:2:2::/64 <next hop>` |
| Static default route | `::/0` | `ipv6 route ::/0 <next hop>` |
| Static host route | `2001:DB8:2:2::2/128` | `ipv6 route 2001:db8:2:2::2/128 <next hop>` |
| Floating static route | `2001:DB8:23:23::/64` | `ipv6 route <prefix> <next hop> <AD>` |

| `<next hop>` type | Example | Condition |
| --- | --- | --- |
| Outgoing interface | `s0/0/0` | Works only on point-to-point interfaces |
| Global unicast address | `2001:db8:12:12::2` | The router finds the exit interface in its routing table |
| Link-local address | `s0/0/0 FE80::2E0:B0FF:FE0B:8801` | The outgoing interface must be given as well |

---

## 1. Lab topology

We will use the following topology.

![IPv6 static route lab topology](images/ipv6-topology.svg)

R1 and R2 are connected with a serial link. R2 has a loopback interface with IPv6 address **2001:DB8:2:2::2/64**. Let's see whether R1 can reach this address.

The next hop can be given in the three ways below. All three work the same way for every route type that follows.

![Three ways to point an IPv6 static route at R2](images/ipv6-next-hop-types.svg)

---

## 2. Static route for a prefix

Let's start with the simplest example: a static route for the prefix we want to reach, **2001:DB8:2:2::/64**.

### 2-1. Outgoing interface

As with IPv4, you can use an interface as the next hop. This works only on **point-to-point interfaces**.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0
```

The routing table looks like this:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: C - Connected, L - Local, S - Static, R - RIP, B - BGP
       U - Per-user Static route, M - MIPv6
       I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect
       O - OSPF intra, OI - OSPF inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2
       D - EIGRP, EX - EIGRP external
S   2001:DB8:2:2::/64 [1/0]
     via Serial0/0/0, directly connected
```

Let's see if it works:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 6/7/8 ms
```

The ping works.

If you try the same thing with a FastEthernet interface, the router accepts the command but the ping fails. **You can't use this on multi-access interfaces.**

### 2-2. Global unicast next hop

Instead of an outgoing interface, you can also give a **global unicast address** as the next hop.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2
R1(config)#
```

The routing table looks like this:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via 2001:DB8:12:12::2
```

Let's see if it works:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

No problem at all.

Instead of a global unicast address you can also use a **unique local address**, the IPv6 equivalent of an IPv4 private address.

### 2-3. Link-local next hop

One difference between IPv4 and IPv6 is that IPv6 **creates a link-local address on every interface**. Routing protocols such as RIPng, EIGRP and OSPFv3 also use these link-local addresses as next-hop addresses. Let's check R2's link-local address.

```
R2#sh ipv6 int serial 0/0/0
Serial0/0/0 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::2E0:B0FF:FE0B:8801
```

Let's use it as the next hop. With a global unicast next hop, the router can look at its routing table to work out which outgoing interface to use. With a link-local address it has no way of knowing which interface to use, so you must give **both the outgoing interface and the link-local address**.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

The routing table looks like this:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Just to be sure, let's try a ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

No problems there.

---

## 3. Static default route

Just like IPv4, you can create a **static default route**. A default route is all zeros (`::`) with a prefix length of `/0`, the equivalent of `0.0.0.0/0` in IPv4. Let's try all three options: outgoing interface, global unicast and link-local address.

### 3-1. Outgoing interface

First, the outgoing interface:

```
R1(config)#ipv6 route ::/0 s0/0/0
R1(config)#
```

Here's the routing table:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via Serial0/0/0, directly connected
```

Let's try a ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 3-2. Global unicast next hop

This time let's use a global unicast next-hop address instead of the outgoing interface:

```
R1(config)#ipv6 route ::/0 2001:db8:12:12::2
R1(config)#
```

Here's the routing table:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via 2001:DB8:12:12::2
```

Let's try a ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

On to the next option.

### 3-3. Link-local next hop

Let's replace the global unicast next-hop address with a link-local address:

```
R1(config)#ipv6 route ::/0 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

Here's the routing table:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Let's try a ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

The ping works.

---

## 4. Static host route

You can also create a static route for a single IPv6 address. This is called a **static host route**. The examples are the same as before, but this time we create an entry for **2001:DB8:2:2::2/128**, which is like using a `/32` subnet mask in IPv4.

### 4-1. Outgoing interface

First, the outgoing interface:

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0
R1(config)#
```

Here's the routing table:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via Serial0/0/0, directly connected
```

Let's try a ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-2. Global unicast next hop

Let's use a global unicast address as the next hop:

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 2001:db8:12:12::2
R1(config)#
```

Here's the routing table:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via 2001:DB8:12:12::2
```

Let's try a ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-3. Link-local next hop

Finally, a link-local address as the next hop:

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

Here's R1's routing table:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Let's ping again:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

---

## 5. Floating static route

You can also configure a **floating static route**. To test it we need one more router.

![IPv6 floating static route: R3 primary, R2 backup](images/ipv6-floating.svg)

R3 is added to the topology, and the same loopback address (2001:DB8:23:23::23) is configured on both R2 and R3. Normally **R3 is the primary path**; when that link goes down we want to use **R2**.

> The original text describes the loopback address as `2001:DB8:23:23::23/128`, but the static routes and routing tables in the captures use the `2001:DB8:23:23::/64` prefix. This lesson follows the captures.

This is the static route that makes R3 the primary path:

```
R1(config)#ipv6 route 2001:db8:23:23::/64 2001:db8:13:13::3
R1(config)#
```

### 5-1. Outgoing interface

Let's try the outgoing interface first. The static route looks like this:

```
R1(config)#ipv6 route 2001:db8:23:23::/64 s0/0/0 2
R1(config)#
```

Note the **administrative distance (AD) of 2** at the end of the command. With both interfaces up, R1 sends all traffic to R3:

```
R1#sh ipv6 route
IPv6 Routing Table - 6 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
C   2001:DB8:13:13::/64 [0/0]
     via FastEthernet0/0, directly connected
L   2001:DB8:13:13::1/128 [0/0]
     via FastEthernet0/0, receive
S   2001:DB8:23:23::/64 [1/0]
     via 2001:DB8:13:13::3
```

You can see that the default administrative distance is **1**. Let's shut the FastEthernet 0/0 interface to test the floating static route:

```
R1(config)#int f0/0
R1(config-if)#shut
```

Let's look at the routing table again:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
S   2001:DB8:23:23::/64 [2/0]
     via Serial0/0/0, directly connected
```

The **entry towards R2 is now installed**. You can also see the administrative distance value of **2** in the routing table.

### 5-2. Global unicast next hop

Instead of the outgoing interface, you can also use a global unicast address as the next hop:

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2 2
```

The routing table then looks like this:

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via 2001:DB8:12:12::2
```

### 5-3. Link-local next hop

Or use a link-local address as the next hop:

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:F7FF:FE41:3E01 2
R1(config)#
```

Here's the routing table:

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via FE80::2E0:F7FF:FE41:3E01, Serial0/0/0
```

> In the original, the 5-2 and 5-3 captures use `2001:DB8:2:2::/64` as the destination instead of `2001:DB8:23:23::/64`, and the link-local address is `FE80::2E0:F7FF:FE41:3E01` rather than the `FE80::2E0:B0FF:FE0B:8801` seen in section 2. The command form (AD 2 after the next hop) is the same, so the captures are shown as they are.

---

## Key points

- An IPv6 static route has the form `ipv6 route <prefix>/<length> <next hop> [AD]`, almost the same as IPv4 `ip route`.
- Route types: **prefix route** (`/64`), **default route** (`::/0`, IPv4 `0.0.0.0/0`), **host route** (`/128`, IPv4 `/32`) and **floating route** (AD at the end).
- Giving only an **outgoing interface** works only on point-to-point interfaces. On multi-access interfaces such as FastEthernet the command is accepted but the ping fails.
- With a **global unicast** (or unique local) next hop, the router finds the exit interface in its routing table.
- A **link-local** next hop does not tell the router which link it is on, so you must give the **outgoing interface as well**, as in `s0/0/0 FE80::...`. Check link-local addresses with `show ipv6 interface`.
- A floating static route has an AD higher than the primary route (default 1), for example `2`. When the primary route disappears it is installed as `[2/0]`.

# Policy Based Routing (PBR)

[한국어](../04-Policy-Based-Routing-PBR.md) | **English** | [日本語](04-Policy-Based-Routing-PBR.ja.md) | [简体中文](04-Policy-Based-Routing-PBR.zh-CN.md) | [Español](04-Policy-Based-Routing-PBR.es.md) | [Français](04-Policy-Based-Routing-PBR.fr.md)

**Policy Based Routing (PBR)** lets you **change the next hop IP address** for traffic that matches certain criteria. This is useful when you want to overrule your routing table for certain traffic types. In this lesson, I'll show you how to configure policy-based routing. For administrative distance and backup routes, see [Floating Static Route](../../03-Floating-Static-Route/README/03-Floating-Static-Route.en.md).

## PBR building blocks at a glance

| Step | Command | What it does |
| --- | --- | --- |
| 1. Select the traffic | `ip access-list extended <name>` | Defines with an ACL the traffic the policy applies to |
| 2. Build the policy | `route-map <name> permit <seq>` + `match ip address` + `set ip next-hop` | Changes the next hop for traffic that matches the ACL |
| 3-a. Apply to transit traffic | `ip policy route-map <name>` (interface) | Applies to traffic coming in on that interface |
| 3-b. Apply to router traffic | `ip local policy route-map <name>` (global) | Applies to traffic the router itself sends |
| Verify | `debug ip policy`, `show route-map` | Shows whether traffic is policy routed and how many packets match |

---

## 1. Lab topology

Here's the topology we will use:

![PBR lab topology (OSPF on all routers)](../images/pbr-topology.svg)

OSPF is configured on all routers. Since we use Gigabit interfaces everywhere, traffic from R1 to 4.4.4.4 would normally be **load balanced** between R2 and R3. However, I changed the cost on R1's GigabitEthernet 0/3 interface so that all traffic goes **R1 → R2 → R4**. To do this, configure `ip ospf cost 1000` on R1's Gi0/3 interface.

Let's verify this:

![show ip ospf interface Gi0/2 and Gi0/3 cost](../images/pbr/01-ospf-cost.png)

Gi0/2 has cost 1, and you can see the increased cost of 1000 on Gi0/3. Let's try a quick traceroute from H1:

![trace 4.4.4.4 from H1](../images/pbr/02-h1-trace.png)

The second hop is 192.168.12.2 (R2).

---

## 2. Why do we need PBR?

Now let's say I want to use the link between R1 and R3 to reach 4.4.4.4. I could influence the OSPF metric, but that applies to **all traffic**. What if I want to use this link **for certain traffic only**?

We could use the R1/R2 link for most of our traffic and the R1/R3 link only for certain traffic. This can be very useful. For example, imagine that the R1/R3 link is a dedicated link that offers QoS for VoIP traffic.

![Normal routing vs policy-based routing](../images/pbr-paths.svg)

This is something we can achieve with **PBR (Policy Based Routing)**. Let me show you how!

---

## 3. Applying PBR to transit traffic

Right now, all traffic is sent toward R2:

![show ip route | inc 4.4.4.4](../images/pbr/03-route-4444.png)

Now let's say we want **only ICMP traffic** from H1 to 4.4.4.4 to cross the R1/R3 link. Here's how to do this:

![ip access-list extended ICMP_H1](../images/pbr/04-acl-icmp-h1.png)

First, I create an **access-list** that matches the traffic. Next, we create a **route-map**:

![route-map PBR_H1 permit 10](../images/pbr/05-route-map-pbr-h1.png)

Whenever traffic matches the access-list, we change the next hop to **192.168.13.3 (R3)**.

Last but not least, let's activate it on the interface where the traffic comes in (Gi0/1, facing H1):

![ip policy route-map PBR_H1 on g0/1](../images/pbr/06-ip-policy.png)

---

## 4. Verifying

Let's see if it works. To see it in action, I'll enable a debug on R1:

![debug ip policy](../images/pbr/07-debug-ip-policy.png)

Now let's send a ping from H1:

![FIB policy match, PBR Counted, FIB policy routed](../images/pbr/08-debug-policy-routed.png)

Above, you can see `FIB policy match` → `PBR Counted` → `FIB policy routed`: the packet has been **policy routed toward 192.168.13.3**. We can also verify this by looking at the route-map:

![show route-map PBR_H1](../images/pbr/09-show-route-map.png)

`Policy routing matches: 7 packets, 686 bytes` shows how many packets matched.

Let's try some traffic that doesn't match our access-list, telnet for example:

![telnet 4.4.4.4 from H1](../images/pbr/10-telnet.png)

H1 can connect, but the traffic is not policy routed:

![FIB policy rejected(no match) - normal forwarding](../images/pbr/11-debug-normal-forwarding.png)

As you can see above, this telnet traffic gets `FIB policy rejected(no match) - normal forwarding`: it is routed using the **normal path**.

---

## 5. Applying PBR to traffic from the router

There is one more thing I'd like to show you. With policy-based routing, there is a difference between **traffic going through the router** and **traffic originating from the router**.

The example above was for traffic that went through our router. What if we want to policy route traffic that originates from R1? We have to use **another command** to activate it. First, we create another access-list and route-map:

![ip access-list extended ICMP_R1](../images/pbr/12-acl-icmp-r1.png)

![route-map PBR_R1 permit 10](../images/pbr/13-route-map-pbr-r1.png)

The route-map above redirects all traffic from R1 to 4.4.4.4 (ICMP from 192.168.12.1 and 192.168.13.1) toward R3. To activate it, we need another command:

![ip local policy route-map PBR_R1](../images/pbr/14-ip-local-policy.png)

This time, we need the **`ip local policy`** command. Let's test it:

![ping 4.4.4.4 from R1: local policy routed to Gi0/3](../images/pbr/15-r1-ping-local-policy.png)

Traffic from `s=192.168.12.1 (local)` gets a `policy match` and goes out GigabitEthernet0/3 (192.168.13.3). Great, our traffic from R1 is policy routed.

---

## Key points

- **PBR** lets you **overrule the global routing table** and change the next hop for traffic that matches an access-list. It's a great way to send traffic for certain applications along another path.
- Configuration order: select the traffic with an **ACL** → `match ip address` + `set ip next-hop` in a **route-map** → activate it.
- For **traffic going through the router**, activate it with **`ip policy route-map`** on the interface where the traffic comes in.
- For **traffic originating from the router**, activate it with the global **`ip local policy route-map`** command.
- Verify with `debug ip policy` (policy match / policy routed / rejected(no match) - normal forwarding) and `show route-map` (Policy routing matches). Traffic that doesn't match follows normal routing.

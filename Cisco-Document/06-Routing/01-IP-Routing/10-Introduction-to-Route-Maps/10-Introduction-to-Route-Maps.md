# Introduction to Route-Maps

**English** | [한국어](README/10-Introduction-to-Route-Maps.ko.md) | [日本語](README/10-Introduction-to-Route-Maps.ja.md) | [简体中文](README/10-Introduction-to-Route-Maps.zh-CN.md) | [Español](README/10-Introduction-to-Route-Maps.es.md) | [Français](README/10-Introduction-to-Route-Maps.fr.md)

In the previous lesson, [Prefix-List Configuration](../09-Prefix-List-Configuration/09-Prefix-List-Configuration.md), we used a prefix-list to decide which routes are allowed. A **route-map** goes one step further: it works like an **"if-then" program** on a Cisco device. It checks match conditions and, when they match, can also **set** a value. In this lesson we look at how route-maps are processed, then try every permit/deny combination in a lab, match several conditions at once and finally change a metric with `set`.

## Route-maps at a glance

| Item | Details |
| --- | --- |
| What it is | An ordered list of `permit`/`deny` statements, each with optional `match` and `set` commands |
| Logic | IF a statement's `match` conditions are true, THEN apply its action (and `set` commands) |
| Processing | Lowest sequence number first; the first matching statement wins; nothing matched → **implicit deny** |
| Statement with no `match` | Matches everything |
| Match examples | access-list, prefix-list, BGP AS path, local preference, packet length, … |
| Set examples | metric, next hop, BGP weight/community, redistribution tag, DSCP, … |
| Used for | Route filtering, redistribution, BGP attributes, policy-based routing, QoS marking |

---

## 1. How a route-map works

A few typical uses show the "if-then" idea:

- Advertise only some EIGRP routes: if a prefix matches an access-list, then advertise it.
- Set BGP attributes: if a prefix matches 192.168.0.0/24, then set the local preference to 500.
- Redistribute selectively: if a prefix matches 192.168.4.0/24, then redistribute it from OSPF into EIGRP.
- Policy-based routing: if a packet is longer than 500 bytes, then change its next hop to 192.168.1.254.

You can think of a route-map as a much more capable access-list: it can match on many things besides prefixes, and it can change values.

Like an access-list, a route-map is a list of permit and deny statements, checked from the top.

![Route-map statements are checked top to bottom](images/rmap-flow.svg)

- **Match**: the action of that statement is applied, and the remaining statements are not checked.
- **No match**: the router moves on to the next statement.
- If no statement matches, the invisible **implicit deny** at the end applies.

Each statement can have one or more **match conditions**. A statement without a match condition matches everything.

![Each statement can have match conditions](images/rmap-match.svg)

A statement can also change something with a **set** command. This is the "then" part: IF the match condition is true, THEN set something.

![IF the statement matches, THEN set something](images/rmap-set.svg)

---

## 2. Lab topology

We use two routers running EIGRP.

![Route-map lab topology](images/rmap-topology.svg)

R1 has four loopback interfaces and advertises them in EIGRP.

![R1 interfaces](images/rmap/01-r1-interfaces.png)

R2 has learned all four networks.

![R2 routing table before filtering](images/rmap/02-r2-routes-before.png)

We apply each route-map on **R2** with `distribute-list route-map <name> in` under `router eigrp 1`, so it filters the routes R2 accepts from R1.

> The original text says the route-maps filter the networks that "R1 advertises to R2", but the `distribute-list … in` command is configured inbound on R2. It filters what R2 accepts from R1, and the result in R2's routing table is the same.

---

## 3. Creating a route-map

A route-map needs a name. We call the first one TEST_1.

![route-map name and sequence](images/rmap/03-route-map-name.png)

Like an access-list, each statement is either `permit` or `deny`. We choose `permit` with sequence number 10. Inside the route-map, the most important commands are `match` and `set`.

![Route-map configuration commands](images/rmap/04-route-map-options.png)

`match` offers a long list of conditions.

![match options](images/rmap/05-match-options.png)

We want to match an access-list, which is under `match ip address`. This command accepts an access-list or a prefix-list.

![match ip address](images/rmap/06-match-ip.png)

We refer to an access-list called R1_L0_PERMIT.

![match ip address R1_L0_PERMIT](images/rmap/07-match-acl.png)

The route-map exists now, but it does nothing yet: the access-list is still missing, and the route-map isn't applied anywhere.

---

## 4. route-map permit + access-list permit

We create the access-list with a permit statement for 192.168.0.0/24.

![access-list R1_L0_PERMIT](images/rmap/08-acl-r1-l0-permit.png)

Then we attach the route-map to EIGRP as a distribute-list.

![distribute-list route-map TEST_1 in](images/rmap/09-distribute-list-test1.png)

A nice thing about EIGRP is that it resyncs with the neighbor when a distribute-list is applied, which speeds up testing.

![EIGRP resync message](images/rmap/10-eigrp-resync.png)

The configuration now looks like this:

![TEST_1 and R1_L0_PERMIT](images/rmap/11-test1-config.png)

![R2 routing table with TEST_1](images/rmap/12-test1-result.png)

Only 192.168.0.0/24 is left. Why?

- The route-map has one permit statement, with the access-list as its match condition.
- The access-list permits only 192.168.0.0/24, so that network matches and is permitted.
- The other networks don't match the access-list (its implicit deny), so they don't match statement 10.
- There is no other statement, so they hit the implicit deny of the route-map.

---

## 5. route-map permit + access-list deny

Now we keep the route-map statement as permit but use an access-list with a deny statement.

![access-list R1_L0_DENY](images/rmap/13-acl-r1-l0-deny.png)

![route-map TEST_2](images/rmap/14-test2-route-map.png)

![distribute-list route-map TEST_2 in](images/rmap/15-test2-apply.png)

![R2 routing table with TEST_2](images/rmap/16-test2-result.png)

No routes at all. Why?

- The route-map has one permit statement with the access-list as its match condition.
- The access-list denies 192.168.0.0/24, and has no permit statement, so its implicit deny denies everything else too.
- Nothing matches statement 10, so every network hits the implicit deny of the route-map.

If the goal was to block only 192.168.0.0/24 and allow the rest, the access-list needs an extra `permit any`.

> The original text says "deny only 192.168.0.0/32" here, but the access-list in the capture uses 192.168.0.0 0.0.0.255, which is 192.168.0.0/24.

---

## 6. route-map deny + access-list permit

Let's turn the route-map around and use a deny statement. We reuse the first access-list.

![show access-lists R1_L0_PERMIT](images/rmap/17-show-acl-permit.png)

![route-map TEST_3 deny 10](images/rmap/18-test3-route-map.png)

![distribute-list route-map TEST_3 in](images/rmap/19-test3-apply.png)

![R2 routing table with TEST_3](images/rmap/20-test3-result.png)

Empty again. Why?

- The only statement is a deny statement that matches everything the access-list permits.
- The access-list matches 192.168.0.0/24, so that network matches and is **denied**.
- The other networks don't match the access-list, so they move on, find no other statement and hit the implicit deny of the route-map.

To deny 192.168.0.0/24 but allow everything else, we add a second statement **without any match condition**. An empty statement matches everything.

![route-map TEST_3 permit 20](images/rmap/21-test3-permit-20.png)

![R2 routing table with TEST_3 fixed](images/rmap/22-test3-result-fixed.png)

The other three networks are back. The final configuration: statement 10 denies 192.168.0.0/24, and statement 20 permits everything else.

![TEST_3 configuration](images/rmap/23-test3-config.png)

---

## 7. route-map deny + access-list deny

This combination tends to confuse people. We use the access-list with the deny statement and a route-map with a single deny statement.

![show access-lists R1_L0_DENY](images/rmap/24-show-acl-deny.png)

![route-map TEST_4 deny 10](images/rmap/25-test4-route-map.png)

![distribute-list route-map TEST_4 in](images/rmap/26-test4-apply.png)

![R2 routing table with TEST_4](images/rmap/27-test4-result.png)

Nothing again. Why?

- The access-list denies 192.168.0.0/24 and, through its implicit deny, everything else too. So **nothing matches** statement 10.
- With no match, the router moves to the next statement. There isn't one, so every network hits the implicit deny of the route-map.

A "double negative" (deny in the route-map and deny in the access-list) does **not** turn into a match. To prove it, we add an empty permit statement to TEST_4, and every network passes.

![R2 routing table with TEST_4 and an empty permit](images/rmap/28-test4-with-permit.png)

> The original shows only the routing table for this step. The added statement itself is not captured; it is an empty permit statement such as `route-map TEST_4 permit 20`.

What happens with each combination of statement type and match result:

| Route-map statement | Match condition | Result |
| --- | --- | --- |
| permit | match | Permitted; no other statements are checked |
| permit | no match | Go on to the next statement |
| deny | match | Denied; no other statements are checked |
| deny | no match | Go on to the next statement |

![Four permit/deny combinations from the lab](images/rmap-cases.svg)

---

## 8. Multiple match conditions

A statement can match more than one condition. We create two access-lists for two of R1's loopbacks.

![access-lists R1_L1_PERMIT and R1_L2_PERMIT](images/rmap/29-multiple-acls.png)

One statement refers to both access-lists.

![route-map MULTIPLE_MATCH](images/rmap/30-multiple-match-route-map.png)

![distribute-list route-map MULTIPLE_MATCH in](images/rmap/31-multiple-match-apply.png)

![R2 routing table with MULTIPLE_MATCH](images/rmap/32-multiple-match-result.png)

Both networks matched by the access-lists, 192.168.1.0/24 and 192.168.2.0/24, appear in the routing table. Before moving on, we remove the distribute-list.

![Removing the distribute-list](images/rmap/33-remove-distribute-list.png)

---

## 9. Set action

So far our route-maps only matched things, which makes them little more than fancy access-lists. Their real strength is the **set** command.

A distribute-list can't use `set`, so we switch to another example: redistributing a new loopback into EIGRP. On R1 we create Loopback4 and an access-list that matches it.

![R1 Loopback4 and access-list R1_L4](images/rmap/34-r1-loopback4.png)

A route-map with one permit statement uses that access-list as its match condition.

![route-map SET](images/rmap/35-set-route-map.png)

`set` has many options.

![set options](images/rmap/36-set-options.png)

Because we redistribute into EIGRP, we set the metric. EIGRP uses a composite metric, so we give **bandwidth, delay, reliability, load and MTU**.

![set metric options](images/rmap/37-set-metric-options.png)

![set metric 1500 10 255 255 1500](images/rmap/38-set-metric.png)

Now we redistribute the connected networks into EIGRP through the route-map.

![redistribute connected route-map SET](images/rmap/39-redistribute.png)

![R2 routing table: metric 1709312](images/rmap/40-r2-metric-before.png)

R2 learns 172.16.1.0/24 as an external route (`D EX`) with the metric from our route-map. To prove that the route-map is doing this, we change the values.

![set metric 15000 1000 100 100 1500](images/rmap/41-set-metric-new.png)

![R2 routing table: metric 426752](images/rmap/42-r2-metric-after.png)

The metric has changed. Just like match conditions, a statement can also have several set commands.

---

## Key points

- A route-map is the **"if-then"** tool of Cisco IOS: check `match` conditions, then optionally `set` values.
- Statements are checked from the lowest sequence number. The first match decides; if nothing matches, the **implicit deny** applies.
- A statement without `match` matches everything. Use an empty `permit` statement at the end to let the rest through.
- permit + match = permitted, deny + match = denied, no match = next statement. A deny in both the route-map and the access-list is **not** a match.
- One statement can have several match conditions and several set commands.
- Route-maps are used for filtering (`distribute-list route-map`), redistribution (`redistribute … route-map`, e.g. `set metric`), BGP attributes, policy-based routing and DSCP marking.

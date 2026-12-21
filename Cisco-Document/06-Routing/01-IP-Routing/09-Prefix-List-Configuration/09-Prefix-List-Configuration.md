# Prefix-List Configuration

**English** | [한국어](README/09-Prefix-List-Configuration.ko.md) | [日本語](README/09-Prefix-List-Configuration.ja.md) | [简体中文](README/09-Prefix-List-Configuration.zh-CN.md) | [Español](README/09-Prefix-List-Configuration.es.md) | [Français](README/09-Prefix-List-Configuration.fr.md)

In the previous lesson, [Static Route Configuration](../08-Static-Route-Configuration/08-Static-Route-Configuration.md), we told a router about networks by hand. Once routes are learned dynamically, we often want to **filter** some of them. An access-list can match addresses, but it can't easily say "anything inside 10.0.0.0 with a mask between /24 and /28". A **prefix-list** can, in a single line. In this lesson we use prefix-lists as route filters in EIGRP and walk through the `ge` and `le` operators step by step.

## Prefix-lists at a glance

| Item | Details |
| --- | --- |
| Command form | `ip prefix-list <name> [seq <n>] permit\|deny <network>/<length> [ge <n>] [le <n>]` |
| Two checks | ① the address falls inside `<network>/<length>` ② the route's mask length matches `ge`/`le` |
| `ge` / `le` | Greater than or equal / less than or equal to a prefix length (`/20` and up, `/19` and down, …) |
| No `ge`/`le` | The prefix length must be exactly the one written (`0.0.0.0/0` matches only the default route) |
| Match everything | `permit 0.0.0.0/0 le 32` (like `permit ip any any`) |
| Apply as a route filter (EIGRP) | `distribute-list prefix <name> in` under `router eigrp` |
| End of the list | An implicit **deny** for everything not matched |

---

## 1. Lab topology

We use two routers running EIGRP.

![Prefix-list lab topology](images/pfx-topology.svg)

R2 has several loopback interfaces, and we advertise them in EIGRP so R1 has plenty of prefixes to filter. R1 only advertises the link to R2.

![R1 EIGRP configuration](images/pfx/01-eigrp-r1.png)

![R2 EIGRP configuration](images/pfx/02-eigrp-r2.png)

With EIGRP running, R1 learns all four loopback networks of R2.

![R1 routing table before filtering](images/pfx/03-route-before.png)

---

## 2. A first prefix-list: deny one network

Let's start simple: filter **172.16.1.0/24** and allow everything else.

![prefix-list FILTERTHIS](images/pfx/04-prefix-list-filterthis.png)

- The `ip prefix-list` command creates the list. It looks a little like an access-list, but instead of a wildcard mask we write the **number of bits** (`/24`).
- `seq 5` denies 172.16.1.0/24.
- `seq 10` permits `0.0.0.0/0 le 32`: any network with a mask of /32 or shorter, which means **every network**. It does the same job as `permit ip any any` in an access-list.

Next we apply it on R1 as an inbound EIGRP filter with `distribute-list prefix FILTERTHIS in` under `router eigrp 12`.

> In the original, the capture for applying the filter shows the two `ip prefix-list` lines again instead of the `distribute-list` command. The command itself appears later, when it is removed with `no distribute-list prefix FILTERTHIS in` (section 3).

![R1 routing table with FILTERTHIS](images/pfx/05-route-filterthis.png)

172.16.1.0/24 is gone and the other networks are still there.

---

## 3. The `le` operator

The real power of prefix-lists is in **`ge` (greater than or equal)** and **`le` (less than or equal)**. They check the **prefix length** of a route, on top of the address range.

![Reading a prefix-list entry: range + prefix length](images/pfx-ge-le.svg)

Take `permit 10.0.0.0/8 le 19`. A route is permitted when it is inside 10.0.0.0/8 **and** its mask is /19 or shorter.

- 10.0.0.0/21 → inside the range, but /21 is longer than /19 → **denied**
- 10.0.0.0/17 → inside the range and /17 is within /19 → **permitted**

Let's try it on the routers. First we add loopbacks with different masks on R2.

![R2 new loopbacks](images/pfx/06-r2-new-loopbacks.png)

And we advertise them in EIGRP.

![R2 advertises 10.0.0.0](images/pfx/07-eigrp-r2-network-10.png)

We remove the old filter from R1.

![Removing FILTERTHIS](images/pfx/08-remove-filterthis.png)

Now R1 sees every network in 172.16.0.0/16 and 10.0.0.0/8.

![R1 routing table with all networks](images/pfx/09-route-all-networks.png)

We apply the new prefix-list, RENETEST:

![distribute-list prefix RENETEST in](images/pfx/10-apply-renetest.png)

![R1 routing table with RENETEST](images/pfx/11-route-renetest.png)

Only four routes are left. Here is the prefix-list again:

![show ip prefix-list RENETEST](images/pfx/12-show-renetest.png)

- Everything in **172.16.0.0/16** is filtered: the list doesn't permit it, and the implicit deny catches it.
- **10.1.0.0/16, 10.2.0.0/17, 10.3.0.0/18, 10.4.0.0/19** are permitted: inside 10.0.0.0/8 and /19 or shorter.
- **10.5.0.0/20** and **10.6.0.0/21** are filtered: inside the range, but the mask is longer than /19.

> The original text says "10.4.0.0/16 … has a /19 subnet mask", but the routing table in the capture shows **10.4.0.0/19**. This lesson follows the capture.

---

## 4. The `ge` operator

Now `permit 10.0.0.0/8 ge 20`: inside 10.0.0.0/8 **and** a mask of /20 or longer.

- 10.55.55.0/25 → inside the range, /25 is /20 or longer → **permitted**
- 10.60.0.0/19 → inside the range, but /19 is shorter than /20 → **denied**
- 192.168.12.0/25 → the mask fits, but it is not inside 10.0.0.0/8 → **denied**

We create RENETEST2, remove the old filter and apply the new one.

![RENETEST2 ge 20](images/pfx/13-renetest2.png)

![R1 routing table with RENETEST2](images/pfx/14-route-renetest2.png)

- 172.16.0.0/16 is filtered again.
- Networks in 10.0.0.0/8 with a mask shorter than /20 are filtered.
- Only the ones with /20 or longer stay: **10.5.0.0/20** and **10.6.0.0/21**.

---

## 5. Combining `ge` and `le`

Both operators can be used together. `permit 10.0.0.0/8 ge 16 le 18` permits networks inside 10.0.0.0/8 with a mask of **/16, /17 or /18**.

- 10.22.0.0/18 → **permitted**
- 10.55.0.0/26 → /26 is outside 16–18 → **denied**
- 10.4.4.0/14 → /14 is outside 16–18 → **denied**
- 192.168.12.0/18 → the mask fits, but it is not inside 10.0.0.0/8 → **denied**

![RENETEST3 ge 16 le 18](images/pfx/15-renetest3.png)

![R1 routing table with RENETEST3](images/pfx/16-route-renetest3.png)

Only **10.1.0.0/16, 10.2.0.0/17 and 10.3.0.0/18** remain. The three filters side by side:

![Which routes pass each prefix-list?](images/pfx-results.svg)

---

## 6. More examples

One line is enough to describe very flexible conditions. A few more to practise reading:

![CLASSB](images/pfx/17-classb.png)

`128.0.0.0/2 ge 17`: /2 checks only the first two bits (`10`), which covers the whole **class B** range (128–191). It permits every class B subnet with a mask of **/17 or longer**.

![ALL](images/pfx/18-all.png)

`0.0.0.0/0 le 32`: the range is the whole address space and the mask can be anything up to /32, so it matches **all networks**.

![DEFAULTROUTE](images/pfx/19-default-route.png)

`0.0.0.0/0` without `ge` or `le`: the length must be exactly /0, so it matches **only the default route**.

![CLASSA](images/pfx/20-classa.png)

`0.0.0.0/1 le 27`: /1 checks only the first bit (`0`), which covers the whole **class A** range (0–127). It permits every class A subnet with a mask of **/27 or shorter**.

The best way to get comfortable is to configure a few prefix-lists on your own routers and check the routing table each time.

---

## Key points

- A prefix-list checks two things: the **address range** (`network/length`) and the **prefix length** of the route (`ge`/`le`).
- `le n`: mask /n or shorter. `ge n`: mask /n or longer. `ge a le b`: mask between /a and /b.
- Without `ge`/`le`, the length must match exactly: `0.0.0.0/0` = default route only, `0.0.0.0/0 le 32` = everything.
- Entries are checked in `seq` order, and anything not matched hits the **implicit deny**. Add `permit 0.0.0.0/0 le 32` to let the rest through.
- As an EIGRP route filter: `distribute-list prefix <name> in`. Check the list with `show ip prefix-list` and the result with `show ip route eigrp`.

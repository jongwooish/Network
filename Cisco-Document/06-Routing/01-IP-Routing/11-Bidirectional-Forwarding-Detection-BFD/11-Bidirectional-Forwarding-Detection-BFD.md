# Bidirectional Forwarding Detection (BFD)

**English** | [한국어](README/11-Bidirectional-Forwarding-Detection-BFD.ko.md) | [日本語](README/11-Bidirectional-Forwarding-Detection-BFD.ja.md) | [简体中文](README/11-Bidirectional-Forwarding-Detection-BFD.zh-CN.md) | [Español](README/11-Bidirectional-Forwarding-Detection-BFD.es.md) | [Français](README/11-Bidirectional-Forwarding-Detection-BFD.fr.md)

In the previous lesson, [Introduction to Route-Maps](../10-Introduction-to-Route-Maps/10-Introduction-to-Route-Maps.md), we decided which routes to accept and how to change them. This last IP Routing lesson is about **how fast** a router notices that a path is gone. Every routing protocol has its own way to detect a dead neighbor (OSPF uses hellos and a dead interval, EIGRP uses hellos and a hold time), but none of them was built for sub-second failover. **BFD (Bidirectional Forwarding Detection)** is a lightweight protocol whose only job is to detect link failures in milliseconds and tell other protocols about it. In this lesson we compare OSPF with and without BFD in a lab.

## BFD at a glance

| Item | Details |
| --- | --- |
| What it is | A fast, protocol-independent link failure detection mechanism |
| Why it is fast | Its packets can be handled by interface modules or line cards, with little control plane overhead |
| Clients | OSPF, EIGRP, BGP, HSRP, MPLS LDP, … use BFD instead of their own failure detection |
| Modes | Asynchronous (used by Cisco), demand (not supported by Cisco), plus the echo function |
| Interface command | `bfd interval <ms> min_rx <ms> multiplier <n>` |
| Enable for OSPF | `bfd all-interfaces` under `router ospf` |
| Verify | `show bfd neighbors [details]` |
| Lab result | OSPF alone: about 28 s to drop the neighbor; OSPF + BFD: less than 1 s |

---

## 1. Why BFD?

Real-time traffic such as VoIP needs fast convergence. OSPF and EIGRP can switch to another path quickly once they lose a neighbor, but it takes them a long time to **notice** that the neighbor is gone. Timers can be tuned (OSPF can use a one-second dead interval, for example), but hellos are processed by the control plane, so very short timers add load, and even then failover stays around a second.

BFD runs on its own, independent of any routing protocol. Once it is up, protocols can **register** with it and rely on BFD instead of their own hellos.

![BFD runs next to OSPF and watches the link](images/bfd-concept.svg)

R1 and R2 exchange BFD control packets, while OSPF keeps sending its own packets as before. When the link fails:

![When BFD control packets stop, BFD tells OSPF](images/bfd-failure.svg)

BFD stops receiving control packets, decides the link is down and reports it to OSPF. OSPF then tears down the neighbor adjacency right away.

---

## 2. Operating modes

![BFD operating modes](images/bfd-modes.svg)

- **Asynchronous mode**: works like hellos and a hold time. BFD keeps sending control packets, and when several are missed, the session goes down.
- **Demand mode**: once a neighbor is found, BFD stops sending control packets continuously and only polls when needed. Reachability has to be checked another way (for example, by interface counters). Cisco does not support demand mode.
- **Echo function**: can be used with either mode. The sender's echo packets are looped back by the neighbor without being processed. If they don't come back, the sender tears down the session.

---

## 3. OSPF without BFD

First we look at how long OSPF needs on its own. Two routers are connected through a switch.

![Lab topology](images/bfd/01-lab-topology.png)

The configuration is plain OSPF:

![R1 OSPF configuration](images/bfd/02-ospf-r1.png)

![R2 OSPF configuration](images/bfd/03-ospf-r2.png)

Now we break the link between R1 and the switch.

![Simulating a link failure](images/bfd-link-failure.svg)

> The original figure labels these ports `Fa0/0`, `Fa0/1` and `Fa0/2`, but the lab topology and captures use `Gi0/0`, `Gi0/1` and `Gi0/2`. The figure in this lesson follows the lab.

Because the failure is between R1 and the switch, the routers' own interfaces stay up. They only find out when hellos stop arriving:

![R1: dead timer expired](images/bfd/04-r1-dead-timer.png)

![R2: dead timer expired](images/bfd/05-r2-dead-timer.png)

Once the dead interval expires, each router declares the neighbor down (`Dead timer expired`). In the lab this took about **28 seconds**. Even with tuned OSPF timers, it would still take around a second.

---

## 4. OSPF with BFD

Now we enable BFD on the same routers.

![Lab topology with BFD](images/bfd/06-lab-topology-bfd.png)

> The second topology screenshot in the original names the switch `SW2`, but it is the same switch as before; the captures later use `SW1`.

The `bfd` interface command offers a few options:

![bfd options](images/bfd/07-bfd-options.png)

`echo` turns the echo function on or off; it is enabled by default, so we leave it. `interval` sets how often BFD packets are **sent**, much like a hello timer:

![bfd interval](images/bfd/08-bfd-interval.png)

The next value, `min_rx`, is how often we **expect to receive** a BFD packet from the neighbor:

![bfd interval 50 min_rx](images/bfd/09-bfd-min-rx.png)

The last value, `multiplier`, is the number of packets that may be missed before the session goes down, similar to a dead interval:

![bfd interval 50 min_rx 50 multiplier](images/bfd/10-bfd-multiplier.png)

We use the lowest interval (50 ms) for both values and a multiplier of 3.

![bfd interval 50 min_rx 50 multiplier 3](images/bfd-timers.svg)

![R1 BFD configuration](images/bfd/11-bfd-r1.png)

The same values go on R2:

![R2 BFD configuration](images/bfd/12-bfd-r2.png)

BFD is running now, but OSPF doesn't use it yet. `bfd all-interfaces` registers OSPF with BFD on every OSPF interface:

![R1 OSPF bfd all-interfaces](images/bfd/13-ospf-bfd-r1.png)

![R2 OSPF bfd all-interfaces](images/bfd/14-ospf-bfd-r2.png)

From now on, OSPF drops the adjacency as soon as BFD reports a failure.

---

## 5. Verification

`show bfd neighbors` gives a quick overview:

![show bfd neighbors](images/bfd/15-show-bfd-neighbors.png)

The neighbor 192.168.12.2 is found on Gi0/0 and the session is **Up**. More detail:

![show bfd neighbors details](images/bfd/16-show-bfd-details.png)

- `Session state is UP and using echo function with 50 ms interval`: the echo packets do the fast detection.
- `Registered protocols: OSPF`: OSPF is using this session.
- The Rx/Tx counters show how many BFD packets have been received and sent.
- `MinTxInt` and `MinRxInt` show 1000000 µs (1 s): while the echo function is active, Cisco slows down the control packets, because the echo packets already check the path every 50 ms.

---

## 6. Testing a link failure

We shut down the switch port toward R1 again.

![SW1 shutdown Gi0/1](images/bfd/17-sw1-shutdown.png)

Almost immediately, both routers log these messages:

![R1: BFD session down](images/bfd/18-r1-bfd-down.png)

![R2: BFD session down](images/bfd/19-r2-bfd-down.png)

The BFD session goes down with `ECHO FAILURE`, and OSPF drops the neighbor with **`Neighbor Down: BFD node down`**, all within the same second.

![How long until the neighbor goes down?](images/bfd-timeline.svg)

---

## Key points

- BFD is a lightweight protocol that only detects link failures, in milliseconds, and reports them to the protocols registered with it.
- It runs independently of routing protocols; OSPF, EIGRP, BGP, HSRP, MPLS LDP and others can use it instead of their own hellos.
- Modes: **asynchronous** (control packets all the time, used by Cisco), **demand** (not supported by Cisco), and the **echo** function (looped-back packets, on by default).
- Interface: `bfd interval 50 min_rx 50 multiplier 3` → holddown of about 150 ms. Set the same values on both sides.
- OSPF: `bfd all-interfaces` under `router ospf`. Verify with `show bfd neighbors [details]` (`Registered protocols: OSPF`).
- In the lab, OSPF alone needed about 28 s to drop the neighbor; with BFD it happened within a second (`BFD node down`).

# Introduction to VLANs

**English** | [한국어](README/01-Introduction-to-VLANs.ko.md) | [日本語](README/01-Introduction-to-VLANs.ja.md) | [简体中文](README/01-Introduction-to-VLANs.zh-CN.md) | [Español](README/01-Introduction-to-VLANs.es.md) | [Français](README/01-Introduction-to-VLANs.fr.md)

## 1. The problem: a network split into physical switches per department

Picture a network where every department has its own switch, and users plug into the switch for their physical location.

![Network split into one switch per department](images/physical-department-switches.svg)

It looks tidy at first glance, but a few questions quickly show its weak spots.

| Question | Result |
|---|---|
| What if a PC on the Research switch sends a **broadcast** such as an ARP Request? | Every switch **floods** the frame → it spreads across the whole network |
| What if the **Helpdesk switch fails**? | The other department switches are isolated → they can't talk to each other or reach the Internet |
| How **fast** is it for Human Resource users? | All traffic passes through the Helpdesk switch → shared bandwidth hurts performance |
| What about **security**? | Port Security can filter by MAC, but MAC addresses are easy to spoof → not a real fix |

> **Unknown unicast** frames, whose destination MAC hasn't been learned yet, are flooded exactly like broadcasts.

## 2. How many broadcast domains are there?

- A switch **forwards (floods)** broadcasts.
- A router **does not forward** broadcasts → the router becomes the **boundary** of a broadcast domain.

So the network above has **2** broadcast domains.

1. Below the router: all of the department switches
2. Above the router: the link towards the Internet

In other words, no matter how many departments there are, the inside is **one huge broadcast domain**. VLANs are one way to fix that.

## 3. Physical topology vs logical topology

| Type | Meaning |
|---|---|
| **Physical topology** | How the cables are actually connected |
| **Logical topology** | How the network is divided 'virtually' by configuration |

**VLAN (Virtual LAN)** is a technology that splits one physical switch into several logical ones. Put simply, it is **"a switch inside a switch"**.

![VLANs on top of per-floor switches](images/logical-vlans-across-floors.svg)

Even when users are mixed across the switches on each floor, they can be grouped logically into three VLANs: `Research`, `Engineering` and `Sales`.

## 4. Benefits of VLANs

- **1 VLAN = 1 broadcast domain**
  Only devices in the same VLAN receive its broadcasts.
- **Traffic between VLANs needs a router (a Layer 3 device)**
  By default, devices can only talk within the same VLAN → traffic between departments can be separated and controlled.
- **Not tied to physical location**
  Engineering users spread over the 1st, 2nd and 3rd floors can still belong to the same VLAN.

## 5. Key points

- A network built only from switches is **one broadcast domain** → needless flooding, failures that spread, weak security
- A **router** blocks broadcasts and so divides the domains.
- A **VLAN** splits a switch logically, regardless of the physical layout, and so **divides broadcast domains.**
- Traffic between VLANs needs **routing**. → Next topics: Trunk, Inter-VLAN Routing

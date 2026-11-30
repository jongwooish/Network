# IP Routing Explained

[한국어](../02-IP-Routing-Explained.md) | **English** | [日本語](02-IP-Routing-Explained.ja.md) | [简体中文](02-IP-Routing-Explained.zh-CN.md) | [Español](02-IP-Routing-Explained.es.md) | [Français](02-IP-Routing-Explained.fr.md)

The actual forwarding of IP packets by routers is called **IP routing**. It has nothing to do with "learning" network routes through static routes or dynamic routing protocols; it is all about **the steps a router takes when it forwards** an IP packet from one interface to another. In this lesson, I'll walk you through an example and show you every step. For the basics of routers and routing, see [Introduction to Routers and Routing](../../01-Introduction-to-Routers-and-Routing/README/01-Introduction-to-Routers-and-Routing.en.md).

## What each device does at a glance

| Device | What it does |
| --- | --- |
| H1 (source) | Decide whether the destination is local or remote → find the default gateway's MAC in the ARP table → send the frame |
| R1, R2 (routers) | Check the FCS → check the destination MAC → extract the IP packet → check the header checksum → routing table lookup → decrease TTL by one, recalculate the checksum → ARP lookup → send in a new frame |
| H2 (destination) | Check the FCS → check that the destination MAC and IP are its own → hand off to the transport layer based on the Protocol field |

---

## 1. Lab topology

I'll use the following topology. There are two hosts and two routers; H1 sends an IP packet to H2 that has to be routed by R1 and R2.

![Lab topology: H1 - R1 - R2 - H2 with IP and MAC addresses](../images/ip-routing/00-lab-topology.png)

| Device | Interface | IP address | MAC address |
| --- | --- | --- | --- |
| H1 | Fa0 | 192.168.1.1 | 0030.A31C.B34A |
| R1 | Gi0/0 | 192.168.1.254 | 000D.BD08.6801 |
| R1 | Gi0/1 | 192.168.12.1 | 000D.BD08.6802 |
| R2 | Gi0/1 | 192.168.12.2 | 0001.63CE.8E02 |
| R2 | Gi0/0 | 192.168.2.254 | 0001.63CE.8E01 |
| H2 | Fa0 | 192.168.2.2 | 0003.E459.E0B6 |

> The first picture and the frame address pictures in the original PDF use the textbook topology's MAC addresses (fa16.3e…) and interfaces (Gi0/1, Gi0/2), while the text and captures follow this lab topology. This note uses the lab topology's addresses throughout.

---

## 2. H1: is the destination local or remote?

Let's go step by step, device by device. We start with H1. This host creates an IP packet with its own IP address (192.168.1.1) as the source and H2 (192.168.2.2) as the destination. The first question H1 asks itself is:

> **Is the destination local or remote?**

It answers this question by looking at its own IP address, its subnet mask and the destination IP address.

![ipconfig on H1](../images/ip-routing/01-h1-ipconfig.png)

H1 is in network 192.168.1.0/24, so all IP addresses in the 192.168.1.1–254 range are local. Our destination (192.168.2.2) is outside the local subnet, which means we have to use the **default gateway**.

H1 now builds an Ethernet frame, enters its source MAC address and asks itself the second question: **do I know the destination MAC address of the default gateway?** It checks its ARP table to find the answer.

![arp -a on H1](../images/ip-routing/02-h1-arp.png)

H1 has an ARP entry for 192.168.1.254. If not, it would have sent an ARP request. We now have an Ethernet frame that carries an IP packet with the following addresses:

![Frame from H1 to R1](../images/ipr-addr-h1.svg)

The frame is on its way to R1.

---

## 3. R1: checking the frame and extracting the packet

The Ethernet frame makes it to R1, which has more work to do than our host. The first thing it does is check whether the **FCS (Frame Check Sequence)** of the Ethernet frame is correct.

![Step 1 on the router: check the FCS](../images/ipr-frame-fcs.svg)

If the FCS is incorrect, the frame is dropped right away. There is no error recovery for Ethernet; that is done by protocols on upper layers, like TCP on the transport layer.

If the FCS is correct, the router processes the frame when:

- The destination MAC address is the address of the router's interface.
- The destination MAC address is the broadcast address of the subnet the router interface is connected to.
- The destination MAC address is a multicast address the router listens to.

In this case, the destination MAC address matches the MAC address of R1's GigabitEthernet 0/0 interface, so we process it. We **de-encapsulate** (extract) the IP packet from the Ethernet frame, and the frame is discarded.

![Extract the IP packet, discard the frame](../images/ipr-frame-decap.svg)

The router now looks at the IP packet. The first thing it does is check whether the **header checksum** is OK.

![IP header: check the header checksum](../images/ipr-ip-checksum.svg)

If the header checksum is not correct, the IP packet is dropped right away. There is no error recovery on the network layer either; we rely on upper layers for this. If the header checksum is correct, we continue by looking at the **destination IP address**.

![IP header: look at the destination address](../images/ipr-ip-destination.svg)

---

## 4. R1: routing table lookup and TTL

R1 now checks its routing table to see if there is a match.

```
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.254/32 is directly connected, GigabitEthernet0/0
S    192.168.2.0/24 [1/0] via 192.168.12.2
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.1/32 is directly connected, GigabitEthernet0/1
```

The `S 192.168.2.0/24 [1/0] via 192.168.12.2` entry shows that R1 knows how to reach the 192.168.2.0/24 network; the next hop IP address is 192.168.12.2. It now does **a second routing table lookup** to see if it knows how to reach 192.168.12.2. We call this **recursive routing**. There is a `C 192.168.12.0/24` entry, so the interface to use is GigabitEthernet 0/1.

There is one thing left to do with the IP packet before we can forward it. Since we are routing it, we have to **decrease the TTL (Time to Live) field by one**. R1 does this, and since this changes the IP header, we have to **calculate a new header checksum**.

![IP header after R1: TTL decreased, new checksum](../images/ipr-ip-ttl.svg)

---

## 5. R1: ARP lookup and a new frame

Once this is done, R1 checks its ARP table to see if there is an entry for 192.168.12.2.

```
R1#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.1.1            81   0030.A31C.B34A  ARPA   GigabitEthernet0/0
Internet  192.168.1.254           -   000D.BD08.6801  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            -   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            0   0001.63CE.8E02  ARPA   GigabitEthernet0/1
```

No problem there, we have an entry in the ARP table (`192.168.12.2 → 0001.63CE.8E02`). If not, R1 would send an ARP request to find the MAC address of 192.168.12.2. R1 builds a **new Ethernet frame** with the MAC address of its own GigabitEthernet 0/1 interface as the source and R2 as the destination, and the IP packet is encapsulated in this new frame.

![Frame from R1 to R2](../images/ipr-addr-r1.svg)

The frame is on its way to R2.

---

## 6. R2: the same steps again

The Ethernet frame makes it to R2. Like R1, it first does this:

- Check the FCS of the Ethernet frame.
- De-encapsulate the IP packet and discard the frame.
- Check the IP header checksum.
- Check the destination IP address.

In the routing table, we find this:

```
R2#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.12.1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.254/32 is directly connected, GigabitEthernet0/0
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.2/32 is directly connected, GigabitEthernet0/1
```

Network 192.168.2.0/24 is **directly connected** to R2's GigabitEthernet 0/0 interface. R2 now reduces the TTL of the IP packet from 254 to 253, recalculates the IP header checksum and checks its ARP table to see if it knows how to reach 192.168.2.2.

```
R2#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.2.2             0   0003.E459.E0B6  ARPA   GigabitEthernet0/0
Internet  192.168.2.254           -   0001.63CE.8E01  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            4   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            -   0001.63CE.8E02  ARPA   GigabitEthernet0/1
R2#
```

There is an ARP entry. A new Ethernet frame is created and the IP packet is encapsulated, with the following addresses:

![Frame from R2 to H2](../images/ipr-addr-r2.svg)

The frame is then forwarded to H2.

---

## 7. H2: receiving the packet

H2 receives the Ethernet frame and will:

- Check the FCS.
- Find its own MAC address as the destination MAC address.
- De-encapsulate the IP packet from the frame.
- Find its own IP address as the destination in the IP packet.

H2 then looks at the **Protocol field** to figure out which transport layer protocol we are dealing with. What happens next depends on the transport layer protocol.

---

## Key points

- **IP routing** is not about learning routes; it is the process of a router **forwarding** an IP packet from one interface to another.
- A host first checks whether the destination is on the **local subnet**. If it is, it looks up the destination IP's MAC address in its ARP table; if it is **remote**, it looks up the **default gateway's** MAC address, and puts that MAC in the destination field of the Ethernet frame.
- When a router receives a frame, it **checks the FCS** (drops the frame if wrong), checks that the destination MAC is its own MAC, the subnet broadcast or a multicast it listens to, and then **extracts the IP packet and discards the frame**.
- It finds the **outgoing interface and next hop** in the routing table entry that matches the destination IP (with a recursive lookup if needed), then **decreases the TTL by one and recalculates the header checksum**.
- It looks up the MAC address of the destination IP or next hop IP in the **ARP table** and sends the packet in a **new Ethernet frame**. MAC addresses change on every hop; IP addresses stay the same.

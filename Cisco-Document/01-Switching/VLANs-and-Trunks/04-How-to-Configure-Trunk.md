# How to Configure Trunk

**English** | [한국어](README/04-How-to-Configure-Trunk.ko.md) | [日本語](README/04-How-to-Configure-Trunk.ja.md) | [简体中文](README/04-How-to-Configure-Trunk.zh-CN.md) | [Español](README/04-How-to-Configure-Trunk.es.md) | [Français](README/04-How-to-Configure-Trunk.fr.md)

Carrying VLAN traffic between switches requires a **trunk**. In this lab we configure a trunk between two Cisco Catalyst switches and check how each switchport mode (Access / Trunk / Dynamic) behaves.

## Topology

![Trunk configuration lab topology](images/trunk-config-topology.svg)

| Device | Connection | IP / role |
|---|---|---|
| VPC3 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 (VLAN 50) |
| VPC4 | eth0 ↔ SW2 Gi0/1 | 192.168.1.2/24 (VLAN 50) |
| SW1 ↔ SW2 | Gi0/1 ↔ Gi0/0 | Trunk |

---

## 1. Creating the VLAN (on both switches)

```
SW1(config)#vlan 50
SW1(config-vlan)#name Computers
SW1(config-vlan)#exit
```
```
SW2(config)#vlan 50
SW2(config-vlan)#name Computers
SW2(config-vlan)#exit
```

## 2. Assigning the PC ports to VLAN 50

```
SW1(config)#interface g0/0
SW1(config-if)#switchport access vlan 50
```
```
SW2(config)#interface g0/1
SW2(config-if)#switchport access vlan 50
```

> With only VLAN 50 for now, the link between the switches would still work as an access link. Once there are several VLANs, though, a trunk is a must.

## 3. Configuring the trunk

### 3-1. When the encapsulation has to be set first

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
```

On a switch that **supports both 802.1Q and ISL**, the default encapsulation is `negotiate (Auto)`, so entering `mode trunk` straight away is rejected. Set the encapsulation first.

```
SW1(config-if)#switchport trunk encapsulation ?
  dot1q      Interface uses only 802.1q trunking encapsulation when trunking
  isl        Interface uses only ISL trunking encapsulation when trunking
  negotiate  Device will negotiate trunking encapsulation with peer on interface
```

| Option | Meaning |
|---|---|
| `dot1q` | Use 802.1Q only (standard) |
| `isl` | Use ISL only (Cisco proprietary) |
| `negotiate` | Negotiate with the peer (default) |

```
SW1(config-if)#switchport trunk encapsulation dot1q
SW2(config-if)#switchport trunk encapsulation dot1q
```

```
SW1#show interfaces g0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
```

The encapsulation is now `dot1q`, but the mode is still `dynamic auto`, so the port is actually running as access.

> Switches that support only 802.1Q (e.g. Catalyst 2960) don't have the `switchport trunk encapsulation` command at all. Just use `switchport mode trunk` directly.

### 3-2. Changing to trunk mode

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw mo tr
```

```
SW1#show interfaces g0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
```

`Operational Mode: trunk`, `Operational Trunking Encapsulation: dot1q` → the trunk is working.

## 4. Verification

### 4-1. Ping

```
VPC3> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=3.364 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=2.847 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.015 ms
```

### 4-2. Trunk ports don't appear in `show vlan`

```
SW2#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/1
```

Gi0/0 (the trunk) is missing from the list. That's normal, **because `show vlan` only shows access ports**.

### 4-3. `show interfaces trunk`

```
SW2#show interfaces g0/0 trunk

Port        Mode             Encapsulation  Status        Native vlan
Gi0/0       on               802.1q         trunking      1

Port        Vlans allowed on trunk
Gi0/0       1-4094

Port        Vlans allowed and active in management domain
Gi0/0       1,50

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/0       1,50
```

| Item | Meaning |
|---|---|
| `Mode: on` / `Status: trunking` | Running as a trunk |
| `Encapsulation: 802.1q` | The trunk protocol in use |
| `Native vlan: 1` | The native VLAN, sent untagged |
| `Vlans allowed on trunk: 1-4094` | VLANs allowed on this trunk (default: all) |
| `allowed and active` | VLANs that are allowed and actually exist on the switch → 1, 50 |
| `spanning tree forwarding state` | VLANs in the STP forwarding state |

---

## 5. Switchport modes

```
SW2(config-if)#switchport mode ?
  access        Set trunking mode to ACCESS unconditionally
  dot1q-tunnel  set trunking mode to TUNNEL unconditionally
  dynamic       Set trunking mode to dynamically negotiate access or trunk mode
  private-vlan  Set private-vlan mode
  trunk         Set trunking mode to TRUNK unconditionally
```
```
SW2(config-if)#switchport mode dynamic ?
  auto       Set trunking mode dynamic negotiation parameter to AUTO
  desirable  Set trunking mode dynamic negotiation parameter to DESIRABLE
```

| Mode | Behavior |
|---|---|
| `access` | Always access |
| `trunk` | Always trunk |
| `dynamic auto` | **Passive**. Becomes a trunk if the peer wants one, otherwise access |
| `dynamic desirable` | **Active**. Asks the peer to become a trunk |

`dynamic` modes use **DTP (Dynamic Trunking Protocol)** to negotiate with the neighboring switch and decide access or trunk automatically. The lab switch's default was `dynamic auto`.

## 6. Results by mode combination (SW1 Gi0/0 ↔ SW2 Gi0/0)

Combinations tested in the lab:

| SW1 | SW2 | Result (Operational Mode) |
|---|---|---|
| dynamic auto | dynamic auto | **Access**: both sides just wait |
| dynamic desirable | dynamic desirable | **Trunk** |
| dynamic desirable | dynamic auto | **Trunk**: desirable asks, auto accepts |
| dynamic auto | trunk | **Trunk** |
| dynamic auto | access | **Access** |
| dynamic desirable | trunk | **Trunk** |
| access | trunk | ⚠️ Mismatch: SW1 is access, SW2 is trunk |

### Full combination table

| | **Trunk** | **Access** | **Dynamic Auto** | **Dynamic Desirable** |
|---|---|---|---|---|
| **Trunk** | Trunk | ⚠️ Limited | Trunk | Trunk |
| **Access** | ⚠️ Limited | Access | Access | Access |
| **Dynamic Auto** | Trunk | Access | Access | Trunk |
| **Dynamic Desirable** | Trunk | Access | Trunk | Trunk |

> **Limited** = a **configuration mismatch** where one side is access and the other is trunk. Tagged and untagged frames get mixed so normal communication fails, and **Spanning Tree**, the loop-prevention protocol, may detect it and block the port. Never leave a link like this in production.

---

## Key points

- Carrying several VLANs between switches → **trunk**
- On switches with automatic encapsulation, `switchport trunk encapsulation dot1q` first, then `switchport mode trunk`
- Trunk ports don't appear in `show vlan` → check with **`show interfaces trunk`**
- `dynamic auto` + `dynamic auto` = **Access**; if either side is `desirable`/`trunk`, it becomes a **Trunk**
- Mixing access ↔ trunk is a **mismatch** → always make both sides match
- In production it's safer to **set `switchport mode trunk` / `access` explicitly** than to leave it to DTP

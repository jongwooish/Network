# How to Configure VLANs

**English** | [한국어](README/02-How-to-Configure-VLANs.ko.md) | [日本語](README/02-How-to-Configure-VLANs.ja.md) | [简体中文](README/02-How-to-Configure-VLANs.zh-CN.md) | [Español](README/02-How-to-Configure-VLANs.es.md) | [Français](README/02-How-to-Configure-VLANs.fr.md)

This lesson walks through creating VLANs on a Cisco Catalyst switch and assigning interfaces to the VLAN you want.

## Topology

![VLAN configuration lab topology](images/vlan-config-topology.svg)

| Device | Interface | IP |
|---|---|---|
| H1 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 |
| H2 | eth0 ↔ SW1 Gi0/1 | 192.168.1.2/24 |

H1 and H2 are in the same subnet (192.168.1.0/24).

---

## 1. Checking the default VLAN state

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

- **VLAN 1 is the default VLAN**, and every active port starts out in VLAN 1.
- 1002–1005 are legacy VLANs for FDDI and Token Ring; they can't be deleted or used.

> **VLAN information is not stored in the running-config or startup-config.**
> It is kept in a separate file in flash, **`vlan.dat`**. To reset the VLAN information, delete this file.
>
> ```
> Switch#delete flash:vlan.dat
> ```

## 2. Checking connectivity in the default state

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=2.163 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.094 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.265 ms
```

Without any configuration, both ports are in VLAN 1, so H1 ↔ H2 can communicate.

## 3. Creating a VLAN

```
Switch(config)#vlan 50
Switch(config-vlan)#name Computers
Switch(config-vlan)#exit
```

- `vlan <number>` creates the VLAN
- `name` is **optional** (here `Computers`)

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
50   Computers                        active
```

VLAN 50 is **active**, but **no ports are assigned to it yet.**

## 4. Assigning interfaces to the VLAN

```
Switch(config)#interface g0/0
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 50
Switch(config-if)#exit
Switch(config)#interface g0/1
Switch(config-if)#sw mo ac
Switch(config-if)#sw ac vlan 50
```

| Command | Role |
|---|---|
| `switchport mode access` | Locks the port in **access mode** (carries only one VLAN) |
| `switchport access vlan 50` | Assigns the port to **VLAN 50** |

> Abbreviations such as `sw mo ac` and `sw ac vlan 50` work too.

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/0, Gi0/1
```

Gi0/0 and Gi0/1 have left VLAN 1 and moved to **VLAN 50**.

## 5. Verification

### 5-1. Ping

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=1.182 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.101 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.577 ms
```

They are in the same VLAN 50, so communication works.

### 5-2. `show interfaces switchport`

```
Switch#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 50 (Computers)
Trunking Native Mode VLAN: 1 (default)
```

| Item | Meaning |
|---|---|
| `Operational Mode: static access` | The port is actually running in **access mode** |
| `Negotiation of Trunking: Off` | DTP negotiation is off (because we set mode access) |
| `Access Mode VLAN: 50 (Computers)` | This port belongs to **VLAN 50** |

Gi0/1 shows the same result.

---

## Key points

- Every port starts in **VLAN 1**
- VLAN information is stored in **`flash:vlan.dat`**, not in the config
- Create: `vlan <ID>` → (optional) `name <name>`
- Assign: `switchport mode access` → `switchport access vlan <ID>`
- Verify: `show vlan`, `show interfaces <if> switchport`
- Next topic: the **trunk**, which carries several VLANs between switches

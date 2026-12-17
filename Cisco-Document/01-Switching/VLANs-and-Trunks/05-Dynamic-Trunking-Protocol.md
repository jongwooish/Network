# Cisco Dynamic Trunking Protocol (DTP)

**English** | [한국어](README/05-Dynamic-Trunking-Protocol.ko.md) | [日本語](README/05-Dynamic-Trunking-Protocol.ja.md) | [简体中文](README/05-Dynamic-Trunking-Protocol.zh-CN.md) | [Español](README/05-Dynamic-Trunking-Protocol.es.md) | [Français](README/05-Dynamic-Trunking-Protocol.fr.md)

**DTP (Dynamic Trunking Protocol)** is a Cisco proprietary protocol: Cisco switches exchange DTP packets to **negotiate automatically whether a connected port works as access or trunk**.

- DTP is **on by default.**
- The default port mode is `dynamic auto` or `dynamic desirable` (it depends on the switch model and IOS version)
- A port that receives a DTP packet asking for a trunk can become a trunk.

> For the result of each mode combination, see [How to Configure Trunk](04-How-to-Configure-Trunk.md#6-results-by-mode-combination-sw1-gi00--sw2-gi00).

## Topology

![DTP lab topology](images/dtp-topology.svg)

SW1 Gi0/0 ↔ SW2 Gi0/0. We start with no configuration at all.

---

## 1. Checking the default state

```
SW1#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
```

SW2 is the same.

| Item | Value | Meaning |
|---|---|---|
| `Administrative Mode` | dynamic auto | The configured mode (default) |
| `Operational Mode` | static access | Both sides are `auto`, so nobody asks for a trunk → **Access** |
| `Negotiation of Trunking` | **On** | DTP negotiation is **on** |

---

## 2. Two ways to turn DTP off

| Method | Command | Note |
|---|---|---|
| ① **Lock the port to access** | `switchport mode access` | Locking to access turns DTP off automatically |
| ② Use **nonegotiate** | `switchport nonegotiate` | Used to turn DTP off on a trunk port |

> ⚠️ **`switchport mode trunk` alone does not turn DTP off.**

### ① Locking to access mode

```
SW1(config)#interface g0/0
SW1(config-if)#switchport mode access
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw mo ac
```

```
SW1#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
```

`Negotiation of Trunking: Off` → setting access explicitly **turns DTP off.**

### What if we set trunk explicitly?

```
SW1(config)#interface g0/0
SW1(config-if)#switchport trunk encapsulation dot1q
SW1(config-if)#switchport mode trunk
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw tr en dot
SW2(config-if)#sw mo tr
```

```
SW1#show interfaces g0/0 switchport | include Negotiation
Negotiation of Trunking: On
```

Even with trunk set explicitly, **DTP is still On**. A trunk port keeps sending DTP packets.

### ② `switchport nonegotiate`

```
SW1(config)#interface g0/0
SW1(config-if)#switchport nonegotiate
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw no
```

```
SW1#show interfaces g0/0 switchport | include Negotiation
Negotiation of Trunking: Off
```

Now DTP is **off on the trunk port too.**

> `switchport nonegotiate` can only be used when the port is **locked** to `access` or `trunk`. In `dynamic` mode it is rejected, because that mode needs negotiation.
>
> If only one side is `trunk + nonegotiate` and the peer is `dynamic auto`, the peer never receives a DTP request and **stays access.** → Set `trunk` explicitly on both sides.

---

## 3. Why turn DTP off?

- **Security**: if an attacker's PC imitates DTP packets and turns a switch port into a trunk, it can reach the traffic of every VLAN. → the **switch spoofing (VLAN hopping)** attack
- **Predictability**: automatic negotiation can end up in a mode you didn't intend.
- **No unnecessary traffic**: locked ports have no need to send DTP packets.

**Recommended configuration (production)**

```
! Ports connected to PCs and servers
interface g0/1
 switchport mode access
 switchport access vlan 50

! Trunk ports between switches
interface g0/0
 switchport trunk encapsulation dot1q   ! only on models that need it
 switchport mode trunk
 switchport nonegotiate
```

---

## Key points

- **DTP** = Cisco proprietary access/trunk auto-negotiation protocol, **on by default**
- Default modes `dynamic auto` + `dynamic auto` → **Access**
- Turning DTP off: ① `switchport mode access` ② `switchport nonegotiate`
- **`switchport mode trunk` alone does not turn DTP off**
- Verify: `show interfaces <if> switchport | include Negotiation`
- In production, **set every port to access / trunk explicitly** and add **nonegotiate** to trunks

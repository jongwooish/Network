# How to Configure Trunk

[English](../04-How-to-Configure-Trunk.md) | [한국어](04-How-to-Configure-Trunk.ko.md) | [日本語](04-How-to-Configure-Trunk.ja.md) | [简体中文](04-How-to-Configure-Trunk.zh-CN.md) | [Español](04-How-to-Configure-Trunk.es.md) | **Français**

Pour transporter du trafic VLAN entre switchs, il faut un **trunk**. Dans ce lab, nous configurons un trunk entre deux switchs Cisco Catalyst et vérifions le comportement de chaque mode de switchport (Access / Trunk / Dynamic).

## Topologie

![Topologie du lab de configuration du trunk](../images/trunk-config-topology.svg)

| Équipement | Connexion | IP / rôle |
|---|---|---|
| VPC3 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 (VLAN 50) |
| VPC4 | eth0 ↔ SW2 Gi0/1 | 192.168.1.2/24 (VLAN 50) |
| SW1 ↔ SW2 | Gi0/1 ↔ Gi0/0 | Trunk |

---

## 1. Créer le VLAN (sur les deux switchs)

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

## 2. Affecter les ports des PC au VLAN 50

```
SW1(config)#interface g0/0
SW1(config-if)#switchport access vlan 50
```
```
SW2(config)#interface g0/1
SW2(config-if)#switchport access vlan 50
```

> Pour l'instant il n'y a que le VLAN 50 : le lien entre les switchs fonctionnerait même en accès. Mais dès qu'il y a plusieurs VLAN, le trunk devient indispensable.

## 3. Configurer le trunk

### 3-1. Quand il faut d'abord fixer l'encapsulation

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
```

Sur un switch qui **prend en charge à la fois 802.1Q et ISL**, l'encapsulation par défaut est `negotiate (Auto)` : saisir directement `mode trunk` est refusé. Il faut d'abord fixer l'encapsulation.

```
SW1(config-if)#switchport trunk encapsulation ?
  dot1q      Interface uses only 802.1q trunking encapsulation when trunking
  isl        Interface uses only ISL trunking encapsulation when trunking
  negotiate  Device will negotiate trunking encapsulation with peer on interface
```

| Option | Signification |
|---|---|
| `dot1q` | Utiliser uniquement 802.1Q (norme) |
| `isl` | Utiliser uniquement ISL (propriétaire Cisco) |
| `negotiate` | Négocier avec l'autre extrémité (par défaut) |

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

L'encapsulation est désormais `dot1q`, mais le mode est toujours `dynamic auto` : le port fonctionne donc en réalité en accès.

> Les switchs qui ne prennent en charge que 802.1Q (p. ex. Catalyst 2960) n'ont pas du tout la commande `switchport trunk encapsulation`. Il suffit d'utiliser directement `switchport mode trunk`.

### 3-2. Passer en mode trunk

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

`Operational Mode: trunk`, `Operational Trunking Encapsulation: dot1q` → le trunk fonctionne correctement.

## 4. Vérification

### 4-1. Ping

```
VPC3> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=3.364 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=2.847 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.015 ms
```

### 4-2. Les ports trunk n'apparaissent pas dans `show vlan`

```
SW2#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/1
```

Gi0/0 (le trunk) ne figure pas dans la liste. C'est normal, **car `show vlan` n'affiche que les ports d'accès**.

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

| Élément | Signification |
|---|---|
| `Mode: on` / `Status: trunking` | Fonctionne en trunk |
| `Encapsulation: 802.1q` | Le protocole de trunk utilisé |
| `Native vlan: 1` | Le VLAN natif, transmis sans étiquette |
| `Vlans allowed on trunk: 1-4094` | VLAN autorisés sur ce trunk (par défaut : tous) |
| `allowed and active` | VLAN autorisés qui existent réellement sur le switch → 1, 50 |
| `spanning tree forwarding state` | VLAN à l'état forwarding dans STP |

---

## 5. Modes de switchport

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

| Mode | Comportement |
|---|---|
| `access` | Toujours accès |
| `trunk` | Toujours trunk |
| `dynamic auto` | **Passif**. Devient trunk si l'autre extrémité le souhaite, sinon accès |
| `dynamic desirable` | **Actif**. Demande lui-même à devenir trunk |

Les modes `dynamic` utilisent **DTP (Dynamic Trunking Protocol)** pour négocier avec le switch voisin et choisir automatiquement accès ou trunk. Le mode par défaut du switch du lab était `dynamic auto`.

## 6. Résultats par combinaison de modes (SW1 Gi0/0 ↔ SW2 Gi0/0)

Combinaisons testées dans le lab :

| SW1 | SW2 | Résultat (Operational Mode) |
|---|---|---|
| dynamic auto | dynamic auto | **Access** : les deux attendent |
| dynamic desirable | dynamic desirable | **Trunk** |
| dynamic desirable | dynamic auto | **Trunk** : desirable demande, auto accepte |
| dynamic auto | trunk | **Trunk** |
| dynamic auto | access | **Access** |
| dynamic desirable | trunk | **Trunk** |
| access | trunk | ⚠️ Incohérence : SW1 en access, SW2 en trunk |

### Tableau complet des combinaisons

| | **Trunk** | **Access** | **Dynamic Auto** | **Dynamic Desirable** |
|---|---|---|---|---|
| **Trunk** | Trunk | ⚠️ Limited | Trunk | Trunk |
| **Access** | ⚠️ Limited | Access | Access | Access |
| **Dynamic Auto** | Trunk | Access | Access | Trunk |
| **Dynamic Desirable** | Trunk | Access | Trunk | Trunk |

> **Limited** = une **incohérence de configuration** où une extrémité est en accès et l'autre en trunk. Trames étiquetées et non étiquetées se mélangent, la communication normale échoue, et **Spanning Tree**, le protocole anti-boucle, peut le détecter et bloquer le port. En production, on ne laisse jamais un lien dans cet état.

---

## Résumé

- Transporter plusieurs VLAN entre switchs → **trunk**
- Sur les switchs à encapsulation automatique, d'abord `switchport trunk encapsulation dot1q`, puis `switchport mode trunk`
- Les ports trunk n'apparaissent pas dans `show vlan` → vérifier avec **`show interfaces trunk`**
- `dynamic auto` + `dynamic auto` = **Access** ; si l'un des deux côtés est `desirable`/`trunk`, on obtient un **Trunk**
- Mélanger accès ↔ trunk est une **incohérence** → toujours aligner le mode des deux côtés
- En production, il est plus sûr de **fixer explicitement `switchport mode trunk` / `access`** que de s'en remettre à DTP

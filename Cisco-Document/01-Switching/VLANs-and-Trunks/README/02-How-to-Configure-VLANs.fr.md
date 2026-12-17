# How to Configure VLANs

[English](../02-How-to-Configure-VLANs.md) | [한국어](02-How-to-Configure-VLANs.ko.md) | [日本語](02-How-to-Configure-VLANs.ja.md) | [简体中文](02-How-to-Configure-VLANs.zh-CN.md) | [Español](02-How-to-Configure-VLANs.es.md) | **Français**

Cette leçon présente la création de VLAN sur un switch Cisco Catalyst et l'affectation des interfaces au VLAN voulu.

## Topologie

![Topologie du lab de configuration des VLAN](../images/vlan-config-topology.svg)

| Équipement | Interface | IP |
|---|---|---|
| H1 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 |
| H2 | eth0 ↔ SW1 Gi0/1 | 192.168.1.2/24 |

H1 et H2 sont dans le même sous-réseau (192.168.1.0/24).

---

## 1. Vérifier l'état VLAN par défaut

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

- **Le VLAN 1 est le VLAN par défaut**, et tous les ports actifs y appartiennent au départ.
- 1002–1005 sont des VLAN hérités pour FDDI et Token Ring ; on ne peut ni les supprimer ni les utiliser.

> **Les informations VLAN ne sont pas enregistrées dans la running-config ni dans la startup-config.**
> Elles sont stockées dans un fichier séparé en flash, **`vlan.dat`**. Pour réinitialiser les informations VLAN, supprimez ce fichier.
>
> ```
> Switch#delete flash:vlan.dat
> ```

## 2. Vérifier la communication dans l'état par défaut

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=2.163 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.094 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.265 ms
```

Sans aucune configuration, les deux ports sont dans le VLAN 1 : H1 ↔ H2 communiquent donc.

## 3. Créer un VLAN

```
Switch(config)#vlan 50
Switch(config-vlan)#name Computers
Switch(config-vlan)#exit
```

- `vlan <numéro>` crée le VLAN
- `name` est **facultatif** (ici `Computers`)

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
50   Computers                        active
```

Le VLAN 50 est **active**, mais **aucun port ne lui est encore affecté.**

## 4. Affecter des interfaces au VLAN

```
Switch(config)#interface g0/0
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 50
Switch(config-if)#exit
Switch(config)#interface g0/1
Switch(config-if)#sw mo ac
Switch(config-if)#sw ac vlan 50
```

| Commande | Rôle |
|---|---|
| `switchport mode access` | Fige le port en **mode accès** (un seul VLAN transporté) |
| `switchport access vlan 50` | Affecte le port au **VLAN 50** |

> Les abréviations comme `sw mo ac` et `sw ac vlan 50` fonctionnent aussi.

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/0, Gi0/1
```

Gi0/0 et Gi0/1 ont quitté le VLAN 1 pour passer dans le **VLAN 50**.

## 5. Vérification

### 5-1. Ping

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=1.182 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.101 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.577 ms
```

Ils sont dans le même VLAN 50 : la communication fonctionne.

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

| Élément | Signification |
|---|---|
| `Operational Mode: static access` | Le port fonctionne réellement en **mode accès** |
| `Negotiation of Trunking: Off` | La négociation DTP est désactivée (car mode access a été fixé) |
| `Access Mode VLAN: 50 (Computers)` | Ce port appartient au **VLAN 50** |

Gi0/1 donne le même résultat.

---

## Résumé

- Tous les ports sont dans le **VLAN 1** par défaut
- Les informations VLAN sont stockées dans **`flash:vlan.dat`**, pas dans la configuration
- Créer : `vlan <ID>` → (facultatif) `name <nom>`
- Affecter : `switchport mode access` → `switchport access vlan <ID>`
- Vérifier : `show vlan`, `show interfaces <if> switchport`
- Prochain sujet : le **trunk**, qui transporte plusieurs VLAN entre switchs

# Cisco Dynamic Trunking Protocol (DTP)

[English](../05-Dynamic-Trunking-Protocol.md) | [한국어](05-Dynamic-Trunking-Protocol.ko.md) | [日本語](05-Dynamic-Trunking-Protocol.ja.md) | [简体中文](05-Dynamic-Trunking-Protocol.zh-CN.md) | [Español](05-Dynamic-Trunking-Protocol.es.md) | **Français**

**DTP (Dynamic Trunking Protocol)** est un protocole propriétaire Cisco : les switchs Cisco échangent des paquets DTP pour **négocier automatiquement si un port connecté fonctionne en accès ou en trunk**.

- DTP est **activé par défaut.**
- Le mode par défaut des ports est `dynamic auto` ou `dynamic desirable` (selon le modèle de switch et la version d'IOS)
- Un port qui reçoit un paquet DTP demandant un trunk peut devenir trunk.

> Pour le résultat de chaque combinaison de modes, voir [How to Configure Trunk](04-How-to-Configure-Trunk.fr.md#6-résultats-par-combinaison-de-modes-sw1-gi00--sw2-gi00).

## Topologie

![Topologie du lab DTP](../images/dtp-topology.svg)

SW1 Gi0/0 ↔ SW2 Gi0/0. On part d'une configuration vierge.

---

## 1. Vérifier l'état par défaut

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

SW2 est identique.

| Élément | Valeur | Signification |
|---|---|---|
| `Administrative Mode` | dynamic auto | Le mode configuré (par défaut) |
| `Operational Mode` | static access | Les deux côtés sont en `auto`, personne ne demande de trunk → **Access** |
| `Negotiation of Trunking` | **On** | La négociation DTP est **activée** |

---

## 2. Deux façons de désactiver DTP

| Méthode | Commande | Remarque |
|---|---|---|
| ① **Figer le port en accès** | `switchport mode access` | Figé en accès, DTP se désactive automatiquement |
| ② Utiliser **nonegotiate** | `switchport nonegotiate` | Sert à désactiver DTP sur un port trunk |

> ⚠️ **`switchport mode trunk` seul ne désactive pas DTP.**

### ① Figer le mode accès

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

`Negotiation of Trunking: Off` → fixer explicitement l'accès **désactive DTP.**

### Et si l'on fixe explicitement trunk ?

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

Même avec trunk fixé explicitement, **DTP reste sur On**. Un port trunk continue d'envoyer des paquets DTP.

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

DTP est maintenant **désactivé sur le port trunk aussi.**

> `switchport nonegotiate` n'est utilisable que lorsque le port est **figé** en `access` ou `trunk`. En mode `dynamic`, la commande est refusée, car ce mode a besoin de négocier.
>
> Si un seul côté est en `trunk + nonegotiate` et que l'autre est en `dynamic auto`, ce dernier ne reçoit jamais de demande DTP et **reste en accès.** → Fixez `trunk` explicitement des deux côtés.

---

## 3. Pourquoi désactiver DTP ?

- **Sécurité** : si le PC d'un attaquant imite des paquets DTP et transforme un port du switch en trunk, il peut accéder au trafic de tous les VLAN. → l'attaque par **switch spoofing (VLAN hopping)**
- **Prévisibilité** : la négociation automatique peut aboutir à un mode que vous n'aviez pas prévu.
- **Pas de trafic inutile** : les ports figés n'ont pas besoin d'envoyer de paquets DTP.

**Configuration recommandée (production)**

```
! Ports reliés aux PC et serveurs
interface g0/1
 switchport mode access
 switchport access vlan 50

! Ports trunk entre switchs
interface g0/0
 switchport trunk encapsulation dot1q   ! seulement sur les modèles qui en ont besoin
 switchport mode trunk
 switchport nonegotiate
```

---

## Résumé

- **DTP** = protocole propriétaire Cisco de négociation automatique accès/trunk, **activé par défaut**
- Modes par défaut `dynamic auto` + `dynamic auto` → **Access**
- Désactiver DTP : ① `switchport mode access` ② `switchport nonegotiate`
- **`switchport mode trunk` seul ne désactive pas DTP**
- Vérifier : `show interfaces <if> switchport | include Negotiation`
- En production, **fixez chaque port en access / trunk explicitement** et ajoutez **nonegotiate** aux trunks

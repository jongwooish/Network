# Introduction to VLANs

[English](../01-Introduction-to-VLANs.md) | [한국어](01-Introduction-to-VLANs.ko.md) | [日本語](01-Introduction-to-VLANs.ja.md) | [简体中文](01-Introduction-to-VLANs.zh-CN.md) | [Español](01-Introduction-to-VLANs.es.md) | **Français**

## 1. Le problème : un réseau découpé en switchs physiques par service

Imaginons un réseau où chaque service a son propre switch et où les utilisateurs se branchent sur le switch correspondant à leur emplacement physique.

![Réseau découpé en un switch par service](../images/physical-department-switches.svg)

À première vue, c'est propre, mais quelques questions suffisent à révéler ses faiblesses.

| Question | Résultat |
|---|---|
| Et si un PC du switch Research envoie un **broadcast**, par exemple un ARP Request ? | Tous les switchs font du **flooding** de la trame → elle se répand dans tout le réseau |
| Et si le **switch Helpdesk tombe en panne** ? | Les switchs des autres services se retrouvent isolés → ils ne peuvent ni communiquer entre eux ni aller sur Internet |
| Quelle **vitesse** pour les utilisateurs de Human Resource ? | Tout le trafic passe par le switch Helpdesk → la bande passante partagée dégrade les performances |
| Et la **sécurité** ? | Port Security peut filtrer par MAC, mais les adresses MAC s'usurpent facilement → ce n'est pas une vraie solution |

> Les trames **unicast inconnues**, dont la MAC de destination n'a pas encore été apprise, sont elles aussi inondées comme des broadcasts.

## 2. Combien de domaines de broadcast ?

- Un switch **transmet (inonde)** les broadcasts.
- Un routeur **ne transmet pas** les broadcasts → le routeur devient la **frontière** du domaine de broadcast.

Le réseau ci-dessus compte donc **2** domaines de broadcast.

1. Sous le routeur : tous les switchs des services
2. Au-dessus du routeur : le tronçon de connexion à Internet

Autrement dit, quel que soit le nombre de services, l'intérieur forme **un seul immense domaine de broadcast**. Les VLAN sont l'un des moyens d'y remédier.

## 3. Topologie physique et topologie logique

| Type | Signification |
|---|---|
| **Topologie physique** | Comment les câbles sont réellement branchés |
| **Topologie logique** | Comment le réseau est découpé « virtuellement » par la configuration |

Le **VLAN (Virtual LAN)** est une technologie qui découpe un switch physique en plusieurs switchs logiques. Pour faire simple, c'est **« un switch dans le switch »**.

![VLAN au-dessus des switchs de chaque étage](../images/logical-vlans-across-floors.svg)

Même si les utilisateurs sont mélangés physiquement sur les switchs de chaque étage, on peut les regrouper logiquement en 3 VLAN : `Research`, `Engineering` et `Sales`.

## 4. Avantages des VLAN

- **1 VLAN = 1 domaine de broadcast**
  Seuls les équipements du même VLAN reçoivent ses broadcasts.
- **La communication entre VLAN nécessite un routeur (équipement de couche 3)**
  Par défaut, on ne communique qu'à l'intérieur d'un même VLAN → le trafic entre services peut être séparé et contrôlé.
- **Pas de lien avec l'emplacement physique**
  Des utilisateurs d'Engineering répartis aux 1er, 2e et 3e étages peuvent appartenir au même VLAN.

## 5. Résumé

- Un réseau composé uniquement de switchs forme **un seul domaine de broadcast** → flooding inutile, pannes qui se propagent, sécurité faible
- Le **routeur** bloque les broadcasts et divise ainsi les domaines.
- Le **VLAN** découpe logiquement un switch, indépendamment de la structure physique, et **divise ainsi les domaines de broadcast.**
- La communication entre VLAN nécessite du **routage**. → Prochains sujets : Trunk, Inter-VLAN Routing

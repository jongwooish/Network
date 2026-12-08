# AD Configuration

[한국어](../07-AD-Configuration.md) | [English](07-AD-Configuration.en.md) | [日本語](07-AD-Configuration.ja.md) | [简体中文](07-AD-Configuration.zh-CN.md) | [Español](07-AD-Configuration.es.md) | **Français**

Dans la leçon précédente, [Introduction to Administrative Distance (AD)](../../06-Introduction-to-Administrative-Distance-AD/README/06-Introduction-to-Administrative-Distance-AD.fr.md), nous avons vu ce qu'est la distance administrative. Ce n'est pas une valeur figée : **elle peut être modifiée**. Dans cette leçon, nous utilisons la commande `distance` pour modifier la distance administrative d'EIGRP, d'OSPF et de RIP.

## La configuration de l'AD en un coup d'œil

| Portée de la modification | Commande (mode de configuration du routeur) | Exemple de résultat |
| --- | --- | --- |
| Tout EIGRP interne/externe | `distance eigrp <interne> <externe>` | `distance eigrp 90 160` → EIGRP externe 170 → 160 |
| Routes apprises d'un voisin précis | `distance <AD> <adresse source> <wildcard>` | `distance 160 192.168.13.3 0.0.0.255` |
| Par type de route OSPF | `distance ospf external <AD> inter-area <AD> intra-area <AD>` | Externe 150, inter-zone 80, intra-zone 80 |
| Seulement certains préfixes | `distance <AD> <source> <wildcard> <ACL>` | 1.1.1.0/24 correspondant à `MY_PREFIXES` → 70 |

---

## 1. Retour sur la distance administrative

Quand deux sources ou plus vous renseignent sur le même préfixe, il faut choisir laquelle utiliser. Par exemple, pour joindre le réseau X, OSPF peut vous dire d'aller « à gauche » et EIGRP « à droite ». On ne peut pas mettre les deux routes vers le réseau X dans la table de routage.

La distance administrative résout ce problème. Quand deux sources annoncent exactement le même réseau, on décide en regardant la distance administrative. Voici les valeurs par défaut de chaque source :

| Source | Administrative Distance |
| --- | --- |
| Directly connected | 0 |
| Static route | 1 |
| EIGRP summary | 5 |
| External BGP | 20 |
| EIGRP | 90 |
| IGRP | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| ODR | 160 |
| External EIGRP | 170 |
| Internal BGP | 200 |
| Unknown | 255 |

**Plus elle est basse, mieux c'est.** EIGRP (90) a une distance administrative plus basse qu'OSPF (110) : dans l'exemple ci-dessus, on utilise donc EIGRP.

Deux points à retenir :

- La distance administrative est **purement locale** et peut différer d'un routeur à l'autre.
- La distance administrative **peut être modifiée**.

C'est surtout avec la redistribution qu'il faut parfois modifier la distance administrative. La portée de la modification se répartit en trois groupes.

![Three ways to change administrative distance](../images/adcfg-scopes.svg)

---

## 2. Modifier la distance administrative d'EIGRP

En mode de configuration EIGRP, la commande `distance eigrp` modifie globalement la distance administrative d'EIGRP.

![distance eigrp 90 160](../images/adcfg/01-eigrp-distance.png)

La première valeur concerne **EIGRP interne**, la seconde **EIGRP externe**. EIGRP interne garde son AD de 90, et EIGRP externe utilise **160** au lieu de la valeur par défaut 170.

On peut aussi indiquer une adresse source et ne modifier la distance administrative que pour les **routes apprises d'un voisin précis**.

![distance 160 192.168.13.3 0.0.0.255](../images/adcfg/02-eigrp-distance-source.png)

La modification apparaît dans la table de routage :

![show ip route eigrp: AD 160](../images/adcfg/03-eigrp-route-160.png)

Dans la table de routage de R1, les routes apprises via 192.168.13.3 ont maintenant une AD de **160**.

> L'original indique que « les réseaux externes de R1 ont maintenant une AD de 160 », mais les deux routes de la capture sont des routes EIGRP internes (`D`) et non externes (`D EX`). Le résultat correspond à la commande `distance 160 192.168.13.3 0.0.0.255`, qui modifie l'AD de toutes les routes apprises de ce voisin.

---

## 3. Modifier la distance administrative d'OSPF

On peut aussi modifier la distance administrative des autres protocoles de routage. Pour OSPF, on peut modifier séparément les distances **externe, inter-zone (inter-area) et intra-zone (intra-area)**.

![distance ospf external 150 inter-area 80 intra-area 80](../images/adcfg/04-ospf-distance.png)

Dans cet exemple, la distance externe (LSA externes de type 5 et 7) est fixée à **150**, la distance inter-zone à **80** et la distance intra-zone à **80**. Ce routeur préfère désormais les informations OSPF à celles d'EIGRP (AD 90).

---

## 4. Ne modifier que certains préfixes

L'inconvénient des deux exemples précédents est qu'ils s'appliquent à **tous les préfixes**. On peut aussi ne modifier la distance administrative que pour certains préfixes.

![distance 70 ... MY_PREFIXES + standard ACL](../images/adcfg/05-rip-distance-acl.png)

La commande `distance` est combinée à une liste d'accès standard nommée **MY_PREFIXES**. La source `0.0.0.0 255.255.255.255` désigne n'importe quel voisin, et seuls les réseaux qui correspondent à cette liste d'accès (1.1.1.0/24) voient leur AD passer à **70**. Vérifions la table de routage :

![show ip route rip: AD 70](../images/adcfg/06-rip-route-70.png)

La distance administrative du réseau 1.1.1.0/24 est maintenant de **70**.

---

## Résumé

- La distance administrative est une **valeur locale à chaque routeur** et se modifie avec la commande `distance`. C'est surtout nécessaire avec la redistribution.
- EIGRP : `distance eigrp <interne> <externe>` modifie les valeurs interne (90 par défaut) et externe (170 par défaut).
- `distance <AD> <source> <wildcard>` ne modifie l'AD que des routes apprises de cette source (voisin).
- OSPF : `distance ospf external/inter-area/intra-area` modifie l'AD par type de route. Abaissée à 80, OSPF l'emporte sur EIGRP (90).
- Avec une liste d'accès (`distance 70 0.0.0.0 255.255.255.255 MY_PREFIXES`), on ne modifie l'AD que de **certains préfixes**.
- On vérifie le résultat avec le premier nombre de `[AD/métrique]` dans `show ip route`.

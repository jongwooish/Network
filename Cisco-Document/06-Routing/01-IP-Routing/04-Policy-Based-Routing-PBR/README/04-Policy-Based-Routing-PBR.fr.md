# Policy Based Routing (PBR)

[한국어](../04-Policy-Based-Routing-PBR.md) | [English](04-Policy-Based-Routing-PBR.en.md) | [日本語](04-Policy-Based-Routing-PBR.ja.md) | [简体中文](04-Policy-Based-Routing-PBR.zh-CN.md) | [Español](04-Policy-Based-Routing-PBR.es.md) | **Français**

Le **routage basé sur des politiques (Policy Based Routing, PBR)** permet de **changer l'adresse IP du prochain saut** pour le trafic qui répond à certains critères. C'est utile quand on veut passer outre la table de routage pour certains types de trafic. Dans cette leçon, je vais vous montrer comment configurer le PBR. Pour la distance administrative et les routes de secours, voir [Floating Static Route](../../03-Floating-Static-Route/README/03-Floating-Static-Route.fr.md).

## Les éléments du PBR en un coup d'œil

| Étape | Commande | Rôle |
| --- | --- | --- |
| 1. Choisir le trafic | `ip access-list extended <nom>` | Définit avec une ACL le trafic concerné par la politique |
| 2. Créer la politique | `route-map <nom> permit <séquence>` + `match ip address` + `set ip next-hop` | Change le prochain saut du trafic qui correspond à l'ACL |
| 3-a. Appliquer au trafic qui traverse | `ip policy route-map <nom>` (interface) | S'applique au trafic qui entre par cette interface |
| 3-b. Appliquer au trafic du routeur | `ip local policy route-map <nom>` (global) | S'applique au trafic envoyé par le routeur lui-même |
| Vérifier | `debug ip policy`, `show route-map` | Indique si le trafic est routé par politique et combien de paquets correspondent |

---

## 1. Topologie du labo

Voici la topologie que nous utilisons :

![PBR lab topology (OSPF on all routers)](../images/pbr-topology.svg)

OSPF est configuré sur tous les routeurs. Comme toutes les interfaces sont en Gigabit, le trafic de R1 vers 4.4.4.4 serait normalement **réparti** entre R2 et R3. J'ai cependant modifié le coût de l'interface GigabitEthernet 0/3 de R1 pour que tout le trafic passe par **R1 → R2 → R4**. Pour cela, configurez `ip ospf cost 1000` sur l'interface Gi0/3 de R1.

Vérifions-le :

![show ip ospf interface Gi0/2 and Gi0/3 cost](../images/pbr/01-ospf-cost.png)

Gi0/2 a un coût de 1, et on voit le coût augmenté à 1000 sur Gi0/3. Faisons un traceroute rapide depuis H1 :

![trace 4.4.4.4 from H1](../images/pbr/02-h1-trace.png)

Le deuxième saut est 192.168.12.2 (R2).

---

## 2. Pourquoi a-t-on besoin du PBR ?

Supposons maintenant que je veuille utiliser le lien entre R1 et R3 pour joindre 4.4.4.4. Je pourrais modifier la métrique OSPF, mais cela s'appliquerait à **tout le trafic**. Et si je veux utiliser ce lien **seulement pour un certain trafic** ?

On pourrait utiliser le lien R1/R2 pour la plupart du trafic et le lien R1/R3 uniquement pour un certain trafic. Cela peut être très utile. Imaginez par exemple que le lien R1/R3 soit un lien dédié offrant de la QoS pour le trafic VoIP.

![Normal routing vs policy-based routing](../images/pbr-paths.svg)

C'est exactement ce que permet le **PBR (Policy Based Routing)**. Voyons comment faire !

---

## 3. Appliquer le PBR au trafic qui traverse le routeur

Pour l'instant, tout le trafic est envoyé vers R2 :

![show ip route | inc 4.4.4.4](../images/pbr/03-route-4444.png)

Supposons que nous voulions que **seul le trafic ICMP** de H1 vers 4.4.4.4 emprunte le lien R1/R3. Voici comment faire :

![ip access-list extended ICMP_H1](../images/pbr/04-acl-icmp-h1.png)

Je crée d'abord une **liste d'accès** qui correspond à ce trafic. Ensuite, on crée une **route-map** :

![route-map PBR_H1 permit 10](../images/pbr/05-route-map-pbr-h1.png)

Chaque fois que le trafic correspond à la liste d'accès, on change le prochain saut en **192.168.13.3 (R3)**.

Enfin, on l'active sur l'interface par laquelle le trafic entre (Gi0/1, côté H1) :

![ip policy route-map PBR_H1 on g0/1](../images/pbr/06-ip-policy.png)

---

## 4. Vérification

Voyons si cela fonctionne. Pour le voir en action, j'active un debug sur R1 :

![debug ip policy](../images/pbr/07-debug-ip-policy.png)

Envoyons maintenant un ping depuis H1 :

![FIB policy match, PBR Counted, FIB policy routed](../images/pbr/08-debug-policy-routed.png)

On voit ci-dessus `FIB policy match` → `PBR Counted` → `FIB policy routed` : le paquet a été **routé par politique vers 192.168.13.3**. On peut aussi le vérifier en regardant la route-map :

![show route-map PBR_H1](../images/pbr/09-show-route-map.png)

`Policy routing matches: 7 packets, 686 bytes` indique combien de paquets ont correspondu.

Essayons du trafic qui ne correspond pas à la liste d'accès, par exemple telnet :

![telnet 4.4.4.4 from H1](../images/pbr/10-telnet.png)

H1 peut se connecter, mais le trafic n'est pas routé par politique :

![FIB policy rejected(no match) - normal forwarding](../images/pbr/11-debug-normal-forwarding.png)

Comme on le voit, ce trafic telnet obtient `FIB policy rejected(no match) - normal forwarding` : il est routé par le **chemin normal**.

---

## 5. Appliquer le PBR au trafic généré par le routeur

Il me reste une chose à vous montrer. Avec le PBR, il y a une différence entre le **trafic qui traverse le routeur** et le **trafic généré par le routeur**.

L'exemple ci-dessus concernait du trafic qui traversait notre routeur. Et si l'on veut router par politique le trafic généré par R1 ? Il faut utiliser **une autre commande** pour l'activer. Créons d'abord une autre liste d'accès et une autre route-map :

![ip access-list extended ICMP_R1](../images/pbr/12-acl-icmp-r1.png)

![route-map PBR_R1 permit 10](../images/pbr/13-route-map-pbr-r1.png)

La route-map ci-dessus redirige vers R3 tout le trafic de R1 vers 4.4.4.4 (ICMP depuis 192.168.12.1 et 192.168.13.1). Pour l'activer, il faut une autre commande :

![ip local policy route-map PBR_R1](../images/pbr/14-ip-local-policy.png)

Cette fois, il faut utiliser la commande **`ip local policy`**. Testons-la :

![ping 4.4.4.4 from R1: local policy routed to Gi0/3](../images/pbr/15-r1-ping-local-policy.png)

Le trafic de `s=192.168.12.1 (local)` obtient un `policy match` et sort par GigabitEthernet0/3 (192.168.13.3). Parfait, le trafic de R1 est routé par politique.

---

## Résumé

- Le **PBR** permet de **passer outre la table de routage globale** et de changer le prochain saut pour le trafic qui correspond à une liste d'accès. C'est un bon moyen d'envoyer le trafic de certaines applications par un autre chemin.
- Ordre de configuration : choisir le trafic avec une **ACL** → `match ip address` + `set ip next-hop` dans une **route-map** → l'activer.
- Pour le **trafic qui traverse le routeur**, activez-le avec **`ip policy route-map`** sur l'interface par laquelle le trafic entre.
- Pour le **trafic généré par le routeur**, activez-le avec la commande globale **`ip local policy route-map`**.
- Vérifiez avec `debug ip policy` (policy match / policy routed / rejected(no match) - normal forwarding) et `show route-map` (Policy routing matches). Le trafic qui ne correspond pas suit le routage normal.

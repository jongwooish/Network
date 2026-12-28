# Introduction to Route-Maps

[English](../10-Introduction-to-Route-Maps.md) | [한국어](10-Introduction-to-Route-Maps.ko.md) | [日本語](10-Introduction-to-Route-Maps.ja.md) | [简体中文](10-Introduction-to-Route-Maps.zh-CN.md) | [Español](10-Introduction-to-Route-Maps.es.md) | **Français**

Dans la leçon précédente, [Prefix-List Configuration](../../09-Prefix-List-Configuration/README/09-Prefix-List-Configuration.fr.md), nous avons utilisé une liste de préfixes pour choisir les routes autorisées. Une **route-map** va un cran plus loin : elle fonctionne comme un **programme « if-then »** sur un équipement Cisco. Elle vérifie des conditions et, quand elles correspondent, peut aussi **définir (set)** une valeur. Dans cette leçon, nous voyons comment une route-map est traitée, puis nous testons en lab toutes les combinaisons permit/deny, nous vérifions plusieurs conditions à la fois et, pour finir, nous modifions une métrique avec `set`.

## Les route-maps en un coup d'œil

| Élément | Détail |
| --- | --- |
| Ce que c'est | Une liste ordonnée d'instructions `permit`/`deny`, chacune avec des commandes `match` et `set` facultatives |
| Logique | SI les conditions `match` d'une instruction sont vraies, ALORS son action (et ses commandes `set`) s'applique |
| Traitement | Du plus petit numéro de séquence au plus grand ; la première instruction qui correspond l'emporte ; rien ne correspond → **deny implicite** |
| Instruction sans `match` | Correspond à tout |
| Exemples de match | Liste d'accès, liste de préfixes, AS path BGP, local preference, longueur de paquet… |
| Exemples de set | Métrique, saut suivant, weight/community BGP, tag de redistribution, DSCP… |
| Utilisations | Filtrage de routes, redistribution, attributs BGP, routage basé sur des politiques, marquage QoS |

---

## 1. Fonctionnement d'une route-map

Quelques usages typiques montrent l'idée « if-then » :

- N'annoncer que certaines routes EIGRP : si un préfixe correspond à une liste d'accès, alors on l'annonce.
- Définir des attributs BGP : si un préfixe correspond à 192.168.0.0/24, alors on fixe la local preference à 500.
- Redistribuer de façon sélective : si un préfixe correspond à 192.168.4.0/24, alors on le redistribue d'OSPF vers EIGRP.
- Routage basé sur des politiques : si un paquet dépasse 500 octets, alors on change son saut suivant en 192.168.1.254.

On peut voir une route-map comme une liste d'accès bien plus puissante : en plus des préfixes, elle peut vérifier beaucoup d'autres critères, et elle peut modifier des valeurs.

Comme une liste d'accès, une route-map est une liste d'instructions permit et deny, vérifiées à partir du haut.

![Route-map statements are checked top to bottom](../images/rmap-flow.svg)

- **Correspondance (match)** : l'action de cette instruction s'applique, et les instructions suivantes ne sont pas vérifiées.
- **Pas de correspondance (no match)** : le routeur passe à l'instruction suivante.
- Si aucune instruction ne correspond, le **deny implicite** invisible de la fin s'applique.

Chaque instruction peut avoir une ou plusieurs **conditions match**. Une instruction sans condition match correspond à tout.

![Each statement can have match conditions](../images/rmap-match.svg)

Une instruction peut aussi modifier quelque chose avec une commande **set**. C'est la partie « then » : SI la condition match est vraie, ALORS on définit quelque chose.

![IF the statement matches, THEN set something](../images/rmap-set.svg)

---

## 2. Topologie du lab

Nous utilisons deux routeurs qui exécutent EIGRP.

![Route-map lab topology](../images/rmap-topology.svg)

R1 possède quatre interfaces loopback et les annonce dans EIGRP.

![R1 interfaces](../images/rmap/01-r1-interfaces.png)

R2 a appris les quatre réseaux.

![R2 routing table before filtering](../images/rmap/02-r2-routes-before.png)

Nous appliquons chaque route-map sur **R2** avec `distribute-list route-map <nom> in` sous `router eigrp 1` : elle filtre donc les routes que R2 accepte de R1.

> Le texte original indique que les route-maps filtrent les réseaux que « R1 annonce à R2 », mais la commande `distribute-list … in` est configurée en entrée sur R2. Elle filtre ce que R2 accepte de R1, et le résultat dans la table de routage de R2 est le même.

---

## 3. Créer une route-map

Une route-map a besoin d'un nom. La première s'appelle TEST_1.

![route-map name and sequence](../images/rmap/03-route-map-name.png)

Comme dans une liste d'accès, chaque instruction est `permit` ou `deny`. Nous choisissons `permit` avec le numéro de séquence 10. Dans la route-map, les commandes les plus importantes sont `match` et `set`.

![Route-map configuration commands](../images/rmap/04-route-map-options.png)

`match` propose une longue liste de conditions.

![match options](../images/rmap/05-match-options.png)

Nous voulons utiliser une liste d'accès, qui se trouve sous `match ip address`. Cette commande accepte une liste d'accès ou une liste de préfixes.

![match ip address](../images/rmap/06-match-ip.png)

Nous faisons référence à une liste d'accès nommée R1_L0_PERMIT.

![match ip address R1_L0_PERMIT](../images/rmap/07-match-acl.png)

La route-map existe, mais elle ne fait encore rien : la liste d'accès manque, et la route-map n'est appliquée nulle part.

---

## 4. route-map permit + access-list permit

Nous créons la liste d'accès avec une instruction permit pour 192.168.0.0/24.

![access-list R1_L0_PERMIT](../images/rmap/08-acl-r1-l0-permit.png)

Puis nous associons la route-map à EIGRP sous forme de distribute-list.

![distribute-list route-map TEST_1 in](../images/rmap/09-distribute-list-test1.png)

Un avantage d'EIGRP : il se resynchronise avec le voisin quand on applique une distribute-list, ce qui accélère les tests.

![EIGRP resync message](../images/rmap/10-eigrp-resync.png)

La configuration est maintenant la suivante :

![TEST_1 and R1_L0_PERMIT](../images/rmap/11-test1-config.png)

![R2 routing table with TEST_1](../images/rmap/12-test1-result.png)

Il ne reste que 192.168.0.0/24. Pourquoi ?

- La route-map a une instruction permit dont la condition match est la liste d'accès.
- La liste d'accès n'autorise que 192.168.0.0/24 : ce réseau correspond donc et est autorisé.
- Les autres réseaux ne correspondent pas à la liste d'accès (son deny implicite), donc pas non plus à l'instruction 10.
- Il n'y a pas d'autre instruction : ils tombent dans le deny implicite de la route-map.

---

## 5. route-map permit + access-list deny

Cette fois, l'instruction de la route-map reste permit, mais la liste d'accès contient une instruction deny.

![access-list R1_L0_DENY](../images/rmap/13-acl-r1-l0-deny.png)

![route-map TEST_2](../images/rmap/14-test2-route-map.png)

![distribute-list route-map TEST_2 in](../images/rmap/15-test2-apply.png)

![R2 routing table with TEST_2](../images/rmap/16-test2-result.png)

Aucune route. Pourquoi ?

- La route-map a une instruction permit dont la condition match est la liste d'accès.
- La liste d'accès refuse 192.168.0.0/24 et n'a aucune instruction permit : son deny implicite refuse donc aussi tout le reste.
- Rien ne correspond à l'instruction 10 : tous les réseaux tombent dans le deny implicite de la route-map.

Si l'objectif était de bloquer seulement 192.168.0.0/24 et d'autoriser le reste, il fallait ajouter un `permit any` à la liste d'accès.

> Le texte original parle ici de « refuser seulement 192.168.0.0/32 », mais la liste d'accès de la capture utilise 192.168.0.0 0.0.0.255, soit 192.168.0.0/24.

---

## 6. route-map deny + access-list permit

Inversons la route-map et utilisons une instruction deny. Nous réutilisons la première liste d'accès.

![show access-lists R1_L0_PERMIT](../images/rmap/17-show-acl-permit.png)

![route-map TEST_3 deny 10](../images/rmap/18-test3-route-map.png)

![distribute-list route-map TEST_3 in](../images/rmap/19-test3-apply.png)

![R2 routing table with TEST_3](../images/rmap/20-test3-result.png)

Vide, encore une fois. Pourquoi ?

- La seule instruction est un deny qui correspond à ce que la liste d'accès autorise.
- La liste d'accès correspond à 192.168.0.0/24 : ce réseau correspond donc et est **refusé**.
- Les autres réseaux ne correspondent pas à la liste d'accès : ils passent à la suite, ne trouvent aucune autre instruction et tombent dans le deny implicite de la route-map.

Pour refuser 192.168.0.0/24 tout en autorisant le reste, on ajoute une deuxième instruction **sans aucune condition match**. Une instruction vide correspond à tout.

![route-map TEST_3 permit 20](../images/rmap/21-test3-permit-20.png)

![R2 routing table with TEST_3 fixed](../images/rmap/22-test3-result-fixed.png)

Les trois autres réseaux sont revenus. Configuration finale : l'instruction 10 refuse 192.168.0.0/24 et l'instruction 20 autorise tout le reste.

![TEST_3 configuration](../images/rmap/23-test3-config.png)

---

## 7. route-map deny + access-list deny

Cette combinaison prête souvent à confusion. Nous utilisons la liste d'accès avec l'instruction deny et une route-map avec une seule instruction deny.

![show access-lists R1_L0_DENY](../images/rmap/24-show-acl-deny.png)

![route-map TEST_4 deny 10](../images/rmap/25-test4-route-map.png)

![distribute-list route-map TEST_4 in](../images/rmap/26-test4-apply.png)

![R2 routing table with TEST_4](../images/rmap/27-test4-result.png)

Toujours rien. Pourquoi ?

- La liste d'accès refuse 192.168.0.0/24 et, via son deny implicite, tout le reste. **Rien ne correspond** donc à l'instruction 10.
- Sans correspondance, le routeur passe à l'instruction suivante. Il n'y en a pas : tous les réseaux tombent dans le deny implicite de la route-map.

Une « double négation » (deny dans la route-map et deny dans la liste d'accès) ne devient **pas** une correspondance. Pour le prouver, on ajoute une instruction permit vide à TEST_4, et tous les réseaux passent.

![R2 routing table with TEST_4 and an empty permit](../images/rmap/28-test4-with-permit.png)

> L'original ne montre que la table de routage pour cette étape. L'instruction ajoutée n'apparaît sur aucune capture ; il s'agit d'une instruction permit vide comme `route-map TEST_4 permit 20`.

Ce qui se passe selon le type d'instruction et le résultat de la correspondance :

| Instruction de la route-map | Condition match | Résultat |
| --- | --- | --- |
| permit | correspond | Autorisé ; les autres instructions ne sont pas vérifiées |
| permit | ne correspond pas | On passe à l'instruction suivante |
| deny | correspond | Refusé ; les autres instructions ne sont pas vérifiées |
| deny | ne correspond pas | On passe à l'instruction suivante |

![Four permit/deny combinations from the lab](../images/rmap-cases.svg)

---

## 8. Plusieurs conditions match

Une instruction peut vérifier plusieurs conditions. Nous créons deux listes d'accès pour deux loopbacks de R1.

![access-lists R1_L1_PERMIT and R1_L2_PERMIT](../images/rmap/29-multiple-acls.png)

Une seule instruction fait référence aux deux listes d'accès.

![route-map MULTIPLE_MATCH](../images/rmap/30-multiple-match-route-map.png)

![distribute-list route-map MULTIPLE_MATCH in](../images/rmap/31-multiple-match-apply.png)

![R2 routing table with MULTIPLE_MATCH](../images/rmap/32-multiple-match-result.png)

Les deux réseaux qui correspondent aux listes d'accès, 192.168.1.0/24 et 192.168.2.0/24, apparaissent dans la table de routage. Avant de continuer, nous retirons la distribute-list.

![Removing the distribute-list](../images/rmap/33-remove-distribute-list.png)

---

## 9. Action set

Jusqu'ici, nos route-maps se contentaient de vérifier des correspondances : à peine plus que des listes d'accès améliorées. Leur vraie force, c'est la commande **set**.

Une distribute-list ne peut pas utiliser `set`, donc nous passons à un autre exemple : redistribuer une nouvelle loopback dans EIGRP. Sur R1, nous créons Loopback4 et une liste d'accès qui lui correspond.

![R1 Loopback4 and access-list R1_L4](../images/rmap/34-r1-loopback4.png)

Une route-map avec une seule instruction permit utilise cette liste d'accès comme condition match.

![route-map SET](../images/rmap/35-set-route-map.png)

`set` propose de nombreuses options.

![set options](../images/rmap/36-set-options.png)

Comme nous redistribuons dans EIGRP, nous définissons la métrique. EIGRP utilise une métrique composite : il faut donc indiquer **bande passante, délai, fiabilité, charge et MTU**.

![set metric options](../images/rmap/37-set-metric-options.png)

![set metric 1500 10 255 255 1500](../images/rmap/38-set-metric.png)

Nous redistribuons maintenant les réseaux connectés dans EIGRP en passant par la route-map.

![redistribute connected route-map SET](../images/rmap/39-redistribute.png)

![R2 routing table: metric 1709312](../images/rmap/40-r2-metric-before.png)

R2 apprend 172.16.1.0/24 comme route externe (`D EX`) avec la métrique de notre route-map. Pour prouver que c'est bien la route-map qui la fixe, nous changeons les valeurs.

![set metric 15000 1000 100 100 1500](../images/rmap/41-set-metric-new.png)

![R2 routing table: metric 426752](../images/rmap/42-r2-metric-after.png)

La métrique a changé. Comme pour les conditions match, une instruction peut aussi contenir plusieurs commandes set.

---

## Résumé

- Une route-map est l'outil **« if-then »** de Cisco IOS : on vérifie des conditions `match`, puis on définit éventuellement des valeurs avec `set`.
- Les instructions sont vérifiées à partir du plus petit numéro de séquence. La première correspondance décide ; si rien ne correspond, le **deny implicite** s'applique.
- Une instruction sans `match` correspond à tout. Ajoutez une instruction `permit` vide à la fin pour laisser passer le reste.
- permit + correspondance = autorisé, deny + correspondance = refusé, pas de correspondance = instruction suivante. Un deny dans la route-map et dans la liste d'accès n'est **pas** une correspondance.
- Une instruction peut contenir plusieurs conditions match et plusieurs commandes set.
- Les route-maps servent au filtrage (`distribute-list route-map`), à la redistribution (`redistribute … route-map`, p. ex. `set metric`), aux attributs BGP, au routage basé sur des politiques et au marquage DSCP.

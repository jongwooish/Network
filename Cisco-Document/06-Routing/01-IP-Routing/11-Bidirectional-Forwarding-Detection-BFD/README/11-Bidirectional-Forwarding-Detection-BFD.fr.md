# Bidirectional Forwarding Detection (BFD)

[English](../11-Bidirectional-Forwarding-Detection-BFD.md) | [한국어](11-Bidirectional-Forwarding-Detection-BFD.ko.md) | [日本語](11-Bidirectional-Forwarding-Detection-BFD.ja.md) | [简体中文](11-Bidirectional-Forwarding-Detection-BFD.zh-CN.md) | [Español](11-Bidirectional-Forwarding-Detection-BFD.es.md) | **Français**

Dans la leçon précédente, [Introduction to Route-Maps](../../10-Introduction-to-Route-Maps/README/10-Introduction-to-Route-Maps.fr.md), nous avons choisi quelles routes accepter et comment les modifier. Cette dernière leçon d'IP Routing porte sur la **vitesse** à laquelle un routeur remarque qu'un chemin a disparu. Chaque protocole de routage a sa propre façon de détecter un voisin hors service (OSPF utilise des hellos et un dead interval, EIGRP des hellos et un hold time), mais aucun n'a été conçu pour une bascule en moins d'une seconde. **BFD (Bidirectional Forwarding Detection)** est un protocole léger dont le seul rôle est de détecter les pannes de lien en quelques millisecondes et de prévenir les autres protocoles. Dans cette leçon, nous comparons en lab OSPF avec et sans BFD.

## BFD en un coup d'œil

| Élément | Détail |
| --- | --- |
| Ce que c'est | Un mécanisme rapide de détection des pannes de lien, indépendant des protocoles de routage |
| Pourquoi c'est rapide | Ses paquets peuvent être traités par les modules d'interface ou les cartes de ligne, avec peu de charge pour le plan de contrôle |
| Clients | OSPF, EIGRP, BGP, HSRP, MPLS LDP… utilisent BFD au lieu de leur propre détection de panne |
| Modes | Asynchrone (utilisé par Cisco), à la demande (non pris en charge par Cisco), plus la fonction echo |
| Commande d'interface | `bfd interval <ms> min_rx <ms> multiplier <n>` |
| Activer pour OSPF | `bfd all-interfaces` sous `router ospf` |
| Vérifier | `show bfd neighbors [details]` |
| Résultat du lab | OSPF seul : environ 28 s pour couper le voisin ; OSPF + BFD : moins d'1 s |

---

## 1. Pourquoi BFD ?

Le trafic temps réel comme la VoIP exige une convergence rapide. OSPF et EIGRP peuvent basculer vite vers un autre chemin quand ils perdent un voisin, mais ils mettent longtemps à **s'apercevoir** que le voisin a disparu. On peut réduire les temporisateurs (OSPF peut utiliser un dead interval d'une seconde, par exemple), mais les hellos sont traités par le plan de contrôle : des temporisateurs très courts ajoutent de la charge, et la bascule reste de l'ordre de la seconde.

BFD fonctionne seul, indépendamment de tout protocole de routage. Une fois actif, les protocoles peuvent s'y **enregistrer** et s'appuyer sur BFD plutôt que sur leurs propres hellos.

![BFD runs next to OSPF and watches the link](../images/bfd-concept.svg)

R1 et R2 échangent des paquets de contrôle BFD, tandis qu'OSPF continue d'envoyer ses propres paquets comme avant. Quand le lien tombe :

![When BFD control packets stop, BFD tells OSPF](../images/bfd-failure.svg)

BFD ne reçoit plus de paquets de contrôle, conclut que le lien est coupé et le signale à OSPF. OSPF supprime alors immédiatement l'adjacence avec le voisin.

---

## 2. Modes de fonctionnement

![BFD operating modes](../images/bfd-modes.svg)

- **Mode asynchrone** : fonctionne comme les hellos et le hold time. BFD envoie des paquets de contrôle en continu, et la session tombe quand plusieurs sont perdus.
- **Mode à la demande** : une fois le voisin trouvé, BFD n'envoie plus de paquets de contrôle en continu et n'interroge que si nécessaire. L'accessibilité doit être vérifiée autrement (par exemple avec les compteurs de l'interface). Cisco ne prend pas en charge ce mode.
- **Fonction echo** : utilisable avec les deux modes. Le voisin renvoie les paquets echo de l'émetteur sans les traiter. S'ils ne reviennent pas, l'émetteur coupe la session.

---

## 3. OSPF sans BFD

Voyons d'abord combien de temps il faut à OSPF seul. Deux routeurs sont reliés par un switch.

![Lab topology](../images/bfd/01-lab-topology.png)

La configuration est un OSPF classique :

![R1 OSPF configuration](../images/bfd/02-ospf-r1.png)

![R2 OSPF configuration](../images/bfd/03-ospf-r2.png)

Coupons maintenant le lien entre R1 et le switch.

![Simulating a link failure](../images/bfd-link-failure.svg)

> La figure d'origine nomme ces ports `Fa0/0`, `Fa0/1` et `Fa0/2`, mais la topologie du lab et les captures utilisent `Gi0/0`, `Gi0/1` et `Gi0/2`. La figure de cette leçon suit le lab.

La panne se situant entre R1 et le switch, les interfaces des routeurs restent actives. Ils ne s'en aperçoivent que lorsque les hellos cessent d'arriver :

![R1: dead timer expired](../images/bfd/04-r1-dead-timer.png)

![R2: dead timer expired](../images/bfd/05-r2-dead-timer.png)

À l'expiration du dead interval, chaque routeur déclare le voisin hors service (`Dead timer expired`). Dans le lab, cela a pris environ **28 secondes**. Même avec des temporisateurs OSPF réduits, il faudrait encore environ une seconde.

---

## 4. OSPF avec BFD

Activons maintenant BFD sur les mêmes routeurs.

![Lab topology with BFD](../images/bfd/06-lab-topology-bfd.png)

> La deuxième capture de topologie de l'original nomme le switch `SW2`, mais il s'agit du même switch qu'avant ; les captures suivantes utilisent `SW1`.

La commande d'interface `bfd` propose quelques options :

![bfd options](../images/bfd/07-bfd-options.png)

`echo` active ou désactive la fonction echo ; elle est activée par défaut, on la laisse donc. `interval` fixe la fréquence d'**envoi** des paquets BFD, un peu comme un temporisateur hello :

![bfd interval](../images/bfd/08-bfd-interval.png)

La valeur suivante, `min_rx`, est la fréquence à laquelle on **s'attend à recevoir** un paquet BFD du voisin :

![bfd interval 50 min_rx](../images/bfd/09-bfd-min-rx.png)

La dernière valeur, `multiplier`, est le nombre de paquets qui peuvent être perdus avant que la session tombe, comme un dead interval :

![bfd interval 50 min_rx 50 multiplier](../images/bfd/10-bfd-multiplier.png)

Nous prenons l'intervalle le plus bas (50 ms) pour les deux valeurs et un multiplicateur de 3.

![bfd interval 50 min_rx 50 multiplier 3](../images/bfd-timers.svg)

![R1 BFD configuration](../images/bfd/11-bfd-r1.png)

Les mêmes valeurs vont sur R2 :

![R2 BFD configuration](../images/bfd/12-bfd-r2.png)

BFD fonctionne, mais OSPF ne l'utilise pas encore. `bfd all-interfaces` enregistre OSPF auprès de BFD sur toutes les interfaces OSPF :

![R1 OSPF bfd all-interfaces](../images/bfd/13-ospf-bfd-r1.png)

![R2 OSPF bfd all-interfaces](../images/bfd/14-ospf-bfd-r2.png)

Désormais, OSPF supprime l'adjacence dès que BFD signale une panne.

---

## 5. Vérification

`show bfd neighbors` donne une vue rapide :

![show bfd neighbors](../images/bfd/15-show-bfd-neighbors.png)

Le voisin 192.168.12.2 est détecté sur Gi0/0 et la session est **Up**. Plus de détails :

![show bfd neighbors details](../images/bfd/16-show-bfd-details.png)

- `Session state is UP and using echo function with 50 ms interval` : ce sont les paquets echo qui assurent la détection rapide.
- `Registered protocols: OSPF` : OSPF utilise cette session.
- Les compteurs Rx/Tx indiquent combien de paquets BFD ont été reçus et envoyés.
- `MinTxInt` et `MinRxInt` affichent 1000000 µs (1 s) : quand la fonction echo est active, Cisco ralentit les paquets de contrôle, car les paquets echo vérifient déjà le chemin toutes les 50 ms.

---

## 6. Tester une panne de lien

Nous coupons à nouveau le port du switch côté R1.

![SW1 shutdown Gi0/1](../images/bfd/17-sw1-shutdown.png)

Presque aussitôt, les deux routeurs affichent ces messages :

![R1: BFD session down](../images/bfd/18-r1-bfd-down.png)

![R2: BFD session down](../images/bfd/19-r2-bfd-down.png)

La session BFD tombe avec `ECHO FAILURE` et OSPF coupe le voisin avec **`Neighbor Down: BFD node down`**, le tout dans la même seconde.

![How long until the neighbor goes down?](../images/bfd-timeline.svg)

---

## Résumé

- BFD est un protocole léger qui détecte uniquement les pannes de lien, en quelques millisecondes, et les signale aux protocoles enregistrés.
- Il fonctionne indépendamment des protocoles de routage ; OSPF, EIGRP, BGP, HSRP, MPLS LDP et d'autres peuvent l'utiliser à la place de leurs propres hellos.
- Modes : **asynchrone** (paquets de contrôle en continu, utilisé par Cisco), **à la demande** (non pris en charge par Cisco), et la fonction **echo** (paquets renvoyés, activée par défaut).
- Interface : `bfd interval 50 min_rx 50 multiplier 3` → holddown d'environ 150 ms. Mettez les mêmes valeurs des deux côtés.
- OSPF : `bfd all-interfaces` sous `router ospf`. Vérifiez avec `show bfd neighbors [details]` (`Registered protocols: OSPF`).
- Dans le lab, OSPF seul a mis environ 28 s à couper le voisin ; avec BFD, c'était fait en moins d'une seconde (`BFD node down`).

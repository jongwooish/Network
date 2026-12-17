# Static Route Configuration

[English](../08-Static-Route-Configuration.md) | [한국어](08-Static-Route-Configuration.ko.md) | [日本語](08-Static-Route-Configuration.ja.md) | [简体中文](08-Static-Route-Configuration.zh-CN.md) | [Español](08-Static-Route-Configuration.es.md) | **Français**

Dans la leçon précédente, [AD Configuration](../../07-AD-Configuration/README/07-AD-Configuration.fr.md), nous avons modifié la distance administrative associée à chaque source de routes. Cette fois, retour aux bases : nous construisons une **route statique** de zéro. Nous indiquons à un routeur comment joindre un réseau qu'il ne connaît pas, puis nous créons une **route par défaut** qui prend en charge toutes les autres destinations d'un coup.

## Les routes statiques en un coup d'œil

| Élément | Détail |
| --- | --- |
| Forme de la commande | `ip route <réseau de destination> <masque de sous-réseau> <IP du saut suivant>` |
| Exemple | `ip route 2.2.2.0 255.255.255.0 192.168.12.2` |
| Route par défaut | `ip route 0.0.0.0 0.0.0.0 <IP du saut suivant>`, correspond à tous les réseaux |
| Dans la table de routage | `S 2.2.2.0 [1/0] via 192.168.12.2` (AD 1, métrique 0) |
| Règle de sélection | Si plusieurs entrées correspondent, la **plus spécifique (préfixe le plus long)** est utilisée |
| Inconvénient | Beaucoup de routeurs signifient beaucoup de routes à configurer, et rien n'est redirigé tout seul si un lien tombe |

---

## 1. Topologie du lab

Le réseau compte deux sites : le siège (HQ) et une agence (Branch).

![Static route lab: HQ and Branch](../images/srt-topology.svg)

HQ et Branch partagent la liaison 192.168.12.0/24, et le réseau **2.2.2.0/24** se trouve derrière Branch. L'objectif est que HQ puisse joindre 2.2.2.0/24.

> La figure d'origine de la topologie nomme `Fa1/0` l'interface de Branch vers 2.2.2.0/24, mais la configuration et les tables de routage des captures utilisent `FastEthernet0/1`. La figure de cette leçon suit les captures.

---

## 2. Configuration des interfaces

Sur HQ, on passe d'abord en mode privilégié, puis en mode de configuration.

```
HQ#en
HQ#conf t
```

On attribue ensuite une adresse IP à l'interface. N'oubliez pas le `no shutdown` qui active l'interface.

```
HQ(config)#int f0/0
HQ(config-if)#ip add 192.168.12.1 255.255.255.0
HQ(config-if)#no shut
```

Branch reçoit le même traitement sur son interface 192.168.12.0/24.

```
BRANCH>en
BRANCH#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BRANCH(config)#int f0/0
BRANCH(config-if)#ip add 192.168.12.2 255.255.255.0
BRANCH(config-if)#no shut
```

On configure aussi l'interface de Branch côté 2.2.2.0/24.

```
BRANCH(config-if)#int f0/1
BRANCH(config-if)#ip add 2.2.2.2 255.255.255.0
BRANCH(config-if)#no shut
```

---

## 3. Vérification des tables de routage

La commande `show ip route` affiche la table de routage de chaque routeur. C'est cette table que le routeur consulte pour décider où envoyer un paquet IP. Par défaut, un routeur ne connaît que ses **réseaux directement connectés** : comme nous avons mis une adresse IP et un masque sur une interface, le routeur connaît aussi le réseau auquel elle appartient.

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

```
BRANCH#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       2.2.2.0/24 is directly connected, FastEthernet0/1
L       2.2.2.2/32 is directly connected, FastEthernet0/1
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

- HQ ne connaît que 192.168.12.0/24.
- Branch connaît 192.168.12.0/24 et 2.2.2.0/24.

HQ n'a aucune entrée pour 2.2.2.0/24 : il ne sait donc pas comment y aller. Envoyons un ping pour voir ce qui se passe.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

Le ping échoue. HQ a cherché 2.2.2.0/24 dans sa table de routage, n'a rien trouvé et a **rejeté** les paquets.

---

## 4. Ajout de la route statique

Avec une route statique, nous allons montrer à HQ le chemin vers 2.2.2.0/24. La commande est `ip route`.

```
HQ(config)#ip route 2.2.2.0 255.255.255.0 192.168.12.2
HQ(config)#
```

- `2.2.2.0` est le réseau de destination.
- `255.255.255.0` est le masque de sous-réseau de ce réseau.
- `192.168.12.2` est le saut suivant : l'adresse IP du routeur Branch.

En clair : « envoie le trafic destiné à 2.2.2.0/24 à 192.168.12.2 (Branch) ». Regardons à nouveau la table de routage.

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/24 is subnetted, 1 subnets
S       2.2.2.0/24 [1/0] via 192.168.12.2
```

L'entrée 2.2.2.0/24 est maintenant présente. Le `S` en tête indique une route statique, et `[1/0]` signifie distance administrative 1 et métrique 0. Recommençons le ping.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/1 ms
```

Cette fois, ça marche. En résumé : quand un paquet IP arrive sur un routeur, celui-ci cherche le réseau de destination dans sa table de routage. S'il trouve une correspondance, il transmet le paquet dans cette direction ; sinon, le paquet est rejeté.

---

## 5. Route par défaut

Les routes statiques servent dans une autre situation. Désormais, HQ est relié à un FAI (fournisseur d'accès à Internet).

![Default route: everything unknown goes to the ISP](../images/srt-default-route.svg)

Internet contient un nombre énorme de réseaux. Faut-il tous les mettre dans notre table de routage ? Pas du tout : une seule **route par défaut** suffit.

> La figure d'origine nomme `Fa1/0` l'interface de HQ vers le FAI, alors que le texte et les captures utilisent `FastEthernet0/1`. La figure de cette leçon suit les captures.

On commence par attribuer une adresse IP à la FastEthernet 0/1 de HQ.

```
HQ(config)#int f0/1
HQ(config-if)#ip add 1.2.3.2 255.255.255.0
HQ(config-if)#no shut
```

Vérifier la connectivité est une bonne habitude. Faisons un ping vers le routeur du FAI.

```
HQ#ping 1.2.3.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.2.3.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

Le FAI est joignable. Pour l'instant, HQ ne connaît que le réseau directement connecté 1.2.3.0/24.

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     1.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       1.2.3.0/24 is directly connected, FastEthernet0/1
```

Pour atteindre Internet, on configure une route par défaut.

```
HQ(config)#ip route 0.0.0.0 0.0.0.0 1.2.3.1
```

- Le premier `0.0.0.0` est l'adresse réseau, qui signifie ici **n'importe quel réseau**.
- Le second `0.0.0.0` est le masque de sous-réseau ; que des zéros signifie **n'importe quel masque**.
- `1.2.3.1` est le saut suivant : l'adresse IP du routeur du FAI.

Comme cette route correspond à tous les réseaux, on l'appelle **route par défaut**. Chaque fois que le routeur ne sait pas où envoyer un paquet, il le confie au FAI, et la suite de l'acheminement devient le travail du FAI.

---

## 6. La route la plus spécifique l'emporte

Un routeur **utilise toujours l'entrée correspondante la plus spécifique** de sa table de routage. Prenons le routeur suivant comme exemple.

```
HQ#sh ip route static
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
S       192.168.1.0/24 [1/0] via 10.2.2.2
S       192.168.1.128/25 [1/0] via 10.3.3.2
```

Un paquet arrive avec la destination **192.168.1.140**. Part-il vers 10.2.2.2 ou vers 10.3.3.2 ?

![The most specific route wins](../images/srt-longest-match.svg)

Les deux entrées contiennent 192.168.1.140, mais **192.168.1.128/25** est plus spécifique (son préfixe est plus long). Le paquet est donc envoyé à **10.3.3.2**.

---

## 7. L'inconvénient des routes statiques

Les routes statiques ont aussi un revers. Prenons ce réseau avec davantage de routeurs et de réseaux.

![Static routes do not scale](../images/srt-many-routers.svg)

Pour que chaque routeur joigne chaque réseau, il faut beaucoup de routes statiques. De plus, il n'y a **aucune sauvegarde** : si un lien tombe, un administrateur doit modifier les routes statiques à la main pour faire passer le trafic ailleurs. Un tel réseau convient mieux au **routage dynamique**.

---

## Résumé

- Par défaut, un routeur ne connaît que ses **réseaux directement connectés** et rejette les paquets dont la destination est absente de sa table de routage.
- Route statique : `ip route <réseau> <masque> <saut suivant>`. Elle apparaît dans la table de routage sous la forme `S ... [1/0] via <saut suivant>`.
- Route par défaut : `ip route 0.0.0.0 0.0.0.0 <saut suivant>`. Elle correspond à tous les réseaux et envoie donc toutes les destinations inconnues au même endroit, par exemple un FAI.
- Si plusieurs entrées correspondent, c'est la **plus spécifique (préfixe le plus long)** qui est choisie. Exemple : pour 192.168.1.140, le /25 l'emporte sur le /24.
- Dans un réseau avec beaucoup de routeurs, les routes statiques demandent beaucoup de configuration et ne se redirigent pas seules après une panne : le **routage dynamique** convient mieux.

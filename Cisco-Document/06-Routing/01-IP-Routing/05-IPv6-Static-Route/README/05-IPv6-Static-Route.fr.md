# IPv6 Static Route

[한국어](../05-IPv6-Static-Route.md) | [English](05-IPv6-Static-Route.en.md) | [日本語](05-IPv6-Static-Route.ja.md) | [简体中文](05-IPv6-Static-Route.zh-CN.md) | [Español](05-IPv6-Static-Route.es.md) | **Français**

Si vous savez configurer une route statique IPv4, les **routes statiques IPv6** ne vous poseront pas de difficulté. Les commandes et la syntaxe sont presque identiques ; seuls quelques détails changent. Dans cette leçon, nous allons configurer tous les types de routes statiques IPv6. Pour envoyer seulement un certain trafic vers un autre saut suivant, voir la leçon précédente, [Policy Based Routing (PBR)](../../04-Policy-Based-Routing-PBR/README/04-Policy-Based-Routing-PBR.fr.md).

## Les routes statiques IPv6 en un coup d'œil

| Type de route | Destination d'exemple | Forme de la commande |
| --- | --- | --- |
| Route statique vers un préfixe | `2001:DB8:2:2::/64` | `ipv6 route 2001:db8:2:2::/64 <saut suivant>` |
| Route statique par défaut | `::/0` | `ipv6 route ::/0 <saut suivant>` |
| Route statique d'hôte | `2001:DB8:2:2::2/128` | `ipv6 route 2001:db8:2:2::2/128 <saut suivant>` |
| Route statique flottante | `2001:DB8:23:23::/64` | `ipv6 route <préfixe> <saut suivant> <AD>` |

| Type de `<saut suivant>` | Exemple | Condition |
| --- | --- | --- |
| Interface de sortie | `s0/0/0` | Ne fonctionne que sur les interfaces point à point |
| Adresse unicast globale | `2001:db8:12:12::2` | Le routeur trouve l'interface de sortie dans sa table de routage |
| Adresse link-local | `s0/0/0 FE80::2E0:B0FF:FE0B:8801` | L'interface de sortie doit aussi être indiquée |

---

## 1. Topologie du lab

Nous utilisons la topologie suivante.

![IPv6 static route lab topology](../images/ipv6-topology.svg)

R1 et R2 sont reliés par une liaison série. R2 possède une interface loopback avec l'adresse IPv6 **2001:DB8:2:2::2/64**. Voyons si R1 peut joindre cette adresse.

Le saut suivant peut être indiqué des trois façons ci-dessous. Les trois s'appliquent de la même manière à tous les types de routes qui suivent.

![Three ways to point an IPv6 static route at R2](../images/ipv6-next-hop-types.svg)

---

## 2. Route statique vers un préfixe

Commençons par l'exemple le plus simple : une route statique vers le préfixe à joindre, **2001:DB8:2:2::/64**.

### 2-1. Interface de sortie

Comme en IPv4, on peut utiliser une interface comme saut suivant. Cela ne fonctionne que sur les **interfaces point à point**.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: C - Connected, L - Local, S - Static, R - RIP, B - BGP
       U - Per-user Static route, M - MIPv6
       I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect
       O - OSPF intra, OI - OSPF inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2
       D - EIGRP, EX - EIGRP external
S   2001:DB8:2:2::/64 [1/0]
     via Serial0/0/0, directly connected
```

Vérifions que cela fonctionne :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 6/7/8 ms
```

Le ping fonctionne.

Si vous faites la même chose avec une interface FastEthernet, le routeur accepte la commande mais le ping échoue. **Cette méthode est inutilisable sur les interfaces multi-accès.**

### 2-2. Saut suivant unicast global

Au lieu d'une interface de sortie, on peut aussi indiquer une **adresse unicast globale** comme saut suivant.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via 2001:DB8:12:12::2
```

Vérifions que cela fonctionne :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

Aucun problème.

À la place d'une adresse unicast globale, vous pouvez aussi utiliser une **adresse locale unique (unique local address)**, l'équivalent IPv6 d'une adresse privée IPv4.

### 2-3. Saut suivant link-local

Une différence entre IPv4 et IPv6 est qu'IPv6 **crée une adresse link-local sur chaque interface**. Les protocoles de routage comme RIPng, EIGRP et OSPFv3 utilisent aussi ces adresses link-local comme saut suivant. Regardons l'adresse link-local de R2.

```
R2#sh ipv6 int serial 0/0/0
Serial0/0/0 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::2E0:B0FF:FE0B:8801
```

Utilisons-la comme saut suivant. Avec un saut suivant unicast global, le routeur peut consulter sa table de routage pour savoir quelle interface de sortie utiliser. Avec une adresse link-local, il n'a aucun moyen de le savoir : il faut donc indiquer **à la fois l'interface de sortie et l'adresse link-local**.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Pour être sûr, faisons un ping :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

Aucun problème.

---

## 3. Route statique par défaut

Comme en IPv4, on peut créer une **route statique par défaut**. Une route par défaut ne contient que des zéros (`::`) avec une longueur de préfixe `/0`, l'équivalent de `0.0.0.0/0` en IPv4. Essayons les trois options : interface de sortie, unicast globale et adresse link-local.

### 3-1. Interface de sortie

D'abord, l'interface de sortie :

```
R1(config)#ipv6 route ::/0 s0/0/0
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via Serial0/0/0, directly connected
```

Faisons un ping :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 3-2. Saut suivant unicast global

Cette fois, utilisons une adresse unicast globale comme saut suivant à la place de l'interface de sortie :

```
R1(config)#ipv6 route ::/0 2001:db8:12:12::2
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via 2001:DB8:12:12::2
```

Faisons un ping :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

Passons à l'option suivante.

### 3-3. Saut suivant link-local

Remplaçons l'adresse unicast globale du saut suivant par une adresse link-local :

```
R1(config)#ipv6 route ::/0 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Faisons un ping :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

Le ping fonctionne.

---

## 4. Route statique d'hôte

On peut aussi créer une route statique vers une seule adresse IPv6. C'est ce qu'on appelle une **route statique d'hôte**. Les exemples sont les mêmes que précédemment, mais cette fois nous créons une entrée pour **2001:DB8:2:2::2/128**, ce qui ressemble à l'utilisation d'un masque `/32` en IPv4.

### 4-1. Interface de sortie

D'abord, l'interface de sortie :

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via Serial0/0/0, directly connected
```

Faisons un ping :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-2. Saut suivant unicast global

Utilisons une adresse unicast globale comme saut suivant :

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 2001:db8:12:12::2
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via 2001:DB8:12:12::2
```

Faisons un ping :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-3. Saut suivant link-local

Enfin, une adresse link-local comme saut suivant :

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

Voici la table de routage de R1 :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Refaisons un ping :

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

---

## 5. Route statique flottante

On peut aussi configurer une **route statique flottante**. Pour la tester, il faut un routeur de plus.

![IPv6 floating static route: R3 primary, R2 backup](../images/ipv6-floating.svg)

R3 est ajouté à la topologie, et la même adresse loopback (2001:DB8:23:23::23) est configurée sur R2 et sur R3. En temps normal, **R3 est le chemin principal** ; quand ce lien tombe, nous voulons utiliser **R2**.

> L'original décrit l'adresse loopback comme `2001:DB8:23:23::23/128`, mais les routes statiques et les tables de routage des captures utilisent le préfixe `2001:DB8:23:23::/64`. Cette leçon suit les captures.

Voici la route statique qui fait de R3 le chemin principal :

```
R1(config)#ipv6 route 2001:db8:23:23::/64 2001:db8:13:13::3
R1(config)#
```

### 5-1. Interface de sortie

Essayons d'abord l'interface de sortie. La route statique est la suivante :

```
R1(config)#ipv6 route 2001:db8:23:23::/64 s0/0/0 2
R1(config)#
```

Notez la **distance administrative (AD) de 2** à la fin de la commande. Avec les deux interfaces actives, R1 envoie tout le trafic vers R3 :

```
R1#sh ipv6 route
IPv6 Routing Table - 6 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
C   2001:DB8:13:13::/64 [0/0]
     via FastEthernet0/0, directly connected
L   2001:DB8:13:13::1/128 [0/0]
     via FastEthernet0/0, receive
S   2001:DB8:23:23::/64 [1/0]
     via 2001:DB8:13:13::3
```

On voit que la distance administrative par défaut est **1**. Désactivons l'interface FastEthernet 0/0 pour tester la route statique flottante :

```
R1(config)#int f0/0
R1(config-if)#shut
```

Regardons à nouveau la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
S   2001:DB8:23:23::/64 [2/0]
     via Serial0/0/0, directly connected
```

L'**entrée vers R2 est maintenant installée**. On voit aussi la valeur de distance administrative **2** dans la table de routage.

### 5-2. Saut suivant unicast global

Au lieu de l'interface de sortie, on peut aussi utiliser une adresse unicast globale comme saut suivant :

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2 2
```

La table de routage devient alors :

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via 2001:DB8:12:12::2
```

### 5-3. Saut suivant link-local

Ou utiliser une adresse link-local comme saut suivant :

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:F7FF:FE41:3E01 2
R1(config)#
```

Voici la table de routage :

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via FE80::2E0:F7FF:FE41:3E01, Serial0/0/0
```

> Dans l'original, les captures de 5-2 et 5-3 ont pour destination `2001:DB8:2:2::/64` au lieu de `2001:DB8:23:23::/64`, et l'adresse link-local est `FE80::2E0:F7FF:FE41:3E01` au lieu de la `FE80::2E0:B0FF:FE0B:8801` vue à la section 2. La forme de la commande (AD 2 après le saut suivant) est la même ; les captures sont donc reproduites telles quelles.

---

## Résumé

- Une route statique IPv6 a la forme `ipv6 route <préfixe>/<longueur> <saut suivant> [AD]`, presque comme `ip route` en IPv4.
- Types de routes : **route vers un préfixe** (`/64`), **route par défaut** (`::/0`, le `0.0.0.0/0` d'IPv4), **route d'hôte** (`/128`, le `/32` d'IPv4) et **route flottante** (AD à la fin).
- N'indiquer que l'**interface de sortie** ne fonctionne que sur les interfaces point à point. Sur les interfaces multi-accès comme FastEthernet, la commande est acceptée mais le ping échoue.
- Avec un saut suivant **unicast global** (ou local unique), le routeur trouve l'interface de sortie dans sa table de routage.
- Un saut suivant **link-local** n'indique pas à quel lien il appartient : il faut donc donner **aussi l'interface de sortie**, comme dans `s0/0/0 FE80::...`. On vérifie les adresses link-local avec `show ipv6 interface`.
- Une route statique flottante a une AD plus élevée que la route principale (1 par défaut), par exemple `2`. Quand la route principale disparaît, elle est installée en `[2/0]`.

# Introduction to Administrative Distance (AD)

[한국어](../06-Introduction-to-Administrative-Distance-AD.md) | [English](06-Introduction-to-Administrative-Distance-AD.en.md) | [日本語](06-Introduction-to-Administrative-Distance-AD.ja.md) | [简体中文](06-Introduction-to-Administrative-Distance-AD.zh-CN.md) | [Español](06-Introduction-to-Administrative-Distance-AD.es.md) | **Français**

La **distance administrative (Administrative Distance, AD)** est une notion de routage que beaucoup d'étudiants CCNA ont du mal à comprendre. Dans cette courte leçon, j'explique ce qu'est la distance administrative et comment elle fonctionne. La valeur d'AD donnée à la route statique flottante dans la leçon précédente, [IPv6 Static Route](../../05-IPv6-Static-Route/README/05-IPv6-Static-Route.fr.md), est justement cette distance administrative.

## La distance administrative en un coup d'œil

| Élément | Détail |
| --- | --- |
| Ce que c'est | Une valeur qui décide à quelle source se fier quand plusieurs sources (protocoles de routage, routes statiques, …) proposent une route vers la même destination |
| Règle de comparaison | **Plus elle est basse, mieux c'est.** La route avec l'AD la plus basse entre dans la table de routage |
| Valeurs typiques | Directement connecté 0, route statique 1, EIGRP 90, OSPF 110, RIP 120 |
| Où la voir | Le premier nombre entre crochets `[AD/métrique]` dans `show ip route` |

---

## 1. Pourquoi la distance administrative est nécessaire

Prenons un exemple. Un réseau exécute en même temps deux protocoles de routage, **OSPF et EIGRP**, et tous deux donnent des informations de routage à R1.

![Two routing protocols, one destination: which path?](../images/ad-two-protocols.svg)

- EIGRP indique à R1 d'envoyer les paquets IP par le chemin du haut.
- OSPF indique à R1 d'envoyer les paquets IP par le chemin du bas.

Quelle information de routage utiliser ? Les deux ? OSPF ? EIGRP ?

Quand deux protocoles de routage nous renseignent sur le **même réseau de destination**, il faut en choisir une, car on ne peut pas aller à gauche et à droite en même temps. La valeur à regarder est la **distance administrative (AD)**.

---

## 2. La liste des distances administratives

Voici les valeurs typiques de distance administrative :

| Source de la route | Distance administrative |
| --- | --- |
| Directly connected (directement connecté) | 0 |
| Static route (route statique) | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

**Plus la distance administrative est basse, mieux c'est.**

- Une **route directement connectée** a une AD de **0**. C'est logique : rien n'est plus sûr qu'un réseau connecté au routeur lui-même.
- Une **route statique** a une AD très basse de **1**, car elle est configurée à la main. C'est pourquoi on utilise parfois une route statique pour « passer outre » la décision d'un protocole de routage.
- **EIGRP** a **90**, ce qui se comprend pour le protocole de routage propre à Cisco. **OSPF** a **110** et **RIP** **120**.

Dans l'exemple ci-dessus, l'AD d'EIGRP (90) est plus basse (meilleure) que celle d'OSPF (110) : c'est donc **l'information fournie par EIGRP** qui entre dans la table de routage.

---

## 3. Vérification sur un vrai routeur

Regardons un vrai routeur. Voici la topologie :

![Administrative distance lab topology](../images/ad-topology.svg)

R1 est relié à R2 et à R3. Voici la table de routage de R1 :

```
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is not set

      2.0.0.0/24 is subnetted, 1 subnets
R        2.2.2.0 [120/1] via 192.168.12.2, 00:00:15, GigabitEthernet0/1
      3.0.0.0/24 is subnetted, 1 subnets
S        3.3.3.0 [1/0] via 192.168.13.3
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
```

R1 a appris **2.2.2.0/24** par **RIP**. Entre crochets, on trouve `[120/1]` : **120 est la distance administrative** et **1 la métrique**. Pour RIP, la métrique est le nombre de sauts.

R1 a aussi une route statique pour **3.3.3.0/24** vers R3. Entre crochets, on trouve `[1/0]` : **1 est la distance administrative**, et comme une route statique n'a pas de métrique, celle-ci vaut **0**.

![Reading the brackets in show ip route](../images/ad-brackets.svg)

---

## Résumé

- Quand plusieurs sources proposent la même destination, le routeur place dans la table de routage la route dont la **distance administrative (AD) est la plus basse**.
- Valeurs typiques : **directement connecté 0, route statique 1, EIGRP 90, OSPF 110, RIP 120**.
- Avec une AD de 1, une route statique l'emporte sur les routes apprises par les protocoles de routage ; elle permet donc de passer outre la décision d'un protocole.
- Si OSPF et EIGRP proposent la même destination, c'est la route d'**EIGRP (90)**, à l'AD plus basse, qui est choisie.
- Dans `show ip route`, comme dans `[120/1]`, le premier nombre entre crochets est l'**AD** et le second la **métrique**. Une route statique affiche `[1/0]`.

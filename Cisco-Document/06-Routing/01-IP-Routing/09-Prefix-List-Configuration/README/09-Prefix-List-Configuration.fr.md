# Prefix-List Configuration

[English](../09-Prefix-List-Configuration.md) | [한국어](09-Prefix-List-Configuration.ko.md) | [日本語](09-Prefix-List-Configuration.ja.md) | [简体中文](09-Prefix-List-Configuration.zh-CN.md) | [Español](09-Prefix-List-Configuration.es.md) | **Français**

Dans la leçon précédente, [Static Route Configuration](../../08-Static-Route-Configuration/README/08-Static-Route-Configuration.fr.md), nous avons indiqué les réseaux au routeur à la main. Dès que les routes sont apprises dynamiquement, on veut souvent en **filtrer** certaines. Une liste d'accès sait faire correspondre des adresses, mais exprime mal « tout réseau dans 10.0.0.0 avec un masque entre /24 et /28 ». Une **liste de préfixes (prefix-list)** le fait en une seule ligne. Dans cette leçon, nous utilisons des listes de préfixes comme filtres de routes EIGRP et parcourons pas à pas les opérateurs `ge` et `le`.

## Les listes de préfixes en un coup d'œil

| Élément | Détail |
| --- | --- |
| Forme de la commande | `ip prefix-list <nom> [seq <n>] permit\|deny <réseau>/<longueur> [ge <n>] [le <n>]` |
| Deux vérifications | ① l'adresse est dans `<réseau>/<longueur>` ② la longueur de masque de la route respecte `ge`/`le` |
| `ge` / `le` | Supérieur ou égal / inférieur ou égal à une longueur de préfixe (`/20` et plus, `/19` et moins…) |
| Sans `ge`/`le` | La longueur doit être exactement celle écrite (`0.0.0.0/0` ne correspond qu'à la route par défaut) |
| Tout faire correspondre | `permit 0.0.0.0/0 le 32` (comme `permit ip any any`) |
| Appliquer comme filtre de routes (EIGRP) | `distribute-list prefix <nom> in` sous `router eigrp` |
| Fin de la liste | Un **deny** implicite pour tout ce qui ne correspond pas |

---

## 1. Topologie du lab

Nous utilisons deux routeurs qui exécutent EIGRP.

![Prefix-list lab topology](../images/pfx-topology.svg)

R2 possède plusieurs interfaces loopback, que nous annonçons dans EIGRP pour que R1 ait de nombreux préfixes à filtrer. R1 n'annonce que le lien vers R2.

![R1 EIGRP configuration](../images/pfx/01-eigrp-r1.png)

![R2 EIGRP configuration](../images/pfx/02-eigrp-r2.png)

Une fois EIGRP en place, R1 apprend les quatre réseaux loopback de R2.

![R1 routing table before filtering](../images/pfx/03-route-before.png)

---

## 2. Une première liste de préfixes : refuser un réseau

Commençons simplement : filtrer **172.16.1.0/24** et autoriser tout le reste.

![prefix-list FILTERTHIS](../images/pfx/04-prefix-list-filterthis.png)

- La commande `ip prefix-list` crée la liste. Elle ressemble un peu à une liste d'accès, mais au lieu d'un masque générique on écrit le **nombre de bits** (`/24`).
- `seq 5` refuse 172.16.1.0/24.
- `seq 10` autorise `0.0.0.0/0 le 32` : tout réseau dont le masque fait /32 ou moins, c'est-à-dire **tous les réseaux**. Cela joue le même rôle que `permit ip any any` dans une liste d'accès.

On l'applique ensuite sur R1 comme filtre EIGRP entrant avec `distribute-list prefix FILTERTHIS in` sous `router eigrp 12`.

> Dans l'original, la capture de l'application du filtre montre à nouveau les deux lignes `ip prefix-list` au lieu de la commande `distribute-list`. La commande apparaît plus loin, quand on la retire avec `no distribute-list prefix FILTERTHIS in` (section 3).

![R1 routing table with FILTERTHIS](../images/pfx/05-route-filterthis.png)

172.16.1.0/24 a disparu et les autres réseaux sont toujours là.

---

## 3. L'opérateur `le`

La vraie puissance des listes de préfixes tient dans **`ge` (supérieur ou égal)** et **`le` (inférieur ou égal)**. En plus de la plage d'adresses, ils vérifient la **longueur de préfixe** de la route.

![Reading a prefix-list entry: range + prefix length](../images/pfx-ge-le.svg)

Prenons `permit 10.0.0.0/8 le 19`. Une route est autorisée quand elle est dans 10.0.0.0/8 **et** que son masque fait /19 ou moins.

- 10.0.0.0/21 → dans la plage, mais /21 est plus long que /19 → **refusée**
- 10.0.0.0/17 → dans la plage et /17 ne dépasse pas /19 → **autorisée**

Essayons sur les routeurs. On ajoute d'abord sur R2 des loopbacks avec des masques différents.

![R2 new loopbacks](../images/pfx/06-r2-new-loopbacks.png)

Puis on les annonce dans EIGRP.

![R2 advertises 10.0.0.0](../images/pfx/07-eigrp-r2-network-10.png)

On retire l'ancien filtre de R1.

![Removing FILTERTHIS](../images/pfx/08-remove-filterthis.png)

R1 voit maintenant tous les réseaux de 172.16.0.0/16 et de 10.0.0.0/8.

![R1 routing table with all networks](../images/pfx/09-route-all-networks.png)

On applique la nouvelle liste de préfixes, RENETEST :

![distribute-list prefix RENETEST in](../images/pfx/10-apply-renetest.png)

![R1 routing table with RENETEST](../images/pfx/11-route-renetest.png)

Il ne reste que quatre routes. Revoici la liste de préfixes :

![show ip prefix-list RENETEST](../images/pfx/12-show-renetest.png)

- Tout ce qui est dans **172.16.0.0/16** est filtré : la liste ne l'autorise pas, le deny implicite s'applique.
- **10.1.0.0/16, 10.2.0.0/17, 10.3.0.0/18 et 10.4.0.0/19** sont autorisés : ils sont dans 10.0.0.0/8 et font /19 ou moins.
- **10.5.0.0/20** et **10.6.0.0/21** sont filtrés : ils sont dans la plage, mais leur masque est plus long que /19.

> Le texte original indique « 10.4.0.0/16 … a un masque /19 », mais la table de routage de la capture affiche **10.4.0.0/19**. Cette leçon suit la capture.

---

## 4. L'opérateur `ge`

Voici maintenant `permit 10.0.0.0/8 ge 20` : dans 10.0.0.0/8 **et** avec un masque de /20 ou plus.

- 10.55.55.0/25 → dans la plage, /25 fait /20 ou plus → **autorisée**
- 10.60.0.0/19 → dans la plage, mais /19 est plus court que /20 → **refusée**
- 192.168.12.0/25 → le masque convient, mais ce n'est pas dans 10.0.0.0/8 → **refusée**

On crée RENETEST2, on retire l'ancien filtre et on applique le nouveau.

![RENETEST2 ge 20](../images/pfx/13-renetest2.png)

![R1 routing table with RENETEST2](../images/pfx/14-route-renetest2.png)

- 172.16.0.0/16 est de nouveau filtré.
- Les réseaux de 10.0.0.0/8 dont le masque est plus court que /20 sont filtrés.
- Il ne reste que ceux de /20 ou plus : **10.5.0.0/20** et **10.6.0.0/21**.

---

## 5. Combiner `ge` et `le`

Les deux opérateurs peuvent s'utiliser ensemble. `permit 10.0.0.0/8 ge 16 le 18` autorise les réseaux de 10.0.0.0/8 dont le masque fait **/16, /17 ou /18**.

- 10.22.0.0/18 → **autorisée**
- 10.55.0.0/26 → /26 est hors de 16–18 → **refusée**
- 10.4.4.0/14 → /14 est hors de 16–18 → **refusée**
- 192.168.12.0/18 → le masque convient, mais ce n'est pas dans 10.0.0.0/8 → **refusée**

![RENETEST3 ge 16 le 18](../images/pfx/15-renetest3.png)

![R1 routing table with RENETEST3](../images/pfx/16-route-renetest3.png)

Il ne reste que **10.1.0.0/16, 10.2.0.0/17 et 10.3.0.0/18**. Les trois filtres côte à côte :

![Which routes pass each prefix-list?](../images/pfx-results.svg)

---

## 6. D'autres exemples

Une seule ligne suffit pour décrire des conditions très souples. Quelques exemples de plus pour s'entraîner à les lire :

![CLASSB](../images/pfx/17-classb.png)

`128.0.0.0/2 ge 17` : /2 ne vérifie que les deux premiers bits (`10`), ce qui couvre toute la plage de **classe B** (128–191). Cela autorise tout sous-réseau de classe B dont le masque fait **/17 ou plus**.

![ALL](../images/pfx/18-all.png)

`0.0.0.0/0 le 32` : la plage couvre tout l'espace d'adressage et le masque peut aller jusqu'à /32, donc cela correspond à **tous les réseaux**.

![DEFAULTROUTE](../images/pfx/19-default-route.png)

`0.0.0.0/0` sans `ge` ni `le` : la longueur doit être exactement /0, donc cela ne correspond **qu'à la route par défaut**.

![CLASSA](../images/pfx/20-classa.png)

`0.0.0.0/1 le 27` : /1 ne vérifie que le premier bit (`0`), ce qui couvre toute la plage de **classe A** (0–127). Cela autorise tout sous-réseau de classe A dont le masque fait **/27 ou moins**.

Le meilleur moyen de s'habituer est de configurer quelques listes de préfixes sur vos propres routeurs et de vérifier la table de routage à chaque fois.

---

## Résumé

- Une liste de préfixes vérifie deux choses : la **plage d'adresses** (`réseau/longueur`) et la **longueur de préfixe** de la route (`ge`/`le`).
- `le n` : masque de /n ou moins. `ge n` : masque de /n ou plus. `ge a le b` : masque entre /a et /b.
- Sans `ge`/`le`, la longueur doit correspondre exactement : `0.0.0.0/0` = route par défaut seule, `0.0.0.0/0 le 32` = tout.
- Les entrées sont vérifiées dans l'ordre des `seq`, et ce qui ne correspond à rien tombe dans le **deny implicite**. Ajoutez `permit 0.0.0.0/0 le 32` pour laisser passer le reste.
- Comme filtre de routes EIGRP : `distribute-list prefix <nom> in`. Vérifiez la liste avec `show ip prefix-list` et le résultat avec `show ip route eigrp`.

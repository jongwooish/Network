# Floating Static Route

[한국어](../03-Floating-Static-Route.md) | [English](03-Floating-Static-Route.en.md) | [日本語](03-Floating-Static-Route.ja.md) | [简体中文](03-Floating-Static-Route.zh-CN.md) | [Español](03-Floating-Static-Route.es.md) | **Français**

Les routes statiques ont une **distance administrative (AD) très faible, de 1** : le routeur préfère donc une route statique à toute route apprise par un protocole de routage dynamique. Si l'on veut utiliser une route statique comme **route de secours**, il faut changer sa distance administrative. C'est ce qu'on appelle une **route statique flottante (floating static route)**. Dans cette leçon, je vais vous montrer comment la configurer. Pour la façon dont un routeur transmet les paquets, voir [IP Routing Explained](../../02-IP-Routing-Explained/README/02-IP-Routing-Explained.fr.md).

## La distance administrative en un coup d'œil

| Route | Distance administrative (AD) | Rôle dans ce labo |
| --- | --- | --- |
| Directement connectée | 0 | — |
| Route statique (par défaut) | 1 | Évince la route RIP |
| RIP | 120 | Route principale (via R2) |
| Route statique (AD réglée à 121) | 121 | Route de secours (via R3) |

---

## 1. Topologie du labo

Nous utilisons la topologie suivante. R1 peut passer par R2 ou par R3 pour joindre le réseau 192.168.23.0/24.

![Lab topology: R1, R2, R3 in a triangle](../images/floating-static/00-lab-topology.png)

Voici l'objectif du labo : en temps normal, R1 utilise la route via R2 apprise par RIP et, quand cette route disparaît, une route statique via R3 prend le relais.

![Floating static route as a backup](../images/fsr-backup.svg)

---

## 2. Configurer RIP

Configurons RIP sur R1 et R2 pour que R1 puisse joindre ce réseau.

```
R1(config)#router rip
R1(config-router)#ver 2
R1(config-router)#no auto
R1(config-router)#network 192.168.12.0
R1(config-router)#
```

```
R2(config)#router rip
R2(config-router)#ver 2
R2(config-router)#no auto
R2(config-router)#network 192.168.12.0
R2(config-router)#network 192.168.23.0
R2(config-router)#
```

R1 devrait maintenant pouvoir joindre ce réseau via R2.

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:08, GigabitEthernet0/0
```

Et voilà, R1 a une route (`R`, AD 120). Et si l'on veut utiliser R3 en secours ? R3 n'exécute aucun protocole de routage, il faut donc une **route statique**. Cela peut arriver quand le routeur n'est pas sous votre contrôle.

---

## 3. Que se passe-t-il avec une route statique à l'AD par défaut ?

Créons une route statique vers 192.168.23.0/24 via R3.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

Cette route statique fonctionne, mais il y a un problème. Regardez la table de routage :

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [1/0] via 192.168.13.3
```

À cause de la distance administrative plus faible (1 pour une route statique), **notre route RIP a disparu**. Supprimons cette route statique.

```
R1(config)#no ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

---

## 4. Une route statique flottante avec sa propre AD

L'astuce consiste à **configurer une AD en même temps que** la route statique. Voici comment :

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 ?
  <1-255>  Distance metric for this route
  <cr>
```

La distance administrative de RIP est de 120 : si l'on choisit un nombre plus élevé, la route statique servira de secours. Essayons **121**.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 121
R1(config)#
```

Quand on vérifie maintenant la table de routage :

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:14, GigabitEthernet0/0
```

**L'entrée RIP est de nouveau utilisée**. La route statique est toujours là, en attente en coulisses.

---

## 5. Tester la route de secours

Vérifions-le. Pour le tester, je désactive (shut) l'interface g0/0 de R2.

```
R2(config)#int g0/0
R2(config-if)#shut
```

RIP est un protocole de routage assez lent, il faut donc attendre un moment avant que la route disparaisse. Au bout d'un moment, la table de routage de R1 change.

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [121/0] via 192.168.13.3
```

La voilà : **la route statique flottante est maintenant installée dans la table de routage**. Elle affiche une AD de 121. Si vous réactivez (no shut) l'interface de R2, la route RIP est de nouveau installée.

---

## Résumé

- Une route statique a par défaut une **AD de 1** : l'ajouter telle quelle évince les routes apprises par les protocoles de routage dynamique (comme RIP, AD 120).
- Une **route statique flottante** est une route statique dont l'AD est **plus élevée** que celle de la route principale : `ip route <réseau> <masque> <prochain saut> <AD>` (par exemple `... 192.168.13.3 121`).
- En temps normal, la route à l'AD la plus faible (RIP) est dans la table ; quand elle disparaît, la route statique flottante est installée en `S ... [121/0]`. Quand la route d'origine revient, elle repasse en arrière-plan.
- On peut l'utiliser comme **secours** pour des routes apprises dynamiquement ou pour d'autres routes statiques à l'AD plus faible.
- Vérifiez avec `show ip route | begin <réseau>`. Avec un protocole lent comme RIP, le changement de route prend un peu de temps.

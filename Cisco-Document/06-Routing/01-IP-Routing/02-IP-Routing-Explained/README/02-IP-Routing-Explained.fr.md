# IP Routing Explained

[한국어](../02-IP-Routing-Explained.md) | [English](02-IP-Routing-Explained.en.md) | [日本語](02-IP-Routing-Explained.ja.md) | [简体中文](02-IP-Routing-Explained.zh-CN.md) | [Español](02-IP-Routing-Explained.es.md) | **Français**

La transmission réelle des paquets IP par les routeurs s'appelle le **routage IP**. Cela n'a rien à voir avec « l'apprentissage » des routes par des routes statiques ou des protocoles de routage dynamique : il s'agit des **étapes que suit un routeur quand il transmet** un paquet IP d'une interface à une autre. Dans cette leçon, je vais vous guider à travers un exemple et vous montrer toutes les étapes. Pour les bases des routeurs et du routage, voir [Introduction to Routers and Routing](../../01-Introduction-to-Routers-and-Routing/README/01-Introduction-to-Routers-and-Routing.fr.md).

## Ce que fait chaque équipement en un coup d'œil

| Équipement | Ce qu'il fait |
| --- | --- |
| H1 (source) | Détermine si la destination est locale ou distante → cherche la MAC de la passerelle dans la table ARP → envoie la trame |
| R1, R2 (routeurs) | Vérifie la FCS → vérifie la MAC de destination → extrait le paquet IP → vérifie la somme de contrôle de l'en-tête → consulte la table de routage → diminue le TTL de un et recalcule la somme → consulte ARP → envoie dans une nouvelle trame |
| H2 (destination) | Vérifie la FCS → vérifie que la MAC et l'IP de destination sont les siennes → transmet à la couche transport selon le champ Protocol |

---

## 1. Topologie du labo

J'utilise la topologie suivante. Il y a deux hôtes et deux routeurs ; H1 envoie à H2 un paquet IP que R1 et R2 doivent router.

![Lab topology: H1 - R1 - R2 - H2 with IP and MAC addresses](../images/ip-routing/00-lab-topology.png)

| Équipement | Interface | Adresse IP | Adresse MAC |
| --- | --- | --- | --- |
| H1 | Fa0 | 192.168.1.1 | 0030.A31C.B34A |
| R1 | Gi0/0 | 192.168.1.254 | 000D.BD08.6801 |
| R1 | Gi0/1 | 192.168.12.1 | 000D.BD08.6802 |
| R2 | Gi0/1 | 192.168.12.2 | 0001.63CE.8E02 |
| R2 | Gi0/0 | 192.168.2.254 | 0001.63CE.8E01 |
| H2 | Fa0 | 192.168.2.2 | 0003.E459.E0B6 |

> La première image et les images d'adresses de trame du PDF d'origine utilisent les adresses MAC (fa16.3e…) et les interfaces (Gi0/1, Gi0/2) de la topologie du manuel, alors que le texte et les captures suivent cette topologie de labo. Cette note utilise partout les adresses du labo.

---

## 2. H1 : la destination est-elle locale ou distante ?

Avançons étape par étape, équipement par équipement. Commençons par H1. Cet hôte crée un paquet IP avec sa propre adresse IP (192.168.1.1) comme source et H2 (192.168.2.2) comme destination. La première question que H1 se pose est :

> **La destination est-elle locale ou distante ?**

Il y répond en regardant sa propre adresse IP, son masque de sous-réseau et l'adresse IP de destination.

![ipconfig on H1](../images/ip-routing/01-h1-ipconfig.png)

H1 est dans le réseau 192.168.1.0/24, donc toutes les adresses IP de la plage 192.168.1.1–254 sont locales. Notre destination (192.168.2.2) est en dehors du sous-réseau local, il faut donc utiliser la **passerelle par défaut**.

H1 construit alors une trame Ethernet, y met son adresse MAC source et se pose la deuxième question : **est-ce que je connais l'adresse MAC de destination de la passerelle par défaut ?** Il consulte sa table ARP pour trouver la réponse.

![arp -a on H1](../images/ip-routing/02-h1-arp.png)

H1 a une entrée ARP pour 192.168.1.254. Sinon, il aurait envoyé une requête ARP. Nous avons maintenant une trame Ethernet qui transporte un paquet IP avec les adresses suivantes :

![Frame from H1 to R1](../images/ipr-addr-h1.svg)

La trame part vers R1.

---

## 3. R1 : vérifier la trame et extraire le paquet

La trame Ethernet arrive sur R1, qui a plus de travail que notre hôte. La première chose qu'il fait est de vérifier si la **FCS (Frame Check Sequence)** de la trame Ethernet est correcte.

![Step 1 on the router: check the FCS](../images/ipr-frame-fcs.svg)

Si la FCS est incorrecte, la trame est supprimée immédiatement. Ethernet n'a pas de reprise sur erreur ; ce sont les protocoles des couches supérieures, comme TCP en couche transport, qui s'en chargent.

Si la FCS est correcte, le routeur traite la trame lorsque :

- L'adresse MAC de destination est celle de l'interface du routeur.
- L'adresse MAC de destination est l'adresse de diffusion du sous-réseau auquel l'interface du routeur est connectée.
- L'adresse MAC de destination est une adresse multicast que le routeur écoute.

Ici, l'adresse MAC de destination correspond à celle de l'interface GigabitEthernet 0/0 de R1, donc nous la traitons. Nous **désencapsulons** (extrayons) le paquet IP de la trame Ethernet, et la trame est supprimée.

![Extract the IP packet, discard the frame](../images/ipr-frame-decap.svg)

Le routeur regarde maintenant le paquet IP. La première chose qu'il fait est de vérifier si la **somme de contrôle de l'en-tête** est correcte.

![IP header: check the header checksum](../images/ipr-ip-checksum.svg)

Si la somme de contrôle de l'en-tête est incorrecte, le paquet IP est supprimé immédiatement. Il n'y a pas non plus de reprise sur erreur en couche réseau ; on compte sur les couches supérieures. Si elle est correcte, on continue en regardant **l'adresse IP de destination**.

![IP header: look at the destination address](../images/ipr-ip-destination.svg)

---

## 4. R1 : consultation de la table de routage et TTL

R1 consulte sa table de routage pour voir s'il y a une correspondance.

```
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.254/32 is directly connected, GigabitEthernet0/0
S    192.168.2.0/24 [1/0] via 192.168.12.2
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.1/32 is directly connected, GigabitEthernet0/1
```

L'entrée `S 192.168.2.0/24 [1/0] via 192.168.12.2` montre que R1 sait comment joindre le réseau 192.168.2.0/24 ; l'adresse IP du prochain saut est 192.168.12.2. Il fait alors **une deuxième recherche** dans la table de routage pour voir s'il sait joindre 192.168.12.2. C'est ce qu'on appelle le **routage récursif (recursive routing)**. Il y a une entrée `C 192.168.12.0/24`, donc l'interface de sortie est GigabitEthernet 0/1.

Il reste une chose à faire avec le paquet IP avant de le transmettre. Comme on le route, il faut **diminuer le champ TTL (Time to Live) de un**. R1 le fait et, comme cela modifie l'en-tête IP, il faut **calculer une nouvelle somme de contrôle de l'en-tête**.

![IP header after R1: TTL decreased, new checksum](../images/ipr-ip-ttl.svg)

---

## 5. R1 : consultation ARP et nouvelle trame

Ensuite, R1 consulte sa table ARP pour voir s'il existe une entrée pour 192.168.12.2.

```
R1#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.1.1            81   0030.A31C.B34A  ARPA   GigabitEthernet0/0
Internet  192.168.1.254           -   000D.BD08.6801  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            -   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            0   0001.63CE.8E02  ARPA   GigabitEthernet0/1
```

Pas de problème, il y a une entrée dans la table ARP (`192.168.12.2 → 0001.63CE.8E02`). Sinon, R1 enverrait une requête ARP pour trouver l'adresse MAC de 192.168.12.2. R1 construit une **nouvelle trame Ethernet** avec l'adresse MAC de sa propre interface GigabitEthernet 0/1 comme source et R2 comme destination, puis y encapsule le paquet IP.

![Frame from R1 to R2](../images/ipr-addr-r1.svg)

La trame part vers R2.

---

## 6. R2 : les mêmes étapes à nouveau

La trame Ethernet arrive sur R2. Comme R1, il commence par :

- Vérifier la FCS de la trame Ethernet.
- Désencapsuler le paquet IP et supprimer la trame.
- Vérifier la somme de contrôle de l'en-tête IP.
- Vérifier l'adresse IP de destination.

Dans la table de routage, on trouve ceci :

```
R2#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.12.1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.254/32 is directly connected, GigabitEthernet0/0
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.2/32 is directly connected, GigabitEthernet0/1
```

Le réseau 192.168.2.0/24 est **directement connecté** à l'interface GigabitEthernet 0/0 de R2. R2 réduit maintenant le TTL du paquet IP de 254 à 253, recalcule la somme de contrôle de l'en-tête IP et consulte sa table ARP pour voir s'il sait joindre 192.168.2.2.

```
R2#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.2.2             0   0003.E459.E0B6  ARPA   GigabitEthernet0/0
Internet  192.168.2.254           -   0001.63CE.8E01  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            4   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            -   0001.63CE.8E02  ARPA   GigabitEthernet0/1
R2#
```

Il y a une entrée ARP. Une nouvelle trame Ethernet est créée et le paquet IP y est encapsulé, avec les adresses suivantes :

![Frame from R2 to H2](../images/ipr-addr-r2.svg)

La trame est ensuite transmise à H2.

---

## 7. H2 : réception du paquet

H2 reçoit la trame Ethernet et :

- Vérifie la FCS.
- Trouve sa propre adresse MAC comme adresse MAC de destination.
- Désencapsule le paquet IP de la trame.
- Trouve sa propre adresse IP comme destination du paquet IP.

H2 regarde ensuite le **champ Protocol** pour savoir de quel protocole de couche transport il s'agit. La suite dépend de ce protocole.

---

## Résumé

- Le **routage IP** n'est pas l'apprentissage des routes : c'est le processus par lequel un routeur **transmet** un paquet IP d'une interface à une autre.
- Un hôte vérifie d'abord si la destination est sur le **sous-réseau local**. Si oui, il cherche dans sa table ARP l'adresse MAC de l'IP de destination ; si elle est **distante**, il cherche l'adresse MAC de la **passerelle par défaut**, et met cette MAC dans le champ destination de la trame Ethernet.
- Quand un routeur reçoit une trame, il **vérifie la FCS** (et supprime la trame si elle est fausse), vérifie que la MAC de destination est la sienne, la diffusion du sous-réseau ou un multicast qu'il écoute, puis **extrait le paquet IP et supprime la trame**.
- Il trouve **l'interface de sortie et le prochain saut** dans l'entrée de la table de routage qui correspond à l'IP de destination (avec une recherche récursive si besoin), puis **diminue le TTL de un et recalcule la somme de contrôle de l'en-tête**.
- Il cherche dans la **table ARP** l'adresse MAC de l'IP de destination ou du prochain saut et envoie le paquet dans une **nouvelle trame Ethernet**. Les adresses MAC changent à chaque saut ; les adresses IP restent les mêmes.

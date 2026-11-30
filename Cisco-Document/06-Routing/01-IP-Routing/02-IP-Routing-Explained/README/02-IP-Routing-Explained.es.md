# IP Routing Explained

[한국어](../02-IP-Routing-Explained.md) | [English](02-IP-Routing-Explained.en.md) | [日本語](02-IP-Routing-Explained.ja.md) | [简体中文](02-IP-Routing-Explained.zh-CN.md) | **Español** | [Français](02-IP-Routing-Explained.fr.md)

El reenvío real de paquetes IP por parte de los routers se llama **enrutamiento IP**. No tiene nada que ver con "aprender" rutas de red mediante rutas estáticas o protocolos de enrutamiento dinámico; trata de **los pasos que sigue un router al reenviar** un paquete IP de una interfaz a otra. En esta lección te guiaré por un ejemplo y te mostraré todos los pasos. Para los fundamentos de routers y enrutamiento, consulta [Introduction to Routers and Routing](../../01-Introduction-to-Routers-and-Routing/README/01-Introduction-to-Routers-and-Routing.es.md).

## Qué hace cada dispositivo de un vistazo

| Dispositivo | Qué hace |
| --- | --- |
| H1 (origen) | Decide si el destino es local o remoto → busca la MAC de la puerta de enlace en la tabla ARP → envía la trama |
| R1, R2 (routers) | Comprueba la FCS → comprueba la MAC de destino → extrae el paquete IP → comprueba la suma de verificación de la cabecera → consulta la tabla de enrutamiento → resta uno al TTL y recalcula la suma → consulta ARP → envía en una trama nueva |
| H2 (destino) | Comprueba la FCS → comprueba que la MAC y la IP de destino son suyas → pasa a la capa de transporte según el campo Protocol |

---

## 1. Topología del laboratorio

Usaré la siguiente topología. Hay dos hosts y dos routers; H1 envía a H2 un paquete IP que R1 y R2 tienen que enrutar.

![Lab topology: H1 - R1 - R2 - H2 with IP and MAC addresses](../images/ip-routing/00-lab-topology.png)

| Dispositivo | Interfaz | Dirección IP | Dirección MAC |
| --- | --- | --- | --- |
| H1 | Fa0 | 192.168.1.1 | 0030.A31C.B34A |
| R1 | Gi0/0 | 192.168.1.254 | 000D.BD08.6801 |
| R1 | Gi0/1 | 192.168.12.1 | 000D.BD08.6802 |
| R2 | Gi0/1 | 192.168.12.2 | 0001.63CE.8E02 |
| R2 | Gi0/0 | 192.168.2.254 | 0001.63CE.8E01 |
| H2 | Fa0 | 192.168.2.2 | 0003.E459.E0B6 |

> La primera imagen y las imágenes de direcciones de trama del PDF original usan las direcciones MAC (fa16.3e…) e interfaces (Gi0/1, Gi0/2) de la topología del libro, mientras que el texto y las capturas siguen esta topología de laboratorio. Esta nota usa en todo momento las direcciones del laboratorio.

---

## 2. H1: ¿el destino es local o remoto?

Vamos paso a paso, dispositivo por dispositivo. Empezamos por H1. Este host crea un paquete IP con su propia dirección IP (192.168.1.1) como origen y H2 (192.168.2.2) como destino. La primera pregunta que se hace H1 es:

> **¿El destino es local o remoto?**

La responde mirando su propia dirección IP, su máscara de subred y la dirección IP de destino.

![ipconfig on H1](../images/ip-routing/01-h1-ipconfig.png)

H1 está en la red 192.168.1.0/24, así que todas las direcciones IP del rango 192.168.1.1–254 son locales. Nuestro destino (192.168.2.2) está fuera de la subred local, lo que significa que hay que usar la **puerta de enlace predeterminada**.

Ahora H1 construye una trama Ethernet, pone su dirección MAC de origen y se hace la segunda pregunta: **¿conozco la dirección MAC de destino de la puerta de enlace?** Revisa su tabla ARP para encontrar la respuesta.

![arp -a on H1](../images/ip-routing/02-h1-arp.png)

H1 tiene una entrada ARP para 192.168.1.254. Si no la tuviera, habría enviado una petición ARP. Ya tenemos una trama Ethernet que lleva un paquete IP con estas direcciones:

![Frame from H1 to R1](../images/ipr-addr-h1.svg)

La trama va camino de R1.

---

## 3. R1: comprobar la trama y extraer el paquete

La trama Ethernet llega a R1, que tiene más trabajo que nuestro host. Lo primero que hace es comprobar si la **FCS (Frame Check Sequence)** de la trama Ethernet es correcta.

![Step 1 on the router: check the FCS](../images/ipr-frame-fcs.svg)

Si la FCS es incorrecta, la trama se descarta de inmediato. Ethernet no tiene recuperación de errores; de eso se encargan los protocolos de capas superiores, como TCP en la capa de transporte.

Si la FCS es correcta, el router procesa la trama cuando:

- La dirección MAC de destino es la de la interfaz del router.
- La dirección MAC de destino es la dirección de difusión de la subred a la que está conectada la interfaz del router.
- La dirección MAC de destino es una dirección multicast que el router escucha.

En este caso, la dirección MAC de destino coincide con la de la interfaz GigabitEthernet 0/0 de R1, así que la procesamos. **Desencapsulamos** (extraemos) el paquete IP de la trama Ethernet, y la trama se descarta.

![Extract the IP packet, discard the frame](../images/ipr-frame-decap.svg)

Ahora el router mira el paquete IP. Lo primero que hace es comprobar si la **suma de verificación de la cabecera** es correcta.

![IP header: check the header checksum](../images/ipr-ip-checksum.svg)

Si la suma de verificación de la cabecera no es correcta, el paquete IP se descarta de inmediato. Tampoco hay recuperación de errores en la capa de red; dependemos de las capas superiores. Si es correcta, seguimos mirando la **dirección IP de destino**.

![IP header: look at the destination address](../images/ipr-ip-destination.svg)

---

## 4. R1: consulta de la tabla de enrutamiento y TTL

R1 revisa su tabla de enrutamiento para ver si hay una coincidencia.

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

La entrada `S 192.168.2.0/24 [1/0] via 192.168.12.2` muestra que R1 sabe cómo llegar a la red 192.168.2.0/24; la dirección IP del siguiente salto es 192.168.12.2. Ahora hace **una segunda consulta** a la tabla de enrutamiento para ver si sabe cómo llegar a 192.168.12.2. Esto se llama **enrutamiento recursivo (recursive routing)**. Hay una entrada `C 192.168.12.0/24`, así que la interfaz de salida es GigabitEthernet 0/1.

Queda una cosa por hacer con el paquete IP antes de reenviarlo. Como lo estamos enrutando, hay que **restar uno al campo TTL (Time to Live)**. R1 lo hace y, como eso cambia la cabecera IP, hay que **calcular una nueva suma de verificación de la cabecera**.

![IP header after R1: TTL decreased, new checksum](../images/ipr-ip-ttl.svg)

---

## 5. R1: consulta ARP y una trama nueva

Hecho esto, R1 revisa su tabla ARP para ver si hay una entrada para 192.168.12.2.

```
R1#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.1.1            81   0030.A31C.B34A  ARPA   GigabitEthernet0/0
Internet  192.168.1.254           -   000D.BD08.6801  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            -   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            0   0001.63CE.8E02  ARPA   GigabitEthernet0/1
```

Sin problema, hay una entrada en la tabla ARP (`192.168.12.2 → 0001.63CE.8E02`). Si no la hubiera, R1 enviaría una petición ARP para encontrar la dirección MAC de 192.168.12.2. R1 construye una **trama Ethernet nueva** con la MAC de su propia interfaz GigabitEthernet 0/1 como origen y R2 como destino, y encapsula el paquete IP en ella.

![Frame from R1 to R2](../images/ipr-addr-r1.svg)

La trama va camino de R2.

---

## 6. R2: los mismos pasos otra vez

La trama Ethernet llega a R2. Igual que R1, primero hace esto:

- Comprueba la FCS de la trama Ethernet.
- Desencapsula el paquete IP y descarta la trama.
- Comprueba la suma de verificación de la cabecera IP.
- Comprueba la dirección IP de destino.

En la tabla de enrutamiento encontramos esto:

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

La red 192.168.2.0/24 está **directamente conectada** a la interfaz GigabitEthernet 0/0 de R2. R2 reduce ahora el TTL del paquete IP de 254 a 253, recalcula la suma de verificación de la cabecera IP y revisa su tabla ARP para ver si sabe cómo llegar a 192.168.2.2.

```
R2#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.2.2             0   0003.E459.E0B6  ARPA   GigabitEthernet0/0
Internet  192.168.2.254           -   0001.63CE.8E01  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            4   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            -   0001.63CE.8E02  ARPA   GigabitEthernet0/1
R2#
```

Hay una entrada ARP. Se crea una trama Ethernet nueva y se encapsula el paquete IP, con estas direcciones:

![Frame from R2 to H2](../images/ipr-addr-r2.svg)

Después la trama se reenvía a H2.

---

## 7. H2: recibir el paquete

H2 recibe la trama Ethernet y:

- Comprueba la FCS.
- Encuentra su propia dirección MAC como MAC de destino.
- Desencapsula el paquete IP de la trama.
- Encuentra su propia dirección IP como destino del paquete IP.

Luego H2 mira el **campo Protocol** para saber con qué protocolo de la capa de transporte trata. Lo que pasa después depende de ese protocolo.

---

## Resumen

- El **enrutamiento IP** no consiste en aprender rutas; es el proceso por el que un router **reenvía** un paquete IP de una interfaz a otra.
- Un host comprueba primero si el destino está en la **subred local**. Si lo está, busca en su tabla ARP la MAC de la IP de destino; si es **remoto**, busca la MAC de la **puerta de enlace predeterminada**, y pone esa MAC en el campo de destino de la trama Ethernet.
- Al recibir una trama, el router **comprueba la FCS** (si es incorrecta, la descarta), comprueba que la MAC de destino sea la suya, la difusión de la subred o un multicast que escucha, y después **extrae el paquete IP y descarta la trama**.
- Busca la **interfaz de salida y el siguiente salto** en la entrada de la tabla de enrutamiento que coincide con la IP de destino (con una consulta recursiva si hace falta), y luego **resta uno al TTL y recalcula la suma de verificación de la cabecera**.
- Busca en la **tabla ARP** la MAC de la IP de destino o del siguiente salto y envía el paquete en una **trama Ethernet nueva**. Las direcciones MAC cambian en cada salto; las direcciones IP no cambian.

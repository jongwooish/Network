# Static Route Configuration

[English](../08-Static-Route-Configuration.md) | [한국어](08-Static-Route-Configuration.ko.md) | [日本語](08-Static-Route-Configuration.ja.md) | [简体中文](08-Static-Route-Configuration.zh-CN.md) | **Español** | [Français](08-Static-Route-Configuration.fr.md)

En la lección anterior, [AD Configuration](../../07-AD-Configuration/README/07-AD-Configuration.es.md), cambiamos la distancia administrativa asociada a cada origen de rutas. Ahora volvemos a lo básico y construimos una **ruta estática** desde cero. Le indicaremos a un router cómo llegar a una red que no conoce y crearemos una **ruta por defecto** que se encarga de todos los demás destinos a la vez.

## Rutas estáticas de un vistazo

| Elemento | Detalle |
| --- | --- |
| Forma del comando | `ip route <red de destino> <máscara de subred> <IP del siguiente salto>` |
| Ejemplo | `ip route 2.2.2.0 255.255.255.0 192.168.12.2` |
| Ruta por defecto | `ip route 0.0.0.0 0.0.0.0 <IP del siguiente salto>`, coincide con cualquier red |
| En la tabla de rutas | `S 2.2.2.0 [1/0] via 192.168.12.2` (AD 1, métrica 0) |
| Regla de selección | Si coinciden varias entradas, se usa la **más específica (prefijo más largo)** |
| Inconveniente | Con muchos routers hay muchas rutas que configurar, y nada se redirige solo si cae un enlace |

---

## 1. Topología del laboratorio

La red tiene dos sedes: la oficina central (HQ) y una sucursal (Branch).

![Static route lab: HQ and Branch](../images/srt-topology.svg)

HQ y Branch comparten el enlace 192.168.12.0/24, y detrás de Branch está la red **2.2.2.0/24**. El objetivo es que HQ llegue a 2.2.2.0/24.

> La figura original de la topología marca la interfaz de Branch hacia 2.2.2.0/24 como `Fa1/0`, pero la configuración y las tablas de rutas de las capturas usan `FastEthernet0/1`. La figura de esta lección sigue las capturas.

---

## 2. Configurar las interfaces

En HQ pasamos primero al modo privilegiado y luego al modo de configuración.

```
HQ#en
HQ#conf t
```

Después asignamos una dirección IP a la interfaz. No olvides el `no shutdown` que la activa.

```
HQ(config)#int f0/0
HQ(config-if)#ip add 192.168.12.1 255.255.255.0
HQ(config-if)#no shut
```

Branch recibe el mismo tratamiento en su interfaz de 192.168.12.0/24.

```
BRANCH>en
BRANCH#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BRANCH(config)#int f0/0
BRANCH(config-if)#ip add 192.168.12.2 255.255.255.0
BRANCH(config-if)#no shut
```

También configuramos la interfaz de Branch del lado de 2.2.2.0/24.

```
BRANCH(config-if)#int f0/1
BRANCH(config-if)#ip add 2.2.2.2 255.255.255.0
BRANCH(config-if)#no shut
```

---

## 3. Comprobar las tablas de rutas

El comando `show ip route` muestra la tabla de rutas de cada router. Es la tabla que el router consulta para decidir adónde enviar un paquete IP. Por defecto, un router solo conoce sus **redes conectadas directamente**: como hemos puesto una dirección IP y una máscara en una interfaz, el router también conoce la red a la que pertenece esa interfaz.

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

- HQ solo conoce 192.168.12.0/24.
- Branch conoce 192.168.12.0/24 y 2.2.2.0/24.

HQ no tiene ninguna entrada para 2.2.2.0/24, así que no sabe cómo llegar. Enviemos un ping para ver qué pasa.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

El ping falla. HQ buscó 2.2.2.0/24 en su tabla de rutas, no encontró nada y **descartó** los paquetes.

---

## 4. Añadir la ruta estática

Con una ruta estática le enseñaremos a HQ el camino hacia 2.2.2.0/24. El comando es `ip route`.

```
HQ(config)#ip route 2.2.2.0 255.255.255.0 192.168.12.2
HQ(config)#
```

- `2.2.2.0` es la red de destino.
- `255.255.255.0` es la máscara de subred de esa red.
- `192.168.12.2` es el siguiente salto: la dirección IP del router Branch.

Dicho de forma sencilla: "envía el tráfico para 2.2.2.0/24 a 192.168.12.2 (Branch)". Miremos otra vez la tabla de rutas.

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

Ya aparece la entrada 2.2.2.0/24. La `S` delante indica una ruta estática, y `[1/0]` significa distancia administrativa 1 y métrica 0. Repitamos el ping.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/1 ms
```

Esta vez funciona. En resumen: cuando un paquete IP llega a un router, este busca la red de destino en su tabla de rutas. Si encuentra una coincidencia, reenvía el paquete en esa dirección; si no, lo descarta.

---

## 5. Ruta por defecto

Las rutas estáticas son útiles en otra situación. Ahora HQ está conectado a un ISP (proveedor de servicios de Internet).

![Default route: everything unknown goes to the ISP](../images/srt-default-route.svg)

Internet contiene una cantidad enorme de redes. ¿Tienen que estar todas en nuestra tabla de rutas? En absoluto: basta con una sola **ruta por defecto**.

> La figura original marca la interfaz de HQ hacia el ISP como `Fa1/0`, mientras que el texto y las capturas usan `FastEthernet0/1`. La figura de esta lección sigue las capturas.

Empezamos dando una dirección IP a la FastEthernet 0/1 de HQ.

```
HQ(config)#int f0/1
HQ(config-if)#ip add 1.2.3.2 255.255.255.0
HQ(config-if)#no shut
```

Comprobar la conectividad es una buena costumbre. Hagamos ping al router del ISP.

```
HQ#ping 1.2.3.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.2.3.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

El ISP es alcanzable. Ahora mismo HQ solo conoce la red conectada directamente 1.2.3.0/24.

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

Para llegar a Internet, configuramos una ruta por defecto.

```
HQ(config)#ip route 0.0.0.0 0.0.0.0 1.2.3.1
```

- El primer `0.0.0.0` es la dirección de red, que aquí significa **cualquier red**.
- El segundo `0.0.0.0` es la máscara de subred; todo ceros significa **cualquier máscara**.
- `1.2.3.1` es el siguiente salto: la dirección IP del router del ISP.

Como esta ruta coincide con cualquier red, se llama **ruta por defecto**. Siempre que el router no sepa adónde mandar un paquete, se lo pasa al ISP, y entregarlo a partir de ahí pasa a ser trabajo del ISP.

---

## 6. Gana la ruta más específica

Un router **siempre usa la entrada coincidente más específica** de su tabla de rutas. Tomemos como ejemplo el siguiente router.

```
HQ#sh ip route static
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
S       192.168.1.0/24 [1/0] via 10.2.2.2
S       192.168.1.128/25 [1/0] via 10.3.3.2
```

Llega un paquete con destino **192.168.1.140**. ¿Va a 10.2.2.2 o a 10.3.3.2?

![The most specific route wins](../images/srt-longest-match.svg)

Las dos entradas contienen 192.168.1.140, pero **192.168.1.128/25** es más específica (su prefijo es más largo). Por eso el paquete se envía a **10.3.3.2**.

---

## 7. El inconveniente de las rutas estáticas

Las rutas estáticas también tienen un lado malo. Fíjate en esta red con más routers y más redes.

![Static routes do not scale](../images/srt-many-routers.svg)

Para que todos los routers lleguen a todas las redes hacen falta muchas rutas estáticas. Además, **no hay respaldo**: si cae un enlace, un administrador tiene que editar las rutas estáticas a mano para enviar el tráfico por otro lado. Una red así encaja mejor con el **enrutamiento dinámico**.

---

## Resumen

- Por defecto, un router solo conoce sus **redes conectadas directamente** y descarta los paquetes cuyo destino no está en su tabla de rutas.
- Ruta estática: `ip route <red> <máscara> <siguiente salto>`. Aparece en la tabla de rutas como `S ... [1/0] via <siguiente salto>`.
- Ruta por defecto: `ip route 0.0.0.0 0.0.0.0 <siguiente salto>`. Coincide con cualquier red, así que envía todos los destinos desconocidos a un solo lugar, como un ISP.
- Si coinciden varias entradas, se elige la **más específica (prefijo más largo)**. Ejemplo: para 192.168.1.140, la /25 gana a la /24.
- En redes con muchos routers, las rutas estáticas suponen mucha configuración y ningún desvío automático tras un fallo, así que encaja mejor el **enrutamiento dinámico**.

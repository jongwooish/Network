# Introduction to Administrative Distance (AD)

[한국어](../06-Introduction-to-Administrative-Distance-AD.md) | [English](06-Introduction-to-Administrative-Distance-AD.en.md) | [日本語](06-Introduction-to-Administrative-Distance-AD.ja.md) | [简体中文](06-Introduction-to-Administrative-Distance-AD.zh-CN.md) | **Español** | [Français](06-Introduction-to-Administrative-Distance-AD.fr.md)

La **distancia administrativa (Administrative Distance, AD)** es un concepto de enrutamiento que a muchos estudiantes de CCNA les cuesta entender. En esta breve lección explicaré qué es la distancia administrativa y cómo funciona. El valor de AD que dimos a la ruta estática flotante en la lección anterior, [IPv6 Static Route](../../05-IPv6-Static-Route/README/05-IPv6-Static-Route.es.md), es precisamente esta distancia administrativa.

## La distancia administrativa de un vistazo

| Elemento | Detalle |
| --- | --- |
| Qué es | Un valor que decide en qué fuente confiar cuando varias fuentes (protocolos de enrutamiento, rutas estáticas, …) ofrecen una ruta al mismo destino |
| Regla de comparación | **Cuanto más baja, mejor.** La ruta con la AD más baja entra en la tabla de rutas |
| Valores típicos | Conectada directamente 0, ruta estática 1, EIGRP 90, OSPF 110, RIP 120 |
| Dónde se ve | El primer número entre corchetes `[AD/métrica]` en `show ip route` |

---

## 1. Por qué hace falta la distancia administrativa

Veamos un ejemplo. Una red ejecuta a la vez dos protocolos de enrutamiento, **OSPF y EIGRP**, y ambos dan información de rutas a R1.

![Two routing protocols, one destination: which path?](../images/ad-two-protocols.svg)

- EIGRP le dice a R1 que envíe los paquetes IP por el camino de arriba.
- OSPF le dice a R1 que envíe los paquetes IP por el camino de abajo.

¿Qué información de enrutamiento usamos? ¿Las dos? ¿OSPF? ¿EIGRP?

Cuando dos protocolos de enrutamiento nos dan información sobre la **misma red de destino**, hay que elegir una, porque no se puede ir a la izquierda y a la derecha a la vez. El valor que miramos es la **distancia administrativa (AD)**.

---

## 2. La lista de distancias administrativas

Estos son los valores típicos de distancia administrativa:

| Origen de la ruta | Distancia administrativa |
| --- | --- |
| Directly connected (conectada directamente) | 0 |
| Static route (ruta estática) | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

**Cuanto más baja es la distancia administrativa, mejor.**

- Una **ruta conectada directamente** tiene una AD de **0**. Tiene sentido: nada es más seguro que una red conectada al propio router.
- Una **ruta estática** tiene una AD muy baja, **1**, porque se configura a mano. Por eso a veces se usa una ruta estática para "anular" la decisión de un protocolo de enrutamiento.
- **EIGRP** tiene **90**, lógico para el protocolo de enrutamiento propio de Cisco. **OSPF** tiene **110** y **RIP** tiene **120**.

En el ejemplo anterior, la AD de EIGRP (90) es más baja (mejor) que la de OSPF (110), así que **la información de EIGRP** entra en la tabla de rutas.

---

## 3. Comprobarlo en un router real

Veámoslo en un router real. Esta es la topología:

![Administrative distance lab topology](../images/ad-topology.svg)

R1 está conectado a R2 y a R3. Esta es la tabla de rutas de R1:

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

R1 aprendió **2.2.2.0/24** mediante **RIP**. Entre corchetes aparece `[120/1]`: **120 es la distancia administrativa** y **1 es la métrica**. En RIP, la métrica es el número de saltos.

R1 también tiene una ruta estática para **3.3.3.0/24** hacia R3. Entre corchetes aparece `[1/0]`: **1 es la distancia administrativa**, y como una ruta estática no tiene métrica, esta es **0**.

![Reading the brackets in show ip route](../images/ad-brackets.svg)

---

## Resumen

- Cuando varias fuentes ofrecen el mismo destino, el router pone en la tabla de rutas la ruta con la **distancia administrativa (AD) más baja**.
- Valores típicos: **conectada directamente 0, ruta estática 1, EIGRP 90, OSPF 110, RIP 120**.
- Con una AD de 1, una ruta estática gana a las rutas aprendidas por protocolos de enrutamiento; por eso sirve para anular la decisión de un protocolo.
- Si OSPF y EIGRP ofrecen el mismo destino, se elige la ruta de **EIGRP (90)**, que tiene la AD más baja.
- En `show ip route`, como en `[120/1]`, el primer número entre corchetes es la **AD** y el segundo es la **métrica**. Una ruta estática muestra `[1/0]`.

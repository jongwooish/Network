# IPv6 Static Route

[한국어](../05-IPv6-Static-Route.md) | [English](05-IPv6-Static-Route.en.md) | [日本語](05-IPv6-Static-Route.ja.md) | [简体中文](05-IPv6-Static-Route.zh-CN.md) | **Español** | [Français](05-IPv6-Static-Route.fr.md)

Si sabes configurar una ruta estática IPv4, las **rutas estáticas IPv6** no te resultarán difíciles. Los comandos y la sintaxis son casi iguales; solo cambian unos pocos detalles. En esta lección configuraremos todos los tipos de ruta estática IPv6. Para enviar solo cierto tráfico a otro siguiente salto, consulta la lección anterior, [Policy Based Routing (PBR)](../../04-Policy-Based-Routing-PBR/README/04-Policy-Based-Routing-PBR.es.md).

## Rutas estáticas IPv6 de un vistazo

| Tipo de ruta | Destino de ejemplo | Forma del comando |
| --- | --- | --- |
| Ruta estática a un prefijo | `2001:DB8:2:2::/64` | `ipv6 route 2001:db8:2:2::/64 <siguiente salto>` |
| Ruta estática por defecto | `::/0` | `ipv6 route ::/0 <siguiente salto>` |
| Ruta estática de host | `2001:DB8:2:2::2/128` | `ipv6 route 2001:db8:2:2::2/128 <siguiente salto>` |
| Ruta estática flotante | `2001:DB8:23:23::/64` | `ipv6 route <prefijo> <siguiente salto> <AD>` |

| Tipo de `<siguiente salto>` | Ejemplo | Condición |
| --- | --- | --- |
| Interfaz de salida | `s0/0/0` | Solo funciona en interfaces punto a punto |
| Dirección unicast global | `2001:db8:12:12::2` | El router busca la interfaz de salida en su tabla de rutas |
| Dirección link-local | `s0/0/0 FE80::2E0:B0FF:FE0B:8801` | Hay que indicar también la interfaz de salida |

---

## 1. Topología del laboratorio

Usaremos la siguiente topología.

![IPv6 static route lab topology](../images/ipv6-topology.svg)

R1 y R2 están conectados con un enlace serie. R2 tiene una interfaz loopback con la dirección IPv6 **2001:DB8:2:2::2/64**. Veamos si R1 puede alcanzar esta dirección.

El siguiente salto se puede indicar de las tres formas siguientes. Las tres sirven igual para todos los tipos de ruta que vienen a continuación.

![Three ways to point an IPv6 static route at R2](../images/ipv6-next-hop-types.svg)

---

## 2. Ruta estática a un prefijo

Empecemos por el ejemplo más sencillo: una ruta estática hacia el prefijo que queremos alcanzar, **2001:DB8:2:2::/64**.

### 2-1. Interfaz de salida

Igual que en IPv4, se puede usar una interfaz como siguiente salto. Solo funciona en **interfaces punto a punto**.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0
```

La tabla de rutas queda así:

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

Veamos si funciona:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 6/7/8 ms
```

El ping funciona.

Si haces lo mismo con una interfaz FastEthernet, el router acepta el comando pero el ping falla. **No se puede usar en interfaces multiacceso.**

### 2-2. Siguiente salto unicast global

En lugar de una interfaz de salida, también se puede indicar una **dirección unicast global** como siguiente salto.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2
R1(config)#
```

La tabla de rutas queda así:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via 2001:DB8:12:12::2
```

Veamos si funciona:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

Ningún problema.

En lugar de una dirección unicast global también puedes usar una **dirección local única (unique local address)**, el equivalente IPv6 de una dirección privada IPv4.

### 2-3. Siguiente salto link-local

Una diferencia entre IPv4 e IPv6 es que IPv6 **crea una dirección link-local en cada interfaz**. Protocolos de enrutamiento como RIPng, EIGRP y OSPFv3 también usan estas direcciones link-local como siguiente salto. Veamos la dirección link-local de R2.

```
R2#sh ipv6 int serial 0/0/0
Serial0/0/0 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::2E0:B0FF:FE0B:8801
```

Usémosla como siguiente salto. Con un siguiente salto unicast global, el router puede consultar su tabla de rutas para saber qué interfaz de salida usar. Con una dirección link-local no tiene forma de saberlo, así que hay que indicar **la interfaz de salida y la dirección link-local a la vez**.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

La tabla de rutas queda así:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Para asegurarnos, hagamos un ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

Sin problemas.

---

## 3. Ruta estática por defecto

Igual que en IPv4, se puede crear una **ruta estática por defecto**. Una ruta por defecto tiene todo ceros (`::`) y una longitud de prefijo `/0`, el equivalente de `0.0.0.0/0` en IPv4. Probemos las tres opciones: interfaz de salida, unicast global y dirección link-local.

### 3-1. Interfaz de salida

Primero, la interfaz de salida:

```
R1(config)#ipv6 route ::/0 s0/0/0
R1(config)#
```

Esta es la tabla de rutas:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via Serial0/0/0, directly connected
```

Hagamos un ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 3-2. Siguiente salto unicast global

Ahora usemos una dirección unicast global como siguiente salto en lugar de la interfaz de salida:

```
R1(config)#ipv6 route ::/0 2001:db8:12:12::2
R1(config)#
```

Esta es la tabla de rutas:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via 2001:DB8:12:12::2
```

Hagamos un ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

Pasemos a la siguiente opción.

### 3-3. Siguiente salto link-local

Cambiemos la dirección unicast global del siguiente salto por una dirección link-local:

```
R1(config)#ipv6 route ::/0 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

Esta es la tabla de rutas:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Hagamos un ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

El ping funciona.

---

## 4. Ruta estática de host

También se puede crear una ruta estática hacia una sola dirección IPv6. Se llama **ruta estática de host**. Los ejemplos son los mismos que antes, pero esta vez creamos una entrada para **2001:DB8:2:2::2/128**, algo parecido a usar una máscara `/32` en IPv4.

### 4-1. Interfaz de salida

Primero, la interfaz de salida:

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0
R1(config)#
```

Esta es la tabla de rutas:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via Serial0/0/0, directly connected
```

Hagamos un ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-2. Siguiente salto unicast global

Usemos una dirección unicast global como siguiente salto:

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 2001:db8:12:12::2
R1(config)#
```

Esta es la tabla de rutas:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via 2001:DB8:12:12::2
```

Hagamos un ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-3. Siguiente salto link-local

Por último, una dirección link-local como siguiente salto:

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

Esta es la tabla de rutas de R1:

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

Hagamos otro ping:

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

---

## 5. Ruta estática flotante

También se puede configurar una **ruta estática flotante**. Para probarla necesitamos un router más.

![IPv6 floating static route: R3 primary, R2 backup](../images/ipv6-floating.svg)

Se añade R3 a la topología y se configura la misma dirección loopback (2001:DB8:23:23::23) en R2 y en R3. Normalmente **R3 es el camino principal**; cuando ese enlace cae, queremos usar **R2**.

> El original describe la dirección loopback como `2001:DB8:23:23::23/128`, pero las rutas estáticas y las tablas de rutas de las capturas usan el prefijo `2001:DB8:23:23::/64`. Esta lección sigue las capturas.

Esta es la ruta estática que convierte a R3 en el camino principal:

```
R1(config)#ipv6 route 2001:db8:23:23::/64 2001:db8:13:13::3
R1(config)#
```

### 5-1. Interfaz de salida

Probemos primero con la interfaz de salida. La ruta estática queda así:

```
R1(config)#ipv6 route 2001:db8:23:23::/64 s0/0/0 2
R1(config)#
```

Fíjate en la **distancia administrativa (AD) de 2** al final del comando. Con las dos interfaces activas, R1 envía todo el tráfico a R3:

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

Se ve que la distancia administrativa por defecto es **1**. Apaguemos la interfaz FastEthernet 0/0 para probar la ruta estática flotante:

```
R1(config)#int f0/0
R1(config-if)#shut
```

Veamos otra vez la tabla de rutas:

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

Ahora **se ha instalado la entrada hacia R2**. En la tabla de rutas también se ve el valor de distancia administrativa **2**.

### 5-2. Siguiente salto unicast global

En lugar de la interfaz de salida, también se puede usar una dirección unicast global como siguiente salto:

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2 2
```

Entonces la tabla de rutas queda así:

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via 2001:DB8:12:12::2
```

### 5-3. Siguiente salto link-local

O usar una dirección link-local como siguiente salto:

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:F7FF:FE41:3E01 2
R1(config)#
```

Esta es la tabla de rutas:

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via FE80::2E0:F7FF:FE41:3E01, Serial0/0/0
```

> En el original, las capturas de 5-2 y 5-3 usan `2001:DB8:2:2::/64` como destino en lugar de `2001:DB8:23:23::/64`, y la dirección link-local es `FE80::2E0:F7FF:FE41:3E01` en vez de la `FE80::2E0:B0FF:FE0B:8801` vista en la sección 2. La forma del comando (AD 2 después del siguiente salto) es la misma, así que las capturas se muestran tal cual.

---

## Resumen

- Una ruta estática IPv6 tiene la forma `ipv6 route <prefijo>/<longitud> <siguiente salto> [AD]`, casi igual que `ip route` en IPv4.
- Tipos de ruta: **ruta a prefijo** (`/64`), **ruta por defecto** (`::/0`, el `0.0.0.0/0` de IPv4), **ruta de host** (`/128`, el `/32` de IPv4) y **ruta flotante** (AD al final).
- Indicar solo la **interfaz de salida** funciona únicamente en interfaces punto a punto. En interfaces multiacceso como FastEthernet el comando se acepta, pero el ping falla.
- Con un siguiente salto **unicast global** (o local único), el router busca la interfaz de salida en su tabla de rutas.
- Un siguiente salto **link-local** no indica a qué enlace pertenece, así que hay que dar **también la interfaz de salida**, como en `s0/0/0 FE80::...`. Las direcciones link-local se comprueban con `show ipv6 interface`.
- Una ruta estática flotante lleva una AD mayor que la ruta principal (1 por defecto), por ejemplo `2`. Cuando la ruta principal desaparece, se instala como `[2/0]`.

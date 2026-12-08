# AD Configuration

[한국어](../07-AD-Configuration.md) | [English](07-AD-Configuration.en.md) | [日本語](07-AD-Configuration.ja.md) | [简体中文](07-AD-Configuration.zh-CN.md) | **Español** | [Français](07-AD-Configuration.fr.md)

En la lección anterior, [Introduction to Administrative Distance (AD)](../../06-Introduction-to-Administrative-Distance-AD/README/06-Introduction-to-Administrative-Distance-AD.es.md), vimos qué es la distancia administrativa. La distancia administrativa no es un valor fijo: **se puede cambiar**. En esta lección usaremos el comando `distance` para cambiar la distancia administrativa de EIGRP, OSPF y RIP.

## Configuración de la AD de un vistazo

| Alcance del cambio | Comando (modo de configuración del router) | Resultado de ejemplo |
| --- | --- | --- |
| Todo EIGRP interno/externo | `distance eigrp <interno> <externo>` | `distance eigrp 90 160` → EIGRP externo 170 → 160 |
| Rutas aprendidas de un vecino concreto | `distance <AD> <dirección origen> <wildcard>` | `distance 160 192.168.13.3 0.0.0.255` |
| Por tipo de ruta OSPF | `distance ospf external <AD> inter-area <AD> intra-area <AD>` | Externa 150, entre áreas 80, dentro del área 80 |
| Solo prefijos concretos | `distance <AD> <origen> <wildcard> <ACL>` | 1.1.1.0/24 que coincide con `MY_PREFIXES` → 70 |

---

## 1. Repaso de la distancia administrativa

Cuando dos o más fuentes te dan información sobre el mismo prefijo, tienes que elegir cuál usar. Por ejemplo, para llegar a la red X, OSPF puede decirte que vayas a la "izquierda" y EIGRP a la "derecha". No puedes poner ambas rutas hacia la red X en la tabla de rutas.

La distancia administrativa resuelve esto. Cuando dos fuentes nos informan sobre exactamente la misma red, decidimos mirando la distancia administrativa. Estos son los valores por defecto de cada fuente:

| Source | Administrative Distance |
| --- | --- |
| Directly connected | 0 |
| Static route | 1 |
| EIGRP summary | 5 |
| External BGP | 20 |
| EIGRP | 90 |
| IGRP | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| ODR | 160 |
| External EIGRP | 170 |
| Internal BGP | 200 |
| Unknown | 255 |

**Cuanto más baja, mejor.** EIGRP (90) tiene una distancia administrativa más baja que OSPF (110), así que en el ejemplo anterior usamos EIGRP.

Ten en cuenta dos cosas:

- La distancia administrativa es **solo local** y puede ser distinta en cada router.
- La distancia administrativa **se puede cambiar**.

Sobre todo cuando usamos redistribución, a veces hay que cambiar la distancia administrativa. El alcance del cambio se divide en los tres grupos siguientes.

![Three ways to change administrative distance](../images/adcfg-scopes.svg)

---

## 2. Cambiar la distancia administrativa de EIGRP

En el modo de configuración de EIGRP, el comando `distance eigrp` cambia la distancia administrativa de EIGRP de forma global.

![distance eigrp 90 160](../images/adcfg/01-eigrp-distance.png)

El primer valor es para **EIGRP interno** y el segundo para **EIGRP externo**. EIGRP interno mantiene su AD de 90, y EIGRP externo usa **160** en lugar del valor por defecto 170.

También puedes indicar una dirección de origen y cambiar la distancia administrativa solo de las **rutas aprendidas de un vecino concreto**.

![distance 160 192.168.13.3 0.0.0.255](../images/adcfg/02-eigrp-distance-source.png)

El cambio se ve en la tabla de rutas:

![show ip route eigrp: AD 160](../images/adcfg/03-eigrp-route-160.png)

En la tabla de rutas de R1, las rutas aprendidas a través de 192.168.13.3 tienen ahora una AD de **160**.

> El original dice que "las redes externas de R1 tienen ahora una AD de 160", pero las dos rutas de la captura son EIGRP interno (`D`), no externo (`D EX`). El resultado encaja con el comando `distance 160 192.168.13.3 0.0.0.255`, que cambia la AD de todas las rutas aprendidas de ese vecino.

---

## 3. Cambiar la distancia administrativa de OSPF

También se puede cambiar la distancia administrativa de otros protocolos de enrutamiento. En OSPF se pueden cambiar por separado las distancias **externa, entre áreas (inter-area) y dentro del área (intra-area)**.

![distance ospf external 150 inter-area 80 intra-area 80](../images/adcfg/04-ospf-distance.png)

En este ejemplo la distancia externa (LSA externos de tipo 5 y 7) es **150**, la distancia entre áreas **80** y la distancia dentro del área **80**. Ahora este router prefiere la información de OSPF a la de EIGRP (AD 90).

---

## 4. Cambiar solo prefijos concretos

El inconveniente de los dos ejemplos anteriores es que se aplican a **todos los prefijos**. También se puede cambiar la distancia administrativa solo de ciertos prefijos.

![distance 70 ... MY_PREFIXES + standard ACL](../images/adcfg/05-rip-distance-acl.png)

El comando `distance` se combina con una lista de acceso estándar llamada **MY_PREFIXES**. El origen `0.0.0.0 255.255.255.255` significa cualquier vecino, y solo las redes que coinciden con esta lista de acceso (1.1.1.0/24) cambian su AD a **70**. Veamos la tabla de rutas:

![show ip route rip: AD 70](../images/adcfg/06-rip-route-70.png)

La distancia administrativa de la red 1.1.1.0/24 es ahora **70**.

---

## Resumen

- La distancia administrativa es un **valor local de cada router** y se cambia con el comando `distance`. Hace falta sobre todo con redistribución.
- EIGRP: `distance eigrp <interno> <externo>` cambia los valores interno (90 por defecto) y externo (170 por defecto).
- `distance <AD> <origen> <wildcard>` cambia la AD solo de las rutas aprendidas de ese origen (vecino).
- OSPF: `distance ospf external/inter-area/intra-area` cambia la AD por tipo de ruta. Bajada a 80, OSPF gana a EIGRP (90).
- Añadiendo una lista de acceso (`distance 70 0.0.0.0 255.255.255.255 MY_PREFIXES`) se cambia la AD de **solo ciertos prefijos**.
- El resultado se comprueba con el primer número de `[AD/métrica]` en `show ip route`.

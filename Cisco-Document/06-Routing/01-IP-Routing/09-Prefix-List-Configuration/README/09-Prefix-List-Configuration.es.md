# Prefix-List Configuration

[English](../09-Prefix-List-Configuration.md) | [한국어](09-Prefix-List-Configuration.ko.md) | [日本語](09-Prefix-List-Configuration.ja.md) | [简体中文](09-Prefix-List-Configuration.zh-CN.md) | **Español** | [Français](09-Prefix-List-Configuration.fr.md)

En la lección anterior, [Static Route Configuration](../../08-Static-Route-Configuration/README/08-Static-Route-Configuration.es.md), le indicamos las redes al router a mano. Cuando las rutas se aprenden de forma dinámica, a menudo queremos **filtrar** algunas. Una lista de acceso puede coincidir con direcciones, pero no le resulta fácil expresar "cualquier red dentro de 10.0.0.0 con una máscara entre /24 y /28". Una **lista de prefijos (prefix-list)** lo hace en una sola línea. En esta lección usamos listas de prefijos como filtros de rutas en EIGRP y repasamos paso a paso los operadores `ge` y `le`.

## Las listas de prefijos de un vistazo

| Elemento | Detalle |
| --- | --- |
| Forma del comando | `ip prefix-list <nombre> [seq <n>] permit\|deny <red>/<longitud> [ge <n>] [le <n>]` |
| Dos comprobaciones | ① la dirección está dentro de `<red>/<longitud>` ② la longitud de máscara de la ruta cumple `ge`/`le` |
| `ge` / `le` | Mayor o igual / menor o igual que una longitud de prefijo (`/20` o más, `/19` o menos…) |
| Sin `ge`/`le` | La longitud debe ser exactamente la escrita (`0.0.0.0/0` solo coincide con la ruta por defecto) |
| Coincidir con todo | `permit 0.0.0.0/0 le 32` (como `permit ip any any`) |
| Aplicar como filtro de rutas (EIGRP) | `distribute-list prefix <nombre> in` dentro de `router eigrp` |
| Final de la lista | Un **deny** implícito para todo lo que no coincide |

---

## 1. Topología del laboratorio

Usamos dos routers con EIGRP.

![Prefix-list lab topology](../images/pfx-topology.svg)

R2 tiene varias interfaces loopback y las anunciamos en EIGRP para que R1 tenga muchos prefijos que filtrar. R1 solo anuncia el enlace hacia R2.

![R1 EIGRP configuration](../images/pfx/01-eigrp-r1.png)

![R2 EIGRP configuration](../images/pfx/02-eigrp-r2.png)

Con EIGRP en marcha, R1 aprende las cuatro redes loopback de R2.

![R1 routing table before filtering](../images/pfx/03-route-before.png)

---

## 2. Una primera lista de prefijos: denegar una red

Empecemos por algo sencillo: filtrar **172.16.1.0/24** y permitir todo lo demás.

![prefix-list FILTERTHIS](../images/pfx/04-prefix-list-filterthis.png)

- El comando `ip prefix-list` crea la lista. Se parece un poco a una lista de acceso, pero en lugar de una máscara wildcard escribimos el **número de bits** (`/24`).
- `seq 5` deniega 172.16.1.0/24.
- `seq 10` permite `0.0.0.0/0 le 32`: cualquier red con máscara de /32 o menos, es decir, **todas las redes**. Hace lo mismo que `permit ip any any` en una lista de acceso.

Después la aplicamos en R1 como filtro de entrada de EIGRP con `distribute-list prefix FILTERTHIS in` dentro de `router eigrp 12`.

> En el original, la captura de la aplicación del filtro vuelve a mostrar las dos líneas `ip prefix-list` en lugar del comando `distribute-list`. El comando aparece más adelante, cuando se elimina con `no distribute-list prefix FILTERTHIS in` (sección 3).

![R1 routing table with FILTERTHIS](../images/pfx/05-route-filterthis.png)

172.16.1.0/24 ha desaparecido y las demás redes siguen ahí.

---

## 3. El operador `le`

La verdadera potencia de las listas de prefijos está en **`ge` (mayor o igual)** y **`le` (menor o igual)**. Además del rango de direcciones, comprueban la **longitud de prefijo** de la ruta.

![Reading a prefix-list entry: range + prefix length](../images/pfx-ge-le.svg)

Tomemos `permit 10.0.0.0/8 le 19`. Una ruta se permite cuando está dentro de 10.0.0.0/8 **y** su máscara es /19 o más corta.

- 10.0.0.0/21 → dentro del rango, pero /21 es más larga que /19 → **denegada**
- 10.0.0.0/17 → dentro del rango y /17 no pasa de /19 → **permitida**

Probémoslo en los routers. Primero añadimos en R2 loopbacks con máscaras distintas.

![R2 new loopbacks](../images/pfx/06-r2-new-loopbacks.png)

Y las anunciamos en EIGRP.

![R2 advertises 10.0.0.0](../images/pfx/07-eigrp-r2-network-10.png)

Quitamos el filtro anterior de R1.

![Removing FILTERTHIS](../images/pfx/08-remove-filterthis.png)

Ahora R1 ve todas las redes de 172.16.0.0/16 y de 10.0.0.0/8.

![R1 routing table with all networks](../images/pfx/09-route-all-networks.png)

Aplicamos la nueva lista de prefijos, RENETEST:

![distribute-list prefix RENETEST in](../images/pfx/10-apply-renetest.png)

![R1 routing table with RENETEST](../images/pfx/11-route-renetest.png)

Solo quedan cuatro rutas. Veamos de nuevo la lista de prefijos:

![show ip prefix-list RENETEST](../images/pfx/12-show-renetest.png)

- Todo lo de **172.16.0.0/16** se filtra: la lista no lo permite y cae en el deny implícito.
- **10.1.0.0/16, 10.2.0.0/17, 10.3.0.0/18 y 10.4.0.0/19** se permiten: están dentro de 10.0.0.0/8 y son /19 o más cortas.
- **10.5.0.0/20** y **10.6.0.0/21** se filtran: están dentro del rango, pero la máscara es más larga que /19.

> El texto original dice "10.4.0.0/16 … tiene una máscara /19", pero la tabla de rutas de la captura muestra **10.4.0.0/19**. Esta lección sigue la captura.

---

## 4. El operador `ge`

Ahora `permit 10.0.0.0/8 ge 20`: dentro de 10.0.0.0/8 **y** con una máscara de /20 o más larga.

- 10.55.55.0/25 → dentro del rango, /25 es /20 o más → **permitida**
- 10.60.0.0/19 → dentro del rango, pero /19 es más corta que /20 → **denegada**
- 192.168.12.0/25 → la máscara encaja, pero no está dentro de 10.0.0.0/8 → **denegada**

Creamos RENETEST2, quitamos el filtro anterior y aplicamos el nuevo.

![RENETEST2 ge 20](../images/pfx/13-renetest2.png)

![R1 routing table with RENETEST2](../images/pfx/14-route-renetest2.png)

- 172.16.0.0/16 vuelve a filtrarse.
- Las redes de 10.0.0.0/8 con máscara más corta que /20 se filtran.
- Solo quedan las de /20 o más: **10.5.0.0/20** y **10.6.0.0/21**.

---

## 5. Combinar `ge` y `le`

Los dos operadores se pueden usar juntos. `permit 10.0.0.0/8 ge 16 le 18` permite las redes de 10.0.0.0/8 con máscara **/16, /17 o /18**.

- 10.22.0.0/18 → **permitida**
- 10.55.0.0/26 → /26 está fuera de 16–18 → **denegada**
- 10.4.4.0/14 → /14 está fuera de 16–18 → **denegada**
- 192.168.12.0/18 → la máscara encaja, pero no está dentro de 10.0.0.0/8 → **denegada**

![RENETEST3 ge 16 le 18](../images/pfx/15-renetest3.png)

![R1 routing table with RENETEST3](../images/pfx/16-route-renetest3.png)

Solo quedan **10.1.0.0/16, 10.2.0.0/17 y 10.3.0.0/18**. Los tres filtros, uno al lado del otro:

![Which routes pass each prefix-list?](../images/pfx-results.svg)

---

## 6. Más ejemplos

Una sola línea basta para describir condiciones muy flexibles. Algunos más para practicar la lectura:

![CLASSB](../images/pfx/17-classb.png)

`128.0.0.0/2 ge 17`: /2 solo comprueba los dos primeros bits (`10`), lo que abarca todo el rango de **clase B** (128–191). Permite cualquier subred de clase B con máscara **/17 o más larga**.

![ALL](../images/pfx/18-all.png)

`0.0.0.0/0 le 32`: el rango es todo el espacio de direcciones y la máscara puede ser cualquiera hasta /32, así que coincide con **todas las redes**.

![DEFAULTROUTE](../images/pfx/19-default-route.png)

`0.0.0.0/0` sin `ge` ni `le`: la longitud debe ser exactamente /0, así que coincide **solo con la ruta por defecto**.

![CLASSA](../images/pfx/20-classa.png)

`0.0.0.0/1 le 27`: /1 solo comprueba el primer bit (`0`), lo que abarca todo el rango de **clase A** (0–127). Permite cualquier subred de clase A con máscara **/27 o más corta**.

La mejor forma de familiarizarse es configurar unas cuantas listas de prefijos en tus propios routers y revisar la tabla de rutas cada vez.

---

## Resumen

- Una lista de prefijos comprueba dos cosas: el **rango de direcciones** (`red/longitud`) y la **longitud de prefijo** de la ruta (`ge`/`le`).
- `le n`: máscara /n o más corta. `ge n`: máscara /n o más larga. `ge a le b`: máscara entre /a y /b.
- Sin `ge`/`le`, la longitud debe coincidir exactamente: `0.0.0.0/0` = solo la ruta por defecto, `0.0.0.0/0 le 32` = todo.
- Las entradas se comprueban en orden de `seq`, y lo que no coincide cae en el **deny implícito**. Añade `permit 0.0.0.0/0 le 32` para dejar pasar el resto.
- Como filtro de rutas de EIGRP: `distribute-list prefix <nombre> in`. Comprueba la lista con `show ip prefix-list` y el resultado con `show ip route eigrp`.

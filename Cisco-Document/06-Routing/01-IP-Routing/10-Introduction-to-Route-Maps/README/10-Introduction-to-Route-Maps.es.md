# Introduction to Route-Maps

[English](../10-Introduction-to-Route-Maps.md) | [한국어](10-Introduction-to-Route-Maps.ko.md) | [日本語](10-Introduction-to-Route-Maps.ja.md) | [简体中文](10-Introduction-to-Route-Maps.zh-CN.md) | **Español** | [Français](10-Introduction-to-Route-Maps.fr.md)

En la lección anterior, [Prefix-List Configuration](../../09-Prefix-List-Configuration/README/09-Prefix-List-Configuration.es.md), usamos una lista de prefijos para decidir qué rutas se permiten. Un **route-map** va un paso más allá: funciona como un **programa "if-then"** en un equipo Cisco. Comprueba condiciones y, cuando coinciden, también puede **fijar (set)** un valor. En esta lección vemos cómo se procesan los route-maps, probamos en un laboratorio todas las combinaciones de permit/deny, comprobamos varias condiciones a la vez y, por último, cambiamos una métrica con `set`.

## Los route-maps de un vistazo

| Elemento | Detalle |
| --- | --- |
| Qué es | Una lista ordenada de sentencias `permit`/`deny`, cada una con comandos `match` y `set` opcionales |
| Lógica | SI se cumplen las condiciones `match` de una sentencia, ENTONCES se aplica su acción (y los comandos `set`) |
| Procesamiento | Primero el número de secuencia más bajo; gana la primera sentencia que coincide; si nada coincide → **deny implícito** |
| Sentencia sin `match` | Coincide con todo |
| Ejemplos de match | Lista de acceso, lista de prefijos, AS path de BGP, local preference, longitud de paquete… |
| Ejemplos de set | Métrica, siguiente salto, weight/community de BGP, etiqueta de redistribución, DSCP… |
| Usos | Filtrado de rutas, redistribución, atributos BGP, enrutamiento basado en políticas, marcado QoS |

---

## 1. Cómo funciona un route-map

Algunos usos típicos muestran la idea "if-then":

- Anunciar solo algunas rutas EIGRP: si un prefijo coincide con una lista de acceso, entonces se anuncia.
- Fijar atributos BGP: si un prefijo coincide con 192.168.0.0/24, entonces se fija la local preference a 500.
- Redistribuir de forma selectiva: si un prefijo coincide con 192.168.4.0/24, entonces se redistribuye de OSPF a EIGRP.
- Enrutamiento basado en políticas: si un paquete mide más de 500 bytes, entonces se cambia su siguiente salto a 192.168.1.254.

Puedes ver un route-map como una lista de acceso mucho más capaz: además de prefijos puede comprobar muchas otras cosas, y puede cambiar valores.

Como una lista de acceso, un route-map es una lista de sentencias permit y deny que se comprueban desde arriba.

![Route-map statements are checked top to bottom](../images/rmap-flow.svg)

- **Coincidencia (match)**: se aplica la acción de esa sentencia y no se comprueban las demás.
- **Sin coincidencia (no match)**: el router pasa a la siguiente sentencia.
- Si ninguna sentencia coincide, se aplica el **deny implícito** invisible del final.

Cada sentencia puede tener una o varias **condiciones match**. Una sentencia sin condición match coincide con todo.

![Each statement can have match conditions](../images/rmap-match.svg)

Una sentencia también puede cambiar algo con un comando **set**. Es la parte "then": SI la condición match se cumple, ENTONCES se fija algo.

![IF the statement matches, THEN set something](../images/rmap-set.svg)

---

## 2. Topología del laboratorio

Usamos dos routers con EIGRP.

![Route-map lab topology](../images/rmap-topology.svg)

R1 tiene cuatro interfaces loopback y las anuncia en EIGRP.

![R1 interfaces](../images/rmap/01-r1-interfaces.png)

R2 ha aprendido las cuatro redes.

![R2 routing table before filtering](../images/rmap/02-r2-routes-before.png)

Aplicamos cada route-map en **R2** con `distribute-list route-map <nombre> in` dentro de `router eigrp 1`, así que filtra las rutas que R2 acepta de R1.

> El texto original dice que los route-maps filtran las redes que "R1 anuncia a R2", pero el comando `distribute-list … in` está configurado en la entrada de R2. Filtra lo que R2 acepta de R1, y el resultado en la tabla de rutas de R2 es el mismo.

---

## 3. Crear un route-map

Un route-map necesita un nombre. Al primero lo llamamos TEST_1.

![route-map name and sequence](../images/rmap/03-route-map-name.png)

Como en una lista de acceso, cada sentencia es `permit` o `deny`. Elegimos `permit` con el número de secuencia 10. Dentro del route-map, los comandos más importantes son `match` y `set`.

![Route-map configuration commands](../images/rmap/04-route-map-options.png)

`match` ofrece una larga lista de condiciones.

![match options](../images/rmap/05-match-options.png)

Queremos usar una lista de acceso, que está en `match ip address`. Este comando acepta una lista de acceso o una lista de prefijos.

![match ip address](../images/rmap/06-match-ip.png)

Hacemos referencia a una lista de acceso llamada R1_L0_PERMIT.

![match ip address R1_L0_PERMIT](../images/rmap/07-match-acl.png)

El route-map ya existe, pero todavía no hace nada: falta la lista de acceso y el route-map no está aplicado en ningún sitio.

---

## 4. route-map permit + access-list permit

Creamos la lista de acceso con una sentencia permit para 192.168.0.0/24.

![access-list R1_L0_PERMIT](../images/rmap/08-acl-r1-l0-permit.png)

Después asociamos el route-map a EIGRP como distribute-list.

![distribute-list route-map TEST_1 in](../images/rmap/09-distribute-list-test1.png)

Una ventaja de EIGRP es que se resincroniza con el vecino al aplicar un distribute-list, lo que agiliza las pruebas.

![EIGRP resync message](../images/rmap/10-eigrp-resync.png)

La configuración queda así:

![TEST_1 and R1_L0_PERMIT](../images/rmap/11-test1-config.png)

![R2 routing table with TEST_1](../images/rmap/12-test1-result.png)

Solo queda 192.168.0.0/24. ¿Por qué?

- El route-map tiene una sentencia permit con la lista de acceso como condición match.
- La lista de acceso solo permite 192.168.0.0/24, así que esa red coincide y se permite.
- Las demás redes no coinciden con la lista de acceso (su deny implícito), así que tampoco coinciden con la sentencia 10.
- No hay otra sentencia, así que caen en el deny implícito del route-map.

---

## 5. route-map permit + access-list deny

Ahora dejamos la sentencia del route-map como permit, pero usamos una lista de acceso con una sentencia deny.

![access-list R1_L0_DENY](../images/rmap/13-acl-r1-l0-deny.png)

![route-map TEST_2](../images/rmap/14-test2-route-map.png)

![distribute-list route-map TEST_2 in](../images/rmap/15-test2-apply.png)

![R2 routing table with TEST_2](../images/rmap/16-test2-result.png)

No hay ninguna ruta. ¿Por qué?

- El route-map tiene una sentencia permit con la lista de acceso como condición match.
- La lista de acceso deniega 192.168.0.0/24 y no tiene ninguna sentencia permit, así que su deny implícito deniega también todo lo demás.
- Nada coincide con la sentencia 10, así que todas las redes caen en el deny implícito del route-map.

Si el objetivo era bloquear solo 192.168.0.0/24 y permitir el resto, la lista de acceso necesita un `permit any` adicional.

> El texto original dice aquí "denegar solo 192.168.0.0/32", pero la lista de acceso de la captura usa 192.168.0.0 0.0.0.255, es decir, 192.168.0.0/24.

---

## 6. route-map deny + access-list permit

Invirtamos el route-map y usemos una sentencia deny. Reutilizamos la primera lista de acceso.

![show access-lists R1_L0_PERMIT](../images/rmap/17-show-acl-permit.png)

![route-map TEST_3 deny 10](../images/rmap/18-test3-route-map.png)

![distribute-list route-map TEST_3 in](../images/rmap/19-test3-apply.png)

![R2 routing table with TEST_3](../images/rmap/20-test3-result.png)

Otra vez vacía. ¿Por qué?

- La única sentencia es un deny que coincide con lo que permite la lista de acceso.
- La lista de acceso coincide con 192.168.0.0/24, así que esa red coincide y se **deniega**.
- Las demás redes no coinciden con la lista de acceso, así que pasan a la siguiente sentencia, no encuentran ninguna y caen en el deny implícito del route-map.

Para denegar 192.168.0.0/24 y permitir todo lo demás, añadimos una segunda sentencia **sin condición match**. Una sentencia vacía coincide con todo.

![route-map TEST_3 permit 20](../images/rmap/21-test3-permit-20.png)

![R2 routing table with TEST_3 fixed](../images/rmap/22-test3-result-fixed.png)

Las otras tres redes han vuelto. La configuración final: la sentencia 10 deniega 192.168.0.0/24 y la sentencia 20 permite todo lo demás.

![TEST_3 configuration](../images/rmap/23-test3-config.png)

---

## 7. route-map deny + access-list deny

Esta combinación suele confundir. Usamos la lista de acceso con la sentencia deny y un route-map con una sola sentencia deny.

![show access-lists R1_L0_DENY](../images/rmap/24-show-acl-deny.png)

![route-map TEST_4 deny 10](../images/rmap/25-test4-route-map.png)

![distribute-list route-map TEST_4 in](../images/rmap/26-test4-apply.png)

![R2 routing table with TEST_4](../images/rmap/27-test4-result.png)

Nada otra vez. ¿Por qué?

- La lista de acceso deniega 192.168.0.0/24 y, con su deny implícito, todo lo demás. Así que **nada coincide** con la sentencia 10.
- Sin coincidencia, el router pasa a la siguiente sentencia. No hay ninguna, así que todas las redes caen en el deny implícito del route-map.

Una "doble negación" (deny en el route-map y deny en la lista de acceso) **no** se convierte en coincidencia. Para comprobarlo, añadimos una sentencia permit vacía a TEST_4 y pasan todas las redes.

![R2 routing table with TEST_4 and an empty permit](../images/rmap/28-test4-with-permit.png)

> El original solo muestra la tabla de rutas de este paso. La sentencia añadida no aparece en ninguna captura; es una sentencia permit vacía como `route-map TEST_4 permit 20`.

Qué ocurre con cada combinación de tipo de sentencia y resultado de la coincidencia:

| Sentencia del route-map | Condición match | Resultado |
| --- | --- | --- |
| permit | coincide | Permitida; no se comprueban otras sentencias |
| permit | no coincide | Se pasa a la siguiente sentencia |
| deny | coincide | Denegada; no se comprueban otras sentencias |
| deny | no coincide | Se pasa a la siguiente sentencia |

![Four permit/deny combinations from the lab](../images/rmap-cases.svg)

---

## 8. Varias condiciones match

Una sentencia puede comprobar más de una condición. Creamos dos listas de acceso para dos loopbacks de R1.

![access-lists R1_L1_PERMIT and R1_L2_PERMIT](../images/rmap/29-multiple-acls.png)

Una sola sentencia hace referencia a las dos listas de acceso.

![route-map MULTIPLE_MATCH](../images/rmap/30-multiple-match-route-map.png)

![distribute-list route-map MULTIPLE_MATCH in](../images/rmap/31-multiple-match-apply.png)

![R2 routing table with MULTIPLE_MATCH](../images/rmap/32-multiple-match-result.png)

Las dos redes que coinciden con las listas de acceso, 192.168.1.0/24 y 192.168.2.0/24, aparecen en la tabla de rutas. Antes de seguir, quitamos el distribute-list.

![Removing the distribute-list](../images/rmap/33-remove-distribute-list.png)

---

## 9. Acción set

Hasta ahora nuestros route-maps solo comprobaban coincidencias, lo que los deja en poco más que listas de acceso sofisticadas. Su verdadera fuerza es el comando **set**.

Un distribute-list no puede usar `set`, así que pasamos a otro ejemplo: redistribuir una loopback nueva en EIGRP. En R1 creamos Loopback4 y una lista de acceso que coincide con ella.

![R1 Loopback4 and access-list R1_L4](../images/rmap/34-r1-loopback4.png)

Un route-map con una sola sentencia permit usa esa lista de acceso como condición match.

![route-map SET](../images/rmap/35-set-route-map.png)

`set` tiene muchas opciones.

![set options](../images/rmap/36-set-options.png)

Como redistribuimos en EIGRP, fijamos la métrica. EIGRP usa una métrica compuesta, así que indicamos **ancho de banda, retardo, fiabilidad, carga y MTU**.

![set metric options](../images/rmap/37-set-metric-options.png)

![set metric 1500 10 255 255 1500](../images/rmap/38-set-metric.png)

Ahora redistribuimos las redes conectadas en EIGRP a través del route-map.

![redistribute connected route-map SET](../images/rmap/39-redistribute.png)

![R2 routing table: metric 1709312](../images/rmap/40-r2-metric-before.png)

R2 aprende 172.16.1.0/24 como ruta externa (`D EX`) con la métrica de nuestro route-map. Para demostrar que es el route-map quien la fija, cambiamos los valores.

![set metric 15000 1000 100 100 1500](../images/rmap/41-set-metric-new.png)

![R2 routing table: metric 426752](../images/rmap/42-r2-metric-after.png)

La métrica ha cambiado. Igual que con las condiciones match, una sentencia también puede tener varios comandos set.

---

## Resumen

- Un route-map es la herramienta **"if-then"** de Cisco IOS: comprueba condiciones `match` y, si quieres, fija valores con `set`.
- Las sentencias se comprueban desde el número de secuencia más bajo. Decide la primera coincidencia; si nada coincide, se aplica el **deny implícito**.
- Una sentencia sin `match` coincide con todo. Pon una sentencia `permit` vacía al final para dejar pasar el resto.
- permit + coincidencia = permitida, deny + coincidencia = denegada, sin coincidencia = siguiente sentencia. Un deny en el route-map y en la lista de acceso **no** es una coincidencia.
- Una sentencia puede tener varias condiciones match y varios comandos set.
- Los route-maps se usan para filtrar (`distribute-list route-map`), redistribuir (`redistribute … route-map`, p. ej. `set metric`), atributos BGP, enrutamiento basado en políticas y marcado DSCP.

# Policy Based Routing (PBR)

[한국어](../04-Policy-Based-Routing-PBR.md) | [English](04-Policy-Based-Routing-PBR.en.md) | [日本語](04-Policy-Based-Routing-PBR.ja.md) | [简体中文](04-Policy-Based-Routing-PBR.zh-CN.md) | **Español** | [Français](04-Policy-Based-Routing-PBR.fr.md)

El **enrutamiento basado en políticas (Policy Based Routing, PBR)** permite **cambiar la dirección IP del siguiente salto** del tráfico que cumple ciertos criterios. Es útil cuando quieres saltarte la tabla de enrutamiento para ciertos tipos de tráfico. En esta lección te mostraré cómo configurar PBR. Para la distancia administrativa y las rutas de respaldo, consulta [Floating Static Route](../../03-Floating-Static-Route/README/03-Floating-Static-Route.es.md).

## Elementos de PBR de un vistazo

| Paso | Comando | Qué hace |
| --- | --- | --- |
| 1. Elegir el tráfico | `ip access-list extended <nombre>` | Define con una ACL el tráfico al que se aplica la política |
| 2. Crear la política | `route-map <nombre> permit <secuencia>` + `match ip address` + `set ip next-hop` | Cambia el siguiente salto del tráfico que coincide con la ACL |
| 3-a. Aplicar al tráfico que atraviesa | `ip policy route-map <nombre>` (interfaz) | Se aplica al tráfico que entra por esa interfaz |
| 3-b. Aplicar al tráfico del router | `ip local policy route-map <nombre>` (global) | Se aplica al tráfico que envía el propio router |
| Verificar | `debug ip policy`, `show route-map` | Muestra si el tráfico se enruta por política y cuántos paquetes coinciden |

---

## 1. Topología del laboratorio

Esta es la topología que usaremos:

![PBR lab topology (OSPF on all routers)](../images/pbr-topology.svg)

OSPF está configurado en todos los routers. Como todas las interfaces son Gigabit, el tráfico de R1 hacia 4.4.4.4 normalmente se **balancearía** entre R2 y R3. Sin embargo, cambié el coste de la interfaz GigabitEthernet 0/3 de R1 para que todo el tráfico vaya **R1 → R2 → R4**. Para ello, configura `ip ospf cost 1000` en la interfaz Gi0/3 de R1.

Verifiquémoslo:

![show ip ospf interface Gi0/2 and Gi0/3 cost](../images/pbr/01-ospf-cost.png)

Gi0/2 tiene coste 1 y en Gi0/3 se ve el coste aumentado a 1000. Hagamos un traceroute rápido desde H1:

![trace 4.4.4.4 from H1](../images/pbr/02-h1-trace.png)

El segundo salto es 192.168.12.2 (R2).

---

## 2. ¿Por qué necesitamos PBR?

Ahora supongamos que quiero usar el enlace entre R1 y R3 para llegar a 4.4.4.4. Podría cambiar la métrica de OSPF, pero eso afecta a **todo el tráfico**. ¿Y si quiero usar este enlace **solo para cierto tráfico**?

Podríamos usar el enlace R1/R2 para la mayor parte del tráfico y el enlace R1/R3 solo para cierto tráfico. Esto puede ser muy útil. Por ejemplo, imagina que el enlace R1/R3 es un enlace dedicado que ofrece QoS para el tráfico de VoIP.

![Normal routing vs policy-based routing](../images/pbr-paths.svg)

Esto es justo lo que podemos conseguir con **PBR (Policy Based Routing)**. ¡Te enseño cómo!

---

## 3. Aplicar PBR al tráfico que atraviesa el router

Ahora mismo, todo el tráfico se envía hacia R2:

![show ip route | inc 4.4.4.4](../images/pbr/03-route-4444.png)

Supongamos que queremos que **solo el tráfico ICMP** de H1 hacia 4.4.4.4 cruce el enlace R1/R3. Así se hace:

![ip access-list extended ICMP_H1](../images/pbr/04-acl-icmp-h1.png)

Primero creo una **lista de acceso** que coincida con ese tráfico. Después creamos un **route-map**:

![route-map PBR_H1 permit 10](../images/pbr/05-route-map-pbr-h1.png)

Cuando el tráfico coincida con la lista de acceso, cambiaremos el siguiente salto a **192.168.13.3 (R3)**.

Por último, lo activamos en la interfaz por la que entra el tráfico (Gi0/1, hacia H1):

![ip policy route-map PBR_H1 on g0/1](../images/pbr/06-ip-policy.png)

---

## 4. Verificación

Veamos si funciona. Para verlo en acción, activaré un debug en R1:

![debug ip policy](../images/pbr/07-debug-ip-policy.png)

Ahora enviemos un ping desde H1:

![FIB policy match, PBR Counted, FIB policy routed](../images/pbr/08-debug-policy-routed.png)

Arriba se ve `FIB policy match` → `PBR Counted` → `FIB policy routed`: el paquete se ha **enrutado por política hacia 192.168.13.3**. También podemos comprobarlo mirando el route-map:

![show route-map PBR_H1](../images/pbr/09-show-route-map.png)

`Policy routing matches: 7 packets, 686 bytes` indica cuántos paquetes han coincidido.

Probemos con tráfico que no coincide con la lista de acceso, por ejemplo telnet:

![telnet 4.4.4.4 from H1](../images/pbr/10-telnet.png)

H1 puede conectarse, pero el tráfico no se enruta por política:

![FIB policy rejected(no match) - normal forwarding](../images/pbr/11-debug-normal-forwarding.png)

Como ves, este tráfico telnet recibe `FIB policy rejected(no match) - normal forwarding`: se enruta por el **camino normal**.

---

## 5. Aplicar PBR al tráfico generado por el router

Hay una cosa más que quiero mostrarte. Con PBR hay diferencia entre el **tráfico que atraviesa el router** y el **tráfico que genera el propio router**.

El ejemplo anterior era de tráfico que atravesaba el router. ¿Y si queremos enrutar por política el tráfico que genera R1? Hay que usar **otro comando** para activarlo. Primero creamos otra lista de acceso y otro route-map:

![ip access-list extended ICMP_R1](../images/pbr/12-acl-icmp-r1.png)

![route-map PBR_R1 permit 10](../images/pbr/13-route-map-pbr-r1.png)

El route-map anterior redirige hacia R3 todo el tráfico de R1 hacia 4.4.4.4 (ICMP desde 192.168.12.1 y 192.168.13.1). Para activarlo necesitamos otro comando:

![ip local policy route-map PBR_R1](../images/pbr/14-ip-local-policy.png)

Esta vez hay que usar el comando **`ip local policy`**. Probémoslo:

![ping 4.4.4.4 from R1: local policy routed to Gi0/3](../images/pbr/15-r1-ping-local-policy.png)

El tráfico de `s=192.168.12.1 (local)` obtiene un `policy match` y sale por GigabitEthernet0/3 (192.168.13.3). Perfecto, el tráfico de R1 se enruta por política.

---

## Resumen

- **PBR** permite **saltarse la tabla de enrutamiento global** y cambiar el siguiente salto del tráfico que coincide con una lista de acceso. Es una buena forma de enviar el tráfico de ciertas aplicaciones por otro camino.
- Orden de configuración: elegir el tráfico con una **ACL** → `match ip address` + `set ip next-hop` en un **route-map** → activarlo.
- Para el **tráfico que atraviesa el router**, actívalo con **`ip policy route-map`** en la interfaz por la que entra el tráfico.
- Para el **tráfico que genera el router**, actívalo con el comando global **`ip local policy route-map`**.
- Verifica con `debug ip policy` (policy match / policy routed / rejected(no match) - normal forwarding) y `show route-map` (Policy routing matches). El tráfico que no coincide sigue el enrutamiento normal.

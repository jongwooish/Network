# Bidirectional Forwarding Detection (BFD)

[English](../11-Bidirectional-Forwarding-Detection-BFD.md) | [한국어](11-Bidirectional-Forwarding-Detection-BFD.ko.md) | [日本語](11-Bidirectional-Forwarding-Detection-BFD.ja.md) | [简体中文](11-Bidirectional-Forwarding-Detection-BFD.zh-CN.md) | **Español** | [Français](11-Bidirectional-Forwarding-Detection-BFD.fr.md)

En la lección anterior, [Introduction to Route-Maps](../../10-Introduction-to-Route-Maps/README/10-Introduction-to-Route-Maps.es.md), decidimos qué rutas aceptar y cómo modificarlas. Esta última lección de IP Routing trata de **lo rápido** que un router se da cuenta de que un camino ha desaparecido. Cada protocolo de enrutamiento tiene su forma de detectar un vecino caído (OSPF usa hellos y un dead interval, EIGRP usa hellos y un hold time), pero ninguno se diseñó para conmutar en menos de un segundo. **BFD (Bidirectional Forwarding Detection)** es un protocolo ligero cuyo único trabajo es detectar fallos de enlace en milisegundos y avisar a otros protocolos. En esta lección comparamos en un laboratorio OSPF con y sin BFD.

## BFD de un vistazo

| Elemento | Detalle |
| --- | --- |
| Qué es | Un mecanismo rápido de detección de fallos de enlace, independiente de los protocolos de enrutamiento |
| Por qué es rápido | Sus paquetes pueden procesarse en módulos de interfaz o tarjetas de línea, con poca carga para el plano de control |
| Clientes | OSPF, EIGRP, BGP, HSRP, MPLS LDP… usan BFD en lugar de su propia detección de fallos |
| Modos | Asíncrono (el que usa Cisco), bajo demanda (Cisco no lo soporta) y la función echo |
| Comando de interfaz | `bfd interval <ms> min_rx <ms> multiplier <n>` |
| Activarlo en OSPF | `bfd all-interfaces` dentro de `router ospf` |
| Verificar | `show bfd neighbors [details]` |
| Resultado del laboratorio | Solo OSPF: unos 28 s para tirar el vecino; OSPF + BFD: menos de 1 s |

---

## 1. ¿Por qué BFD?

El tráfico en tiempo real, como la VoIP, necesita una convergencia rápida. OSPF y EIGRP pueden pasar enseguida a otro camino cuando pierden un vecino, pero tardan mucho en **darse cuenta** de que el vecino ha desaparecido. Los temporizadores se pueden ajustar (OSPF puede usar un dead interval de un segundo, por ejemplo), pero los hellos los procesa el plano de control, así que unos temporizadores muy cortos añaden carga, y aun así la conmutación ronda el segundo.

BFD funciona por su cuenta, sin depender de ningún protocolo de enrutamiento. Una vez activo, los protocolos pueden **registrarse** en él y confiar en BFD en lugar de en sus propios hellos.

![BFD runs next to OSPF and watches the link](../images/bfd-concept.svg)

R1 y R2 intercambian paquetes de control BFD, mientras OSPF sigue enviando sus propios paquetes como antes. Cuando falla el enlace:

![When BFD control packets stop, BFD tells OSPF](../images/bfd-failure.svg)

BFD deja de recibir paquetes de control, decide que el enlace ha caído y se lo comunica a OSPF. OSPF tira entonces la adyacencia con el vecino de inmediato.

---

## 2. Modos de funcionamiento

![BFD operating modes](../images/bfd-modes.svg)

- **Modo asíncrono**: funciona como los hellos y el hold time. BFD envía paquetes de control continuamente y, si se pierden varios, la sesión cae.
- **Modo bajo demanda**: una vez encontrado el vecino, BFD deja de enviar paquetes de control continuamente y solo sondea cuando hace falta. La alcanzabilidad se comprueba de otra forma (por ejemplo, con los contadores de la interfaz). Cisco no soporta este modo.
- **Función echo**: se puede usar con cualquiera de los dos modos. El vecino devuelve los paquetes echo del emisor sin procesarlos. Si no vuelven, el emisor tira la sesión.

---

## 3. OSPF sin BFD

Primero veamos cuánto tarda OSPF por sí solo. Dos routers están conectados a través de un switch.

![Lab topology](../images/bfd/01-lab-topology.png)

La configuración es OSPF normal:

![R1 OSPF configuration](../images/bfd/02-ospf-r1.png)

![R2 OSPF configuration](../images/bfd/03-ospf-r2.png)

Ahora cortamos el enlace entre R1 y el switch.

![Simulating a link failure](../images/bfd-link-failure.svg)

> La figura original nombra estos puertos `Fa0/0`, `Fa0/1` y `Fa0/2`, pero la topología del laboratorio y las capturas usan `Gi0/0`, `Gi0/1` y `Gi0/2`. La figura de esta lección sigue el laboratorio.

Como el fallo está entre R1 y el switch, las interfaces de los routers siguen activas. Solo se enteran cuando dejan de llegar los hellos:

![R1: dead timer expired](../images/bfd/04-r1-dead-timer.png)

![R2: dead timer expired](../images/bfd/05-r2-dead-timer.png)

Cuando vence el dead interval, cada router declara caído al vecino (`Dead timer expired`). En el laboratorio tardó unos **28 segundos**. Incluso con temporizadores de OSPF ajustados, tardaría alrededor de un segundo.

---

## 4. OSPF con BFD

Ahora activamos BFD en los mismos routers.

![Lab topology with BFD](../images/bfd/06-lab-topology-bfd.png)

> La segunda captura de la topología en el original llama al switch `SW2`, pero es el mismo switch de antes; las capturas posteriores usan `SW1`.

El comando de interfaz `bfd` ofrece algunas opciones:

![bfd options](../images/bfd/07-bfd-options.png)

`echo` activa o desactiva la función echo; viene activada por defecto, así que la dejamos. `interval` fija cada cuánto se **envían** paquetes BFD, de forma parecida a un temporizador de hello:

![bfd interval](../images/bfd/08-bfd-interval.png)

El siguiente valor, `min_rx`, es cada cuánto **esperamos recibir** un paquete BFD del vecino:

![bfd interval 50 min_rx](../images/bfd/09-bfd-min-rx.png)

El último valor, `multiplier`, es el número de paquetes que se pueden perder antes de que caiga la sesión, parecido a un dead interval:

![bfd interval 50 min_rx 50 multiplier](../images/bfd/10-bfd-multiplier.png)

Usamos el intervalo más bajo (50 ms) para los dos valores y un multiplicador de 3.

![bfd interval 50 min_rx 50 multiplier 3](../images/bfd-timers.svg)

![R1 BFD configuration](../images/bfd/11-bfd-r1.png)

Los mismos valores van en R2:

![R2 BFD configuration](../images/bfd/12-bfd-r2.png)

BFD ya funciona, pero OSPF todavía no lo usa. `bfd all-interfaces` registra OSPF en BFD en todas las interfaces OSPF:

![R1 OSPF bfd all-interfaces](../images/bfd/13-ospf-bfd-r1.png)

![R2 OSPF bfd all-interfaces](../images/bfd/14-ospf-bfd-r2.png)

A partir de ahora, OSPF tira la adyacencia en cuanto BFD informa de un fallo.

---

## 5. Verificación

`show bfd neighbors` da una visión rápida:

![show bfd neighbors](../images/bfd/15-show-bfd-neighbors.png)

El vecino 192.168.12.2 se encuentra en Gi0/0 y la sesión está **Up**. Más detalle:

![show bfd neighbors details](../images/bfd/16-show-bfd-details.png)

- `Session state is UP and using echo function with 50 ms interval`: los paquetes echo hacen la detección rápida.
- `Registered protocols: OSPF`: OSPF está usando esta sesión.
- Los contadores Rx/Tx muestran cuántos paquetes BFD se han recibido y enviado.
- `MinTxInt` y `MinRxInt` muestran 1000000 µs (1 s): mientras la función echo está activa, Cisco ralentiza los paquetes de control, porque los paquetes echo ya comprueban el camino cada 50 ms.

---

## 6. Probar un fallo de enlace

Volvemos a apagar el puerto del switch hacia R1.

![SW1 shutdown Gi0/1](../images/bfd/17-sw1-shutdown.png)

Casi al instante, los dos routers registran estos mensajes:

![R1: BFD session down](../images/bfd/18-r1-bfd-down.png)

![R2: BFD session down](../images/bfd/19-r2-bfd-down.png)

La sesión BFD cae con `ECHO FAILURE` y OSPF tira el vecino con **`Neighbor Down: BFD node down`**, todo dentro del mismo segundo.

![How long until the neighbor goes down?](../images/bfd-timeline.svg)

---

## Resumen

- BFD es un protocolo ligero que solo detecta fallos de enlace, en milisegundos, y los comunica a los protocolos registrados.
- Funciona con independencia de los protocolos de enrutamiento; OSPF, EIGRP, BGP, HSRP, MPLS LDP y otros pueden usarlo en lugar de sus propios hellos.
- Modos: **asíncrono** (paquetes de control continuos, el que usa Cisco), **bajo demanda** (Cisco no lo soporta) y la función **echo** (paquetes devueltos, activada por defecto).
- Interfaz: `bfd interval 50 min_rx 50 multiplier 3` → holddown de unos 150 ms. Pon los mismos valores en ambos extremos.
- OSPF: `bfd all-interfaces` dentro de `router ospf`. Verifica con `show bfd neighbors [details]` (`Registered protocols: OSPF`).
- En el laboratorio, solo OSPF tardó unos 28 s en tirar el vecino; con BFD ocurrió en menos de un segundo (`BFD node down`).

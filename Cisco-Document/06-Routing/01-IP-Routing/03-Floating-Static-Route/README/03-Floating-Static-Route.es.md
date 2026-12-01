# Floating Static Route

[한국어](../03-Floating-Static-Route.md) | [English](03-Floating-Static-Route.en.md) | [日本語](03-Floating-Static-Route.ja.md) | [简体中文](03-Floating-Static-Route.zh-CN.md) | **Español** | [Français](03-Floating-Static-Route.fr.md)

Las rutas estáticas tienen una **distancia administrativa (AD) muy baja, de 1**, lo que significa que el router prefiere una ruta estática a cualquier ruta aprendida mediante un protocolo de enrutamiento dinámico. Si queremos usar una ruta estática como **ruta de respaldo**, tenemos que cambiar su distancia administrativa. Esto se llama **ruta estática flotante (floating static route)**. En esta lección te mostraré cómo configurarla. Para ver cómo reenvía paquetes un router, consulta [IP Routing Explained](../../02-IP-Routing-Explained/README/02-IP-Routing-Explained.es.md).

## Distancia administrativa de un vistazo

| Ruta | Distancia administrativa (AD) | Papel en este laboratorio |
| --- | --- | --- |
| Directamente conectada | 0 | — |
| Ruta estática (por defecto) | 1 | Desplaza la ruta RIP |
| RIP | 120 | Ruta principal (por R2) |
| Ruta estática (AD 121) | 121 | Ruta de respaldo (por R3) |

---

## 1. Topología del laboratorio

Usaremos la siguiente topología. R1 puede llegar a la red 192.168.23.0/24 a través de R2 o de R3.

![Lab topology: R1, R2, R3 in a triangle](../images/floating-static/00-lab-topology.png)

Este es el objetivo del laboratorio: normalmente R1 usa la ruta por R2 aprendida con RIP y, cuando esa ruta desaparece, toma el relevo una ruta estática por R3.

![Floating static route as a backup](../images/fsr-backup.svg)

---

## 2. Configurar RIP

Configuremos RIP en R1 y R2 para que R1 pueda llegar a esta red.

```
R1(config)#router rip
R1(config-router)#ver 2
R1(config-router)#no auto
R1(config-router)#network 192.168.12.0
R1(config-router)#
```

```
R2(config)#router rip
R2(config-router)#ver 2
R2(config-router)#no auto
R2(config-router)#network 192.168.12.0
R2(config-router)#network 192.168.23.0
R2(config-router)#
```

Ahora R1 debería poder llegar a esta red a través de R2.

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:08, GigabitEthernet0/0
```

Ahí está, R1 tiene una ruta (`R`, AD 120). ¿Y si queremos usar R3 como respaldo? R3 no ejecuta ningún protocolo de enrutamiento, así que tenemos que usar una **ruta estática**. Esto puede pasar cuando el router no está bajo tu control.

---

## 3. ¿Qué pasa con una ruta estática con la AD por defecto?

Creemos una ruta estática hacia 192.168.23.0/24 a través de R3.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

Esta ruta estática funciona, pero hay un problema. Mira la tabla de enrutamiento:

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [1/0] via 192.168.13.3
```

Por la distancia administrativa más baja (1 para una ruta estática), **la ruta RIP ha desaparecido**. Eliminemos esta ruta estática.

```
R1(config)#no ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

---

## 4. Una ruta estática flotante con su propia AD

El truco es **configurar una AD junto con** la ruta estática. Así se hace:

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 ?
  <1-255>  Distance metric for this route
  <cr>
```

La distancia administrativa de RIP es 120, así que si elegimos un número mayor, la ruta estática se usará como respaldo. Probemos con **121**.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 121
R1(config)#
```

Si ahora revisamos la tabla de enrutamiento:

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:14, GigabitEthernet0/0
```

**Se vuelve a usar la entrada RIP**. La ruta estática sigue ahí, esperando entre bastidores.

---

## 5. Probar la ruta de respaldo

Veamos si es cierto. Para probarlo, apagaré (shut) la interfaz g0/0 de R2.

```
R2(config)#int g0/0
R2(config-if)#shut
```

RIP es un protocolo de enrutamiento bastante lento, así que hay que esperar un rato hasta que desaparezca la ruta. Al cabo de un tiempo verás los cambios en la tabla de enrutamiento de R1.

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [121/0] via 192.168.13.3
```

Ahí está: **la ruta estática flotante se ha instalado en la tabla de enrutamiento**. Muestra una AD de 121. Si vuelves a activar (no shut) la interfaz de R2, se instala de nuevo la ruta RIP.

---

## Resumen

- Una ruta estática tiene una **AD de 1** por defecto, así que si la añades sin más desplaza las rutas aprendidas por protocolos de enrutamiento dinámico (como RIP, con AD 120).
- Una **ruta estática flotante** es una ruta estática con una AD **mayor** que la de la ruta principal: `ip route <red> <máscara> <siguiente salto> <AD>` (por ejemplo `... 192.168.13.3 121`).
- Normalmente la ruta con menor AD (RIP) está en la tabla; cuando desaparece, la ruta estática flotante se instala como `S ... [121/0]`. Cuando vuelve la ruta original, se retira de nuevo.
- Puedes usarla como **respaldo** de rutas aprendidas con protocolos dinámicos o de otras rutas estáticas con menor AD.
- Verifica con `show ip route | begin <red>`. Con un protocolo lento como RIP, el cambio de ruta tarda un poco.

# Introduction to VLANs

[English](../01-Introduction-to-VLANs.md) | [한국어](01-Introduction-to-VLANs.ko.md) | [日本語](01-Introduction-to-VLANs.ja.md) | [简体中文](01-Introduction-to-VLANs.zh-CN.md) | **Español** | [Français](01-Introduction-to-VLANs.fr.md)

## 1. El problema: una red dividida en switches físicos por departamento

Imagina una red donde cada departamento tiene su propio switch y los usuarios se conectan al switch que corresponde a su ubicación física.

![Red dividida en un switch por departamento](../images/physical-department-switches.svg)

A primera vista parece ordenada, pero bastan unas preguntas para ver sus puntos débiles.

| Pregunta | Resultado |
|---|---|
| ¿Y si un PC del switch de Research envía un **broadcast**, como un ARP Request? | Todos los switches hacen **flooding** de la trama → se extiende por toda la red |
| ¿Y si **falla el switch de Helpdesk**? | Los switches de los demás departamentos quedan aislados → no pueden comunicarse entre sí ni salir a Internet |
| ¿Qué **velocidad** tienen los usuarios de Human Resource? | Todo el tráfico pasa por el switch de Helpdesk → compartir el ancho de banda reduce el rendimiento |
| ¿Y la **seguridad**? | Port Security puede filtrar por MAC, pero las MAC se falsifican fácilmente → no es una solución de fondo |

> Las tramas **unicast desconocidas**, cuya MAC de destino aún no se ha aprendido, también se inundan igual que los broadcasts.

## 2. ¿Cuántos dominios de broadcast hay?

- Un switch **reenvía (inunda)** los broadcasts.
- Un router **no reenvía** los broadcasts → el router se convierte en el **límite** del dominio de broadcast.

Por tanto, la red anterior tiene **2** dominios de broadcast.

1. Debajo del router: todos los switches de los departamentos
2. Encima del router: el tramo de conexión a Internet

Es decir, por muchos departamentos que haya, el interior es **un único dominio de broadcast enorme**. Las VLAN son una de las formas de resolverlo.

## 3. Topología física frente a topología lógica

| Tipo | Significado |
|---|---|
| **Topología física** | Cómo están conectados realmente los cables |
| **Topología lógica** | Cómo está dividida la red de forma 'virtual' mediante la configuración |

**VLAN (Virtual LAN)** es una tecnología que divide un switch físico en varios lógicos. Dicho de forma sencilla, es **"un switch dentro de un switch"**.

![VLAN sobre los switches de cada planta](../images/logical-vlans-across-floors.svg)

Aunque físicamente los usuarios estén mezclados en los switches de cada planta, lógicamente se pueden agrupar en 3 VLAN: `Research`, `Engineering` y `Sales`.

## 4. Ventajas de las VLAN

- **1 VLAN = 1 dominio de broadcast**
  Solo los equipos de la misma VLAN reciben sus broadcasts.
- **La comunicación entre VLAN necesita un router (equipo de capa 3)**
  Por defecto solo hay comunicación dentro de la misma VLAN → el tráfico entre departamentos se puede separar y controlar.
- **No depende de la ubicación física**
  Los usuarios de Engineering repartidos en la 1.ª, 2.ª y 3.ª planta pueden pertenecer a la misma VLAN.

## 5. Resumen

- Una red formada solo por switches es **un único dominio de broadcast** → flooding innecesario, fallos que se propagan, seguridad débil
- El **router** detiene los broadcasts y así divide los dominios.
- La **VLAN** divide el switch de forma lógica, sin importar la estructura física, y así **divide los dominios de broadcast.**
- La comunicación entre VLAN necesita **enrutamiento**. → Próximos temas: Trunk, Inter-VLAN Routing

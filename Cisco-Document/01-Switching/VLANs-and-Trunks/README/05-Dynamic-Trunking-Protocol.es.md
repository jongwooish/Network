# Cisco Dynamic Trunking Protocol (DTP)

[English](../05-Dynamic-Trunking-Protocol.md) | [한국어](05-Dynamic-Trunking-Protocol.ko.md) | [日本語](05-Dynamic-Trunking-Protocol.ja.md) | [简体中文](05-Dynamic-Trunking-Protocol.zh-CN.md) | **Español** | [Français](05-Dynamic-Trunking-Protocol.fr.md)

**DTP (Dynamic Trunking Protocol)** es un protocolo propietario de Cisco: los switches Cisco intercambian paquetes DTP para **negociar automáticamente si un puerto conectado funciona como acceso o como trunk**.

- DTP está **activado por defecto.**
- El modo por defecto de los puertos es `dynamic auto` o `dynamic desirable` (depende del modelo de switch y de la versión de IOS)
- Un puerto que recibe un paquete DTP pidiendo trunk puede convertirse en trunk.

> Para el resultado de cada combinación de modos, consulta [How to Configure Trunk](04-How-to-Configure-Trunk.es.md#6-resultados-por-combinación-de-modos-sw1-gi00--sw2-gi00).

## Topología

![Topología del laboratorio DTP](../images/dtp-topology.svg)

SW1 Gi0/0 ↔ SW2 Gi0/0. Empezamos sin ninguna configuración.

---

## 1. Comprobar el estado por defecto

```
SW1#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
```

SW2 está igual.

| Elemento | Valor | Significado |
|---|---|---|
| `Administrative Mode` | dynamic auto | El modo configurado (por defecto) |
| `Operational Mode` | static access | Los dos lados son `auto`, nadie pide trunk → **Access** |
| `Negotiation of Trunking` | **On** | La negociación DTP está **activada** |

---

## 2. Dos formas de desactivar DTP

| Método | Comando | Nota |
|---|---|---|
| ① **Fijar el puerto en acceso** | `switchport mode access` | Al fijarlo en acceso, DTP se desactiva solo |
| ② Usar **nonegotiate** | `switchport nonegotiate` | Sirve para desactivar DTP en un puerto trunk |

> ⚠️ **`switchport mode trunk` por sí solo no desactiva DTP.**

### ① Fijar el modo acceso

```
SW1(config)#interface g0/0
SW1(config-if)#switchport mode access
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw mo ac
```

```
SW1#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
```

`Negotiation of Trunking: Off` → fijar acceso explícitamente **desactiva DTP.**

### ¿Y si fijamos trunk explícitamente?

```
SW1(config)#interface g0/0
SW1(config-if)#switchport trunk encapsulation dot1q
SW1(config-if)#switchport mode trunk
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw tr en dot
SW2(config-if)#sw mo tr
```

```
SW1#show interfaces g0/0 switchport | include Negotiation
Negotiation of Trunking: On
```

Aunque se configure trunk explícitamente, **DTP sigue en On**. Un puerto trunk sigue enviando paquetes DTP.

### ② `switchport nonegotiate`

```
SW1(config)#interface g0/0
SW1(config-if)#switchport nonegotiate
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw no
```

```
SW1#show interfaces g0/0 switchport | include Negotiation
Negotiation of Trunking: Off
```

Ahora DTP **también está desactivado en el puerto trunk.**

> `switchport nonegotiate` solo se puede usar cuando el puerto está **fijado** en `access` o `trunk`. En modo `dynamic` se rechaza, porque ese modo necesita negociar.
>
> Si solo un lado es `trunk + nonegotiate` y el otro es `dynamic auto`, este nunca recibe una petición DTP y **se queda en acceso.** → Fija `trunk` explícitamente en ambos lados.

---

## 3. ¿Por qué desactivar DTP?

- **Seguridad**: si el PC de un atacante imita paquetes DTP y convierte un puerto del switch en trunk, puede acceder al tráfico de todas las VLAN. → el ataque de **switch spoofing (VLAN hopping)**
- **Previsibilidad**: con la negociación automática, el puerto puede acabar en un modo que no querías.
- **Sin tráfico innecesario**: los puertos fijados no necesitan enviar paquetes DTP.

**Configuración recomendada (producción)**

```
! Puertos conectados a PC y servidores
interface g0/1
 switchport mode access
 switchport access vlan 50

! Puertos trunk entre switches
interface g0/0
 switchport trunk encapsulation dot1q   ! solo en los modelos que lo necesitan
 switchport mode trunk
 switchport nonegotiate
```

---

## Resumen

- **DTP** = protocolo propietario de Cisco para negociar acceso/trunk automáticamente, **activado por defecto**
- Modos por defecto `dynamic auto` + `dynamic auto` → **Access**
- Desactivar DTP: ① `switchport mode access` ② `switchport nonegotiate`
- **`switchport mode trunk` por sí solo no desactiva DTP**
- Comprobar: `show interfaces <if> switchport | include Negotiation`
- En producción, **fija cada puerto en access / trunk explícitamente** y añade **nonegotiate** a los trunks

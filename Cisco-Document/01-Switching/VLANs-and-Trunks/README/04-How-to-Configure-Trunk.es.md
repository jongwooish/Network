# How to Configure Trunk

[English](../04-How-to-Configure-Trunk.md) | [한국어](04-How-to-Configure-Trunk.ko.md) | [日本語](04-How-to-Configure-Trunk.ja.md) | [简体中文](04-How-to-Configure-Trunk.zh-CN.md) | **Español** | [Français](04-How-to-Configure-Trunk.fr.md)

Para transportar tráfico de VLAN entre switches hace falta un **trunk**. En este laboratorio configuramos un trunk entre dos switches Cisco Catalyst y comprobamos cómo se comporta cada modo de switchport (Access / Trunk / Dynamic).

## Topología

![Topología del laboratorio de configuración de trunk](../images/trunk-config-topology.svg)

| Equipo | Conexión | IP / función |
|---|---|---|
| VPC3 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 (VLAN 50) |
| VPC4 | eth0 ↔ SW2 Gi0/1 | 192.168.1.2/24 (VLAN 50) |
| SW1 ↔ SW2 | Gi0/1 ↔ Gi0/0 | Trunk |

---

## 1. Crear la VLAN (en ambos switches)

```
SW1(config)#vlan 50
SW1(config-vlan)#name Computers
SW1(config-vlan)#exit
```
```
SW2(config)#vlan 50
SW2(config-vlan)#name Computers
SW2(config-vlan)#exit
```

## 2. Asignar los puertos de los PC a la VLAN 50

```
SW1(config)#interface g0/0
SW1(config-if)#switchport access vlan 50
```
```
SW2(config)#interface g0/1
SW2(config-if)#switchport access vlan 50
```

> Como por ahora solo existe la VLAN 50, el enlace entre switches funcionaría aunque fuera de acceso. Pero en cuanto haya varias VLAN, el trunk es imprescindible.

## 3. Configurar el trunk

### 3-1. Cuando primero hay que fijar la encapsulación

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
```

En un switch que **soporta tanto 802.1Q como ISL**, la encapsulación por defecto es `negotiate (Auto)`, así que introducir `mode trunk` directamente se rechaza. Primero hay que fijar la encapsulación.

```
SW1(config-if)#switchport trunk encapsulation ?
  dot1q      Interface uses only 802.1q trunking encapsulation when trunking
  isl        Interface uses only ISL trunking encapsulation when trunking
  negotiate  Device will negotiate trunking encapsulation with peer on interface
```

| Opción | Significado |
|---|---|
| `dot1q` | Usar solo 802.1Q (estándar) |
| `isl` | Usar solo ISL (propietario de Cisco) |
| `negotiate` | Negociar con el otro extremo (por defecto) |

```
SW1(config-if)#switchport trunk encapsulation dot1q
SW2(config-if)#switchport trunk encapsulation dot1q
```

```
SW1#show interfaces g0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
```

La encapsulación ya es `dot1q`, pero el modo sigue siendo `dynamic auto`, así que el puerto funciona realmente como acceso.

> Los switches que solo soportan 802.1Q (p. ej., Catalyst 2960) no tienen el comando `switchport trunk encapsulation`. Basta con usar directamente `switchport mode trunk`.

### 3-2. Cambiar a modo trunk

```
SW1(config)#interface g0/1
SW1(config-if)#switchport mode trunk
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw mo tr
```

```
SW1#show interfaces g0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
```

`Operational Mode: trunk`, `Operational Trunking Encapsulation: dot1q` → el trunk funciona correctamente.

## 4. Verificación

### 4-1. Ping

```
VPC3> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=3.364 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=2.847 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.015 ms
```

### 4-2. Los puertos trunk no aparecen en `show vlan`

```
SW2#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/1
```

Gi0/0 (el trunk) no está en la lista. Es normal, **porque `show vlan` solo muestra los puertos de acceso**.

### 4-3. `show interfaces trunk`

```
SW2#show interfaces g0/0 trunk

Port        Mode             Encapsulation  Status        Native vlan
Gi0/0       on               802.1q         trunking      1

Port        Vlans allowed on trunk
Gi0/0       1-4094

Port        Vlans allowed and active in management domain
Gi0/0       1,50

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/0       1,50
```

| Elemento | Significado |
|---|---|
| `Mode: on` / `Status: trunking` | Funciona como trunk |
| `Encapsulation: 802.1q` | El protocolo de trunk en uso |
| `Native vlan: 1` | La VLAN nativa, que se envía sin etiqueta |
| `Vlans allowed on trunk: 1-4094` | VLAN permitidas en este trunk (por defecto: todas) |
| `allowed and active` | VLAN permitidas que además existen en el switch → 1, 50 |
| `spanning tree forwarding state` | VLAN en estado forwarding de STP |

---

## 5. Modos de switchport

```
SW2(config-if)#switchport mode ?
  access        Set trunking mode to ACCESS unconditionally
  dot1q-tunnel  set trunking mode to TUNNEL unconditionally
  dynamic       Set trunking mode to dynamically negotiate access or trunk mode
  private-vlan  Set private-vlan mode
  trunk         Set trunking mode to TRUNK unconditionally
```
```
SW2(config-if)#switchport mode dynamic ?
  auto       Set trunking mode dynamic negotiation parameter to AUTO
  desirable  Set trunking mode dynamic negotiation parameter to DESIRABLE
```

| Modo | Comportamiento |
|---|---|
| `access` | Siempre acceso |
| `trunk` | Siempre trunk |
| `dynamic auto` | **Pasivo**. Se convierte en trunk si el otro extremo lo quiere; si no, acceso |
| `dynamic desirable` | **Activo**. Pide por su cuenta convertirse en trunk |

Los modos `dynamic` usan **DTP (Dynamic Trunking Protocol)** para negociar con el switch vecino y decidir acceso o trunk automáticamente. El valor por defecto del switch del laboratorio era `dynamic auto`.

## 6. Resultados por combinación de modos (SW1 Gi0/0 ↔ SW2 Gi0/0)

Combinaciones probadas en el laboratorio:

| SW1 | SW2 | Resultado (Operational Mode) |
|---|---|---|
| dynamic auto | dynamic auto | **Access**: los dos se limitan a esperar |
| dynamic desirable | dynamic desirable | **Trunk** |
| dynamic desirable | dynamic auto | **Trunk**: desirable lo pide y auto lo acepta |
| dynamic auto | trunk | **Trunk** |
| dynamic auto | access | **Access** |
| dynamic desirable | trunk | **Trunk** |
| access | trunk | ⚠️ Discrepancia: SW1 es access y SW2 es trunk |

### Tabla completa de combinaciones

| | **Trunk** | **Access** | **Dynamic Auto** | **Dynamic Desirable** |
|---|---|---|---|---|
| **Trunk** | Trunk | ⚠️ Limited | Trunk | Trunk |
| **Access** | ⚠️ Limited | Access | Access | Access |
| **Dynamic Auto** | Trunk | Access | Access | Trunk |
| **Dynamic Desirable** | Trunk | Access | Trunk | Trunk |

> **Limited** = una **discrepancia de configuración** en la que un extremo es acceso y el otro trunk. Se mezclan tramas con y sin etiqueta y la comunicación normal falla; **Spanning Tree**, el protocolo antibucles, puede detectarlo y bloquear el puerto. En producción nunca se deja así.

---

## Resumen

- Transportar varias VLAN entre switches → **trunk**
- En switches con encapsulación automática, primero `switchport trunk encapsulation dot1q` y luego `switchport mode trunk`
- Los puertos trunk no aparecen en `show vlan` → compruébalos con **`show interfaces trunk`**
- `dynamic auto` + `dynamic auto` = **Access**; si alguno de los dos es `desirable`/`trunk`, resulta **Trunk**
- Mezclar acceso ↔ trunk es una **discrepancia** → haz coincidir siempre el modo de ambos extremos
- En producción es más seguro **fijar `switchport mode trunk` / `access` explícitamente** que dejarlo en manos de DTP

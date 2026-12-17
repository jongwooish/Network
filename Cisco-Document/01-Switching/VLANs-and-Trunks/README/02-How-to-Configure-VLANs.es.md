# How to Configure VLANs

[English](../02-How-to-Configure-VLANs.md) | [한국어](02-How-to-Configure-VLANs.ko.md) | [日本語](02-How-to-Configure-VLANs.ja.md) | [简体中文](02-How-to-Configure-VLANs.zh-CN.md) | **Español** | [Français](02-How-to-Configure-VLANs.fr.md)

Esta lección recorre el proceso de crear VLAN en un switch Cisco Catalyst y asignar interfaces a la VLAN deseada.

## Topología

![Topología del laboratorio de configuración de VLAN](../images/vlan-config-topology.svg)

| Equipo | Interfaz | IP |
|---|---|---|
| H1 | eth0 ↔ SW1 Gi0/0 | 192.168.1.1/24 |
| H2 | eth0 ↔ SW1 Gi0/1 | 192.168.1.2/24 |

H1 y H2 están en la misma subred (192.168.1.0/24).

---

## 1. Comprobar el estado de VLAN por defecto

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

- **La VLAN 1 es la VLAN por defecto**, y todos los puertos activos empiezan en la VLAN 1.
- 1002–1005 son VLAN heredadas para FDDI y Token Ring; no se pueden borrar ni usar.

> **La información de VLAN no se guarda en la running-config ni en la startup-config.**
> Se guarda en un archivo aparte en la flash, **`vlan.dat`**. Para reiniciar la información de VLAN, borra este archivo.
>
> ```
> Switch#delete flash:vlan.dat
> ```

## 2. Comprobar la comunicación en el estado por defecto

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=2.163 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.094 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.265 ms
```

Sin configurar nada, los dos puertos están en la VLAN 1, así que H1 ↔ H2 se comunican.

## 3. Crear una VLAN

```
Switch(config)#vlan 50
Switch(config-vlan)#name Computers
Switch(config-vlan)#exit
```

- `vlan <número>` crea la VLAN
- `name` es **opcional** (aquí `Computers`)

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
50   Computers                        active
```

La VLAN 50 está **active**, pero todavía **no tiene puertos asignados.**

## 4. Asignar interfaces a la VLAN

```
Switch(config)#interface g0/0
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 50
Switch(config-if)#exit
Switch(config)#interface g0/1
Switch(config-if)#sw mo ac
Switch(config-if)#sw ac vlan 50
```

| Comando | Función |
|---|---|
| `switchport mode access` | Fija el puerto en **modo acceso** (transporta una sola VLAN) |
| `switchport access vlan 50` | Asigna el puerto a la **VLAN 50** |

> También valen abreviaturas como `sw mo ac` y `sw ac vlan 50`.

```
Switch#show vlan

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/2, Gi0/3, Gi1/0, Gi1/1
                                                Gi1/2, Gi1/3
50   Computers                        active    Gi0/0, Gi0/1
```

Gi0/0 y Gi0/1 han salido de la VLAN 1 y han pasado a la **VLAN 50**.

## 5. Verificación

### 5-1. Ping

```
VPC> ping 192.168.1.2

84 bytes from 192.168.1.2 icmp_seq=1 ttl=64 time=1.182 ms
84 bytes from 192.168.1.2 icmp_seq=2 ttl=64 time=1.101 ms
84 bytes from 192.168.1.2 icmp_seq=3 ttl=64 time=2.577 ms
```

Están en la misma VLAN 50, así que la comunicación funciona.

### 5-2. `show interfaces switchport`

```
Switch#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 50 (Computers)
Trunking Native Mode VLAN: 1 (default)
```

| Elemento | Significado |
|---|---|
| `Operational Mode: static access` | El puerto funciona realmente en **modo acceso** |
| `Negotiation of Trunking: Off` | La negociación DTP está desactivada (porque se fijó mode access) |
| `Access Mode VLAN: 50 (Computers)` | Este puerto pertenece a la **VLAN 50** |

Gi0/1 da el mismo resultado.

---

## Resumen

- Todos los puertos empiezan en la **VLAN 1**
- La información de VLAN se guarda en **`flash:vlan.dat`**, no en la configuración
- Crear: `vlan <ID>` → (opcional) `name <nombre>`
- Asignar: `switchport mode access` → `switchport access vlan <ID>`
- Comprobar: `show vlan`, `show interfaces <if> switchport`
- Próximo tema: el **trunk**, que transporta varias VLAN entre switches

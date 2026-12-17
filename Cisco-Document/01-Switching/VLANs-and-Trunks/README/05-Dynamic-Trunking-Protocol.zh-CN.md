# Cisco Dynamic Trunking Protocol (DTP)

[English](../05-Dynamic-Trunking-Protocol.md) | [한국어](05-Dynamic-Trunking-Protocol.ko.md) | [日本語](05-Dynamic-Trunking-Protocol.ja.md) | **简体中文** | [Español](05-Dynamic-Trunking-Protocol.es.md) | [Français](05-Dynamic-Trunking-Protocol.fr.md)

**DTP（Dynamic Trunking Protocol）** 是 Cisco 私有协议：Cisco 交换机之间交换 DTP 报文，**自动协商相连的端口作为 Access 还是 Trunk 使用**。

- DTP **默认开启。**
- 端口默认模式为 `dynamic auto` 或 `dynamic desirable`（因交换机型号和 IOS 版本而异）
- 端口收到请求成为 Trunk 的 DTP 报文后，可能会变成 Trunk。

> 各模式组合的结果请参阅 [How to Configure Trunk](04-How-to-Configure-Trunk.zh-CN.md#6-各模式组合的结果sw1-gi00--sw2-gi00)。

## 拓扑

![DTP 实验拓扑](../images/dtp-topology.svg)

SW1 Gi0/0 ↔ SW2 Gi0/0。从没有任何配置的状态开始。

---

## 1. 查看默认状态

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

SW2 也一样。

| 项目 | 值 | 含义 |
|---|---|---|
| `Administrative Mode` | dynamic auto | 配置的模式（默认） |
| `Operational Mode` | static access | 两端都是 `auto`，谁也不请求 Trunk → **Access** |
| `Negotiation of Trunking` | **On** | DTP 协商 **已开启** |

---

## 2. 关闭 DTP 的两种方法

| 方法 | 命令 | 备注 |
|---|---|---|
| ① 把端口 **固定为 Access** | `switchport mode access` | 固定为 Access 后 DTP 自动关闭 |
| ② 使用 **nonegotiate** | `switchport nonegotiate` | 用于在 Trunk 端口上关闭 DTP |

> ⚠️ **仅用 `switchport mode trunk` 不会关闭 DTP。**

### ① 固定为 Access 模式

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

`Negotiation of Trunking: Off` → 直接指定 Access 后 **DTP 被关闭。**

### 直接指定为 Trunk 会怎样？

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

即使直接配置为 Trunk，**DTP 仍然是 On**。Trunk 端口会继续发送 DTP 报文。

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

现在 Trunk 端口上的 **DTP 也关闭了。**

> `switchport nonegotiate` 只能在端口 **固定** 为 `access` 或 `trunk` 时使用。`dynamic` 模式需要协商，因此会被拒绝。
>
> 如果只有一端是 `trunk + nonegotiate`，而对端是 `dynamic auto`，对端收不到 DTP 请求，就会 **保持 Access。** → 两端都必须明确指定为 `trunk`。

---

## 3. 为什么要关闭 DTP？

- **安全**：攻击者的 PC 如果伪造 DTP 报文，把交换机端口变成 Trunk，就能访问所有 VLAN 的流量。→ **交换机欺骗（VLAN Hopping）** 攻击
- **可预测性**：交给自动协商，可能会变成与预期不同的模式。
- **减少不必要的流量**：固定的端口不需要发送 DTP 报文。

**推荐配置（生产环境）**

```
! 连接 PC、服务器的端口
interface g0/1
 switchport mode access
 switchport access vlan 50

! 交换机之间的 Trunk 端口
interface g0/0
 switchport trunk encapsulation dot1q   ! 仅需要的型号
 switchport mode trunk
 switchport nonegotiate
```

---

## 总结

- **DTP** = Cisco 私有的 Access/Trunk 自动协商协议，**默认开启**
- 默认模式 `dynamic auto` + `dynamic auto` → **Access**
- 关闭 DTP：① `switchport mode access` ② `switchport nonegotiate`
- **仅用 `switchport mode trunk` 不会关闭 DTP**
- 查看：`show interfaces <if> switchport | include Negotiation`
- 生产环境中把所有端口 **明确指定为 access / trunk**，并在 Trunk 上加 **nonegotiate**

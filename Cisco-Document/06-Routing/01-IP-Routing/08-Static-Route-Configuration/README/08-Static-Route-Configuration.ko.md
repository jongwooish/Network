# Static Route Configuration

[English](../08-Static-Route-Configuration.md) | **한국어** | [日本語](08-Static-Route-Configuration.ja.md) | [简体中文](08-Static-Route-Configuration.zh-CN.md) | [Español](08-Static-Route-Configuration.es.md) | [Français](08-Static-Route-Configuration.fr.md)

이전 글 [AD Configuration](../../07-AD-Configuration/README/07-AD-Configuration.ko.md)에서는 경로 출처마다 붙는 관리 거리를 바꿔 봤습니다. 이번 글에서는 가장 기본이 되는 **정적 경로(static route)** 를 처음부터 직접 설정해 보겠습니다. 라우터가 모르는 네트워크에 가는 길을 알려 주고, 모든 목적지를 한 번에 맡기는 **기본 경로(default route)** 도 만들어 보겠습니다.

## 정적 경로 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 명령 형식 | `ip route <목적지 네트워크> <서브넷 마스크> <다음 홉 IP>` |
| 예시 | `ip route 2.2.2.0 255.255.255.0 192.168.12.2` |
| 기본 경로 | `ip route 0.0.0.0 0.0.0.0 <다음 홉 IP>`, 모든 네트워크와 일치 |
| 라우팅 테이블 표시 | `S 2.2.2.0 [1/0] via 192.168.12.2` (AD 1, 메트릭 0) |
| 경로 선택 규칙 | 여러 항목이 맞으면 **가장 구체적인(프리픽스가 긴) 항목** 을 씀 |
| 단점 | 라우터가 많아지면 설정할 경로가 많고, 링크 장애 시 자동으로 우회하지 못함 |

---

## 1. 실습 토폴로지

본사(HQ)와 지사(Branch) 두 곳이 있는 네트워크입니다.

![Static route lab: HQ and Branch](../images/srt-topology.svg)

HQ와 Branch는 192.168.12.0/24 링크로 연결되어 있고, Branch 뒤에는 **2.2.2.0/24** 네트워크가 있습니다. 목표는 HQ에서 2.2.2.0/24에 도달하는 것입니다.

> 원문 토폴로지 그림에는 Branch의 2.2.2.0/24 쪽 인터페이스가 `Fa1/0` 으로 되어 있지만, 캡처의 설정과 라우팅 테이블은 `FastEthernet0/1` 을 씁니다. 이 글의 그림은 캡처를 따릅니다.

---

## 2. 인터페이스 설정

먼저 HQ에서 특권 모드로 들어간 뒤 설정 모드로 들어갑니다.

```
HQ#en
HQ#conf t
```

인터페이스에 IP 주소를 설정합니다. 인터페이스를 켜는 `no shutdown` 도 잊지 마세요.

```
HQ(config)#int f0/0
HQ(config-if)#ip add 192.168.12.1 255.255.255.0
HQ(config-if)#no shut
```

Branch도 같은 방법으로 192.168.12.0/24 쪽 인터페이스를 설정합니다.

```
BRANCH>en
BRANCH#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BRANCH(config)#int f0/0
BRANCH(config-if)#ip add 192.168.12.2 255.255.255.0
BRANCH(config-if)#no shut
```

Branch의 2.2.2.0/24 쪽 인터페이스도 설정합니다.

```
BRANCH(config-if)#int f0/1
BRANCH(config-if)#ip add 2.2.2.2 255.255.255.0
BRANCH(config-if)#no shut
```

---

## 3. 라우팅 테이블 확인

`show ip route` 명령으로 두 라우터의 라우팅 테이블을 봅니다. 라우터는 이 표를 보고 IP 패킷을 어디로 보낼지 정합니다. 기본적으로 라우터는 **직접 연결된 네트워크만** 압니다. 인터페이스에 IP 주소와 서브넷 마스크를 설정했으니, 그 인터페이스가 속한 네트워크 주소도 알게 됩니다.

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

```
BRANCH#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       2.2.2.0/24 is directly connected, FastEthernet0/1
L       2.2.2.2/32 is directly connected, FastEthernet0/1
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

- HQ는 192.168.12.0/24만 압니다.
- Branch는 192.168.12.0/24와 2.2.2.0/24를 압니다.

HQ의 라우팅 테이블에는 2.2.2.0/24 항목이 없으므로, HQ는 이 네트워크에 가는 방법을 모릅니다. 핑을 보내 보겠습니다.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

핑이 실패합니다. HQ는 라우팅 테이블에서 2.2.2.0/24를 찾지 못했으므로 패킷을 **버립니다.**

---

## 4. 정적 경로 설정

정적 경로로 HQ에게 2.2.2.0/24에 가는 길을 알려 주겠습니다. `ip route` 명령을 씁니다.

```
HQ(config)#ip route 2.2.2.0 255.255.255.0 192.168.12.2
HQ(config)#
```

- `2.2.2.0` 은 가려는 목적지 네트워크입니다.
- `255.255.255.0` 은 그 네트워크의 서브넷 마스크입니다.
- `192.168.12.2` 는 다음 홉, 즉 Branch 라우터의 IP 주소입니다.

"2.2.2.0/24로 가는 트래픽은 192.168.12.2(Branch)로 보내라"는 뜻입니다. 라우팅 테이블을 다시 보겠습니다.

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/24 is subnetted, 1 subnets
S       2.2.2.0/24 [1/0] via 192.168.12.2
```

이제 2.2.2.0/24 항목이 보입니다. 앞의 `S` 는 정적 경로라는 뜻이고, `[1/0]` 은 관리 거리 1, 메트릭 0입니다. 핑을 다시 보내 보겠습니다.

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/1 ms
```

이번에는 성공합니다. 정리하면, IP 패킷이 라우터에 도착하면 라우터는 라우팅 테이블에서 목적지 네트워크를 찾습니다. 찾으면 그 방향으로 전달하고, 찾지 못하면 패킷을 버립니다.

---

## 5. 기본 경로

정적 경로가 유용한 경우가 하나 더 있습니다. 이번에는 HQ가 ISP(인터넷 서비스 제공자)에 연결되어 있습니다.

![Default route: everything unknown goes to the ISP](../images/srt-default-route.svg)

인터넷에는 수많은 네트워크가 있습니다. 그 네트워크를 전부 라우팅 테이블에 넣어야 할까요? 그럴 필요가 없습니다. **기본 경로** 하나면 됩니다.

> 원문 그림에는 HQ의 ISP 쪽 인터페이스가 `Fa1/0` 으로 되어 있지만, 본문과 캡처는 `FastEthernet0/1` 을 씁니다. 이 글의 그림은 캡처를 따릅니다.

먼저 HQ의 FastEthernet 0/1에 IP 주소를 설정합니다.

```
HQ(config)#int f0/1
HQ(config-if)#ip add 1.2.3.2 255.255.255.0
HQ(config-if)#no shut
```

연결은 늘 확인하는 습관을 들이는 것이 좋습니다. ISP 라우터로 핑을 보내 보겠습니다.

```
HQ#ping 1.2.3.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.2.3.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

ISP에 닿습니다. 지금 HQ는 직접 연결된 1.2.3.0/24만 압니다.

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     1.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       1.2.3.0/24 is directly connected, FastEthernet0/1
```

인터넷에 갈 수 있도록 기본 경로를 설정합니다.

```
HQ(config)#ip route 0.0.0.0 0.0.0.0 1.2.3.1
```

- 첫 번째 `0.0.0.0` 은 네트워크 주소이며, 여기서는 **모든 네트워크** 를 뜻합니다.
- 두 번째 `0.0.0.0` 은 서브넷 마스크이며, 모두 0이므로 **모든 서브넷 마스크** 를 뜻합니다.
- `1.2.3.1` 은 다음 홉, 즉 ISP 라우터의 IP 주소입니다.

이 경로는 모든 네트워크와 일치하므로 **기본 경로** 라고 부릅니다. 라우터가 패킷을 어디로 보내야 할지 모를 때는 ISP 쪽으로 넘기고, 그 다음 전달은 ISP가 맡습니다.

---

## 6. 가장 구체적인 경로가 우선

라우터는 라우팅 테이블에서 **항상 가장 구체적으로 일치하는 항목** 을 씁니다. 다음 라우터를 예로 들어 보겠습니다.

```
HQ#sh ip route static
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
S       192.168.1.0/24 [1/0] via 10.2.2.2
S       192.168.1.128/25 [1/0] via 10.3.3.2
```

목적지가 **192.168.1.140** 인 패킷이 들어오면 10.2.2.2와 10.3.3.2 중 어디로 보낼까요?

![The most specific route wins](../images/srt-longest-match.svg)

두 항목 모두 192.168.1.140을 포함하지만, **192.168.1.128/25** 가 더 구체적입니다(프리픽스가 더 깁니다). 그래서 패킷은 **10.3.3.2** 로 갑니다.

---

## 7. 정적 경로의 단점

정적 경로에도 단점이 있습니다. 라우터와 네트워크가 많은 다음 예를 보겠습니다.

![Static routes do not scale](../images/srt-many-routers.svg)

모든 라우터가 서로 닿게 하려면 정적 경로를 아주 많이 설정해야 합니다. 게다가 **백업이 없습니다.** 링크 하나가 끊기면 관리자가 직접 정적 경로를 고쳐 다른 방향으로 보내야 합니다. 이런 네트워크에는 **동적 라우팅** 이 더 알맞습니다.

---

## 핵심 정리

- 라우터는 기본적으로 **직접 연결된 네트워크만** 알며, 라우팅 테이블에 없는 목적지로 가는 패킷은 버립니다.
- 정적 경로: `ip route <네트워크> <마스크> <다음 홉>`. 라우팅 테이블에는 `S ... [1/0] via <다음 홉>` 으로 나타납니다.
- 기본 경로: `ip route 0.0.0.0 0.0.0.0 <다음 홉>`. 모든 네트워크와 일치하므로, 모르는 목적지를 모두 ISP 같은 한 곳으로 보낼 때 씁니다.
- 여러 항목이 맞으면 **가장 구체적인(프리픽스가 긴) 항목** 이 선택됩니다. 예: 192.168.1.140 → /24보다 /25가 우선.
- 라우터가 많은 네트워크에서는 설정할 경로가 많고 장애 시 자동 우회가 안 되므로 **동적 라우팅** 이 알맞습니다.

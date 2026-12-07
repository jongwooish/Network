# Introduction to Administrative Distance (AD)

**한국어** | [English](README/06-Introduction-to-Administrative-Distance-AD.en.md) | [日本語](README/06-Introduction-to-Administrative-Distance-AD.ja.md) | [简体中文](README/06-Introduction-to-Administrative-Distance-AD.zh-CN.md) | [Español](README/06-Introduction-to-Administrative-Distance-AD.es.md) | [Français](README/06-Introduction-to-Administrative-Distance-AD.fr.md)

**관리 거리(Administrative Distance, AD)** 는 CCNA를 공부할 때 많은 분이 어려워하는 라우팅 개념입니다. 이번 글에서는 관리 거리가 무엇이고 어떻게 동작하는지 짧게 설명하겠습니다. 이전 글 [IPv6 Static Route](../05-IPv6-Static-Route/05-IPv6-Static-Route.md)에서 플로팅 정적 경로에 지정한 AD 값도 바로 이 관리 거리입니다.

## 관리 거리 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 무엇인가 | 같은 목적지에 대해 여러 출처(라우팅 프로토콜, 정적 경로 등)가 경로를 알려 줄 때 어느 것을 믿을지 정하는 값 |
| 비교 규칙 | **낮을수록 좋습니다.** 가장 낮은 AD의 경로가 라우팅 테이블에 들어갑니다 |
| 대표 값 | 직접 연결 0, 정적 경로 1, EIGRP 90, OSPF 110, RIP 120 |
| 확인 위치 | `show ip route` 의 대괄호 `[AD/메트릭]` 앞쪽 숫자 |

---

## 1. 왜 관리 거리가 필요한가

예를 들어 보겠습니다. 네트워크에서 **OSPF와 EIGRP** 두 라우팅 프로토콜이 동시에 동작하고 있고, 두 프로토콜 모두 R1에 경로 정보를 알려 줍니다.

![Two routing protocols, one destination: which path?](images/ad-two-protocols.svg)

- EIGRP는 위쪽 경로로 IP 패킷을 보내라고 알려 줍니다.
- OSPF는 아래쪽 경로로 IP 패킷을 보내라고 알려 줍니다.

어느 라우팅 정보를 써야 할까요? 둘 다 쓸까요, OSPF를 쓸까요, EIGRP를 쓸까요?

두 라우팅 프로토콜이 **같은 목적지 네트워크** 에 대한 정보를 알려 주면 하나를 골라야 합니다. 왼쪽과 오른쪽으로 동시에 갈 수는 없기 때문입니다. 이때 보는 값이 **관리 거리(AD)** 입니다.

---

## 2. 관리 거리 목록

대표적인 관리 거리 값은 다음과 같습니다.

| 경로 출처 | 관리 거리 |
| --- | --- |
| Directly connected (직접 연결) | 0 |
| Static route (정적 경로) | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

**관리 거리는 낮을수록 좋습니다.**

- **직접 연결된 경로** 는 AD가 **0** 입니다. 라우터에 직접 연결된 것보다 확실한 경로는 없으니 당연합니다.
- **정적 경로** 는 AD가 **1** 로 매우 낮습니다. 관리자가 직접 설정한 경로이기 때문입니다. 그래서 정적 경로로 라우팅 프로토콜의 결정을 "덮어쓰기"도 합니다.
- **EIGRP** 는 **90** 입니다. Cisco의 라우팅 프로토콜이니 이해가 됩니다. **OSPF** 는 **110**, **RIP** 는 **120** 입니다.

위 예에서는 EIGRP의 AD 90이 OSPF의 AD 110보다 낮으므로(더 좋으므로) **EIGRP가 알려 준 정보** 가 라우팅 테이블에 들어갑니다.

---

## 3. 실제 라우터에서 확인하기

실제 라우터에서 살펴보겠습니다. 토폴로지는 다음과 같습니다.

![Administrative distance lab topology](images/ad-topology.svg)

R1은 R2, R3와 모두 연결되어 있습니다. R1의 라우팅 테이블은 다음과 같습니다.

```
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is not set

      2.0.0.0/24 is subnetted, 1 subnets
R        2.2.2.0 [120/1] via 192.168.12.2, 00:00:15, GigabitEthernet0/1
      3.0.0.0/24 is subnetted, 1 subnets
S        3.3.3.0 [1/0] via 192.168.13.3
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
```

R1은 **2.2.2.0/24** 를 **RIP** 로 배웠습니다. 대괄호 안에는 `[120/1]` 이 있습니다. **120은 관리 거리**, **1은 메트릭** 입니다. RIP의 메트릭은 홉 수입니다.

R1에는 R3로 가는 **3.3.3.0/24** 정적 경로도 있습니다. 대괄호 안에는 `[1/0]` 이 있습니다. **1은 관리 거리** 이고, 정적 경로에는 메트릭이 없으므로 **0** 입니다.

![Reading the brackets in show ip route](images/ad-brackets.svg)

---

## 핵심 정리

- 같은 목적지를 여러 출처가 알려 주면, 라우터는 **관리 거리(AD)가 가장 낮은** 경로를 라우팅 테이블에 넣습니다.
- 대표 값: **직접 연결 0, 정적 경로 1, EIGRP 90, OSPF 110, RIP 120**.
- 정적 경로는 AD가 1이라 라우팅 프로토콜이 배운 경로보다 우선합니다. 그래서 라우팅 프로토콜의 결정을 덮어쓸 때 씁니다.
- OSPF와 EIGRP가 같은 목적지를 알려 주면, AD가 낮은 **EIGRP(90)** 경로가 선택됩니다.
- `show ip route` 의 `[120/1]` 처럼 대괄호 안 앞의 숫자가 **AD**, 뒤의 숫자가 **메트릭** 입니다. 정적 경로는 `[1/0]` 입니다.

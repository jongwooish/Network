# AD Configuration

**한국어** | [English](README/07-AD-Configuration.en.md) | [日本語](README/07-AD-Configuration.ja.md) | [简体中文](README/07-AD-Configuration.zh-CN.md) | [Español](README/07-AD-Configuration.es.md) | [Français](README/07-AD-Configuration.fr.md)

이전 글 [Introduction to Administrative Distance (AD)](../06-Introduction-to-Administrative-Distance-AD/06-Introduction-to-Administrative-Distance-AD.md)에서 관리 거리가 무엇인지 알아봤습니다. 관리 거리는 고정된 값이 아니라 **바꿀 수 있는 값** 입니다. 이번 글에서는 `distance` 명령으로 EIGRP, OSPF, RIP의 관리 거리를 바꾸는 방법을 알아보겠습니다.

## AD 설정 한눈에 보기

| 바꾸는 범위 | 명령 (라우터 설정 모드) | 예시 결과 |
| --- | --- | --- |
| EIGRP 내부/외부 전체 | `distance eigrp <내부> <외부>` | `distance eigrp 90 160` → 외부 EIGRP 170 → 160 |
| 특정 이웃에게서 배운 경로 | `distance <AD> <출처 주소> <와일드카드>` | `distance 160 192.168.13.3 0.0.0.255` |
| OSPF 경로 종류별 | `distance ospf external <AD> inter-area <AD> intra-area <AD>` | 외부 150, 영역 간 80, 영역 내 80 |
| 특정 프리픽스만 | `distance <AD> <출처> <와일드카드> <ACL>` | `MY_PREFIXES` 에 맞는 1.1.1.0/24 → 70 |

---

## 1. 관리 거리 다시 보기

같은 프리픽스에 대해 두 곳 이상이 정보를 알려 주면 어느 정보를 쓸지 골라야 합니다. 예를 들어 네트워크 X에 가려면 OSPF는 "왼쪽", EIGRP는 "오른쪽"으로 가라고 할 수 있습니다. 네트워크 X에 대한 경로를 라우팅 테이블에 둘 다 넣을 수는 없습니다.

이 문제를 해결하는 것이 관리 거리입니다. 두 출처가 완전히 같은 네트워크를 알려 주면 관리 거리를 보고 결정합니다. 출처별 기본값은 다음과 같습니다.

| Source | Administrative Distance |
| --- | --- |
| Directly connected | 0 |
| Static route | 1 |
| EIGRP summary | 5 |
| External BGP | 20 |
| EIGRP | 90 |
| IGRP | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| ODR | 160 |
| External EIGRP | 170 |
| Internal BGP | 200 |
| Unknown | 255 |

**낮을수록 좋습니다.** EIGRP(90)가 OSPF(110)보다 관리 거리가 낮으므로, 위 예에서는 EIGRP를 씁니다.

기억해 둘 점이 두 가지 있습니다.

- 관리 거리는 **그 라우터에서만 유효** 하며, 라우터마다 다를 수 있습니다.
- 관리 거리는 **바꿀 수 있습니다.**

특히 재분배(redistribution)를 쓸 때 관리 거리를 바꿔야 하는 경우가 있습니다. 바꾸는 범위는 아래 세 가지로 나눌 수 있습니다.

![Three ways to change administrative distance](images/adcfg-scopes.svg)

---

## 2. EIGRP 관리 거리 바꾸기

EIGRP 설정 모드에서 `distance eigrp` 명령으로 EIGRP의 관리 거리를 전체적으로 바꿀 수 있습니다.

![distance eigrp 90 160](images/adcfg/01-eigrp-distance.png)

첫 번째 값은 **내부 EIGRP**, 두 번째 값은 **외부 EIGRP** 입니다. 내부 EIGRP는 AD 90을 그대로 두고, 외부 EIGRP는 기본값 170 대신 **160** 을 쓰게 됩니다.

또는 출처 주소를 지정해, **특정 이웃에게서 배운 경로** 의 관리 거리만 바꿀 수도 있습니다.

![distance 160 192.168.13.3 0.0.0.255](images/adcfg/02-eigrp-distance-source.png)

라우팅 테이블에서 바뀐 값을 확인할 수 있습니다.

![show ip route eigrp: AD 160](images/adcfg/03-eigrp-route-160.png)

R1의 라우팅 테이블에서 192.168.13.3을 통해 배운 경로의 AD가 **160** 으로 바뀐 것을 볼 수 있습니다.

> 원문은 "R1의 외부 네트워크가 AD 160이 되었다"고 설명하지만, 캡처의 두 경로는 외부(`D EX`)가 아니라 내부 EIGRP(`D`)입니다. 이 결과는 `distance 160 192.168.13.3 0.0.0.255` 명령으로 이 이웃에게서 배운 경로 전체의 AD가 바뀐 것으로 볼 수 있습니다.

---

## 3. OSPF 관리 거리 바꾸기

다른 라우팅 프로토콜의 관리 거리도 바꿀 수 있습니다. OSPF는 **외부, 영역 간(inter-area), 영역 내(intra-area)** 관리 거리를 따로 바꿀 수 있습니다.

![distance ospf external 150 inter-area 80 intra-area 80](images/adcfg/04-ospf-distance.png)

이 예에서는 외부 거리(type 5, type 7 외부 LSA)를 **150**, 영역 간 거리를 **80**, 영역 내 거리를 **80** 으로 설정했습니다. 이제 이 라우터는 OSPF 정보를 EIGRP(AD 90)보다 우선합니다.

---

## 4. 특정 프리픽스만 바꾸기

앞의 두 예는 **모든 프리픽스** 에 적용된다는 단점이 있습니다. 특정 프리픽스의 관리 거리만 바꿀 수도 있습니다.

![distance 70 ... MY_PREFIXES + standard ACL](images/adcfg/05-rip-distance-acl.png)

`distance` 명령에 **MY_PREFIXES** 라는 표준 액세스 리스트를 함께 지정했습니다. 출처 `0.0.0.0 255.255.255.255` 는 모든 이웃을 뜻하고, 이 액세스 리스트에 맞는 네트워크(1.1.1.0/24)만 AD가 **70** 으로 바뀝니다. 라우팅 테이블을 확인해 보겠습니다.

![show ip route rip: AD 70](images/adcfg/06-rip-route-70.png)

네트워크 1.1.1.0/24의 관리 거리가 **70** 으로 바뀐 것을 볼 수 있습니다.

---

## 핵심 정리

- 관리 거리는 **라우터마다 따로 적용되는 값** 이며, `distance` 명령으로 바꿀 수 있습니다. 재분배를 쓸 때 특히 필요합니다.
- EIGRP: `distance eigrp <내부> <외부>` 로 내부(기본 90)와 외부(기본 170) 값을 바꿉니다.
- `distance <AD> <출처> <와일드카드>` 는 그 출처(이웃)에게서 배운 경로의 AD만 바꿉니다.
- OSPF: `distance ospf external/inter-area/intra-area` 로 경로 종류별 AD를 바꿉니다. 80으로 낮추면 EIGRP(90)보다 우선합니다.
- 액세스 리스트를 붙이면(`distance 70 0.0.0.0 255.255.255.255 MY_PREFIXES`) **특정 프리픽스만** AD를 바꿀 수 있습니다.
- 결과는 `show ip route` 의 `[AD/메트릭]` 앞쪽 숫자로 확인합니다.

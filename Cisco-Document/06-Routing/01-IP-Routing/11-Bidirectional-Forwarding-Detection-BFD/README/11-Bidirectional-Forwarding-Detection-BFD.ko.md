# Bidirectional Forwarding Detection (BFD)

[English](../11-Bidirectional-Forwarding-Detection-BFD.md) | **한국어** | [日本語](11-Bidirectional-Forwarding-Detection-BFD.ja.md) | [简体中文](11-Bidirectional-Forwarding-Detection-BFD.zh-CN.md) | [Español](11-Bidirectional-Forwarding-Detection-BFD.es.md) | [Français](11-Bidirectional-Forwarding-Detection-BFD.fr.md)

이전 글 [Introduction to Route-Maps](../../10-Introduction-to-Route-Maps/README/10-Introduction-to-Route-Maps.ko.md)에서는 어떤 경로를 받아들이고 어떻게 바꿀지 정했습니다. IP Routing의 마지막 글인 이번에는 경로가 끊긴 것을 라우터가 **얼마나 빨리** 알아채는지를 다룹니다. 라우팅 프로토콜마다 이웃이 죽은 것을 감지하는 방법이 있지만(OSPF는 hello와 dead interval, EIGRP는 hello와 hold time), 어느 것도 1초 미만의 장애 전환을 위해 만들어지지 않았습니다. **BFD(Bidirectional Forwarding Detection)** 는 링크 장애를 밀리초 단위로 감지해서 다른 프로토콜에 알려 주는 일만 하는 가벼운 프로토콜입니다. 이번 글에서는 실습으로 BFD가 없을 때와 있을 때의 OSPF를 비교합니다.

## BFD 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 무엇인가 | 라우팅 프로토콜과 무관하게 동작하는 빠른 링크 장애 감지 방식 |
| 빠른 이유 | 패킷을 인터페이스 모듈이나 라인 카드에서 처리할 수 있어 컨트롤 플레인 부담이 적음 |
| 사용하는 프로토콜 | OSPF, EIGRP, BGP, HSRP, MPLS LDP 등이 자체 장애 감지 대신 BFD를 씀 |
| 모드 | 비동기(Cisco가 사용), 디맨드(Cisco 미지원), 그리고 에코 기능 |
| 인터페이스 명령 | `bfd interval <ms> min_rx <ms> multiplier <n>` |
| OSPF에서 사용 | `router ospf` 아래에서 `bfd all-interfaces` |
| 확인 | `show bfd neighbors [details]` |
| 실습 결과 | OSPF만 쓸 때 이웃이 끊기기까지 약 28초, OSPF + BFD는 1초 미만 |

---

## 1. 왜 BFD가 필요한가

VoIP 같은 실시간 트래픽은 빠른 수렴이 필요합니다. OSPF나 EIGRP는 이웃을 잃으면 다른 경로로 빠르게 바꿀 수 있지만, 이웃이 사라졌다는 것을 **알아채는 데** 시간이 오래 걸립니다. 타이머를 줄일 수는 있습니다(예를 들어 OSPF dead interval을 1초로). 하지만 hello는 컨트롤 플레인에서 처리하므로 타이머를 아주 짧게 하면 부담이 커지고, 그래도 전환에는 1초 정도가 걸립니다.

BFD는 라우팅 프로토콜과 상관없이 따로 동작합니다. BFD가 올라오면 다른 프로토콜이 BFD에 **등록** 해서, 자기 hello 대신 BFD를 믿고 장애를 판단할 수 있습니다.

![BFD runs next to OSPF and watches the link](../images/bfd-concept.svg)

R1과 R2는 BFD 컨트롤 패킷을 주고받고, OSPF는 전과 같이 자기 패킷을 보냅니다. 링크가 끊기면 다음과 같이 됩니다.

![When BFD control packets stop, BFD tells OSPF](../images/bfd-failure.svg)

BFD는 컨트롤 패킷이 더 이상 오지 않으면 링크가 끊겼다고 판단하고 OSPF에 알립니다. 그러면 OSPF는 곧바로 이웃 관계를 끊습니다.

---

## 2. 동작 모드

![BFD operating modes](../images/bfd-modes.svg)

- **비동기 모드(Asynchronous)**: hello와 hold time처럼 동작합니다. BFD가 컨트롤 패킷을 계속 보내고, 여러 개를 받지 못하면 세션이 끊깁니다.
- **디맨드 모드(Demand)**: 이웃을 찾은 뒤에는 컨트롤 패킷을 계속 보내지 않고, 필요할 때만 확인(polling)합니다. 도달 가능 여부는 인터페이스 카운터 같은 다른 방법으로 확인해야 합니다. Cisco는 디맨드 모드를 지원하지 않습니다.
- **에코 기능(Echo)**: 두 모드 모두와 함께 쓸 수 있습니다. 보낸 에코 패킷을 이웃이 처리하지 않고 그대로 돌려보냅니다. 돌아오지 않으면 보낸 쪽이 세션을 끊습니다.

---

## 3. BFD 없는 OSPF

먼저 OSPF만으로는 얼마나 걸리는지 보겠습니다. 라우터 두 대가 스위치를 통해 연결되어 있습니다.

![Lab topology](../images/bfd/01-lab-topology.png)

설정은 평범한 OSPF입니다.

![R1 OSPF configuration](../images/bfd/02-ospf-r1.png)

![R2 OSPF configuration](../images/bfd/03-ospf-r2.png)

이제 R1과 스위치 사이의 링크를 끊습니다.

![Simulating a link failure](../images/bfd-link-failure.svg)

> 원문 그림에는 포트 이름이 `Fa0/0`, `Fa0/1`, `Fa0/2` 로 되어 있지만, 실습 토폴로지와 캡처는 `Gi0/0`, `Gi0/1`, `Gi0/2` 를 씁니다. 이 글의 그림은 실습을 따릅니다.

장애가 R1과 스위치 사이에서 일어났으므로 라우터 자신의 인터페이스는 살아 있습니다. 그래서 hello가 더 이상 오지 않아야 알아챕니다.

![R1: dead timer expired](../images/bfd/04-r1-dead-timer.png)

![R2: dead timer expired](../images/bfd/05-r2-dead-timer.png)

dead interval이 끝나면 각 라우터가 이웃을 down으로 판단합니다(`Dead timer expired`). 실습에서는 약 **28초** 가 걸렸습니다. OSPF 타이머를 줄여도 1초 정도는 걸립니다.

---

## 4. BFD를 쓰는 OSPF

이제 같은 라우터에서 BFD를 켭니다.

![Lab topology with BFD](../images/bfd/06-lab-topology-bfd.png)

> 원문의 두 번째 토폴로지 캡처에는 스위치 이름이 `SW2` 로 되어 있지만 앞과 같은 스위치이며, 뒤의 캡처에서는 `SW1` 로 나옵니다.

인터페이스의 `bfd` 명령에는 옵션이 몇 개 있습니다.

![bfd options](../images/bfd/07-bfd-options.png)

`echo` 는 에코 기능을 켜고 끄는데, 기본으로 켜져 있으니 그대로 둡니다. `interval` 은 BFD 패킷을 **보내는** 주기로, hello 타이머와 비슷합니다.

![bfd interval](../images/bfd/08-bfd-interval.png)

다음 값인 `min_rx` 는 이웃에게서 BFD 패킷을 **받을 것으로 기대하는** 주기입니다.

![bfd interval 50 min_rx](../images/bfd/09-bfd-min-rx.png)

마지막 값인 `multiplier` 는 세션이 끊기기 전에 놓쳐도 되는 패킷 수로, dead interval과 비슷합니다.

![bfd interval 50 min_rx 50 multiplier](../images/bfd/10-bfd-multiplier.png)

두 값 모두 가장 낮은 주기(50ms)로 하고, multiplier는 3으로 합니다.

![bfd interval 50 min_rx 50 multiplier 3](../images/bfd-timers.svg)

![R1 BFD configuration](../images/bfd/11-bfd-r1.png)

R2에도 같은 값을 넣습니다.

![R2 BFD configuration](../images/bfd/12-bfd-r2.png)

BFD는 동작하지만 OSPF는 아직 BFD를 쓰지 않습니다. `bfd all-interfaces` 를 넣으면 OSPF가 모든 OSPF 인터페이스에서 BFD에 등록됩니다.

![R1 OSPF bfd all-interfaces](../images/bfd/13-ospf-bfd-r1.png)

![R2 OSPF bfd all-interfaces](../images/bfd/14-ospf-bfd-r2.png)

이제 OSPF는 BFD가 장애를 알리는 즉시 이웃 관계를 끊습니다.

---

## 5. 확인

`show bfd neighbors` 로 간단히 확인합니다.

![show bfd neighbors](../images/bfd/15-show-bfd-neighbors.png)

이웃 192.168.12.2를 Gi0/0에서 찾았고 세션은 **Up** 입니다. 자세히 보겠습니다.

![show bfd neighbors details](../images/bfd/16-show-bfd-details.png)

- `Session state is UP and using echo function with 50 ms interval`: 빠른 감지는 에코 패킷이 맡습니다.
- `Registered protocols: OSPF`: OSPF가 이 세션을 쓰고 있습니다.
- Rx/Tx 카운터는 BFD 패킷을 몇 개 받고 보냈는지 보여 줍니다.
- `MinTxInt`, `MinRxInt` 는 1000000µs(1초)입니다. 에코 기능이 켜져 있으면 에코 패킷이 50ms마다 경로를 확인하므로, Cisco는 컨트롤 패킷의 주기를 늦춥니다.

---

## 6. 링크 장애 테스트

스위치의 R1 쪽 포트를 다시 내립니다.

![SW1 shutdown Gi0/1](../images/bfd/17-sw1-shutdown.png)

거의 곧바로 두 라우터에 다음 메시지가 나옵니다.

![R1: BFD session down](../images/bfd/18-r1-bfd-down.png)

![R2: BFD session down](../images/bfd/19-r2-bfd-down.png)

BFD 세션이 `ECHO FAILURE` 로 끊기고, OSPF는 **`Neighbor Down: BFD node down`** 으로 이웃을 끊습니다. 모두 1초 안에 일어납니다.

![How long until the neighbor goes down?](../images/bfd-timeline.svg)

---

## 핵심 정리

- BFD는 링크 장애만 밀리초 단위로 감지해서, 등록된 프로토콜에 알려 주는 가벼운 프로토콜입니다.
- 라우팅 프로토콜과 따로 동작하며, OSPF, EIGRP, BGP, HSRP, MPLS LDP 등이 자기 hello 대신 BFD를 쓸 수 있습니다.
- 모드: **비동기**(컨트롤 패킷을 계속 보냄, Cisco가 사용), **디맨드**(Cisco 미지원), 그리고 **에코** 기능(되돌아오는 패킷, 기본으로 켜짐).
- 인터페이스: `bfd interval 50 min_rx 50 multiplier 3` → 홀드다운 약 150ms. 양쪽에 같은 값을 넣습니다.
- OSPF: `router ospf` 아래에서 `bfd all-interfaces`. `show bfd neighbors [details]` 로 확인합니다(`Registered protocols: OSPF`).
- 실습에서 OSPF만으로는 이웃이 끊기기까지 약 28초가 걸렸고, BFD를 쓰면 1초 안에 끊겼습니다(`BFD node down`).

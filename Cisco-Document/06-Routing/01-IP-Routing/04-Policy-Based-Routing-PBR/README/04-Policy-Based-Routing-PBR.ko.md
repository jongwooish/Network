# Policy Based Routing (PBR)

[English](../04-Policy-Based-Routing-PBR.md) | **한국어** | [日本語](04-Policy-Based-Routing-PBR.ja.md) | [简体中文](04-Policy-Based-Routing-PBR.zh-CN.md) | [Español](04-Policy-Based-Routing-PBR.es.md) | [Français](04-Policy-Based-Routing-PBR.fr.md)

**정책 기반 라우팅(Policy Based Routing, PBR)** 을 쓰면 특정 조건에 맞는 트래픽의 **다음 홉(next hop) IP 주소를 바꿀** 수 있습니다. 특정 종류의 트래픽만 라우팅 테이블과 다르게 보내고 싶을 때 유용합니다. 이번 글에서는 PBR 설정 방법을 보여 드리겠습니다. 경로의 관리 거리와 백업 경로는 [Floating Static Route](../../03-Floating-Static-Route/README/03-Floating-Static-Route.ko.md)를 참고하세요.

## PBR 설정 요소 한눈에 보기

| 단계 | 명령어 | 역할 |
| --- | --- | --- |
| 1. 트래픽 고르기 | `ip access-list extended <이름>` | 정책을 적용할 트래픽을 ACL로 지정 |
| 2. 정책 만들기 | `route-map <이름> permit <순번>` + `match ip address` + `set ip next-hop` | ACL에 맞는 트래픽의 다음 홉을 바꿈 |
| 3-a. 지나가는 트래픽에 적용 | `ip policy route-map <이름>` (인터페이스) | 그 인터페이스로 들어오는 트래픽에 적용 |
| 3-b. 라우터가 만든 트래픽에 적용 | `ip local policy route-map <이름>` (전역) | 라우터 자신이 보내는 트래픽에 적용 |
| 확인 | `debug ip policy`, `show route-map` | 정책 라우팅 여부와 일치 횟수 확인 |

---

## 1. 실습 토폴로지

사용할 토폴로지는 다음과 같습니다.

![PBR lab topology (OSPF on all routers)](../images/pbr-topology.svg)

모든 라우터에는 OSPF가 설정되어 있습니다. 모든 인터페이스가 기가비트이므로, R1에서 4.4.4.4로 가는 트래픽은 원래 R2와 R3로 **로드 밸런싱** 됩니다. 하지만 R1의 GigabitEthernet 0/3 인터페이스의 비용(cost)을 바꿔서 모든 트래픽이 **R1 → R2 → R4** 로 가도록 했습니다. 이렇게 하려면 R1의 Gi0/3 인터페이스에 `ip ospf cost 1000` 을 설정합니다.

확인해 보겠습니다.

![show ip ospf interface Gi0/2 and Gi0/3 cost](../images/pbr/01-ospf-cost.png)

Gi0/2는 Cost 1, Gi0/3는 Cost 1000으로 늘어난 것을 볼 수 있습니다. H1에서 traceroute를 해 보겠습니다.

![trace 4.4.4.4 from H1](../images/pbr/02-h1-trace.png)

두 번째 홉이 192.168.12.2(R2)입니다.

---

## 2. 왜 PBR이 필요한가?

이제 R1과 R3 사이의 링크로 4.4.4.4에 가고 싶다고 해 보겠습니다. OSPF 메트릭을 바꿀 수도 있지만, 그러면 **모든 트래픽** 에 적용됩니다. 이 링크를 **특정 트래픽에만** 쓰고 싶다면 어떻게 할까요?

대부분의 트래픽은 R1/R2 링크로 보내고, 특정 트래픽만 R1/R3 링크로 보낼 수 있습니다. 이건 꽤 유용합니다. 예를 들어 R1/R3 링크가 VoIP 트래픽용으로 QoS를 제공하는 전용 링크라고 생각해 보세요.

![Normal routing vs policy-based routing](../images/pbr-paths.svg)

이것이 바로 **PBR(Policy Based Routing)** 로 할 수 있는 일입니다. 어떻게 하는지 보여 드리겠습니다.

---

## 3. 지나가는 트래픽에 PBR 적용하기

지금은 모든 트래픽이 R2로 갑니다.

![show ip route | inc 4.4.4.4](../images/pbr/03-route-4444.png)

이제 H1에서 4.4.4.4로 가는 **ICMP 트래픽만** R1/R3 링크로 보내고 싶다고 해 보겠습니다. 방법은 다음과 같습니다.

![ip access-list extended ICMP_H1](../images/pbr/04-acl-icmp-h1.png)

먼저 이 트래픽에 맞는 **액세스 리스트** 를 만듭니다. 다음으로 **route-map** 을 만듭니다.

![route-map PBR_H1 permit 10](../images/pbr/05-route-map-pbr-h1.png)

트래픽이 액세스 리스트와 일치하면 다음 홉을 **192.168.13.3(R3)** 으로 바꿉니다.

마지막으로 이것을 활성화합니다. 트래픽이 들어오는 인터페이스(H1 쪽 Gi0/1)에 적용합니다.

![ip policy route-map PBR_H1 on g0/1](../images/pbr/06-ip-policy.png)

---

## 4. 동작 확인

잘 되는지 보겠습니다. 동작을 보기 위해 R1에서 debug를 켭니다.

![debug ip policy](../images/pbr/07-debug-ip-policy.png)

이제 H1에서 ping을 보냅니다.

![FIB policy match, PBR Counted, FIB policy routed](../images/pbr/08-debug-policy-routed.png)

위에서 보듯이 `FIB policy match` → `PBR Counted` → `FIB policy routed` 순서로, 패킷이 **192.168.13.3으로 정책 라우팅** 되었습니다. route-map을 보고 확인할 수도 있습니다.

![show route-map PBR_H1](../images/pbr/09-show-route-map.png)

`Policy routing matches: 7 packets, 686 bytes` 로 일치한 패킷 수를 알 수 있습니다.

액세스 리스트와 일치하지 않는 트래픽도 보내 보겠습니다. 예를 들어 telnet입니다.

![telnet 4.4.4.4 from H1](../images/pbr/10-telnet.png)

H1은 접속은 되지만 정책 라우팅은 되지 않습니다.

![FIB policy rejected(no match) - normal forwarding](../images/pbr/11-debug-normal-forwarding.png)

위에서 보듯이 이 telnet 트래픽은 `FIB policy rejected(no match) - normal forwarding`, 즉 **일반 경로** 로 라우팅됩니다.

---

## 5. 라우터가 만든 트래픽에 PBR 적용하기

하나 더 보여 드릴 것이 있습니다. PBR에서는 **라우터를 지나가는 트래픽** 과 **라우터가 직접 만든 트래픽** 이 다르게 처리됩니다.

위 예시는 라우터를 지나간 트래픽이었습니다. R1이 만든 트래픽을 정책 라우팅하려면 어떻게 할까요? 활성화할 때 **다른 명령어** 를 써야 합니다. 먼저 액세스 리스트와 route-map을 하나 더 만듭니다.

![ip access-list extended ICMP_R1](../images/pbr/12-acl-icmp-r1.png)

![route-map PBR_R1 permit 10](../images/pbr/13-route-map-pbr-r1.png)

위 route-map은 R1에서 4.4.4.4로 가는 트래픽(출발지 192.168.12.1, 192.168.13.1의 ICMP)을 모두 R3로 보냅니다. 이것을 활성화하려면 다른 명령어가 필요합니다.

![ip local policy route-map PBR_R1](../images/pbr/14-ip-local-policy.png)

이번에는 **`ip local policy`** 명령어를 써야 합니다. 테스트해 보겠습니다.

![ping 4.4.4.4 from R1: local policy routed to Gi0/3](../images/pbr/15-r1-ping-local-policy.png)

`s=192.168.12.1 (local)` 트래픽이 `policy match` 되고 GigabitEthernet0/3(192.168.13.3)으로 나갔습니다. R1의 트래픽이 정책 라우팅되었습니다.

---

## 핵심 정리

- **PBR** 은 액세스 리스트와 일치하는 트래픽에 대해 **전역 라우팅 테이블을 무시** 하고 다음 홉을 바꿉니다. 특정 애플리케이션의 트래픽만 다른 경로로 보낼 때 좋습니다.
- 설정 순서: **ACL** 로 트래픽 지정 → **route-map** 에서 `match ip address` + `set ip next-hop` → 활성화.
- **라우터를 지나가는 트래픽** 은 트래픽이 들어오는 인터페이스에서 **`ip policy route-map`** 으로 활성화합니다.
- **라우터가 만든 트래픽** 은 전역 설정 **`ip local policy route-map`** 으로 활성화합니다.
- 확인: `debug ip policy`(policy match / policy routed / rejected(no match) - normal forwarding), `show route-map`(Policy routing matches). 일치하지 않는 트래픽은 일반 라우팅을 따릅니다.

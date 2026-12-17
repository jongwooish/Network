# IP Routing Explained

[English](../02-IP-Routing-Explained.md) | **한국어** | [日本語](02-IP-Routing-Explained.ja.md) | [简体中文](02-IP-Routing-Explained.zh-CN.md) | [Español](02-IP-Routing-Explained.es.md) | [Français](02-IP-Routing-Explained.fr.md)

라우터가 IP 패킷을 실제로 전달하는 것을 **IP 라우팅** 이라고 합니다. 이것은 정적 경로나 동적 라우팅 프로토콜로 네트워크 경로를 "배우는" 과정과는 관계가 없고, 라우터가 IP 패킷을 한 인터페이스에서 다른 인터페이스로 **전달할 때 거치는 단계** 에 관한 이야기입니다. 이번 글에서는 예시 하나로 그 단계를 모두 따라가 보겠습니다. 라우터와 라우팅의 기초는 [Introduction to Routers and Routing](../../01-Introduction-to-Routers-and-Routing/README/01-Introduction-to-Routers-and-Routing.ko.md)을 참고하세요.

## 장비별로 하는 일 한눈에 보기

| 장비 | 하는 일 |
| --- | --- |
| H1(출발지) | 목적지가 로컬인지 원격인지 판단 → 기본 게이트웨이의 MAC 주소를 ARP 테이블에서 찾음 → 프레임 전송 |
| R1, R2(라우터) | FCS 확인 → 목적지 MAC 확인 → IP 패킷 꺼내기 → 헤더 체크섬 확인 → 라우팅 테이블 조회 → TTL 1 감소·체크섬 재계산 → ARP 조회 → 새 프레임으로 전송 |
| H2(목적지) | FCS 확인 → 목적지 MAC·IP가 자기 것인지 확인 → Protocol 필드를 보고 전송 계층으로 넘김 |

---

## 1. 실습 토폴로지

다음 토폴로지를 사용합니다. 호스트 두 대와 라우터 두 대가 있고, H1이 H2에게 보내는 IP 패킷을 R1과 R2가 라우팅해야 합니다.

![Lab topology: H1 - R1 - R2 - H2 with IP and MAC addresses](../images/ip-routing/00-lab-topology.png)

| 장비 | 인터페이스 | IP 주소 | MAC 주소 |
| --- | --- | --- | --- |
| H1 | Fa0 | 192.168.1.1 | 0030.A31C.B34A |
| R1 | Gi0/0 | 192.168.1.254 | 000D.BD08.6801 |
| R1 | Gi0/1 | 192.168.12.1 | 000D.BD08.6802 |
| R2 | Gi0/1 | 192.168.12.2 | 0001.63CE.8E02 |
| R2 | Gi0/0 | 192.168.2.254 | 0001.63CE.8E01 |
| H2 | Fa0 | 192.168.2.2 | 0003.E459.E0B6 |

> 원문 PDF의 첫 그림과 프레임 주소 그림은 교재 토폴로지의 MAC 주소(fa16.3e…)와 인터페이스(Gi0/1, Gi0/2)를 쓰지만, 설명과 캡처는 이 실습 토폴로지 기준입니다. 이 문서는 실습 토폴로지의 주소로 통일했습니다.

---

## 2. H1: 목적지는 로컬인가, 원격인가?

장비별로 한 단계씩 보겠습니다. 먼저 H1입니다. H1은 출발지 IP 주소가 자신(192.168.1.1)이고 목적지가 H2(192.168.2.2)인 IP 패킷을 만듭니다. H1이 스스로에게 던지는 첫 번째 질문은 다음과 같습니다.

> **목적지가 로컬인가, 원격인가?**

H1은 자신의 IP 주소, 서브넷 마스크, 목적지 IP 주소를 보고 이 질문에 답합니다.

![ipconfig on H1](../images/ip-routing/01-h1-ipconfig.png)

H1은 192.168.1.0/24 네트워크에 있으므로 192.168.1.1~254 범위의 IP 주소가 모두 로컬입니다. 목적지(192.168.2.2)는 로컬 서브넷 밖에 있으므로 **기본 게이트웨이** 를 써야 합니다.

이제 H1은 이더넷 프레임을 만들고 출발지 MAC 주소를 넣은 뒤, 두 번째 질문을 합니다. **기본 게이트웨이의 목적지 MAC 주소를 알고 있는가?** 답을 찾으려고 ARP 테이블을 확인합니다.

![arp -a on H1](../images/ip-routing/02-h1-arp.png)

H1에는 192.168.1.254의 ARP 항목이 있습니다. 없었다면 ARP 요청을 보냈을 것입니다. 이제 다음 주소를 담은, IP 패킷을 실은 이더넷 프레임이 만들어졌습니다.

![Frame from H1 to R1](../images/ipr-addr-h1.svg)

이 프레임은 R1으로 향합니다.

---

## 3. R1: 프레임 확인과 패킷 꺼내기

이더넷 프레임이 R1에 도착합니다. R1은 호스트보다 할 일이 많습니다. 가장 먼저 이더넷 프레임의 **FCS(Frame Check Sequence)** 가 올바른지 확인합니다.

![Step 1 on the router: check the FCS](../images/ipr-frame-fcs.svg)

FCS가 틀리면 프레임은 바로 버려집니다. 이더넷에는 오류 복구가 없고, 오류 복구는 전송 계층의 TCP 같은 상위 계층 프로토콜이 맡습니다.

FCS가 올바르면, 다음 중 하나에 해당할 때 프레임을 처리합니다.

- 목적지 MAC 주소가 라우터 인터페이스의 주소인 경우
- 목적지 MAC 주소가 라우터 인터페이스가 연결된 서브넷의 브로드캐스트 주소인 경우
- 목적지 MAC 주소가 라우터가 수신하는 멀티캐스트 주소인 경우

이 예에서는 목적지 MAC 주소가 R1 GigabitEthernet 0/0 인터페이스의 MAC 주소와 같으므로 프레임을 처리합니다. 이더넷 프레임에서 IP 패킷을 **꺼내고(de-encapsulate)**, 프레임은 버립니다.

![Extract the IP packet, discard the frame](../images/ipr-frame-decap.svg)

라우터는 이제 IP 패킷을 봅니다. 가장 먼저 **헤더 체크섬** 이 맞는지 확인합니다.

![IP header: check the header checksum](../images/ipr-ip-checksum.svg)

헤더 체크섬이 틀리면 IP 패킷은 바로 버려집니다. 네트워크 계층에도 오류 복구가 없으며, 이 역시 상위 계층에 맡깁니다. 헤더 체크섬이 맞으면 **목적지 IP 주소** 를 봅니다.

![IP header: look at the destination address](../images/ipr-ip-destination.svg)

---

## 4. R1: 라우팅 테이블 조회와 TTL

R1은 라우팅 테이블에 일치하는 항목이 있는지 확인합니다.

```
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.254/32 is directly connected, GigabitEthernet0/0
S    192.168.2.0/24 [1/0] via 192.168.12.2
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.1/32 is directly connected, GigabitEthernet0/1
```

R1은 `S 192.168.2.0/24 [1/0] via 192.168.12.2` 항목으로 192.168.2.0/24 네트워크에 가는 방법을 알고 있고, 다음 홉(next hop) IP 주소는 192.168.12.2입니다. 이제 192.168.12.2에 가는 방법을 알고 있는지 라우팅 테이블을 **한 번 더 조회** 합니다. 이것을 **재귀 라우팅(recursive routing)** 이라고 합니다. `C 192.168.12.0/24` 항목이 있으므로 나갈 인터페이스는 GigabitEthernet 0/1입니다.

IP 패킷을 전달하기 전에 할 일이 하나 남았습니다. 라우팅을 하고 있으므로 **TTL(Time to Live) 필드를 1 줄여야** 합니다. R1이 TTL을 줄이면 IP 헤더가 바뀌므로 **헤더 체크섬을 새로 계산** 해야 합니다.

![IP header after R1: TTL decreased, new checksum](../images/ipr-ip-ttl.svg)

---

## 5. R1: ARP 조회와 새 프레임

이 작업이 끝나면 R1은 ARP 테이블에 192.168.12.2 항목이 있는지 확인합니다.

```
R1#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.1.1            81   0030.A31C.B34A  ARPA   GigabitEthernet0/0
Internet  192.168.1.254           -   000D.BD08.6801  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            -   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            0   0001.63CE.8E02  ARPA   GigabitEthernet0/1
```

문제없이 ARP 테이블에 항목이 있습니다(`192.168.12.2 → 0001.63CE.8E02`). 없었다면 R1은 192.168.12.2의 MAC 주소를 찾으려고 ARP 요청을 보냈을 것입니다. R1은 출발지에 자신의 GigabitEthernet 0/1 MAC 주소, 목적지에 R2의 MAC 주소를 넣은 **새 이더넷 프레임** 을 만들고, IP 패킷을 이 프레임에 담습니다.

![Frame from R1 to R2](../images/ipr-addr-r1.svg)

이 프레임은 R2로 향합니다.

---

## 6. R2: 같은 과정 반복

이더넷 프레임이 R2에 도착합니다. R2도 R1처럼 다음을 먼저 합니다.

- 이더넷 프레임의 FCS를 확인합니다.
- IP 패킷을 꺼내고 프레임은 버립니다.
- IP 헤더 체크섬을 확인합니다.
- 목적지 IP 주소를 확인합니다.

라우팅 테이블에서는 다음 항목을 찾습니다.

```
R2#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.12.1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.254/32 is directly connected, GigabitEthernet0/0
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.2/32 is directly connected, GigabitEthernet0/1
```

192.168.2.0/24 네트워크는 R2의 GigabitEthernet 0/0에 **직접 연결** 되어 있습니다. R2는 IP 패킷의 TTL을 254에서 253으로 줄이고, IP 헤더 체크섬을 다시 계산한 뒤, 192.168.2.2에 가는 방법을 알고 있는지 ARP 테이블을 확인합니다.

```
R2#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.2.2             0   0003.E459.E0B6  ARPA   GigabitEthernet0/0
Internet  192.168.2.254           -   0001.63CE.8E01  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            4   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            -   0001.63CE.8E02  ARPA   GigabitEthernet0/1
R2#
```

ARP 항목이 있습니다. 새 이더넷 프레임을 만들고 IP 패킷을 담습니다. 주소는 다음과 같습니다.

![Frame from R2 to H2](../images/ipr-addr-r2.svg)

이 프레임이 H2로 전달됩니다.

---

## 7. H2: 패킷 받기

H2는 이더넷 프레임을 받고 다음을 합니다.

- FCS를 확인합니다.
- 목적지 MAC 주소가 자신의 MAC 주소인지 확인합니다.
- 프레임에서 IP 패킷을 꺼냅니다.
- IP 패킷의 목적지가 자신의 IP 주소인지 확인합니다.

그다음 H2는 **Protocol 필드** 를 보고 어떤 전송 계층 프로토콜인지 알아냅니다. 이후에 일어나는 일은 전송 계층 프로토콜에 따라 다릅니다.

---

## 핵심 정리

- **IP 라우팅** 은 경로를 배우는 과정이 아니라, 라우터가 IP 패킷을 한 인터페이스에서 다른 인터페이스로 **전달하는 과정** 입니다.
- 호스트는 먼저 목적지가 **로컬 서브넷** 인지 봅니다. 로컬이면 ARP 테이블에서 목적지 IP의 MAC 주소를, **원격** 이면 **기본 게이트웨이** 의 MAC 주소를 찾아 이더넷 프레임의 목적지에 넣습니다.
- 라우터는 프레임을 받으면 **FCS를 확인** 하고(틀리면 버림), 목적지 MAC이 자기 MAC·서브넷 브로드캐스트·수신 중인 멀티캐스트인지 확인한 뒤 **IP 패킷을 꺼내고 프레임은 버립니다.**
- 라우팅 테이블에서 목적지 IP와 일치하는 항목으로 **나갈 인터페이스와 다음 홉** 을 찾고(필요하면 재귀 조회), **TTL을 1 줄이고 헤더 체크섬을 다시 계산** 합니다.
- 목적지 IP나 다음 홉 IP의 MAC 주소를 **ARP 테이블** 에서 찾아 **새 이더넷 프레임** 에 패킷을 담아 보냅니다. MAC 주소는 홉마다 바뀌고, IP 주소는 그대로입니다.

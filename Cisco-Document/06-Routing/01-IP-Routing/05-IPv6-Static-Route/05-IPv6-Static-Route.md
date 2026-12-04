# IPv6 Static Route

**한국어** | [English](README/05-IPv6-Static-Route.en.md) | [日本語](README/05-IPv6-Static-Route.ja.md) | [简体中文](README/05-IPv6-Static-Route.zh-CN.md) | [Español](README/05-IPv6-Static-Route.es.md) | [Français](README/05-IPv6-Static-Route.fr.md)

IPv4 정적 경로를 설정할 줄 안다면 **IPv6 정적 경로** 도 어렵지 않습니다. 명령어와 문법이 거의 같고, 몇 가지만 다릅니다. 이번 글에서는 IPv6 정적 경로의 모든 종류를 직접 설정해 보겠습니다. 특정 트래픽만 다른 다음 홉으로 보내는 방법은 이전 글 [Policy Based Routing (PBR)](../04-Policy-Based-Routing-PBR/04-Policy-Based-Routing-PBR.md)를 참고하세요.

## IPv6 정적 경로 한눈에 보기

| 경로 종류 | 목적지 예시 | 명령 형식 |
| --- | --- | --- |
| 프리픽스 정적 경로 | `2001:DB8:2:2::/64` | `ipv6 route 2001:db8:2:2::/64 <다음 홉>` |
| 정적 기본 경로 | `::/0` | `ipv6 route ::/0 <다음 홉>` |
| 정적 호스트 경로 | `2001:DB8:2:2::2/128` | `ipv6 route 2001:db8:2:2::2/128 <다음 홉>` |
| 플로팅 정적 경로 | `2001:DB8:23:23::/64` | `ipv6 route <프리픽스> <다음 홉> <AD>` |

| `<다음 홉>` 종류 | 예시 | 조건 |
| --- | --- | --- |
| 출구 인터페이스 | `s0/0/0` | 점대점(point-to-point) 인터페이스에서만 동작 |
| 글로벌 유니캐스트 주소 | `2001:db8:12:12::2` | 라우팅 테이블로 출구 인터페이스를 찾음 |
| 링크 로컬 주소 | `s0/0/0 FE80::2E0:B0FF:FE0B:8801` | 출구 인터페이스를 반드시 함께 지정 |

---

## 1. 실습 토폴로지

다음 토폴로지를 사용합니다.

![IPv6 static route lab topology](images/ipv6-topology.svg)

R1과 R2는 시리얼 링크로 연결되어 있습니다. R2에는 IPv6 주소 **2001:DB8:2:2::2/64** 를 가진 루프백 인터페이스가 있습니다. R1에서 이 주소에 갈 수 있는지 확인해 보겠습니다.

다음 홉은 아래 세 가지 방법으로 지정할 수 있습니다. 이 세 가지는 이어지는 모든 경로 종류에 똑같이 쓰입니다.

![Three ways to point an IPv6 static route at R2](images/ipv6-next-hop-types.svg)

---

## 2. 프리픽스 정적 경로

가장 간단한 예부터 시작하겠습니다. 가고 싶은 프리픽스 **2001:DB8:2:2::/64** 에 대한 정적 경로를 만듭니다.

### 2-1. 출구 인터페이스

IPv4처럼 인터페이스를 다음 홉으로 쓸 수 있습니다. 단, **점대점 인터페이스** 에서만 동작합니다.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0
```

라우팅 테이블은 다음과 같습니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: C - Connected, L - Local, S - Static, R - RIP, B - BGP
       U - Per-user Static route, M - MIPv6
       I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect
       O - OSPF intra, OI - OSPF inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2
       D - EIGRP, EX - EIGRP external
S   2001:DB8:2:2::/64 [1/0]
     via Serial0/0/0, directly connected
```

동작하는지 확인해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 6/7/8 ms
```

핑이 성공합니다.

FastEthernet 인터페이스로 같은 설정을 하면 라우터가 명령은 받아들이지만 핑은 실패합니다. **멀티액세스 인터페이스에서는 이 방법을 쓸 수 없습니다.**

### 2-2. 글로벌 유니캐스트 다음 홉

출구 인터페이스 대신 **글로벌 유니캐스트 주소** 를 다음 홉으로 지정할 수도 있습니다.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2
R1(config)#
```

라우팅 테이블은 다음과 같습니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via 2001:DB8:12:12::2
```

동작하는지 확인해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

전혀 문제가 없습니다.

글로벌 유니캐스트 주소 대신 **고유 로컬 주소(unique local address)** 를 써도 됩니다. IPv4의 사설 주소에 해당하는 주소입니다.

### 2-3. 링크 로컬 다음 홉

IPv4와 IPv6의 차이 중 하나는 IPv6가 **인터페이스마다 링크 로컬 주소를 만든다** 는 점입니다. RIPng, EIGRP, OSPFv3 같은 라우팅 프로토콜도 이 링크 로컬 주소를 다음 홉 주소로 씁니다. R2의 링크 로컬 주소를 확인해 보겠습니다.

```
R2#sh ipv6 int serial 0/0/0
Serial0/0/0 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::2E0:B0FF:FE0B:8801
```

이 주소를 다음 홉으로 써 보겠습니다. 글로벌 유니캐스트 주소를 다음 홉으로 쓰면 라우터는 라우팅 테이블을 보고 어느 출구 인터페이스로 보낼지 알아낼 수 있습니다. 하지만 링크 로컬 주소는 어느 인터페이스로 보내야 할지 알 수 없으므로, **출구 인터페이스와 링크 로컬 주소를 함께** 지정해야 합니다.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

라우팅 테이블은 다음과 같습니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

확실히 하기 위해 핑을 해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

문제없습니다.

---

## 3. 정적 기본 경로

IPv4처럼 **정적 기본 경로(static default route)** 도 만들 수 있습니다. 기본 경로는 주소가 모두 0(`::`)이고 프리픽스 길이가 `/0` 입니다. IPv4의 `0.0.0.0/0` 에 해당합니다. 출구 인터페이스, 글로벌 유니캐스트, 링크 로컬 주소 세 가지를 모두 써 보겠습니다.

### 3-1. 출구 인터페이스

먼저 출구 인터페이스입니다.

```
R1(config)#ipv6 route ::/0 s0/0/0
R1(config)#
```

라우팅 테이블입니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via Serial0/0/0, directly connected
```

핑을 해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 3-2. 글로벌 유니캐스트 다음 홉

이번에는 출구 인터페이스 대신 글로벌 유니캐스트 다음 홉 주소를 써 보겠습니다.

```
R1(config)#ipv6 route ::/0 2001:db8:12:12::2
R1(config)#
```

라우팅 테이블입니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via 2001:DB8:12:12::2
```

핑을 해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

다음 방법으로 넘어가겠습니다.

### 3-3. 링크 로컬 다음 홉

글로벌 유니캐스트 다음 홉 주소를 링크 로컬 주소로 바꿔 보겠습니다.

```
R1(config)#ipv6 route ::/0 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

라우팅 테이블입니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

핑을 해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

핑이 성공합니다.

---

## 4. 정적 호스트 경로

IPv6 주소 하나에 대한 정적 경로도 만들 수 있습니다. 이것을 **정적 호스트 경로(static host route)** 라고 합니다. 앞의 예와 같지만, 이번에는 **2001:DB8:2:2::2/128** 항목을 만듭니다. IPv4에서 `/32` 서브넷 마스크를 쓰는 것과 비슷합니다.

### 4-1. 출구 인터페이스

먼저 출구 인터페이스입니다.

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0
R1(config)#
```

라우팅 테이블입니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via Serial0/0/0, directly connected
```

핑을 해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-2. 글로벌 유니캐스트 다음 홉

글로벌 유니캐스트 주소를 다음 홉으로 써 보겠습니다.

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 2001:db8:12:12::2
R1(config)#
```

라우팅 테이블입니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via 2001:DB8:12:12::2
```

핑을 해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-3. 링크 로컬 다음 홉

마지막으로 링크 로컬 주소를 다음 홉으로 써 보겠습니다.

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

R1의 라우팅 테이블입니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

다시 핑을 해 보겠습니다.

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

---

## 5. 플로팅 정적 경로

**플로팅 정적 경로(floating static route)** 도 설정할 수 있습니다. 테스트하려면 라우터를 하나 더 추가해야 합니다.

![IPv6 floating static route: R3 primary, R2 backup](images/ipv6-floating.svg)

토폴로지에 R3를 추가하고, R2와 R3 두 라우터에 같은 루프백 주소(2001:DB8:23:23::23)를 설정했습니다. 평소에는 **R3를 주 경로** 로 쓰고, 그 링크가 끊기면 **R2** 를 쓰게 하려고 합니다.

> 원문은 루프백 주소를 `2001:DB8:23:23::23/128` 로 설명하지만, 캡처의 정적 경로와 라우팅 테이블은 `2001:DB8:23:23::/64` 프리픽스를 사용합니다. 이 글은 캡처를 따릅니다.

R3를 주 경로로 쓰기 위한 정적 경로는 다음과 같습니다.

```
R1(config)#ipv6 route 2001:db8:23:23::/64 2001:db8:13:13::3
R1(config)#
```

### 5-1. 출구 인터페이스

먼저 출구 인터페이스를 써 보겠습니다. 정적 경로는 다음과 같습니다.

```
R1(config)#ipv6 route 2001:db8:23:23::/64 s0/0/0 2
R1(config)#
```

명령 끝에 **관리 거리(AD) 2** 를 지정한 것을 보세요. 두 인터페이스가 모두 살아 있을 때는 R1이 모든 트래픽을 R3로 보냅니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 6 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
C   2001:DB8:13:13::/64 [0/0]
     via FastEthernet0/0, directly connected
L   2001:DB8:13:13::1/128 [0/0]
     via FastEthernet0/0, receive
S   2001:DB8:23:23::/64 [1/0]
     via 2001:DB8:13:13::3
```

기본 관리 거리가 **1** 인 것을 볼 수 있습니다. 플로팅 정적 경로를 테스트하기 위해 FastEthernet 0/0 인터페이스를 shut하겠습니다.

```
R1(config)#int f0/0
R1(config-if)#shut
```

라우팅 테이블을 다시 보겠습니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
S   2001:DB8:23:23::/64 [2/0]
     via Serial0/0/0, directly connected
```

이제 **R2로 가는 항목이 설치** 되었습니다. 라우팅 테이블에 관리 거리 값 **2** 도 보입니다.

### 5-2. 글로벌 유니캐스트 다음 홉

출구 인터페이스 대신 글로벌 유니캐스트 주소를 다음 홉으로 쓸 수도 있습니다.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2 2
```

그러면 라우팅 테이블은 다음과 같습니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via 2001:DB8:12:12::2
```

### 5-3. 링크 로컬 다음 홉

링크 로컬 주소를 다음 홉으로 쓸 수도 있습니다.

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:F7FF:FE41:3E01 2
R1(config)#
```

라우팅 테이블입니다.

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via FE80::2E0:F7FF:FE41:3E01, Serial0/0/0
```

> 원문은 5-2와 5-3 캡처의 목적지가 `2001:DB8:23:23::/64` 가 아니라 `2001:DB8:2:2::/64` 이고, 링크 로컬 주소도 2장에서 확인한 `FE80::2E0:B0FF:FE0B:8801` 이 아니라 `FE80::2E0:F7FF:FE41:3E01` 입니다. 명령 형식(다음 홉 뒤에 AD 2)은 같으므로 캡처를 그대로 실었습니다.

---

## 핵심 정리

- IPv6 정적 경로는 `ipv6 route <프리픽스>/<길이> <다음 홉> [AD]` 형식이며, IPv4 `ip route` 와 거의 같습니다.
- 경로 종류: **프리픽스 경로**(`/64`), **기본 경로**(`::/0`, IPv4의 `0.0.0.0/0`), **호스트 경로**(`/128`, IPv4의 `/32`), **플로팅 경로**(끝에 AD 지정).
- **출구 인터페이스** 만 지정하는 방법은 점대점 인터페이스에서만 동작합니다. FastEthernet 같은 멀티액세스 인터페이스에서는 명령은 들어가도 핑이 실패합니다.
- **글로벌 유니캐스트**(또는 고유 로컬) 다음 홉은 라우팅 테이블로 출구 인터페이스를 찾습니다.
- **링크 로컬** 다음 홉은 어느 링크의 주소인지 알 수 없으므로 `s0/0/0 FE80::...` 처럼 **출구 인터페이스를 함께** 지정해야 합니다. 링크 로컬 주소는 `show ipv6 interface` 로 확인합니다.
- 플로팅 정적 경로는 AD를 주 경로(기본 1)보다 높게(예: `2`) 지정합니다. 주 경로가 사라지면 라우팅 테이블에 `[2/0]` 으로 설치됩니다.

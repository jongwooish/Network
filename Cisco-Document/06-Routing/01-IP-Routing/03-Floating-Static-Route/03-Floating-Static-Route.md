# Floating Static Route

**한국어** | [English](README/03-Floating-Static-Route.en.md) | [日本語](README/03-Floating-Static-Route.ja.md) | [简体中文](README/03-Floating-Static-Route.zh-CN.md) | [Español](README/03-Floating-Static-Route.es.md) | [Français](README/03-Floating-Static-Route.fr.md)

정적 경로(static route)는 **관리 거리(administrative distance, AD)가 1** 로 매우 낮습니다. 그래서 라우터는 동적 라우팅 프로토콜로 배운 경로보다 정적 경로를 더 좋아합니다. 정적 경로를 **백업 경로** 로 쓰고 싶다면 관리 거리를 바꿔야 합니다. 이것을 **플로팅 정적 경로(floating static route)** 라고 합니다. 이번 글에서는 설정 방법을 보여 드리겠습니다. 라우터가 패킷을 전달하는 과정은 [IP Routing Explained](../02-IP-Routing-Explained/02-IP-Routing-Explained.md)를 참고하세요.

## 관리 거리 한눈에 보기

| 경로 | 관리 거리(AD) | 이 실습에서의 역할 |
| --- | --- | --- |
| 직접 연결(connected) | 0 | — |
| 정적 경로(기본값) | 1 | RIP 경로를 밀어내 버림 |
| RIP | 120 | 기본 경로(R2 경유) |
| 정적 경로(AD 121로 설정) | 121 | 백업 경로(R3 경유) |

---

## 1. 실습 토폴로지

다음 토폴로지를 사용합니다. R1은 R2나 R3를 거쳐 192.168.23.0/24 네트워크에 갈 수 있습니다.

![Lab topology: R1, R2, R3 in a triangle](images/floating-static/00-lab-topology.png)

이번 실습의 목표는 아래와 같습니다. 평소에는 RIP로 배운 R2 경유 경로를 쓰고, 그 경로가 사라지면 R3 경유 정적 경로가 대신 쓰이게 합니다.

![Floating static route as a backup](images/fsr-backup.svg)

---

## 2. RIP 설정

R1과 R2에 RIP를 설정해서 R1이 이 네트워크에 갈 수 있게 하겠습니다.

```
R1(config)#router rip
R1(config-router)#ver 2
R1(config-router)#no auto
R1(config-router)#network 192.168.12.0
R1(config-router)#
```

```
R2(config)#router rip
R2(config-router)#ver 2
R2(config-router)#no auto
R2(config-router)#network 192.168.12.0
R2(config-router)#network 192.168.23.0
R2(config-router)#
```

이제 R1은 R2를 거쳐 이 네트워크에 갈 수 있어야 합니다.

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:08, GigabitEthernet0/0
```

됐습니다. R1에 경로가 생겼습니다(`R`, AD 120). R3를 백업으로 쓰고 싶다면 어떻게 할까요? R3는 라우팅 프로토콜을 돌리지 않으므로 **정적 경로** 를 써야 합니다. 라우터가 내가 관리할 수 없는 장비일 때 이런 상황이 생길 수 있습니다.

---

## 3. 기본 AD로 정적 경로를 넣으면?

R3를 거쳐 192.168.23.0/24로 가는 정적 경로를 만들어 보겠습니다.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

이 정적 경로는 동작하지만 문제가 하나 있습니다. 라우팅 테이블을 보세요.

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [1/0] via 192.168.13.3
```

관리 거리가 더 낮기 때문에(정적 경로는 1) **RIP 경로가 사라졌습니다.** 이 정적 경로를 지우겠습니다.

```
R1(config)#no ip route 192.168.23.0 255.255.255.0 192.168.13.3
R1(config)#
```

---

## 4. AD를 지정한 플로팅 정적 경로

비결은 정적 경로를 설정할 때 **AD를 함께 지정** 하는 것입니다. 방법은 다음과 같습니다.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 ?
  <1-255>  Distance metric for this route
  <cr>
```

RIP의 관리 거리는 120이므로 이보다 큰 숫자를 고르면 정적 경로가 백업으로 쓰입니다. **121** 로 해 보겠습니다.

```
R1(config)#ip route 192.168.23.0 255.255.255.0 192.168.13.3 121
R1(config)#
```

이제 라우팅 테이블을 확인하면 다음과 같습니다.

```
R1#sh ip route | begin 192.168.23.0
R    192.168.23.0/24 [120/1] via 192.168.12.2, 00:00:14, GigabitEthernet0/0
```

다시 **RIP 항목이 쓰이고** 있습니다. 정적 경로는 보이지 않는 곳에서 여전히 대기하고 있습니다.

---

## 5. 백업 경로 동작 확인

정말 그런지 확인해 보겠습니다. 테스트를 위해 R2의 인터페이스(g0/0)를 shut합니다.

```
R2(config)#int g0/0
R2(config-if)#shut
```

RIP는 꽤 느린 라우팅 프로토콜이라 경로가 사라질 때까지 한동안 기다려야 합니다. 잠시 뒤 R1의 라우팅 테이블이 바뀐 것을 볼 수 있습니다.

```
R1#sh ip route | begin 192.168.23.0
S    192.168.23.0/24 [121/0] via 192.168.13.3
```

드디어 **플로팅 정적 경로가 라우팅 테이블에 설치** 되었습니다. AD가 121로 표시됩니다. R2의 인터페이스를 다시 no shut하면 RIP 경로가 다시 설치됩니다.

---

## 핵심 정리

- 정적 경로의 기본 **AD는 1** 이라서, 그냥 넣으면 동적 라우팅 프로토콜(RIP AD 120 등)로 배운 경로를 밀어냅니다.
- **플로팅 정적 경로** 는 AD를 기본 경로보다 **높게** 지정한 정적 경로입니다: `ip route <네트워크> <마스크> <다음 홉> <AD>` (예: `... 192.168.13.3 121`).
- 평소에는 AD가 낮은 경로(RIP)가 라우팅 테이블에 있고, 그 경로가 사라지면 플로팅 정적 경로가 `S ... [121/0]` 으로 설치됩니다. 원래 경로가 돌아오면 다시 뒤로 물러납니다.
- 동적 라우팅 경로나, AD가 더 낮은 다른 정적 경로의 **백업** 으로 쓸 수 있습니다.
- 확인 명령: `show ip route | begin <네트워크>`. RIP처럼 느린 프로토콜은 경로가 바뀌기까지 시간이 걸립니다.

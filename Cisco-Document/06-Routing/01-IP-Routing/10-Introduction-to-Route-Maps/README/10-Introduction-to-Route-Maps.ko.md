# Introduction to Route-Maps

[English](../10-Introduction-to-Route-Maps.md) | **한국어** | [日本語](10-Introduction-to-Route-Maps.ja.md) | [简体中文](10-Introduction-to-Route-Maps.zh-CN.md) | [Español](10-Introduction-to-Route-Maps.es.md) | [Français](10-Introduction-to-Route-Maps.fr.md)

이전 글 [Prefix-List Configuration](../../09-Prefix-List-Configuration/README/09-Prefix-List-Configuration.ko.md)에서는 프리픽스 리스트로 허용할 경로를 정했습니다. **경로 맵(route-map)** 은 여기서 한 걸음 더 나아갑니다. Cisco 장비에서 **"if-then" 프로그램** 처럼 동작해서, 조건을 검사하고 일치하면 값을 **설정(set)** 할 수도 있습니다. 이번 글에서는 경로 맵이 처리되는 방식을 살펴본 뒤, 실습으로 permit/deny 조합을 모두 확인하고, 여러 조건을 한꺼번에 검사하고, 마지막으로 `set` 으로 메트릭을 바꿔 보겠습니다.

## 경로 맵 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 무엇인가 | 순서가 있는 `permit`/`deny` 문의 목록. 각 문에 `match`, `set` 명령을 넣을 수 있음 |
| 동작 원리 | 어떤 문의 `match` 조건이 참이면(IF), 그 문의 동작과 `set` 명령을 적용(THEN) |
| 처리 순서 | 순서 번호가 낮은 문부터 검사, 처음 일치한 문으로 결정, 아무것도 안 맞으면 **암묵적 거부** |
| `match` 가 없는 문 | 모든 것과 일치 |
| match 예시 | 액세스 리스트, 프리픽스 리스트, BGP AS 경로, 로컬 프리퍼런스, 패킷 길이 등 |
| set 예시 | 메트릭, 다음 홉, BGP weight/community, 재분배 태그, DSCP 등 |
| 쓰이는 곳 | 경로 필터링, 재분배, BGP 속성, 정책 기반 라우팅, QoS 마킹 |

---

## 1. 경로 맵의 동작 방식

몇 가지 대표적인 쓰임새를 보면 "if-then" 개념을 알 수 있습니다.

- EIGRP 경로 중 일부만 광고: 프리픽스가 액세스 리스트에 맞으면, 광고한다.
- BGP 속성 설정: 프리픽스가 192.168.0.0/24에 맞으면, 로컬 프리퍼런스를 500으로 설정한다.
- 선택적 재분배: 프리픽스가 192.168.4.0/24에 맞으면, OSPF에서 EIGRP로 재분배한다.
- 정책 기반 라우팅: 패킷이 500바이트보다 길면, 다음 홉을 192.168.1.254로 바꾼다.

경로 맵은 훨씬 강력한 액세스 리스트라고 생각하면 됩니다. 프리픽스 말고도 다양한 조건을 검사할 수 있고, 값을 바꿀 수도 있습니다.

액세스 리스트처럼 경로 맵도 permit와 deny 문의 목록이며, 위에서부터 검사합니다.

![Route-map statements are checked top to bottom](../images/rmap-flow.svg)

- **일치(match)**: 그 문의 동작을 적용하고, 나머지 문은 검사하지 않습니다.
- **불일치(no match)**: 다음 문으로 넘어갑니다.
- 어떤 문에도 맞지 않으면 끝에 보이지 않게 있는 **암묵적 거부(implicit deny)** 가 적용됩니다.

각 문에는 **match 조건** 을 하나 이상 넣을 수 있습니다. match 조건이 없는 문은 모든 것과 일치합니다.

![Each statement can have match conditions](../images/rmap-match.svg)

문은 **set** 명령으로 무언가를 바꿀 수도 있습니다. 이것이 "then" 부분입니다. match 조건이 참이면(IF), 무언가를 설정합니다(THEN).

![IF the statement matches, THEN set something](../images/rmap-set.svg)

---

## 2. 실습 토폴로지

EIGRP를 실행하는 라우터 두 대를 씁니다.

![Route-map lab topology](../images/rmap-topology.svg)

R1에는 루프백 인터페이스가 네 개 있고, 이것을 EIGRP로 광고합니다.

![R1 interfaces](../images/rmap/01-r1-interfaces.png)

R2는 네트워크 네 개를 모두 배웠습니다.

![R2 routing table before filtering](../images/rmap/02-r2-routes-before.png)

경로 맵은 **R2** 의 `router eigrp 1` 아래에서 `distribute-list route-map <이름> in` 으로 적용합니다. 따라서 R2가 R1에게서 받아들이는 경로를 걸러 냅니다.

> 원문은 경로 맵이 "R1이 R2에게 광고하는" 네트워크를 걸러 낸다고 설명하지만, `distribute-list … in` 명령은 R2의 들어오는 방향에 설정되어 있습니다. R2가 R1에게서 받아들이는 경로를 걸러 내는 것이며, R2 라우팅 테이블에 나타나는 결과는 같습니다.

---

## 3. 경로 맵 만들기

경로 맵에는 이름이 필요합니다. 첫 번째 경로 맵 이름은 TEST_1로 하겠습니다.

![route-map name and sequence](../images/rmap/03-route-map-name.png)

액세스 리스트처럼 각 문은 `permit` 아니면 `deny` 입니다. 순서 번호 10의 `permit` 을 고릅니다. 경로 맵 안에서 가장 중요한 명령은 `match` 와 `set` 입니다.

![Route-map configuration commands](../images/rmap/04-route-map-options.png)

`match` 에는 검사할 수 있는 조건이 아주 많습니다.

![match options](../images/rmap/05-match-options.png)

액세스 리스트를 조건으로 쓰려고 하니 `match ip address` 를 씁니다. 이 명령은 액세스 리스트나 프리픽스 리스트를 받습니다.

![match ip address](../images/rmap/06-match-ip.png)

R1_L0_PERMIT라는 액세스 리스트를 지정합니다.

![match ip address R1_L0_PERMIT](../images/rmap/07-match-acl.png)

이제 경로 맵은 있지만 아직 아무 일도 하지 않습니다. 액세스 리스트가 아직 없고, 경로 맵을 어디에도 적용하지 않았기 때문입니다.

---

## 4. route-map permit + access-list permit

192.168.0.0/24를 허용하는 액세스 리스트를 만듭니다.

![access-list R1_L0_PERMIT](../images/rmap/08-acl-r1-l0-permit.png)

그리고 경로 맵을 EIGRP의 distribute-list로 붙입니다.

![distribute-list route-map TEST_1 in](../images/rmap/09-distribute-list-test1.png)

EIGRP는 distribute-list를 적용하면 이웃과 다시 동기화(resync)하기 때문에 테스트하기 편합니다.

![EIGRP resync message](../images/rmap/10-eigrp-resync.png)

지금 설정은 다음과 같습니다.

![TEST_1 and R1_L0_PERMIT](../images/rmap/11-test1-config.png)

![R2 routing table with TEST_1](../images/rmap/12-test1-result.png)

192.168.0.0/24만 남았습니다. 이유는 다음과 같습니다.

- 경로 맵에는 액세스 리스트를 match 조건으로 쓰는 permit 문이 하나 있습니다.
- 액세스 리스트는 192.168.0.0/24만 허용하므로, 이 네트워크는 일치해서 허용됩니다.
- 나머지 네트워크는 액세스 리스트에 맞지 않으므로(암묵적 거부) 10번 문에도 맞지 않습니다.
- 다른 문이 없으니 경로 맵의 암묵적 거부에 걸립니다.

---

## 5. route-map permit + access-list deny

이번에는 경로 맵 문은 permit 그대로 두고, deny 문이 있는 액세스 리스트를 씁니다.

![access-list R1_L0_DENY](../images/rmap/13-acl-r1-l0-deny.png)

![route-map TEST_2](../images/rmap/14-test2-route-map.png)

![distribute-list route-map TEST_2 in](../images/rmap/15-test2-apply.png)

![R2 routing table with TEST_2](../images/rmap/16-test2-result.png)

경로가 하나도 없습니다. 이유는 다음과 같습니다.

- 경로 맵에는 액세스 리스트를 match 조건으로 쓰는 permit 문이 하나 있습니다.
- 액세스 리스트는 192.168.0.0/24를 거부하고 permit 문이 없으므로, 암묵적 거부로 나머지도 모두 거부합니다.
- 10번 문에 맞는 것이 하나도 없으니, 모든 네트워크가 경로 맵의 암묵적 거부에 걸립니다.

192.168.0.0/24만 막고 나머지를 허용하려 했다면, 액세스 리스트에 `permit any` 를 추가해야 합니다.

> 원문은 여기서 "192.168.0.0/32만 거부"라고 적었지만, 캡처의 액세스 리스트는 192.168.0.0 0.0.0.255, 즉 192.168.0.0/24입니다.

---

## 6. route-map deny + access-list permit

경로 맵을 반대로 deny 문으로 써 보겠습니다. 첫 번째 액세스 리스트를 그대로 씁니다.

![show access-lists R1_L0_PERMIT](../images/rmap/17-show-acl-permit.png)

![route-map TEST_3 deny 10](../images/rmap/18-test3-route-map.png)

![distribute-list route-map TEST_3 in](../images/rmap/19-test3-apply.png)

![R2 routing table with TEST_3](../images/rmap/20-test3-result.png)

또 비어 있습니다. 이유는 다음과 같습니다.

- 문은 액세스 리스트가 허용하는 것과 일치하는 deny 문 하나뿐입니다.
- 액세스 리스트는 192.168.0.0/24와 일치하므로, 이 네트워크는 일치해서 **거부** 됩니다.
- 나머지 네트워크는 액세스 리스트에 맞지 않아 다음 문으로 넘어가지만, 다른 문이 없어 경로 맵의 암묵적 거부에 걸립니다.

192.168.0.0/24는 거부하고 나머지는 허용하려면, **match 조건이 없는** 두 번째 문을 추가합니다. 빈 문은 모든 것과 일치합니다.

![route-map TEST_3 permit 20](../images/rmap/21-test3-permit-20.png)

![R2 routing table with TEST_3 fixed](../images/rmap/22-test3-result-fixed.png)

나머지 네트워크 세 개가 돌아왔습니다. 최종 설정에서 10번 문은 192.168.0.0/24를 거부하고, 20번 문은 나머지를 모두 허용합니다.

![TEST_3 configuration](../images/rmap/23-test3-config.png)

---

## 7. route-map deny + access-list deny

이 조합은 헷갈리기 쉽습니다. deny 문이 있는 액세스 리스트와, deny 문 하나만 있는 경로 맵을 씁니다.

![show access-lists R1_L0_DENY](../images/rmap/24-show-acl-deny.png)

![route-map TEST_4 deny 10](../images/rmap/25-test4-route-map.png)

![distribute-list route-map TEST_4 in](../images/rmap/26-test4-apply.png)

![R2 routing table with TEST_4](../images/rmap/27-test4-result.png)

이번에도 아무것도 없습니다. 이유는 다음과 같습니다.

- 액세스 리스트는 192.168.0.0/24를 거부하고, 암묵적 거부로 나머지도 모두 거부합니다. 그래서 10번 문에 **일치하는 것이 없습니다.**
- 일치하지 않으면 다음 문으로 넘어가는데, 다음 문이 없으므로 모든 네트워크가 경로 맵의 암묵적 거부에 걸립니다.

경로 맵의 deny와 액세스 리스트의 deny가 겹친 "이중 부정"이 일치로 바뀌지는 **않습니다.** 이것을 확인하려고 TEST_4에 빈 permit 문을 추가하면, 모든 네트워크가 통과합니다.

![R2 routing table with TEST_4 and an empty permit](../images/rmap/28-test4-with-permit.png)

> 원문에는 이 단계의 라우팅 테이블만 있고, 추가한 문 자체는 캡처되어 있지 않습니다. `route-map TEST_4 permit 20` 같은 빈 permit 문입니다.

문 종류와 일치 여부에 따른 결과를 정리하면 다음과 같습니다.

| 경로 맵 문 | match 조건 | 결과 |
| --- | --- | --- |
| permit | 일치 | 허용, 다른 문은 검사하지 않음 |
| permit | 불일치 | 다음 문으로 넘어감 |
| deny | 일치 | 거부, 다른 문은 검사하지 않음 |
| deny | 불일치 | 다음 문으로 넘어감 |

![Four permit/deny combinations from the lab](../images/rmap-cases.svg)

---

## 8. 여러 match 조건

한 문에서 조건을 여러 개 검사할 수도 있습니다. R1의 루프백 두 개에 대한 액세스 리스트를 만듭니다.

![access-lists R1_L1_PERMIT and R1_L2_PERMIT](../images/rmap/29-multiple-acls.png)

한 문에서 두 액세스 리스트를 모두 지정합니다.

![route-map MULTIPLE_MATCH](../images/rmap/30-multiple-match-route-map.png)

![distribute-list route-map MULTIPLE_MATCH in](../images/rmap/31-multiple-match-apply.png)

![R2 routing table with MULTIPLE_MATCH](../images/rmap/32-multiple-match-result.png)

액세스 리스트에 맞는 192.168.1.0/24와 192.168.2.0/24가 모두 라우팅 테이블에 나타납니다. 다음으로 넘어가기 전에 distribute-list를 지웁니다.

![Removing the distribute-list](../images/rmap/33-remove-distribute-list.png)

---

## 9. set 동작

지금까지의 경로 맵은 조건을 검사하기만 했으니, 조금 화려한 액세스 리스트에 가깝습니다. 경로 맵의 진짜 힘은 **set** 명령에 있습니다.

distribute-list에서는 `set` 을 쓸 수 없으므로, 새 루프백을 EIGRP로 재분배하는 다른 예를 쓰겠습니다. R1에 Loopback4와 이를 가리키는 액세스 리스트를 만듭니다.

![R1 Loopback4 and access-list R1_L4](../images/rmap/34-r1-loopback4.png)

이 액세스 리스트를 match 조건으로 쓰는 permit 문 하나짜리 경로 맵을 만듭니다.

![route-map SET](../images/rmap/35-set-route-map.png)

`set` 에는 옵션이 많습니다.

![set options](../images/rmap/36-set-options.png)

EIGRP로 재분배하므로 메트릭을 설정합니다. EIGRP는 복합 메트릭을 쓰므로 **대역폭, 지연, 신뢰도, 부하, MTU** 를 모두 지정합니다.

![set metric options](../images/rmap/37-set-metric-options.png)

![set metric 1500 10 255 255 1500](../images/rmap/38-set-metric.png)

이제 직접 연결된 네트워크를 경로 맵을 거쳐 EIGRP로 재분배합니다.

![redistribute connected route-map SET](../images/rmap/39-redistribute.png)

![R2 routing table: metric 1709312](../images/rmap/40-r2-metric-before.png)

R2는 172.16.1.0/24를 경로 맵에서 정한 메트릭의 외부 경로(`D EX`)로 배웁니다. 경로 맵이 이 값을 정한다는 것을 확인하려고 값을 바꿔 봅니다.

![set metric 15000 1000 100 100 1500](../images/rmap/41-set-metric-new.png)

![R2 routing table: metric 426752](../images/rmap/42-r2-metric-after.png)

메트릭이 바뀌었습니다. match 조건처럼 한 문에 set 명령도 여러 개 넣을 수 있습니다.

---

## 핵심 정리

- 경로 맵은 Cisco IOS의 **"if-then"** 도구입니다. `match` 조건을 검사하고, 필요하면 `set` 으로 값을 설정합니다.
- 문은 순서 번호가 낮은 것부터 검사합니다. 처음 일치한 문이 결정하고, 아무것도 맞지 않으면 **암묵적 거부** 가 적용됩니다.
- `match` 가 없는 문은 모든 것과 일치합니다. 나머지를 통과시키려면 끝에 빈 `permit` 문을 넣습니다.
- permit + 일치 = 허용, deny + 일치 = 거부, 불일치 = 다음 문. 경로 맵과 액세스 리스트가 모두 deny여도 일치가 **아닙니다.**
- 한 문에 match 조건과 set 명령을 여러 개 넣을 수 있습니다.
- 경로 맵은 필터링(`distribute-list route-map`), 재분배(`redistribute … route-map`, 예: `set metric`), BGP 속성, 정책 기반 라우팅, DSCP 마킹에 쓰입니다.

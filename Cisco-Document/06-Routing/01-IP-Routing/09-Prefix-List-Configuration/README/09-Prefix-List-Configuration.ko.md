# Prefix-List Configuration

[English](../09-Prefix-List-Configuration.md) | **한국어** | [日本語](09-Prefix-List-Configuration.ja.md) | [简体中文](09-Prefix-List-Configuration.zh-CN.md) | [Español](09-Prefix-List-Configuration.es.md) | [Français](09-Prefix-List-Configuration.fr.md)

이전 글 [Static Route Configuration](../../08-Static-Route-Configuration/README/08-Static-Route-Configuration.ko.md)에서는 라우터에게 네트워크를 직접 알려 줬습니다. 경로를 동적으로 배우기 시작하면 그중 일부를 **걸러 내야** 할 때가 많습니다. 액세스 리스트로도 주소는 맞출 수 있지만, "10.0.0.0 안에 있고 마스크가 /24~/28인 것"처럼 쓰기는 어렵습니다. **프리픽스 리스트(prefix-list)** 는 이것을 한 줄로 할 수 있습니다. 이번 글에서는 프리픽스 리스트를 EIGRP 경로 필터로 쓰면서 `ge`, `le` 연산자를 하나씩 살펴보겠습니다.

## 프리픽스 리스트 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 명령 형식 | `ip prefix-list <이름> [seq <번호>] permit\|deny <네트워크>/<길이> [ge <n>] [le <n>]` |
| 두 가지 검사 | ① 주소가 `<네트워크>/<길이>` 범위 안에 있는가 ② 경로의 마스크 길이가 `ge`/`le` 조건에 맞는가 |
| `ge` / `le` | 프리픽스 길이 이상 / 이하 (`/20` 이상, `/19` 이하 등) |
| `ge`/`le` 없음 | 적은 길이와 정확히 같아야 함 (`0.0.0.0/0` 은 기본 경로만 일치) |
| 전부 일치 | `permit 0.0.0.0/0 le 32` (`permit ip any any` 와 같은 역할) |
| 경로 필터로 적용 (EIGRP) | `router eigrp` 아래에서 `distribute-list prefix <이름> in` |
| 리스트의 끝 | 일치하지 않은 모든 것은 암묵적으로 **거부(deny)** |

---

## 1. 실습 토폴로지

EIGRP를 실행하는 라우터 두 대를 씁니다.

![Prefix-list lab topology](../images/pfx-topology.svg)

R2에는 루프백 인터페이스가 여러 개 있고, 이것을 EIGRP로 광고해서 R1이 걸러 낼 프리픽스를 넉넉하게 만들어 둡니다. R1은 R2와 연결된 링크만 광고합니다.

![R1 EIGRP configuration](../images/pfx/01-eigrp-r1.png)

![R2 EIGRP configuration](../images/pfx/02-eigrp-r2.png)

EIGRP가 동작하면 R1은 R2의 루프백 네트워크 네 개를 모두 배웁니다.

![R1 routing table before filtering](../images/pfx/03-route-before.png)

---

## 2. 첫 프리픽스 리스트: 네트워크 하나 거부하기

간단한 것부터 해 보겠습니다. **172.16.1.0/24** 만 걸러 내고 나머지는 모두 허용합니다.

![prefix-list FILTERTHIS](../images/pfx/04-prefix-list-filterthis.png)

- `ip prefix-list` 명령으로 리스트를 만듭니다. 액세스 리스트와 비슷해 보이지만, 와일드카드 마스크 대신 **비트 수**(`/24`)를 적습니다.
- `seq 5` 는 172.16.1.0/24를 거부합니다.
- `seq 10` 은 `0.0.0.0/0 le 32`, 즉 마스크가 /32 이하인 모든 네트워크, 다시 말해 **모든 네트워크** 를 허용합니다. 액세스 리스트의 `permit ip any any` 와 같은 역할입니다.

이제 R1의 `router eigrp 12` 아래에서 `distribute-list prefix FILTERTHIS in` 으로 들어오는 EIGRP 경로에 적용합니다.

> 원문에서 필터를 적용하는 캡처에는 `distribute-list` 명령 대신 `ip prefix-list` 두 줄이 한 번 더 나옵니다. 실제 명령은 뒤에서 `no distribute-list prefix FILTERTHIS in` 으로 지울 때(3장) 확인할 수 있습니다.

![R1 routing table with FILTERTHIS](../images/pfx/05-route-filterthis.png)

172.16.1.0/24가 사라졌고 나머지 네트워크는 그대로 있습니다.

---

## 3. `le` 연산자

프리픽스 리스트의 진짜 힘은 **`ge`(이상)** 와 **`le`(이하)** 에 있습니다. 주소 범위와 함께 경로의 **프리픽스 길이** 도 검사합니다.

![Reading a prefix-list entry: range + prefix length](../images/pfx-ge-le.svg)

`permit 10.0.0.0/8 le 19` 를 예로 들어 보겠습니다. 경로가 10.0.0.0/8 안에 있고 **그리고** 마스크가 /19 이하일 때 허용됩니다.

- 10.0.0.0/21 → 범위 안이지만 /21은 /19보다 김 → **거부**
- 10.0.0.0/17 → 범위 안이고 /17은 /19 이하 → **허용**

라우터에서 직접 해 보겠습니다. 먼저 R2에 마스크가 서로 다른 루프백을 추가합니다.

![R2 new loopbacks](../images/pfx/06-r2-new-loopbacks.png)

그리고 EIGRP로 광고합니다.

![R2 advertises 10.0.0.0](../images/pfx/07-eigrp-r2-network-10.png)

R1에서 이전 필터를 지웁니다.

![Removing FILTERTHIS](../images/pfx/08-remove-filterthis.png)

이제 R1은 172.16.0.0/16과 10.0.0.0/8 안의 네트워크를 모두 봅니다.

![R1 routing table with all networks](../images/pfx/09-route-all-networks.png)

새 프리픽스 리스트 RENETEST를 적용합니다.

![distribute-list prefix RENETEST in](../images/pfx/10-apply-renetest.png)

![R1 routing table with RENETEST](../images/pfx/11-route-renetest.png)

경로가 네 개만 남았습니다. 프리픽스 리스트를 다시 보겠습니다.

![show ip prefix-list RENETEST](../images/pfx/12-show-renetest.png)

- **172.16.0.0/16** 안의 네트워크는 모두 걸러집니다. 리스트에서 허용하지 않으므로 암묵적 거부에 걸립니다.
- **10.1.0.0/16, 10.2.0.0/17, 10.3.0.0/18, 10.4.0.0/19** 는 허용됩니다. 10.0.0.0/8 안에 있고 /19 이하입니다.
- **10.5.0.0/20** 과 **10.6.0.0/21** 은 걸러집니다. 범위 안이지만 마스크가 /19보다 깁니다.

> 원문은 "10.4.0.0/16 … /19 서브넷 마스크"라고 적었지만, 캡처의 라우팅 테이블에는 **10.4.0.0/19** 로 나옵니다. 이 글은 캡처를 따릅니다.

---

## 4. `ge` 연산자

이번에는 `permit 10.0.0.0/8 ge 20` 입니다. 10.0.0.0/8 안에 있고 **그리고** 마스크가 /20 이상이어야 합니다.

- 10.55.55.0/25 → 범위 안이고 /25는 /20 이상 → **허용**
- 10.60.0.0/19 → 범위 안이지만 /19는 /20보다 짧음 → **거부**
- 192.168.12.0/25 → 마스크는 맞지만 10.0.0.0/8 안이 아님 → **거부**

RENETEST2를 만들고, 이전 필터를 지운 뒤 새 필터를 적용합니다.

![RENETEST2 ge 20](../images/pfx/13-renetest2.png)

![R1 routing table with RENETEST2](../images/pfx/14-route-renetest2.png)

- 172.16.0.0/16은 이번에도 걸러집니다.
- 10.0.0.0/8 안에서 마스크가 /20보다 짧은 네트워크는 걸러집니다.
- /20 이상인 **10.5.0.0/20** 과 **10.6.0.0/21** 만 남습니다.

---

## 5. `ge` 와 `le` 함께 쓰기

두 연산자는 함께 쓸 수 있습니다. `permit 10.0.0.0/8 ge 16 le 18` 은 10.0.0.0/8 안에서 마스크가 **/16, /17, /18** 인 네트워크를 허용합니다.

- 10.22.0.0/18 → **허용**
- 10.55.0.0/26 → /26은 16~18 밖 → **거부**
- 10.4.4.0/14 → /14는 16~18 밖 → **거부**
- 192.168.12.0/18 → 마스크는 맞지만 10.0.0.0/8 안이 아님 → **거부**

![RENETEST3 ge 16 le 18](../images/pfx/15-renetest3.png)

![R1 routing table with RENETEST3](../images/pfx/16-route-renetest3.png)

**10.1.0.0/16, 10.2.0.0/17, 10.3.0.0/18** 만 남습니다. 세 필터를 나란히 비교하면 다음과 같습니다.

![Which routes pass each prefix-list?](../images/pfx-results.svg)

---

## 6. 예제 더 보기

한 줄만으로도 아주 유연한 조건을 만들 수 있습니다. 읽는 연습을 몇 개 더 해 보겠습니다.

![CLASSB](../images/pfx/17-classb.png)

`128.0.0.0/2 ge 17`: /2는 앞의 두 비트(`10`)만 검사하므로 **클래스 B** 범위(128~191) 전체를 뜻합니다. 마스크가 **/17 이상** 인 모든 클래스 B 서브넷을 허용합니다.

![ALL](../images/pfx/18-all.png)

`0.0.0.0/0 le 32`: 범위는 주소 전체이고 마스크는 /32까지 무엇이든 되므로 **모든 네트워크** 와 일치합니다.

![DEFAULTROUTE](../images/pfx/19-default-route.png)

`ge`, `le` 없는 `0.0.0.0/0`: 길이가 정확히 /0이어야 하므로 **기본 경로만** 일치합니다.

![CLASSA](../images/pfx/20-classa.png)

`0.0.0.0/1 le 27`: /1은 첫 비트(`0`)만 검사하므로 **클래스 A** 범위(0~127) 전체를 뜻합니다. 마스크가 **/27 이하** 인 모든 클래스 A 서브넷을 허용합니다.

가장 좋은 연습 방법은 직접 라우터에 프리픽스 리스트를 몇 개 설정해 보고, 그때마다 라우팅 테이블을 확인하는 것입니다.

---

## 핵심 정리

- 프리픽스 리스트는 두 가지를 검사합니다. **주소 범위**(`네트워크/길이`)와 경로의 **프리픽스 길이**(`ge`/`le`)입니다.
- `le n`: 마스크 /n 이하. `ge n`: 마스크 /n 이상. `ge a le b`: 마스크 /a~/b.
- `ge`/`le` 가 없으면 길이가 정확히 같아야 합니다. `0.0.0.0/0` = 기본 경로만, `0.0.0.0/0 le 32` = 전부.
- 항목은 `seq` 순서대로 검사하고, 어디에도 맞지 않으면 **암묵적 거부** 에 걸립니다. 나머지를 통과시키려면 `permit 0.0.0.0/0 le 32` 를 넣습니다.
- EIGRP 경로 필터로 쓸 때는 `distribute-list prefix <이름> in`. 리스트는 `show ip prefix-list`, 결과는 `show ip route eigrp` 로 확인합니다.

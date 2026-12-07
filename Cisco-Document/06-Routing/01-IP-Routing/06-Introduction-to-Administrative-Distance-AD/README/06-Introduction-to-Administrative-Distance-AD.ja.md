# Introduction to Administrative Distance (AD)

[한국어](../06-Introduction-to-Administrative-Distance-AD.md) | [English](06-Introduction-to-Administrative-Distance-AD.en.md) | **日本語** | [简体中文](06-Introduction-to-Administrative-Distance-AD.zh-CN.md) | [Español](06-Introduction-to-Administrative-Distance-AD.es.md) | [Français](06-Introduction-to-Administrative-Distance-AD.fr.md)

**アドミニストレーティブディスタンス(Administrative Distance、AD)** は、CCNA を学ぶ多くの人がつまずくルーティングの概念です。この記事では、アドミニストレーティブディスタンスとは何か、どう動作するのかを簡単に説明します。前回の記事 [IPv6 Static Route](../../05-IPv6-Static-Route/README/05-IPv6-Static-Route.ja.md) でフローティングスタティックルートに指定した AD の値も、このアドミニストレーティブディスタンスです。

## アドミニストレーティブディスタンス早見表

| 項目 | 内容 |
| --- | --- |
| 何か | 同じ宛先について複数の情報源(ルーティングプロトコル、スタティックルートなど)がルートを伝えてきたとき、どれを信頼するかを決める値 |
| 比較ルール | **低いほど優先されます。** AD が最も低いルートがルーティングテーブルに入ります |
| 代表的な値 | 直接接続 0、スタティックルート 1、EIGRP 90、OSPF 110、RIP 120 |
| 確認する場所 | `show ip route` の角かっこ `[AD/メトリック]` の前の数字 |

---

## 1. なぜアドミニストレーティブディスタンスが必要か

例を見てみましょう。ネットワークで **OSPF と EIGRP** の 2 つのルーティングプロトコルが同時に動作しており、どちらも R1 にルート情報を伝えています。

![Two routing protocols, one destination: which path?](../images/ad-two-protocols.svg)

- EIGRP は上の経路で IP パケットを送るように伝えます。
- OSPF は下の経路で IP パケットを送るように伝えます。

どのルーティング情報を使うべきでしょうか。両方でしょうか、OSPF でしょうか、EIGRP でしょうか。

2 つのルーティングプロトコルが **同じ宛先ネットワーク** の情報を伝えてきたら、どちらかを選ばなければなりません。左と右に同時に進むことはできないからです。このとき参照するのが **アドミニストレーティブディスタンス(AD)** です。

---

## 2. アドミニストレーティブディスタンスの一覧

代表的なアドミニストレーティブディスタンスの値は次のとおりです。

| ルートの情報源 | アドミニストレーティブディスタンス |
| --- | --- |
| Directly connected(直接接続) | 0 |
| Static route(スタティックルート) | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

**アドミニストレーティブディスタンスは低いほど優先されます。**

- **直接接続されたルート** の AD は **0** です。ルータに直接つながっていること以上に確かなルートはないので、当然です。
- **スタティックルート** の AD は **1** と非常に低い値です。管理者が手動で設定したルートだからです。そのため、スタティックルートでルーティングプロトコルの判断を「上書き」することもあります。
- **EIGRP** は **90** です。Cisco のルーティングプロトコルなので納得できます。**OSPF** は **110**、**RIP** は **120** です。

上の例では、EIGRP の AD 90 が OSPF の AD 110 より低い(優れている)ので、**EIGRP が伝えた情報** がルーティングテーブルに入ります。

---

## 3. 実際のルータで確認する

実際のルータで見てみましょう。トポロジは次のとおりです。

![Administrative distance lab topology](../images/ad-topology.svg)

R1 は R2 と R3 の両方に接続されています。R1 のルーティングテーブルは次のとおりです。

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

R1 は **2.2.2.0/24** を **RIP** で学習しました。角かっこの中は `[120/1]` です。**120 がアドミニストレーティブディスタンス**、**1 がメトリック** です。RIP のメトリックはホップ数です。

R1 には R3 への **3.3.3.0/24** のスタティックルートもあります。角かっこの中は `[1/0]` です。**1 がアドミニストレーティブディスタンス** で、スタティックルートにはメトリックがないので **0** です。

![Reading the brackets in show ip route](../images/ad-brackets.svg)

---

## まとめ

- 同じ宛先を複数の情報源が伝えてきたとき、ルータは **アドミニストレーティブディスタンス(AD)が最も低い** ルートをルーティングテーブルに入れます。
- 代表的な値:**直接接続 0、スタティックルート 1、EIGRP 90、OSPF 110、RIP 120**。
- スタティックルートは AD が 1 なので、ルーティングプロトコルが学習したルートより優先されます。そのため、ルーティングプロトコルの判断を上書きするときに使います。
- OSPF と EIGRP が同じ宛先を伝えてきた場合は、AD が低い **EIGRP(90)** のルートが選ばれます。
- `show ip route` の `[120/1]` のように、角かっこ内の前の数字が **AD**、後ろの数字が **メトリック** です。スタティックルートは `[1/0]` です。

# IP Routing Explained

[한국어](../02-IP-Routing-Explained.md) | [English](02-IP-Routing-Explained.en.md) | **日本語** | [简体中文](02-IP-Routing-Explained.zh-CN.md) | [Español](02-IP-Routing-Explained.es.md) | [Français](02-IP-Routing-Explained.fr.md)

ルータが IP パケットを実際に転送することを **IP ルーティング** と呼びます。これはスタティックルートやダイナミックルーティングプロトコルでネットワーク経路を「学習する」こととは関係がなく、ルータが IP パケットをあるインターフェイスから別のインターフェイスへ **転送するときにたどる手順** の話です。この記事では 1 つの例ですべての手順を追っていきます。ルータとルーティングの基本は [Introduction to Routers and Routing](../../01-Introduction-to-Routers-and-Routing/README/01-Introduction-to-Routers-and-Routing.ja.md) を参照してください。

## 機器ごとの処理（一覧）

| 機器 | 処理 |
| --- | --- |
| H1（送信元） | 宛先がローカルかリモートかを判断 → ARP テーブルでデフォルトゲートウェイの MAC を探す → フレームを送信 |
| R1、R2（ルータ） | FCS を確認 → 宛先 MAC を確認 → IP パケットを取り出す → ヘッダチェックサムを確認 → ルーティングテーブルを検索 → TTL を 1 減らしチェックサムを再計算 → ARP を検索 → 新しいフレームで送信 |
| H2（宛先） | FCS を確認 → 宛先 MAC と IP が自分のものか確認 → Protocol フィールドを見てトランスポート層へ渡す |

---

## 1. 実習トポロジ

次のトポロジを使います。ホストが 2 台とルータが 2 台あり、H1 が H2 に送る IP パケットを R1 と R2 がルーティングしなければなりません。

![Lab topology: H1 - R1 - R2 - H2 with IP and MAC addresses](../images/ip-routing/00-lab-topology.png)

| 機器 | インターフェイス | IP アドレス | MAC アドレス |
| --- | --- | --- | --- |
| H1 | Fa0 | 192.168.1.1 | 0030.A31C.B34A |
| R1 | Gi0/0 | 192.168.1.254 | 000D.BD08.6801 |
| R1 | Gi0/1 | 192.168.12.1 | 000D.BD08.6802 |
| R2 | Gi0/1 | 192.168.12.2 | 0001.63CE.8E02 |
| R2 | Gi0/0 | 192.168.2.254 | 0001.63CE.8E01 |
| H2 | Fa0 | 192.168.2.2 | 0003.E459.E0B6 |

> 原文 PDF の最初の図とフレームのアドレス図は教材トポロジの MAC アドレス（fa16.3e…）とインターフェイス（Gi0/1、Gi0/2）を使っていますが、説明とキャプチャはこの実習トポロジに基づいています。この資料では実習トポロジのアドレスに統一しました。

---

## 2. H1：宛先はローカルか、リモートか？

機器ごとに 1 ステップずつ見ていきます。まず H1 です。H1 は送信元 IP アドレスが自分（192.168.1.1）、宛先が H2（192.168.2.2）の IP パケットを作ります。H1 が最初に自分に問いかけるのは次の質問です。

> **宛先はローカルか、リモートか？**

H1 は自分の IP アドレス、サブネットマスク、宛先 IP アドレスを見てこの質問に答えます。

![ipconfig on H1](../images/ip-routing/01-h1-ipconfig.png)

H1 は 192.168.1.0/24 ネットワークにいるので、192.168.1.1〜254 の範囲の IP アドレスはすべてローカルです。宛先（192.168.2.2）はローカルサブネットの外にあるので、**デフォルトゲートウェイ** を使う必要があります。

次に H1 はイーサネットフレームを作って送信元 MAC アドレスを入れ、2 つ目の質問をします。**デフォルトゲートウェイの宛先 MAC アドレスを知っているか？** 答えを探すために ARP テーブルを確認します。

![arp -a on H1](../images/ip-routing/02-h1-arp.png)

H1 には 192.168.1.254 の ARP エントリがあります。なければ ARP 要求を送っていたでしょう。これで次のアドレスを持つ、IP パケットを運ぶイーサネットフレームができました。

![Frame from H1 to R1](../images/ipr-addr-h1.svg)

このフレームは R1 に向かいます。

---

## 3. R1：フレームの確認とパケットの取り出し

イーサネットフレームが R1 に届きます。R1 はホストよりやることが多いです。まずイーサネットフレームの **FCS（Frame Check Sequence）** が正しいかを確認します。

![Step 1 on the router: check the FCS](../images/ipr-frame-fcs.svg)

FCS が正しくなければ、フレームはすぐに破棄されます。イーサネットにはエラー回復がなく、エラー回復はトランスポート層の TCP など上位層のプロトコルが担当します。

FCS が正しければ、次のいずれかに当てはまるときにフレームを処理します。

- 宛先 MAC アドレスがルータのインターフェイスのアドレスである
- 宛先 MAC アドレスが、ルータのインターフェイスが接続されたサブネットのブロードキャストアドレスである
- 宛先 MAC アドレスが、ルータが受信しているマルチキャストアドレスである

この例では宛先 MAC アドレスが R1 の GigabitEthernet 0/0 インターフェイスの MAC アドレスと一致するので、フレームを処理します。イーサネットフレームから IP パケットを **取り出し（de-encapsulate）**、フレームは破棄します。

![Extract the IP packet, discard the frame](../images/ipr-frame-decap.svg)

次にルータは IP パケットを見ます。まず **ヘッダチェックサム** が正しいかを確認します。

![IP header: check the header checksum](../images/ipr-ip-checksum.svg)

ヘッダチェックサムが正しくなければ、IP パケットはすぐに破棄されます。ネットワーク層にもエラー回復はなく、これも上位層に任せます。ヘッダチェックサムが正しければ **宛先 IP アドレス** を見ます。

![IP header: look at the destination address](../images/ipr-ip-destination.svg)

---

## 4. R1：ルーティングテーブルの検索と TTL

R1 はルーティングテーブルに一致するエントリがあるかを確認します。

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

R1 は `S 192.168.2.0/24 [1/0] via 192.168.12.2` のエントリで 192.168.2.0/24 ネットワークへの行き方を知っており、ネクストホップ IP アドレスは 192.168.12.2 です。次に 192.168.12.2 への行き方を知っているか、ルーティングテーブルを **もう一度検索** します。これを **再帰ルーティング（recursive routing）** と呼びます。`C 192.168.12.0/24` のエントリがあるので、出力インターフェイスは GigabitEthernet 0/1 です。

IP パケットを転送する前に、もう 1 つやることがあります。ルーティングしているので **TTL（Time to Live）フィールドを 1 減らす** 必要があります。R1 が TTL を減らすと IP ヘッダが変わるので、**ヘッダチェックサムを計算し直す** 必要があります。

![IP header after R1: TTL decreased, new checksum](../images/ipr-ip-ttl.svg)

---

## 5. R1：ARP の検索と新しいフレーム

これが終わると、R1 は ARP テーブルに 192.168.12.2 のエントリがあるかを確認します。

```
R1#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.1.1            81   0030.A31C.B34A  ARPA   GigabitEthernet0/0
Internet  192.168.1.254           -   000D.BD08.6801  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            -   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            0   0001.63CE.8E02  ARPA   GigabitEthernet0/1
```

問題なく ARP テーブルにエントリがあります（`192.168.12.2 → 0001.63CE.8E02`）。なければ R1 は 192.168.12.2 の MAC アドレスを探すために ARP 要求を送ります。R1 は送信元に自分の GigabitEthernet 0/1 の MAC アドレス、宛先に R2 の MAC アドレスを入れた **新しいイーサネットフレーム** を作り、IP パケットをこのフレームに入れます。

![Frame from R1 to R2](../images/ipr-addr-r1.svg)

このフレームは R2 に向かいます。

---

## 6. R2：同じ手順の繰り返し

イーサネットフレームが R2 に届きます。R2 も R1 と同じく、まず次のことを行います。

- イーサネットフレームの FCS を確認します。
- IP パケットを取り出し、フレームは破棄します。
- IP ヘッダチェックサムを確認します。
- 宛先 IP アドレスを確認します。

ルーティングテーブルでは次のエントリが見つかります。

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

192.168.2.0/24 ネットワークは R2 の GigabitEthernet 0/0 に **直接接続** されています。R2 は IP パケットの TTL を 254 から 253 に減らし、IP ヘッダチェックサムを計算し直してから、192.168.2.2 への行き方を知っているか ARP テーブルを確認します。

```
R2#sh ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.2.2             0   0003.E459.E0B6  ARPA   GigabitEthernet0/0
Internet  192.168.2.254           -   0001.63CE.8E01  ARPA   GigabitEthernet0/0
Internet  192.168.12.1            4   000D.BD08.6802  ARPA   GigabitEthernet0/1
Internet  192.168.12.2            -   0001.63CE.8E02  ARPA   GigabitEthernet0/1
R2#
```

ARP エントリがあります。新しいイーサネットフレームを作って IP パケットを入れます。アドレスは次のとおりです。

![Frame from R2 to H2](../images/ipr-addr-r2.svg)

このフレームが H2 に転送されます。

---

## 7. H2：パケットの受信

H2 はイーサネットフレームを受け取り、次のことを行います。

- FCS を確認します。
- 宛先 MAC アドレスが自分の MAC アドレスであることを確認します。
- フレームから IP パケットを取り出します。
- IP パケットの宛先が自分の IP アドレスであることを確認します。

次に H2 は **Protocol フィールド** を見て、どのトランスポート層プロトコルかを判断します。その後に起きることはトランスポート層プロトコルによって異なります。

---

## まとめ

- **IP ルーティング** は経路を学習することではなく、ルータが IP パケットをあるインターフェイスから別のインターフェイスへ **転送する処理** です。
- ホストはまず宛先が **ローカルサブネット** かを確認します。ローカルなら ARP テーブルで宛先 IP の MAC アドレスを、**リモート** なら **デフォルトゲートウェイ** の MAC アドレスを探して、イーサネットフレームの宛先に入れます。
- ルータはフレームを受け取ると **FCS を確認** し（誤りなら破棄）、宛先 MAC が自分の MAC・サブネットブロードキャスト・受信中のマルチキャストかを確認してから、**IP パケットを取り出してフレームを破棄** します。
- 宛先 IP に一致するルーティングテーブルのエントリから **出力インターフェイスとネクストホップ** を求め（必要なら再帰検索）、**TTL を 1 減らしてヘッダチェックサムを再計算** します。
- 宛先 IP またはネクストホップ IP の MAC アドレスを **ARP テーブル** で探し、**新しいイーサネットフレーム** にパケットを入れて送ります。MAC アドレスはホップごとに変わり、IP アドレスは変わりません。

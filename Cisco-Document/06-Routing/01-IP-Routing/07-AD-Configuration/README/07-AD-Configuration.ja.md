# AD Configuration

[한국어](../07-AD-Configuration.md) | [English](07-AD-Configuration.en.md) | **日本語** | [简体中文](07-AD-Configuration.zh-CN.md) | [Español](07-AD-Configuration.es.md) | [Français](07-AD-Configuration.fr.md)

前回の記事 [Introduction to Administrative Distance (AD)](../../06-Introduction-to-Administrative-Distance-AD/README/06-Introduction-to-Administrative-Distance-AD.ja.md) では、アドミニストレーティブディスタンスとは何かを学びました。アドミニストレーティブディスタンスは固定された値ではなく、**変更できる値** です。この記事では `distance` コマンドで EIGRP、OSPF、RIP のアドミニストレーティブディスタンスを変更する方法を見ていきます。

## AD 設定早見表

| 変更する範囲 | コマンド(ルータ設定モード) | 結果の例 |
| --- | --- | --- |
| EIGRP の内部/外部すべて | `distance eigrp <内部> <外部>` | `distance eigrp 90 160` → 外部 EIGRP 170 → 160 |
| 特定のネイバーから学習したルート | `distance <AD> <送信元アドレス> <ワイルドカード>` | `distance 160 192.168.13.3 0.0.0.255` |
| OSPF のルートの種類ごと | `distance ospf external <AD> inter-area <AD> intra-area <AD>` | 外部 150、エリア間 80、エリア内 80 |
| 特定のプレフィックスだけ | `distance <AD> <送信元> <ワイルドカード> <ACL>` | `MY_PREFIXES` に一致する 1.1.1.0/24 → 70 |

---

## 1. アドミニストレーティブディスタンスの復習

同じプレフィックスについて 2 つ以上の情報源が情報を伝えてきたら、どの情報を使うか選ばなければなりません。たとえばネットワーク X に行くのに、OSPF は「左」、EIGRP は「右」に進めと言うかもしれません。ネットワーク X へのルートを両方ルーティングテーブルに入れることはできません。

この問題を解決するのがアドミニストレーティブディスタンスです。2 つの情報源がまったく同じネットワークを伝えてきたら、アドミニストレーティブディスタンスを見て決めます。情報源ごとのデフォルト値は次のとおりです。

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

**低いほど優先されます。** EIGRP(90)は OSPF(110)よりアドミニストレーティブディスタンスが低いので、上の例では EIGRP を使います。

覚えておくべき点が 2 つあります。

- アドミニストレーティブディスタンスは **そのルータの中だけで有効** で、ルータごとに異なる場合があります。
- アドミニストレーティブディスタンスは **変更できます。**

特に再配布(redistribution)を使うときは、アドミニストレーティブディスタンスを変更しなければならない場合があります。変更する範囲は次の 3 つに分けられます。

![Three ways to change administrative distance](../images/adcfg-scopes.svg)

---

## 2. EIGRP のアドミニストレーティブディスタンスを変更する

EIGRP の設定モードで `distance eigrp` コマンドを使うと、EIGRP のアドミニストレーティブディスタンスを全体的に変更できます。

![distance eigrp 90 160](../images/adcfg/01-eigrp-distance.png)

1 つ目の値が **内部 EIGRP**、2 つ目の値が **外部 EIGRP** です。内部 EIGRP は AD 90 のままで、外部 EIGRP はデフォルトの 170 の代わりに **160** を使うようになります。

または送信元アドレスを指定して、**特定のネイバーから学習したルート** のアドミニストレーティブディスタンスだけを変更することもできます。

![distance 160 192.168.13.3 0.0.0.255](../images/adcfg/02-eigrp-distance-source.png)

ルーティングテーブルで変更を確認できます。

![show ip route eigrp: AD 160](../images/adcfg/03-eigrp-route-160.png)

R1 のルーティングテーブルで、192.168.13.3 経由で学習したルートの AD が **160** に変わっています。

> 原文は「R1 の外部ネットワークの AD が 160 になった」と説明していますが、キャプチャの 2 つのルートは外部(`D EX`)ではなく内部 EIGRP(`D`)です。この結果は、`distance 160 192.168.13.3 0.0.0.255` コマンドでこのネイバーから学習したルート全体の AD が変わったものと考えられます。

---

## 3. OSPF のアドミニストレーティブディスタンスを変更する

ほかのルーティングプロトコルのアドミニストレーティブディスタンスも変更できます。OSPF では **外部、エリア間(inter-area)、エリア内(intra-area)** のアドミニストレーティブディスタンスを別々に変更できます。

![distance ospf external 150 inter-area 80 intra-area 80](../images/adcfg/04-ospf-distance.png)

この例では外部ディスタンス(タイプ 5、タイプ 7 の外部 LSA)を **150**、エリア間ディスタンスを **80**、エリア内ディスタンスを **80** に設定しました。これでこのルータは OSPF の情報を EIGRP(AD 90)より優先します。

---

## 4. 特定のプレフィックスだけを変更する

前の 2 つの例には、**すべてのプレフィックス** に適用されるという欠点があります。特定のプレフィックスのアドミニストレーティブディスタンスだけを変更することもできます。

![distance 70 ... MY_PREFIXES + standard ACL](../images/adcfg/05-rip-distance-acl.png)

`distance` コマンドに **MY_PREFIXES** という標準アクセスリストを組み合わせました。送信元 `0.0.0.0 255.255.255.255` はすべてのネイバーを意味し、このアクセスリストに一致するネットワーク(1.1.1.0/24)だけ AD が **70** に変わります。ルーティングテーブルを確認してみましょう。

![show ip route rip: AD 70](../images/adcfg/06-rip-route-70.png)

ネットワーク 1.1.1.0/24 のアドミニストレーティブディスタンスが **70** に変わっています。

---

## まとめ

- アドミニストレーティブディスタンスは **ルータごとに個別に適用される値** で、`distance` コマンドで変更できます。再配布を使うときに特に必要です。
- EIGRP:`distance eigrp <内部> <外部>` で内部(デフォルト 90)と外部(デフォルト 170)の値を変更します。
- `distance <AD> <送信元> <ワイルドカード>` は、その送信元(ネイバー)から学習したルートの AD だけを変更します。
- OSPF:`distance ospf external/inter-area/intra-area` でルートの種類ごとの AD を変更します。80 に下げると EIGRP(90)より優先されます。
- アクセスリストを付けると(`distance 70 0.0.0.0 255.255.255.255 MY_PREFIXES`)**特定のプレフィックスだけ** AD を変更できます。
- 結果は `show ip route` の `[AD/メトリック]` の前の数字で確認します。

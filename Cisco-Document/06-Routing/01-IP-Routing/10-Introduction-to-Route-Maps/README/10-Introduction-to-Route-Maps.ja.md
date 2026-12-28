# Introduction to Route-Maps

[English](../10-Introduction-to-Route-Maps.md) | [한국어](10-Introduction-to-Route-Maps.ko.md) | **日本語** | [简体中文](10-Introduction-to-Route-Maps.zh-CN.md) | [Español](10-Introduction-to-Route-Maps.es.md) | [Français](10-Introduction-to-Route-Maps.fr.md)

前回の記事 [Prefix-List Configuration](../../09-Prefix-List-Configuration/README/09-Prefix-List-Configuration.ja.md) では、プレフィックスリストで許可するルートを決めました。**ルートマップ(route-map)** はさらに一歩進んで、Cisco 機器上で **「if-then」プログラム** のように動作します。条件をチェックし、一致したら値を **設定(set)** することもできます。この記事では、ルートマップの処理の流れを見たあと、ラボで permit/deny の組み合わせをすべて試し、複数の条件をまとめてチェックし、最後に `set` でメトリックを変えてみます。

## ルートマップ早見表

| 項目 | 内容 |
| --- | --- |
| 何か | 順番のある `permit`/`deny` ステートメントの一覧。各ステートメントに `match` と `set` を入れられる |
| 動作の考え方 | あるステートメントの `match` 条件が真なら(IF)、その動作と `set` コマンドを適用する(THEN) |
| 処理の順番 | シーケンス番号の小さいものから。最初に一致したステートメントで決定、何も一致しなければ **暗黙の拒否** |
| `match` のないステートメント | すべてに一致 |
| match の例 | アクセスリスト、プレフィックスリスト、BGP AS パス、ローカルプリファレンス、パケット長など |
| set の例 | メトリック、ネクストホップ、BGP weight/community、再配布タグ、DSCP など |
| 使われる場面 | ルートのフィルタリング、再配布、BGP 属性、ポリシーベースルーティング、QoS マーキング |

---

## 1. ルートマップの動作

代表的な使い方をいくつか見ると、「if-then」の考え方が分かります。

- EIGRP ルートの一部だけをアドバタイズ:プレフィックスがアクセスリストに一致したら、アドバタイズする。
- BGP 属性の設定:プレフィックスが 192.168.0.0/24 に一致したら、ローカルプリファレンスを 500 にする。
- 選択的な再配布:プレフィックスが 192.168.4.0/24 に一致したら、OSPF から EIGRP に再配布する。
- ポリシーベースルーティング:パケットが 500 バイトより長ければ、ネクストホップを 192.168.1.254 に変える。

ルートマップは、ずっと高機能になったアクセスリストだと考えてください。プレフィックス以外にもさまざまな条件をチェックでき、値を変えることもできます。

アクセスリストと同じく、ルートマップも permit と deny のステートメントの一覧で、上から順にチェックされます。

![Route-map statements are checked top to bottom](../images/rmap-flow.svg)

- **一致(match)**:そのステートメントの動作を適用し、残りのステートメントはチェックしません。
- **不一致(no match)**:次のステートメントに進みます。
- どのステートメントにも一致しなければ、最後にある見えない **暗黙の拒否(implicit deny)** が適用されます。

各ステートメントには **match 条件** を 1 つ以上入れられます。match 条件のないステートメントは、すべてに一致します。

![Each statement can have match conditions](../images/rmap-match.svg)

ステートメントは **set** コマンドで何かを変えることもできます。これが「then」の部分です。match 条件が真なら(IF)、何かを設定します(THEN)。

![IF the statement matches, THEN set something](../images/rmap-set.svg)

---

## 2. ラボトポロジ

EIGRP を動かしているルータ 2 台を使います。

![Route-map lab topology](../images/rmap-topology.svg)

R1 には 4 つのループバックインターフェイスがあり、それを EIGRP でアドバタイズしています。

![R1 interfaces](../images/rmap/01-r1-interfaces.png)

R2 は 4 つのネットワークをすべて学習しています。

![R2 routing table before filtering](../images/rmap/02-r2-routes-before.png)

ルートマップは **R2** の `router eigrp 1` の下で `distribute-list route-map <名前> in` として適用します。そのため、R2 が R1 から受け入れるルートをフィルタリングします。

> 原文は、ルートマップで「R1 が R2 にアドバタイズする」ネットワークをフィルタリングすると説明していますが、`distribute-list … in` コマンドは R2 の受信方向に設定されています。R2 が R1 から受け入れるルートをフィルタリングしており、R2 のルーティングテーブルに表れる結果は同じです。

---

## 3. ルートマップの作成

ルートマップには名前が必要です。最初のルートマップは TEST_1 とします。

![route-map name and sequence](../images/rmap/03-route-map-name.png)

アクセスリストと同じく、各ステートメントは `permit` か `deny` のどちらかです。シーケンス番号 10 の `permit` を選びます。ルートマップの中で最も重要なコマンドは `match` と `set` です。

![Route-map configuration commands](../images/rmap/04-route-map-options.png)

`match` には、チェックできる条件がたくさんあります。

![match options](../images/rmap/05-match-options.png)

アクセスリストを条件に使いたいので、`match ip address` を使います。このコマンドはアクセスリストかプレフィックスリストを受け付けます。

![match ip address](../images/rmap/06-match-ip.png)

R1_L0_PERMIT というアクセスリストを指定します。

![match ip address R1_L0_PERMIT](../images/rmap/07-match-acl.png)

これでルートマップはできましたが、まだ何もしません。アクセスリストがまだなく、ルートマップをどこにも適用していないからです。

---

## 4. route-map permit + access-list permit

192.168.0.0/24 を許可するアクセスリストを作ります。

![access-list R1_L0_PERMIT](../images/rmap/08-acl-r1-l0-permit.png)

そしてルートマップを EIGRP の distribute-list として適用します。

![distribute-list route-map TEST_1 in](../images/rmap/09-distribute-list-test1.png)

EIGRP は distribute-list を適用するとネイバーと再同期(resync)するので、テストが速く進みます。

![EIGRP resync message](../images/rmap/10-eigrp-resync.png)

今の設定は次のとおりです。

![TEST_1 and R1_L0_PERMIT](../images/rmap/11-test1-config.png)

![R2 routing table with TEST_1](../images/rmap/12-test1-result.png)

192.168.0.0/24 だけが残りました。理由は次のとおりです。

- ルートマップには、アクセスリストを match 条件にした permit ステートメントが 1 つあります。
- アクセスリストは 192.168.0.0/24 だけを許可するので、このネットワークは一致して許可されます。
- ほかのネットワークはアクセスリストに一致しない(暗黙の拒否)ので、ステートメント 10 にも一致しません。
- ほかのステートメントがないので、ルートマップの暗黙の拒否にかかります。

---

## 5. route-map permit + access-list deny

今度はルートマップのステートメントは permit のまま、deny ステートメントのあるアクセスリストを使います。

![access-list R1_L0_DENY](../images/rmap/13-acl-r1-l0-deny.png)

![route-map TEST_2](../images/rmap/14-test2-route-map.png)

![distribute-list route-map TEST_2 in](../images/rmap/15-test2-apply.png)

![R2 routing table with TEST_2](../images/rmap/16-test2-result.png)

ルートが 1 つもありません。理由は次のとおりです。

- ルートマップには、アクセスリストを match 条件にした permit ステートメントが 1 つあります。
- アクセスリストは 192.168.0.0/24 を拒否し、permit ステートメントがないので、暗黙の拒否でほかもすべて拒否します。
- ステートメント 10 に一致するものがないので、すべてのネットワークがルートマップの暗黙の拒否にかかります。

192.168.0.0/24 だけをブロックして残りを許可したかったのなら、アクセスリストに `permit any` を追加する必要があります。

> 原文はここで「192.168.0.0/32 だけを拒否」と書いていますが、キャプチャのアクセスリストは 192.168.0.0 0.0.0.255、つまり 192.168.0.0/24 です。

---

## 6. route-map deny + access-list permit

ルートマップを逆に deny ステートメントにしてみます。最初のアクセスリストをそのまま使います。

![show access-lists R1_L0_PERMIT](../images/rmap/17-show-acl-permit.png)

![route-map TEST_3 deny 10](../images/rmap/18-test3-route-map.png)

![distribute-list route-map TEST_3 in](../images/rmap/19-test3-apply.png)

![R2 routing table with TEST_3](../images/rmap/20-test3-result.png)

また空です。理由は次のとおりです。

- ステートメントは、アクセスリストが許可するものに一致する deny ステートメント 1 つだけです。
- アクセスリストは 192.168.0.0/24 に一致するので、このネットワークは一致して **拒否** されます。
- ほかのネットワークはアクセスリストに一致しないので次に進みますが、ほかのステートメントがなく、ルートマップの暗黙の拒否にかかります。

192.168.0.0/24 を拒否して残りを許可するには、**match 条件のない** 2 つ目のステートメントを追加します。空のステートメントはすべてに一致します。

![route-map TEST_3 permit 20](../images/rmap/21-test3-permit-20.png)

![R2 routing table with TEST_3 fixed](../images/rmap/22-test3-result-fixed.png)

残りの 3 つのネットワークが戻ってきました。最終的な設定では、ステートメント 10 が 192.168.0.0/24 を拒否し、ステートメント 20 が残りをすべて許可します。

![TEST_3 configuration](../images/rmap/23-test3-config.png)

---

## 7. route-map deny + access-list deny

この組み合わせは混乱しやすいところです。deny ステートメントのあるアクセスリストと、deny ステートメントが 1 つだけのルートマップを使います。

![show access-lists R1_L0_DENY](../images/rmap/24-show-acl-deny.png)

![route-map TEST_4 deny 10](../images/rmap/25-test4-route-map.png)

![distribute-list route-map TEST_4 in](../images/rmap/26-test4-apply.png)

![R2 routing table with TEST_4](../images/rmap/27-test4-result.png)

今回も何もありません。理由は次のとおりです。

- アクセスリストは 192.168.0.0/24 を拒否し、暗黙の拒否でほかもすべて拒否します。そのため、ステートメント 10 に **一致するものはありません。**
- 一致しなければ次のステートメントに進みますが、次のステートメントがないので、すべてのネットワークがルートマップの暗黙の拒否にかかります。

ルートマップの deny とアクセスリストの deny が重なった「二重否定」が一致に変わることは **ありません。** それを確かめるために TEST_4 に空の permit ステートメントを追加すると、すべてのネットワークが通ります。

![R2 routing table with TEST_4 and an empty permit](../images/rmap/28-test4-with-permit.png)

> 原文にはこの手順のルーティングテーブルだけがあり、追加したステートメント自体はキャプチャされていません。`route-map TEST_4 permit 20` のような空の permit ステートメントです。

ステートメントの種類と一致するかどうかによる結果をまとめると、次のとおりです。

| ルートマップのステートメント | match 条件 | 結果 |
| --- | --- | --- |
| permit | 一致 | 許可、ほかのステートメントはチェックしない |
| permit | 不一致 | 次のステートメントに進む |
| deny | 一致 | 拒否、ほかのステートメントはチェックしない |
| deny | 不一致 | 次のステートメントに進む |

![Four permit/deny combinations from the lab](../images/rmap-cases.svg)

---

## 8. 複数の match 条件

1 つのステートメントで複数の条件をチェックすることもできます。R1 のループバック 2 つに対するアクセスリストを作ります。

![access-lists R1_L1_PERMIT and R1_L2_PERMIT](../images/rmap/29-multiple-acls.png)

1 つのステートメントで両方のアクセスリストを指定します。

![route-map MULTIPLE_MATCH](../images/rmap/30-multiple-match-route-map.png)

![distribute-list route-map MULTIPLE_MATCH in](../images/rmap/31-multiple-match-apply.png)

![R2 routing table with MULTIPLE_MATCH](../images/rmap/32-multiple-match-result.png)

アクセスリストに一致する 192.168.1.0/24 と 192.168.2.0/24 が、どちらもルーティングテーブルに表示されます。次に進む前に distribute-list を削除します。

![Removing the distribute-list](../images/rmap/33-remove-distribute-list.png)

---

## 9. set アクション

ここまでのルートマップは条件をチェックするだけだったので、少し豪華なアクセスリストにすぎません。ルートマップの本当の力は **set** コマンドにあります。

distribute-list では `set` を使えないので、新しいループバックを EIGRP に再配布する別の例を使います。R1 に Loopback4 と、それに一致するアクセスリストを作ります。

![R1 Loopback4 and access-list R1_L4](../images/rmap/34-r1-loopback4.png)

このアクセスリストを match 条件にした permit ステートメント 1 つだけのルートマップを作ります。

![route-map SET](../images/rmap/35-set-route-map.png)

`set` にはたくさんのオプションがあります。

![set options](../images/rmap/36-set-options.png)

EIGRP に再配布するので、メトリックを設定します。EIGRP は複合メトリックを使うので、**帯域幅、遅延、信頼性、負荷、MTU** をすべて指定します。

![set metric options](../images/rmap/37-set-metric-options.png)

![set metric 1500 10 255 255 1500](../images/rmap/38-set-metric.png)

これで、直接接続のネットワークをルートマップ経由で EIGRP に再配布します。

![redistribute connected route-map SET](../images/rmap/39-redistribute.png)

![R2 routing table: metric 1709312](../images/rmap/40-r2-metric-before.png)

R2 は 172.16.1.0/24 を、ルートマップで決めたメトリックの外部ルート(`D EX`)として学習します。ルートマップがこの値を決めていることを確かめるため、値を変えてみます。

![set metric 15000 1000 100 100 1500](../images/rmap/41-set-metric-new.png)

![R2 routing table: metric 426752](../images/rmap/42-r2-metric-after.png)

メトリックが変わりました。match 条件と同じく、1 つのステートメントに set コマンドを複数入れることもできます。

---

## まとめ

- ルートマップは Cisco IOS の **「if-then」** ツールです。`match` 条件をチェックし、必要なら `set` で値を設定します。
- ステートメントはシーケンス番号の小さいものからチェックされます。最初に一致したものが決め、何も一致しなければ **暗黙の拒否** が適用されます。
- `match` のないステートメントはすべてに一致します。残りを通すには、最後に空の `permit` ステートメントを入れます。
- permit + 一致 = 許可、deny + 一致 = 拒否、不一致 = 次のステートメント。ルートマップとアクセスリストの両方が deny でも一致では **ありません。**
- 1 つのステートメントに match 条件と set コマンドを複数入れられます。
- ルートマップはフィルタリング(`distribute-list route-map`)、再配布(`redistribute … route-map`、例:`set metric`)、BGP 属性、ポリシーベースルーティング、DSCP マーキングに使われます。

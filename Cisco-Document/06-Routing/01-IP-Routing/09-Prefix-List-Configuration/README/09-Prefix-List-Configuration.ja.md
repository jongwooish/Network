# Prefix-List Configuration

[English](../09-Prefix-List-Configuration.md) | [한국어](09-Prefix-List-Configuration.ko.md) | **日本語** | [简体中文](09-Prefix-List-Configuration.zh-CN.md) | [Español](09-Prefix-List-Configuration.es.md) | [Français](09-Prefix-List-Configuration.fr.md)

前回の記事 [Static Route Configuration](../../08-Static-Route-Configuration/README/08-Static-Route-Configuration.ja.md) では、ルータにネットワークを手動で教えました。ルートを動的に学習するようになると、その一部を **フィルタリング** したい場面がよくあります。アクセスリストでもアドレスは指定できますが、「10.0.0.0 の中で、マスクが /24〜/28 のもの」のように書くのは簡単ではありません。**プレフィックスリスト(prefix-list)** なら 1 行で書けます。この記事では、プレフィックスリストを EIGRP のルートフィルタとして使いながら、`ge` と `le` 演算子を順番に見ていきます。

## プレフィックスリスト早見表

| 項目 | 内容 |
| --- | --- |
| コマンド形式 | `ip prefix-list <名前> [seq <番号>] permit\|deny <ネットワーク>/<長さ> [ge <n>] [le <n>]` |
| 2 つのチェック | ① アドレスが `<ネットワーク>/<長さ>` の範囲内か ② ルートのマスク長が `ge`/`le` の条件に合うか |
| `ge` / `le` | プレフィックス長が以上 / 以下(`/20` 以上、`/19` 以下など) |
| `ge`/`le` なし | 書いた長さと完全に一致する必要がある(`0.0.0.0/0` はデフォルトルートだけに一致) |
| すべてに一致 | `permit 0.0.0.0/0 le 32`(`permit ip any any` と同じ役割) |
| ルートフィルタとして適用(EIGRP) | `router eigrp` の下で `distribute-list prefix <名前> in` |
| リストの最後 | 一致しなかったものはすべて暗黙の **拒否(deny)** |

---

## 1. ラボトポロジ

EIGRP を動かしているルータ 2 台を使います。

![Prefix-list lab topology](../images/pfx-topology.svg)

R2 にはループバックインターフェイスがいくつかあり、それを EIGRP でアドバタイズして、R1 がフィルタリングできるプレフィックスを十分に用意します。R1 は R2 とのリンクだけをアドバタイズします。

![R1 EIGRP configuration](../images/pfx/01-eigrp-r1.png)

![R2 EIGRP configuration](../images/pfx/02-eigrp-r2.png)

EIGRP が動作すると、R1 は R2 の 4 つのループバックネットワークをすべて学習します。

![R1 routing table before filtering](../images/pfx/03-route-before.png)

---

## 2. 最初のプレフィックスリスト:ネットワークを 1 つ拒否する

簡単なものから始めます。**172.16.1.0/24** だけをフィルタリングし、それ以外はすべて許可します。

![prefix-list FILTERTHIS](../images/pfx/04-prefix-list-filterthis.png)

- `ip prefix-list` コマンドでリストを作ります。アクセスリストに少し似ていますが、ワイルドカードマスクの代わりに **ビット数**(`/24`)を書きます。
- `seq 5` は 172.16.1.0/24 を拒否します。
- `seq 10` は `0.0.0.0/0 le 32`、つまりマスクが /32 以下のすべてのネットワーク、言い換えれば **すべてのネットワーク** を許可します。アクセスリストの `permit ip any any` と同じ役割です。

次に、R1 の `router eigrp 12` の下で `distribute-list prefix FILTERTHIS in` として、受信する EIGRP ルートに適用します。

> 原文では、フィルタを適用するキャプチャに `distribute-list` コマンドではなく `ip prefix-list` の 2 行がもう一度写っています。実際のコマンドは、後で `no distribute-list prefix FILTERTHIS in` で削除するとき(3 章)に確認できます。

![R1 routing table with FILTERTHIS](../images/pfx/05-route-filterthis.png)

172.16.1.0/24 が消え、ほかのネットワークはそのまま残っています。

---

## 3. `le` 演算子

プレフィックスリストの本当の力は **`ge`(以上)** と **`le`(以下)** にあります。アドレスの範囲に加えて、ルートの **プレフィックス長** もチェックします。

![Reading a prefix-list entry: range + prefix length](../images/pfx-ge-le.svg)

`permit 10.0.0.0/8 le 19` を例にします。ルートが 10.0.0.0/8 の中にあり、**かつ** マスクが /19 以下のときに許可されます。

- 10.0.0.0/21 → 範囲内だが /21 は /19 より長い → **拒否**
- 10.0.0.0/17 → 範囲内で /17 は /19 以下 → **許可**

ルータで試してみましょう。まず R2 にマスクの異なるループバックを追加します。

![R2 new loopbacks](../images/pfx/06-r2-new-loopbacks.png)

そして EIGRP でアドバタイズします。

![R2 advertises 10.0.0.0](../images/pfx/07-eigrp-r2-network-10.png)

R1 から前のフィルタを削除します。

![Removing FILTERTHIS](../images/pfx/08-remove-filterthis.png)

これで R1 には 172.16.0.0/16 と 10.0.0.0/8 の中のネットワークがすべて見えます。

![R1 routing table with all networks](../images/pfx/09-route-all-networks.png)

新しいプレフィックスリスト RENETEST を適用します。

![distribute-list prefix RENETEST in](../images/pfx/10-apply-renetest.png)

![R1 routing table with RENETEST](../images/pfx/11-route-renetest.png)

ルートが 4 つだけ残りました。プレフィックスリストをもう一度見てみます。

![show ip prefix-list RENETEST](../images/pfx/12-show-renetest.png)

- **172.16.0.0/16** の中のネットワークはすべてフィルタリングされます。リストで許可していないので、暗黙の拒否にかかります。
- **10.1.0.0/16、10.2.0.0/17、10.3.0.0/18、10.4.0.0/19** は許可されます。10.0.0.0/8 の中にあり、/19 以下です。
- **10.5.0.0/20** と **10.6.0.0/21** はフィルタリングされます。範囲内ですが、マスクが /19 より長いからです。

> 原文は「10.4.0.0/16 … /19 のサブネットマスク」と書いていますが、キャプチャのルーティングテーブルには **10.4.0.0/19** と表示されています。この記事はキャプチャに合わせています。

---

## 4. `ge` 演算子

今度は `permit 10.0.0.0/8 ge 20` です。10.0.0.0/8 の中にあり、**かつ** マスクが /20 以上である必要があります。

- 10.55.55.0/25 → 範囲内で /25 は /20 以上 → **許可**
- 10.60.0.0/19 → 範囲内だが /19 は /20 より短い → **拒否**
- 192.168.12.0/25 → マスクは合うが 10.0.0.0/8 の中ではない → **拒否**

RENETEST2 を作り、前のフィルタを削除してから新しいフィルタを適用します。

![RENETEST2 ge 20](../images/pfx/13-renetest2.png)

![R1 routing table with RENETEST2](../images/pfx/14-route-renetest2.png)

- 172.16.0.0/16 は今回もフィルタリングされます。
- 10.0.0.0/8 の中でマスクが /20 より短いネットワークはフィルタリングされます。
- /20 以上の **10.5.0.0/20** と **10.6.0.0/21** だけが残ります。

---

## 5. `ge` と `le` を組み合わせる

2 つの演算子は一緒に使えます。`permit 10.0.0.0/8 ge 16 le 18` は、10.0.0.0/8 の中でマスクが **/16、/17、/18** のネットワークを許可します。

- 10.22.0.0/18 → **許可**
- 10.55.0.0/26 → /26 は 16〜18 の外 → **拒否**
- 10.4.4.0/14 → /14 は 16〜18 の外 → **拒否**
- 192.168.12.0/18 → マスクは合うが 10.0.0.0/8 の中ではない → **拒否**

![RENETEST3 ge 16 le 18](../images/pfx/15-renetest3.png)

![R1 routing table with RENETEST3](../images/pfx/16-route-renetest3.png)

**10.1.0.0/16、10.2.0.0/17、10.3.0.0/18** だけが残ります。3 つのフィルタを並べて比べると次のとおりです。

![Which routes pass each prefix-list?](../images/pfx-results.svg)

---

## 6. その他の例

1 行だけでも、とても柔軟な条件を作れます。読み方の練習をもう少ししてみましょう。

![CLASSB](../images/pfx/17-classb.png)

`128.0.0.0/2 ge 17`:/2 は先頭の 2 ビット(`10`)だけをチェックするので、**クラス B** の範囲(128〜191)全体を表します。マスクが **/17 以上** のすべてのクラス B サブネットを許可します。

![ALL](../images/pfx/18-all.png)

`0.0.0.0/0 le 32`:範囲はアドレス全体で、マスクは /32 まで何でもよいので、**すべてのネットワーク** に一致します。

![DEFAULTROUTE](../images/pfx/19-default-route.png)

`ge`、`le` のない `0.0.0.0/0`:長さが正確に /0 でなければならないので、**デフォルトルートだけ** に一致します。

![CLASSA](../images/pfx/20-classa.png)

`0.0.0.0/1 le 27`:/1 は先頭の 1 ビット(`0`)だけをチェックするので、**クラス A** の範囲(0〜127)全体を表します。マスクが **/27 以下** のすべてのクラス A サブネットを許可します。

慣れるには、自分のルータでプレフィックスリストをいくつか設定し、そのたびにルーティングテーブルを確認するのがいちばんです。

---

## まとめ

- プレフィックスリストは 2 つをチェックします。**アドレス範囲**(`ネットワーク/長さ`)と、ルートの **プレフィックス長**(`ge`/`le`)です。
- `le n`:マスク /n 以下。`ge n`:マスク /n 以上。`ge a le b`:マスク /a〜/b。
- `ge`/`le` がなければ長さは完全に一致する必要があります。`0.0.0.0/0` = デフォルトルートだけ、`0.0.0.0/0 le 32` = すべて。
- エントリは `seq` の順にチェックされ、どれにも一致しなければ **暗黙の拒否** にかかります。残りを通すには `permit 0.0.0.0/0 le 32` を入れます。
- EIGRP のルートフィルタとして使うときは `distribute-list prefix <名前> in`。リストは `show ip prefix-list`、結果は `show ip route eigrp` で確認します。

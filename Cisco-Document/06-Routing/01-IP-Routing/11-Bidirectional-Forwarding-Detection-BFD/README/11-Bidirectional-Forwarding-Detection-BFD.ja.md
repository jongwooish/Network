# Bidirectional Forwarding Detection (BFD)

[English](../11-Bidirectional-Forwarding-Detection-BFD.md) | [한국어](11-Bidirectional-Forwarding-Detection-BFD.ko.md) | **日本語** | [简体中文](11-Bidirectional-Forwarding-Detection-BFD.zh-CN.md) | [Español](11-Bidirectional-Forwarding-Detection-BFD.es.md) | [Français](11-Bidirectional-Forwarding-Detection-BFD.fr.md)

前回の記事 [Introduction to Route-Maps](../../10-Introduction-to-Route-Maps/README/10-Introduction-to-Route-Maps.ja.md) では、どのルートを受け入れ、どう変えるかを決めました。IP Routing の最後の記事となる今回は、経路が切れたことにルータが **どれだけ速く** 気づくかを扱います。ルーティングプロトコルにはそれぞれネイバーのダウンを検出する仕組みがありますが(OSPF は hello と dead interval、EIGRP は hello と hold time)、どれも 1 秒未満の切り替えを想定して作られてはいません。**BFD(Bidirectional Forwarding Detection)** は、リンク障害をミリ秒単位で検出してほかのプロトコルに知らせることだけを担う軽量なプロトコルです。この記事では、ラボで BFD がない場合とある場合の OSPF を比べます。

## BFD 早見表

| 項目 | 内容 |
| --- | --- |
| 何か | ルーティングプロトコルから独立した、高速なリンク障害検出の仕組み |
| 速い理由 | パケットをインターフェイスモジュールやラインカードで処理でき、コントロールプレーンの負荷が小さい |
| 利用するプロトコル | OSPF、EIGRP、BGP、HSRP、MPLS LDP などが、自前の障害検出の代わりに BFD を使う |
| モード | 非同期(Cisco が使用)、デマンド(Cisco は非対応)、そしてエコー機能 |
| インターフェイスのコマンド | `bfd interval <ms> min_rx <ms> multiplier <n>` |
| OSPF で使う | `router ospf` の下で `bfd all-interfaces` |
| 確認 | `show bfd neighbors [details]` |
| ラボの結果 | OSPF だけではネイバーが切れるまで約 28 秒、OSPF + BFD は 1 秒未満 |

---

## 1. なぜ BFD が必要か

VoIP のようなリアルタイムトラフィックには、速い収束が必要です。OSPF や EIGRP はネイバーを失えばすぐに別の経路に切り替えられますが、ネイバーがいなくなったことに **気づくまで** に時間がかかります。タイマーを短くすることはできます(たとえば OSPF の dead interval を 1 秒に)。しかし hello はコントロールプレーンで処理されるので、タイマーを極端に短くすると負荷が増え、それでも切り替えには 1 秒ほどかかります。

BFD はルーティングプロトコルとは別に、独立して動作します。BFD が起動すると、ほかのプロトコルが BFD に **登録** し、自分の hello の代わりに BFD を頼りに障害を判断できます。

![BFD runs next to OSPF and watches the link](../images/bfd-concept.svg)

R1 と R2 は BFD コントロールパケットをやり取りし、OSPF はこれまでどおり自分のパケットを送ります。リンクが切れると、次のようになります。

![When BFD control packets stop, BFD tells OSPF](../images/bfd-failure.svg)

BFD はコントロールパケットが届かなくなるとリンクが切れたと判断し、OSPF に知らせます。すると OSPF はすぐにネイバー関係を切ります。

---

## 2. 動作モード

![BFD operating modes](../images/bfd-modes.svg)

- **非同期モード(Asynchronous)**:hello と hold time のように動作します。BFD はコントロールパケットを送り続け、いくつか受け取れなければセッションが切れます。
- **デマンドモード(Demand)**:ネイバーを見つけたあとはコントロールパケットを送り続けず、必要なときだけ確認(ポーリング)します。到達性はインターフェイスのカウンタなど、別の方法で確認する必要があります。Cisco はデマンドモードに対応していません。
- **エコー機能(Echo)**:どちらのモードとも組み合わせて使えます。送ったエコーパケットを、ネイバーは処理せずにそのまま返します。返ってこなければ、送信側がセッションを切ります。

---

## 3. BFD なしの OSPF

まず、OSPF だけでどれくらいかかるかを見てみます。2 台のルータがスイッチ経由で接続されています。

![Lab topology](../images/bfd/01-lab-topology.png)

設定は普通の OSPF です。

![R1 OSPF configuration](../images/bfd/02-ospf-r1.png)

![R2 OSPF configuration](../images/bfd/03-ospf-r2.png)

ここで R1 とスイッチの間のリンクを切ります。

![Simulating a link failure](../images/bfd-link-failure.svg)

> 原文の図ではポート名が `Fa0/0`、`Fa0/1`、`Fa0/2` になっていますが、ラボのトポロジとキャプチャは `Gi0/0`、`Gi0/1`、`Gi0/2` を使っています。この記事の図はラボに合わせています。

障害は R1 とスイッチの間で起きたので、ルータ自身のインターフェイスは up のままです。そのため、hello が届かなくなって初めて気づきます。

![R1: dead timer expired](../images/bfd/04-r1-dead-timer.png)

![R2: dead timer expired](../images/bfd/05-r2-dead-timer.png)

dead interval が切れると、各ルータがネイバーを down と判断します(`Dead timer expired`)。ラボでは約 **28 秒** かかりました。OSPF のタイマーを短くしても、1 秒ほどはかかります。

---

## 4. BFD を使う OSPF

では、同じルータで BFD を有効にします。

![Lab topology with BFD](../images/bfd/06-lab-topology-bfd.png)

> 原文の 2 つ目のトポロジのキャプチャではスイッチ名が `SW2` になっていますが、前と同じスイッチで、後のキャプチャでは `SW1` と表示されています。

インターフェイスの `bfd` コマンドには、いくつかオプションがあります。

![bfd options](../images/bfd/07-bfd-options.png)

`echo` はエコー機能のオン/オフで、デフォルトで有効なのでそのままにします。`interval` は BFD パケットを **送る** 間隔で、hello タイマーに似ています。

![bfd interval](../images/bfd/08-bfd-interval.png)

次の値 `min_rx` は、ネイバーから BFD パケットを **受け取ると期待する** 間隔です。

![bfd interval 50 min_rx](../images/bfd/09-bfd-min-rx.png)

最後の値 `multiplier` は、セッションが切れるまでに取りこぼしてよいパケット数で、dead interval に似ています。

![bfd interval 50 min_rx 50 multiplier](../images/bfd/10-bfd-multiplier.png)

どちらの値も最小の間隔(50 ms)にして、multiplier は 3 にします。

![bfd interval 50 min_rx 50 multiplier 3](../images/bfd-timers.svg)

![R1 BFD configuration](../images/bfd/11-bfd-r1.png)

R2 にも同じ値を入れます。

![R2 BFD configuration](../images/bfd/12-bfd-r2.png)

BFD は動いていますが、OSPF はまだ BFD を使っていません。`bfd all-interfaces` を入れると、OSPF がすべての OSPF インターフェイスで BFD に登録されます。

![R1 OSPF bfd all-interfaces](../images/bfd/13-ospf-bfd-r1.png)

![R2 OSPF bfd all-interfaces](../images/bfd/14-ospf-bfd-r2.png)

これで OSPF は、BFD が障害を知らせるとすぐにネイバー関係を切ります。

---

## 5. 確認

`show bfd neighbors` で概要を確認します。

![show bfd neighbors](../images/bfd/15-show-bfd-neighbors.png)

ネイバー 192.168.12.2 を Gi0/0 で見つけていて、セッションは **Up** です。詳しく見てみます。

![show bfd neighbors details](../images/bfd/16-show-bfd-details.png)

- `Session state is UP and using echo function with 50 ms interval`:高速な検出はエコーパケットが担っています。
- `Registered protocols: OSPF`:OSPF がこのセッションを使っています。
- Rx/Tx のカウンタは、BFD パケットをいくつ受信・送信したかを表します。
- `MinTxInt` と `MinRxInt` は 1000000 µs(1 秒)です。エコー機能が有効なときはエコーパケットが 50 ms ごとに経路を確認するので、Cisco はコントロールパケットの間隔を遅くします。

---

## 6. リンク障害のテスト

スイッチの R1 側のポートをもう一度シャットダウンします。

![SW1 shutdown Gi0/1](../images/bfd/17-sw1-shutdown.png)

ほとんどすぐに、両方のルータに次のメッセージが出ます。

![R1: BFD session down](../images/bfd/18-r1-bfd-down.png)

![R2: BFD session down](../images/bfd/19-r2-bfd-down.png)

BFD セッションが `ECHO FAILURE` で切れ、OSPF は **`Neighbor Down: BFD node down`** でネイバーを切ります。すべて 1 秒以内に起きています。

![How long until the neighbor goes down?](../images/bfd-timeline.svg)

---

## まとめ

- BFD はリンク障害だけをミリ秒単位で検出し、登録されたプロトコルに知らせる軽量なプロトコルです。
- ルーティングプロトコルとは独立して動作し、OSPF、EIGRP、BGP、HSRP、MPLS LDP などが自分の hello の代わりに BFD を使えます。
- モード:**非同期**(コントロールパケットを送り続ける、Cisco が使用)、**デマンド**(Cisco は非対応)、そして **エコー** 機能(折り返されるパケット、デフォルトで有効)。
- インターフェイス:`bfd interval 50 min_rx 50 multiplier 3` → ホールドダウンは約 150 ms。両側に同じ値を入れます。
- OSPF:`router ospf` の下で `bfd all-interfaces`。`show bfd neighbors [details]` で確認します(`Registered protocols: OSPF`)。
- ラボでは OSPF だけだとネイバーが切れるまで約 28 秒かかり、BFD を使うと 1 秒以内に切れました(`BFD node down`)。

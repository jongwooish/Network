# Static Route Configuration

[English](../08-Static-Route-Configuration.md) | [한국어](08-Static-Route-Configuration.ko.md) | **日本語** | [简体中文](08-Static-Route-Configuration.zh-CN.md) | [Español](08-Static-Route-Configuration.es.md) | [Français](08-Static-Route-Configuration.fr.md)

前回の記事 [AD Configuration](../../07-AD-Configuration/README/07-AD-Configuration.ja.md) では、ルートの情報源ごとに付くアドミニストレーティブディスタンスを変更しました。今回は最も基本となる **スタティックルート** を一から設定してみます。ルータが知らないネットワークへの行き方を教え、すべての宛先をまとめて引き受ける **デフォルトルート** も作ってみます。

## スタティックルート早見表

| 項目 | 内容 |
| --- | --- |
| コマンド形式 | `ip route <宛先ネットワーク> <サブネットマスク> <ネクストホップ IP>` |
| 例 | `ip route 2.2.2.0 255.255.255.0 192.168.12.2` |
| デフォルトルート | `ip route 0.0.0.0 0.0.0.0 <ネクストホップ IP>`、すべてのネットワークに一致 |
| ルーティングテーブルの表示 | `S 2.2.2.0 [1/0] via 192.168.12.2`(AD 1、メトリック 0) |
| ルート選択のルール | 複数のエントリが一致したら **最も具体的な(プレフィックスが長い)エントリ** を使う |
| 欠点 | ルータが増えると設定するルートが多くなり、リンク障害時に自動で迂回できない |

---

## 1. ラボトポロジ

本社(HQ)と支社(Branch)の 2 拠点があるネットワークです。

![Static route lab: HQ and Branch](../images/srt-topology.svg)

HQ と Branch は 192.168.12.0/24 のリンクで接続されており、Branch の先には **2.2.2.0/24** ネットワークがあります。目標は HQ から 2.2.2.0/24 に到達することです。

> 原文のトポロジ図では Branch の 2.2.2.0/24 側インターフェイスが `Fa1/0` になっていますが、キャプチャの設定とルーティングテーブルは `FastEthernet0/1` を使っています。この記事の図はキャプチャに合わせています。

---

## 2. インターフェイスの設定

まず HQ で特権モードに入り、設定モードに入ります。

```
HQ#en
HQ#conf t
```

インターフェイスに IP アドレスを設定します。インターフェイスを有効にする `no shutdown` も忘れないでください。

```
HQ(config)#int f0/0
HQ(config-if)#ip add 192.168.12.1 255.255.255.0
HQ(config-if)#no shut
```

Branch も同じ方法で 192.168.12.0/24 側のインターフェイスを設定します。

```
BRANCH>en
BRANCH#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BRANCH(config)#int f0/0
BRANCH(config-if)#ip add 192.168.12.2 255.255.255.0
BRANCH(config-if)#no shut
```

Branch の 2.2.2.0/24 側のインターフェイスも設定します。

```
BRANCH(config-if)#int f0/1
BRANCH(config-if)#ip add 2.2.2.2 255.255.255.0
BRANCH(config-if)#no shut
```

---

## 3. ルーティングテーブルの確認

`show ip route` コマンドで 2 台のルータのルーティングテーブルを見ます。ルータはこの表を見て IP パケットをどこへ送るかを決めます。デフォルトでは、ルータは **直接接続されたネットワークだけ** を知っています。インターフェイスに IP アドレスとサブネットマスクを設定したので、そのインターフェイスが属するネットワークアドレスも分かります。

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

```
BRANCH#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       2.2.2.0/24 is directly connected, FastEthernet0/1
L       2.2.2.2/32 is directly connected, FastEthernet0/1
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, FastEthernet0/0
```

- HQ は 192.168.12.0/24 だけを知っています。
- Branch は 192.168.12.0/24 と 2.2.2.0/24 を知っています。

HQ のルーティングテーブルには 2.2.2.0/24 のエントリがないので、HQ はこのネットワークへの行き方を知りません。ping を送ってみましょう。

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

ping は失敗します。HQ はルーティングテーブルに 2.2.2.0/24 を見つけられなかったので、パケットを **破棄します。**

---

## 4. スタティックルートの設定

スタティックルートで HQ に 2.2.2.0/24 への行き方を教えます。`ip route` コマンドを使います。

```
HQ(config)#ip route 2.2.2.0 255.255.255.0 192.168.12.2
HQ(config)#
```

- `2.2.2.0` は到達したい宛先ネットワークです。
- `255.255.255.0` はそのネットワークのサブネットマスクです。
- `192.168.12.2` はネクストホップ、つまり Branch ルータの IP アドレスです。

「2.2.2.0/24 宛てのトラフィックは 192.168.12.2(Branch)に送れ」という意味です。ルーティングテーブルをもう一度見てみましょう。

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     2.0.0.0/24 is subnetted, 1 subnets
S       2.2.2.0/24 [1/0] via 192.168.12.2
```

2.2.2.0/24 のエントリが表示されました。先頭の `S` はスタティックルートを表し、`[1/0]` はアドミニストレーティブディスタンス 1、メトリック 0 です。もう一度 ping してみましょう。

```
HQ#ping 2.2.2.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2.2.2.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/1 ms
```

今度は成功します。まとめると、IP パケットがルータに届くと、ルータはルーティングテーブルで宛先ネットワークを探します。見つかればその方向に転送し、見つからなければパケットを破棄します。

---

## 5. デフォルトルート

スタティックルートが役立つ場面がもう 1 つあります。今度は HQ が ISP(インターネットサービスプロバイダ)に接続されています。

![Default route: everything unknown goes to the ISP](../images/srt-default-route.svg)

インターネットには膨大な数のネットワークがあります。そのすべてをルーティングテーブルに入れる必要があるでしょうか。その必要はありません。**デフォルトルート** が 1 つあれば十分です。

> 原文の図では HQ の ISP 側インターフェイスが `Fa1/0` になっていますが、本文とキャプチャは `FastEthernet0/1` を使っています。この記事の図はキャプチャに合わせています。

まず HQ の FastEthernet 0/1 に IP アドレスを設定します。

```
HQ(config)#int f0/1
HQ(config-if)#ip add 1.2.3.2 255.255.255.0
HQ(config-if)#no shut
```

接続は常に確認する習慣をつけるとよいでしょう。ISP ルータに ping を送ってみます。

```
HQ#ping 1.2.3.1

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.2.3.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

ISP に届きます。今の HQ は直接接続された 1.2.3.0/24 だけを知っています。

```
HQ#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     1.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       1.2.3.0/24 is directly connected, FastEthernet0/1
```

インターネットに行けるように、デフォルトルートを設定します。

```
HQ(config)#ip route 0.0.0.0 0.0.0.0 1.2.3.1
```

- 1 つ目の `0.0.0.0` はネットワークアドレスで、ここでは **すべてのネットワーク** を意味します。
- 2 つ目の `0.0.0.0` はサブネットマスクで、すべて 0 なので **すべてのサブネットマスク** を意味します。
- `1.2.3.1` はネクストホップ、つまり ISP ルータの IP アドレスです。

このルートはすべてのネットワークに一致するので **デフォルトルート** と呼ばれます。ルータがパケットの送り先を知らないときは ISP 側に渡し、その先の配送は ISP が受け持ちます。

---

## 6. 最も具体的なルートが優先される

ルータはルーティングテーブルで **常に最も具体的に一致するエントリ** を使います。次のルータを例に考えてみましょう。

```
HQ#sh ip route static
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
S       192.168.1.0/24 [1/0] via 10.2.2.2
S       192.168.1.128/25 [1/0] via 10.3.3.2
```

宛先が **192.168.1.140** のパケットが届いたら、10.2.2.2 と 10.3.3.2 のどちらに送るでしょうか。

![The most specific route wins](../images/srt-longest-match.svg)

どちらのエントリも 192.168.1.140 を含みますが、**192.168.1.128/25** のほうが具体的です(プレフィックスが長い)。そのため、パケットは **10.3.3.2** に送られます。

---

## 7. スタティックルートの欠点

スタティックルートにも欠点があります。ルータとネットワークが多い次の例を見てみましょう。

![Static routes do not scale](../images/srt-many-routers.svg)

すべてのルータが互いに到達できるようにするには、スタティックルートを非常に多く設定しなければなりません。しかも **バックアップがありません。** リンクが 1 本切れたら、管理者が手動でスタティックルートを直して別の方向に送る必要があります。このようなネットワークには **ダイナミックルーティング** のほうが適しています。

---

## まとめ

- ルータはデフォルトで **直接接続されたネットワークだけ** を知っており、ルーティングテーブルにない宛先へのパケットは破棄します。
- スタティックルート:`ip route <ネットワーク> <マスク> <ネクストホップ>`。ルーティングテーブルには `S ... [1/0] via <ネクストホップ>` と表示されます。
- デフォルトルート:`ip route 0.0.0.0 0.0.0.0 <ネクストホップ>`。すべてのネットワークに一致するので、知らない宛先をすべて ISP のような 1 か所に送るときに使います。
- 複数のエントリが一致したら **最も具体的な(プレフィックスが長い)エントリ** が選ばれます。例:192.168.1.140 → /24 より /25 が優先。
- ルータが多いネットワークでは設定するルートが多く、障害時に自動で迂回できないので **ダイナミックルーティング** が適しています。

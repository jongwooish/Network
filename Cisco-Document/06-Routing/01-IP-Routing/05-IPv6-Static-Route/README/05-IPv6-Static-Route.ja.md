# IPv6 Static Route

[한국어](../05-IPv6-Static-Route.md) | [English](05-IPv6-Static-Route.en.md) | **日本語** | [简体中文](05-IPv6-Static-Route.zh-CN.md) | [Español](05-IPv6-Static-Route.es.md) | [Français](05-IPv6-Static-Route.fr.md)

IPv4 のスタティックルートを設定できれば、**IPv6 スタティックルート** も難しくありません。コマンドと構文はほぼ同じで、違いはわずかです。この記事では IPv6 スタティックルートのすべての種類を実際に設定してみます。特定のトラフィックだけを別のネクストホップに送る方法は、前回の記事 [Policy Based Routing (PBR)](../../04-Policy-Based-Routing-PBR/README/04-Policy-Based-Routing-PBR.ja.md) を参照してください。

## IPv6 スタティックルート早見表

| ルートの種類 | 宛先の例 | コマンド形式 |
| --- | --- | --- |
| プレフィックスへのスタティックルート | `2001:DB8:2:2::/64` | `ipv6 route 2001:db8:2:2::/64 <ネクストホップ>` |
| スタティックデフォルトルート | `::/0` | `ipv6 route ::/0 <ネクストホップ>` |
| スタティックホストルート | `2001:DB8:2:2::2/128` | `ipv6 route 2001:db8:2:2::2/128 <ネクストホップ>` |
| フローティングスタティックルート | `2001:DB8:23:23::/64` | `ipv6 route <プレフィックス> <ネクストホップ> <AD>` |

| `<ネクストホップ>` の種類 | 例 | 条件 |
| --- | --- | --- |
| 出力インターフェイス | `s0/0/0` | ポイントツーポイントインターフェイスでのみ動作 |
| グローバルユニキャストアドレス | `2001:db8:12:12::2` | ルーティングテーブルから出力インターフェイスを探す |
| リンクローカルアドレス | `s0/0/0 FE80::2E0:B0FF:FE0B:8801` | 出力インターフェイスを必ず一緒に指定 |

---

## 1. ラボトポロジ

次のトポロジを使います。

![IPv6 static route lab topology](../images/ipv6-topology.svg)

R1 と R2 はシリアルリンクで接続されています。R2 には IPv6 アドレス **2001:DB8:2:2::2/64** を持つループバックインターフェイスがあります。R1 からこのアドレスに到達できるか確認してみましょう。

ネクストホップは次の 3 つの方法で指定できます。この 3 つは、以降のすべてのルートの種類で同じように使えます。

![Three ways to point an IPv6 static route at R2](../images/ipv6-next-hop-types.svg)

---

## 2. プレフィックスへのスタティックルート

最も簡単な例から始めます。到達したいプレフィックス **2001:DB8:2:2::/64** へのスタティックルートを作ります。

### 2-1. 出力インターフェイス

IPv4 と同じく、インターフェイスをネクストホップとして使えます。ただし **ポイントツーポイントインターフェイス** でのみ動作します。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0
```

ルーティングテーブルは次のとおりです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: C - Connected, L - Local, S - Static, R - RIP, B - BGP
       U - Per-user Static route, M - MIPv6
       I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect
       O - OSPF intra, OI - OSPF inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2
       D - EIGRP, EX - EIGRP external
S   2001:DB8:2:2::/64 [1/0]
     via Serial0/0/0, directly connected
```

動作するか確認してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 6/7/8 ms
```

ping は成功しました。

FastEthernet インターフェイスで同じ設定をすると、ルータはコマンドを受け付けますが ping は失敗します。**マルチアクセスインターフェイスではこの方法は使えません。**

### 2-2. グローバルユニキャストのネクストホップ

出力インターフェイスの代わりに、**グローバルユニキャストアドレス** をネクストホップとして指定することもできます。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2
R1(config)#
```

ルーティングテーブルは次のとおりです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via 2001:DB8:12:12::2
```

動作するか確認してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

まったく問題ありません。

グローバルユニキャストアドレスの代わりに **ユニークローカルアドレス** も使えます。IPv4 のプライベートアドレスに相当するアドレスです。

### 2-3. リンクローカルのネクストホップ

IPv4 と IPv6 の違いのひとつは、IPv6 が **インターフェイスごとにリンクローカルアドレスを生成する** ことです。RIPng、EIGRP、OSPFv3 などのルーティングプロトコルも、このリンクローカルアドレスをネクストホップアドレスとして使います。R2 のリンクローカルアドレスを確認してみましょう。

```
R2#sh ipv6 int serial 0/0/0
Serial0/0/0 is up, line protocol is up
  IPv6 is enabled, link-local address is FE80::2E0:B0FF:FE0B:8801
```

これをネクストホップとして使ってみます。グローバルユニキャストアドレスをネクストホップにすると、ルータはルーティングテーブルを見てどの出力インターフェイスを使うか判断できます。しかしリンクローカルアドレスではどのインターフェイスを使えばよいか分からないため、**出力インターフェイスとリンクローカルアドレスを両方** 指定する必要があります。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

ルーティングテーブルは次のとおりです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

念のため ping してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

問題ありません。

---

## 3. スタティックデフォルトルート

IPv4 と同じく **スタティックデフォルトルート** も作れます。デフォルトルートはアドレスがすべて 0(`::`)で、プレフィックス長が `/0` です。IPv4 の `0.0.0.0/0` に相当します。出力インターフェイス、グローバルユニキャスト、リンクローカルアドレスの 3 つをすべて試してみましょう。

### 3-1. 出力インターフェイス

まずは出力インターフェイスです。

```
R1(config)#ipv6 route ::/0 s0/0/0
R1(config)#
```

ルーティングテーブルです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via Serial0/0/0, directly connected
```

ping してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 3-2. グローバルユニキャストのネクストホップ

今度は出力インターフェイスの代わりにグローバルユニキャストのネクストホップアドレスを使ってみます。

```
R1(config)#ipv6 route ::/0 2001:db8:12:12::2
R1(config)#
```

ルーティングテーブルです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via 2001:DB8:12:12::2
```

ping してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

次の方法に進みます。

### 3-3. リンクローカルのネクストホップ

グローバルユニキャストのネクストホップアドレスをリンクローカルアドレスに置き換えてみます。

```
R1(config)#ipv6 route ::/0 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

ルーティングテーブルです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   ::/0 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

ping してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

ping は成功しました。

---

## 4. スタティックホストルート

IPv6 アドレス 1 つだけへのスタティックルートも作れます。これを **スタティックホストルート** と呼びます。前の例と同じですが、今回は **2001:DB8:2:2::2/128** のエントリを作ります。IPv4 で `/32` のサブネットマスクを使うのと似ています。

### 4-1. 出力インターフェイス

まずは出力インターフェイスです。

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0
R1(config)#
```

ルーティングテーブルです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via Serial0/0/0, directly connected
```

ping してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-2. グローバルユニキャストのネクストホップ

グローバルユニキャストアドレスをネクストホップとして使ってみます。

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 2001:db8:12:12::2
R1(config)#
```

ルーティングテーブルです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via 2001:DB8:12:12::2
```

ping してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

### 4-3. リンクローカルのネクストホップ

最後に、リンクローカルアドレスをネクストホップとして使ってみます。

```
R1(config)#ipv6 route 2001:db8:2:2::2/128 s0/0/0 FE80::2E0:B0FF:FE0B:8801
R1(config)#
```

R1 のルーティングテーブルです。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
S   2001:DB8:2:2::2/128 [1/0]
     via FE80::2E0:B0FF:FE0B:8801, Serial0/0/0
```

もう一度 ping してみましょう。

```
R1#ping 2001:db8:2:2::2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:db8:2:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 5/9/15 ms

R1#
```

---

## 5. フローティングスタティックルート

**フローティングスタティックルート** も設定できます。テストするにはルータをもう 1 台追加する必要があります。

![IPv6 floating static route: R3 primary, R2 backup](../images/ipv6-floating.svg)

トポロジに R3 を追加し、R2 と R3 の両方に同じループバックアドレス(2001:DB8:23:23::23)を設定しました。通常は **R3 をメインの経路** として使い、そのリンクがダウンしたら **R2** を使うようにします。

> 原文はループバックアドレスを `2001:DB8:23:23::23/128` と説明していますが、キャプチャのスタティックルートとルーティングテーブルは `2001:DB8:23:23::/64` プレフィックスを使っています。この記事はキャプチャに合わせています。

R3 をメインの経路にするスタティックルートは次のとおりです。

```
R1(config)#ipv6 route 2001:db8:23:23::/64 2001:db8:13:13::3
R1(config)#
```

### 5-1. 出力インターフェイス

まずは出力インターフェイスを使ってみます。スタティックルートは次のとおりです。

```
R1(config)#ipv6 route 2001:db8:23:23::/64 s0/0/0 2
R1(config)#
```

コマンドの最後に **アドミニストレーティブディスタンス(AD)2** を指定している点に注目してください。両方のインターフェイスが動作しているときは、R1 はすべてのトラフィックを R3 に送ります。

```
R1#sh ipv6 route
IPv6 Routing Table - 6 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
C   2001:DB8:13:13::/64 [0/0]
     via FastEthernet0/0, directly connected
L   2001:DB8:13:13::1/128 [0/0]
     via FastEthernet0/0, receive
S   2001:DB8:23:23::/64 [1/0]
     via 2001:DB8:13:13::3
```

デフォルトのアドミニストレーティブディスタンスが **1** であることが分かります。フローティングスタティックルートをテストするため、FastEthernet 0/0 インターフェイスを shut します。

```
R1(config)#int f0/0
R1(config-if)#shut
```

もう一度ルーティングテーブルを見てみましょう。

```
R1#sh ipv6 route
IPv6 Routing Table - 4 entries
Codes: ... (omitted)
C   2001:DB8:12:12::/64 [0/0]
     via Serial0/0/0, directly connected
L   2001:DB8:12:12::1/128 [0/0]
     via Serial0/0/0, receive
S   2001:DB8:23:23::/64 [2/0]
     via Serial0/0/0, directly connected
```

**R2 へのエントリがインストール** されました。ルーティングテーブルにはアドミニストレーティブディスタンスの値 **2** も表示されています。

### 5-2. グローバルユニキャストのネクストホップ

出力インターフェイスの代わりに、グローバルユニキャストアドレスをネクストホップとして使うこともできます。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 2001:db8:12:12::2 2
```

するとルーティングテーブルは次のようになります。

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via 2001:DB8:12:12::2
```

### 5-3. リンクローカルのネクストホップ

リンクローカルアドレスをネクストホップとして使うこともできます。

```
R1(config)#ipv6 route 2001:db8:2:2::/64 s0/0/0 FE80::2E0:F7FF:FE41:3E01 2
R1(config)#
```

ルーティングテーブルです。

```
R1#sh ipv6 route
IPv6 Routing Table - 7 entries
Codes: ... (omitted)
S   2001:DB8:2:2::/64 [2/0]
     via FE80::2E0:F7FF:FE41:3E01, Serial0/0/0
```

> 原文では 5-2 と 5-3 のキャプチャの宛先が `2001:DB8:23:23::/64` ではなく `2001:DB8:2:2::/64` で、リンクローカルアドレスも 2 章で確認した `FE80::2E0:B0FF:FE0B:8801` ではなく `FE80::2E0:F7FF:FE41:3E01` です。コマンド形式(ネクストホップの後に AD 2)は同じなので、キャプチャをそのまま載せています。

---

## まとめ

- IPv6 スタティックルートは `ipv6 route <プレフィックス>/<長さ> <ネクストホップ> [AD]` の形式で、IPv4 の `ip route` とほぼ同じです。
- ルートの種類:**プレフィックスルート**(`/64`)、**デフォルトルート**(`::/0`、IPv4 の `0.0.0.0/0`)、**ホストルート**(`/128`、IPv4 の `/32`)、**フローティングルート**(最後に AD を指定)。
- **出力インターフェイス** だけを指定する方法はポイントツーポイントインターフェイスでのみ動作します。FastEthernet などのマルチアクセスインターフェイスでは、コマンドは入っても ping は失敗します。
- **グローバルユニキャスト**(またはユニークローカル)のネクストホップは、ルーティングテーブルから出力インターフェイスを探します。
- **リンクローカル** のネクストホップはどのリンクのアドレスか分からないため、`s0/0/0 FE80::...` のように **出力インターフェイスも一緒に** 指定する必要があります。リンクローカルアドレスは `show ipv6 interface` で確認します。
- フローティングスタティックルートは、AD をメインの経路(デフォルト 1)より高く(例:`2`)指定します。メインの経路が消えると、ルーティングテーブルに `[2/0]` としてインストールされます。

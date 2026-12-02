# Policy Based Routing (PBR)

[한국어](../04-Policy-Based-Routing-PBR.md) | [English](04-Policy-Based-Routing-PBR.en.md) | **日本語** | [简体中文](04-Policy-Based-Routing-PBR.zh-CN.md) | [Español](04-Policy-Based-Routing-PBR.es.md) | [Français](04-Policy-Based-Routing-PBR.fr.md)

**ポリシーベースルーティング（Policy Based Routing、PBR）** を使うと、特定の条件に一致するトラフィックの **ネクストホップ IP アドレスを変更** できます。特定の種類のトラフィックだけルーティングテーブルと違う経路で送りたいときに便利です。この記事では PBR の設定方法を紹介します。経路の AD とバックアップ経路は [Floating Static Route](../../03-Floating-Static-Route/README/03-Floating-Static-Route.ja.md) を参照してください。

## PBR の設定要素（一覧）

| 手順 | コマンド | 役割 |
| --- | --- | --- |
| 1. トラフィックを選ぶ | `ip access-list extended <名前>` | ポリシーを適用するトラフィックを ACL で指定 |
| 2. ポリシーを作る | `route-map <名前> permit <順番>` + `match ip address` + `set ip next-hop` | ACL に一致するトラフィックのネクストホップを変更 |
| 3-a. 通過トラフィックに適用 | `ip policy route-map <名前>`（インターフェイス） | そのインターフェイスに入ってくるトラフィックに適用 |
| 3-b. ルータ自身のトラフィックに適用 | `ip local policy route-map <名前>`（グローバル） | ルータ自身が送るトラフィックに適用 |
| 確認 | `debug ip policy`、`show route-map` | ポリシールーティングされたかと一致回数を確認 |

---

## 1. 実習トポロジ

使用するトポロジは次のとおりです。

![PBR lab topology (OSPF on all routers)](../images/pbr-topology.svg)

すべてのルータに OSPF が設定されています。すべてのインターフェイスがギガビットなので、R1 から 4.4.4.4 へのトラフィックは本来 R2 と R3 に **ロードバランシング** されます。しかし R1 の GigabitEthernet 0/3 インターフェイスのコストを変更して、すべてのトラフィックが **R1 → R2 → R4** を通るようにしました。そのためには R1 の Gi0/3 インターフェイスに `ip ospf cost 1000` を設定します。

確認してみます。

![show ip ospf interface Gi0/2 and Gi0/3 cost](../images/pbr/01-ospf-cost.png)

Gi0/2 は Cost 1、Gi0/3 は Cost 1000 に増えていることが分かります。H1 から traceroute をしてみます。

![trace 4.4.4.4 from H1](../images/pbr/02-h1-trace.png)

2 番目のホップが 192.168.12.2（R2）です。

---

## 2. なぜ PBR が必要なのか？

ここで、R1 と R3 の間のリンクを使って 4.4.4.4 に行きたいとします。OSPF のメトリックを変えることもできますが、それでは **すべてのトラフィック** に適用されます。このリンクを **特定のトラフィックだけ** に使いたい場合はどうすればよいでしょうか？

ほとんどのトラフィックは R1/R2 のリンクで送り、特定のトラフィックだけを R1/R3 のリンクで送ることができます。これはとても便利です。例えば、R1/R3 のリンクが VoIP トラフィック向けに QoS を提供する専用リンクだと考えてみてください。

![Normal routing vs policy-based routing](../images/pbr-paths.svg)

これこそ **PBR（Policy Based Routing）** で実現できることです。やり方を見ていきましょう！

---

## 3. 通過するトラフィックに PBR を適用する

今はすべてのトラフィックが R2 に送られています。

![show ip route | inc 4.4.4.4](../images/pbr/03-route-4444.png)

ここで、H1 から 4.4.4.4 への **ICMP トラフィックだけ** を R1/R3 のリンクに通したいとします。方法は次のとおりです。

![ip access-list extended ICMP_H1](../images/pbr/04-acl-icmp-h1.png)

まず、このトラフィックに一致する **アクセスリスト** を作ります。次に **route-map** を作ります。

![route-map PBR_H1 permit 10](../images/pbr/05-route-map-pbr-h1.png)

トラフィックがアクセスリストに一致すると、ネクストホップを **192.168.13.3（R3）** に変更します。

最後にこれを有効にします。トラフィックが入ってくるインターフェイス（H1 側の Gi0/1）に適用します。

![ip policy route-map PBR_H1 on g0/1](../images/pbr/06-ip-policy.png)

---

## 4. 動作確認

うまく動くか見てみます。動作を見るために R1 で debug を有効にします。

![debug ip policy](../images/pbr/07-debug-ip-policy.png)

次に H1 から ping を送ります。

![FIB policy match, PBR Counted, FIB policy routed](../images/pbr/08-debug-policy-routed.png)

上のとおり `FIB policy match` → `PBR Counted` → `FIB policy routed` の順で、パケットが **192.168.13.3 へポリシールーティング** されました。route-map を見て確認することもできます。

![show route-map PBR_H1](../images/pbr/09-show-route-map.png)

`Policy routing matches: 7 packets, 686 bytes` で一致したパケット数が分かります。

アクセスリストに一致しないトラフィックも送ってみます。例えば telnet です。

![telnet 4.4.4.4 from H1](../images/pbr/10-telnet.png)

H1 は接続できますが、ポリシールーティングはされません。

![FIB policy rejected(no match) - normal forwarding](../images/pbr/11-debug-normal-forwarding.png)

上のとおり、この telnet トラフィックは `FIB policy rejected(no match) - normal forwarding`、つまり **通常の経路** でルーティングされます。

---

## 5. ルータが生成したトラフィックに PBR を適用する

もう 1 つ紹介したいことがあります。PBR では **ルータを通過するトラフィック** と **ルータ自身が生成したトラフィック** は扱いが異なります。

上の例はルータを通過したトラフィックでした。R1 が生成したトラフィックをポリシールーティングするにはどうすればよいでしょうか？有効にするときに **別のコマンド** を使う必要があります。まずアクセスリストと route-map をもう 1 つ作ります。

![ip access-list extended ICMP_R1](../images/pbr/12-acl-icmp-r1.png)

![route-map PBR_R1 permit 10](../images/pbr/13-route-map-pbr-r1.png)

上の route-map は、R1 から 4.4.4.4 へのトラフィック（送信元 192.168.12.1、192.168.13.1 の ICMP）をすべて R3 に送ります。これを有効にするには別のコマンドが必要です。

![ip local policy route-map PBR_R1](../images/pbr/14-ip-local-policy.png)

今回は **`ip local policy`** コマンドを使う必要があります。テストしてみます。

![ping 4.4.4.4 from R1: local policy routed to Gi0/3](../images/pbr/15-r1-ping-local-policy.png)

`s=192.168.12.1 (local)` のトラフィックが `policy match` になり、GigabitEthernet0/3（192.168.13.3）から送られました。R1 のトラフィックがポリシールーティングされました。

---

## まとめ

- **PBR** はアクセスリストに一致するトラフィックについて **グローバルルーティングテーブルを無視** し、ネクストホップを変更します。特定アプリケーションのトラフィックだけ別の経路に送るのに便利です。
- 設定の順番：**ACL** でトラフィックを指定 → **route-map** で `match ip address` + `set ip next-hop` → 有効化。
- **ルータを通過するトラフィック** は、トラフィックが入ってくるインターフェイスで **`ip policy route-map`** によって有効にします。
- **ルータが生成したトラフィック** は、グローバル設定の **`ip local policy route-map`** で有効にします。
- 確認：`debug ip policy`（policy match / policy routed / rejected(no match) - normal forwarding）、`show route-map`（Policy routing matches）。一致しないトラフィックは通常のルーティングに従います。

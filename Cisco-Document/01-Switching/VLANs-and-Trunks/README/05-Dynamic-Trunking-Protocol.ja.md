# Cisco Dynamic Trunking Protocol (DTP)

[English](../05-Dynamic-Trunking-Protocol.md) | [한국어](05-Dynamic-Trunking-Protocol.ko.md) | **日本語** | [简体中文](05-Dynamic-Trunking-Protocol.zh-CN.md) | [Español](05-Dynamic-Trunking-Protocol.es.md) | [Français](05-Dynamic-Trunking-Protocol.fr.md)

**DTP(Dynamic Trunking Protocol)** は、Cisco スイッチ同士が DTP パケットをやり取りし、接続されたポートを **Access として使うか Trunk として使うかを自動でネゴシエーション** する Cisco 独自のプロトコルです。

- DTP は **デフォルトで有効** です。
- ポートのデフォルトモードは `dynamic auto` または `dynamic desirable`(スイッチのモデルや IOS バージョンによって異なる)
- Trunk を要求する DTP パケットを受け取ると、ポートが Trunk になることがあります。

> モードの組み合わせ別の結果は [How to Configure Trunk](04-How-to-Configure-Trunk.ja.md#6-モードの組み合わせ別の結果sw1-gi00--sw2-gi00) を参照してください。

## トポロジ

![DTP ラボのトポロジ](../images/dtp-topology.svg)

SW1 Gi0/0 ↔ SW2 Gi0/0。何も設定していない状態から始めます。

---

## 1. デフォルト状態の確認

```
SW1#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
```

SW2 も同じです。

| 項目 | 値 | 意味 |
|---|---|---|
| `Administrative Mode` | dynamic auto | 設定されたモード(デフォルト) |
| `Operational Mode` | static access | 両方とも `auto` なので誰も Trunk を要求しない → **Access** |
| `Negotiation of Trunking` | **On** | DTP ネゴシエーションが **有効** |

---

## 2. DTP を無効にする 2 つの方法

| 方法 | コマンド | 備考 |
|---|---|---|
| ① ポートを **Access に固定** | `switchport mode access` | Access に固定すると DTP は自動でオフ |
| ② **nonegotiate** を使う | `switchport nonegotiate` | Trunk ポートで DTP を無効にするときに使う |

> ⚠️ **`switchport mode trunk` だけでは DTP は無効になりません。**

### ① Access モードに固定

```
SW1(config)#interface g0/0
SW1(config-if)#switchport mode access
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw mo ac
```

```
SW1#show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
```

`Negotiation of Trunking: Off` → Access を直接指定すると **DTP が無効になります。**

### Trunk を直接指定すると?

```
SW1(config)#interface g0/0
SW1(config-if)#switchport trunk encapsulation dot1q
SW1(config-if)#switchport mode trunk
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw tr en dot
SW2(config-if)#sw mo tr
```

```
SW1#show interfaces g0/0 switchport | include Negotiation
Negotiation of Trunking: On
```

Trunk を直接設定しても **DTP は依然として On** です。Trunk ポートは DTP パケットを送り続けます。

### ② `switchport nonegotiate`

```
SW1(config)#interface g0/0
SW1(config-if)#switchport nonegotiate
```
```
SW2(config)#interface g0/0
SW2(config-if)#sw no
```

```
SW1#show interfaces g0/0 switchport | include Negotiation
Negotiation of Trunking: Off
```

これで Trunk ポートでも **DTP が無効になりました。**

> `switchport nonegotiate` は、ポートが `access` または `trunk` に **固定** されているときだけ使えます。`dynamic` モードではネゴシエーションが必要なので拒否されます。
>
> 片側だけが `trunk + nonegotiate` で相手が `dynamic auto` だと、相手は DTP の要求を受け取れず **Access のまま** になります。→ 両側とも `trunk` を明示する必要があります。

---

## 3. なぜ DTP を無効にするのか?

- **セキュリティ**:攻撃者の PC が DTP パケットを装ってスイッチポートを Trunk にすると、すべての VLAN のトラフィックにアクセスできます。→ **スイッチスプーフィング(VLAN ホッピング)** 攻撃
- **予測可能性**:自動ネゴシエーションに任せると、意図と違うモードになることがあります。
- **不要なトラフィックの削減**:固定したポートは DTP パケットを送る必要がありません。

**推奨設定(実務基準)**

```
! PC・サーバ接続ポート
interface g0/1
 switchport mode access
 switchport access vlan 50

! スイッチ間の Trunk ポート
interface g0/0
 switchport trunk encapsulation dot1q   ! 必要なモデルのみ
 switchport mode trunk
 switchport nonegotiate
```

---

## まとめ

- **DTP** = Cisco 独自の Access/Trunk 自動ネゴシエーションプロトコル、**デフォルトで On**
- デフォルトモード `dynamic auto` + `dynamic auto` → **Access**
- DTP の無効化:① `switchport mode access` ② `switchport nonegotiate`
- **`switchport mode trunk` だけでは DTP は無効にならない**
- 確認:`show interfaces <if> switchport | include Negotiation`
- 実務ではすべてのポートを **access / trunk で明示** し、Trunk には **nonegotiate** を付ける

# Day 3: VLAN

## 今日のゴール

- VLANの概念と必要性を理解する
- アクセスポートとトランクポートの違いを理解する
- 同じスイッチ上でネットワークを分離できることを体感する

---

## 1. VLANとは

### 問題: 物理的なスイッチの限界

普通のスイッチでは、接続されたすべての機器が同じネットワークになります。

```
部署A PC ─┐         
          ├─ [スイッチ] ← 全員が同じネットワーク  
部署B PC ─┘              ブロードキャストも全員に届く
```

**困ること**:
- セキュリティ上、部署間を分けたい
- ブロードキャストが全体に影響する
- 物理的にスイッチを分けるとコスト増

### 解決策: VLAN（Virtual LAN）

1つの物理スイッチを、複数の **論理的なスイッチ** に分割できる。

```
部署A PC ─┐              ┌─ 部署B PC
          │   [スイッチ]  │
部署A PC ─┘   VLAN10│20  └─ 部署B PC

VLAN 10 ← 部署A（通信可能）
VLAN 20 ← 部署B（通信可能）
VLAN 10 と 20 の間は通信不可
```

---

## 2. VLANの仕組み

### VLAN ID

各VLANは数字（1〜4094）で識別します。

| VLAN ID | 用途例 |
|---------|--------|
| 1 | デフォルトVLAN（通常は使わない） |
| 10 | 営業部 |
| 20 | 開発部 |
| 100 | サーバー用 |

### アクセスポートとトランクポート

**アクセスポート**:
- 1つのVLANだけに所属
- PCやサーバーを接続
- フレームにVLANタグを付けない

**トランクポート**:
- 複数のVLANを通す
- スイッチ間の接続に使用
- フレームにVLANタグを付ける（802.1Q）

```
[PC]──(アクセス)──[Switch A]──(トランク)──[Switch B]──(アクセス)──[PC]
                   VLAN10,20                VLAN10,20
```

---

## 3. 今日のトポロジ

```
┌─────────┐  ┌─────────┐      ┌─────────┐  ┌─────────┐
│ host-a  │  │ host-b  │      │ host-c  │  │ host-d  │
│.10.1    │  │.10.2    │      │.20.1    │  │.20.2    │
└────┬────┘  └────┬────┘      └────┬────┘  └────┬────┘
     │eth1       │eth2            │eth3       │eth4
     │           │                │           │
┌────┴───────────┴────────────────┴───────────┴────┐
│                    switch1                        │
│           (Linux Bridge + VLAN filtering)         │
└──────────────────────────────────────────────────┘

VLAN 10: host-a, host-b (192.168.10.0/24)
VLAN 20: host-c, host-d (192.168.20.0/24)
```

---

## 4. ハンズオン

### 環境起動

```bash
cd day3-vlan
sudo containerlab deploy -t exercise.clab.yml
```

### Step 1: VLAN設定前の状態確認

まず、VLAN設定なしの状態を確認します。

```bash
# switch1 にログイン
docker exec -it clab-day3-exercise-switch1 sh

# 現在のVLAN設定を確認
bridge vlan show
```

出力例:
```
port     vlan-id
eth1     1 PVID Egress Untagged
eth2     1 PVID Egress Untagged
eth3     1 PVID Egress Untagged
eth4     1 PVID Egress Untagged
```

→ 全ポートがVLAN 1（デフォルト）に所属

### Step 2: 通信テスト（VLAN設定前）

```bash
# host-a から host-c に ping
docker exec -it clab-day3-exercise-host-a ping -c 3 192.168.20.1
```

**結果**: この時点では、サブネットが違うので通信できない（期待通り）

同じ「サブネット」に見せかけてテストするため、一時的にIPを変更してみよう:

```bash
# host-c のIPを一時的に変更
docker exec -it clab-day3-exercise-host-c sh
ip addr del 192.168.20.1/24 dev eth1
ip addr add 192.168.10.3/24 dev eth1

# host-a から host-c (192.168.10.3) に ping
docker exec -it clab-day3-exercise-host-a ping -c 3 192.168.10.3
```

→ VLAN設定がないので通信できてしまう（これを防ぎたい）

元に戻す:
```bash
docker exec -it clab-day3-exercise-host-c sh
ip addr del 192.168.10.3/24 dev eth1
ip addr add 192.168.20.1/24 dev eth1
```

### Step 3: VLAN設定

switch1 でVLANを設定します。

```bash
docker exec -it clab-day3-exercise-switch1 sh

# eth1 を VLAN 10 のアクセスポートに設定
bridge vlan del vid 1 dev eth1              # デフォルトVLANを削除
bridge vlan add vid 10 dev eth1 pvid untagged

# eth2 を VLAN 10 のアクセスポートに設定
bridge vlan del vid 1 dev eth2
bridge vlan add vid 10 dev eth2 pvid untagged

# eth3 を VLAN 20 のアクセスポートに設定
bridge vlan del vid 1 dev eth3
bridge vlan add vid 20 dev eth3 pvid untagged

# eth4 を VLAN 20 のアクセスポートに設定
bridge vlan del vid 1 dev eth4
bridge vlan add vid 20 dev eth4 pvid untagged

# 設定確認
bridge vlan show
```

期待する出力:
```
port     vlan-id
eth1     10 PVID Egress Untagged
eth2     10 PVID Egress Untagged
eth3     20 PVID Egress Untagged
eth4     20 PVID Egress Untagged
br0      1 PVID Egress Untagged
         10
         20
```

### Step 4: 通信テスト（VLAN設定後）

**同じVLAN内の通信（成功するはず）**:

```bash
# host-a → host-b (両方 VLAN 10)
docker exec -it clab-day3-exercise-host-a ping -c 3 192.168.10.2
# → 成功！

# host-c → host-d (両方 VLAN 20)
docker exec -it clab-day3-exercise-host-c ping -c 3 192.168.20.2
# → 成功！
```

**異なるVLAN間の通信（失敗するはず）**:

先ほどと同じテスト:
```bash
# host-c のIPを一時的に変更
docker exec -it clab-day3-exercise-host-c sh
ip addr del 192.168.20.1/24 dev eth1
ip addr add 192.168.10.3/24 dev eth1

# host-a から host-c に ping
docker exec -it clab-day3-exercise-host-a ping -c 3 192.168.10.3
```

→ **今度は通信できない！** VLANで分離されている

---

## 5. 深掘り実験

### 実験1: MACアドレステーブルを見る

```bash
docker exec -it clab-day3-exercise-switch1 sh
bridge fdb show br br0
```

どのポートにどのMACアドレスが学習されているか確認できる。

### 実験2: tcpdump でフレームを観察

```bash
# switch1 で tcpdump をインストール
docker exec -it clab-day3-exercise-switch1 sh
apk add tcpdump

# eth1 のトラフィックを観察
tcpdump -i eth1 -e
```

別ターミナルで host-a から ping を打って、フレームを観察。

### 実験3: トランクポートを作る（発展）

2つのスイッチをトランクで接続する場合:

```bash
# トランクポートの設定例
bridge vlan add vid 10 dev ethX tagged
bridge vlan add vid 20 dev ethX tagged
```

`tagged` = VLANタグを付けて送出（トランク）
`untagged` = VLANタグを外して送出（アクセス）

---

## 6. VLAN間通信をしたい場合

VLANで分離すると、異なるVLAN間は通信できません。

通信させたい場合は **L3スイッチ** または **ルーター** が必要:

```
VLAN 10 ─┐
         ├─ [L3スイッチ/ルーター] ─ ルーティング
VLAN 20 ─┘
```

これを「VLAN間ルーティング」または「Inter-VLAN Routing」と呼びます。
（Day 4の発展課題で触れます）

---

## 7. まとめ

| 概念 | 説明 |
|------|------|
| VLAN | 1つの物理スイッチを論理的に分割 |
| VLAN ID | VLANを識別する番号（1-4094） |
| アクセスポート | 1つのVLANに所属、タグなし |
| トランクポート | 複数VLANを通す、タグあり |
| PVID | ポートに入ってきたタグなしフレームに付けるVLAN ID |

### 実務での使用例

| シナリオ | VLAN設計 |
|----------|----------|
| 部署ごとの分離 | 営業=VLAN10, 開発=VLAN20, 経理=VLAN30 |
| ゲストWiFi分離 | 社内=VLAN10, ゲスト=VLAN100 |
| サーバーセグメント | Web=VLAN50, DB=VLAN60 |

---

## 8. 片付け

```bash
sudo containerlab destroy -t exercise.clab.yml
```

---

## 次回予告

**Day 4: OSPF入門**

手動でルートを設定するスタティックルーティングの限界を超えて、ルーターが自動で経路を交換する動的ルーティングを学びます。

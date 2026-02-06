# Day 1: IPアドレスと疎通確認

## 今日のゴール

- IPアドレスとサブネットマスクの意味を理解する
- 「同じネットワーク」「違うネットワーク」の違いを体感する
- ルーターの役割を理解する

---

## 1. IPアドレスとは

### 基本概念

IPアドレスは「ネットワーク上の住所」です。

```
192.168.1.10
```

この数字の並びで、どの機器かを特定します。

### サブネットマスクとCIDR表記

```
192.168.1.10/24
```

`/24` は「最初の24ビットがネットワーク部」という意味。

| 表記 | サブネットマスク | ホスト数 |
|------|------------------|----------|
| /24 | 255.255.255.0 | 254台 |
| /16 | 255.255.0.0 | 65,534台 |
| /8 | 255.0.0.0 | 約1600万台 |

### 同じネットワークとは？

```
192.168.1.10/24  → ネットワーク部: 192.168.1.0
192.168.1.20/24  → ネットワーク部: 192.168.1.0
→ 同じネットワーク！直接通信できる

192.168.1.10/24  → ネットワーク部: 192.168.1.0
192.168.2.10/24  → ネットワーク部: 192.168.2.0
→ 違うネットワーク！ルーターが必要
```

---

## 2. ハンズオン環境

### トポロジ図

```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ host-a  │         │ router1 │         │ host-b  │
│         │         │         │         │         │
│ .1.10   │─────────│.1.1 .2.1│─────────│ .2.10   │
└─────────┘  eth1   └─────────┘  eth2   └─────────┘

ネットワーク A          │           ネットワーク B
192.168.1.0/24          │           192.168.2.0/24
```

### 環境起動

```bash
# 演習用トポロジで起動
cd day1-ip-basics
sudo containerlab deploy -t exercise.clab.yml
```

### ノードへのログイン

```bash
# host-a にログイン
docker exec -it clab-day1-exercise-host-a sh

# router1 にログイン
docker exec -it clab-day1-exercise-router1 sh

# host-b にログイン
docker exec -it clab-day1-exercise-host-b sh
```

---

## 3. 演習

### Step 1: 現状確認

各ノードで現在の状態を確認しよう。

```bash
# IPアドレス確認
ip addr

# ルーティングテーブル確認
ip route
```

**質問**: この時点で host-a から host-b に ping は通る？

### Step 2: host-a を設定

```bash
# host-a にログイン後
ip addr add 192.168.1.10/24 dev eth1
ip link set eth1 up
ip route add default via 192.168.1.1
```

**確認**:
```bash
ip addr show eth1
ip route
```

### Step 3: host-b を設定

```bash
# host-b にログイン後
ip addr add 192.168.2.10/24 dev eth1
ip link set eth1 up
ip route add default via 192.168.2.1
```

### Step 4: router1 を設定

```bash
# router1 にログイン後

# 両方のインターフェースにIPを設定
ip addr add 192.168.1.1/24 dev eth1
ip addr add 192.168.2.1/24 dev eth2
ip link set eth1 up
ip link set eth2 up

# IP転送を有効化（これがないとルーティングしない！）
sysctl -w net.ipv4.ip_forward=1
```

### Step 5: 疎通確認

```bash
# host-a から
ping 192.168.1.1   # router1 の近い側
ping 192.168.2.1   # router1 の遠い側
ping 192.168.2.10  # host-b
```

全部通ったら成功！

---

## 4. 深掘り実験

### 実験1: ルーターのIP転送を無効にしてみる

```bash
# router1 で
sysctl -w net.ipv4.ip_forward=0
```

host-a から host-b に ping すると？

→ **予想**: 192.168.1.1 までは届くが、そこから先に転送されない

### 実験2: デフォルトゲートウェイを消してみる

```bash
# host-a で
ip route del default
```

host-a から host-b に ping すると？

→ **予想**: 「Network is unreachable」

### 実験3: traceroute で経路を見る

```bash
# host-a で（traceroute がない場合は apk add traceroute）
apk add traceroute
traceroute 192.168.2.10
```

どんな経路が表示される？

---

## 5. まとめ

| 概念 | 説明 |
|------|------|
| IPアドレス | ネットワーク上の住所 |
| サブネットマスク | ネットワーク部とホスト部を分ける |
| 同じネットワーク | 直接通信できる |
| 違うネットワーク | ルーターが必要 |
| デフォルトゲートウェイ | 「知らない宛先はここに送る」 |
| IP転送 | ルーターがパケットを中継する機能 |

---

## 6. 片付け

```bash
sudo containerlab destroy -t exercise.clab.yml
```

---

## 次回予告

**Day 2: スタティックルーティング**

複数のルーターがある場合、どうやって経路を決める？

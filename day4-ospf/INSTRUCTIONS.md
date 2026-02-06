# Day 4: OSPF入門

## 今日のゴール

- 動的ルーティングの必要性を理解する
- OSPFの基本概念を理解する
- リンク障害時の自動迂回を体験する

---

## 1. スタティックルーティングの限界

### Day 2 の復習

スタティックルートは手動で設定:
```bash
ip route add 10.0.2.0/24 via 172.16.0.2
```

### 問題点

1. **スケールしない** - ルーターが100台あったら？
2. **障害に弱い** - リンクが切れても自動で迂回しない
3. **設定ミス** - 人間が間違える

### 解決策: 動的ルーティング

ルーター同士が **自動で経路情報を交換** する

```
router-a: 「私は 10.0.1.0/24 に繋がってるよ」
router-b: 「私は 10.0.2.0/24 に繋がってるよ」
router-c: 「私は 10.0.3.0/24 に繋がってるよ」

→ 各ルーターが自動で最適経路を計算
```

---

## 2. OSPF (Open Shortest Path First)

### 特徴

| 項目 | 内容 |
|------|------|
| 種類 | リンクステート型 |
| メトリック | コスト（帯域幅ベース） |
| 収束 | 高速 |
| 用途 | 企業内ネットワーク |

### 基本用語

| 用語 | 説明 |
|------|------|
| Router ID | ルーターを識別するID（通常はIPアドレス形式） |
| Area | ネットワークを分割する単位（今日は Area 0 のみ） |
| Neighbor | OSPF で隣接関係を結んだルーター |
| LSA | リンク状態広告（ネットワーク情報） |
| Cost | 経路のメトリック（小さいほど優先） |

### 動作の流れ

1. **Hello パケット交換** - 隣接ルーターを発見
2. **隣接関係確立** - Neighbor になる
3. **LSA 交換** - ネットワーク情報を交換
4. **SPF 計算** - 最短経路を計算
5. **ルーティングテーブル更新** - 経路を反映

---

## 3. 今日のトポロジ

三角形の冗長構成で、どこが切れても通信を維持できます。

```
                 router-a
                /    |    \
               /     |     \
        eth2  /   eth1|      \ eth3
             /       |       \
            /     host-a      \
           /     10.0.1.10     \
    router-b ──────────────── router-c
          \       eth2-eth1      /
       eth3\                    /eth3
            \                  /
           host-b          host-c
          10.0.2.10       10.0.3.10

WAN リンク:
  router-a -- router-b : 172.16.0.0/30
  router-b -- router-c : 172.16.1.0/30
  router-c -- router-a : 172.16.2.0/30
```

---

## 4. ハンズオン

### 環境起動

```bash
cd day4-ospf
sudo containerlab deploy -t exercise.clab.yml
```

### Step 1: 現状確認

OSPF設定前は通信できません。

```bash
# host-a から host-c に ping
docker exec -it clab-day4-exercise-host-a ping -c 3 10.0.3.10
# → Network is unreachable（ルートがない）
```

### Step 2: router-a で OSPF 設定

```bash
# vtysh（FRRoutingのCLI）に入る
docker exec -it clab-day4-exercise-router-a vtysh

# 以下は vtysh 内で実行
configure terminal

router ospf
 ospf router-id 1.1.1.1
 network 10.0.1.0/24 area 0
 network 172.16.0.0/30 area 0
 network 172.16.2.0/30 area 0
 exit

exit
write memory
```

### Step 3: router-b で OSPF 設定

```bash
docker exec -it clab-day4-exercise-router-b vtysh

configure terminal

router ospf
 ospf router-id 2.2.2.2
 network 10.0.2.0/24 area 0
 network 172.16.0.0/30 area 0
 network 172.16.1.0/30 area 0
 exit

exit
write memory
```

### Step 4: router-c で OSPF 設定

```bash
docker exec -it clab-day4-exercise-router-c vtysh

configure terminal

router ospf
 ospf router-id 3.3.3.3
 network 10.0.3.0/24 area 0
 network 172.16.1.0/30 area 0
 network 172.16.2.0/30 area 0
 exit

exit
write memory
```

### Step 5: OSPF 状態確認

```bash
docker exec -it clab-day4-exercise-router-a vtysh

# 隣接ルーター確認
show ip ospf neighbor
```

期待する出力（2つの Neighbor が FULL 状態）:
```
Neighbor ID     Pri State           Up Time         Dead Time Address         Interface
2.2.2.2           1 Full/DR         00:01:23        00:00:36  172.16.0.2      eth2:172.16.0.1
3.3.3.3           1 Full/DR         00:01:20        00:00:39  172.16.2.2      eth3:172.16.2.1
```

```bash
# OSPF で学習した経路
show ip ospf route

# ルーティングテーブル全体
show ip route
```

### Step 6: 疎通確認

```bash
# host-a から host-c に ping
docker exec -it clab-day4-exercise-host-a sh
apk add traceroute
ping 10.0.3.10     # 成功するはず！
traceroute 10.0.3.10
```

---

## 5. 障害シミュレーション（OSPFの真価）

### 実験: リンクを落として迂回を観察

**現在の経路を確認**:
```bash
# host-a から host-c への経路
docker exec -it clab-day4-exercise-host-a traceroute 10.0.3.10
```

おそらく `router-a → router-c` の直接経路

**router-a と router-c 間のリンクを落とす**:
```bash
# router-a の eth3 を down
docker exec -it clab-day4-exercise-router-a ip link set eth3 down
```

**数秒待ってから再度確認**:
```bash
docker exec -it clab-day4-exercise-host-a traceroute 10.0.3.10
```

→ **自動で迂回！** `router-a → router-b → router-c` 経由になる

**OSPF の状態確認**:
```bash
docker exec -it clab-day4-exercise-router-a vtysh -c "show ip ospf neighbor"
# → router-c との隣接が消えている

docker exec -it clab-day4-exercise-router-a vtysh -c "show ip route"
# → 10.0.3.0/24 が router-b 経由に変わっている
```

**復旧**:
```bash
docker exec -it clab-day4-exercise-router-a ip link set eth3 up
```

→ 数秒で元の経路に戻る

---

## 6. OSPF のコスト

### コストとは

OSPF は「コストが最小の経路」を選びます。

デフォルトでは:
```
コスト = 100,000,000 / 帯域幅(bps)
```

| 帯域幅 | コスト |
|--------|--------|
| 10 Gbps | 1 |
| 1 Gbps | 1 |
| 100 Mbps | 1 |
| 10 Mbps | 10 |
| 1 Mbps | 100 |

### 実験: コストを変更して経路を変える

```bash
docker exec -it clab-day4-exercise-router-a vtysh

configure terminal
interface eth3
 ip ospf cost 1000
 exit
exit
```

→ router-a から router-c への直接経路のコストが上がり、
   router-b 経由が選ばれるようになる

---

## 7. まとめ

| 概念 | 説明 |
|------|------|
| 動的ルーティング | ルーター間で自動的に経路を交換 |
| OSPF | リンクステート型プロトコル、高速収束 |
| Router ID | ルーターの識別子 |
| Area | ネットワークの分割単位 |
| Neighbor | OSPF で隣接関係を結んだルーター |
| Cost | 経路のメトリック（小さいほど優先） |

### スタティック vs OSPF

| 項目 | スタティック | OSPF |
|------|--------------|------|
| 設定量 | 多い | 初期設定のみ |
| 障害対応 | 手動 | 自動 |
| スケール | 困難 | 容易 |
| CPU負荷 | なし | SPF計算あり |

---

## 8. 発展: やってみよう

### 課題1: Area を分ける

大規模ネットワークでは Area を分割します:
- Area 0（バックボーン）
- Area 1, 2, ...（各エリア）

### 課題2: VLAN間ルーティング（Day 3 との組み合わせ）

ルーターで複数 VLAN 間のルーティングを OSPF で実現

### 課題3: 他のプロトコル

- **BGP**: インターネット（AS間）のルーティング
- **EIGRP**: Cisco 独自（現在はオープン化）
- **IS-IS**: 大規模プロバイダー向け

---

## 9. 片付け

```bash
sudo containerlab destroy -t exercise.clab.yml
```

---

## シリーズ完結！

お疲れ様でした。4日間で以下を学びました:

- **Day 1**: IPアドレスとサブネット
- **Day 2**: スタティックルーティング
- **Day 3**: VLAN
- **Day 4**: OSPF（動的ルーティング）

これでネットワークの基礎は押さえられました。
実務や資格試験（CCNA など）にも繋がる内容です。

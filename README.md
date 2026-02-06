# ネットワーク勉強会 - ハンズオン環境

Docker + Containerlab + VyOS を使ったネットワーク学習環境です。

## 事前準備（参加者向け）

### 1. Dockerのインストール

**Ubuntu/Debian:**
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# ログアウト→再ログインで反映
```

**Mac:**
Docker Desktop をインストール
https://www.docker.com/products/docker-desktop/

**Windows:**
WSL2 + Docker Desktop を推奨
https://docs.docker.com/desktop/install/windows-install/

### 2. Containerlabのインストール

```bash
bash -c "$(curl -sL https://get.containerlab.dev)"
```

インストール確認:
```bash
containerlab version
```

### 3. VyOSイメージの準備

Containerlabで使うVyOSイメージを取得します。

**方法A: vrnetlabでビルド（推奨）**
```bash
git clone https://github.com/vrnetlab/vrnetlab.git
cd vrnetlab/vyos

# VyOS ISOをダウンロード（Rolling Release）
# https://vyos.net/get/nightly-builds/ から取得
# 例: vyos-1.5-rolling-YYYYMMDD-amd64.iso

# イメージをビルド
make docker-image
```

**方法B: 事前ビルド済みイメージを配布**
主催者がビルド済みイメージを `docker save` → 参加者が `docker load`

```bash
# 主催者側
docker save vrnetlab/vr-vyos:1.5 | gzip > vyos-image.tar.gz

# 参加者側
gunzip -c vyos-image.tar.gz | docker load
```

### 4. 動作確認

```bash
cd day1-ip-basics
sudo containerlab deploy -t topology.clab.yml

# 起動確認
sudo containerlab inspect -t topology.clab.yml

# 終了時
sudo containerlab destroy -t topology.clab.yml
```

---

## カリキュラム

| Day | テーマ | 学習内容 |
|-----|--------|----------|
| 1 | IPアドレスと疎通 | IP設定、ping、traceroute |
| 2 | スタティックルーティング | ルーティングテーブル、経路設定 |
| 3 | VLAN | タグVLAN、アクセスポート |
| 4 | OSPF入門 | 動的ルーティングの基礎 |

各Dayのディレクトリに以下が含まれています:
- `topology.clab.yml` - 完成版トポロジ
- `exercise.clab.yml` - 演習用（穴あき）トポロジ
- `INSTRUCTIONS.md` - 勉強会資料

---

## トラブルシューティング

### コンテナが起動しない
```bash
# ログ確認
docker logs clab-<topology-name>-<node-name>

# リソース確認（VyOSは1ノードあたり1-2GB RAMを推奨）
docker stats
```

### ネットワークが繋がらない
```bash
# ノードにログイン
docker exec -it clab-<topology-name>-<node-name> /bin/bash

# インターフェース確認
ip addr
ip route
```

### 環境を完全にリセット
```bash
sudo containerlab destroy -t topology.clab.yml --cleanup
docker system prune -f
```

---

## 参考リンク

- [Containerlab公式ドキュメント](https://containerlab.dev/)
- [VyOS Documentation](https://docs.vyos.io/)
- [vrnetlab (VyOSイメージビルド)](https://github.com/vrnetlab/vrnetlab)

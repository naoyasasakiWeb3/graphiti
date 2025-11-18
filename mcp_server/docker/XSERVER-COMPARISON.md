# XServer VPS構成比較ガイド

## 2つの構成オプション

### オプションA: 既存Neo4j共有構成 ⭐ **推奨**

**ファイル**: `docker-compose-xserver.yml`

既存の`localai-neo4j-1`コンテナを共有利用します。

#### メリット
- ✅ リソース効率が良い（Neo4jコンテナを2つ起動しない）
- ✅ 既存のNeo4j WebUI (https://neo4j.orikichi.com/browser/) をそのまま利用可能
- ✅ データベース名で分離するため安全
- ✅ ポート競合が少ない（MCPサーバーのみ8888番）

#### デメリット
- ⚠️ 既存Neo4jのパスワードが必要
- ⚠️ Docker bridgeネットワーク経由の接続設定が必要
- ⚠️ 既存Neo4jのバージョンに依存

#### 使用ポート
| サービス | ポート | 備考 |
|---------|--------|------|
| MCP Server | 8888 | 新規 |
| Neo4j HTTP | 7474 | 既存共有 |
| Neo4j Bolt | 7687 | 既存共有 |

#### 起動コマンド
```bash
cd ~/graphiti/mcp_server
docker compose -f docker/docker-compose-xserver.yml up -d
```

---

### オプションB: 完全独立構成

**ファイル**: `docker-compose-xserver-standalone.yml`

新しいNeo4jコンテナも起動する完全独立構成です。

#### メリット
- ✅ 既存プロジェクトから完全に独立
- ✅ Neo4jバージョンを自由に選択可能
- ✅ 設定が単純（Docker内部ネットワークのみ）
- ✅ 既存Neo4jのパスワード不要

#### デメリット
- ❌ リソース消費が増える（Neo4jが2つ稼働）
- ❌ 専用のNeo4j WebUIが必要（別ポート）
- ❌ ポート管理が複雑

#### 使用ポート
| サービス | ポート | 備考 |
|---------|--------|------|
| MCP Server | 8888 | 新規 |
| Neo4j HTTP | 7475 | 新規（既存7474と競合回避） |
| Neo4j Bolt | 7688 | 新規（既存7687と競合回避） |

#### 起動コマンド
```bash
cd ~/graphiti/mcp_server
docker compose -f docker/docker-compose-xserver-standalone.yml up -d
```

#### Neo4j WebUIアクセス
- URL: `http://サーバーIP:7475`
- ユーザー名: `neo4j`
- パスワード: `.env`の`NEO4J_PASSWORD`（デフォルト: `graphiti2024`）

---

## 構成比較表

| 項目 | オプションA（共有） | オプションB（独立） |
|-----|-------------------|-------------------|
| **Neo4jコンテナ** | 既存を共有 | 新規起動 |
| **メモリ使用量** | 少ない | 多い（+1GB程度） |
| **Neo4j WebUI** | 既存を利用 | 別途起動 |
| **ポート数** | 1個（8888） | 3個（8888,7475,7688） |
| **設定の複雑さ** | やや複雑 | シンプル |
| **独立性** | 中 | 高 |
| **推奨度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |

---

## 推奨：オプションA（既存Neo4j共有）

以下の理由からオプションAを推奨します：

### 1. リソース効率
XServer VPSは既に多くのコンテナが稼働しており、Neo4jを追加で起動するとメモリ不足のリスクがあります。

### 2. 既存インフラの活用
https://neo4j.orikichi.com/browser/ が既にセットアップ済みなので、これを活用できます。

### 3. データ分離
データベース名を`graphiti_mcp`に設定することで、既存データと完全に分離できます。

```cypher
// Neo4j Browser (https://neo4j.orikichi.com/browser/) で実行
CREATE DATABASE graphiti_mcp;
SHOW DATABASES;
```

### 4. 運用の簡素化
1つのNeo4j WebUIで両方のデータベースを管理できます。

---

## セットアップガイド

詳細な手順は`XSERVER-SETUP.md`を参照してください。

### オプションA（推奨）
```bash
# 1. .envファイル作成
cd ~/graphiti/mcp_server
nano .env  # 既存Neo4jのパスワードを設定

# 2. Neo4jにデータベース作成
# https://neo4j.orikichi.com/browser/ で実行
# CREATE DATABASE graphiti_mcp;

# 3. 起動
docker compose -f docker/docker-compose-xserver.yml up -d

# 4. 確認
docker logs graphiti-mcp-server
curl http://localhost:8888/health
```

### オプションB
```bash
# 1. .envファイル作成
cd ~/graphiti/mcp_server
nano .env  # 新しいパスワードを設定

# 2. 起動（Neo4jも一緒に起動）
docker compose -f docker/docker-compose-xserver-standalone.yml up -d

# 3. 確認
docker logs graphiti-mcp-server
curl http://localhost:8888/health

# 4. Neo4j WebUIにアクセス
# http://サーバーIP:7475
```

---

## .env設定例

### オプションA用
```bash
# OpenAI API Key
OPENAI_API_KEY=sk-xxxxx

# 既存Neo4j接続
NEO4J_URI=bolt://172.17.0.1:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=既存のパスワード
NEO4J_DATABASE=graphiti_mcp

GRAPHITI_GROUP_ID=main
SEMAPHORE_LIMIT=10
GRAPHITI_TELEMETRY_ENABLED=false
```

### オプションB用
```bash
# OpenAI API Key
OPENAI_API_KEY=sk-xxxxx

# 新しいNeo4j設定
NEO4J_USER=neo4j
NEO4J_PASSWORD=graphiti2024
NEO4J_DATABASE=neo4j

GRAPHITI_GROUP_ID=main
SEMAPHORE_LIMIT=10
GRAPHITI_TELEMETRY_ENABLED=false
```

---

## 構成変更方法

オプションAからオプションBへ（またはその逆）の変更は簡単です：

```bash
# 現在の構成を停止
docker compose -f docker/docker-compose-xserver.yml down

# .envファイルを修正
nano .env

# 別の構成で起動
docker compose -f docker/docker-compose-xserver-standalone.yml up -d
```

---

## トラブルシューティング

### オプションA: Neo4j接続エラー

```bash
# 既存Neo4jのポート確認
docker ps | grep neo4j

# Docker bridgeネットワークIP確認
ip addr show docker0

# .envのNEO4J_URIを実際のIPに修正
NEO4J_URI=bolt://実際のIP:実際のポート
```

### オプションB: ポート競合エラー

```bash
# 使用中のポート確認
sudo netstat -tulpn | grep -E "7475|7688|8888"

# 必要に応じてdocker-compose-xserver-standalone.ymlのポートを変更
```

---

## サポートファイル

- `docker-compose-xserver.yml`: オプションA用Docker Compose
- `docker-compose-xserver-standalone.yml`: オプションB用Docker Compose
- `config-xserver.yaml`: オプションA用設定
- `config-xserver-standalone.yaml`: オプションB用設定
- `XSERVER-SETUP.md`: 詳細セットアップガイド
- `XSERVER-COMPARISON.md`: このファイル


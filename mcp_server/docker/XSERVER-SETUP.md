# XServer VPS セットアップガイド

このガイドでは、既存プロジェクト（Supabase、n8n、LocalAI等）と競合せずにGraphiti MCP Serverを起動する方法を説明します。

## 前提条件

- 既存の`localai-neo4j-1`コンテナが稼働中
- Neo4j WebUI: https://neo4j.orikichi.com/browser/
- 以下のポートが既に使用中:
  - 8000 (supabase-kong)
  - 6379 (redis)
  - 7687/7474 (localai-neo4j-1)

## セットアップ手順

### 1. ディレクトリに移動

```bash
cd ~/graphiti/mcp_server
```

### 2. .envファイルの作成

```bash
nano .env
```

以下の内容を記述：

```bash
# ===== 必須設定 =====

# OpenAI API Key (必須)
OPENAI_API_KEY=sk-your-openai-api-key-here

# 既存Neo4j接続情報
# 172.17.0.1はDockerホストのIPアドレス（Dockerコンテナから見たホスト）
NEO4J_URI=bolt://172.17.0.1:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-neo4j-password-here
NEO4J_DATABASE=graphiti_mcp

# ===== アプリケーション設定 =====

# グループID（名前空間）
GRAPHITI_GROUP_ID=main

# 並行処理の制限（OpenAI Tierに応じて調整）
SEMAPHORE_LIMIT=10

# テレメトリーを無効化
GRAPHITI_TELEMETRY_ENABLED=false
```

**重要**: 
- `NEO4J_PASSWORD`は既存のNeo4j（localai-neo4j-1）のパスワードを設定
- `NEO4J_DATABASE=graphiti_mcp`で既存データと分離

### 3. Neo4jに専用データベースを作成

https://neo4j.orikichi.com/browser/ にアクセスし、以下を実行：

```cypher
// graphiti_mcp専用データベースを作成
CREATE DATABASE graphiti_mcp;

// 作成確認
SHOW DATABASES;
```

### 4. MCP Serverを起動

```bash
cd ~/graphiti/mcp_server
docker compose -f docker/docker-compose-xserver.yml up -d
```

### 5. 起動確認

```bash
# コンテナ確認
docker ps | grep graphiti

# ログ確認
docker logs graphiti-mcp-server

# ヘルスチェック
curl http://localhost:8888/health

# MCPエンドポイント確認
curl http://localhost:8888/mcp/
```

## アクセス情報

### ローカル
- **MCPエンドポイント**: `http://localhost:8888/mcp/`
- **ヘルスチェック**: `http://localhost:8888/health`

### 外部（Caddy設定後）
- **MCPエンドポイント**: `https://graphiti-mcp.orikichi.com/mcp/`

### Neo4j WebUI
- https://neo4j.orikichi.com/browser/
- データベース選択で `graphiti_mcp` を指定

## Caddy設定（HTTPSアクセス）

既存のCaddyfileに追加：

```
graphiti-mcp.orikichi.com {
    reverse_proxy localhost:8888
}
```

Caddy再起動：

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## 運用コマンド

```bash
# 起動
docker compose -f docker/docker-compose-xserver.yml up -d

# 停止
docker compose -f docker/docker-compose-xserver.yml down

# 再起動
docker compose -f docker/docker-compose-xserver.yml restart

# ログ確認（リアルタイム）
docker logs -f graphiti-mcp-server

# 設定変更後の再起動
docker compose -f docker/docker-compose-xserver.yml down
docker compose -f docker/docker-compose-xserver.yml up -d
```

## トラブルシューティング

### Neo4j接続エラーの場合

既存Neo4jのポートを確認：

```bash
docker ps | grep neo4j
```

ポートが異なる場合は`.env`の`NEO4J_URI`を修正：

```bash
# 例: ポート7688の場合
NEO4J_URI=bolt://172.17.0.1:7688
```

### ポート8888が使用中の場合

`docker-compose-xserver.yml`のポートマッピングを変更：

```yaml
ports:
  - "8889:8000"  # 8889など別のポートに変更
```

### Docker bridgeネットワークのIPアドレス確認

```bash
ip addr show docker0
```

`172.17.0.1`と異なる場合は、`.env`の`NEO4J_URI`を実際のIPに変更してください。

### ログでエラー確認

```bash
# 詳細ログ
docker logs graphiti-mcp-server --tail 100

# エラーのみ表示
docker logs graphiti-mcp-server 2>&1 | grep -i error
```

## systemdサービス化（オプション）

自動起動を設定する場合：

```bash
sudo nano /etc/systemd/system/graphiti-mcp.service
```

```ini
[Unit]
Description=Graphiti MCP Server
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/root/graphiti/mcp_server
ExecStart=/usr/bin/docker compose -f docker/docker-compose-xserver.yml up -d
ExecStop=/usr/bin/docker compose -f docker/docker-compose-xserver.yml down
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

有効化：

```bash
sudo systemctl daemon-reload
sudo systemctl enable graphiti-mcp
sudo systemctl start graphiti-mcp
```

## 設定ファイル構成

```
mcp_server/
├── .env                              # 環境変数（作成必要）
├── config/
│   └── config-xserver.yaml          # XServer専用設定
└── docker/
    ├── docker-compose-xserver.yml   # XServer専用compose
    └── XSERVER-SETUP.md             # このファイル
```

## 主な特徴

✅ 既存プロジェクトと完全に分離  
✅ ポート競合なし（8888番使用）  
✅ 既存Neo4j WebUIを活用  
✅ データベースレベルで分離（graphiti_mcp）  
✅ 永続化ボリューム対応  
✅ 自動再起動設定  

## サポート

問題が発生した場合は、ログを確認してください：

```bash
docker logs graphiti-mcp-server --tail 200
```


# XServer VPS クイックスタートガイド

最短5ステップでGraphiti MCP Serverを起動できます。

## 前提条件の確認

```bash
# 既存のNeo4jコンテナが稼働中であることを確認
docker ps | grep neo4j
```

出力例：
```
c8a19d7a5f2f   neo4j:latest   ...   localai-neo4j-1
```

## 5ステップで起動

### 1️⃣ ディレクトリに移動

```bash
cd ~/graphiti/mcp_server
```

### 2️⃣ .envファイルを作成

```bash
cat > .env << 'EOF'
# OpenAI API Key (必須)
OPENAI_API_KEY=sk-your-key-here

# 既存Neo4j接続
NEO4J_URI=bolt://172.17.0.1:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-password-here
NEO4J_DATABASE=graphiti_mcp

# アプリケーション設定
GRAPHITI_GROUP_ID=main
SEMAPHORE_LIMIT=10
GRAPHITI_TELEMETRY_ENABLED=false
EOF
```

**重要**: `OPENAI_API_KEY`と`NEO4J_PASSWORD`を実際の値に置き換えてください。

### 3️⃣ Neo4jに専用データベースを作成

https://neo4j.orikichi.com/browser/ にアクセスして実行：

```cypher
CREATE DATABASE graphiti_mcp;
```

### 4️⃣ MCPサーバーを起動

```bash
docker compose -f docker/docker-compose-xserver.yml up -d
```

### 5️⃣ 動作確認

```bash
# ヘルスチェック
curl http://localhost:8888/health

# 期待される出力: {"status":"healthy"}
```

## ✅ 完了！

MCPサーバーが起動しました。

### アクセス情報

- **MCPエンドポイント**: `http://localhost:8888/mcp/`
- **ヘルスチェック**: `http://localhost:8888/health`
- **Neo4j WebUI**: https://neo4j.orikichi.com/browser/ （データベース: `graphiti_mcp`）

## よく使うコマンド

```bash
# ログ確認
docker logs graphiti-mcp-server

# リアルタイムログ
docker logs -f graphiti-mcp-server

# 再起動
docker compose -f docker/docker-compose-xserver.yml restart

# 停止
docker compose -f docker/docker-compose-xserver.yml down

# 起動
docker compose -f docker/docker-compose-xserver.yml up -d
```

## トラブルシューティング

### 起動エラーが出た場合

```bash
# ログを確認
docker logs graphiti-mcp-server --tail 50

# よくあるエラー:
# 1. "Connection refused" → Neo4jのパスワードを確認
# 2. "Database not found" → ステップ3を実行したか確認
# 3. "Port already in use" → 別のプロジェクトが8888番を使用中
```

### Neo4j接続エラー

```bash
# 既存Neo4jのポートを確認
docker ps | grep localai-neo4j

# ポートが7687でない場合は.envを修正:
# NEO4J_URI=bolt://172.17.0.1:実際のポート
```

### ポート8888が使用中

```bash
# 使用状況確認
sudo netstat -tulpn | grep 8888

# docker-compose-xserver.ymlのポートを変更
# ports:
#   - "8889:8000"  # 8889など別のポートに
```

## 次のステップ

### Caddy経由でHTTPSアクセス設定

```bash
# Caddyfileに追加
graphiti-mcp.orikichi.com {
    reverse_proxy localhost:8888
}

# Caddy再起動
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

アクセス: `https://graphiti-mcp.orikichi.com/mcp/`

### Cursor IDEとの連携

Cursorの設定に追加：

```json
{
  "mcpServers": {
    "graphiti-memory": {
      "url": "http://localhost:8888/mcp/"
    }
  }
}
```

## 詳細情報

- `XSERVER-SETUP.md`: 詳細なセットアップガイド
- `XSERVER-COMPARISON.md`: 構成オプションの比較

## サポート

問題が発生した場合：

1. ログを確認: `docker logs graphiti-mcp-server --tail 100`
2. コンテナ状態確認: `docker ps | grep graphiti`
3. Neo4j接続確認: https://neo4j.orikichi.com/browser/


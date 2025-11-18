# Graphiti MCP Server - XServer VPS デプロイガイド

既存プロジェクト（Supabase、n8n、LocalAI等）と競合せずにGraphiti MCP Serverを起動するための完全ガイドです。

## 📚 ドキュメント構成

### 🚀 クイックスタート
- **[XSERVER-QUICKSTART.md](XSERVER-QUICKSTART.md)** - 5ステップで起動

### 📖 詳細ガイド
- **[XSERVER-SETUP.md](XSERVER-SETUP.md)** - 詳細なセットアップ手順
- **[XSERVER-COMPARISON.md](XSERVER-COMPARISON.md)** - 構成オプションの比較

## 🏗️ 構成ファイル

### Docker Compose
- `docker-compose-xserver.yml` - ⭐ **推奨**: 既存Neo4j共有構成
- `docker-compose-xserver-standalone.yml` - 完全独立構成（新規Neo4j起動）

### 設定ファイル
- `../config/config-xserver.yaml` - 既存Neo4j共有用
- `../config/config-xserver-standalone.yaml` - 完全独立用

## 🎯 2つの構成オプション

### オプションA: 既存Neo4j共有（推奨）⭐

既存の`localai-neo4j-1`を共有利用

**メリット**:
- リソース効率的
- 既存Neo4j WebUIを活用
- データベース名で安全に分離

**使用ポート**: 8888（MCPサーバーのみ）

**起動コマンド**:
```bash
docker compose -f docker-compose-xserver.yml up -d
```

### オプションB: 完全独立構成

新しいNeo4jコンテナも起動

**メリット**:
- 既存プロジェクトから完全独立
- Neo4jバージョンを自由選択

**使用ポート**: 8888, 7475, 7688

**起動コマンド**:
```bash
docker compose -f docker-compose-xserver-standalone.yml up -d
```

## 📋 前提条件

- Docker & Docker Compose インストール済み
- 既存のNeo4jコンテナ (`localai-neo4j-1`) が稼働中
- Neo4j WebUI: https://neo4j.orikichi.com/browser/
- OpenAI APIキー

## 🚦 ポート使用状況

### 既存プロジェクトで使用中のポート
| ポート | サービス |
|--------|---------|
| 80, 443 | Caddy |
| 5432 | PostgreSQL (localai, supabase) |
| 6379 | Redis |
| 7473-7474, 7687 | Neo4j (localai) |
| 8000-8001 | Supabase Kong |
| 8080 | Open WebUI, Searxng, Supabase Meta |
| 8123, 9000 | ClickHouse |
| 11434 | Ollama |

### Graphiti MCP Serverで使用するポート
| ポート | 用途 | オプションA | オプションB |
|--------|------|------------|------------|
| 8888 | MCP Server | ✅ | ✅ |
| 7475 | Neo4j HTTP | - | ✅ |
| 7688 | Neo4j Bolt | - | ✅ |

## 🏃 クイックスタート

### 最短5ステップ（オプションA）

```bash
# 1. ディレクトリ移動
cd ~/graphiti/mcp_server

# 2. .env作成
cat > .env << 'EOF'
OPENAI_API_KEY=sk-your-key-here
NEO4J_URI=bolt://172.17.0.1:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-password-here
NEO4J_DATABASE=graphiti_mcp
GRAPHITI_GROUP_ID=main
SEMAPHORE_LIMIT=10
GRAPHITI_TELEMETRY_ENABLED=false
EOF

# 3. Neo4jにDB作成（WebUIで実行）
# https://neo4j.orikichi.com/browser/
# CREATE DATABASE graphiti_mcp;

# 4. 起動
docker compose -f docker/docker-compose-xserver.yml up -d

# 5. 確認
curl http://localhost:8888/health
```

詳細は [XSERVER-QUICKSTART.md](XSERVER-QUICKSTART.md) を参照。

## 🔧 運用コマンド

```bash
# 起動
docker compose -f docker/docker-compose-xserver.yml up -d

# 停止
docker compose -f docker/docker-compose-xserver.yml down

# 再起動
docker compose -f docker/docker-compose-xserver.yml restart

# ログ確認
docker logs graphiti-mcp-server

# リアルタイムログ
docker logs -f graphiti-mcp-server

# コンテナ状態確認
docker ps | grep graphiti
```

## 🌐 アクセス情報

### ローカルアクセス
- **MCPエンドポイント**: `http://localhost:8888/mcp/`
- **ヘルスチェック**: `http://localhost:8888/health`

### Neo4j WebUI
- **URL**: https://neo4j.orikichi.com/browser/
- **データベース選択**: `graphiti_mcp` を指定

### 外部アクセス（Caddy設定後）
- **MCPエンドポイント**: `https://graphiti-mcp.orikichi.com/mcp/`

## 🔐 セキュリティ

### .envファイルの管理
```bash
# .envファイルのパーミッション設定
chmod 600 .env

# Gitにコミットしない（.gitignoreで管理済み）
```

### Neo4jデータベース分離
既存プロジェクトのデータと完全に分離されています：
- 既存: デフォルトデータベース（`neo4j`）
- Graphiti: 専用データベース（`graphiti_mcp`）

## 🚨 トラブルシューティング

### Neo4j接続エラー

```bash
# 既存Neo4jのポート確認
docker ps | grep localai-neo4j

# Docker bridgeネットワークIP確認
ip addr show docker0

# .envファイルのNEO4J_URIを修正
NEO4J_URI=bolt://実際のIP:実際のポート
```

### ポート競合

```bash
# ポート使用状況確認
sudo netstat -tulpn | grep 8888

# docker-composeファイルのポートマッピングを変更
ports:
  - "8889:8000"  # 別のポートに変更
```

### コンテナが起動しない

```bash
# ログで詳細確認
docker logs graphiti-mcp-server --tail 100

# OpenAI APIキーの確認
echo $OPENAI_API_KEY

# .envファイルの確認
cat .env
```

## 📊 systemdサービス化（オプション）

```bash
# サービスファイル作成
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

```bash
# 有効化
sudo systemctl daemon-reload
sudo systemctl enable graphiti-mcp
sudo systemctl start graphiti-mcp

# 状態確認
sudo systemctl status graphiti-mcp
```

## 🌍 Caddy設定（HTTPS）

既存のCaddyfileに追加：

```
graphiti-mcp.orikichi.com {
    reverse_proxy localhost:8888
    
    # オプション: Basic認証
    # basicauth {
    #     user JDJhJDE0JHBYc...
    # }
}
```

Caddy再起動：

```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## 🔗 Cursor IDE連携

Cursorの設定ファイル（`.cursor/mcp.json`または`claude_desktop_config.json`）に追加：

```json
{
  "mcpServers": {
    "graphiti-memory": {
      "url": "http://localhost:8888/mcp/"
    }
  }
}
```

## 📦 バックアップ

### Neo4jデータのバックアップ

```bash
# ボリューム確認
docker volume ls | grep graphiti

# バックアップ（オプションBの場合）
docker run --rm \
  -v graphiti_neo4j_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/graphiti-neo4j-backup-$(date +%Y%m%d).tar.gz /data
```

### 設定ファイルのバックアップ

```bash
# .envと設定ファイルをバックアップ
tar czf graphiti-config-backup-$(date +%Y%m%d).tar.gz \
  .env \
  config/config-xserver.yaml \
  docker/docker-compose-xserver.yml
```

## 🔄 アップグレード

```bash
# イメージを更新
docker compose -f docker/docker-compose-xserver.yml pull

# 再起動
docker compose -f docker/docker-compose-xserver.yml down
docker compose -f docker/docker-compose-xserver.yml up -d

# ログ確認
docker logs -f graphiti-mcp-server
```

## 📈 モニタリング

### リソース使用状況

```bash
# コンテナのリソース使用状況
docker stats graphiti-mcp-server

# ディスク使用量
docker system df
```

### ログローテーション

```bash
# ログサイズ確認
docker inspect graphiti-mcp-server | grep LogPath

# ログローテーション設定（/etc/docker/daemon.json）
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

## 📚 関連リソース

- [Graphiti公式ドキュメント](https://github.com/getzep/graphiti)
- [MCP Protocol仕様](https://modelcontextprotocol.io/)
- [Neo4j公式ドキュメント](https://neo4j.com/docs/)

## 🆘 サポート

問題が発生した場合：

1. **ログ確認**: `docker logs graphiti-mcp-server --tail 200`
2. **コンテナ状態**: `docker ps -a | grep graphiti`
3. **Neo4j接続**: https://neo4j.orikichi.com/browser/
4. **ポート確認**: `sudo netstat -tulpn | grep 8888`

## 📄 ライセンス

このプロジェクトはGraphitiプロジェクトと同じライセンスに従います。

---

**作成日**: 2025-11-18  
**対象環境**: XServer VPS  
**Graphitiバージョン**: 0.23.0以降


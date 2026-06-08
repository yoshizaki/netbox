# NetBox Docker セットアップ

[netbox-community/netbox-docker](https://github.com/netbox-community/netbox-docker) の公式 Docker Compose をベースに、以下の改善を加えた構成です。

## 構成

```
.
├── docker-compose.yml          # 公式（無編集）
├── docker-compose.override.yml # 差分設定（ポート、ヘルスチェック、データ永続化）
├── .env                        # 環境固有の設定（git 管理外）
├── .env.example                # .env のテンプレート
├── .gitignore
├── env/                        # 認証情報ファイル（git 管理外）
│   ├── netbox.env
│   ├── postgres.env
│   ├── redis.env
│   └── redis-cache.env
├── env.example/                # env/ のテンプレート（git 管理対象）
│   ├── netbox.env
│   ├── postgres.env
│   ├── redis.env
│   └── redis-cache.env
├── configuration/              # NetBox 設定ファイル
│   ├── configuration.py
│   ├── extra.py
│   ├── logging.py
│   └── plugins.py
└── data/                       # データ永続化ディレクトリ（git 管理外）
    ├── postgres/
    ├── redis/
    ├── redis-cache/
    ├── media/
    ├── reports/
    └── scripts/
```

## 公式との主な差分

| 項目 | 公式デフォルト | 本構成 |
|---|---|---|
| ポート公開 | なし（override.yml.example に記載） | 8000:8080 |
| ヘルスチェック start_period | 90s | 120s（初回マイグレーション対応） |
| ヘルスチェック timeout | 3s | 10s |
| スーパーユーザー作成 | SKIP_SUPERUSER=true | 初回のみ false |
| restart ポリシー | なし | unless-stopped |
| データ保存先 | Docker 管理領域 | `DATA_DIR` 配下のバインドマウント |

## セットアップ手順

### 1. リポジトリのクローン

```bash
git clone <this-repo>
cd <repo-dir>
```

### 2. 公式 netbox-docker のクローン

```bash
git clone https://github.com/netbox-community/netbox-docker netbox-docker
```

### 3. 必要なファイルをコピー

```bash
cp netbox-docker/docker-compose.yml ./docker-compose.yml
cp -r netbox-docker/configuration ./configuration
```

### 4. 認証情報ファイルを作成

`env.example/` をコピーして `env/` を作成し、各ファイルの `change-me` を実際の値に変更します。

```bash
cp -r env.example env
```

編集が必要な値：

| ファイル | キー |
|---|---|
| `env/netbox.env` | `SECRET_KEY`, `DB_PASSWORD`, `REDIS_PASSWORD`, `REDIS_CACHE_PASSWORD`, `API_TOKEN_PEPPER_1` |
| `env/postgres.env` | `POSTGRES_PASSWORD` |
| `env/redis.env` | `REDIS_PASSWORD` |
| `env/redis-cache.env` | `REDIS_PASSWORD` |

> `SECRET_KEY` は50文字以上のランダムな文字列を設定してください。
> 生成例: `python3 -c "import secrets; print(secrets.token_urlsafe(60))"`

### 5. .env ファイルを作成

```bash
cp .env.example .env
```

`.env` を編集して `DATA_DIR` をデータを保存したいパスに変更します。

```bash
DATA_DIR=/your/path/to/data
```

### 6. データディレクトリを作成

```bash
mkdir -p data/{postgres,redis,redis-cache,media,reports,scripts}
```

### 7. 起動

```bash
docker compose up -d
```

初回起動時はDBマイグレーションのため数分かかります。

### 8. worker の起動

netbox コンテナが healthy になってから worker を起動します。

```bash
until docker inspect netbox-netbox-1 --format '{{.State.Health.Status}}' | grep -q "^healthy$"; do sleep 10; done
docker compose up -d netbox-worker
```

### 9. 初回ログイン後の設定

ログイン確認後、`docker-compose.override.yml` の以下の設定をセキュリティのため変更してください。

```yaml
environment:
  SKIP_SUPERUSER: "true"   # true に変更
  # SUPERUSER_PASSWORD の行を削除
```

## アクセス

| 項目 | 値 |
|---|---|
| URL | http://\<server-ip\>:8000 |
| 初期ユーザー名 | admin |
| 初期パスワード | admin（初回ログイン後に変更推奨） |

## 停止・削除

```bash
# 停止（データは保持）
docker compose down

# 停止してボリュームも削除
docker compose down -v
```

## 別環境への移行

`.env` の `DATA_DIR` を新しい環境のパスに変更し、`data/` ディレクトリごとコピーするだけで移行できます。

```bash
# 旧環境でデータをコピー
rsync -av /old/path/data/ user@new-server:/new/path/data/

# 新環境で .env を編集
DATA_DIR=/new/path/data
```

## 注意事項

- `.env`、`env/`、`data/` は `.gitignore` により除外されているため Push されません
- 実際の認証情報は `env/`（git 管理外）に置き、テンプレートのみ `env.example/`（git 管理対象）として管理します
- `env.example/` の `change-me` は実際の値ではないため、そのまま Push しても問題ありません

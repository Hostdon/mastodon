# Docker Compose での本番運用

Linux サーバーに Docker Engine と Docker Compose v2 を用意します。`web` と `sidekiq` はこのチェックアウトからビルドした同じイメージを使い、`streaming` も同じソースからビルドします。

## 新規インストール

リポジトリのルートで実行します。

```sh
umask 077
cp .env.production.compose.sample .env.production
openssl rand -hex 32
```

生成した値を `.env.production` の `DB_PASS` に設定します。空のデータディレクトリから PostgreSQL を初期化するにはパスワードが必要です。`LOCAL_DOMAIN` に公開ドメインを指定し、`SMTP_*` にメール配信サービスの接続情報を設定します。連合を開始した後も `LOCAL_DOMAIN` は同じ値を使い続けます。

```sh
docker compose --env-file .env.production build web streaming
docker compose --env-file .env.production run --rm --no-deps web bundle exec rails secret
docker compose --env-file .env.production run --rm --no-deps web bundle exec rails db:encryption:init
docker compose --env-file .env.production run --rm --no-deps web bundle exec rails mastodon:webpush:generate_vapid_key
```

出力された `SECRET_KEY_BASE` の値、暗号化キー、VAPID キーを `.env.production` の対応する項目に設定します。ローカルのアップロード先を作成し、データベースを初期化してからサービスを起動します。

```sh
mkdir -p public/system
docker compose --env-file .env.production run --rm --no-deps --user root web chown mastodon:mastodon /opt/mastodon/public/system
docker compose --env-file .env.production run --rm web bundle exec rails db:migrate:setup
docker compose --env-file .env.production up -d --wait
docker compose --env-file .env.production exec web bin/tootctl accounts create admin --email=you@example.com --confirmed --role=Owner
```

## HTTPS で公開

Docker ホスト上のリバースプロキシで TLS を終端し、`/api/v1/streaming` 以下を `127.0.0.1:4000` に、その他を `127.0.0.1:3000` に転送します。元の `Host` と `X-Forwarded-Proto` を渡し、ストリーミング側では WebSocket のアップグレードを有効にします。公開ドメインは `.env.production` の `LOCAL_DOMAIN` に合わせます。

Nginx では [dist/nginx.conf](../dist/nginx.conf) をベースに、`server_name`、証明書、`root` をサーバーに合わせます。`root` はチェックアウトの `public` ディレクトリを指定し、静的ファイル用の `location` ブロックにある `try_files $uri @mastodon;` を有効にします。これでコンテナ内のカスタムテーマやアセットにもアクセスできます。

```sh
curl -fsS https://example.com/health
curl -fsS https://example.com/api/v1/streaming/health
docker compose --env-file .env.production ps
```

## 日本語全文検索

Compose の `search` プロファイルに、`analysis-kuromoji` と `analysis-icu` を組み込んだ Elasticsearch が含まれます。有効にする場合は Docker ホストの `vm.max_map_count` を `1048576` 以上に設定し、再起動後も値が維持されるようにします。Elasticsearch は Compose 内部ネットワークで稼働します。 [Elasticsearch の仮想メモリ設定](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/vm-max-map-count)

`.env.production` で `ES_ENABLED=true` と `COMPOSE_PROFILES=search` を設定し、`ES_HOST=es` を指定します。既存の外部 Elasticsearch から切り替える場合は、`ES_USER`、`ES_PASS`、`ES_API_KEY` などの接続設定も見直します。

```sh
docker compose --env-file .env.production build es
docker compose --env-file .env.production up -d --wait es
docker compose --env-file .env.production run --rm web bin/tootctl search deploy
docker compose --env-file .env.production up -d --wait
```

## データの保存と更新

PostgreSQL、Redis、ローカルのアップロードはそれぞれ `./postgres14`、`./redis`、`./public/system` に保存します。Elasticsearch のインデックスは名前付きボリューム `elasticsearch` に保存され、Mastodon のデータベースから再作成できます。

旧 Compose から切り替える場合は、既存のデータディレクトリと `.env.production` を引き継ぎます。ドメイン、秘密鍵、暗号化キー、ストレージ設定は既存インスタンスの値を使います。

`DB_USER` と `DB_NAME` は既存の PostgreSQL ロールとデータベースに合わせます。従来の `trust` 認証で接続できていた場合は、`DB_PASS` を空欄または未設定のまま使えます。パスワード認証を使う場合は、`DB_PASS` をロールのパスワードに合わせます。`POSTGRES_*` の値は空のデータディレクトリを初期化する際に使われます。 [PostgreSQL 公式イメージの環境変数](https://hub.docker.com/_/postgres#environment-variables)

更新前に `.env.production` とアップロード先をバックアップし、PostgreSQL のダンプをリポジトリの外へ保存します。 [Mastodon のバックアップ手順](https://docs.joinmastodon.org/admin/backups/)

```sh
docker compose --env-file .env.production exec -T db sh -c 'pg_dump -Fc -U "$POSTGRES_USER" "$POSTGRES_DB"' > ../mastodon-before-upgrade.dump
```

更新するリビジョンをチェックアウトした後、イメージをビルドし、アプリを停止してデータベースをマイグレーションします。全文検索を有効にしていて検索インデックスの定義が変わった場合は `bin/tootctl search deploy` を再実行します。

```sh
docker compose --env-file .env.production build
docker compose --env-file .env.production stop web streaming sidekiq
docker compose --env-file .env.production run --rm web bundle exec rails db:migrate
docker compose --env-file .env.production up -d --wait
docker compose --env-file .env.production logs --tail=100 web streaming sidekiq
```

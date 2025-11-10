# WordPress on Docker Compose + Caddy (auto HTTPS)

## Quick Start
```bash
git clone <this-repo>
cd <repo>
cp .env.example .env
# ← .env を自分のドメイン/パスワードに編集
docker compose up -d
docker compose logs -f caddy

- DNS: Aレコード（@, www）をVPSのIPに向ける
- 初回のTLSが通らない時は acme_ca を staging にして検証可能（Caddyfile 冒頭）
- phpMyAdmin は 127.0.0.1:8080 で公開（SSHトンネルで利用）

## Structure
- docker-compose.yml – サービス定義（caddy / wp / db / phpmyadmin）
- caddy/Caddyfile – バーチャルホストとTLS設定
- php/uploads.ini – PHPアップロードサイズなど
- .env – コミット禁止。.env.example を参考に作成

Useful
- リロード: docker compose restart caddy
- ログ監視: docker compose logs -f caddy
- TLS確認: curl -I http://<domain> → 308, curl -I https://<domain>

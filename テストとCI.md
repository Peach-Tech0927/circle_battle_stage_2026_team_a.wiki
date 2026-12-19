# テストと CI

`main` 宛ての PR と `main` への push で CI が実行されます。

## ローカルでの確認

```sh
(cd frontend && npm ci && npm run typecheck && npm run build)
(cd frontend && npx playwright install chromium)
(cd backend && npm install --no-save --package-lock=false wrangler@4.172.1)
(cd backend && uv sync --locked && uv run --locked pytest)
(cd backend && uv run --locked python scripts/check_d1_migrations.py origin/main)
(cd frontend && npm run test:integration)
```

## 検証する内容

- フロントエンドの型チェックとビルド
- バックエンドの単体テスト
- D1 マイグレーション
- API と OpenAPI 定義
- Swagger UI と PWA
- 公開後の疎通確認スクリプト

## テスト用データ

マイグレーションテストでは空のローカル D1 を作成します。

Playwright は `backend/tests/seed.sql` を適用し、`127.0.0.1:8788` でテスト用 Worker を起動します。
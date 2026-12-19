# 定期実行と Web Push

## Cron Triggers

Worker の Cron は毎分実行されます。

主な処理は以下です。

- 日程調整の自動受付
- Discord 通知
- Google カレンダーへの予定登録

日時の判定には日本時間を使用します。

## 日程調整の自動受付

毎月10日09:05から19日23:59:59まで、翌月の調整回が未作成の場合に受付開始を試みます。

候補日時の除外日は `SCHEDULING_EXCLUDED_DATES` で管理します。

受付開始時点の候補日時と回答対象者は、調整回に保存されます。

## Web Push

現時点では Web Push 用の環境変数のひな形が用意されています。

実際の通知送信には、送信用 Worker と Service Binding の追加実装が必要です。

## 関連ファイル

- `backend/wrangler.jsonc`
- `backend/src/scheduled.py`
- `backend/.dev.vars.example`
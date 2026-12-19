# Discord 通知

Discord への通知は、Cron の定期処理から投稿されます。

## 対面活動の当日案内

日本時間10時から11時の間に、当日開催の確定済み活動を確認して通知を予約します。

投稿には参加・不参加のリアクションを付けます。開催日は5分ごとに参加人数を更新します。

## 日程調整の受付開始

調整回の作成時に受付開始通知を予約します。

- 日本時間12時までに開始した場合は当日12時
- 12時を過ぎて開始した場合は翌日12時

通知には回答画面へのリンクと回答締切を含めます。

## 関連ファイル

- `backend/src/scheduled.py`
- `services/activity_day_notifications.py`
- `services/activity_attendance.py`
- `services/scheduling_open_notifications.py`
- `services/discord_notifications.py`

## 通知の確認

送信状態と Discord のメッセージ ID は D1 の `discord_notifications` に保存されます。
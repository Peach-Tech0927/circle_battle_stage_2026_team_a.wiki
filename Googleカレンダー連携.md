<html>
<body>
<!--StartFragment--><h1><span>Google カレンダー連携</span></h1><p><span>活動の登録時に、共有 Google カレンダーへの予定登録を予約できます。</span></p><h2><span>登録の仕組み</span></h2><p><span>登録画面の「Googleカレンダーに登録する」は初期状態でオンです。</span></p><p><span>活動の掲載後、毎分の定期処理が開催日ごとに予定を作成します。</span></p><ul><li><p><span>時刻がある場合は日本時間で登録します</span></p></li><li><p><span>時刻がない場合は終日予定にします</span></p></li><li><p><span>タイトル、会場、活動詳細へのリンクを予定に含めます</span></p></li></ul><p><span>掲載後の変更や取り消しは、Google カレンダー側にも手動で反映してください。</span></p><h2><span>登録状況</span></h2><p><span>活動詳細の </span><code><span>google_calendar</span></code><span> に登録状況が含まれます。</span></p>
状態 | 意味
-- | --
null | 登録対象外
pending | 登録待ち
registered | 登録完了
failed | 登録失敗

<h2><span>再試行</span></h2><p><span>一時的な通信障害や利用制限では、間隔を延ばしながら再試行します。</span></p><p><span>失敗が確定した場合は、D1 の </span><code><span>calendar_event_syncs</span></code><span> と Workers のログで対象の開催日と理由を確認してください。</span></p><!--EndFragment-->
</body>
</html>
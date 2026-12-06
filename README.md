# お散歩猫まかせ（Pawlette）のお知らせ

アプリが起動時に読む `notice.json` を置いています（GitHub Pages で配信）。
URL: https://easis-software-312.github.io/pawlette-info/notice.json

**このファイルとURLは消したり移したりしないこと**（リリース済みの全バージョンがここを見ています）。
アプリは1日1回しか取得しないため、更新が届くまで最大1日かかります。

## 書き方

```json
{
  "min_version": "1.0.3",
  "update_message": "不具合修正のためバージョンアップが必要です。",
  "notices": [
    {
      "id": "2027-01-outage",
      "title": "障害のお知らせ",
      "body": "本文",
      "url": "https://example.com",
      "start": "2027-01-10T00:00:00+09:00",
      "end": "2027-01-20T00:00:00+09:00",
      "min_version": "1.0.0",
      "below_version": "1.0.5",
      "once": true
    }
  ]
}
```

- `min_version`：これより古いバージョンでは、閉じられない「アップデートのお願い」を出す（省略可）
- `update_message` / `update_url`：その本文とアップデート先（省略時は定型文・Google Play）
- `notices[].id`：表示済みかを覚えるID。新しいお知らせには必ず新しいIDを付ける
- `start` / `end`：表示期間（省略可、`end` の時刻ちょうどで終わる）
- `min_version`（以上）/ `below_version`（未満）：対象バージョン（省略可）
- `once`：`true`（省略時）は1度だけ、`false` は起動のたびに表示（サービス終了など）
- JSONが壊れているとアプリは無視する（以前に取得した内容を使う）ので、push 前に構文を確認すること

# OpenAI 使用料ダッシュボード

OpenAI Project 内のユーザーを学生として扱い、API キー所有者ごとの使用料を可視化する単一 HTML アプリです。日別の累積使用料グラフ、学生別の集計表、合計使用額、学生数、集計期間、最終更新時刻を確認できます。

## 主な機能

- Project に所属するユーザーと API キーを取得
- API キー所有者ごとの日別累積使用料を折れ線グラフで表示
- 学生別に名前、メールアドレス、API Key ID、最終利用、利用トークン数、累積使用額を表示
- Costs API のキー別実費が 0 の場合、Usage API のモデル別トークン数から概算費用を推定
- Admin Key、Project ID、開始日、API URL をブラウザのローカルストレージに保存
- サンプルデータ表示に対応

## 使い方

`index.html` をブラウザで開きます。

```bash
open index.html
```

画面左のフォームに次の値を入力して、「読み込み」を押してください。

- `Admin Key`: OpenAI Organization Admin API を利用できる管理者キー
- `Project ID`: 集計対象の Project ID
- `開始日`: 集計開始日
- `API URL`: 通常は `https://api.openai.com/v1`

設定は「保存」ボタンでローカルストレージに保存されます。保存済みの Admin Key だけを削除したい場合は「キー削除」を押してください。

## 使用する API

このダッシュボードは、入力された API URL を基準に次のエンドポイントへアクセスします。

- `GET /organization/projects/{project_id}/users`
- `GET /organization/projects/{project_id}/api_keys`
- `GET /organization/costs`
- `GET /organization/usage/completions`

Costs API は `bucket_width=1d`、Usage API は `bucket_width=1h` で取得します。どちらも `project_ids` で対象 Project に絞り込み、API キー ID 単位で集計します。

## 注意点

- Admin Key はブラウザのローカルストレージに保存されます。共有端末では保存しないか、利用後に「キー削除」を実行してください。
- ブラウザから OpenAI API へ直接アクセスできない環境では、CORS 制限により取得に失敗する場合があります。その場合は、同じパスとクエリを中継するローカルプロキシの URL を `API URL` に指定してください。
- 推定額は `index.html` 内に定義されたモデル料金表を使って計算されます。実際の請求額と差が出る可能性があります。
- 料金表はコード内の静的データです。OpenAI の価格改定やモデル追加があった場合は、`modelPrices` を更新してください。

## ファイル構成

```text
.
├── index.html
└── README.md
```

`index.html` だけで UI、スタイル、データ取得、集計、描画を完結しています。ビルド手順や追加依存関係はありません。

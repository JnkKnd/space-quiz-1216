# 宇宙探検クイズ

惑星、月面着陸、銀河などをテーマにした、日本語の全10問・四択クイズです。
回答ごとの正誤と解説、結果画面、回答の振り返り、再挑戦、ライト／ダークモードを備えています。
時間制限はなく、自分のペースで楽しめます。

HTML・CSS・JavaScript をすべて `index.html` にまとめた静的サイトです。
ビルド、パッケージのインストール、バックエンド、API キーは不要です。

## ローカルで実行する

リポジトリを取得し、`index.html` を JavaScript が有効な最新のブラウザーで開いてください。

HTTP 経由で確認したい場合は、Python 3 を用意し、リポジトリのルートで次を実行します。

```shell
python -m http.server 8000 --bind 127.0.0.1
```

ブラウザーで <http://127.0.0.1:8000/> を開きます。終了するにはターミナルで `Ctrl+C` を押してください。
環境によっては `python` の代わりに `python3` または `py -3` を使用します。

## GitHub Pages への公開

`.github/workflows/pages.yml` は、既定ブランチ `main` への push（PR のマージを含む）で実行されます。
PR の作成・更新だけでは実行されず、手動実行のトリガーもありません。
ビルドは不要なため、`index.html` だけを `_site` にコピーし、Pages 用アーティファクトとしてアップロードして公開します。
README やリポジトリ設定は公開ファイルに含めません。
画像などのファイルを追加する場合は、ワークフローのコピー対象も更新し、プロジェクトサイトのサブパスで動く相対 URL を使用してください。

### 管理者による事前設定

公開を承認した管理者は、マージ前に次を確認してください。この PR 自体は設定を変更しません。

1. リポジトリの **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定します。
2. **Settings → Actions → General** で Actions を有効にし、`actions/checkout@v4`、`actions/configure-pages@v5`、`actions/upload-pages-artifact@v3`、`actions/deploy-pages@v4` を組織・リポジトリのポリシーで許可します。
3. `GITHUB_TOKEN` に、ワークフローで指定した `contents: read` と、公開ジョブの `pages: write`・`id-token: write` を付与できることを確認します。個人アクセストークンや追加のシークレットは不要です。
4. `github-pages` 環境に承認ルールやブランチ制限がある場合は、`main` からの公開を許可し、必要な承認を行います。

マージ後のワークフローが成功すると、公開ジョブの環境リンクからサイトを開けます。
既定ブランチを変更した場合は、ワークフローの `on.push.branches` とこの説明も更新してください。

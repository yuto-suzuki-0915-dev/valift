# Valift

Webサイト制作・運用支援事業の公式サイトのデザインモック。

## 構成

- `public/index.html`: 最新のモック（HTML、CSS、JavaScript）
- `vercel.json`: Vercelの出力ディレクトリ
- `.gitignore`: ローカルの環境変数やVercel情報を除外

外部パッケージやビルドは不要です。HTMLファイルをブラウザで開いて確認できます。

## ローカルで確認

VS Codeでこのフォルダを開き、`public/index.html`を編集してください。
Pythonが利用できる場合は、プロジェクトのルートで以下を実行し、http://localhost:8000 にアクセスします。

```powershell
python -m http.server 8000 --directory public
```

## GitHub

GitHubで空の新規リポジトリ `valift` を作成し、そのURLを下記の実際の値に置き換えます。初期化用 README や .gitignore の自動追加は不要です。

```powershell
git init
git add .
git commit -m "Initial Valift website"
git branch -M main
git remote add origin https://github.com/YOUR-USER/valift.git
git push -u origin main
```

## Vercel

VercelのダッシュボードからGitHubリポジトリをインポートします。

- Framework Preset: Other
- Root Directory: ルート
- Build Command: 空欄（Overrideを有効にしてビルドをスキップ）
- Output Directory: public（vercel.jsonで指定済み）

公開前に屋号・連絡先・掲載内容を確認してください。制作事例は自主制作デモであり、受注実績を示すものではありません。

Vercel Hobbyは個人的または非商用利用に限定されているため、営業サイトの本番公開に使う場合は商用利用可能なプランを選択してください。有料契約はこのファイルに含まれません。

## 更新

```powershell
git add .
git commit -m "Update website"
git push
```

Git連携が設定されていれば、mainブランチへのプッシュで本番デプロイが起動します。

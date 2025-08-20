# 🚀 GitHub Pages セットアップガイド

## 📁 ファイル構成
作成されたファイル:
- `index.html` - メインアプリケーション  
- `README.md` - プロジェクト説明書
- `LICENSE` - MITライセンス
- `.gitignore` - Git除外設定

## 🏃‍♂️ GitHub Pagesで公開する手順

### ステップ1: GitHubリポジトリを作成
1. [GitHub](https://github.com) にログイン
2. 右上の「+」→「New repository」
3. **Repository name**: `english-camera-reader` (または任意の名前)
4. **Public** に設定 (GitHub Pages は Public が必要)
5. 「Create repository」をクリック

### ステップ2: ファイルをアップロード
1. 作成されたリポジトリページで「uploading an existing file」をクリック
2. 以下の4つのファイルをドラッグ&ドロップ:
   - `index.html`
   - `README.md` 
   - `LICENSE`
   - `.gitignore`
3. **Commit message**: `Initial commit: Add English Camera Reader app`
4. 「Commit changes」をクリック

### ステップ3: GitHub Pages を有効化
1. リポジトリの「Settings」タブをクリック
2. 左サイドバーの「Pages」をクリック
3. **Source** で「Deploy from a branch」を選択
4. **Branch** で「main」を選択
5. **Folder** で「/ (root)」を選択
6. 「Save」をクリック

### ステップ4: 公開URLを確認
- 数分後、以下のURLでアクセス可能:
  ```
  https://[あなたのユーザー名].github.io/[リポジトリ名]/
  ```
- 例: `https://username.github.io/english-camera-reader/`

## 📱 使用方法

### Pixel 8aでの動作確認
1. 公開されたURLをChromeで開く
2. 「📷 カメラ開始」をタップ
3. カメラ許可を与える
4. 「🔍 スキャン開始」をタップ
5. 英語の絵本にカメラを向ける
6. 認識された英語をタップして読み上げ確認

## 🔧 カスタマイズ

### アプリタイトルの変更
`index.html` の以下の部分を編集:
```html
<title>📚 えいご カメラ よみあげ - English Camera Reader</title>
<h1 class="text-4xl font-bold text-white mb-2">
    📚 えいご カメラ よみあげ
</h1>
```

### GitHubリンクの更新
`index.html` の以下の部分を自分のリポジトリURLに変更:
```html
<a href="https://github.com/[あなたのユーザー名]/[リポジトリ名]" class="github-corner"
```

## 🐛 トラブルシューティング

### GitHub Pages が表示されない
- **原因**: ビルド中またはキャッシュの問題
- **解決策**: 
  1. リポジトリの「Actions」タブでビルド状況確認
  2. 数分待ってから再度アクセス
  3. ブラウザのキャッシュクリア

### カメラが動作しない
- **原因**: HTTPS接続が必要
- **解決策**: GitHub Pages は自動的にHTTPS提供
- **確認**: URLが `https://` で始まっているか確認

### 404エラーが出る
- **原因**: ファイル名が間違っている
- **解決策**: メインファイル名が `index.html` であることを確認

## 📈 今後の改善

### 独自ドメインの設定
1. リポジトリの「Settings」→「Pages」
2. **Custom domain** に独自ドメインを入力
3. DNSレコードを設定

### 更新の反映
- `index.html` を編集してコミット
- 数分後に変更が反映

---

**🎉 これでPixel 8a対応の英語学習アプリが完成です！**
**GitHub Pages で世界中の子どもたちに提供できます。**

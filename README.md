# 📚 えいご カメラ よみあげ - English Camera Reader

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live%20Demo-brightgreen)](https://english-camera-reader.github.io/english-camera-reader/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Made for Kids](https://img.shields.io/badge/Made%20for-Kids%20Learning%20English-blue.svg)](https://github.com/english-camera-reader/english-camera-reader)

**🎯 シャッター不要！カメラを向けるだけで英語を自動認識・読み上げ**

子ども向けの英語絵本読み上げWebアプリケーションです。スマートフォンのカメラで絵本を撮影するだけで、自動的に英語を認識して、ネイティブな発音で読み上げます。

## ✨ 主な機能

### 🔄 自動連続スキャン
- **シャッター不要** - スキャンボタンを押すだけで3秒ごとに自動認識
- **無駄な写真なし** - カメラロールに写真が保存されません
- **子どもでも簡単** - 複雑な操作は一切不要

### 📱 モバイル最適化
- **Android Pixel 8a対応** - 段階的フォールバックでカメラ起動を保証
- **レスポンシブデザイン** - スマートフォン・タブレットに最適化
- **タッチフレンドリー** - 大きなボタンと直感的な操作

### 🔤 高精度OCR
- **Tesseract.js v5** - 最新の文字認識エンジン
- **英語特化** - 絵本の英語に最適化された認識精度
- **リアルタイム処理** - 素早い文字認識

### 🗣 インタラクティブ音声
- **個別単語読み上げ** - 単語をタップして発音確認
- **全文読み上げ** - まとめて読み上げ機能
- **速度調整** - 0.5倍速〜2倍速まで調整可能
- **ゆっくりモード** - ワンタップで0.7倍速

## 🚀 デモ

**ライブデモ**: https://english-camera-reader.github.io/english-camera-reader/

## 🛠 技術スタック

- **フロントエンド**: HTML5, CSS3, JavaScript (ES6+)
- **スタイリング**: Tailwind CSS
- **OCR**: Tesseract.js v5
- **音声合成**: Web Speech API
- **ブラウザAPI**: MediaDevices, Canvas, FileReader

## 📋 対応環境

### ✅ 推奨ブラウザ
- **Chrome 89+** (Android/PC)
- **Safari 14+** (iOS)
- **Firefox 87+**
- **Edge 89+**

### ⚙️ システム要件
- **HTTPS接続必須** (カメラアクセスのため)
- **カメラ搭載デバイス**
- **JavaScript有効**
- **インターネット接続** (初回読み込み時)

## 🏃‍♂️ クイックスタート

### 方法1: GitHub Pagesで即座に使用
1. **[ライブデモ](https://english-camera-reader.github.io/english-camera-reader/)** にアクセス
2. カメラの使用許可を与える
3. すぐに使用開始！

### 方法2: 自分のサーバーで運用
1. このリポジトリをクローンまたはダウンロード
```bash
git clone https://github.com/english-camera-reader/english-camera-reader.git
```

2. `index.html` をWebサーバーにアップロード

3. HTTPSでアクセス

## 📱 使い方

### 基本操作
1. **📷 カメラ開始** - カメラを起動
2. **🔍 スキャン開始** - 自動文字認識を開始  
3. **📖 絵本を撮影** - カメラを絵本に向ける
4. **🗣 単語をタップ** - 認識された単語をタップして発音確認

### 高度な機能
- **🐢 ゆっくり読む** - 0.7倍速で読み上げ
- **⚡ 速度調整** - スライダーで読み上げ速度を調整
- **📁 写真選択** - カメラが使えない場合の代替手段

## 🐛 トラブルシューティング

### カメラが起動しない場合

#### Android (Pixel 8aなど)
1. **Chrome設定**を確認
   ```
   設定 → サイトの設定 → カメラ → 該当サイト → 許可
   ```

2. **ページを再読み込み**

3. **デバッグパネル**を確認
   - 画面下部の緑色パネルでエラー詳細を確認

#### iOS (iPhone/iPad)
1. **Safari設定**を確認
   ```
   設定 → Safari → カメラ → 許可
   ```

2. **ブラウザの再起動**

### よくある問題

| 問題 | 原因 | 解決策 |
|------|------|--------|
| カメラ許可ダイアログが出ない | HTTP接続 | HTTPSに変更 |
| "カメラ非対応"表示 | 古いブラウザ | 最新版に更新 |
| OCRが遅い | ネットワーク速度 | Wi-Fi接続確認 |
| 音声が出ない | ミュート設定 | デバイス音量確認 |
| 文字認識精度が低い | 照明・角度 | 明るい場所で正面から撮影 |

## 🔧 開発・カスタマイズ

### ローカル開発
```bash
# リポジトリクローン
git clone https://github.com/english-camera-reader/english-camera-reader.git
cd english-camera-reader

# 簡易サーバー起動 (Python)
python -m http.server 8000

# HTTPS版 (カメラ機能テスト用)
# 自己署名証明書が必要
```

### カスタマイズ例

#### OCR言語の変更
```javascript
// 日本語に変更
this.ocrWorker = await Tesseract.createWorker('jpn');
```

#### 音声の調整
```javascript
// イギリス英語・音程調整
utterance.lang = 'en-GB';
utterance.pitch = 1.2;
```

#### カメラ解像度の調整
```javascript
// 高解像度設定
{
    video: {
        facingMode: 'environment',
        width: { ideal: 1920 },
        height: { ideal: 1080 }
    }
}
```

## 🗂 プロジェクト構成

```
english-camera-reader/
├── index.html          # メインアプリケーション
├── README.md          # このファイル
├── LICENSE           # MITライセンス
└── .gitignore        # Git除外設定
```

## 🚧 今後の予定

### 短期的改善
- [ ] OCR前の画像前処理 (コントラスト調整、ノイズ除去)
- [ ] 複数言語対応 (日本語、中国語等)
- [ ] オフライン対応 (Service Worker)
- [ ] PWA化 (インストール可能)

### 長期的機能
- [ ] 学習記録機能 (読んだ本の履歴)
- [ ] 辞書機能 (単語の意味表示)  
- [ ] 発音練習モード (録音・比較機能)
- [ ] ゲーミフィケーション (ポイント、バッジ)

## 🤝 コントリビューション

プルリクエストや Issue の報告を歓迎します！

### 開発に参加するには
1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

### バグ報告
- **デバッグパネル**の情報と共に Issue を作成してください
- デバイス情報 (機種、OS、ブラウザ) も記載してください

## 📄 ライセンス

このプロジェクトは MIT ライセンスの下で公開されています。詳細は [LICENSE](LICENSE) ファイルをご覧ください。

## 👥 開発者

**English Learning Support Project**
- 子どもの英語学習をサポートするオープンソースプロジェクト

## 🙏 謝辞

- [Tesseract.js](https://github.com/naptha/tesseract.js) - 優秀なOCRライブラリ
- [Tailwind CSS](https://tailwindcss.com) - 美しいスタイリング
- [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) - 音声合成機能

---

## 📞 サポート

問題が発生した場合は、[Issues](https://github.com/english-camera-reader/english-camera-reader/issues) でお知らせください。デバッグパネルの情報と共に報告いただけると、迅速に対応できます。

**Made with ❤️ for Kids Learning English**

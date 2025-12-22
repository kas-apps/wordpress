# 🛠️ Phase 1: 開発環境とテーマの基本構造

**最初の一歩を踏み出そう！**

## 🎯 このPhaseの目標

このPhaseを終えると、以下のことができるようになります：

- Local(by WP Engine)で開発環境を構築できる
- 最小構成のWordPressテーマを作成できる
- style.cssのテーマ情報を正しく記述できる
- functions.phpの基本的な役割を理解できる

---

## 📚 レッスン一覧

### Lesson 1: 開発環境のセットアップ

Local(by WP Engine)をインストールし、WordPressの開発環境を構築します。

- Localのインストール
- WordPressサイトの作成
- デバッグモードの有効化
- VS Codeの設定

👉 **[Lesson 1 を始める](lessons/01-environment-setup/README.md)**

---

### Lesson 2: テーマの基本構造

WordPressテーマに必要なファイルと、その役割を学びます。

- テーマディレクトリの作成
- 必須ファイル（style.css, index.php）
- functions.phpの役割
- テーマの有効化

👉 **[Lesson 2 を始める](lessons/02-theme-structure/README.md)**

---

### Lesson 3: style.cssとテーマ情報

style.cssにテーマ情報を正しく記述する方法を学びます。

- テーマヘッダーコメントの書き方
- 必須項目と任意項目
- テーマのスクリーンショット
- WordPress公式ディレクトリ対応

👉 **[Lesson 3 を始める](lessons/03-style-css/README.md)**

---

## 🤖 このPhaseでのバイブコーディング

### AIへの指示のポイント

Phase 1では、開発環境のセットアップがメインなので、AIへの指示は主に：

- **トラブルシューティング**：「Localでエラーが出ました。〇〇というメッセージです」
- **設定方法の確認**：「wp-config.phpでデバッグモードを有効にする方法を教えて」
- **最小構成テーマの作成**：「WordPressの最小構成テーマを作成してください」

### 生成コードのチェックポイント

Phase 1で特に確認すべきポイント：

**✅ style.css**

- [ ] Theme Name が設定されているか
- [ ] Text Domain が設定されているか
- [ ] ライセンス情報が含まれているか

**✅ functions.php**

- [ ] `defined('ABSPATH')` によるダイレクトアクセス防止があるか
- [ ] 関数名にテーマ固有のプレフィックスがあるか

---

## ✅ Phase 1 完了チェックリスト

Phase 1を終える前に、以下を確認しよう：

- [ ] Localがインストールされ、WordPressサイトが作成されている
- [ ] デバッグモードが有効になっている
- [ ] 自分で作成したテーマが有効化されている
- [ ] テーマがエラーなく表示される
- [ ] style.cssにテーマ情報が正しく記述されている
- [ ] functions.phpが正しく設定されている

---

## 🚀 次のステップ

Phase 1を完了したら、Phase 2でテンプレート階層とループを学ぼう！

👉 **[Phase 2: テンプレート階層とループへ進む](../phase2-templates/README.md)**

# 🎛️ Phase 5: カスタマイザーとブロックエディタ

**テーマをカスタマイズ可能にしよう！**

## 🎯 このPhaseの目標

このPhaseを終えると、以下のことができるようになります：

- テーマカスタマイザーでオプションを追加できる
- ブロックエディタに対応したテーマを作成できる
- theme.jsonでスタイル設定ができる
- ユーザーがテーマを柔軟にカスタマイズできる仕組みを提供できる

---

## 📚 レッスン一覧

### Lesson 1: Customizer API

カスタマイザーにオプションを追加する方法を学びます。

- Customizer APIの基本構造（セクション、設定、コントロール）
- カラーピッカー、テキスト、チェックボックスなどのコントロール
- 設定値の取得と表示
- **サニタイズ処理の重要性**

👉 **[Lesson 1 を始める](lessons/01-customizer-api/README.md)**

---

### Lesson 2: ブロックエディタ対応

Gutenbergエディタに対応する方法を学びます。

- ブロックエディタ用のテーマサポート
- エディタースタイルの追加
- ブロックパターンの登録
- ワイドブロックとフルワイドブロック

👉 **[Lesson 2 を始める](lessons/02-block-editor-support/README.md)**

---

### Lesson 3: theme.json

theme.jsonでテーマ設定を定義する方法を学びます。

- theme.jsonの基本構造
- カラーパレットの定義
- フォントサイズの設定
- レイアウト設定（contentSize, wideSize）
- CSS変数の活用

👉 **[Lesson 3 を始める](lessons/03-theme-json/README.md)**

---

## 🤖 このPhaseでのバイブコーディング

### AIへの指示のポイント

Phase 5では、カスタマイザーとブロックエディタ対応がメインになります：

- **カスタマイザー**：「ヘッダーの背景色を変更できるカスタマイザー設定を追加して。サニタイズ処理も含めて」
- **ブロックエディタ**：「ブロックエディタ対応のテーマサポートを追加して。align-wide、エディタースタイルも含めて」
- **theme.json**：「theme.jsonを作成して。プライマリカラーとセカンダリカラーのパレット、3つのフォントサイズを定義して」

### 生成コードのチェックポイント

Phase 5で特に確認すべきポイント：

**✅ Customizer API**
- [ ] customize_registerフックで登録されているか
- [ ] **sanitize_callbackが必ず設定されているか**（最重要！）
- [ ] 適切なサニタイズ関数が使われているか（sanitize_hex_color, sanitize_text_field等）
- [ ] get_theme_mod()で値を取得しているか

**✅ ブロックエディタ**
- [ ] add_theme_support()がafter_setup_themeフックで登録されているか
- [ ] align-wide、responsive-embedsがサポートされているか
- [ ] エディタースタイルが正しく読み込まれているか
- [ ] show_in_rest（カスタム投稿タイプで）がtrueになっているか

**✅ theme.json**
- [ ] $schemaとversionが正しく設定されているか
- [ ] カラーパレットのslugが適切か
- [ ] フォントサイズのslugが適切か

---

## ✅ Phase 5 完了チェックリスト

Phase 5を終える前に、以下を確認しよう：

- [ ] カスタマイザーにセクションと設定を追加できる
- [ ] **sanitize_callbackを必ず設定している**
- [ ] get_theme_mod()で設定値を取得できる
- [ ] ブロックエディタ用のテーマサポートを有効化できる
- [ ] theme.jsonでカラーパレットを定義できる

---

## 🚀 次のステップ

Phase 5を完了したら、Phase 6でカスタム投稿タイプを学ぼう！

👉 **[Phase 6: カスタム投稿タイプへ進む](../phase6-custom-post-types/README.md)**

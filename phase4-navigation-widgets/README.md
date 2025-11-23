# 🧭 Phase 4: ナビゲーションとウィジェット

**サイトの使いやすさを向上させよう！**

## 🎯 このPhaseの目標

このPhaseを終えると、以下のことができるようになります：

- カスタムメニューを登録・表示できる
- ウィジェットエリアを実装できる
- パンくずリストを作成できる
- アクセシビリティを意識したナビゲーションを実装できる

---

## 📚 レッスン一覧

### Lesson 1: カスタムメニュー

register_nav_menus()とwp_nav_menu()を学びます。

- メニュー位置の登録
- メニューの表示とオプション
- メニューのカスタマイズ
- アクセシビリティ対応（aria-label等）

👉 **[Lesson 1 を始める](lessons/01-custom-menus/README.md)**

---

### Lesson 2: ウィジェットエリア

register_sidebar()とdynamic_sidebar()を学びます。

- ウィジェットエリアの登録
- ウィジェットの表示
- HTML構造のカスタマイズ
- 条件付き表示

👉 **[Lesson 2 を始める](lessons/02-widget-areas/README.md)**

---

### Lesson 3: パンくずリスト

パンくずリストの実装方法を学びます。

- パンくずリストの役割とSEO効果
- シンプルなパンくずリストの実装
- 条件分岐による表示切り替え
- アクセシビリティ対応（aria-label, aria-current等）

👉 **[Lesson 3 を始める](lessons/03-breadcrumbs/README.md)**

---

## 🤖 このPhaseでのバイブコーディング

### AIへの指示のポイント

Phase 4では、ナビゲーション機能の実装がメインになります：

- **メニュー登録**：「functions.phpでヘッダーとフッターにメニュー位置を登録して。register_nav_menus()を使って」
- **メニュー表示**：「header.phpでプライマリメニューを表示して。wp_nav_menu()でcontainerはnav、aria-labelも付けて」
- **ウィジェット**：「サイドバーとフッター用のウィジェットエリアを登録して」
- **パンくずリスト**：「ページタイプに応じて表示が変わるパンくずリストを実装して。アクセシビリティ対応もお願い」

### 生成コードのチェックポイント

Phase 4で特に確認すべきポイント：

**✅ カスタムメニュー**
- [ ] register_nav_menus()がafter_setup_themeフックで登録されているか
- [ ] wp_nav_menu()のtheme_locationが正しく設定されているか
- [ ] fallback_cbがfalseに設定されているか（メニュー未設定時の挙動）
- [ ] aria-labelが設定されているか

**✅ ウィジェットエリア**
- [ ] register_sidebar()がwidgets_initフックで登録されているか
- [ ] before_widget/after_widgetのHTML構造が適切か
- [ ] is_active_sidebar()で存在確認をしているか

**✅ パンくずリスト**
- [ ] トップページでは表示しない処理があるか
- [ ] 各リンクがesc_url()でエスケープされているか
- [ ] aria-label、aria-currentが設定されているか
- [ ] テキストが翻訳可能（__(), _e()）になっているか

---

## ✅ Phase 4 完了チェックリスト

Phase 4を終える前に、以下を確認しよう：

- [ ] 複数のメニュー位置を登録できる
- [ ] wp_nav_menu()のオプションを理解している
- [ ] ウィジェットエリアを登録・表示できる
- [ ] パンくずリストを実装できる
- [ ] アクセシビリティ属性（aria-*）を適切に使用している

---

## 🚀 次のステップ

Phase 4を完了したら、Phase 5でカスタマイザーとブロックエディタを学ぼう！

👉 **[Phase 5: カスタマイザーとブロックエディタへ進む](../phase5-customizer-blocks/README.md)**

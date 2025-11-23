# ⚡ Phase 3: WordPress関数とフック

**WordPressのパワーを引き出そう！**

## 🎯 このPhaseの目標

このPhaseを終えると、以下のことができるようになります：

- 重要なWordPress関数を使いこなせる
- アクションフックとフィルターフックを理解できる
- アセット（CSS/JS）を正しく読み込める
- テーマサポート機能を実装できる

---

## 📚 レッスン一覧

### Lesson 1: WordPress関数

投稿・メディア・サイト情報に関する関数を学びます。

- 投稿関連関数（the_title, the_content, get_permalink等）
- メディア関連関数（the_post_thumbnail, wp_get_attachment_image等）
- サイト情報関数（bloginfo, home_url, get_template_directory_uri等）
- 条件分岐タグ（is_home, is_single, is_page等）

👉 **[Lesson 1 を始める](lessons/01-wordpress-functions/README.md)**

---

### Lesson 2: フック（アクション・フィルター）

WordPressの動作をカスタマイズする仕組みを学びます。

- アクションフックの仕組みと使い方
- フィルターフックの仕組みと使い方
- よく使うフック一覧
- 優先度と引数の数

👉 **[Lesson 2 を始める](lessons/02-hooks-actions-filters/README.md)**

---

### Lesson 3: アセットの読み込み

CSS/JavaScriptを正しく読み込む方法を学びます。

- wp_enqueue_style()でCSSを読み込む
- wp_enqueue_script()でJavaScriptを読み込む
- 依存関係とバージョン管理
- wp_localize_script()でPHPからJSに値を渡す

👉 **[Lesson 3 を始める](lessons/03-enqueue-scripts/README.md)**

---

### Lesson 4: テーマサポート

add_theme_support()でテーマの機能を有効化します。

- 主要なテーマサポート機能
- カスタムロゴの実装
- 投稿サムネイルのサポート
- カスタム画像サイズの追加

👉 **[Lesson 4 を始める](lessons/04-theme-support/README.md)**

---

## 🤖 このPhaseでのバイブコーディング

### AIへの指示のポイント

Phase 3では、functions.phpの実装がメインになります：

- **WordPress関数の使用**：「投稿日と著者名を表示するコードを書いて。適切なWordPress関数を使って」
- **フックの実装**：「after_setup_themeフックでテーマ機能をセットアップするコードを書いて」
- **アセット読み込み**：「wp_enqueue_scriptsフックでCSSとJavaScriptを読み込むコードを書いて」

### 生成コードのチェックポイント

Phase 3で特に確認すべきポイント：

**✅ WordPress関数**
- [ ] `the_*` と `get_*` の使い分けが正しいか
- [ ] `get_*` 関数の戻り値がエスケープされているか
- [ ] 条件分岐タグが適切に使われているか

**✅ フック**
- [ ] 適切なフックに登録されているか（after_setup_theme, wp_enqueue_scripts等）
- [ ] 関数名にテーマ固有のプレフィックスがあるか
- [ ] 優先度が適切か（必要な場合）

**✅ アセット読み込み**
- [ ] wp_enqueue_style/scriptを使っているか（直接linkやscriptタグを書いていないか）
- [ ] ハンドル名が一意か
- [ ] バージョン番号が設定されているか
- [ ] JavaScriptのフッター読み込み（第5引数がtrue）が適切か

**✅ テーマサポート**
- [ ] after_setup_themeフックで登録されているか
- [ ] 必要な機能がすべて有効化されているか

---

## ✅ Phase 3 完了チェックリスト

Phase 3を終える前に、以下を確認しよう：

- [ ] 投稿情報を表示するWordPress関数を使える
- [ ] the_*とget_*の違いを説明できる
- [ ] add_action()とadd_filter()の違いを説明できる
- [ ] wp_enqueue_style/scriptでアセットを正しく読み込める
- [ ] add_theme_support()で主要な機能を有効化できる
- [ ] 関数名にテーマ固有のプレフィックスを付けている

---

## 🚀 次のステップ

Phase 3を完了したら、Phase 4でナビゲーションとウィジェットを学ぼう！

👉 **[Phase 4: ナビゲーションとウィジェットへ進む](../phase4-navigation-widgets/README.md)**

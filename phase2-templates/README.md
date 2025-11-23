# 📄 Phase 2: テンプレート階層とループ

**WordPressの心臓部を理解しよう！**

## 🎯 このPhaseの目標

このPhaseを終えると、以下のことができるようになります：

- テンプレート階層の仕組みを理解できる
- header.php、footer.php、sidebar.phpを作成できる
- WordPressループを正しく実装できる
- get_template_part()でテンプレートを分割できる

---

## 📚 レッスン一覧

### Lesson 1: テンプレート階層

WordPressがどのテンプレートを使うか選ぶ仕組みを学びます。

- テンプレート階層とは
- 主要なテンプレートファイル
- フォールバックの仕組み

👉 **[Lesson 1 を始める](lessons/01-template-hierarchy/README.md)**

---

### Lesson 2: header.phpとfooter.php

共通パーツを分離して再利用する方法を学びます。

- header.phpの作成
- footer.phpの作成
- get_header()とget_footer()

👉 **[Lesson 2 を始める](lessons/02-header-footer/README.md)**

---

### Lesson 3: WordPressループ（The Loop）

投稿データを表示する基本的な仕組みを学びます。

- ループの基本構造
- have_posts()とthe_post()
- テンプレートタグの使い方

👉 **[Lesson 3 を始める](lessons/03-the-loop/README.md)**

---

### Lesson 4: テンプレートパーツ

get_template_part()を使ってテンプレートを分割する方法を学びます。

- テンプレートパーツの概念
- get_template_part()の使い方
- 再利用可能なコンポーネント

👉 **[Lesson 4 を始める](lessons/04-template-parts/README.md)**

---

## 🤖 このPhaseでのバイブコーディング

### AIへの指示のポイント

Phase 2では、テンプレートファイルの作成がメインなので：

- **テンプレート階層を意識した指示**：「single.phpを作成して」「archive.phpを作成して」
- **ループの実装**：「投稿一覧をループで表示するコードを書いて」
- **セキュリティ指示を必ず含める**：「出力は適切にエスケープして」

### 生成コードのチェックポイント

**✅ テンプレートファイル**
- [ ] 直接アクセス防止 `defined('ABSPATH')` がある
- [ ] `wp_head()` が `</head>` の前にある
- [ ] `wp_footer()` が `</body>` の前にある
- [ ] `language_attributes()` が `<html>` にある

**✅ ループ**
- [ ] `have_posts()` と `the_post()` が正しく使われている
- [ ] ループ内でエスケープ処理がされている
- [ ] 投稿がない場合の処理がある

---

## ✅ Phase 2 完了チェックリスト

- [ ] テンプレート階層を説明できる
- [ ] header.php、footer.phpが正しく動作する
- [ ] ループで投稿一覧を表示できる
- [ ] get_template_part()を使ってテンプレートを分割できる

---

## 🚀 次のステップ

Phase 2を完了したら、Phase 3でWordPress関数とフックを学ぼう！

👉 **[Phase 3: WordPress関数とフックへ進む](../phase3-functions-hooks/README.md)**

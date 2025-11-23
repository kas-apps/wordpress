# 💪 Lesson 1 演習: テンプレート階層

## 📝 基礎編

### 演習 1-1: テンプレート階層の理解

**課題**：以下のURLにアクセスしたとき、WordPressがどのテンプレートを探すか、優先順位で答えてください。

1. `https://example.com/2024/01/hello-world/`（投稿のスラッグ: hello-world）
2. `https://example.com/category/news/`（カテゴリスラッグ: news, ID: 3）
3. `https://example.com/about/`（固定ページスラッグ: about, ID: 10）

---

### 演習 1-2: single.phpの作成

**課題**：個別投稿ページ用のsingle.phpを作成してください。

**要件**：
- 投稿タイトル
- 投稿日
- アイキャッチ画像（あれば）
- 本文
- 適切なエスケープ処理

---

### 演習 1-3: 404.phpの作成

**課題**：404エラーページを作成してください。

**要件**：
- エラーメッセージ
- 検索フォーム
- トップページへのリンク

---

## 🚀 応用編

### 演習 1-4: カテゴリ別テンプレート

**課題**：「news」カテゴリ専用のテンプレートを作成してください。

**ヒント**：ファイル名は `category-news.php`

---

## 🔒 セキュリティチャレンジ

### 演習 1-5: 脆弱なコードの修正

**課題**：以下のsingle.phpの問題点を指摘し、修正してください。

```php
<?php get_header(); ?>
<article>
    <h1><?php echo $post->post_title; ?></h1>
    <p>投稿日: <?php echo $post->post_date; ?></p>
    <div><?php echo $post->post_content; ?></div>
</article>
<?php get_footer(); ?>
```

---

## 📖 解答例

👉 **[解答例を見る](solutions/README.md)**

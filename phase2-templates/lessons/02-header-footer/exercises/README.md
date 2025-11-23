# 💪 Lesson 2 演習: header.phpとfooter.php

## 📝 基礎編

### 演習 2-1: header.phpの作成

**課題**：基本的なheader.phpを作成してください。

**要件**：
- DOCTYPE宣言
- language_attributes()
- wp_head()
- サイトタイトル
- メインナビゲーション

---

### 演習 2-2: footer.phpの作成

**課題**：基本的なfooter.phpを作成してください。

**要件**：
- コピーライト表示（年を動的に）
- wp_footer()
- 閉じタグ

---

### 演習 2-3: 穴埋め問題

**課題**：`???` を埋めてください。

```php
<!DOCTYPE html>
<html <?php ???(); ?>>
<head>
    <meta charset="<?php ???('charset'); ?>">
    <?php ???(); ?>
</head>
<body <?php ???(); ?>>
<?php ???(); ?>
```

---

## 🔒 セキュリティチャレンジ

### 演習 2-4: 脆弱なコードの修正

```php
<a href="<?php echo home_url(); ?>">
    <?php echo get_bloginfo('name'); ?>
</a>
```

問題点を指摘し、修正してください。

---

## 📖 解答例

👉 **[解答例を見る](solutions/README.md)**

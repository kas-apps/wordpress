# 📖 Lesson 3 解答例: カスタムフィールド

## 演習 3-1: カスタムフィールドの表示

```php
<?php
$project_url = get_post_meta(get_the_ID(), 'project_url', true);
if ($project_url) :
?>
    <a href="<?php echo esc_url($project_url); ?>" target="_blank" rel="noopener noreferrer">
        <?php esc_html_e('プロジェクトを見る', 'my-theme'); ?>
    </a>
<?php endif; ?>
```

---

## 🔒 演習 3-2: 脆弱なコードの修正

### 問題点

- テキストがエスケープされていない（XSS脆弱性）
- URLがエスケープされていない

### 修正後

```php
<?php
$description = get_post_meta(get_the_ID(), 'description', true);
$link = get_post_meta(get_the_ID(), 'link', true);
?>

<?php if ($description) : ?>
    <p><?php echo esc_html($description); ?></p>
<?php endif; ?>

<?php if ($link) : ?>
    <a href="<?php echo esc_url($link); ?>">
        <?php esc_html_e('Link', 'my-theme'); ?>
    </a>
<?php endif; ?>
```

### エスケープ関数の使い分け

| コンテキスト | 関数 |
|-------------|------|
| HTMLテキスト | `esc_html()` |
| HTML属性 | `esc_attr()` |
| URL | `esc_url()` |
| JavaScript | `esc_js()` |

# 📖 Lesson 1 解答例: エスケープとサニタイズ

## 演習 1-1: エスケープ関数の選択

1. `<p><?php echo esc_html($name); ?></p>` → HTMLテキスト
2. `<a href="<?php echo esc_url($url); ?>">` → URL
3. `<div class="<?php echo esc_attr($class); ?>">` → HTML属性

---

## 演習 1-2: サニタイズ関数の選択

1. メールアドレス → `sanitize_email()`
2. 投稿ID（整数） → `absint()`
3. テキストフィールド → `sanitize_text_field()`

---

## 🔒 演習 1-3: 脆弱なコードの修正

### 問題点

- GETパラメータがサニタイズされていない
- 出力がエスケープされていない
- XSS脆弱性が存在

### 修正後

```php
<?php
// サニタイズ
$name = isset($_GET['name']) ? sanitize_text_field(wp_unslash($_GET['name'])) : '';
$url = isset($_GET['url']) ? esc_url_raw($_GET['url']) : '';
?>

<?php if ($name) : ?>
    <h1><?php echo esc_html($name); ?></h1>
<?php endif; ?>

<?php if ($url) : ?>
    <a href="<?php echo esc_url($url); ?>">
        <?php esc_html_e('Link', 'my-theme'); ?>
    </a>
<?php endif; ?>
```

### ポイント

| 処理 | 説明 |
|------|------|
| `isset()` | 変数が存在するか確認 |
| `wp_unslash()` | マジッククォートを除去 |
| `sanitize_text_field()` | テキストをサニタイズ |
| `esc_url_raw()` | URL保存用のサニタイズ |
| `esc_html()` | HTML出力用のエスケープ |
| `esc_url()` | URL出力用のエスケープ |

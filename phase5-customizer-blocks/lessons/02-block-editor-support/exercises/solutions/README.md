# 📖 Lesson 2 解答例: ブロックエディタ対応

## 演習 2-1: テーマサポート

```php
function my_theme_setup() {
    add_theme_support('align-wide');
    add_theme_support('responsive-embeds');
    add_theme_support('editor-styles');
    add_theme_support('wp-block-styles');
}
add_action('after_setup_theme', 'my_theme_setup');
```

---

## 演習 2-2: エディタースタイル

**functions.php**

```php
function my_theme_setup() {
    add_theme_support('editor-styles');
    add_editor_style('assets/css/editor-style.css');
}
add_action('after_setup_theme', 'my_theme_setup');
```

**assets/css/editor-style.css**

```css
.editor-styles-wrapper {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #333;
}

.editor-styles-wrapper h1,
.editor-styles-wrapper h2,
.editor-styles-wrapper h3 {
    font-weight: 700;
    line-height: 1.2;
}

.editor-styles-wrapper a {
    color: #0073aa;
}
```

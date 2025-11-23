# 📖 Lesson 2 解答例: フック

## 演習 2-1: アクションフック

```php
function my_theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');
    add_theme_support('html5', array('search-form', 'comment-form'));
}
add_action('after_setup_theme', 'my_theme_setup');
```

---

## 演習 2-2: フィルターフック

```php
function my_theme_excerpt_length($length) {
    return 25;
}
add_filter('excerpt_length', 'my_theme_excerpt_length');

function my_theme_excerpt_more($more) {
    return '...';
}
add_filter('excerpt_more', 'my_theme_excerpt_more');
```

---

## 演習 2-3: body_classフィルター

```php
function my_theme_body_class($classes) {
    if (is_user_logged_in()) {
        $classes[] = 'logged-in-user';
    }
    return $classes;
}
add_filter('body_class', 'my_theme_body_class');
```

---

## 🔒 演習 2-4: 安全なフィルター実装

### 問題点

- `get_permalink()` がエスケープされていない
- テキストが翻訳可能になっていない

### 修正後

```php
function my_theme_excerpt_more($more) {
    return sprintf(
        '... <a href="%s">%s</a>',
        esc_url(get_permalink()),
        esc_html__('Read more', 'my-theme')
    );
}
add_filter('excerpt_more', 'my_theme_excerpt_more');
```

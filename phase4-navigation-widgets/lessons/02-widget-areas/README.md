# 🧭 Lesson 2: ウィジェットエリア

## 🎯 このレッスンの目標

- register_sidebar()でウィジェットエリアを登録できる
- dynamic_sidebar()でウィジェットを表示できる
- ウィジェットのHTML構造をカスタマイズできる

---

## 📖 基礎知識（What）

### ウィジェットエリアの登録

```php
function my_theme_widgets_init() {
    register_sidebar(array(
        'name'          => __('Sidebar', 'my-theme'),
        'id'            => 'sidebar-1',
        'description'   => __('サイドバーのウィジェットエリア', 'my-theme'),
        'before_widget' => '<div id="%1$s" class="widget %2$s">',
        'after_widget'  => '</div>',
        'before_title'  => '<h3 class="widget-title">',
        'after_title'   => '</h3>',
    ));

    register_sidebar(array(
        'name'          => __('Footer Widget Area', 'my-theme'),
        'id'            => 'footer-1',
        'description'   => __('フッターのウィジェットエリア', 'my-theme'),
        'before_widget' => '<div id="%1$s" class="widget %2$s">',
        'after_widget'  => '</div>',
        'before_title'  => '<h4 class="widget-title">',
        'after_title'   => '</h4>',
    ));
}
add_action('widgets_init', 'my_theme_widgets_init');
```

### ウィジェットの表示

```php
// sidebar.php
<?php if (is_active_sidebar('sidebar-1')) : ?>
    <aside class="widget-area" role="complementary">
        <?php dynamic_sidebar('sidebar-1'); ?>
    </aside>
<?php endif; ?>
```

---

## 💻 実践（How）

### sidebar.php

```php
<?php
/**
 * サイドバーテンプレート
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}

if (!is_active_sidebar('sidebar-1')) {
    return;
}
?>

<aside id="secondary" class="widget-area" role="complementary" aria-label="<?php esc_attr_e('Sidebar', 'my-theme'); ?>">
    <?php dynamic_sidebar('sidebar-1'); ?>
</aside>
```

### footer.phpでのウィジェット表示

```php
<?php if (is_active_sidebar('footer-1')) : ?>
    <div class="footer-widgets">
        <?php dynamic_sidebar('footer-1'); ?>
    </div>
<?php endif; ?>
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `register_sidebar()` でウィジェットエリアを登録
- ✅ `widgets_init` フックで登録
- ✅ `is_active_sidebar()` でウィジェット有無を確認
- ✅ `dynamic_sidebar()` でウィジェットを表示

### 次のレッスン

👉 **[Lesson 3: パンくずリストへ](../03-breadcrumbs/README.md)**

# 📖 Lesson 1 解答例: カスタムメニュー

## 演習 1-1: メニュー位置の登録

```php
function my_theme_setup() {
    register_nav_menus(array(
        'primary' => __('Primary Menu', 'my-theme'),
        'footer'  => __('Footer Menu', 'my-theme'),
    ));
}
add_action('after_setup_theme', 'my_theme_setup');
```

---

## 演習 1-2: メニューの表示

```php
<header class="site-header">
    <?php if (has_nav_menu('primary')) : ?>
        <nav class="main-navigation" aria-label="<?php esc_attr_e('Primary Menu', 'my-theme'); ?>">
            <?php
            wp_nav_menu(array(
                'theme_location' => 'primary',
                'menu_class'     => 'primary-menu',
                'container'      => false,
                'fallback_cb'    => false,
            ));
            ?>
        </nav>
    <?php endif; ?>
</header>
```

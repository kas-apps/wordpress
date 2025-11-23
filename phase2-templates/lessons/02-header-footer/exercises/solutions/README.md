# 📖 Lesson 2 解答例: header.phpとfooter.php

## 演習 2-1: header.phpの作成

```php
<?php
/**
 * ヘッダーテンプレート
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}
?>
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
    <meta charset="<?php bloginfo('charset'); ?>">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <?php wp_head(); ?>
</head>
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>

<header class="site-header">
    <h1 class="site-title">
        <a href="<?php echo esc_url(home_url('/')); ?>">
            <?php bloginfo('name'); ?>
        </a>
    </h1>

    <nav class="main-navigation">
        <?php
        wp_nav_menu(array(
            'theme_location' => 'primary',
            'menu_class'     => 'primary-menu',
            'fallback_cb'    => false,
        ));
        ?>
    </nav>
</header>

<main class="site-content">
```

---

## 演習 2-2: footer.phpの作成

```php
<?php
/**
 * フッターテンプレート
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}
?>
</main><!-- .site-content -->

<footer class="site-footer">
    <p>&copy; <?php echo esc_html(date('Y')); ?> <?php bloginfo('name'); ?></p>
</footer>

<?php wp_footer(); ?>
</body>
</html>
```

---

## 演習 2-3: 穴埋め問題

```php
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
    <meta charset="<?php bloginfo('charset'); ?>">
    <?php wp_head(); ?>
</head>
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>
```

---

## 🔒 演習 2-4: 脆弱なコードの修正

### 問題点

- `home_url()` がエスケープされていない
- URL出力には `esc_url()` が必要

### 修正後

```php
<a href="<?php echo esc_url(home_url('/')); ?>">
    <?php bloginfo('name'); ?>
</a>
```

**ポイント**：
- `bloginfo('name')` は内部でエスケープされているのでそのままでOK
- URLは必ず `esc_url()` でエスケープ

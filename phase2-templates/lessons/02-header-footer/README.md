# 📄 Lesson 2: header.phpとfooter.php

## 🎯 このレッスンの目標

- header.phpとfooter.phpの役割を理解できる
- get_header()とget_footer()を使えるようになる
- 共通パーツを効率的に管理できる

---

## 📖 基礎知識（What）

### なぜ分割するのか

すべてのページで共通するヘッダーとフッターを1つのファイルで管理：

```text
変更前: 5つのテンプレートそれぞれにヘッダーコード
変更後: header.php 1ファイルを修正するだけ
```

### header.phpに含めるもの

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
    <div class="site-branding">
        <?php if (has_custom_logo()) : ?>
            <?php the_custom_logo(); ?>
        <?php else : ?>
            <h1 class="site-title">
                <a href="<?php echo esc_url(home_url('/')); ?>">
                    <?php bloginfo('name'); ?>
                </a>
            </h1>
        <?php endif; ?>
    </div>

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

<div class="site-content">
```

### footer.phpに含めるもの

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
</div><!-- .site-content -->

<footer class="site-footer">
    <div class="footer-widgets">
        <?php if (is_active_sidebar('footer-1')) : ?>
            <?php dynamic_sidebar('footer-1'); ?>
        <?php endif; ?>
    </div>

    <div class="site-info">
        <p>&copy; <?php echo esc_html(date('Y')); ?> <?php bloginfo('name'); ?></p>
    </div>
</footer>

<?php wp_footer(); ?>
</body>
</html>
```

### 使い方

```php
<?php
// テンプレートファイル（例: single.php）

get_header(); // header.php を読み込む
?>

<main class="site-main">
    <!-- コンテンツ -->
</main>

<?php
get_sidebar(); // sidebar.php を読み込む
get_footer();  // footer.php を読み込む
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressテーマのheader.phpを作成してください。
以下を含めてください：
- DOCTYPE宣言とhtml開始タグ（language_attributes()使用）
- meta charset（bloginfo('charset')使用）
- viewport meta
- wp_head()
- body_class()とwp_body_open()
- サイトタイトル（home_url()でリンク）
- プライマリメニュー（wp_nav_menu()使用）
- 直接アクセス防止
- 適切なエスケープ処理」
```

### チェックポイント

**✅ header.php**
- [ ] `<!DOCTYPE html>` がある
- [ ] `language_attributes()` が `<html>` にある
- [ ] `bloginfo('charset')` がある
- [ ] `wp_head()` が `</head>` の直前にある
- [ ] `body_class()` が `<body>` にある
- [ ] `wp_body_open()` が `<body>` の直後にある

**✅ footer.php**
- [ ] `wp_footer()` が `</body>` の直前にある
- [ ] `</body></html>` で終わっている

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

- ✅ **header.php** - `<!DOCTYPE>` から `<body>` 直後まで
- ✅ **footer.php** - フッターから `</html>` まで
- ✅ **get_header()** と **get_footer()** で読み込む
- ✅ **wp_head()** と **wp_footer()** は必須

### 次のレッスン

👉 **[Lesson 3: WordPressループへ](../03-the-loop/README.md)**

# 📖 Lesson 2 解答例: テーマの基本構造

## 演習 2-1: 最小構成テーマの作成

### style.css

```css
/*
Theme Name: Minimal Theme
Author: Your Name
Description: 最小構成のWordPressテーマ
Version: 1.0.0
License: GNU General Public License v2 or later
Text Domain: minimal-theme
*/
```

### index.php

```php
<?php
/**
 * メインテンプレートファイル
 *
 * @package Minimal_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}
?>
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
    <meta charset="<?php bloginfo('charset'); ?>">
    <?php wp_head(); ?>
</head>
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>
    <h1>Hello WordPress!</h1>
<?php wp_footer(); ?>
</body>
</html>
```

---

## 演習 2-2: functions.phpの追加

### functions.php

```php
<?php
/**
 * Minimal Theme functions and definitions
 *
 * @package Minimal_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

/**
 * テーマのセットアップ
 */
function minimal_theme_setup() {
    // タイトルタグの自動出力
    add_theme_support('title-tag');

    // 投稿サムネイルのサポート
    add_theme_support('post-thumbnails');
}
add_action('after_setup_theme', 'minimal_theme_setup');
```

---

## 演習 2-3: コードの穴埋め

### 解答

```php
<?php
// 直接アクセス防止
if (!defined('ABSPATH')) {  // ← ABSPATH
    exit;
}

function minimal_theme_setup() {
    // タイトルタグの自動出力
    add_theme_support('title-tag');  // ← title-tag

    // 投稿サムネイルのサポート
    add_theme_support('post-thumbnails');  // ← post-thumbnails
}
add_action('after_setup_theme', 'minimal_theme_setup');  // ← after_setup_theme
```

---

## 演習 2-4: ナビゲーションメニューの登録

### functions.php（追加部分）

```php
<?php
// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

/**
 * テーマのセットアップ
 */
function minimal_theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');

    // ナビゲーションメニューの登録
    register_nav_menus(array(
        'header-menu' => __('ヘッダーメニュー', 'minimal-theme'),
        'footer-menu' => __('フッターメニュー', 'minimal-theme'),
    ));
}
add_action('after_setup_theme', 'minimal_theme_setup');
```

---

## 演習 2-5: スタイルシートの読み込み

### functions.php（追加部分）

```php
/**
 * スタイルシートとスクリプトの読み込み
 */
function minimal_theme_scripts() {
    // メインスタイルシートを読み込む
    wp_enqueue_style(
        'minimal-theme-style',          // ハンドル名
        get_stylesheet_uri(),           // style.cssのURL
        array(),                        // 依存関係（なし）
        wp_get_theme()->get('Version')  // テーマのバージョン
    );
}
add_action('wp_enqueue_scripts', 'minimal_theme_scripts');
```

---

## 🔒 演習 2-6: 脆弱なコードの修正

### 問題点

1. **直接アクセス防止がない**
2. **wp_head() と wp_footer() がない**
3. **language_attributes() がない**
4. **bloginfo('charset') がない**
5. **body_class() がない**
6. **wp_body_open() がない**
7. **get_permalink() がエスケープされていない**
8. **$_GET['message'] が危険**（XSS脆弱性）

### 修正後のコード

```php
<?php
/**
 * メインテンプレートファイル
 *
 * @package Minimal_Theme
 */

// 直接アクセス防止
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

<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post(); ?>
        <h2>
            <a href="<?php echo esc_url(get_permalink()); ?>">
                <?php the_title(); ?>
            </a>
        </h2>

        <?php
        // ユーザー入力は必ずサニタイズとエスケープ
        // ただし、GETパラメータを直接表示するのは本来避けるべき
        if (isset($_GET['message'])) {
            $message = sanitize_text_field(wp_unslash($_GET['message']));
            echo '<p>' . esc_html($message) . '</p>';
        }
        ?>

    <?php endwhile; ?>
<?php endif; ?>

<?php wp_footer(); ?>
</body>
</html>
```

### セキュリティのポイント

| 問題 | 対策 |
|------|------|
| 直接アクセス | `defined('ABSPATH')` チェック |
| XSS | `esc_url()`, `esc_html()` でエスケープ |
| ユーザー入力 | `sanitize_text_field()` でサニタイズ |
| スラッシュ | `wp_unslash()` で処理 |

---

## 演習 2-7: functions.phpのセキュリティ

### 問題点

1. **直接アクセス防止がない**
2. **関数名が汎用的すぎる**（`setup`, `scripts` は衝突の可能性が高い）
3. **テーマ固有のプレフィックスがない**

### 修正後のコード

```php
<?php
/**
 * Minimal Theme functions and definitions
 *
 * @package Minimal_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

/**
 * テーマのセットアップ
 *
 * @return void
 */
function minimal_theme_setup() {  // ← プレフィックス追加
    add_theme_support('title-tag');
}
add_action('after_setup_theme', 'minimal_theme_setup');

/**
 * スタイルとスクリプトの読み込み
 *
 * @return void
 */
function minimal_theme_scripts() {  // ← プレフィックス追加
    wp_enqueue_style(
        'minimal-theme-style',
        get_stylesheet_uri(),
        array(),
        wp_get_theme()->get('Version')
    );
}
add_action('wp_enqueue_scripts', 'minimal_theme_scripts');
```

---

## 🏆 演習 2-8: 完全なテーマ構造

### style.css

```css
/*
Theme Name: My Complete Theme
Author: Your Name
Description: 完全な構成のWordPressテーマ
Version: 1.0.0
License: GNU General Public License v2 or later
Text Domain: my-complete-theme
*/

* {
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
}

.site-header {
    background: #0073aa;
    color: #fff;
    padding: 20px;
}

.site-title {
    margin: 0;
}

.site-title a {
    color: #fff;
    text-decoration: none;
}

.site-main {
    display: flex;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
    gap: 30px;
}

.content-area {
    flex: 1;
}

.widget-area {
    width: 300px;
}

.site-footer {
    background: #23282d;
    color: #fff;
    padding: 20px;
    text-align: center;
}
```

### functions.php

```php
<?php
/**
 * My Complete Theme functions and definitions
 *
 * @package My_Complete_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

/**
 * テーマのセットアップ
 */
function my_complete_theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');
    add_theme_support('html5', array(
        'search-form',
        'comment-form',
        'comment-list',
        'gallery',
        'caption',
    ));

    register_nav_menus(array(
        'primary' => __('Primary Menu', 'my-complete-theme'),
        'footer'  => __('Footer Menu', 'my-complete-theme'),
    ));
}
add_action('after_setup_theme', 'my_complete_theme_setup');

/**
 * ウィジェットエリアの登録
 */
function my_complete_theme_widgets_init() {
    register_sidebar(array(
        'name'          => __('Sidebar', 'my-complete-theme'),
        'id'            => 'sidebar-1',
        'description'   => __('サイドバーのウィジェットエリア', 'my-complete-theme'),
        'before_widget' => '<div id="%1$s" class="widget %2$s">',
        'after_widget'  => '</div>',
        'before_title'  => '<h3 class="widget-title">',
        'after_title'   => '</h3>',
    ));
}
add_action('widgets_init', 'my_complete_theme_widgets_init');

/**
 * スタイルとスクリプトの読み込み
 */
function my_complete_theme_scripts() {
    wp_enqueue_style(
        'my-complete-theme-style',
        get_stylesheet_uri(),
        array(),
        wp_get_theme()->get('Version')
    );
}
add_action('wp_enqueue_scripts', 'my_complete_theme_scripts');
```

### header.php

```php
<?php
/**
 * ヘッダーテンプレート
 *
 * @package My_Complete_Theme
 */

// 直接アクセス防止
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
    <?php
    wp_nav_menu(array(
        'theme_location' => 'primary',
        'menu_class'     => 'primary-menu',
        'fallback_cb'    => false,
    ));
    ?>
</header>

<div class="site-main">
    <main class="content-area">
```

### footer.php

```php
<?php
/**
 * フッターテンプレート
 *
 * @package My_Complete_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}
?>
    </main><!-- .content-area -->

    <?php get_sidebar(); ?>

</div><!-- .site-main -->

<footer class="site-footer">
    <p>&copy; <?php echo esc_html(date('Y')); ?> <?php bloginfo('name'); ?></p>
    <?php
    wp_nav_menu(array(
        'theme_location' => 'footer',
        'menu_class'     => 'footer-menu',
        'fallback_cb'    => false,
        'depth'          => 1,
    ));
    ?>
</footer>

<?php wp_footer(); ?>
</body>
</html>
```

### sidebar.php

```php
<?php
/**
 * サイドバーテンプレート
 *
 * @package My_Complete_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

if (!is_active_sidebar('sidebar-1')) {
    return;
}
?>

<aside class="widget-area">
    <?php dynamic_sidebar('sidebar-1'); ?>
</aside>
```

### index.php

```php
<?php
/**
 * メインテンプレートファイル
 *
 * @package My_Complete_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post(); ?>
        <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
            <h2 class="entry-title">
                <a href="<?php the_permalink(); ?>">
                    <?php the_title(); ?>
                </a>
            </h2>
            <div class="entry-content">
                <?php the_excerpt(); ?>
            </div>
        </article>
    <?php endwhile; ?>

    <?php the_posts_navigation(); ?>

<?php else : ?>
    <p><?php esc_html_e('投稿が見つかりませんでした。', 'my-complete-theme'); ?></p>
<?php endif; ?>

<?php get_footer(); ?>
```

---

## 💡 学習のポイント

### テンプレートパーツの分割

```php
// header.phpを読み込む
get_header();

// footer.phpを読み込む
get_footer();

// sidebar.phpを読み込む
get_sidebar();
```

### なぜ分割するのか

1. **再利用性** - 同じコードを複数のテンプレートで使える
2. **保守性** - ヘッダーを変更するとき、1ファイルだけ編集すればOK
3. **可読性** - ファイルが小さくなり、コードが読みやすい

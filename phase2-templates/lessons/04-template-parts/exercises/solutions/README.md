# 📖 Lesson 4 解答例: テンプレートパーツ

## 演習 4-1: テンプレートパーツの作成

**template-parts/content.php**

```php
<?php
/**
 * 投稿表示用テンプレートパーツ
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}
?>

<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
    <header class="entry-header">
        <?php
        if (is_singular()) :
            the_title('<h1 class="entry-title">', '</h1>');
        else :
            the_title('<h2 class="entry-title"><a href="' . esc_url(get_permalink()) . '">', '</a></h2>');
        endif;
        ?>

        <time class="entry-date" datetime="<?php echo esc_attr(get_the_date('c')); ?>">
            <?php echo esc_html(get_the_date()); ?>
        </time>
    </header>

    <div class="entry-content">
        <?php
        if (is_singular()) :
            the_content();
        else :
            the_excerpt();
        endif;
        ?>
    </div>
</article>
```

---

## 演習 4-2: テンプレートパーツの呼び出し

**index.php**

```php
<?php
if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main">
    <?php if (have_posts()) : ?>
        <?php while (have_posts()) : the_post(); ?>
            <?php
            // 投稿タイプに応じたテンプレートパーツを読み込む
            // post → content-post.php、page → content-page.php
            get_template_part('template-parts/content', get_post_type());
            ?>
        <?php endwhile; ?>

        <?php the_posts_pagination(); ?>

    <?php else : ?>
        <?php get_template_part('template-parts/content', 'none'); ?>
    <?php endif; ?>
</main>

<?php
get_sidebar();
get_footer();
```

---

## 演習 4-3: 変数を渡す

```php
<?php
// テンプレートパーツに変数を渡す
get_template_part('template-parts/card', 'post', array(
    'show_thumbnail'  => true,
    'excerpt_length'  => 50,
));
```

---

## 🔒 演習 4-4: 渡された変数の安全な使用

**template-parts/card-post.php**

```php
<?php
/**
 * 投稿カード テンプレートパーツ
 *
 * @package My_Theme
 *
 * @param array $args {
 *     テンプレートパーツに渡される引数
 *
 *     @type bool $show_thumbnail  アイキャッチを表示するか
 *     @type int  $excerpt_length  抜粋の長さ
 * }
 */

if (!defined('ABSPATH')) {
    exit;
}

// デフォルト値を設定し、安全に変数を取得
$show_thumbnail = isset($args['show_thumbnail']) ? (bool) $args['show_thumbnail'] : true;
$excerpt_length = isset($args['excerpt_length']) ? absint($args['excerpt_length']) : 55;
?>

<article <?php post_class('card'); ?>>
    <?php if ($show_thumbnail && has_post_thumbnail()) : ?>
        <figure class="card-thumbnail">
            <?php the_post_thumbnail('medium'); ?>
        </figure>
    <?php endif; ?>

    <div class="card-content">
        <h2 class="card-title">
            <a href="<?php the_permalink(); ?>">
                <?php the_title(); ?>
            </a>
        </h2>

        <div class="card-excerpt">
            <?php
            // カスタム抜粋長を適用
            add_filter('excerpt_length', function() use ($excerpt_length) {
                return $excerpt_length;
            }, 999);

            the_excerpt();
            ?>
        </div>
    </div>
</article>
```

### ポイント

| 処理 | 理由 |
|------|------|
| `isset()` | 変数が存在するか確認 |
| `(bool)` | boolean型にキャスト |
| `absint()` | 正の整数に変換（セキュリティ対策） |
| デフォルト値 | 変数が渡されなかった場合の安全策 |

### より安全なパターン

```php
<?php
// wp_parse_args を使う方法
$defaults = array(
    'show_thumbnail' => true,
    'excerpt_length' => 55,
);
$args = wp_parse_args($args ?? array(), $defaults);

// 型を強制
$show_thumbnail = (bool) $args['show_thumbnail'];
$excerpt_length = absint($args['excerpt_length']);
```

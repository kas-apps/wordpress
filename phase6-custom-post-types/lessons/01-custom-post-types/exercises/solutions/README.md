# 📖 Lesson 1 解答例: カスタム投稿タイプ

## 演習 1-1: ポートフォリオ投稿タイプ

```php
function my_theme_register_post_types() {
    register_post_type('portfolio', array(
        'labels' => array(
            'name'          => __('ポートフォリオ', 'my-theme'),
            'singular_name' => __('ポートフォリオ', 'my-theme'),
            'add_new'       => __('新規追加', 'my-theme'),
            'add_new_item'  => __('新規ポートフォリオを追加', 'my-theme'),
        ),
        'public'       => true,
        'has_archive'  => true,
        'rewrite'      => array('slug' => 'portfolio'),
        'supports'     => array('title', 'editor', 'thumbnail', 'excerpt'),
        'menu_icon'    => 'dashicons-portfolio',
        'show_in_rest' => true,
    ));
}
add_action('init', 'my_theme_register_post_types');
```

---

## 演習 1-2: テンプレート作成

**single-portfolio.php**

```php
<?php
/**
 * ポートフォリオ個別テンプレート
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main portfolio-single">
    <?php while (have_posts()) : the_post(); ?>
        <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
            <header class="entry-header">
                <h1 class="entry-title"><?php the_title(); ?></h1>
            </header>

            <?php if (has_post_thumbnail()) : ?>
                <figure class="portfolio-thumbnail">
                    <?php the_post_thumbnail('large'); ?>
                </figure>
            <?php endif; ?>

            <div class="entry-content">
                <?php the_content(); ?>
            </div>
        </article>
    <?php endwhile; ?>
</main>

<?php get_footer(); ?>
```

# 📖 Lesson 1 解答例: テンプレート階層

## 演習 1-1: テンプレート階層の理解

### 1. 個別投稿ページ

```text
https://example.com/2024/01/hello-world/

探す順序:
1. single-post-hello-world.php
2. single-post.php
3. single.php
4. singular.php
5. index.php
```

### 2. カテゴリーアーカイブ

```text
https://example.com/category/news/

探す順序:
1. category-news.php
2. category-3.php
3. category.php
4. archive.php
5. index.php
```

### 3. 固定ページ

```text
https://example.com/about/

探す順序:
1. page-about.php
2. page-10.php
3. page.php
4. singular.php
5. index.php
```

---

## 演習 1-2: single.phpの作成

```php
<?php
/**
 * 個別投稿テンプレート
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main">
    <?php while (have_posts()) : the_post(); ?>
        <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
            <header class="entry-header">
                <h1 class="entry-title"><?php the_title(); ?></h1>
                <p class="entry-date">
                    <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
                        <?php echo esc_html(get_the_date()); ?>
                    </time>
                </p>
            </header>

            <?php if (has_post_thumbnail()) : ?>
                <figure class="post-thumbnail">
                    <?php the_post_thumbnail('large'); ?>
                </figure>
            <?php endif; ?>

            <div class="entry-content">
                <?php the_content(); ?>
            </div>
        </article>
    <?php endwhile; ?>
</main>

<?php
get_sidebar();
get_footer();
```

---

## 演習 1-3: 404.phpの作成

```php
<?php
/**
 * 404エラーテンプレート
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main">
    <article class="error-404">
        <h1><?php esc_html_e('404 - ページが見つかりません', 'my-theme'); ?></h1>
        <p><?php esc_html_e('お探しのページは存在しません。', 'my-theme'); ?></p>

        <?php get_search_form(); ?>

        <p>
            <a href="<?php echo esc_url(home_url('/')); ?>">
                <?php esc_html_e('トップページへ戻る', 'my-theme'); ?>
            </a>
        </p>
    </article>
</main>

<?php get_footer(); ?>
```

---

## 演習 1-4: カテゴリ別テンプレート

**category-news.php**

```php
<?php
/**
 * ニュースカテゴリ専用テンプレート
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main news-archive">
    <header class="archive-header">
        <h1><?php esc_html_e('ニュース', 'my-theme'); ?></h1>
    </header>

    <?php if (have_posts()) : ?>
        <div class="news-grid">
            <?php while (have_posts()) : the_post(); ?>
                <article <?php post_class('news-item'); ?>>
                    <?php if (has_post_thumbnail()) : ?>
                        <a href="<?php the_permalink(); ?>">
                            <?php the_post_thumbnail('medium'); ?>
                        </a>
                    <?php endif; ?>
                    <h2>
                        <a href="<?php the_permalink(); ?>">
                            <?php the_title(); ?>
                        </a>
                    </h2>
                    <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
                        <?php echo esc_html(get_the_date()); ?>
                    </time>
                </article>
            <?php endwhile; ?>
        </div>
        <?php the_posts_pagination(); ?>
    <?php endif; ?>
</main>

<?php get_footer(); ?>
```

---

## 🔒 演習 1-5: 脆弱なコードの修正

### 問題点

1. **直接アクセス防止がない**
2. **ループを使っていない** - `$post` を直接使用
3. **エスケープ処理がない**
4. **WordPress関数を使っていない**

### 修正後

```php
<?php
/**
 * 個別投稿テンプレート
 *
 * @package My_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<?php while (have_posts()) : the_post(); ?>
<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
    <h1><?php the_title(); ?></h1>
    <p>投稿日:
        <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
            <?php echo esc_html(get_the_date()); ?>
        </time>
    </p>
    <div class="entry-content">
        <?php the_content(); ?>
    </div>
</article>
<?php endwhile; ?>

<?php get_footer(); ?>
```

### 修正のポイント

| 修正前 | 修正後 | 理由 |
|--------|--------|------|
| `$post->post_title` | `the_title()` | フィルターが適用され、安全 |
| `$post->post_date` | `get_the_date()` | フォーマット済み、エスケープ |
| `$post->post_content` | `the_content()` | フィルター適用、ショートコード処理 |

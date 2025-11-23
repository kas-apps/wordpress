# 📖 Lesson 4 解答例: テーマサポート

## 演習 4-1: 基本的なテーマサポート

```php
function my_theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');
    add_theme_support('html5', array(
        'search-form',
        'comment-form',
        'comment-list',
        'gallery',
        'caption',
        'style',
        'script',
    ));
}
add_action('after_setup_theme', 'my_theme_setup');
```

---

## 演習 4-2: カスタムロゴ

**functions.php**

```php
function my_theme_setup() {
    add_theme_support('custom-logo', array(
        'height'      => 100,
        'width'       => 400,
        'flex-width'  => true,
        'flex-height' => true,
    ));
}
add_action('after_setup_theme', 'my_theme_setup');
```

**header.php**

```php
<div class="site-branding">
    <?php if (has_custom_logo()) : ?>
        <?php the_custom_logo(); ?>
    <?php else : ?>
        <h1 class="site-title">
            <a href="<?php echo esc_url(home_url('/')); ?>">
                <?php bloginfo('name'); ?>
            </a>
        </h1>
        <?php
        $description = get_bloginfo('description', 'display');
        if ($description) :
        ?>
            <p class="site-description">
                <?php echo esc_html($description); ?>
            </p>
        <?php endif; ?>
    <?php endif; ?>
</div>
```

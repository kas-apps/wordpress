# 📖 Lesson 1 解答例: WordPress関数

## 演習 1-1: 投稿情報の表示

```php
<article>
    <h1><?php the_title(); ?></h1>

    <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
        <?php echo esc_html(get_the_date()); ?>
    </time>

    <span class="author">
        <?php echo esc_html(get_the_author()); ?>
    </span>
</article>
```

---

## 演習 1-2: 条件分岐タグ

```php
<?php
if (is_front_page()) {
    echo '<h1>' . esc_html__('ようこそ', 'my-theme') . '</h1>';
} elseif (is_single()) {
    the_title('<h1>', '</h1>');
} elseif (is_404()) {
    echo '<h1>' . esc_html__('ページが見つかりません', 'my-theme') . '</h1>';
}
?>
```

---

## 演習 1-3: アイキャッチ画像

```php
<?php if (has_post_thumbnail()) : ?>
    <?php the_post_thumbnail('large'); ?>
<?php else : ?>
    <img src="<?php echo esc_url(get_template_directory_uri() . '/assets/images/default.jpg'); ?>"
         alt="<?php esc_attr_e('デフォルト画像', 'my-theme'); ?>">
<?php endif; ?>
```

---

## 🔒 演習 1-4: 脆弱なコードの修正

### 修正後

```php
<h1><?php the_title(); ?></h1>
<a href="<?php echo esc_url(get_permalink()); ?>">
    <?php esc_html_e('Read more', 'my-theme'); ?>
</a>
<p><?php esc_html_e('Author:', 'my-theme'); ?> <?php echo esc_html(get_the_author()); ?></p>
```

### ポイント

| 修正前 | 修正後 |
|--------|--------|
| `echo get_the_title()` | `the_title()` |
| `echo get_permalink()` | `echo esc_url(get_permalink())` |
| `echo get_the_author()` | `echo esc_html(get_the_author())` |

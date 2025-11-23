# 📖 Lesson 3 解答例: WordPressループ

## 演習 3-1: 基本ループの作成

```php
<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post(); ?>
        <article <?php post_class(); ?>>
            <h2>
                <a href="<?php the_permalink(); ?>">
                    <?php the_title(); ?>
                </a>
            </h2>
            <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
                <?php echo esc_html(get_the_date()); ?>
            </time>
            <div class="entry-summary">
                <?php the_excerpt(); ?>
            </div>
        </article>
    <?php endwhile; ?>
<?php endif; ?>
```

---

## 演習 3-2: 条件分岐の追加

```php
<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post(); ?>
        <article <?php post_class(); ?>>
            <?php if (has_post_thumbnail()) : ?>
                <figure class="post-thumbnail">
                    <a href="<?php the_permalink(); ?>">
                        <?php the_post_thumbnail('medium'); ?>
                    </a>
                </figure>
            <?php endif; ?>

            <h2>
                <a href="<?php the_permalink(); ?>">
                    <?php the_title(); ?>
                </a>
            </h2>
            <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
                <?php echo esc_html(get_the_date()); ?>
            </time>
            <div class="entry-summary">
                <?php the_excerpt(); ?>
            </div>
        </article>
    <?php endwhile; ?>
<?php else : ?>
    <p><?php esc_html_e('投稿が見つかりませんでした。', 'my-theme'); ?></p>
<?php endif; ?>
```

---

## 演習 3-3: 穴埋め問題

```php
<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post(); ?>
        <h2><?php the_title(); ?></h2>
        <p><?php the_excerpt(); ?></p>
    <?php endwhile; ?>
<?php endif; ?>
```

---

## 🔒 演習 3-4: 脆弱なコードの修正

### 問題点

1. `get_the_title()` - エスケープなしで出力
2. `get_the_date()` - エスケープなしで出力
3. `$post->post_excerpt` - WordPress関数を使っていない、エスケープなし

### 修正後

```php
<?php while (have_posts()) : the_post(); ?>
    <h2><?php the_title(); ?></h2>
    <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
        <?php echo esc_html(get_the_date()); ?>
    </time>
    <div class="entry-summary">
        <?php the_excerpt(); ?>
    </div>
<?php endwhile; ?>
```

### ポイント

| 修正前 | 修正後 | 理由 |
|--------|--------|------|
| `echo get_the_title()` | `the_title()` | the_は内部でエスケープ済み |
| `echo get_the_date()` | `echo esc_html(get_the_date())` | get_はエスケープが必要 |
| `$post->post_excerpt` | `the_excerpt()` | フィルター適用、安全 |

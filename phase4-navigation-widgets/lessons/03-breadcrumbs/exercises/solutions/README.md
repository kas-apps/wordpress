# 📖 Lesson 3 解答例: パンくずリスト

## 演習 3-1: 基本的なパンくずリスト

```php
function my_theme_breadcrumb() {
    if (is_front_page()) {
        return;
    }
    ?>
    <nav class="breadcrumb" aria-label="<?php esc_attr_e('Breadcrumb', 'my-theme'); ?>">
        <ol class="breadcrumb-list">
            <li class="breadcrumb-item">
                <a href="<?php echo esc_url(home_url('/')); ?>">
                    <?php esc_html_e('ホーム', 'my-theme'); ?>
                </a>
            </li>

            <?php if (is_single() || is_page()) : ?>
                <li class="breadcrumb-item current">
                    <span aria-current="page"><?php the_title(); ?></span>
                </li>
            <?php elseif (is_archive()) : ?>
                <li class="breadcrumb-item current">
                    <span aria-current="page"><?php the_archive_title(); ?></span>
                </li>
            <?php elseif (is_search()) : ?>
                <li class="breadcrumb-item current">
                    <span aria-current="page">
                        <?php printf(esc_html__('「%s」の検索結果', 'my-theme'), get_search_query()); ?>
                    </span>
                </li>
            <?php endif; ?>
        </ol>
    </nav>
    <?php
}
```

### CSS

```css
.breadcrumb-list {
    display: flex;
    flex-wrap: wrap;
    list-style: none;
    padding: 0;
    margin: 0;
}

.breadcrumb-item:not(:last-child)::after {
    content: '>';
    margin: 0 0.5rem;
    color: #666;
}

.breadcrumb-item.current {
    color: #333;
}
```

# 📖 Lesson 2 解答例: カスタムタクソノミー

## 演習 2-1: カスタムタクソノミーの登録

```php
function my_theme_register_taxonomies() {
    register_taxonomy('portfolio_category', 'portfolio', array(
        'labels' => array(
            'name'              => __('ポートフォリオカテゴリ', 'my-theme'),
            'singular_name'     => __('カテゴリ', 'my-theme'),
            'search_items'      => __('カテゴリを検索', 'my-theme'),
            'all_items'         => __('すべてのカテゴリ', 'my-theme'),
            'parent_item'       => __('親カテゴリ', 'my-theme'),
            'parent_item_colon' => __('親カテゴリ:', 'my-theme'),
            'edit_item'         => __('カテゴリを編集', 'my-theme'),
            'update_item'       => __('カテゴリを更新', 'my-theme'),
            'add_new_item'      => __('新規カテゴリを追加', 'my-theme'),
            'new_item_name'     => __('新規カテゴリ名', 'my-theme'),
        ),
        'hierarchical' => true,
        'public'       => true,
        'rewrite'      => array('slug' => 'portfolio-category'),
        'show_in_rest' => true,
    ));
}
add_action('init', 'my_theme_register_taxonomies');
```

### テンプレートでの使用

```php
<?php
// 投稿に紐づいたタクソノミーを表示
$terms = get_the_terms(get_the_ID(), 'portfolio_category');
if ($terms && !is_wp_error($terms)) :
?>
    <div class="portfolio-categories">
        <?php foreach ($terms as $term) : ?>
            <a href="<?php echo esc_url(get_term_link($term)); ?>">
                <?php echo esc_html($term->name); ?>
            </a>
        <?php endforeach; ?>
    </div>
<?php endif; ?>
```

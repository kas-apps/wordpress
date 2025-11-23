# 📖 Lesson 3 解答例: パフォーマンス最適化

## 演習 3-1: 遅延読み込み

```php
<?php if (has_post_thumbnail()) : ?>
    <?php
    the_post_thumbnail('medium', array(
        'loading' => 'lazy',
        'alt'     => the_title_attribute(array('echo' => false)),
    ));
    ?>
<?php endif; ?>
```

### フィルターで全画像に適用

```php
// WordPress 5.5以降はデフォルトで有効
// 無効化したい場合
add_filter('wp_lazy_loading_enabled', '__return_false');

// 特定の画像のみ無効化
function my_theme_disable_lazy_loading($value, $image, $context) {
    if ('the_post_thumbnail' === $context) {
        return false;  // アイキャッチは遅延読み込みしない
    }
    return $value;
}
add_filter('wp_img_tag_add_loading_attr', 'my_theme_disable_lazy_loading', 10, 3);
```

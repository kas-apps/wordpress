# 🔒 Lesson 3: パフォーマンス最適化

## 🎯 このレッスンの目標

- 画像の最適化方法を理解できる
- アセットの最適化ができる
- データベースクエリを最適化できる

---

## 📖 基礎知識（What）

### 画像の最適化

```php
// レスポンシブ画像（srcset）
the_post_thumbnail('large', array(
    'loading' => 'lazy',  // 遅延読み込み
));

// 適切なサイズを使用
the_post_thumbnail('medium');  // 一覧ではmediumサイズ
the_post_thumbnail('large');   // 個別ページではlargeサイズ
```

### アセットの最適化

```php
function my_theme_scripts() {
    // バージョン番号でキャッシュを制御
    $version = wp_get_theme()->get('Version');

    wp_enqueue_style('my-theme-style', get_stylesheet_uri(), array(), $version);

    // 条件付き読み込み
    if (is_singular() && comments_open()) {
        wp_enqueue_script('comment-reply');
    }
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');

// 不要なスクリプトを削除
function my_theme_remove_scripts() {
    // 絵文字関連を削除
    remove_action('wp_head', 'print_emoji_detection_script', 7);
    remove_action('wp_print_styles', 'print_emoji_styles');
}
add_action('init', 'my_theme_remove_scripts');
```

### データベースクエリの最適化

```php
// WP_Queryのキャッシュを活用
$args = array(
    'post_type'      => 'post',
    'posts_per_page' => 10,
    'no_found_rows'  => true,  // ページネーション不要なら
    'update_post_meta_cache' => false,  // メタデータ不要なら
    'update_post_term_cache' => false,  // タクソノミー不要なら
);
$query = new WP_Query($args);
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `loading="lazy"` で画像を遅延読み込み
- ✅ 適切な画像サイズを使用
- ✅ 不要なスクリプトを削除
- ✅ WP_Queryのキャッシュオプションを活用

### 次のレッスン

👉 **[Lesson 4: アクセシビリティへ](../04-accessibility/README.md)**

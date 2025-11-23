# 📦 Lesson 2: カスタムタクソノミー

## 🎯 このレッスンの目標

- register_taxonomy()でカスタムタクソノミーを登録できる
- 階層型と非階層型の違いを理解できる
- カスタム投稿タイプと紐づけられる

---

## 📖 基礎知識（What）

### タクソノミーとは

コンテンツを分類する仕組み：

- **階層型**：カテゴリのような親子関係がある
- **非階層型**：タグのようなフラットな構造

### 基本的な登録

```php
function my_theme_register_taxonomies() {
    // 階層型（カテゴリ風）
    register_taxonomy('portfolio_category', 'portfolio', array(
        'labels' => array(
            'name'          => __('ポートフォリオカテゴリ', 'my-theme'),
            'singular_name' => __('カテゴリ', 'my-theme'),
        ),
        'hierarchical' => true,
        'public'       => true,
        'rewrite'      => array('slug' => 'portfolio-category'),
        'show_in_rest' => true,
    ));

    // 非階層型（タグ風）
    register_taxonomy('portfolio_tag', 'portfolio', array(
        'labels' => array(
            'name'          => __('ポートフォリオタグ', 'my-theme'),
            'singular_name' => __('タグ', 'my-theme'),
        ),
        'hierarchical' => false,
        'public'       => true,
        'rewrite'      => array('slug' => 'portfolio-tag'),
        'show_in_rest' => true,
    ));
}
add_action('init', 'my_theme_register_taxonomies');
```

### テンプレートファイル

| ファイル | 用途 |
|---------|------|
| `taxonomy-portfolio_category.php` | カテゴリアーカイブ |
| `taxonomy-portfolio_tag.php` | タグアーカイブ |

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `register_taxonomy()` でカスタムタクソノミーを登録
- ✅ `hierarchical` で階層型/非階層型を設定
- ✅ テンプレートは `taxonomy-{taxonomy}.php`

### 次のレッスン

👉 **[Lesson 3: カスタムフィールドへ](../03-custom-fields/README.md)**

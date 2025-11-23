# 📦 Lesson 1: カスタム投稿タイプ

## 🎯 このレッスンの目標

- register_post_type()でカスタム投稿タイプを登録できる
- 設定オプションを理解できる
- カスタム投稿タイプ用のテンプレートを作成できる

---

## 📖 基礎知識（What）

### カスタム投稿タイプとは

「投稿」「固定ページ」以外のオリジナルコンテンツタイプ：

- ポートフォリオ
- 商品
- イベント
- お知らせ

### 基本的な登録

```php
function my_theme_register_post_types() {
    register_post_type('portfolio', array(
        'labels' => array(
            'name'               => __('ポートフォリオ', 'my-theme'),
            'singular_name'      => __('ポートフォリオ', 'my-theme'),
            'add_new'            => __('新規追加', 'my-theme'),
            'add_new_item'       => __('新規ポートフォリオを追加', 'my-theme'),
            'edit_item'          => __('ポートフォリオを編集', 'my-theme'),
            'view_item'          => __('ポートフォリオを表示', 'my-theme'),
            'search_items'       => __('ポートフォリオを検索', 'my-theme'),
            'not_found'          => __('見つかりませんでした', 'my-theme'),
        ),
        'public'             => true,
        'has_archive'        => true,
        'rewrite'            => array('slug' => 'portfolio'),
        'supports'           => array('title', 'editor', 'thumbnail', 'excerpt'),
        'menu_icon'          => 'dashicons-portfolio',
        'show_in_rest'       => true, // ブロックエディタ対応
    ));
}
add_action('init', 'my_theme_register_post_types');
```

### テンプレートファイル

| ファイル | 用途 |
|---------|------|
| `single-portfolio.php` | 個別表示 |
| `archive-portfolio.php` | アーカイブ |

### 主要なオプション

| オプション | 説明 |
|-----------|------|
| `public` | 公開するか |
| `has_archive` | アーカイブページを作るか |
| `rewrite` | URLスラッグ |
| `supports` | サポートする機能 |
| `show_in_rest` | REST API / ブロックエディタ対応 |
| `menu_icon` | 管理画面のアイコン |

---

## 🔒 セキュリティの注意

```php
// ✅ capability_type を設定して権限を管理
register_post_type('portfolio', array(
    'capability_type' => 'post',
    // または独自の権限を設定
    'capabilities'    => array(
        'edit_post'   => 'edit_portfolio',
        'delete_post' => 'delete_portfolio',
    ),
));
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `register_post_type()` でカスタム投稿タイプを登録
- ✅ `init` フックで登録
- ✅ `show_in_rest` でブロックエディタ対応
- ✅ テンプレートは `single-{post_type}.php`

### 次のレッスン

👉 **[Lesson 2: カスタムタクソノミーへ](../02-custom-taxonomies/README.md)**

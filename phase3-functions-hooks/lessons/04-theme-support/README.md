# ⚡ Lesson 4: テーマサポート

## 🎯 このレッスンの目標

- add_theme_support()で機能を有効化できる
- 主要なテーマサポート機能を理解している
- カスタムロゴ、投稿サムネイルなどを実装できる

---

## 📖 基礎知識（What）

### 主要なテーマサポート

```php
function my_theme_setup() {
    // タイトルタグの自動生成
    add_theme_support('title-tag');

    // 投稿サムネイル（アイキャッチ画像）
    add_theme_support('post-thumbnails');

    // カスタムロゴ
    add_theme_support('custom-logo', array(
        'height'      => 100,
        'width'       => 400,
        'flex-width'  => true,
        'flex-height' => true,
    ));

    // HTML5マークアップ
    add_theme_support('html5', array(
        'search-form',
        'comment-form',
        'comment-list',
        'gallery',
        'caption',
        'style',
        'script',
    ));

    // カスタム背景
    add_theme_support('custom-background', array(
        'default-color' => 'ffffff',
    ));

    // 自動フィードリンク
    add_theme_support('automatic-feed-links');

    // ブロックエディタ関連
    add_theme_support('align-wide');
    add_theme_support('responsive-embeds');
}
add_action('after_setup_theme', 'my_theme_setup');
```

### カスタムロゴの表示

```php
<?php if (has_custom_logo()) : ?>
    <?php the_custom_logo(); ?>
<?php else : ?>
    <a href="<?php echo esc_url(home_url('/')); ?>">
        <?php bloginfo('name'); ?>
    </a>
<?php endif; ?>
```

### カスタム画像サイズ

```php
function my_theme_setup() {
    add_theme_support('post-thumbnails');

    // カスタムサイズを追加
    add_image_size('my-theme-featured', 1200, 600, true);
    add_image_size('my-theme-card', 400, 300, true);
}
add_action('after_setup_theme', 'my_theme_setup');

// 使用方法
the_post_thumbnail('my-theme-featured');
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressテーマのセットアップ関数を作成してください：
- title-tag
- post-thumbnails（カスタムサイズ: featured 1200x600、card 400x300）
- custom-logo（高さ100px、幅400px、可変サイズ可）
- html5（全要素）
- ブロックエディタ対応（align-wide, responsive-embeds）

after_setup_themeフックに登録してください。」
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `add_theme_support()` で機能を有効化
- ✅ `after_setup_theme` フックで登録
- ✅ `add_image_size()` でカスタム画像サイズ
- ✅ `has_custom_logo()` と `the_custom_logo()` でロゴ表示

### Phase 3 完了！

👉 **[Phase 4: ナビゲーションとウィジェットへ](../../phase4-navigation-widgets/README.md)**

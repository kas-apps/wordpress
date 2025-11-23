# 🎛️ Lesson 2: ブロックエディタ対応

## 🎯 このレッスンの目標

- ブロックエディタ（Gutenberg）に対応できる
- エディタースタイルを追加できる
- ブロックパターンを登録できる

---

## 📖 基礎知識（What）

### テーマサポートの追加

```php
function my_theme_setup() {
    // ワイドブロック対応
    add_theme_support('align-wide');

    // レスポンシブ埋め込み
    add_theme_support('responsive-embeds');

    // エディタースタイル
    add_theme_support('editor-styles');
    add_editor_style('assets/css/editor-style.css');

    // ブロックスタイル
    add_theme_support('wp-block-styles');
}
add_action('after_setup_theme', 'my_theme_setup');
```

### エディタースタイル

**assets/css/editor-style.css**

```css
/* エディタ内のスタイル */
.editor-styles-wrapper {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    font-size: 16px;
    line-height: 1.6;
}

.editor-styles-wrapper h1 {
    font-size: 2.5rem;
}

.editor-styles-wrapper h2 {
    font-size: 2rem;
}
```

### カスタムブロックパターン

```php
function my_theme_register_block_patterns() {
    register_block_pattern(
        'my-theme/hero-section',
        array(
            'title'       => __('ヒーローセクション', 'my-theme'),
            'description' => __('大きな見出しとCTAボタンのセクション', 'my-theme'),
            'categories'  => array('featured'),
            'content'     => '<!-- wp:group {"align":"full"} -->
                <div class="wp-block-group alignfull">
                    <!-- wp:heading {"level":1} -->
                    <h1>Welcome to Our Site</h1>
                    <!-- /wp:heading -->
                    <!-- wp:buttons -->
                    <div class="wp-block-buttons">
                        <!-- wp:button -->
                        <div class="wp-block-button"><a class="wp-block-button__link">詳しく見る</a></div>
                        <!-- /wp:button -->
                    </div>
                    <!-- /wp:buttons -->
                </div>
                <!-- /wp:group -->',
        )
    );
}
add_action('init', 'my_theme_register_block_patterns');
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `align-wide` でワイドブロック対応
- ✅ `add_editor_style()` でエディタースタイル追加
- ✅ `register_block_pattern()` でパターン登録

### 次のレッスン

👉 **[Lesson 3: theme.jsonへ](../03-theme-json/README.md)**

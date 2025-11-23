# ⚡ Lesson 3: アセットの読み込み

## 🎯 このレッスンの目標

- wp_enqueue_style()でCSSを正しく読み込める
- wp_enqueue_script()でJSを正しく読み込める
- 依存関係とバージョン管理を理解できる

---

## 📖 基礎知識（What）

### なぜwp_enqueue_*を使うのか

```html
<!-- ❌ 悪い例：直接記述 -->
<link rel="stylesheet" href="style.css">
<script src="script.js"></script>

<!-- ✅ 良い例：wp_enqueue経由 -->
<!-- WordPressが依存関係を解決、重複を防止 -->
```

### CSS読み込み

```php
function my_theme_scripts() {
    // 基本形
    wp_enqueue_style(
        'my-theme-style',           // ハンドル名（一意）
        get_stylesheet_uri(),       // ファイルURL
        array(),                    // 依存関係
        wp_get_theme()->get('Version')  // バージョン
    );

    // 追加のCSS
    wp_enqueue_style(
        'my-theme-custom',
        get_template_directory_uri() . '/assets/css/custom.css',
        array('my-theme-style'),    // style.cssの後に読み込む
        '1.0.0'
    );
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');
```

### JavaScript読み込み

```php
function my_theme_scripts() {
    wp_enqueue_script(
        'my-theme-script',          // ハンドル名
        get_template_directory_uri() . '/assets/js/main.js',
        array('jquery'),            // jQueryに依存
        '1.0.0',
        true                        // フッターで読み込み
    );

    // PHPからJSに変数を渡す
    wp_localize_script('my-theme-script', 'myThemeData', array(
        'ajaxUrl' => admin_url('admin-ajax.php'),
        'nonce'   => wp_create_nonce('my_theme_nonce'),
    ));
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');
```

### 条件付き読み込み

```php
function my_theme_scripts() {
    // 常に読み込む
    wp_enqueue_style('my-theme-style', get_stylesheet_uri());

    // 個別投稿ページのみ
    if (is_single()) {
        wp_enqueue_script('my-theme-single', get_template_directory_uri() . '/assets/js/single.js');
    }

    // コメントがある場合のみ
    if (is_singular() && comments_open() && get_option('thread_comments')) {
        wp_enqueue_script('comment-reply');
    }
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressテーマのアセット読み込み関数を作成してください：
- メインのstyle.cssをテーマバージョンで読み込み
- assets/css/custom.cssをstyle.cssの後に読み込み
- assets/js/main.jsをjQuery依存でフッターに読み込み
- wp_localize_scriptでAjax URLとnonceを渡す
wp_enqueue_scriptsフックに登録してください。」
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `wp_enqueue_style()` でCSS、`wp_enqueue_script()` でJS
- ✅ 依存関係で読み込み順を制御
- ✅ バージョン番号でキャッシュ対策
- ✅ `wp_localize_script()` でPHPからJSに値を渡す

### 次のレッスン

👉 **[Lesson 4: テーマサポートへ](../04-theme-support/README.md)**

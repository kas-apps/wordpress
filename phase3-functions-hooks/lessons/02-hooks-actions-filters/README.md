# ⚡ Lesson 2: フック（アクション・フィルター）

## 🎯 このレッスンの目標

- アクションフックとフィルターフックの違いを理解できる
- add_action()とadd_filter()を正しく使える
- よく使うフックを把握している

---

## 📖 基礎知識（What）

### フックとは

WordPressの特定のタイミングで処理を追加・変更する仕組み：

**アクションフック**：特定のタイミングで処理を**追加**
**フィルターフック**：データを**加工**して返す

### アクションフック

```php
// 基本形
add_action('フック名', 'コールバック関数', 優先度, 引数の数);

// 例：テーマセットアップ
function my_theme_setup() {
    add_theme_support('title-tag');
}
add_action('after_setup_theme', 'my_theme_setup');

// 例：スクリプト読み込み
function my_theme_scripts() {
    wp_enqueue_style('my-theme-style', get_stylesheet_uri());
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');
```

### フィルターフック

```php
// 基本形
add_filter('フック名', 'コールバック関数', 優先度, 引数の数);

// 例：抜粋の長さを変更
function my_theme_excerpt_length($length) {
    return 30; // 30語に変更
}
add_filter('excerpt_length', 'my_theme_excerpt_length');

// 例：抜粋の「続きを読む」を変更
function my_theme_excerpt_more($more) {
    return '...';
}
add_filter('excerpt_more', 'my_theme_excerpt_more');
```

### よく使うフック

| フック | 種類 | タイミング |
|--------|------|-----------|
| `after_setup_theme` | Action | テーマ読み込み後 |
| `wp_enqueue_scripts` | Action | フロントでアセット読み込み |
| `widgets_init` | Action | ウィジェット初期化 |
| `init` | Action | WordPress初期化 |
| `wp_head` | Action | `</head>`の直前 |
| `wp_footer` | Action | `</body>`の直前 |
| `the_content` | Filter | 本文出力時 |
| `the_title` | Filter | タイトル出力時 |
| `excerpt_length` | Filter | 抜粋の長さ |
| `body_class` | Filter | body要素のクラス |

### 優先度

```php
// 優先度（デフォルト: 10）
// 数字が小さいほど先に実行される
add_action('wp_head', 'my_early_function', 5);   // 先に実行
add_action('wp_head', 'my_late_function', 20);   // 後で実行
```

---

## 💻 実践（How）

### functions.phpでの典型的な使用

```php
<?php
if (!defined('ABSPATH')) {
    exit;
}

/**
 * テーマのセットアップ
 */
function my_theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');

    register_nav_menus(array(
        'primary' => __('Primary Menu', 'my-theme'),
    ));
}
add_action('after_setup_theme', 'my_theme_setup');

/**
 * アセットの読み込み
 */
function my_theme_scripts() {
    wp_enqueue_style('my-theme-style', get_stylesheet_uri(), array(), '1.0.0');
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');

/**
 * 抜粋のカスタマイズ
 */
function my_theme_excerpt_length($length) {
    return 40;
}
add_filter('excerpt_length', 'my_theme_excerpt_length');

function my_theme_excerpt_more($more) {
    return sprintf(
        '... <a href="%s">%s</a>',
        esc_url(get_permalink()),
        esc_html__('続きを読む', 'my-theme')
    );
}
add_filter('excerpt_more', 'my_theme_excerpt_more');
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressのフックを使って以下を実装してください：
1. after_setup_themeでテーマ機能を有効化
2. wp_enqueue_scriptsでCSSとJSを読み込み
3. excerpt_lengthで抜粋を50語に
4. body_classでカスタムクラスを追加

関数名にはmy_theme_プレフィックスを付けてください。」
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

- ✅ **アクション**：処理を追加、**フィルター**：データを加工
- ✅ `add_action()` と `add_filter()` で登録
- ✅ 優先度で実行順序を制御
- ✅ 関数名にはテーマ固有のプレフィックス

### 次のレッスン

👉 **[Lesson 3: アセットの読み込みへ](../03-enqueue-scripts/README.md)**

# 🛠️ Lesson 2: テーマの基本構造

## 🎯 このレッスンの目標

このレッスンを終えると、以下のことができるようになります：

- WordPressテーマの必須ファイルを理解できる
- 最小構成のテーマを作成できる
- functions.phpの役割を理解できる
- テーマを有効化して動作確認できる

---

## 💡 なぜテーマ構造を理解する？（Why）

### AIに的確な指示を出すために

テーマ構造を理解していると、AIへの指示が具体的になる：

```text
❌ 曖昧な指示：
「テーマを作って」

✅ 具体的な指示：
「WordPressテーマのfunctions.phpを作成してください。
以下の機能を含めてください：
- after_setup_theme フックでテーマをセットアップ
- 投稿サムネイルのサポート
- タイトルタグの自動出力
- ナビゲーションメニュー'primary'の登録」
```

### セキュアなテーマを作るために

テーマのファイル構造を理解すると：

- どのファイルにセキュリティ対策が必要かわかる
- functions.phpの重要性を理解できる
- テンプレートファイルの役割がわかる

---

## 📖 基礎知識（What）

### テーマの必須ファイル

WordPressテーマとして認識されるには、**最低2つのファイル**が必要：

```text
my-theme/
├── style.css      # 必須: テーマ情報を含む
└── index.php      # 必須: メインテンプレート
```

### 実用的なテーマ構成

実際のテーマでは、以下のファイルも追加する：

```text
my-theme/
├── style.css           # テーマ情報とスタイル
├── index.php           # メインテンプレート（フォールバック）
├── functions.php       # テーマの機能定義
├── header.php          # ヘッダー部分
├── footer.php          # フッター部分
├── sidebar.php         # サイドバー
├── single.php          # 個別投稿ページ
├── page.php            # 固定ページ
├── archive.php         # アーカイブページ（カテゴリ、タグ等）
├── 404.php             # 404エラーページ
├── screenshot.png      # テーマのサムネイル（1200x900px推奨）
└── assets/
    ├── css/            # 追加のスタイルシート
    ├── js/             # JavaScriptファイル
    └── images/         # 画像ファイル
```

### 各ファイルの役割

| ファイル | 役割 |
|----------|------|
| **style.css** | テーマ情報（名前、作者等）とスタイル定義 |
| **index.php** | メインテンプレート、他のテンプレートがない場合のフォールバック |
| **functions.php** | テーマの機能を定義（フック、関数、設定） |
| **header.php** | `<head>`タグからヘッダーナビまで |
| **footer.php** | フッターから`</html>`まで |
| **sidebar.php** | サイドバーのウィジェットエリア |

---

## 💻 実践（How）

### Step 1: テーマディレクトリの作成

1. テーマフォルダに移動
   - Local: `app/public/wp-content/themes/`

2. 新しいフォルダを作成
   - フォルダ名: `my-first-theme`

```text
themes/
├── twentytwentyfour/
├── twentytwentythree/
└── my-first-theme/      ← 新規作成
```

### Step 2: style.cssの作成

`my-first-theme/style.css` を作成：

```css
/*
Theme Name: My First Theme
Theme URI: https://example.com/my-first-theme
Author: Your Name
Author URI: https://example.com
Description: バイブコーディングで作成した最初のWordPressテーマ
Version: 1.0.0
Requires at least: 6.0
Tested up to: 6.4
Requires PHP: 8.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: my-first-theme
Tags: blog, custom-menu, featured-images
*/

/* ここからスタイルを記述 */
body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    line-height: 1.6;
    color: #333;
    margin: 0;
    padding: 0;
}

.site-header {
    background: #0073aa;
    color: #fff;
    padding: 20px;
}

.site-title {
    margin: 0;
    font-size: 1.5rem;
}

.site-title a {
    color: #fff;
    text-decoration: none;
}

.site-content {
    max-width: 800px;
    margin: 0 auto;
    padding: 20px;
}

.site-footer {
    background: #23282d;
    color: #fff;
    padding: 20px;
    text-align: center;
    margin-top: 40px;
}
```

### Step 3: index.phpの作成

`my-first-theme/index.php` を作成：

```php
<?php
/**
 * メインテンプレートファイル
 *
 * すべてのページのフォールバックとして機能する
 *
 * @package My_First_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}
?>
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
    <meta charset="<?php bloginfo('charset'); ?>">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <?php wp_head(); ?>
</head>
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>

<header class="site-header">
    <h1 class="site-title">
        <a href="<?php echo esc_url(home_url('/')); ?>">
            <?php bloginfo('name'); ?>
        </a>
    </h1>
</header>

<main class="site-content">
    <?php if (have_posts()) : ?>
        <?php while (have_posts()) : the_post(); ?>
            <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
                <h2 class="entry-title">
                    <a href="<?php the_permalink(); ?>">
                        <?php the_title(); ?>
                    </a>
                </h2>
                <div class="entry-content">
                    <?php the_excerpt(); ?>
                </div>
            </article>
        <?php endwhile; ?>

        <?php the_posts_navigation(); ?>

    <?php else : ?>
        <p><?php esc_html_e('投稿が見つかりませんでした。', 'my-first-theme'); ?></p>
    <?php endif; ?>
</main>

<footer class="site-footer">
    <p>&copy; <?php echo esc_html(date('Y')); ?> <?php bloginfo('name'); ?></p>
</footer>

<?php wp_footer(); ?>
</body>
</html>
```

### Step 4: functions.phpの作成

`my-first-theme/functions.php` を作成：

```php
<?php
/**
 * My First Theme functions and definitions
 *
 * @package My_First_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

/**
 * テーマのセットアップ
 *
 * @return void
 */
function my_first_theme_setup() {
    /*
     * タイトルタグの自動出力を有効化
     * <title>タグをWordPressが自動で生成してくれる
     */
    add_theme_support('title-tag');

    /*
     * 投稿サムネイル（アイキャッチ画像）を有効化
     */
    add_theme_support('post-thumbnails');

    /*
     * HTML5マークアップのサポート
     */
    add_theme_support('html5', array(
        'search-form',
        'comment-form',
        'comment-list',
        'gallery',
        'caption',
        'style',
        'script',
    ));

    /*
     * ナビゲーションメニューの登録
     */
    register_nav_menus(array(
        'primary' => __('Primary Menu', 'my-first-theme'),
        'footer'  => __('Footer Menu', 'my-first-theme'),
    ));
}
add_action('after_setup_theme', 'my_first_theme_setup');

/**
 * スタイルシートとスクリプトの読み込み
 *
 * @return void
 */
function my_first_theme_scripts() {
    // メインのスタイルシート
    wp_enqueue_style(
        'my-first-theme-style',
        get_stylesheet_uri(),
        array(),
        wp_get_theme()->get('Version')
    );
}
add_action('wp_enqueue_scripts', 'my_first_theme_scripts');
```

### Step 5: テーマの有効化

1. WordPress管理画面にアクセス
2. **外観 → テーマ** に移動
3. 「My First Theme」を見つける
4. 「有効化」をクリック
5. サイトを表示して確認

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressテーマの基本構成ファイルを作成してください。
以下の要件を満たしてください：
- テーマ名: My Blog Theme
- 投稿サムネイルをサポート
- プライマリメニューとフッターメニューを登録
- スタイルシートをwp_enqueue_styleで読み込む
- すべてのPHPファイルに直接アクセス防止を含める
- 出力する値は適切にエスケープする」

❌ 曖昧な指示：
「テーマ作って」
```

### 生成コードのチェックポイント

**✅ セキュリティチェック**

```php
// ✅ 直接アクセス防止があるか確認
if (!defined('ABSPATH')) {
    exit;
}

// ✅ 出力時のエスケープを確認
echo esc_html($variable);
echo esc_url($url);
echo esc_attr($attribute);
```

**✅ WordPress関数の使用確認**

```php
// ✅ wp_head() が </head> の直前にあるか
<?php wp_head(); ?>
</head>

// ✅ wp_footer() が </body> の直前にあるか
<?php wp_footer(); ?>
</body>

// ✅ wp_body_open() が <body> の直後にあるか
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>
```

**✅ functions.phpの確認**

```php
// ✅ 関数名にテーマ固有のプレフィックスがあるか
function my_first_theme_setup() { ... }  // Good
function setup() { ... }                  // Bad - 衝突の可能性

// ✅ 適切なフックを使用しているか
add_action('after_setup_theme', 'my_first_theme_setup');
add_action('wp_enqueue_scripts', 'my_first_theme_scripts');
```

### よくある問題と修正方法

#### 問題1: テーマが認識されない

**原因**：style.cssのヘッダーコメントが間違っている

**確認**：

- `Theme Name:` が正しく記述されているか
- コメントの形式 `/* ... */` が正しいか

#### 問題2: スタイルが適用されない

**原因**：wp_enqueue_styleが実行されていない

**確認**：

```php
// functions.php で正しく読み込まれているか
function my_first_theme_scripts() {
    wp_enqueue_style('my-first-theme-style', get_stylesheet_uri());
}
add_action('wp_enqueue_scripts', 'my_first_theme_scripts');
```

#### 問題3: プラグインやウィジェットが動かない

**原因**：wp_head()やwp_footer()がない

**確認**：

- `<?php wp_head(); ?>` が `</head>` の直前にあるか
- `<?php wp_footer(); ?>` が `</body>` の直前にあるか

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

このレッスンで学んだこと：

- ✅ **style.css と index.php** が最小構成テーマの必須ファイル
- ✅ **functions.php** でテーマの機能を定義する
- ✅ **wp_head()** と **wp_footer()** は必ず含める
- ✅ **直接アクセス防止** はすべてのPHPファイルに必要
- ✅ **関数名にはテーマ固有のプレフィックス** を付ける

### 次のレッスン

テーマの基本構造を理解したら、style.cssの詳細を学ぼう！

👉 **[Lesson 3: style.cssとテーマ情報へ](../03-style-css/README.md)**

# 📖 Lesson 3 解答例: style.cssとテーマ情報

## 演習 3-1: 必須項目の記述

```css
/*
Theme Name: Simple Blog
Author: Your Name
Description: シンプルなブログテーマ
Version: 1.0.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: simple-blog
*/
```

---

## 演習 3-2: 間違い探し

### 問題点

1. **コメント形式が間違っている**
   - `//` はCSSでは使えない（JavaScriptの形式）
   - `/* */` を使用する必要がある

2. **Theme Nameの前に余計な空行がある**
   - ヘッダーコメントは最初の行から始める

### 修正後

```css
/*
Theme Name: My Theme
Author: Taro
*/

body {
    margin: 0;
}
```

### より完全な修正

```css
/*
Theme Name: My Theme
Author: Taro
Description: テーマの説明
Version: 1.0.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: my-theme
*/

body {
    margin: 0;
}
```

---

## 演習 3-3: Text Domainの確認

### 解答

| フォルダ名 | Text Domain |
|-----------|-------------|
| `corporate-starter` | `corporate-starter` |
| `my_awesome_theme` | `my_awesome_theme` |

**ポイント**：
- Text Domainはフォルダ名と**完全に一致**させる
- アンダースコア `_` もそのまま使用
- ただし、新規テーマではハイフン `-` を使うのが推奨

---

## 演習 3-4: 完全なテーマヘッダー

```css
/*
Theme Name: Developer Portfolio
Theme URI: https://example.com/developer-portfolio
Author: Your Name
Author URI: https://example.com
Description: 開発者・デザイナー向けのポートフォリオテーマ。プロジェクト紹介、スキルセット、お問い合わせフォームを美しく表示できます。
Version: 1.0.0
Requires at least: 6.0
Tested up to: 6.4
Requires PHP: 8.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: developer-portfolio
Tags: portfolio, two-columns, custom-menu, featured-images, custom-background, custom-colors, editor-style, translation-ready
*/

/* Reset & Base Styles */
*,
*::before,
*::after {
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen-Sans, Ubuntu, Cantarell, "Helvetica Neue", sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #333;
    margin: 0;
    padding: 0;
}

/* Typography */
h1, h2, h3, h4, h5, h6 {
    font-weight: 700;
    line-height: 1.2;
    margin-top: 0;
}

a {
    color: #0073aa;
    text-decoration: none;
}

a:hover,
a:focus {
    color: #005177;
    text-decoration: underline;
}

/* Layout */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}
```

---

## 演習 3-5: 翻訳関数の使用

### 解答

```php
<?php
// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}
?>

<h1><?php esc_html_e('Welcome to my site', 'my-theme'); ?></h1>
<p><?php esc_html_e('This is a sample page.', 'my-theme'); ?></p>
<a href="#"><?php esc_html_e('Read more', 'my-theme'); ?></a>
```

### 翻訳関数の使い分け

| 関数 | 用途 | 例 |
|------|------|-----|
| `__()` | 翻訳文字列を返す | `$text = __('Hello', 'my-theme');` |
| `_e()` | 翻訳文字列を出力 | `_e('Hello', 'my-theme');` |
| `esc_html__()` | 翻訳＋HTMLエスケープして返す | `$text = esc_html__('Hello', 'my-theme');` |
| `esc_html_e()` | 翻訳＋HTMLエスケープして出力 | `esc_html_e('Hello', 'my-theme');` |
| `esc_attr__()` | 翻訳＋属性エスケープして返す | `<input value="<?php echo esc_attr__('Search', 'my-theme'); ?>">` |
| `esc_attr_e()` | 翻訳＋属性エスケープして出力 | `<input value="<?php esc_attr_e('Search', 'my-theme'); ?>">` |

**ベストプラクティス**：
- HTMLコンテキストでは `esc_html_e()` を使用
- HTML属性では `esc_attr_e()` を使用
- 変数に代入する場合は `__()` 系を使用

---

## 🔒 演習 3-6: ライセンスの重要性

### 解答

**1. 推奨されるライセンス**

GNU General Public License v2 or later（GPL v2+）

**2. なぜ推奨されるのか**

- **WordPress本体がGPL**：WordPressはGPL v2でライセンスされている
- **派生物の定義**：テーマはWordPressの派生物と見なされる
- **公式ディレクトリの要件**：WordPress.orgに登録するにはGPL互換ライセンスが必須
- **コミュニティの精神**：オープンソースの理念に沿っている

**3. GPL非互換ライセンスを使うと**

- WordPress.orgの公式ディレクトリに登録できない
- 法的なリスクが発生する可能性がある
- コミュニティからの信頼を得にくい
- テーマの配布・販売に制限がかかる場合がある

### GPLの基本的な考え方

```text
GPL v2 の4つの自由:
1. 目的を問わず、プログラムを実行する自由
2. プログラムがどのように動作するか研究し、改変する自由
3. コピーを再配布する自由
4. 改変したバージョンを配布する自由
```

---

## 🏆 演習 3-7: 子テーマのstyle.css

### 解答

```css
/*
Theme Name: Twenty Twenty-Four Child
Theme URI: https://example.com/twentytwentyfour-child
Author: Your Name
Author URI: https://example.com
Description: Twenty Twenty-Four テーマの子テーマ。親テーマの機能を維持しながら、独自のカスタマイズを追加できます。
Version: 1.0.0
Requires at least: 6.4
Requires PHP: 8.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Template: twentytwentyfour
Text Domain: twentytwentyfour-child
*/

/* 子テーマのカスタムスタイルをここに追加 */
```

### 子テーマのポイント

**必須項目: Template**

```css
Template: twentytwentyfour
```

- 親テーマの**フォルダ名**を指定（テーマ名ではない）
- 大文字小文字を正確に

### 子テーマのfunctions.php

```php
<?php
/**
 * Twenty Twenty-Four Child functions
 *
 * @package TwentyTwentyFour_Child
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

/**
 * 親テーマと子テーマのスタイルを読み込む
 */
function twentytwentyfour_child_enqueue_styles() {
    // 親テーマのスタイルを読み込む
    wp_enqueue_style(
        'twentytwentyfour-style',
        get_template_directory_uri() . '/style.css',
        array(),
        wp_get_theme('twentytwentyfour')->get('Version')
    );

    // 子テーマのスタイルを読み込む
    wp_enqueue_style(
        'twentytwentyfour-child-style',
        get_stylesheet_uri(),
        array('twentytwentyfour-style'),
        wp_get_theme()->get('Version')
    );
}
add_action('wp_enqueue_scripts', 'twentytwentyfour_child_enqueue_styles');
```

### 子テーマの関数の違い

| 関数 | 返す値 |
|------|--------|
| `get_template_directory_uri()` | 親テーマのディレクトリURL |
| `get_stylesheet_directory_uri()` | 子テーマのディレクトリURL |
| `get_template_directory()` | 親テーマのディレクトリパス |
| `get_stylesheet_directory()` | 子テーマのディレクトリパス |

---

## 💡 まとめ

### style.cssヘッダーのチェックリスト

**必須項目**
- [ ] Theme Name
- [ ] Author
- [ ] Description
- [ ] Version
- [ ] License
- [ ] Text Domain（フォルダ名と一致）

**子テーマの場合**
- [ ] Template（親テーマのフォルダ名）

**公式ディレクトリ登録の場合**
- [ ] Requires at least
- [ ] Tested up to
- [ ] Requires PHP
- [ ] Tags（有効なタグのみ使用）

# 🛠️ Lesson 3: style.cssとテーマ情報

## 🎯 このレッスンの目標

このレッスンを終えると、以下のことができるようになります：

- style.cssのテーマヘッダーを正しく記述できる
- 必須項目と任意項目を理解できる
- テーマのスクリーンショットを設定できる
- WordPress公式ディレクトリの要件を理解できる

---

## 💡 なぜstyle.cssが重要？（Why）

### テーマの「名刺」

style.cssのヘッダーコメントは、テーマの「名刺」のようなもの。WordPressはこの情報を読み取って：

- 管理画面のテーマ一覧に表示
- テーマの詳細情報を表示
- テーマの互換性をチェック

### AIへの指示に役立つ

style.cssの構造を知っていると、AIへの指示が具体的になる：

```text
✅ 良い指示：
「style.cssのテーマヘッダーを作成してください。
Theme Name: My Blog
Version: 1.0.0
Text Domain: my-blog
Requires PHP: 8.0
ライセンスはGPL v2以降でお願いします。」
```

---

## 📖 基礎知識（What）

### テーマヘッダーコメントの構造

style.cssの先頭には、特別な形式のコメントが必要：

```css
/*
Theme Name: テーマ名
Theme URI: テーマのURL
Author: 作者名
Author URI: 作者のURL
Description: テーマの説明
Version: バージョン番号
Requires at least: 必要なWordPressバージョン
Tested up to: テスト済みWordPressバージョン
Requires PHP: 必要なPHPバージョン
License: ライセンス
License URI: ライセンスのURL
Text Domain: テキストドメイン
Tags: タグ1, タグ2, タグ3
*/
```

### 各項目の説明

| 項目 | 必須 | 説明 |
|------|:----:|------|
| **Theme Name** | ✅ | テーマの名前（管理画面に表示） |
| Theme URI | | テーマの公式サイトURL |
| **Author** | ✅ | 作者の名前 |
| Author URI | | 作者のウェブサイトURL |
| **Description** | ✅ | テーマの簡潔な説明 |
| **Version** | ✅ | セマンティックバージョニング（例: 1.0.0） |
| Requires at least | | 動作に必要な最低WordPressバージョン |
| Tested up to | | テスト済みの最新WordPressバージョン |
| Requires PHP | | 必要なPHPバージョン |
| **License** | ✅ | ライセンス（GPL v2推奨） |
| License URI | | ライセンス文書のURL |
| **Text Domain** | ✅ | 翻訳用のテキストドメイン |
| Tags | | テーマの特徴を示すタグ |

### セマンティックバージョニング

バージョン番号は `メジャー.マイナー.パッチ` の形式で：

```text
1.0.0 → 1.0.1（バグ修正）
1.0.0 → 1.1.0（新機能追加、後方互換性あり）
1.0.0 → 2.0.0（大幅な変更、後方互換性なし）
```

### Text Domainの重要性

Text Domainは翻訳機能に必要。**テーマのフォルダ名と一致させる**のがルール：

```text
themes/
└── my-blog-theme/      ← フォルダ名
    └── style.css       → Text Domain: my-blog-theme
```

翻訳関数で使用：

```php
<?php
// Text Domain を指定して翻訳
__('Hello', 'my-blog-theme');
_e('Hello', 'my-blog-theme');
esc_html__('Hello', 'my-blog-theme');
esc_html_e('Hello', 'my-blog-theme');
?>
```

---

## 💻 実践（How）

### Step 1: 基本的なテーマヘッダー

```css
/*
Theme Name: My Blog Theme
Theme URI: https://example.com/my-blog-theme
Author: Taro Yamada
Author URI: https://example.com
Description: シンプルで読みやすいブログ向けWordPressテーマ。カスタムメニュー、アイキャッチ画像、ウィジェットエリアをサポート。
Version: 1.0.0
Requires at least: 6.0
Tested up to: 6.4
Requires PHP: 8.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: my-blog-theme
Tags: blog, custom-menu, featured-images, one-column, two-columns
*/
```

### Step 2: スクリーンショットの作成

管理画面のテーマ一覧に表示される画像を設定：

1. **サイズ**: 1200 x 900 ピクセル（推奨）
2. **形式**: PNG または JPG
3. **ファイル名**: `screenshot.png`
4. **配置**: テーマのルートディレクトリ

```text
my-blog-theme/
├── style.css
├── index.php
├── functions.php
└── screenshot.png    ← ここに配置
```

### Step 3: 使用可能なTags

WordPress公式ディレクトリで使用できるタグ：

**レイアウト**
```text
one-column, two-columns, three-columns, four-columns,
left-sidebar, right-sidebar, grid-layout
```

**機能**
```text
accessibility-ready, blog, custom-background, custom-colors,
custom-header, custom-logo, custom-menu, editor-style,
featured-image-header, featured-images, flexible-header,
footer-widgets, front-page-post-form, full-site-editing,
full-width-template, microformats, post-formats, rtl-language-support,
sticky-post, theme-options, threaded-comments, translation-ready
```

**テーマ種類**
```text
block-patterns, block-styles, e-commerce, education, entertainment,
food-and-drink, holiday, news, photography, portfolio
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressテーマのstyle.cssを作成してください。
以下の情報を含めてください：
- Theme Name: Portfolio starter
- Author: Your Name
- Description: ポートフォリオサイト向けのミニマルなテーマ
- Version: 1.0.0
- Requires PHP: 8.0
- License: GPL v2 or later
- Text Domain: portfolio starter（フォルダ名と一致）
- Tags: portfolio, custom-menu, featured-images, one-column

基本的なCSSリセットとタイポグラフィも含めてください。」
```

### 生成コードのチェックポイント

**✅ 必須項目の確認**

- [ ] Theme Name が設定されている
- [ ] Author が設定されている
- [ ] Description が設定されている
- [ ] Version が設定されている
- [ ] License が設定されている
- [ ] Text Domain がフォルダ名と一致している

**✅ 形式の確認**

- [ ] コメントブロック `/* ... */` が正しい
- [ ] 各項目が1行に収まっている
- [ ] コロンの後にスペースがある

**✅ 公式ディレクトリ対応（任意）**

- [ ] Requires at least が設定されている
- [ ] Tested up to が設定されている
- [ ] Tags が有効なものを使用している

### よくある問題と修正方法

#### 問題1: テーマが認識されない

**原因**: Theme Name がない、またはコメント形式が間違っている

```css
/* ❌ 間違い: シングルラインコメント */
// Theme Name: My Theme

/* ❌ 間違い: Theme Nameがない */
/*
Author: Taro
*/

/* ✅ 正しい */
/*
Theme Name: My Theme
*/
```

#### 問題2: Text Domainの不一致

**原因**: フォルダ名とText Domainが違う

```text
❌ 間違い:
フォルダ名: my-theme
Text Domain: mytheme

✅ 正しい:
フォルダ名: my-theme
Text Domain: my-theme
```

#### 問題3: バージョン形式が不適切

**原因**: セマンティックバージョニングに従っていない

```css
/* ❌ 間違い */
Version: 1
Version: v1.0
Version: 1.0.0-beta

/* ✅ 正しい */
Version: 1.0.0
Version: 2.1.3
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

このレッスンで学んだこと：

- ✅ **style.css** はテーマ情報とスタイルを含むファイル
- ✅ **Theme Name** と **Text Domain** は必須
- ✅ **Text Domain** はフォルダ名と一致させる
- ✅ **screenshot.png** は1200x900pxで作成
- ✅ **Tags** は公式ディレクトリの定義済みタグを使用

### Phase 1 完了！

おめでとう！Phase 1のすべてのレッスンを完了したよ！

これで以下のことができるようになった：

- ✅ 開発環境のセットアップ
- ✅ テーマの基本構造の理解
- ✅ style.cssとテーマ情報の設定

### 次のステップ

Phase 2では、テンプレート階層とループを学ぼう！

👉 **[Phase 2: テンプレート階層とループへ](../../phase2-templates/README.md)**

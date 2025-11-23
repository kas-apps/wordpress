# 💪 Lesson 2 演習: テーマの基本構造

## 演習の目標

この演習を通じて、WordPressテーマの基本構造を理解し、自分でテーマを作成できるようになります。

---

## 📝 基礎編

### 演習 2-1: 最小構成テーマの作成

**課題**：style.cssとindex.phpだけの最小構成テーマを作成してください。

**条件**：
- テーマ名: `minimal-theme`
- 作者名: 自分の名前
- index.phpには「Hello WordPress!」と表示

**確認ポイント**：
- [ ] 管理画面のテーマ一覧に表示される
- [ ] 有効化できる
- [ ] サイトを表示すると「Hello WordPress!」が見える

---

### 演習 2-2: functions.phpの追加

**課題**：演習 2-1で作成したテーマにfunctions.phpを追加してください。

**実装する機能**：
- タイトルタグの自動出力
- 投稿サムネイルのサポート

**確認ポイント**：
- [ ] ブラウザのタブにサイト名が表示される
- [ ] 投稿編集画面で「アイキャッチ画像」が使える

---

### 演習 2-3: コードの穴埋め

**課題**：以下のfunctions.phpの `???` 部分を埋めてください。

```php
<?php
// 直接アクセス防止
if (!defined('???')) {
    exit;
}

function minimal_theme_setup() {
    // タイトルタグの自動出力
    add_theme_support('???');

    // 投稿サムネイルのサポート
    add_theme_support('???');
}
add_action('???', 'minimal_theme_setup');
```

---

## 🚀 応用編

### 演習 2-4: ナビゲーションメニューの登録

**課題**：functions.phpを拡張して、2つのメニュー位置を登録してください。

**条件**：
- `header-menu`: ヘッダーメニュー
- `footer-menu`: フッターメニュー

**確認ポイント**：
- [ ] 管理画面 → 外観 → メニュー で2つの位置が選択できる

---

### 演習 2-5: スタイルシートの読み込み

**課題**：wp_enqueue_styleを使ってスタイルシートを読み込む関数を作成してください。

**条件**：
- バージョン番号をテーマのバージョンから取得
- 依存関係はなし

**確認ポイント**：
- [ ] ソースコードにstyle.cssへのリンクがある
- [ ] スタイルが適用される

---

## 🔒 セキュリティチャレンジ

### 演習 2-6: 脆弱なコードの修正

**課題**：以下のindex.phpには複数のセキュリティ問題があります。修正してください。

```php
<!DOCTYPE html>
<html>
<head>
    <title><?php echo get_bloginfo('name'); ?></title>
</head>
<body>
<?php if (have_posts()) : while (have_posts()) : the_post(); ?>
    <h2><a href="<?php echo get_permalink(); ?>"><?php echo get_the_title(); ?></a></h2>
    <p><?php echo $_GET['message']; ?></p>
<?php endwhile; endif; ?>
</body>
</html>
```

**ヒント**：
- 直接アクセス防止
- wp_head() と wp_footer()
- エスケープ処理
- ユーザー入力の処理

---

### 演習 2-7: functions.phpのセキュリティ

**課題**：以下のfunctions.phpの問題点を指摘し、修正してください。

```php
<?php
function setup() {
    add_theme_support('title-tag');
}
add_action('after_setup_theme', 'setup');

function scripts() {
    wp_enqueue_style('style', get_stylesheet_uri());
}
add_action('wp_enqueue_scripts', 'scripts');
```

---

## 🏆 チャレンジ

### 演習 2-8: 完全なテーマ構造

**課題**：以下のファイルを持つ完全なテーマを作成してください。

```text
my-complete-theme/
├── style.css
├── index.php
├── functions.php
├── header.php
├── footer.php
└── sidebar.php
```

**条件**：
- header.phpとfooter.phpをindex.phpから読み込む
- sidebar.phpにはウィジェットエリアを表示
- すべてのファイルにセキュリティ対策を含める

---

## 📖 解答例

演習の解答例は以下を参照してください：

👉 **[解答例を見る](solutions/README.md)**

---

## 💡 学習のポイント

この演習で意識してほしいこと：

1. **最小構成から始める** - まず動くものを作り、徐々に機能を追加
2. **セキュリティは最初から** - 後付けではなく、最初から組み込む
3. **関数名は一意に** - テーマ固有のプレフィックスを必ず付ける
4. **WordPress関数を使う** - 生のPHPではなく、WordPress提供の関数を活用

# 📄 Lesson 4: テンプレートパーツ

## 🎯 このレッスンの目標

- get_template_part()の使い方を理解できる
- テンプレートを再利用可能なパーツに分割できる
- 効率的なテーマ構造を設計できる

---

## 📖 基礎知識（What）

### テンプレートパーツとは

共通のコードを別ファイルに切り出して再利用する仕組み：

```text
before:
├── index.php     (投稿表示コード)
├── archive.php   (同じ投稿表示コード)
└── search.php    (同じ投稿表示コード)

after:
├── index.php         → get_template_part('content')
├── archive.php       → get_template_part('content')
├── search.php        → get_template_part('content')
└── template-parts/
    └── content.php   (投稿表示コード1箇所に集約)
```

### get_template_part()の基本

```php
// content.php を読み込む
get_template_part('content');

// template-parts/content.php を読み込む
get_template_part('template-parts/content');

// template-parts/content-single.php を読み込む
get_template_part('template-parts/content', 'single');
```

### ファイル名の規則

```php
get_template_part('template-parts/content', 'single');

探す順序:
1. template-parts/content-single.php
2. template-parts/content.php
```

### 変数の渡し方

```php
// 第3引数で変数を渡す（WordPress 5.5以降）
get_template_part('template-parts/card', 'post', array(
    'show_excerpt' => true,
    'show_date'    => true,
));

// template-parts/card-post.php で受け取る
$show_excerpt = $args['show_excerpt'] ?? true;
$show_date    = $args['show_date'] ?? true;
```

---

## 💻 実践（How）

### 推奨ディレクトリ構造

```text
my-theme/
├── template-parts/
│   ├── content.php         # 基本の投稿表示
│   ├── content-single.php  # 個別投稿用
│   ├── content-page.php    # 固定ページ用
│   ├── content-search.php  # 検索結果用
│   └── content-none.php    # 投稿なし
└── ...
```

### content.php（基本パーツ）

```php
<?php
/**
 * 投稿表示用テンプレートパーツ
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}
?>

<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
    <header class="entry-header">
        <?php
        if (is_singular()) :
            the_title('<h1 class="entry-title">', '</h1>');
        else :
            the_title('<h2 class="entry-title"><a href="' . esc_url(get_permalink()) . '">', '</a></h2>');
        endif;
        ?>
    </header>

    <?php if (has_post_thumbnail() && !is_singular()) : ?>
        <figure class="post-thumbnail">
            <a href="<?php the_permalink(); ?>">
                <?php the_post_thumbnail('medium'); ?>
            </a>
        </figure>
    <?php endif; ?>

    <div class="entry-content">
        <?php
        if (is_singular()) :
            the_content();
        else :
            the_excerpt();
        endif;
        ?>
    </div>
</article>
```

### index.phpでの使用

```php
<?php
if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main">
    <?php if (have_posts()) : ?>
        <?php while (have_posts()) : the_post(); ?>
            <?php get_template_part('template-parts/content', get_post_type()); ?>
        <?php endwhile; ?>
        <?php the_posts_pagination(); ?>
    <?php else : ?>
        <?php get_template_part('template-parts/content', 'none'); ?>
    <?php endif; ?>
</main>

<?php
get_sidebar();
get_footer();
```

### content-none.php（投稿なし）

```php
<?php
/**
 * 投稿が見つからない場合のテンプレートパーツ
 *
 * @package My_Theme
 */

if (!defined('ABSPATH')) {
    exit;
}
?>

<section class="no-results not-found">
    <header class="page-header">
        <h1 class="page-title">
            <?php esc_html_e('見つかりませんでした', 'my-theme'); ?>
        </h1>
    </header>

    <div class="page-content">
        <?php if (is_search()) : ?>
            <p><?php esc_html_e('検索条件に一致する投稿がありませんでした。別のキーワードでお試しください。', 'my-theme'); ?></p>
            <?php get_search_form(); ?>
        <?php else : ?>
            <p><?php esc_html_e('お探しのコンテンツは見つかりませんでした。', 'my-theme'); ?></p>
        <?php endif; ?>
    </div>
</section>
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressテーマのテンプレートパーツを作成してください。

template-parts/content.php:
- 投稿のカード表示用
- タイトル（リンク付き）、日付、アイキャッチ、抜粋を表示
- is_singular()で個別ページとリスト表示を分岐

template-parts/content-none.php:
- 投稿がない場合の表示
- 検索ページとそれ以外で分岐

すべてのファイルに直接アクセス防止を含めてください。」
```

### チェックポイント

- [ ] `get_template_part()` のパスが正しい
- [ ] ファイル名の命名規則に従っている
- [ ] 変数を渡す場合は第3引数を使用
- [ ] テンプレートパーツ内でも直接アクセス防止がある

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

- ✅ **get_template_part()** で共通コードを再利用
- ✅ 第2引数で特定のバリエーションを指定
- ✅ 第3引数で変数を渡せる（WP 5.5以降）
- ✅ `template-parts/` ディレクトリで整理

### Phase 2 完了！

おめでとう！Phase 2を完了したよ！

👉 **[Phase 3: WordPress関数とフックへ](../../phase3-functions-hooks/README.md)**

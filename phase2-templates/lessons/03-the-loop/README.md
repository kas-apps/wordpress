# 📄 Lesson 3: WordPressループ（The Loop）

## 🎯 このレッスンの目標

- WordPressループの仕組みを理解できる
- have_posts()とthe_post()を正しく使える
- テンプレートタグを使って投稿データを表示できる

---

## 📖 基礎知識（What）

### ループとは

WordPressが投稿データを取得し、順番に表示する仕組み：

```php
<?php if (have_posts()) : ?>
    <?php while (have_posts()) : the_post(); ?>
        <!-- ここで各投稿を表示 -->
        <h2><?php the_title(); ?></h2>
    <?php endwhile; ?>
<?php else : ?>
    <p>投稿がありません</p>
<?php endif; ?>
```

### ループの構造

```text
have_posts() - 次の投稿があるか確認
    ↓ true
the_post() - 次の投稿データをセットアップ
    ↓
テンプレートタグで表示
    ↓
繰り返し
```

### 主要なテンプレートタグ

| タグ | 用途 | エスケープ |
|------|------|-----------|
| `the_title()` | タイトル表示 | 済 |
| `the_content()` | 本文表示 | 済（フィルター適用） |
| `the_excerpt()` | 抜粋表示 | 済 |
| `the_permalink()` | パーマリンク表示 | 済 |
| `the_post_thumbnail()` | アイキャッチ表示 | 済 |
| `the_date()` | 日付表示 | 済 |
| `the_ID()` | 投稿ID表示 | 済 |

### get_ vs the_

```php
// the_* - 直接出力
the_title();  // <h1>タイトル</h1>

// get_* - 値を返す
$title = get_the_title();  // 変数に代入
echo esc_html($title);     // 手動でエスケープ
```

---

## 💻 実践（How）

### 基本的なループ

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
            <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
                <header class="entry-header">
                    <h2 class="entry-title">
                        <a href="<?php the_permalink(); ?>">
                            <?php the_title(); ?>
                        </a>
                    </h2>
                    <time class="entry-date" datetime="<?php echo esc_attr(get_the_date('c')); ?>">
                        <?php echo esc_html(get_the_date()); ?>
                    </time>
                </header>

                <?php if (has_post_thumbnail()) : ?>
                    <figure class="post-thumbnail">
                        <a href="<?php the_permalink(); ?>">
                            <?php the_post_thumbnail('medium'); ?>
                        </a>
                    </figure>
                <?php endif; ?>

                <div class="entry-summary">
                    <?php the_excerpt(); ?>
                </div>
            </article>
        <?php endwhile; ?>

        <?php the_posts_pagination(); ?>

    <?php else : ?>
        <p><?php esc_html_e('投稿が見つかりませんでした。', 'my-theme'); ?></p>
    <?php endif; ?>
</main>

<?php
get_sidebar();
get_footer();
```

### 個別投稿のループ

```php
<?php while (have_posts()) : the_post(); ?>
    <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
        <h1 class="entry-title"><?php the_title(); ?></h1>

        <div class="entry-meta">
            <span class="posted-on">
                <?php echo esc_html(get_the_date()); ?>
            </span>
            <span class="posted-by">
                <?php echo esc_html(get_the_author()); ?>
            </span>
        </div>

        <div class="entry-content">
            <?php
            the_content();

            // ページ分割リンク
            wp_link_pages(array(
                'before' => '<div class="page-links">',
                'after'  => '</div>',
            ));
            ?>
        </div>

        <footer class="entry-footer">
            <?php
            // カテゴリ
            $categories_list = get_the_category_list(', ');
            if ($categories_list) {
                printf(
                    '<span class="cat-links">%s %s</span>',
                    esc_html__('カテゴリ:', 'my-theme'),
                    $categories_list
                );
            }

            // タグ
            $tags_list = get_the_tag_list('', ', ');
            if ($tags_list) {
                printf(
                    '<span class="tags-links">%s %s</span>',
                    esc_html__('タグ:', 'my-theme'),
                    $tags_list
                );
            }
            ?>
        </footer>
    </article>
<?php endwhile; ?>
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressのループを使って投稿一覧を表示するコードを書いてください。
各投稿には以下を表示：
- タイトル（パーマリンクへのリンク）
- 投稿日（datetime属性付き）
- アイキャッチ画像（あれば）
- 抜粋
投稿がない場合のメッセージも含めてください。
すべての出力は適切にエスケープしてください。」
```

### チェックポイント

**✅ ループ構造**
- [ ] `have_posts()` で投稿の有無を確認
- [ ] `the_post()` でデータをセットアップ
- [ ] 投稿がない場合の処理がある

**✅ エスケープ**
- [ ] `get_*` 関数使用時はエスケープしている
- [ ] datetime属性は `esc_attr()`
- [ ] 翻訳文字列は `esc_html_e()` または `esc_html__()`

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

- ✅ **have_posts()** で次の投稿があるか確認
- ✅ **the_post()** で投稿データをセットアップ
- ✅ **the_\*** 関数は直接出力、**get_\*** 関数は値を返す
- ✅ `get_*` 使用時は手動でエスケープが必要

### 次のレッスン

👉 **[Lesson 4: テンプレートパーツへ](../04-template-parts/README.md)**

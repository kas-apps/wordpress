# 📄 Lesson 1: テンプレート階層

## 🎯 このレッスンの目標

このレッスンを終えると、以下のことができるようになります：

- テンプレート階層の仕組みを理解できる
- ページタイプに応じた適切なテンプレートを選べる
- フォールバックの概念を理解できる

---

## 💡 なぜテンプレート階層を学ぶ？（Why）

### AIへの指示が具体的になる

テンプレート階層を知っていると：

```text
❌ 曖昧な指示：
「投稿ページのテンプレートを作って」

✅ 具体的な指示：
「single.phpを作成してください。
個別投稿ページ用のテンプレートで、
タイトル、投稿日、カテゴリ、本文、
前後の投稿へのリンクを表示してください。」
```

### デバッグが容易になる

「なぜこのテンプレートが使われているの？」という疑問に答えられる。

---

## 📖 基礎知識（What）

### テンプレート階層とは

WordPressが「どのテンプレートファイルを使うか」を決めるルール。

ページの種類に応じて、**優先度順**にテンプレートを探す：

```text
カテゴリーアーカイブページの場合：

1. category-{slug}.php      ← 最優先（例: category-news.php）
2. category-{id}.php        ← 次に優先（例: category-5.php）
3. category.php             ← カテゴリ共通
4. archive.php              ← アーカイブ共通
5. index.php                ← 最終フォールバック
```

### 主要なテンプレートファイル

| テンプレート | 用途 |
|-------------|------|
| **index.php** | 最終フォールバック（必須） |
| **single.php** | 個別投稿ページ |
| **page.php** | 固定ページ |
| **archive.php** | アーカイブページ（カテゴリ、タグ、日付等） |
| **category.php** | カテゴリーアーカイブ |
| **tag.php** | タグアーカイブ |
| **author.php** | 著者アーカイブ |
| **search.php** | 検索結果ページ |
| **404.php** | 404エラーページ |
| **front-page.php** | フロントページ（トップページ） |
| **home.php** | ブログ投稿一覧ページ |

### テンプレート階層の図

```text
                                    ┌─────────────────┐
                                    │    index.php    │
                                    │  (フォールバック)  │
                                    └────────┬────────┘
                                             │
            ┌────────────────┬───────────────┼───────────────┬────────────────┐
            │                │               │               │                │
    ┌───────┴───────┐ ┌──────┴──────┐ ┌──────┴──────┐ ┌──────┴──────┐ ┌───────┴───────┐
    │  single.php   │ │  page.php   │ │ archive.php │ │ search.php  │ │   404.php     │
    │  (個別投稿)    │ │ (固定ページ) │ │(アーカイブ)  │ │ (検索結果)   │ │ (エラー)      │
    └───────────────┘ └─────────────┘ └──────┬──────┘ └─────────────┘ └───────────────┘
                                             │
                      ┌──────────────────────┼──────────────────────┐
                      │                      │                      │
              ┌───────┴───────┐      ┌───────┴───────┐      ┌───────┴───────┐
              │ category.php  │      │    tag.php    │      │  author.php   │
              │ (カテゴリ)     │      │   (タグ)      │      │   (著者)      │
              └───────────────┘      └───────────────┘      └───────────────┘
```

### フロントページの特殊なルール

トップページには2種類ある：

1. **フロントページ**：サイトの「顔」となるページ
2. **ホームページ**：ブログ投稿の一覧ページ

設定は「設定 → 表示設定」で変更：

```text
「ホームページの表示」

○ 最新の投稿
  → home.php → index.php

○ 固定ページ
  ホームページ: [ページ選択]  → front-page.php → page.php
  投稿ページ:   [ページ選択]  → home.php → index.php
```

---

## 💻 実践（How）

### Step 1: 基本テンプレートの作成

**single.php（個別投稿）**

```php
<?php
/**
 * 個別投稿テンプレート
 *
 * @package My_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main">
    <?php while (have_posts()) : the_post(); ?>
        <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
            <header class="entry-header">
                <h1 class="entry-title"><?php the_title(); ?></h1>
                <div class="entry-meta">
                    <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
                        <?php echo esc_html(get_the_date()); ?>
                    </time>
                </div>
            </header>

            <div class="entry-content">
                <?php the_content(); ?>
            </div>

            <footer class="entry-footer">
                <?php
                // カテゴリを表示
                $categories = get_the_category();
                if ($categories) {
                    echo '<span class="cat-links">';
                    echo esc_html__('カテゴリ: ', 'my-theme');
                    echo get_the_category_list(', ');
                    echo '</span>';
                }
                ?>
            </footer>
        </article>

        <?php
        // 前後の投稿へのリンク
        the_post_navigation(array(
            'prev_text' => '&larr; %title',
            'next_text' => '%title &rarr;',
        ));

        // コメント
        if (comments_open() || get_comments_number()) {
            comments_template();
        }
        ?>
    <?php endwhile; ?>
</main>

<?php
get_sidebar();
get_footer();
```

**archive.php（アーカイブ）**

```php
<?php
/**
 * アーカイブテンプレート
 *
 * @package My_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main">
    <header class="archive-header">
        <?php the_archive_title('<h1 class="archive-title">', '</h1>'); ?>
        <?php the_archive_description('<div class="archive-description">', '</div>'); ?>
    </header>

    <?php if (have_posts()) : ?>
        <div class="posts-list">
            <?php while (have_posts()) : the_post(); ?>
                <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
                    <h2 class="entry-title">
                        <a href="<?php the_permalink(); ?>">
                            <?php the_title(); ?>
                        </a>
                    </h2>
                    <div class="entry-summary">
                        <?php the_excerpt(); ?>
                    </div>
                </article>
            <?php endwhile; ?>
        </div>

        <?php the_posts_pagination(); ?>

    <?php else : ?>
        <p><?php esc_html_e('投稿が見つかりませんでした。', 'my-theme'); ?></p>
    <?php endif; ?>
</main>

<?php
get_sidebar();
get_footer();
```

### Step 2: 404ページの作成

**404.php**

```php
<?php
/**
 * 404エラーテンプレート
 *
 * @package My_Theme
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

get_header();
?>

<main class="site-main">
    <article class="error-404 not-found">
        <header class="page-header">
            <h1 class="page-title">
                <?php esc_html_e('ページが見つかりません', 'my-theme'); ?>
            </h1>
        </header>

        <div class="page-content">
            <p><?php esc_html_e('お探しのページは存在しないか、移動した可能性があります。', 'my-theme'); ?></p>

            <div class="search-form-wrapper">
                <?php get_search_form(); ?>
            </div>

            <div class="recent-posts">
                <h2><?php esc_html_e('最近の投稿', 'my-theme'); ?></h2>
                <ul>
                    <?php
                    $recent_posts = wp_get_recent_posts(array(
                        'numberposts' => 5,
                        'post_status' => 'publish',
                    ));
                    foreach ($recent_posts as $post) :
                    ?>
                        <li>
                            <a href="<?php echo esc_url(get_permalink($post['ID'])); ?>">
                                <?php echo esc_html($post['post_title']); ?>
                            </a>
                        </li>
                    <?php endforeach; wp_reset_postdata(); ?>
                </ul>
            </div>
        </div>
    </article>
</main>

<?php
get_footer();
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressのテンプレート階層に従って、
以下のテンプレートファイルを作成してください：

1. single.php - 個別投稿ページ
   - タイトル、投稿日、カテゴリ、本文を表示
   - 前後の投稿へのナビゲーション
   - コメント機能

2. archive.php - アーカイブページ
   - アーカイブタイトルと説明
   - 投稿一覧（タイトルと抜粋）
   - ページネーション

すべてのファイルに直接アクセス防止を含め、
出力は適切にエスケープしてください。」
```

### よくある問題と修正方法

#### 問題: テンプレートが適用されない

**原因1**: ファイル名のスペルミス

```text
❌ singe.php（lが抜けている）
✅ single.php
```

**原因2**: 間違ったディレクトリに配置

```text
❌ themes/my-theme/templates/single.php
✅ themes/my-theme/single.php
```

#### 問題: 意図しないテンプレートが使われる

**デバッグ方法**：

```php
// テンプレートファイル名を表示（開発時のみ）
<?php
if (WP_DEBUG) {
    global $template;
    echo '<!-- Template: ' . esc_html(basename($template)) . ' -->';
}
?>
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

このレッスンで学んだこと：

- ✅ **テンプレート階層** はWordPressがテンプレートを選ぶルール
- ✅ **index.php** は最終フォールバック（必須）
- ✅ **より具体的なテンプレート** が優先される
- ✅ ページタイプに応じた適切なテンプレートを作成できる

### 次のレッスン

👉 **[Lesson 2: header.phpとfooter.phpへ](../02-header-footer/README.md)**

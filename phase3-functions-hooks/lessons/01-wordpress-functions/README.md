# ⚡ Lesson 1: WordPress関数

## 🎯 このレッスンの目標

- 投稿関連の関数を使いこなせる
- メディア関連の関数を使いこなせる
- サイト情報関連の関数を使いこなせる
- 条件分岐タグを適切に使える

---

## 📖 基礎知識（What）

### 投稿関連関数

| 関数 | 用途 | エスケープ |
|------|------|-----------|
| `the_title()` | タイトル出力 | 済 |
| `get_the_title()` | タイトル取得 | 要 |
| `the_content()` | 本文出力 | 済 |
| `get_the_content()` | 本文取得 | 要注意 |
| `the_excerpt()` | 抜粋出力 | 済 |
| `the_permalink()` | パーマリンク出力 | 済 |
| `get_permalink()` | パーマリンク取得 | 要esc_url |
| `the_ID()` | 投稿ID出力 | 済 |
| `get_the_ID()` | 投稿ID取得 | 整数 |

### メディア関連関数

```php
// アイキャッチ画像があるか確認
if (has_post_thumbnail()) {
    // アイキャッチ画像を表示
    the_post_thumbnail('large');
}

// 画像URLを取得
$image_url = get_the_post_thumbnail_url(get_the_ID(), 'full');
echo '<img src="' . esc_url($image_url) . '" alt="">';

// 添付画像を取得
echo wp_get_attachment_image($attachment_id, 'medium');
```

### サイト情報関数

```php
// サイト名を表示
bloginfo('name');

// サイト説明を取得
$description = get_bloginfo('description');

// ホームURLを取得（エスケープ必要）
echo esc_url(home_url('/'));

// テーマディレクトリURLを取得
echo esc_url(get_template_directory_uri());
```

### 条件分岐タグ

```php
// ページタイプの判定
is_home()        // ブログ投稿一覧ページ
is_front_page()  // フロントページ
is_single()      // 個別投稿ページ
is_page()        // 固定ページ
is_archive()     // アーカイブページ
is_category()    // カテゴリアーカイブ
is_tag()         // タグアーカイブ
is_author()      // 著者アーカイブ
is_search()      // 検索結果ページ
is_404()         // 404ページ

// 使用例
if (is_single() && has_post_thumbnail()) {
    the_post_thumbnail('large');
}
```

---

## 💻 実践（How）

### 投稿メタ情報の表示

```php
<?php
/**
 * 投稿メタ情報を表示
 */
function my_theme_post_meta() {
    ?>
    <div class="entry-meta">
        <time datetime="<?php echo esc_attr(get_the_date('c')); ?>">
            <?php echo esc_html(get_the_date()); ?>
        </time>

        <span class="author">
            <?php
            printf(
                esc_html__('by %s', 'my-theme'),
                '<a href="' . esc_url(get_author_posts_url(get_the_author_meta('ID'))) . '">' .
                esc_html(get_the_author()) . '</a>'
            );
            ?>
        </span>

        <?php
        $categories = get_the_category_list(', ');
        if ($categories) {
            echo '<span class="categories">' . $categories . '</span>';
        }
        ?>
    </div>
    <?php
}
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「投稿のメタ情報を表示する関数を作成してください。
- 投稿日（datetime属性付き）
- 著者名（著者アーカイブへのリンク付き）
- カテゴリ一覧
- コメント数
すべての出力は適切にエスケープしてください。」
```

### チェックポイント

- [ ] `get_*` 関数の戻り値はエスケープしている
- [ ] URLは `esc_url()` を使用
- [ ] 条件分岐タグで適切に判定している

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

- ✅ `the_*` は出力、`get_*` は値を返す
- ✅ `get_*` 使用時は手動でエスケープ
- ✅ 条件分岐タグでページタイプを判定

### 次のレッスン

👉 **[Lesson 2: フックへ](../02-hooks-actions-filters/README.md)**

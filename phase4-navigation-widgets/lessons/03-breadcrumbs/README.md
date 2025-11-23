# 🧭 Lesson 3: パンくずリスト

## 🎯 このレッスンの目標

- パンくずリストの役割を理解できる
- シンプルなパンくずリストを実装できる
- 構造化データ（Schema.org）を理解できる

---

## 📖 基礎知識（What）

### パンくずリストとは

ユーザーの現在位置を示すナビゲーション：

```text
ホーム > カテゴリ > 記事タイトル
```

### SEOとアクセシビリティへの効果

- **SEO**：検索エンジンがサイト構造を理解しやすい
- **UX**：ユーザーが現在位置を把握できる
- **構造化データ**：検索結果に表示される

---

## 💻 実践（How）

### シンプルなパンくずリスト

```php
/**
 * パンくずリストを表示
 */
function my_theme_breadcrumb() {
    if (is_front_page()) {
        return;
    }

    echo '<nav class="breadcrumb" aria-label="' . esc_attr__('Breadcrumb', 'my-theme') . '">';
    echo '<ol class="breadcrumb-list">';

    // ホーム
    echo '<li class="breadcrumb-item">';
    echo '<a href="' . esc_url(home_url('/')) . '">' . esc_html__('ホーム', 'my-theme') . '</a>';
    echo '</li>';

    if (is_category() || is_single()) {
        // カテゴリ
        $categories = get_the_category();
        if ($categories) {
            $category = $categories[0];
            echo '<li class="breadcrumb-item">';
            echo '<a href="' . esc_url(get_category_link($category->term_id)) . '">';
            echo esc_html($category->name);
            echo '</a></li>';
        }
    }

    if (is_single()) {
        // 投稿タイトル
        echo '<li class="breadcrumb-item current">';
        echo '<span aria-current="page">' . esc_html(get_the_title()) . '</span>';
        echo '</li>';
    } elseif (is_page()) {
        // 固定ページ
        echo '<li class="breadcrumb-item current">';
        echo '<span aria-current="page">' . esc_html(get_the_title()) . '</span>';
        echo '</li>';
    } elseif (is_category()) {
        // カテゴリアーカイブ
        echo '<li class="breadcrumb-item current">';
        echo '<span aria-current="page">' . esc_html(single_cat_title('', false)) . '</span>';
        echo '</li>';
    } elseif (is_search()) {
        echo '<li class="breadcrumb-item current">';
        echo '<span aria-current="page">' . esc_html__('検索結果', 'my-theme') . '</span>';
        echo '</li>';
    } elseif (is_404()) {
        echo '<li class="breadcrumb-item current">';
        echo '<span aria-current="page">' . esc_html__('404', 'my-theme') . '</span>';
        echo '</li>';
    }

    echo '</ol>';
    echo '</nav>';
}
```

### 使用方法

```php
// テンプレートで呼び出し
<?php my_theme_breadcrumb(); ?>
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ パンくずリストはUXとSEOに効果的
- ✅ `aria-label` と `aria-current` でアクセシビリティ向上
- ✅ エスケープ処理を忘れずに

### Phase 4 完了！

👉 **[Phase 5: カスタマイザーとブロックエディタへ](../../phase5-customizer-blocks/README.md)**

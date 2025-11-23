# 📖 Lesson 4 解答例: アクセシビリティ

## 演習 4-1: スキップリンク

**header.php**

```php
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>

<a class="skip-link screen-reader-text" href="#primary">
    <?php esc_html_e('コンテンツへスキップ', 'my-theme'); ?>
</a>

<!-- ヘッダー -->
```

**index.php**

```php
<main id="primary" class="site-main">
    <!-- コンテンツ -->
</main>
```

**style.css**

```css
.screen-reader-text {
    border: 0;
    clip: rect(1px, 1px, 1px, 1px);
    clip-path: inset(50%);
    height: 1px;
    margin: -1px;
    overflow: hidden;
    padding: 0;
    position: absolute;
    width: 1px;
    word-wrap: normal !important;
}

.screen-reader-text:focus {
    background-color: #f1f1f1;
    border-radius: 3px;
    box-shadow: 0 0 2px 2px rgba(0, 0, 0, 0.6);
    clip: auto !important;
    clip-path: none;
    color: #21759b;
    display: block;
    font-size: 14px;
    font-weight: bold;
    height: auto;
    left: 5px;
    line-height: normal;
    padding: 15px 23px 14px;
    text-decoration: none;
    top: 5px;
    width: auto;
    z-index: 100000;
}
```

---

## 演習 4-2: フォームのアクセシビリティ

```php
<form role="search" method="get" class="search-form" action="<?php echo esc_url(home_url('/')); ?>">
    <label for="search-field" class="screen-reader-text">
        <?php esc_html_e('検索:', 'my-theme'); ?>
    </label>
    <input type="search"
           id="search-field"
           class="search-field"
           placeholder="<?php esc_attr_e('検索...', 'my-theme'); ?>"
           value="<?php echo get_search_query(); ?>"
           name="s"
           aria-label="<?php esc_attr_e('サイト内を検索', 'my-theme'); ?>">
    <button type="submit" class="search-submit" aria-label="<?php esc_attr_e('検索を実行', 'my-theme'); ?>">
        <span class="screen-reader-text"><?php esc_html_e('検索', 'my-theme'); ?></span>
        <svg aria-hidden="true" focusable="false"><!-- アイコン --></svg>
    </button>
</form>
```

### アクセシビリティのポイント

| 属性 | 目的 |
|------|------|
| `role="search"` | 検索フォームであることを示す |
| `label` + `for` | 入力欄とラベルを関連付け |
| `aria-label` | スクリーンリーダー向けの説明 |
| `aria-hidden="true"` | 装飾的な要素を読み上げから除外 |
| `.screen-reader-text` | 視覚的には非表示だがスクリーンリーダーで読める |

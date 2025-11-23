# 🔒 Lesson 4: アクセシビリティ

## 🎯 このレッスンの目標

- アクセシビリティの基本を理解できる
- ARIA属性を適切に使用できる
- キーボードナビゲーションに対応できる

---

## 📖 基礎知識（What）

### アクセシビリティとは

すべてのユーザー（視覚障害、聴覚障害、運動障害など）が使いやすいWebサイトを作ること。

### 基本的なマークアップ

```php
<!-- ランドマーク -->
<header role="banner">
    <nav aria-label="<?php esc_attr_e('Primary Menu', 'my-theme'); ?>">
        <!-- メニュー -->
    </nav>
</header>

<main role="main">
    <!-- コンテンツ -->
</main>

<aside role="complementary" aria-label="<?php esc_attr_e('Sidebar', 'my-theme'); ?>">
    <!-- サイドバー -->
</aside>

<footer role="contentinfo">
    <!-- フッター -->
</footer>
```

### スキップリンク

```php
<a class="skip-link screen-reader-text" href="#main">
    <?php esc_html_e('コンテンツへスキップ', 'my-theme'); ?>
</a>

<main id="main">
    <!-- コンテンツ -->
</main>
```

```css
.screen-reader-text {
    clip: rect(1px, 1px, 1px, 1px);
    position: absolute !important;
    height: 1px;
    width: 1px;
    overflow: hidden;
}

.screen-reader-text:focus {
    clip: auto !important;
    display: block;
    height: auto;
    width: auto;
    position: fixed;
    top: 5px;
    left: 5px;
    z-index: 100000;
    background: #fff;
    padding: 15px;
}
```

### フォームのアクセシビリティ

```php
<label for="search-input">
    <?php esc_html_e('検索', 'my-theme'); ?>
</label>
<input type="search"
       id="search-input"
       name="s"
       aria-describedby="search-help">
<p id="search-help" class="screen-reader-text">
    <?php esc_html_e('検索キーワードを入力してください', 'my-theme'); ?>
</p>
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ セマンティックなHTMLを使用
- ✅ `aria-label` で目的を説明
- ✅ スキップリンクを提供
- ✅ フォームは `label` と `for` で関連付け

### Phase 7 完了！

おめでとう！WordPressテーマ開発の基礎を学び終えました！

👉 **実践プロジェクト**で学んだことを活かしてオリジナルテーマを作ってみよう！

# 💪 Lesson 3 演習: WordPressループ

## 📝 基礎編

### 演習 3-1: 基本ループの作成

**課題**：投稿一覧を表示する基本的なループを作成してください。

**要件**：
- タイトル（リンク付き）
- 投稿日
- 抜粋

---

### 演習 3-2: 条件分岐の追加

**課題**：演習3-1に以下を追加してください。

- アイキャッチ画像がある場合のみ表示
- 投稿がない場合のメッセージ

---

### 演習 3-3: 穴埋め問題

```php
<?php if (???) : ?>
    <?php while (???) : ???; ?>
        <h2><?php ???; ?></h2>
        <p><?php ???; ?></p>
    <?php endwhile; ?>
<?php endif; ?>
```

---

## 🔒 セキュリティチャレンジ

### 演習 3-4: 脆弱なコードの修正

```php
<?php while (have_posts()) : the_post(); ?>
    <h2><?php echo get_the_title(); ?></h2>
    <time><?php echo get_the_date(); ?></time>
    <p><?php echo $post->post_excerpt; ?></p>
<?php endwhile; ?>
```

---

## 📖 解答例

👉 **[解答例を見る](solutions/README.md)**

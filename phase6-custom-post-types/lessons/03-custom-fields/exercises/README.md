# 💪 Lesson 3 演習: カスタムフィールド

## 📝 基礎編

### 演習 3-1: カスタムフィールドの表示

**課題**：「project_url」カスタムフィールドを安全に表示するコードを書いてください。

---

## 🔒 セキュリティチャレンジ

### 演習 3-2: 脆弱なコードの修正

```php
<p><?php echo get_post_meta(get_the_ID(), 'description', true); ?></p>
<a href="<?php echo get_post_meta(get_the_ID(), 'link', true); ?>">Link</a>
```

---

## 📖 解答例

👉 **[解答例を見る](solutions/README.md)**

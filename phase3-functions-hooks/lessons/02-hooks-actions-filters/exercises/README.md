# 💪 Lesson 2 演習: フック

## 📝 基礎編

### 演習 2-1: アクションフック

**課題**：`after_setup_theme` フックでテーマセットアップ関数を登録してください。

---

### 演習 2-2: フィルターフック

**課題**：抜粋の長さを25語に、「続きを読む」を「...」に変更してください。

---

### 演習 2-3: body_classフィルター

**課題**：`body_class` フィルターで、ログインユーザーに `logged-in-user` クラスを追加してください。

---

## 🔒 セキュリティチャレンジ

### 演習 2-4: 安全なフィルター実装

```php
function my_excerpt_more($more) {
    return '<a href="' . get_permalink() . '">Read more</a>';
}
add_filter('excerpt_more', 'my_excerpt_more');
```

問題点を指摘し、修正してください。

---

## 📖 解答例

👉 **[解答例を見る](solutions/README.md)**

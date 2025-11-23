# 📦 Lesson 3: カスタムフィールド

## 🎯 このレッスンの目標

- カスタムフィールドの概念を理解できる
- get_post_meta()でメタデータを取得できる
- 安全にカスタムフィールドを表示できる

---

## 📖 基礎知識（What）

### カスタムフィールドとは

投稿に追加のメタデータを保存する仕組み。

### メタデータの取得

```php
// 単一の値を取得
$project_url = get_post_meta(get_the_ID(), 'project_url', true);

// 複数の値を取得
$skills = get_post_meta(get_the_ID(), 'skills', false);
```

### 安全な表示

```php
<?php
$project_url = get_post_meta(get_the_ID(), 'project_url', true);
if ($project_url) :
?>
    <a href="<?php echo esc_url($project_url); ?>">
        <?php esc_html_e('プロジェクトを見る', 'my-theme'); ?>
    </a>
<?php endif; ?>

<?php
$client_name = get_post_meta(get_the_ID(), 'client_name', true);
if ($client_name) :
?>
    <p>クライアント: <?php echo esc_html($client_name); ?></p>
<?php endif; ?>
```

---

## 🔒 セキュリティの重要性

カスタムフィールドの値は**必ずエスケープ**：

```php
// ❌ 危険
echo get_post_meta(get_the_ID(), 'custom_field', true);

// ✅ 安全
echo esc_html(get_post_meta(get_the_ID(), 'custom_field', true));
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `get_post_meta()` でカスタムフィールドを取得
- ✅ 第3引数 `true` で単一値、`false` で配列
- ✅ 表示時は必ずエスケープ処理

### Phase 6 完了！

👉 **[Phase 7: セキュリティとパフォーマンスへ](../../phase7-security-performance/README.md)**

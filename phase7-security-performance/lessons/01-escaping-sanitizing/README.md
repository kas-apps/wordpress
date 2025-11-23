# 🔒 Lesson 1: エスケープとサニタイズ

## 🎯 このレッスンの目標

- エスケープとサニタイズの違いを理解できる
- 適切なエスケープ関数を選択できる
- 安全なデータ処理を実装できる

---

## 📖 基礎知識（What）

### エスケープ vs サニタイズ

| 処理 | タイミング | 目的 |
|------|-----------|------|
| **サニタイズ** | 入力時 | データを検証・整形 |
| **エスケープ** | 出力時 | データを無害化して表示 |

### エスケープ関数

```php
// HTMLコンテキスト
echo esc_html($text);          // <, >, & などをエスケープ

// HTML属性
echo '<div class="' . esc_attr($class) . '">';

// URL
echo '<a href="' . esc_url($url) . '">';

// JavaScript
echo '<script>var name = "' . esc_js($name) . '";</script>';

// 許可されたHTMLのみ
echo wp_kses($html, array(
    'a'      => array('href' => array(), 'title' => array()),
    'strong' => array(),
    'em'     => array(),
));

// 投稿コンテンツ用
echo wp_kses_post($content);
```

### サニタイズ関数

```php
// テキストフィールド
$clean = sanitize_text_field($_POST['name']);

// メールアドレス
$email = sanitize_email($_POST['email']);

// URL
$url = esc_url_raw($_POST['website']);

// 整数
$id = absint($_POST['id']);

// ファイル名
$filename = sanitize_file_name($_POST['filename']);

// HTMLクラス
$class = sanitize_html_class($_POST['class']);

// キー（英数字とアンダースコアのみ）
$key = sanitize_key($_POST['key']);
```

---

## 💻 実践（How）

### 安全なフォーム処理

```php
// フォームからのデータを処理
if (isset($_POST['submit'])) {
    // Nonce検証（後のレッスンで詳しく説明）
    if (!wp_verify_nonce($_POST['my_nonce'], 'my_action')) {
        die('Security check failed');
    }

    // サニタイズ
    $name = sanitize_text_field(wp_unslash($_POST['name']));
    $email = sanitize_email($_POST['email']);
    $message = sanitize_textarea_field(wp_unslash($_POST['message']));

    // 処理...
}

// 表示時はエスケープ
?>
<p>名前: <?php echo esc_html($name); ?></p>
<p>メール: <?php echo esc_html($email); ?></p>
```

### よくあるパターン

```php
// カスタムフィールドの表示
$custom_value = get_post_meta(get_the_ID(), 'custom_field', true);
echo esc_html($custom_value);

// URLの表示
$link = get_post_meta(get_the_ID(), 'external_link', true);
if ($link) {
    echo '<a href="' . esc_url($link) . '">' . esc_html__('リンク', 'my-theme') . '</a>';
}

// 属性の出力
$bg_color = get_theme_mod('bg_color', '#ffffff');
echo '<div style="background-color: ' . esc_attr($bg_color) . ';">';
```

---

## 🚨 セキュリティチェックリスト

すべての出力で確認：

- [ ] HTMLテキスト → `esc_html()`
- [ ] HTML属性 → `esc_attr()`
- [ ] URL → `esc_url()`
- [ ] JavaScript → `esc_js()`
- [ ] SQL → `$wpdb->prepare()`
- [ ] ユーザー入力 → `sanitize_*()` + エスケープ

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ **サニタイズは入力時**、**エスケープは出力時**
- ✅ コンテキストに応じたエスケープ関数を選択
- ✅ ユーザー入力は必ずサニタイズ + エスケープ

### 次のレッスン

👉 **[Lesson 2: Nonceセキュリティへ](../02-nonce-security/README.md)**

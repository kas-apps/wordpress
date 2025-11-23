# 🔒 Lesson 2: Nonceセキュリティ

## 🎯 このレッスンの目標

- Nonceの役割を理解できる
- フォームにNonceを実装できる
- Ajax処理でNonceを検証できる

---

## 📖 基礎知識（What）

### Nonceとは

**Number used ONCE** - CSRF（クロスサイトリクエストフォージェリ）攻撃を防ぐためのトークン。

リクエストが正当なユーザーからのものか検証する。

### フォームでの使用

```php
// フォームにNonceフィールドを追加
<form method="post">
    <?php wp_nonce_field('my_action', 'my_nonce'); ?>
    <input type="text" name="data">
    <button type="submit">送信</button>
</form>

// 処理時に検証
if (isset($_POST['my_nonce'])) {
    if (!wp_verify_nonce($_POST['my_nonce'], 'my_action')) {
        die('Security check failed');
    }
    // 安全に処理を実行
}
```

### AjaxでのNonce

```php
// PHPでNonceを渡す
function my_theme_scripts() {
    wp_enqueue_script('my-ajax', get_template_directory_uri() . '/js/ajax.js', array('jquery'));
    wp_localize_script('my-ajax', 'myAjax', array(
        'ajaxUrl' => admin_url('admin-ajax.php'),
        'nonce'   => wp_create_nonce('my_ajax_nonce'),
    ));
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');

// Ajax処理でNonce検証
function my_ajax_handler() {
    check_ajax_referer('my_ajax_nonce', 'nonce');

    // 処理...

    wp_send_json_success(array('message' => 'Success'));
}
add_action('wp_ajax_my_action', 'my_ajax_handler');
add_action('wp_ajax_nopriv_my_action', 'my_ajax_handler');
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ **Nonce**はCSRF攻撃を防ぐトークン
- ✅ `wp_nonce_field()` でフォームにNonceを追加
- ✅ `wp_verify_nonce()` で検証
- ✅ Ajaxは `check_ajax_referer()` で検証

### 次のレッスン

👉 **[Lesson 3: パフォーマンスへ](../03-performance/README.md)**

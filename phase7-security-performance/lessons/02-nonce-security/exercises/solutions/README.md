# 📖 Lesson 2 解答例: Nonceセキュリティ

## 演習 2-1: フォームにNonceを追加

```php
<form method="post" action="">
    <?php wp_nonce_field('contact_form_action', 'contact_form_nonce'); ?>

    <label for="name"><?php esc_html_e('名前', 'my-theme'); ?></label>
    <input type="text" id="name" name="name" required>

    <label for="email"><?php esc_html_e('メール', 'my-theme'); ?></label>
    <input type="email" id="email" name="email" required>

    <label for="message"><?php esc_html_e('メッセージ', 'my-theme'); ?></label>
    <textarea id="message" name="message" required></textarea>

    <button type="submit" name="submit">
        <?php esc_html_e('送信', 'my-theme'); ?>
    </button>
</form>
```

---

## 演習 2-2: Nonce検証

```php
<?php
if (isset($_POST['submit'])) {
    // Nonce検証
    if (!isset($_POST['contact_form_nonce']) ||
        !wp_verify_nonce($_POST['contact_form_nonce'], 'contact_form_action')) {
        wp_die(__('セキュリティチェックに失敗しました。', 'my-theme'));
    }

    // サニタイズ
    $name = sanitize_text_field(wp_unslash($_POST['name']));
    $email = sanitize_email($_POST['email']);
    $message = sanitize_textarea_field(wp_unslash($_POST['message']));

    // バリデーション
    if (empty($name) || empty($email) || empty($message)) {
        $error = __('すべてのフィールドを入力してください。', 'my-theme');
    } elseif (!is_email($email)) {
        $error = __('有効なメールアドレスを入力してください。', 'my-theme');
    } else {
        // メール送信などの処理
        $success = true;
    }
}
?>
```

### 完全なフォーム処理

```php
<?php
$success = false;
$error = '';

if (isset($_POST['submit'])) {
    if (!wp_verify_nonce($_POST['contact_form_nonce'] ?? '', 'contact_form_action')) {
        $error = __('セキュリティエラー', 'my-theme');
    } else {
        $name = sanitize_text_field(wp_unslash($_POST['name'] ?? ''));
        $email = sanitize_email($_POST['email'] ?? '');
        $message = sanitize_textarea_field(wp_unslash($_POST['message'] ?? ''));

        if ($name && $email && $message && is_email($email)) {
            // 処理成功
            $success = true;
        } else {
            $error = __('入力内容を確認してください。', 'my-theme');
        }
    }
}

if ($success) :
?>
    <p class="success"><?php esc_html_e('送信しました！', 'my-theme'); ?></p>
<?php else : ?>
    <?php if ($error) : ?>
        <p class="error"><?php echo esc_html($error); ?></p>
    <?php endif; ?>
    <!-- フォームを表示 -->
<?php endif; ?>
```

# 📖 Lesson 3 解答例: アセットの読み込み

## 演習 3-1: CSS読み込み

```php
function my_theme_styles() {
    wp_enqueue_style(
        'my-theme-style',
        get_stylesheet_uri(),
        array(),
        wp_get_theme()->get('Version')
    );

    wp_enqueue_style(
        'my-theme-custom',
        get_template_directory_uri() . '/assets/css/custom.css',
        array('my-theme-style'),
        '1.0.0'
    );
}
add_action('wp_enqueue_scripts', 'my_theme_styles');
```

---

## 演習 3-2: JavaScript読み込み

```php
function my_theme_scripts() {
    wp_enqueue_script(
        'my-theme-main',
        get_template_directory_uri() . '/assets/js/main.js',
        array('jquery'),
        '1.0.0',
        true
    );
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');
```

---

## 🔒 演習 3-3: wp_localize_script

```php
function my_theme_scripts() {
    wp_enqueue_script(
        'my-theme-ajax',
        get_template_directory_uri() . '/assets/js/ajax.js',
        array('jquery'),
        '1.0.0',
        true
    );

    wp_localize_script('my-theme-ajax', 'myThemeAjax', array(
        'ajaxUrl' => admin_url('admin-ajax.php'),
        'nonce'   => wp_create_nonce('my_theme_ajax_nonce'),
    ));
}
add_action('wp_enqueue_scripts', 'my_theme_scripts');
```

**JavaScript側での使用**：

```javascript
jQuery.ajax({
    url: myThemeAjax.ajaxUrl,
    type: 'POST',
    data: {
        action: 'my_theme_action',
        nonce: myThemeAjax.nonce,
    },
    success: function(response) {
        console.log(response);
    }
});
```

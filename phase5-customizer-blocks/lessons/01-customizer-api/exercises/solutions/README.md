# 📖 Lesson 1 解答例: Customizer API

## 演習 1-1: カラー設定

```php
function my_theme_customize_register($wp_customize) {
    $wp_customize->add_section('my_theme_header', array(
        'title'    => __('ヘッダー設定', 'my-theme'),
        'priority' => 30,
    ));

    $wp_customize->add_setting('header_bg_color', array(
        'default'           => '#ffffff',
        'sanitize_callback' => 'sanitize_hex_color',
    ));

    $wp_customize->add_control(new WP_Customize_Color_Control(
        $wp_customize,
        'header_bg_color',
        array(
            'label'   => __('ヘッダー背景色', 'my-theme'),
            'section' => 'my_theme_header',
        )
    ));
}
add_action('customize_register', 'my_theme_customize_register');

// CSSを出力
function my_theme_customizer_css() {
    $header_bg = get_theme_mod('header_bg_color', '#ffffff');
    ?>
    <style>
        .site-header { background-color: <?php echo esc_attr($header_bg); ?>; }
    </style>
    <?php
}
add_action('wp_head', 'my_theme_customizer_css');
```

---

## 演習 1-2: テキスト設定

```php
$wp_customize->add_setting('footer_copyright', array(
    'default'           => '© ' . date('Y') . ' My Site',
    'sanitize_callback' => 'sanitize_text_field',
));

$wp_customize->add_control('footer_copyright', array(
    'label'   => __('コピーライト', 'my-theme'),
    'section' => 'my_theme_footer',
    'type'    => 'text',
));

// 使用
$copyright = get_theme_mod('footer_copyright', '© ' . date('Y'));
echo esc_html($copyright);
```

---

## 🔒 演習 1-3: サニタイズ

### 問題点

`sanitize_callback` がない → XSS脆弱性

### 修正後

```php
$wp_customize->add_setting('footer_text', array(
    'default'           => 'Copyright 2024',
    'sanitize_callback' => 'sanitize_text_field',
));
```

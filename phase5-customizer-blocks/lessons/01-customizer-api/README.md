# 🎛️ Lesson 1: Customizer API

## 🎯 このレッスンの目標

- Customizer APIの基本構造を理解できる
- セクション、設定、コントロールを追加できる
- サニタイズ処理を正しく実装できる

---

## 📖 基礎知識（What）

### Customizer APIの構造

```text
セクション (Section)
└── 設定 (Setting) + コントロール (Control)
    └── 設定 (Setting) + コントロール (Control)
```

### 基本的な実装

```php
function my_theme_customize_register($wp_customize) {
    // セクションの追加
    $wp_customize->add_section('my_theme_colors', array(
        'title'    => __('テーマカラー', 'my-theme'),
        'priority' => 30,
    ));

    // 設定の追加
    $wp_customize->add_setting('primary_color', array(
        'default'           => '#0073aa',
        'sanitize_callback' => 'sanitize_hex_color',
        'transport'         => 'refresh',
    ));

    // コントロールの追加
    $wp_customize->add_control(new WP_Customize_Color_Control(
        $wp_customize,
        'primary_color',
        array(
            'label'    => __('メインカラー', 'my-theme'),
            'section'  => 'my_theme_colors',
            'settings' => 'primary_color',
        )
    ));
}
add_action('customize_register', 'my_theme_customize_register');
```

### 設定値の使用

```php
// テンプレートで使用
$primary_color = get_theme_mod('primary_color', '#0073aa');

// CSSとして出力
function my_theme_customizer_css() {
    $primary_color = get_theme_mod('primary_color', '#0073aa');
    ?>
    <style type="text/css">
        .site-header {
            background-color: <?php echo esc_attr($primary_color); ?>;
        }
    </style>
    <?php
}
add_action('wp_head', 'my_theme_customizer_css');
```

### サニタイズ関数

| 関数 | 用途 |
|------|------|
| `sanitize_hex_color` | カラーコード |
| `sanitize_text_field` | テキスト |
| `absint` | 正の整数 |
| `sanitize_email` | メールアドレス |
| `esc_url_raw` | URL |

---

## 🔒 セキュリティの重要性

カスタマイザーの設定値は**必ずサニタイズ**する：

```php
// ❌ 危険
$wp_customize->add_setting('my_setting', array(
    'default' => '',
));

// ✅ 安全
$wp_customize->add_setting('my_setting', array(
    'default'           => '',
    'sanitize_callback' => 'sanitize_text_field',
));
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `customize_register` フックで登録
- ✅ `add_section` → `add_setting` → `add_control`
- ✅ `sanitize_callback` は必須
- ✅ `get_theme_mod()` で値を取得

### 次のレッスン

👉 **[Lesson 2: ブロックエディタ対応へ](../02-block-editor-support/README.md)**

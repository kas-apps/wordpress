# 🧭 Lesson 1: カスタムメニュー

## 🎯 このレッスンの目標

- register_nav_menus()でメニュー位置を登録できる
- wp_nav_menu()でメニューを表示できる
- メニューのカスタマイズオプションを理解できる

---

## 📖 基礎知識（What）

### メニュー位置の登録

```php
function my_theme_setup() {
    register_nav_menus(array(
        'primary' => __('Primary Menu', 'my-theme'),
        'footer'  => __('Footer Menu', 'my-theme'),
        'mobile'  => __('Mobile Menu', 'my-theme'),
    ));
}
add_action('after_setup_theme', 'my_theme_setup');
```

### メニューの表示

```php
<?php
wp_nav_menu(array(
    'theme_location' => 'primary',        // 登録した位置
    'menu_class'     => 'primary-menu',   // ulのクラス
    'container'      => 'nav',            // ラッパー要素
    'container_class'=> 'main-navigation',// ラッパーのクラス
    'fallback_cb'    => false,            // メニュー未設定時の処理
    'depth'          => 2,                // 階層の深さ
));
?>
```

### wp_nav_menu()のオプション

| オプション | 説明 | デフォルト |
|-----------|------|-----------|
| `theme_location` | メニュー位置 | '' |
| `menu_class` | ulのクラス | 'menu' |
| `container` | ラッパー要素 | 'div' |
| `container_class` | ラッパーのクラス | 'menu-{menu slug}-container' |
| `fallback_cb` | メニュー未設定時 | 'wp_page_menu' |
| `depth` | 階層の深さ | 0（無制限） |

---

## 💻 実践（How）

### header.phpでの使用

```php
<header class="site-header">
    <div class="site-branding">
        <?php if (has_custom_logo()) : ?>
            <?php the_custom_logo(); ?>
        <?php else : ?>
            <a href="<?php echo esc_url(home_url('/')); ?>">
                <?php bloginfo('name'); ?>
            </a>
        <?php endif; ?>
    </div>

    <nav class="main-navigation" aria-label="<?php esc_attr_e('Primary Menu', 'my-theme'); ?>">
        <?php
        wp_nav_menu(array(
            'theme_location' => 'primary',
            'menu_class'     => 'primary-menu',
            'container'      => false,
            'fallback_cb'    => false,
        ));
        ?>
    </nav>
</header>
```

### メニューがあるか確認

```php
<?php if (has_nav_menu('primary')) : ?>
    <nav class="main-navigation">
        <?php wp_nav_menu(array('theme_location' => 'primary')); ?>
    </nav>
<?php endif; ?>
```

---

## 🤖 バイブコーディング実践

### AIへの指示例

```text
✅ 良い指示：
「WordPressのカスタムメニューを実装してください：
1. functions.phpで3つのメニュー位置を登録（primary, footer, mobile）
2. header.phpでprimaryメニューを表示（container: nav, aria-label付き）
3. footer.phpでfooterメニューを表示（depth: 1）
4. メニュー未設定時はフォールバックなし
アクセシビリティを考慮してください。」
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ `register_nav_menus()` でメニュー位置を登録
- ✅ `wp_nav_menu()` でメニューを表示
- ✅ `has_nav_menu()` でメニュー有無を確認
- ✅ `aria-label` でアクセシビリティ向上

### 次のレッスン

👉 **[Lesson 2: ウィジェットエリアへ](../02-widget-areas/README.md)**

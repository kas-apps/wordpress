# 🎛️ Lesson 3: theme.json

## 🎯 このレッスンの目標

- theme.jsonの役割を理解できる
- カラーパレットやフォントサイズを設定できる
- ブロックのスタイル設定ができる

---

## 📖 基礎知識（What）

### theme.jsonとは

WordPress 5.8以降で導入された、テーマ設定をJSONで定義するファイル。

### 基本構造

```json
{
  "$schema": "https://schemas.wp.org/trunk/theme.json",
  "version": 2,
  "settings": {
    "color": {
      "palette": [
        {
          "slug": "primary",
          "color": "#0073aa",
          "name": "Primary"
        },
        {
          "slug": "secondary",
          "color": "#23282d",
          "name": "Secondary"
        }
      ]
    },
    "typography": {
      "fontSizes": [
        {
          "slug": "small",
          "size": "14px",
          "name": "Small"
        },
        {
          "slug": "medium",
          "size": "16px",
          "name": "Medium"
        },
        {
          "slug": "large",
          "size": "20px",
          "name": "Large"
        }
      ]
    },
    "layout": {
      "contentSize": "800px",
      "wideSize": "1200px"
    }
  },
  "styles": {
    "color": {
      "background": "#ffffff",
      "text": "#333333"
    },
    "typography": {
      "fontFamily": "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif",
      "fontSize": "16px",
      "lineHeight": "1.6"
    },
    "elements": {
      "link": {
        "color": {
          "text": "#0073aa"
        }
      }
    }
  }
}
```

### 機能の有効化/無効化

```json
{
  "settings": {
    "color": {
      "custom": true,
      "customGradient": false
    },
    "typography": {
      "customFontSize": true,
      "dropCap": false
    },
    "spacing": {
      "padding": true,
      "margin": true
    }
  }
}
```

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

## ✅ まとめ

- ✅ theme.jsonはテーマ設定をJSON形式で定義
- ✅ `settings` で機能設定、`styles` でスタイル設定
- ✅ カラーパレット、フォントサイズを統一管理

### Phase 5 完了！

👉 **[Phase 6: カスタム投稿タイプへ](../../phase6-custom-post-types/README.md)**

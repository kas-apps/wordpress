# 📖 Lesson 3 解答例: theme.json

## 演習 3-1: カラーパレット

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
        },
        {
          "slug": "accent",
          "color": "#e74c3c",
          "name": "Accent"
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
    }
  }
}
```

### CSSでの使用

theme.jsonで定義した色は以下のCSS変数として使用可能：

```css
.my-element {
    background-color: var(--wp--preset--color--primary);
    color: var(--wp--preset--color--secondary);
}
```

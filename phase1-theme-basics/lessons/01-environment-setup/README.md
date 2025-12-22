# 🛠️ Lesson 1: 開発環境のセットアップ

## 🎯 このレッスンの目標

このレッスンを終えると、以下のことができるようになります：

- Local(by WP Engine)をインストールできる
- WordPressの開発用サイトを作成できる
- デバッグモードを有効にできる
- 開発に必要なツールを準備できる

---

## 💡 なぜ開発環境が必要？（Why）

### ローカル開発環境のメリット

WordPressテーマを開発するとき、本番サーバーで直接作業するのは危険だ。

- 🚨 エラーでサイトが表示されなくなる可能性
- 🚨 他のユーザーに影響を与える
- 🚨 変更を元に戻すのが大変

**ローカル開発環境**を使えば：

- ✅ 自分のPCで安全にテストできる
- ✅ 何度でもやり直せる
- ✅ インターネット接続なしでも開発できる
- ✅ 高速に動作する

---

## 📖 基礎知識（What）

### 開発環境に必要なもの

WordPressを動かすには、以下が必要：

| 要素 | 役割 | 例 |
|------|------|-----|
| **Webサーバー** | HTTPリクエストを処理 | Apache, Nginx |
| **PHP** | WordPressのコードを実行 | PHP 8.0以上推奨 |
| **データベース** | 投稿やユーザー情報を保存 | MySQL, MariaDB |
| **WordPress本体** | CMS本体 | 最新版推奨 |

これらをまとめてインストールしてくれるのが **Local** だ！

### Local(by WP Engine)とは

Localは、WordPressのローカル開発環境を簡単に構築できる無料ツール。

**特徴**：

- 数クリックでWordPressサイトを作成
- 複数サイトを管理できる
- SSL（HTTPS）も自動設定
- Windows / Mac / Linux 対応

---

## 💻 実践（How）

### Step 1: Localのダウンロードとインストール

1. **公式サイトにアクセス**
   - <https://localwp.com/> にアクセス

2. **ダウンロード**
   - 「Download」ボタンをクリック
   - OS（Windows / Mac / Linux）を選択
   - メールアドレスを入力（任意）してダウンロード

3. **インストール**
   - ダウンロードしたファイルを実行
   - 画面の指示に従ってインストール

### Step 2: WordPressサイトの作成

1. **Localを起動**

2. **新しいサイトを作成**
   - 「Create a new site」をクリック
   - 「Create a new site」を選択して「Continue」

3. **サイト名を入力**
   - Site name: `my-theme-dev`（好きな名前でOK）
   - 「Continue」をクリック

4. **環境を選択**
   - 「Preferred」を選択（推奨設定）
   - または「Custom」で PHP 8.0 以上を選択
   - 「Continue」をクリック

5. **WordPress設定**
   - Username: `admin`
   - Password: 好きなパスワード
   - Email: 自分のメールアドレス
   - 「Add Site」をクリック

6. **完了を待つ**
   - 数分でWordPressサイトが作成される

### Step 3: サイトの確認

1. **サイトを開く**
   - Localでサイトを選択
   - 「Open site」ボタンをクリック
   - ブラウザでWordPressサイトが表示される

2. **管理画面にアクセス**
   - 「WP Admin」ボタンをクリック
   - ユーザー名とパスワードでログイン

### Step 4: デバッグモードの有効化

デバッグモードを有効にすると、エラーの詳細が表示されて開発しやすくなる。

1. **wp-config.phpを開く**
   - Localでサイトを選択
   - 「Go to site folder」をクリック
   - `app/public/wp-config.php` を開く

2. **デバッグ設定を追加**

   `/* That's all, stop editing! */` の**前**に以下を追加：

```php
// デバッグモードを有効化（開発時のみ）
define('WP_DEBUG', true);

// エラーログをファイルに出力
define('WP_DEBUG_LOG', true);

// エラーを画面に表示
define('WP_DEBUG_DISPLAY', true);

// 開発用のスクリプト・スタイルを使用
define('SCRIPT_DEBUG', true);
```

⚠️ **注意**：本番環境では `WP_DEBUG` を `false` にすること！

### Step 5: VS Codeの設定（推奨）

1. **VS Codeをインストール**
   - <https://code.visualstudio.com/> からダウンロード

2. **推奨拡張機能をインストール**
   - **PHP Intelephense**：PHP補完
   - **WordPress Snippets**：WordPress関数のスニペット
   - **EditorConfig**：コーディング規約

3. **テーマフォルダを開く**
   - Localでサイトを選択
   - 「Go to site folder」→ `app/public/wp-content/themes/`
   - VS Codeで開く

---

## 🤖 バイブコーディング実践

### AIへの指示例

開発環境でトラブルが起きたときの指示例：

```text
✅ 良い指示：
「Local(by WP Engine)でWordPressサイトを作成しましたが、
以下のエラーが表示されます。原因と解決方法を教えてください。
エラーメッセージ: [ここにエラーメッセージを貼り付け]」

✅ 良い指示：
「wp-config.phpでデバッグモードを有効にしたいです。
開発環境用の推奨設定を教えてください。
本番環境との切り替え方法も含めてください。」

❌ 曖昧な指示：
「WordPressが動きません」
```

### よくあるトラブルと解決方法

#### トラブル1: Localが起動しない

**原因**：他のソフトウェアがポートを使用している

**解決方法**：

- 他のローカル開発環境（MAMP、XAMPPなど）を停止
- Localの設定でポート番号を変更

#### トラブル2: サイトにアクセスできない

**原因**：サイトが起動していない

**解決方法**：

- Localでサイトを選択
- 「Start site」ボタンをクリック

#### トラブル3: 管理画面に入れない

**原因**：パスワードを忘れた

**解決方法**：

- Localでサイトを選択
- 「Utilities」タブを開く
- 「Reset admin password」を使用

---

## 💪 演習

👉 **[演習問題へ](exercises/README.md)**

---

## ✅ まとめ

このレッスンで学んだこと：

- ✅ **Local**はWordPressの開発環境を簡単に構築できるツール
- ✅ **デバッグモード**を有効にすると、エラーの詳細がわかる
- ✅ **wp-config.php**でWordPressの設定を変更できる
- ✅ **VS Code**と拡張機能で開発効率が上がる

### 次のレッスン

開発環境が整ったら、次はテーマの基本構造を学ぼう！

👉 **[Lesson 2: テーマの基本構造へ](../02-theme-structure/README.md)**

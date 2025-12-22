# 📖 Lesson 1 解答例: 開発環境のセットアップ

## 演習 1-1 〜 1-5 の解答

これらの演習は、実際の操作を通じて確認する実践型です。以下のチェックリストで確認してください。

### 演習 1-1: Localのインストール

- Localが起動し、メイン画面が表示されればOK

### 演習 1-2: WordPressサイトの作成

- サイトが作成され、ブラウザで表示されればOK
- 管理画面（/wp-admin/）にログインできればOK

### 演習 1-3: デバッグモードの有効化

**正しい設定**：

```php
/**
 * デバッグモードの設定（開発環境用）
 *
 * ⚠️ 注意: 本番環境では全て false に設定すること！
 */

// デバッグモードを有効化
define('WP_DEBUG', true);

// エラーログを wp-content/debug.log に出力
define('WP_DEBUG_LOG', true);

// エラーを画面に表示（開発時のみ true）
define('WP_DEBUG_DISPLAY', true);

// 圧縮されていないCSS/JSを使用（開発時のデバッグ用）
define('SCRIPT_DEBUG', true);
```

### 演習 1-4 & 1-5

- 複数サイトが作成・管理できればOK
- テーマフォルダの構造が理解できればOK

---

## 🔒 演習 1-6: デバッグ設定のセキュリティ

### 問題点

本番環境でデバッグ表示が有効になっていると：

1. **情報漏洩**：ファイルパス、関数名、エラー内容が表示される
2. **攻撃の手がかり**：攻撃者がシステムの脆弱性を発見しやすくなる
3. **ユーザー体験の低下**：エラーメッセージが表示されて見栄えが悪い

### 本番環境用の設定

```php
/**
 * デバッグモードの設定（本番環境用）
 */

// デバッグモードを無効化
define('WP_DEBUG', false);

// エラーログは出力（問題調査用）
define('WP_DEBUG_LOG', true);

// エラーを画面に表示しない
define('WP_DEBUG_DISPLAY', false);

// 圧縮されたCSS/JSを使用（パフォーマンス向上）
define('SCRIPT_DEBUG', false);

// PHP のエラー表示を無効化（二重の安全策）
@ini_set('display_errors', 0);
```

---

## 🏆 演習 1-7: 環境切り替えの仕組み

### 解答例1: サーバー名で判定

```php
<?php
/**
 * 環境に応じたデバッグ設定
 *
 * ローカル環境（.local ドメイン）では開発モード
 * それ以外は本番モード
 */

// サーバー名を取得（安全に）
$server_name = isset($_SERVER['SERVER_NAME']) ? $_SERVER['SERVER_NAME'] : '';

// 開発環境かどうかを判定
$is_local = (
    strpos($server_name, '.local') !== false ||
    strpos($server_name, 'localhost') !== false ||
    $server_name === '127.0.0.1'
);

if ($is_local) {
    // 開発環境
    define('WP_DEBUG', true);
    define('WP_DEBUG_LOG', true);
    define('WP_DEBUG_DISPLAY', true);
    define('SCRIPT_DEBUG', true);
} else {
    // 本番環境
    define('WP_DEBUG', false);
    define('WP_DEBUG_LOG', true);
    define('WP_DEBUG_DISPLAY', false);
    define('SCRIPT_DEBUG', false);
    @ini_set('display_errors', 0);
}
```

### 解答例2: 環境変数で判定

```php
<?php
/**
 * 環境変数を使った環境切り替え
 *
 * サーバーの環境変数 WP_ENV で判定
 * 例: SetEnv WP_ENV development（.htaccess）
 */

// 環境変数を取得（デフォルトは production）
$environment = getenv('WP_ENV') ?: 'production';

switch ($environment) {
    case 'development':
    case 'local':
        define('WP_DEBUG', true);
        define('WP_DEBUG_LOG', true);
        define('WP_DEBUG_DISPLAY', true);
        define('SCRIPT_DEBUG', true);
        break;

    case 'staging':
        define('WP_DEBUG', true);
        define('WP_DEBUG_LOG', true);
        define('WP_DEBUG_DISPLAY', false);
        define('SCRIPT_DEBUG', false);
        break;

    case 'production':
    default:
        define('WP_DEBUG', false);
        define('WP_DEBUG_LOG', true);
        define('WP_DEBUG_DISPLAY', false);
        define('SCRIPT_DEBUG', false);
        @ini_set('display_errors', 0);
        break;
}
```

### 解答例3: 設定ファイル分離

```php
<?php
/**
 * 環境別の設定ファイルを読み込む方法
 *
 * wp-config-local.php が存在すれば読み込む
 * 存在しなければデフォルト（本番）設定を使用
 */

// ローカル設定ファイルのパス
$local_config = dirname(__FILE__) . '/wp-config-local.php';

if (file_exists($local_config)) {
    // ローカル設定を読み込む（開発環境）
    require_once $local_config;
} else {
    // 本番環境のデフォルト設定
    define('WP_DEBUG', false);
    define('WP_DEBUG_LOG', true);
    define('WP_DEBUG_DISPLAY', false);
    define('SCRIPT_DEBUG', false);
}
```

**wp-config-local.php（.gitignoreに追加）**：

```php
<?php
/**
 * ローカル開発環境用の設定
 *
 * このファイルは .gitignore に追加して
 * リポジトリにコミットしないこと！
 */

// 直接アクセス防止
if (!defined('ABSPATH')) {
    exit;
}

define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', true);
define('SCRIPT_DEBUG', true);

// ローカル用のデータベース設定もここに記述可能
```

---

## 💡 学習のポイント

### なぜ環境を分けるのか

| 環境 | 目的 | デバッグ |
|------|------|---------|
| **開発** | コードを書く・テスト | 有効（詳細表示） |
| **ステージング** | 本番前の最終確認 | 有効（ログのみ） |
| **本番** | ユーザーが使用 | 無効（ログのみ） |

### セキュリティのベストプラクティス

1. **本番でデバッグ表示は絶対にOFF**
2. **機密情報（パスワード等）は環境変数で管理**
3. **ローカル設定ファイルはGitに含めない**
4. **エラーログは定期的に確認・削除**

---

## 🤖 AIへの確認指示例

自分の設定が正しいか確認したいときの指示例：

```text
「以下のwp-config.phpの設定をレビューしてください。
セキュリティ上の問題点があれば指摘してください。
また、開発環境と本番環境の切り替えが正しく行われるか確認してください。

[ここにコードを貼り付け]」
```

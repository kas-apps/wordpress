# バイブコーダーに贈るWordPressテーマ開発入門講座 🎨

AIと協働する新世代のエンジニアのための、実践的WordPressテーマ開発教材

## 📖 プロジェクト概要

このプロジェクトは、**バイブコーディング（AIを活用したコーディングスタイル）を実践する人**に向けた、WordPressテーマ開発の入門講座です。

単なる技術解説ではなく、「AIに的確な指示を出せるようになる」「生成されたコードを理解・修正できるようになる」ことを目的とした、実践的なカリキュラムを提供します。

## 🎯 このプロジェクトの目的

### バイブコーダーが得られるもの

- ✅ **AIとの共通言語**：WordPressの仕組みを理解し、的確な指示が出せる
- ✅ **コードリーディング力**：AIが生成したテーマコードを評価・修正できる
- ✅ **テーマ構造の理解**：テンプレート階層やWordPress関数の役割が分かる
- ✅ **セキュリティ意識**：AIが生成したコードの脆弱性を発見・修正できる
- ✅ **実践力**：オリジナルテーマを作成し、カスタマイズできる

### 従来の教材との違い

| 従来の教材             | このプロジェクト           |
| ---------------------- | -------------------------- |
| すべてを自分で書く前提 | AIと協働する前提          |
| 暗記重視               | 理解と応用重視             |
| 完璧な実装を目指す     | 効率的な指示と修正を目指す |
| 技術単体の学習         | 実践的な組み合わせ         |
| 既存テーマのカスタマイズ | ゼロからテーマを構築       |

### 前提知識

この講座を始める前に、以下の基礎知識があると学習がスムーズです：

- **HTML/CSS の基礎**：タグの役割、セレクタ、ボックスモデルなど
- **PHP の基礎**：変数、条件分岐、ループ、関数の基本

## 📚 カリキュラム構成

### Phase 0: はじめに - WordPressとテーマ開発 🌟

**目標**：WordPressの仕組みを理解し、テーマ開発の全体像を把握する

#### 学習内容

- なぜWordPressテーマ開発を学ぶの？
  - 世界の40%以上のWebサイトがWordPress
  - テーマ開発スキルの汎用性と需要
  - AIとの協働でテーマ開発が劇的に効率化
- WordPressの基本構造
  - WordPress本体・テーマ・プラグインの関係
  - データベースとファイルシステム
  - 管理画面と表示画面の仕組み
- テーマとは何か
  - テーマの役割（見た目と機能の定義）
  - 親テーマと子テーマの概念
  - テーマファイルの基本構成
- 開発環境の選択肢
  - Local（旧Local by Flywheel）
  - MAMP/XAMPP
  - Docker環境

#### バイブコーダー向けポイント

- 「AIがあるのに学ぶ必要ある？」という疑問に正面から答える
- WordPressの構造を知り、AIへの指示が的確になる
- セキュリティの重要性を理解し、AIが生成したコードをチェックできるようになる

👉 **[Phase 0の詳細を見る](phase0-intro/README.md)**

---

### Phase 1: 開発環境とテーマの基本構造 🛠️

**目標**：開発環境を構築し、最小構成のテーマを作成できる

#### 学習内容

- 開発環境のセットアップ
  - Local(by WP engine)のインストールと設定
  - WordPressのインストール
  - デバッグモードの有効化
  - 開発用プラグインの導入
- テーマの必須ファイル
  - style.css（テーマ情報の定義）
  - index.php（メインテンプレート）
  - functions.php（テーマの機能定義）
- テーマの有効化と確認
  - 管理画面からのテーマ切り替え
  - テーマのスクリーンショット設定
  - エラー確認とデバッグ

#### バイブコーダー向けポイント

- 「最小構成のWordPressテーマを作って」といった指示例
- style.cssのヘッダーコメントの書式確認
- functions.phpでのセキュリティ対策チェック

👉 **[Phase 1の詳細を見る](phase1-theme-basics/README.md)**

---

### Phase 2: テンプレート階層とループ 📄

**目標**：WordPressのテンプレート階層を理解し、基本的なループを実装できる

#### 学習内容

- テンプレート階層（Template Hierarchy）
  - WordPressがテンプレートを選択する仕組み
  - 主要なテンプレートファイルの役割
  - フォールバックの概念
- 基本テンプレートファイル
  - header.php / footer.php
  - sidebar.php
  - single.php（個別投稿）
  - page.php（固定ページ）
  - archive.php（アーカイブ）
  - 404.php（エラーページ）
- WordPressループ（The Loop）
  - ループの基本構造
  - have_posts() と the_post()
  - テンプレートタグの使い方
  - 投稿データの表示（the_title, the_content, the_excerpt）
- get_template_part()
  - テンプレートパーツの分割
  - 再利用可能なコンポーネント作成

#### バイブコーダー向けポイント

- 「ブログ一覧ページのテンプレートを作って」といった指示例
- ループ内でエスケープ処理が適切に行われているかの確認
- テンプレート階層の理解でAIへの指示が具体的に

👉 **[Phase 2の詳細を見る](phase2-templates/README.md)**

---

### Phase 3: WordPress関数とフック ⚡

**目標**：WordPress関数とフックシステムを使いこなせる

#### 学習内容

- 重要なWordPress関数
  - 投稿関連（get_the_title, get_the_content, get_the_permalink）
  - メディア関連（the_post_thumbnail, wp_get_attachment_image）
  - サイト情報（bloginfo, get_bloginfo, home_url）
  - 条件分岐タグ（is_home, is_single, is_page, is_archive）
- フックシステム
  - アクションフック（add_action）
  - フィルターフック（add_filter）
  - よく使うフック（wp_enqueue_scripts, after_setup_theme）
- アセットの読み込み
  - wp_enqueue_style()でCSSを読み込む
  - wp_enqueue_script()でJavaScriptを読み込む
  - 依存関係の管理
- テーマサポート機能
  - add_theme_support()
  - 投稿サムネイル、カスタムロゴ、タイトルタグ
  - HTML5サポート

#### バイブコーダー向けポイント

- 「CSSとJavaScriptを正しく読み込むfunctions.phpを書いて」といった指示例
- wp_enqueue_*の使い方が正しいかの確認
- フックの優先度と実行順序の理解

👉 **[Phase 3の詳細を見る](phase3-functions-hooks/README.md)**

---

### Phase 4: ナビゲーションとウィジェット 🧭

**目標**：カスタムメニューとウィジェットエリアを実装できる

#### 学習内容

- カスタムメニュー
  - register_nav_menus()でメニュー位置を登録
  - wp_nav_menu()でメニューを表示
  - メニューのカスタマイズオプション
  - Walker_Nav_Menuによる出力カスタマイズ
- ウィジェットエリア
  - register_sidebar()でウィジェットエリアを登録
  - dynamic_sidebar()でウィジェットを表示
  - ウィジェットのHTML構造カスタマイズ
- パンくずリスト
  - パンくずリストの実装方法
  - 構造化データ（Schema.org）対応

#### バイブコーダー向けポイント

- 「ヘッダーとフッターにカスタムメニューを追加して」といった指示例
- メニュー出力のアクセシビリティ対応確認
- ウィジェットエリアのセキュリティチェック

👉 **[Phase 4の詳細を見る](phase4-navigation-widgets/README.md)**

---

### Phase 5: カスタマイザーとブロックエディタ対応 🎛️

**目標**：テーマカスタマイザーとブロックエディタに対応したテーマを作成できる

#### 学習内容

- テーマカスタマイザー
  - Customizer APIの基本
  - セクション、設定、コントロールの追加
  - ライブプレビューの実装
  - サニタイズ処理
- ブロックエディタ（Gutenberg）対応
  - add_theme_support('editor-styles')
  - エディタースタイルの追加
  - ブロックパターンの登録
  - theme.jsonの基本
- ブロックテーマの基礎
  - クラシックテーマとブロックテーマの違い
  - テンプレートパーツとテンプレート
  - theme.jsonによるスタイル設定

#### バイブコーダー向けポイント

- 「カスタマイザーでヘッダー色を変更できるようにして」といった指示例
- カスタマイザーのサニタイズ処理が適切かの確認
- ブロックエディタとの互換性チェック

👉 **[Phase 5の詳細を見る](phase5-customizer-blocks/README.md)**

---

### Phase 6: カスタム投稿タイプとタクソノミー 📦

**目標**：カスタム投稿タイプとカスタムタクソノミーを作成・表示できる

#### 学習内容

- カスタム投稿タイプ
  - register_post_type()の使い方
  - 投稿タイプの設定オプション
  - カスタム投稿タイプ用テンプレート
- カスタムタクソノミー
  - register_taxonomy()の使い方
  - 階層型と非階層型の違い
  - タクソノミーテンプレート
- カスタムフィールド
  - カスタムフィールドの基本
  - get_post_meta()の使い方
  - ACF（Advanced Custom Fields）との連携

#### バイブコーダー向けポイント

- 「ポートフォリオ用のカスタム投稿タイプを作って」といった指示例
- register_post_type()の権限設定確認
- カスタムフィールド表示時のエスケープ処理チェック

👉 **[Phase 6の詳細を見る](phase6-custom-post-types/README.md)**

---

### Phase 7: セキュリティとパフォーマンス 🔒

**目標**：セキュアで高速なテーマを開発できる

#### 学習内容

- セキュリティ対策
  - データのエスケープ（esc_html, esc_attr, esc_url, wp_kses）
  - データのサニタイズ（sanitize_text_field, sanitize_email）
  - Nonce（ワンタイムトークン）の実装
  - SQLインジェクション対策（$wpdb->prepare）
  - XSS対策
- パフォーマンス最適化
  - 画像の最適化（srcset対応）
  - CSSとJavaScriptの最適化
  - データベースクエリの最適化
  - キャッシュの活用
- アクセシビリティ
  - ARIA属性の適切な使用
  - キーボードナビゲーション
  - スクリーンリーダー対応

#### バイブコーダー向けポイント

- AIが生成したコードのセキュリティチェックリスト
- エスケープ関数の使い分けの理解
- パフォーマンス測定ツールの使い方

👉 **[Phase 7の詳細を見る](phase7-security-performance/README.md)**

---

### Phase 8: 実践プロジェクト 🏗️

**目標**：学んだ技術すべてを使って実践的なWordPressテーマを構築

#### プロジェクト例

- ブログテーマ（シンプルな個人ブログ向け）
- ポートフォリオテーマ（作品紹介サイト向け）
- コーポレートテーマ（企業サイト向け）
- マガジンテーマ（メディアサイト向け）
- ランディングページテーマ（LP向け）

#### バイブコーダー向けポイント

- プロジェクト全体の設計をAIと相談する方法
- 段階的な実装とテスト
- AIとの効果的なペアプログラミング
- Phase 1-7で学んだ技術を組み合わせる実践
- セキュリティチェックリストの活用

👉 **[Phase 8の詳細を見る](phase8-final-project/README.md)**

---

## 🗂️ プロジェクト構造

```text
wordpress-theme/
├── README.md                    # このファイル（プロジェクト全体概要）
├── CLAUDE.md                    # プロジェクト固有のClaude指示
│
├── phase0-intro/                # Phase 0: はじめに
│   └── README.md               # WordPressとテーマ開発入門
│
├── phase1-theme-basics/        # Phase 1: テーマの基本構造
│   ├── README.md               # Phase 1の概要と学習ガイド
│   ├── lessons/                # レッスン教材
│   │   ├── 01-environment-setup/
│   │   │   ├── README.md       # レッスン教材
│   │   │   └── exercises/      # 演習問題
│   │   │       └── solutions/  # 解答例
│   │   ├── 02-theme-structure/
│   │   └── 03-style-css/
│   └── projects/               # 実践プロジェクト
│
├── phase2-templates/           # Phase 2: テンプレート階層
│   ├── README.md
│   ├── lessons/
│   │   ├── 01-template-hierarchy/
│   │   ├── 02-header-footer/
│   │   ├── 03-the-loop/
│   │   └── 04-template-parts/
│   └── projects/
│
├── phase3-functions-hooks/     # Phase 3: WordPress関数とフック
│   ├── README.md
│   ├── lessons/
│   │   ├── 01-wordpress-functions/
│   │   ├── 02-hooks-actions-filters/
│   │   ├── 03-enqueue-scripts/
│   │   └── 04-theme-support/
│   └── projects/
│
├── phase4-navigation-widgets/  # Phase 4: ナビゲーションとウィジェット
│   ├── README.md
│   ├── lessons/
│   │   ├── 01-custom-menus/
│   │   ├── 02-widget-areas/
│   │   └── 03-breadcrumbs/
│   └── projects/
│
├── phase5-customizer-blocks/   # Phase 5: カスタマイザーとブロックエディタ
│   ├── README.md
│   ├── lessons/
│   │   ├── 01-customizer-api/
│   │   ├── 02-block-editor-support/
│   │   └── 03-theme-json/
│   └── projects/
│
├── phase6-custom-post-types/   # Phase 6: カスタム投稿タイプ
│   ├── README.md
│   ├── lessons/
│   │   ├── 01-custom-post-types/
│   │   ├── 02-custom-taxonomies/
│   │   └── 03-custom-fields/
│   └── projects/
│
├── phase7-security-performance/ # Phase 7: セキュリティとパフォーマンス
│   ├── README.md
│   ├── lessons/
│   │   ├── 01-escaping-sanitizing/
│   │   ├── 02-nonce-security/
│   │   ├── 03-performance/
│   │   └── 04-accessibility/
│   └── projects/
│
├── phase8-final-project/       # Phase 8: 実践プロジェクト
│   ├── README.md
│   ├── project-templates/      # プロジェクトテンプレート
│   └── examples/               # 完成例
│
└── resources/                  # 共通リソース
    ├── cheatsheets/            # チートシート
    │   ├── template-hierarchy.md
    │   ├── wordpress-functions.md
    │   └── escape-functions.md
    ├── vibe-coding-tips/       # バイブコーディングTips
    ├── security-checklist/     # セキュリティチェックリスト
    └── starter-theme/          # スターターテーマ
```

## 🎨 各レッスンの構成

すべてのレッスンは以下の構成で統一されています：

1. **学習目標**：このレッスンで何を学ぶか
2. **基礎知識**：技術的な解説
3. **コード例**：実際に動くサンプル
4. **バイブコーディング実践**
   - AIへの指示例
   - 生成されたコードの解説
   - セキュリティチェックポイント
   - カスタマイズポイント
5. **演習**：自分で試す課題
6. **チェックリスト**：理解度確認

## 🚀 学習の進め方

### 推奨ステップ

1. **各Phaseを順番に進める**

   - Phase 1から順に学習することを推奨
   - 前のPhaseの理解が次のPhaseの基礎になる

2. **レッスン → 演習 → プロジェクト**

   - 各レッスンで基礎を学ぶ
   - 演習で手を動かす
   - プロジェクトで実践する

3. **AIと一緒に学ぶ**
   - レッスンを読みながら、実際にAIに指示を出してみる
   - 生成されたコードを観察し、理解を深める
   - **特にセキュリティ面をチェックする習慣をつける**
   - わからないことはAIに質問する

### 学習時間の目安

- **Phase 0（はじめに）**：1-2日
- **Phase 1（テーマの基本構造）**：1-2週間
- **Phase 2（テンプレート階層）**：2-3週間
- **Phase 3（WordPress関数とフック）**：2-3週間
- **Phase 4（ナビゲーションとウィジェット）**：1-2週間
- **Phase 5（カスタマイザーとブロックエディタ）**：2-3週間
- **Phase 6（カスタム投稿タイプ）**：2-3週間
- **Phase 7（セキュリティとパフォーマンス）**：1-2週間
- **Phase 8（実践プロジェクト）**：3-5週間

**合計：約4-5ヶ月**（自分のペースで進めよう！）

*個人の経験や学習ペースによって変動します*

## 💡 バイブコーダーへのアドバイス

### AIを最大限活用するために

1. **WordPress特有の概念を理解する**

   - テンプレート階層を知れば、AIへの指示が具体的になる
   - WordPress関数の役割を理解すれば、生成コードの評価ができる
   - **セキュリティの基礎知識は必須**

2. **セキュリティを最優先に**

   - AIが生成したコードには脆弱性が含まれる可能性がある
   - データの出力時は必ずエスケープ
   - ユーザー入力は必ずサニタイズ
   - Nonceでリクエストの正当性を検証

3. **試行錯誤を恐れない**

   - AIに指示して、結果を見て、修正する
   - エラーメッセージを読んで理解する
   - このサイクルが学習を加速させる

4. **コードを読む習慣をつける**

   - 生成されたコードを必ず読む
   - 「なぜこう書かれているか」を考える
   - 特にセキュリティ関連の処理は慎重に確認

5. **小さく始めて、徐々に拡張**
   - 最初はシンプルな指示から
   - 慣れてきたら複雑な要求にチャレンジ

## 🛠️ 開発環境

### 必要なもの

- **Local(by WP engine)**（推奨）またはMAMP/XAMPP
  - WordPress本体
  - Apache/Nginx（Webサーバー）
  - MySQL（データベース）
  - PHP 8.0以上推奨
- **テキストエディタ**：VS Code推奨
  - **拡張機能**：PHP Intelephense、WordPress Snippets推奨
- **ブラウザ**：Chrome、Firefox、Safariなど（開発者ツールが使える）
- **AI**：Claude、ChatGPT、Copilotなど

### あると便利なもの

- **Git/GitHub**：コード管理とポートフォリオ
- **Query Monitor**：デバッグ用WordPressプラグイン
- **Theme Check**：テーマ品質チェック用プラグイン
- **WP-CLI**：コマンドラインツール

## ⚠️ セキュリティに関する重要な注意

WordPressテーマ開発では、**セキュリティが最重要課題**です。

### 必ず守るべきルール

1. **データのエスケープ**：出力時は必ずエスケープ関数を使う
   - `esc_html()` - HTMLコンテキスト
   - `esc_attr()` - HTML属性
   - `esc_url()` - URL
   - `wp_kses()` - 許可されたHTMLのみ

2. **データのサニタイズ**：入力時は必ずサニタイズ
   - `sanitize_text_field()` - テキストフィールド
   - `sanitize_email()` - メールアドレス
   - `absint()` - 整数値

3. **Nonce検証**：フォーム送信時は必ずNonceを使用

4. **SQLクエリの安全性**：`$wpdb->prepare()`を使う

5. **ファイルインクルード**：直接アクセス防止を実装

### AIが生成したコードのチェックポイント

- ✅ 出力時にエスケープ関数が使われているか
- ✅ ユーザー入力がサニタイズされているか
- ✅ SQLクエリで`$wpdb->prepare()`が使われているか
- ✅ Nonceが適切に実装されているか
- ✅ ファイル操作が安全に行われているか

## 📅 今後の展開

### 現在のステータス

- ✅ プロジェクト計画策定
- ⏳ Phase 1以降の教材作成（準備中）

### 予定している追加コンテンツ

- フルサイト編集（FSE）テーマ開発
- REST API活用
- WooCommerce対応テーマ
- 多言語対応（WPML/Polylang）
- テーマの公式ディレクトリ登録方法
- 子テーマ開発

## 🤝 コントリビューション

このプロジェクトは随時改善・拡張していきます。

フィードバック、改善提案、誤字脱字の指摘など、どんな貢献も歓迎です！

## 📝 ライセンス

このプロジェクトは教育目的で作成されています。

自由に学習・参照・改変してご活用ください。

---

**Let's vibe and code with WordPress! 🎉**

AIと一緒に、楽しくWordPressテーマ開発を学んでいこう！

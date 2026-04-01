<p align="center">
  <a href="https://memoreru.com">
    <img src=".github/assets/logo.svg" width="80" alt="Memoreru" />
  </a>
</p>

<h1 align="center">Memoreru</h1>

<p align="center">
  見つかる、つながる、育てる
</p>

<p align="center">
  <a href="https://memoreru.com"><img src="https://img.shields.io/website?url=https%3A%2F%2Fmemoreru.com&label=memoreru.com" alt="Website" /></a>
  <a href="https://www.npmjs.com/package/@memoreru-sdk/cli"><img src="https://img.shields.io/npm/v/@memoreru-sdk/cli?label=CLI" alt="CLI" /></a>
  <a href="https://memoreru.com/api/docs"><img src="https://img.shields.io/badge/API-docs-blue" alt="API Docs" /></a>
  <a href="https://x.com/memoreru_jp"><img src="https://img.shields.io/badge/Follow-%40memoreru__jp-black?logo=x&logoColor=white" alt="X" /></a>
  <a href="https://youtube.com/@memoreru"><img src="https://img.shields.io/badge/YouTube-%40memoreru-red?logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://discord.gg/zWDdMXtMzF"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Discord" /></a>
</p>

<p align="center">
  ブログ投稿、データ管理、グラフ化 — みんなの知恵を、ノーコードでひとつに。
</p>

<p align="center">
  <a href="https://memoreru.com">ウェブサイト</a> · <a href="https://memoreru.com/guide">使い方ガイド</a> · <a href="https://memoreru.com/api/docs">APIドキュメント</a> · <a href="https://github.com/memoreru/memoreru-cli">CLI</a> · <a href="https://github.com/memoreru/memoreru/issues">Issues</a>
</p>

<p align="center">
  <a href="README.md">English</a>
</p>

<p align="center"><a href="https://memoreru.com"><img src=".github/assets/hero-ja.png" alt="Memoreru" /></a></p>

## 🎨 概要

Memoreru は、記事の執筆、構造化データの管理、可視化をひとつのプラットフォームで実現するコンテンツナレッジベースです。

## 💡 Why Memoreru?

**🪄 ノーコードでデータベースを構築** — ページやスライドだけでなくテーブルも作成可能。30種類の項目タイプからドラッグ＆ドロップで柔軟にデータベースを構築。

**⚡ 入力から可視化まで、すべてつながる** — 作成したテーブルをデータソースに、ビューやグラフで可視化し、ダッシュボードにまとめる。ツールを使い分ける必要はありません。

**🌱 使うたびに成長する** — タイムラインのように流れて消えるのではなく、コンテンツが蓄積され、改善されていくストック型プラットフォーム。

## 🚀 はじめる

1. [memoreru.com](https://memoreru.com) にアクセスしてアカウント作成（Freeプランは永久無料、クレジットカード不要）
2. ページ、テーブル、スライドなど自由に作成
3. API/CLIを使うには **設定 > セキュリティ > APIキー** でキーを発行（14日間の無料トライアルあり）

## ✨ 機能

#### コンテンツタイプ

| タイプ | 説明 |
|---|---|
| **ページ** | Markdownで記事を執筆。画像を貼り付け、リアルタイムプレビュー |
| **テーブル** | 30種類の項目タイプ（文字列、数値、日付など）で構造化データベースを構築 |
| **スライド** | Markdownからプレゼンテーションを作成。プレゼンモード搭載 |
| **ビュー** | テーブルのデータを絞り込み・集計して表示 |
| **グラフ** | テーブルのデータを棒・折れ線・円・散布図などで可視化 |
| **ダッシュボード** | 複数コンテンツをグリッドレイアウトで配置 |

#### コンテンツ作成
- [x] 文章もデータもビジュアルも自由に作成。
- [x] サムネイル、絵文字、参考文献、言語などの追加情報を設定。
- [x] テーブルからビュー、グラフ、ダッシュボードを作成。元データを更新すれば、すべてに自動で反映。
- [x] テーブルにCSVでデータをインポート。CSV / JSON / Excelへのエクスポートにも対応。

#### 公開 & ソーシャル
- [x] コンテンツごとにパブリック / チーム / プライベートを設定。
- [x] ブックマーク、リポスト、いいね、コメント、フォロー、プロフィール、通知。
- [x] マイページで下書き、予約投稿を管理。

#### 検索 & 発見
- [x] フォルダの階層構造でコンテンツを整理。ドラッグ＆ドロップで移動。
- [x] カテゴリ、ラベル、タグで、同じコンテンツに複数のルートからアクセス。
- [x] メタデータ（いつ・どこで・だれが）を設定し、タグ・日時・場所・人物から探す表示モードで閲覧。

#### AIとの協業
- [x] 文章作成、テーブル設計、スライド作成などをAIアシスタントがサポート。
- [x] キーワード、セマンティック、AIを組み合わせたハイブリッド検索。AI横断検索にも対応。
- [x] アプリケーションの内容を理解したAIチャットで質問や相談。

#### 外部連携
- [x] [REST API](https://memoreru.com/api/docs)で全コンテンツタイプを操作。一括処理・upsertにも対応。
- [x] [CLI](https://github.com/memoreru/memoreru-cli)でローカルのMarkdownやCSVと双方向同期。Gitのようにバージョン管理しながら公開。
- [x] MCPサーバーでClaude CodeなどのAIエージェントからデータを直接操作。

#### 管理機能
- [x] マルチテナントで組織ごとに独立したワークスペースを構築。
- [x] テナント、部門、チームで、メンバーと権限を管理。
- [x] カスタムラベル（ホワイトラベル）で、システム名やロゴ、カテゴリを自由にカスタマイズ。

#### プラットフォーム
- [x] Google / GitHub / X でのOAuthログイン、二要素認証（TOTP）、マジックリンク認証に対応。
- [x] 英語・日本語対応。ダークモード搭載。
- [x] モバイル対応（PWA）。触覚フィードバック搭載。

#### セキュリティ
- [x] テナントごとにデータベースレベルで完全分離（Row Level Security）。
- [x] コンテンツやテーブルごとに閲覧・編集・行操作などの権限をきめ細かく設定。
- [x] 通信はすべてHTTPS/TLSで暗号化。HSTSによる常時SSL。
- [x] Cloudflare Turnstile（CAPTCHA）、アカウントロックアウト、レート制限による不正アクセス防止。
- [x] APIキーはSHA-256ハッシュで保存。スコープと有効期限で権限を制限。

## 🎯 ユースケース

| | |
|---|---|
| **個人** | 日記、読書記録、学習ノート — 知識を整理・蓄積 |
| **チーム** | プロジェクト管理、議事録、アイデア共有 — チームでコラボレーション |
| **ビジネス** | 顧客情報、案件管理、社内Wiki — 企業のセキュアなナレッジベース |

## 🛠️ 技術スタック

| | |
|---|---|
| **フロントエンド** | Next.js, React, TypeScript, Tailwind CSS, Radix UI |
| **バックエンド** | Supabase (PostgreSQL), Drizzle ORM, Hono, Better Auth |
| **サービス** | Vercel, Cloudflare R2, Stripe, Resend, OpenAI API |

詳細は[バージョン情報](https://memoreru.com/about)をご覧ください。

## 💬 フィードバック

- [バグを報告する](https://github.com/memoreru/memoreru/issues/new?template=bug.yml)
- [機能をリクエストする](https://github.com/memoreru/memoreru/issues/new?template=feature.yml)

## 🔗 リンク

[ウェブサイト](https://memoreru.com) · [使い方ガイド](https://memoreru.com/guide) · [APIドキュメント](https://memoreru.com/api/docs) · [CLI](https://github.com/memoreru/memoreru-cli) · [料金プラン](https://memoreru.com/landing#pricing)

## 🛸 ライセンス

© 2026 Memoreru. All rights reserved.

# hauoli-site（hauoil.com）— 作業ルール

> このリポジトリの決めごとは本ファイルと台帳（下の「決めたこと（台帳）」節）が正本。どの経路で起動した Claude もここに従う。
> 司令部の脳（あっきーさんの理解・記憶・スキル・全体の状況）は GitHub `akhauoli/akki-hq`。全体の状況や記憶が要る時は、akki-hq を一緒に開く（クラウドなら clone）して `CLAUDE.md` と `memory/` を読む。

## 前提（過去・現在・未来・ボトルネック）
- 過去: 株式会社Hau'oli growth のコーポレートサイトとして 2026-07-14 に作り始めた。
- 現在: トップ1ページ＋ブログ /blog。問い合わせ・広告計測・ブログ→SNS配信の入口。Vercel が main を自動で公開。
- 未来: ブログの発信を問い合わせへつなげ、反応は hauoli-admin の Performance LOOP で見る（設計段階）。
- 詰まり: ブログは 2026-11-25 に再開（話すのはあっきーさん・書くのはクラ・週3本・月水金の朝8時）。公開の YES は「下書きの棚」であっきーさんが押す OK で、OK 待ちが詰まりになりやすい。リポジトリの記事は 10/29 公開分で止まったまま（11/30 時点）。Google Ads API は 2026-11-18 に Basic（1日15,000件）へ上がった（出典: akki-hq memory/decisions/ads.md 2026-11-18）。
- 全文: docs/premise.md／現在地: docs/plan.md／終わったこと・やめたこと: docs/history.md

## 何のためか
株式会社Hau'oli growth のコーポレートサイト（トップ1ページ＋ブログ /blog）。問い合わせ・広告計測・ブログ→SNS配信の入口。構成は README、ブログ原稿は `content/`。

## 技術と本番
- React 19 + Vite。本番は Vercel（GitHub `main` を自動デプロイ、`hauoil.com` が no-www のプライマリ）。GTM-NVGMHHWZ
- 問い合わせの正本は Firestore（`~/code/hauoli-admin`、admin.hauoil.com）。ここの `gas/contact/` は通知メールとシートバックアップの中継だけ
- ブログ記事の正本は `content/blog/*.md`。書き方の正本は `content/BLOG_WRITING_GUIDE.md`、技術仕様は `content/README.md`（二重管理しない）

## 決めたこと（台帳）

決めたことは docs/decisions.md（書式・食い違いの扱いもそこ）。

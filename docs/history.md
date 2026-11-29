# hauoli-site 履歴（終わったこと・やめたこと）

書式: 日付｜終わったこと・やめたこと｜理由（出典）。現在地は docs/plan.md、決めたことは docs/decisions.md の台帳。

- 2026-07-14｜サイトを作り始めた（Initial commit）｜会社の顔と、問い合わせ・広告計測・ブログの入口を1か所に持つため（git log）
- 2026-09-21｜ブログ /blog を公開（main 3d72e4d）。記事の正本は content/blog/*.md、アイキャッチは satori+resvg のビルド時生成｜AI 画像生成でなく静的生成が確定方針（memory/project_hauoli_site.md）
- 2026-09-21｜問い合わせフォームをサイト内に（Google フォームは廃止）。Phase1 計測（イベント5種・lead_id・first/last touch・Meta Pixel 1768300734297039）を公開｜GTM に Pixel は入れずコードで一元管理（memory/project_hauoli_site.md、README の計測節）
- 2026-09-21｜やめた: note 連携・Reel→記事の自動生成・自動公開・大量 SEO 記事｜台帳 2026-09-21
- 2026-09-21｜やめた（取り消し 2026-11-25）: ちびあっきー(ChatGPT)＝編集長・ライター、小林＝OK のみ、の分担｜ちびあっきーが下書きの束を作らなくなりブログが止まった。11/25 から「話すのはあっきーさん・書くのはクラ」（台帳 2026-11-25）
- 2026-09-22｜Phase2 Admin（admin.hauoil.com・Cloud Run hauoli-admin・Firestore）が完成し本番 E2E 成功。サイトの送り先を admin に切り替え、GAS は relay 専用に｜正本は Firestore leads。Admin 側の経過は ~/code/hauoli-admin（memory/project_hauoli_site.md）
- 2026-09-22｜やめた: Phase3（CAPI・AI 自動化）、Admin の CSV エクスポート｜シートは GAS の自動追記のまま恒久運用。人が押す前提のバックアップは忘れたら空になる（台帳 2026-09-22）
- 2026-09-22｜Meta 広告アカウント「Hau'oli growth」（act_1680733097081932）を新設。hauoil.com の広告はここから出す。カスタムCV: 問い合わせ完了(Lead)・フォーム開始(FormStart)｜Léâme の広告アカウントは店用で分ける（memory/project_hauoli_site.md）
- 2026-09-23｜/service-guide を公開（main 96ed26e）。実績表記を全体で「代表・小林顕人の累計300店舗超」に統一（358c4c3）。平均継続3年+・累計広告運用¥3億+は根拠が無いので載せない｜Artifact の旧版は移行元として残置。旧表記（150店舗・200社）は使わない
- 2026-09-24｜ブログの予約公開（publishAt）を本番へ。判定はサイトの loadBlog() 1か所、自動公開は hauoli-admin の distribution-tick から Vercel Deploy Hook｜教訓: 仕様を使う側より先に、判定する側（サイト）を本番に入れる。24・25本目が予約前に即時公開された事故あり
- 2026-09-24｜ブログの位置づけを決定: Instagram の続きでなく「Hau'oli growth の知識と積み重ねの保管庫」｜台帳 2026-09-24
- 2026-10-03｜逆リンクの定時作業を ChatGPT から Claude Code のクラウド定期実行（毎朝06:30 JST・main 直 push・メール通知）へ移した。10/5〜10/7 の3日とも反映成功｜ちびあっきーは GitHub 書き込みが安全チェックで止まる（9/29・10/3）
- 2026-10-08｜サービス案内の正本をサイトに一本化（Artifact のスライドは移行元）。商談資料（Google Slides）は別の仕事として分けた｜役割を混ぜないため
- 2026-10-22｜サービス案内の料金を改定・全部公開（GROWTH診断¥30万／GROWTHパートナー月20万〜・診断から半年以内は初期費用0円／外部CMO月50万〜＋オプション）。台帳は akki-hq memory/decisions/hauoli-cmo.md の 10-21〜10-22｜表記は GROWTH診断→GROWTHパートナー→外部CMO で揃える
- 2026-10-22｜main への push で Vercel の自動デプロイが走らないことがあった（GitHub の deployments が 10/18 で止まる）。Deploy Hook に POST して約1分で反映｜push 後は本番の中身を curl で確かめ、出ていなければ Deploy Hook（secrets.env の HAUOLI_ADMIN_VERCEL_DEPLOY_HOOK_URL）を叩く
- 2026-10-27｜事例ページ /cases・/cases/seitai-group を公開（main b8fc900）。業種は「整体関連グループ」・規模は「多店舗展開」までぼかす。コードは src/cases/data.js が正本（足す時は先頭へ）｜伏せ方は akki-hq memory/decisions/hauoli-cmo.md の 10-25〜10-26
- 2026-10-28｜トップと /privacy をビルド時に HTML 書き出し（scripts/prerender.mjs）。それまでトップは空の SPA で AI 検索から本文0字に見えていた。プライバシーポリシー /privacy を制定（保管3年・窓口はフォームだけ・受付は代表）｜AI 検索に拾われる対策
- 2026-10-29｜AI に名前が出るかの基準を記録（3サイト×10問・ChatGPT(Codex)/Claude とも全問0）｜data/ai_visibility/（akki-hq 側）
- 2026-11-18｜プライバシーポリシーに Google 広告のデータの取り扱いの節を足した（Google Ads API Basic 申請のブランド確認用）。同日 Basic に上がった｜akki-hq memory/decisions/ads.md 2026-11-18
- 2026-11-21｜CLAUDE.md の頭に前提の表紙を足し、全文を docs/premise.md へ｜git log
- 2026-11-25｜ブログ再開を決定（話すのはあっきーさん・書くのはクラ・週3本月水金8時・確認は下書きの棚）｜台帳 2026-11-25
- 2026-11-27｜ブログのネタを保管（不適合者ほどAIを使いこなせる）｜書くかは未定（git log）
- 2026-11-28｜AI に名前が出るかを測り直し。全10問で出ない（基準と同じ）｜data/ai_visibility/2026-11-28_after.md
- 2026-11-30｜このリポジトリを plan／history／台帳の形に作り替え。台帳の 9/21 の分担を取り消し、11/25 の4行を移した｜akki-hq docs/repo-structure-design.md

# スキル化バックログ

`skill-scout` スキルが見つけた「汎用スキル化できそうな作業」を貯める場所。フォーマットは `skill-scout/SKILL.md` 参照。

---

## 2026-09-11（クロスセッション由来：別マシンの「フリーランスから正社員への転職検討」セッションから共有）

同一ユーザーが別マシン上でも同名「AI作業場所」プロジェクトを運用しており、そちらで育っていた型を共有してもらった。

- **[company-scoring-sheet]** 応募企業を「本人適性軸11項目」「客観軸6項目」の2枚のシートでスコアリングし、比較・優先順位づけする型
  - きっかけ：ピアセッションからの共有（企業別_AI独自総合評価／企業別_一般評価ランキング）
  - ステータス：ドラフト作成済み（→ `skill-scout/drafts/company-scoring-sheet`）
- **[company-analysis-full]** 面接確定企業ごとに、基礎情報・DXニュース・自分との接点・推し話・ボトルネック仮説までまとめるフル版分析シート。`job-hunt-kit`②の発展版
  - きっかけ：ピアセッションからの共有（企業分析_◯◯シート）
  - DXボトルネックの7パターン（①PJが進まない／②成果が出ない／③定着しない／④既存システム・データが足かせ／⑤人材・体制不足／⑥費用対効果不明／⑦PoCから本番に進めない）も反映済み。各社への当てはめは`knowledge/user-profile.md`に記録
  - ステータス：ドラフト作成済み・内容確定（→ `skill-scout/drafts/company-analysis-full`）

## 2026-09-11
- **[転職活動フォーマット]** 面接想定問答（自己紹介・転職理由・志望動機・自己PR・実績エピソード・逆質問）を「核」として作り、企業ごとに差分カスタマイズする型。エージェント・企業への返信文面、応募企業一覧の更新も含む。
  - きっかけ：`02_面接対策` フォルダの直近10日分（9/1〜9/11、6社分の面接対策資料）を確認して抽出
  - ステータス：スキル化済み（→ `job-hunt-kit`）
- **[汎用リサーチ]** 企業研究・業界トレンド調査・情報整理を「目的設定→収集→整理→ファクトチェック」の型でテンプレ化
  - きっかけ：転職活動の企業研究と、note記事のジャンル調査（`note-research`）が同じ骨格を持っていることに気づいた
  - ステータス：スキル化済み（→ `research-kit`）
- **[スキル化の仕組みそのもの]** 日々の作業からスキル化候補を見つけて貯める仕組み
  - きっかけ：ユーザーからの依頼「スキル化考案チームを作ってほしい」
  - ステータス：スキル化済み（→ `skill-scout`。このファイル自体がその成果物）

## ネタ帳（自分の作業とは無関係でも着想として貯める欄）

### 2026-09-11 調査担当エージェントによる収集分（3カテゴリ）

**転職活動**
- [ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills)：ATS対策・面接準備のスキル集
- [interview-coach-skill](https://github.com/noamseg/interview-coach-skill)：求人票分析→模擬面接→交渉まで、想定問答のスコアリング発想が参考
- [The Claude Code Job Search OS](https://www.news.aakashg.com/p/job-search-os)：18スキルで転職活動をエンドツーエンド自動化
- [linkedin-mcp-server](https://github.com/stickerdaniel/linkedin-mcp-server)：求人・企業情報の自動収集（⚠️LinkedIn利用規約要確認）
- [Claude Projectで転職活動を一元管理した実例](https://ai-tenshoku-lab.com/articles/claude-project-jobhunt)：応募企業一覧管理の運用改善に直接参考 ★
- [Claude Codeカスタムコマンドで応募書類自動生成（Qiita）](https://qiita.com/claude_iruka/items/f5c721f2acf2241e6d11)

**個人の業務効率**
- [Executive Assistant Persona](https://mcpmarket.com/tools/skills/executive-assistant-persona)：Google Workspace連携で朝レポート・受信箱仕分け自動化 ★
- [Claude Blattman Executive Assistant Toolkit](https://claudeblattman.com/toolkit/executive-assistant/)：非エンジニア向けにAI運用を組む手順。発信スタイルの参考にも ★
- [Email Triage Commander](https://mcpmarket.com/tools/skills/email-triage-commander)：受信メールの自動分類・要約
- [Google Workspace MCP Server](https://www.mindstudio.ai/blog/google-workspace-mcp-server-claude-code-codex)：Gmail/Calendar連携の拡張
- [Notion MCP連携](https://composio.dev/toolkits/notion/framework/claude-code)：タスク・DB管理

**チームの業務効率**
- [議事録→Issue自動起票（techaide.jp）](https://techaide.jp/blog/claude-code-meeting-action-automation/)：「30分→5分」の具体的短縮事例 ★
- [Claude Code×Notion MCPで議事録自動化（Qiita）](https://qiita.com/hikariclaude01/items/ca5abb0df6c4b859f335)：週5時間削減
- [Slack公式MCPの導入と実践（Zenn）](https://zenn.dev/genda_jp/articles/2b073c49e31d9e)
- [Top 15 Claude Tag Use Cases for Teams in Slack](https://explainx.ai/blog/top-15-claude-tag-use-cases-slack-team-ai-2026)：Async Standupで月180時間削減という事例（数字は未検証、鵜呑み厳禁）
- [claude-skills/project-management](https://github.com/alirezarezvani/claude-skills/tree/main/project-management)：pm-ai-kitとの機能重複比較用
- [Claude Code部署別・業種別活用事例10選](https://uravation.com/media/claude-code-use-cases-10-by-department-industry-2026/)：業種別トークの元ネタ

ステータス：全て「ネタ帳」段階（未導入）。★3つが優先検討候補。実際の導入・スキル化はユーザー確認の上で進める。

## 2026-09-11（追記）
- **[外部公式スキルの導入]** Anthropic公式`anthropics/skills`から `skill-creator` / `mcp-builder` / `web-artifacts-builder` / `webapp-testing` の4つを導入。
  - きっかけ：ユーザーが比較表を持ち込み、導入を検討
  - 判断：Hugging Face公式`huggingface/skills`の3つ(model-trainer/datasets/evaluation)はHF_TOKEN必須＋クラウドGPU課金の可能性があり、今のnote/転職活動という方向性とも遠いため見送り
  - ステータス：導入済み（pluginではなく該当フォルダのみを`.claude/skills/`に直接配置。plugin経由だと`anthropics/skills`内の無関係な15スキルも同梱されるため）

## 2026-09-11（ChatGPT knowledge inbox由来：`knowledge/inbox/chatgpt/2026-09-11.md`）

既存スキルへの統合可否を判断した上で、統合できなかった／独立させる価値がある候補のみ残す。

**既存スキルに統合済み（新規スキル化は不要）**
- job-interview-prep → `job-hunt-kit`①②に統合（14項目構成・志望動機生成ルール・面接回答の原則を追記）
- job-company-research → `research-kit`①に統合（IR資料・企業との接点の観点を追記）
- job-mail-triage（軽量版：優先度判定ルールのみ）→ `job-hunt-kit`④に統合

**新規スキル候補（優先度A：転職活動の自動化を一歩進める／AIコンサル方向）**
- **job-daily-planner**：Google Calendar＋Gmail＋応募企業一覧から「今日の面接・準備・提出物・返信・企業研究・面接後フォロー」を生成し、過密日は必須/できれば/後回しに3分類する。Gmail/Calendar MCP連携（既存のjob_hunt_tracker基盤）を使えば実装できそう。ステータス：ドラフト作成済み（→ `skill-scout/drafts/job-daily-planner`）
- **dx-consulting-framework**：DX案件を「業務・人・組織・技術・定着・成果」の6視点で分析するフレームワーク。AIコンサルタント就業という目標に直結。ステータス：ドラフト作成済み（→ `skill-scout/drafts/dx-consulting-framework`）
- **ai-workflow-redesign**：ある業務を「人・顧客・AI・システム」の誰に任せるべきか再設計する型（負担移転ではなく負担消滅を目指す思想つき）。note記事のネタにもなる。ステータス：ドラフト作成済み（→ `skill-scout/drafts/ai-workflow-redesign`）

**新規スキル候補（優先度B）**
- **salary-negotiation**：年収証憑（`lessons-learned.md`の年収証明知見を活用）＋市場価値＋求人レンジから年収交渉戦略を作る。ステータス：未着手
- **secure-document-prep**：PDFマスキング→再レンダリング目視確認→ZIP暗号化→解凍確認→メール文作成（`lessons-learned.md`のPDFマスキング失敗事例が土台）。ステータス：未着手
- **meeting-to-action**：議事録→課題→Action→担当→期限→Issue化。`pm-ai-kit`①議事録整理の拡張として統合するか、独立スキルにするか要検討。ステータス：未着手
- **ai-onboarding-agent**：会社固有のルール・文化・判断基準をAIに蓄積し新人OJTを支援。将来AIコンサルとしてクライアント先に提案するネタ。ステータス：未着手

次回の「いつものルーティーン」Step3で、優先度Aから順にドラフト（`drafts/`配下）を作成予定。

## 2026-09-12（副業収益化の方向転換）

ユーザーから「note記事課金・アフィリエイトでは収益化に程遠い。PM含め爆速で売上を出すチームを組んでほしい。コンサルもできるか」という相談。診断の結果、300円記事だけで月5万円には167本販売が必要で非現実的と判断。方向転換を提案し合意：**noteを「読み物」から「スポット相談(コンサル)商品への導線」に位置づけ直す**。

- **[dx-consulting-framework]** ドラフトから正式スキルへ昇格（→ `.claude/skills/dx-consulting-framework`）。スポット相談の診断レポート作成に使う
- **[ai-workflow-redesign]** ドラフトから正式スキルへ昇格（→ `.claude/skills/ai-workflow-redesign`）。診断後の改善提案パートに使う
- **[spot-consulting-kit]** 新規スキルとして作成（→ `.claude/skills/spot-consulting-kit`）。商品設計・出品文・問い合わせ対応・診断レポート・収益トラッキングを一気通貫で扱う。初期商品：ミニ相談3,000円、AI活用診断12,000円
- 制約：ハンドルネーム運用・経歴伏せ気味を維持（転職活動中のため）。この方針は`spot-consulting-kit`のSKILL.md冒頭に明記済み
- ステータス：スキル化済み・実運用開始（`spot-consulting/`フォルダに出品文2本・収益トラッカーを作成済み。問い合わせ実績はまだ0件）

## 2026-09-12（追記：クラウドソーシング受託への展開）

ユーザーから「ココナラ・クラウドワークスで自動化完結できる案件を見つけて実行・納品したい、そのノウハウをスキル化して売りたい」という相談。ログイン・応募・メッセージ送信・報酬受取はAIが代行できない（対外的コミットメントのため）ことを明示した上で、「適性判定→提案文作成→納品物作成」を支援するスキルを作成。

- **[gig-work-kit]** 新規スキル（→ `.claude/skills/gig-work-kit`）。既存の`pm-ai-kit`/`research-kit`/`job-hunt-kit`をそのまま納品物作成のエンジンとして再利用する設計
- 収益記録は`spot-consulting/収益トラッカー.md`の「経路」列を共用（新しいトラッカーは作らず一元管理）
- 注意点：note(スポット相談導線)・アフィリエイト・転職活動と並行する4本目の施策になるため、まず1案件を試験受注して時間対効果を検証してから広げる方針をスキル内に明記
- 2026-09-12、3時間おきの自律リサーチ（ローカル`/loop`、ジョブID`8f44f2b9`、`knowledge/gig-work-research.md`に蓄積）を開始。1回目の知見を`gig-work-kit`SKILL.mdに反映済み（出品メニューの絞り方・応募数の目安・AIっぽさ対策チェックリスト）
- 2回目（同日）：クラウドワークスの危険案件の見分け方（外部ツール誘導・極端な低単価・個人情報要求・評価0〜5件の依頼者等）を`gig-work-kit`①案件の適性判定の前段に「危険信号チェック」として追加反映済み
- 3回目（同日）：パワポ提案書の型（背景・課題→解決策→効果→実行計画、結論先出し、配色4色以内）と、AIっぽさの原因を語尾/接続詞/主語/抽象度/構成の5要素に整理した具体的リライト技術を`gig-work-kit`に反映済み

## 2026-09-12（ChatGPT側「副業自動化PM」フレームワークとの統合）

`knowledge/inbox/chatgpt/2026-09-12.md`（ChatGPTが並行して検討していた副業自動化のPMフレームワーク）を処理。

**`gig-work-kit`へ統合済み**：Job Scoutスコアリング（Revenue/Automation/Reuse/Proof/Fit/Expansion 6軸30点＋Competition Penalty＋Hard Gate）、共通業務Workflow（DISCOVER→...→PACKAGE）、対象外の明確化（コーディング講師業除外、低期待値案件の除外条件）、共通QAルール、Learning Loop（correction→reason→reusable_rule→skill_update）、経済性評価式（Expected Profit / Skill Investment Value）

**既存スキルでカバー済み（新規スキル化は不要）**：`Career_Application_Agent`構想→[[job-hunt-kit]]で概ねカバー（転職支援を副業として売るサービス化は将来検討）、`Meeting_Followup_Agent`構想→[[pm-ai-kit]]＋`gig-work-kit`⑤に統合、`Research_to_Report`構想→[[research-kit]]でカバー

**新規スキル候補（未着手、優先度検討）**
- **[Web_Writer_Agent]** IT/DX/AI/キャリア等の専門テーマで、外部クライアント向けに継続的な有料記事執筆を代行するサービス。既存`note-writer`は自分のnote用なので別物。Pipeline案：Brief Parser→Search Intent Analyst→Researcher→Outline Writer→Draft Writer→Fact Checker→Editor→Requirement Checker→Human Gate→Learn。目標：1記事5,000円以上、週2〜3本の継続案件化。ChatGPT側は優先度A評価
- **[SNS_Weekly_Operator]** 他社・クライアントのSNS運用（Instagram/X/Threads等）を「市場調査→企画→制作→QA→分析→改善」の一連ワークフローとして代行するサービス。既存`note-promoter`は自分のnote宣伝用なので別物。ChatGPT側は優先度B評価（今回新たに有望と判断された）

**価格の食い違い→解決済み（2026-09-12）**：`spot-consulting/出品文_議事録整理代行.md`の2,000円〜はユーザー確定で継続。ChatGPT側のHard Gate（単発粗利3,000円以上）に対する意図的な戦略的例外（実績ゼロ期のレビュー集め優先）として`gig-work-kit`②に明記済み
- 4回目（同日、ローカル`/loop`）：クラウドワークス提案文の「冒頭の課題復唱＋4パート構成＋個別カスタマイズ」型と、資料作成・議事録代行の必須ヒアリング5項目（基本情報/課題/予算・納期/ゴール/意思決定者）を`gig-work-kit`④⑤に反映済み
- 5回目（同日、ローカル`/loop`）：ココナラのタイトル最適化式（検索キーワード＋ベネフィット）と、クラウドワークスのリピート化条件（納期厳守・早め連絡・返信12〜24時間以内）を`gig-work-kit`⑦に反映済み
- 6回目（2026-09-13、ローカル`/loop`）：クラウドワークスの単価交渉術（時給700〜900円で信頼構築を優先→実績後に交渉）と、AI検出の技術的仕組み（Perplexity/Burstiness）を`gig-work-kit`④⑥に反映済み

## 2026-09-13（NotebookLM knowledge inbox：外部Claude Codeノウハウ資料の取り込み）

ユーザーが複数の外部資料（有料勉強会特典・会員限定コース等）のClaude Code活用ノウハウを、NotebookLM経由で理解した上でスキル化したいと相談。ただし**「内部的知見を貯めるだけにとどめてください」という方針決定（2026-09-13）**により、この一連の取り込みは`.claude/skills/`（公開リポジトリ）へのドラフト化・categories.md/xlsx反映は行わず、`knowledge/inbox/notebooklm/`配下（非公開）への要約蓄積のみに留める。

- 詳細は `knowledge/inbox/notebooklm/2026-09-13.md`（Claude in Chrome拡張の活用）、`2026-09-13_2.md`（Claude Code×Codex連携でのスライド自動生成）を参照
- 既存ドラフト`skill-scout/drafts/chrome-browser-control`は上記方針決定に伴い削除済み（内容は上記inboxファイルに残る）
- 今後同種の資料が来ても、同じ方針（`knowledge/inbox/notebooklm/`への要約保存のみ）で処理する。ユーザーが明示的に「スキル化して」と言った場合のみ、この節を参照してdraft化を検討する

## 2026-09-13（ChatGPT・A-3班の役割分担確定）

ChatGPT提案「案件入口駅＝ChatGPT（探索・一次評価）／制作・納品駅＝A-3班＝gig-work-kit（技術評価・制作・学習）、実績を相互フィードバック」で合意。`gig-work-kit`のSKILL.mdに正式反映済み。ChatGPT→A-3の経路は既存の`knowledge/inbox/chatgpt/`、A-3→ChatGPTの新しい経路として`knowledge/a3-execution-learnings.md`を新設（Public repoで追跡、まだ実案件の記載なし）。

## 2026-09-13（gig-work-research 7回目、ローカル`/loop`）

ココナラの高評価の集め方（納品時に一言評価依頼を添える、初期は匿名評価も許容）と、クラウドワークスの継続契約化の正しい手順（新規契約の結び直し／マイルストーン払い。メッセージのみでの継続はガイドライン違反リスク）を`gig-work-kit`⑦に反映済み。

## 2026-09-13（gig-work-research 8回目、ローカル`/loop`）

副業の確定申告基準（副業所得20万円超で必須、住民税は別途申告要）を`gig-work-kit`③に、ココナラのトークルーム利用ルール（取引目的外利用・外部公開禁止、送信取り消し不可）を⑥に反映済み。

## 2026-09-13（ChatGPT → Claude Codeの情報経路を3本化、outbox新設）

ユーザーから「ChatGPT側に、Gitで共有できていない情報を共有したい」という依頼を受け、`knowledge/outbox/chatgpt/2026-09-13.md`（初回・全量サマリー版）を作成。ChatGPT側から経路設計への承認と、運用改善の詳細フィードバックが返ってきた（`knowledge/inbox/chatgpt/2026-09-13_2.md`）。

- **経路を3本に整理**：`inbox/chatgpt/`（ChatGPT→Claude Code、方針・市場知見）／`outbox/chatgpt/`（Claude Code→ChatGPT、差分型6項目フォーマット、22-23時想定）／`a3-execution-learnings.md`（A-3→ChatGPT、Public公開の実行知見）。詳細は`skill-scout/SKILL.md`「ChatGPTとの3つの情報経路」参照
- **gig-work-kitへ反映**：Exception Rate（例外率）を優先判断軸に追加（③）、Creation より Transformation優先の具体例リスト（①）、Common Core構想（Input Contract→...→Abstracted Learning、実案件が増えたら移行する将来設計として明記）
- **user-profile.mdへ反映**：AIチーム役割分担を5層（ChatGPT/Claude Code/Codex/A-3 subagents/NotebookLM）に更新
- ステータス：運用ルール確定・反映済み

## 2026-09-13（gig-work-research 9回目、ローカル`/loop`）

ココナラの本人確認要件（出品は不要だが振込申請には必須）を`gig-work-kit`⑦に、議事録代行のNDA基礎（対象範囲・期間の確認、CONFIDENTIAL明記の重要性）を⑥に反映済み。4テーマの基本知見は一通り出尽くした感触。実案件が入り次第、リサーチより`knowledge/a3-execution-learnings.md`への実績記録を優先する方針（前回提案通り）。

## 2026-09-13（gig-work-research 10回目、ローカル`/loop`）

実績ゼロ期のポートフォリオ作り方（架空プロジェクト可・自作素材のみ）と、修正回数上限・検収条件を契約前に明記する重要性を`gig-work-kit`④に反映済み。

## 2026-09-13（gig-work-research 11回目、ローカル`/loop`）

プラットフォーム3社の使い分け（案件型＝クラウドワークス/ランサーズ、出品型＝ココナラ）と、クラウドワークスの「プロクラウドワーカー」認定制度を`gig-work-kit`⑦に反映済み。

## 2026-09-13（gig-work-research 12回目、ローカル`/loop`）

クラウドワークスの契約形式（プロジェクト形式を想定すべき理由）を`gig-work-kit`④に、資料デザインの視線誘導原則（Z/Fの法則）を⑤に反映済み。

## 2026-09-14（gig-work-research 13回目、ローカル`/loop`）

クラウドワークスは本名不要で表示名・ワーカーIDのみで契約完結できること（[[feedback_handle_name_anonymity]]と整合、ただし源泉徴収案件はマイナンバー提出が例外）と、AIスライド作成ツール（Gamma等）の比較情報を`gig-work-kit`④⑤に反映済み。

## 2026-09-14（ChatGPT knowledge inbox：`knowledge/inbox/chatgpt/2026-09-14.md`）

ユーザーの深掘り自己分析（Personality/Operating Profile）とPLAUD NotePin S購入の報告。ユーザー固有情報は`knowledge/user-profile.md`へ反映済み（根本的な価値観、コミュニティとの関わり方、言葉への関心、ASKUL求人、リクルートエージェント面接後アンケートの6項目フォーマット）。後者は汎用テンプレートとして`.claude/skills/job-hunt-kit`⑤にも反映済み。

**新規スキル候補（未着手、ドラフト化はユーザー確認後）**
- **[self-discovery-agent]** SNS・過去文章・履歴書・職務経歴・日記・AI会話履歴等を横断分析し、Self Discovery／Career Translation／Self Operating Systemを出力する自己理解支援ツール。一般的なMBTI型診断との差別化は「質問票だけでなく実際の行動・文章データを使う」点。副業の新規事業候補としてChatGPT側が提案
- **[real-world-to-knowledge]** PLAUD NotePin S（音声入力デバイス）→文字起こし→ChatGPT Knowledge Inbox→レビュー→Claude CodeでSkill/Rule/Template化、という「現実世界の発言を自動でナレッジ化する」パイプライン構想。Highlight機能を「人間が重要と感じた箇所のラベル」として優先処理に使うアイデアつき

**保留（今は実施しない）**：ChatGPT側からuser-profile.mdを`knowledge/user-profile/`配下に`personality.md`/`values.md`/`decision_patterns.md`/`motivation.md`/`risks.md`/`ai_interaction_policy.md`へ分割する提案があったが、現時点では単一ファイルのまま運用を継続する判断（理由：分割による恩恵より、既存の相互参照・[[リンク]]の張り替えコストが今は上回る）。内容量がさらに増えて参照しづらくなったら再検討する。

**運用ルール確認**：健康・家族などセンシティブ情報は必要最小限・目的限定で扱う、という方針をChatGPT側から再確認された。既存の匿名化方針（[[feedback_handle_name_anonymity]]）と一致するため、追加対応は不要と判断。

## 2026-09-15（gig-work-research 15回目、ローカル`/loop`）

ココナラの見積もり相談機能（標準出品に当てはまらない依頼へのカスタム提案手段）を`gig-work-kit`⑤に、資料作成の「情報の粒度」使い分け（経営層＝粒度低め、現場＝粒度高め）をヒアリング項目に反映済み。

## 2026-09-15（gig-work-research 16回目、ローカル`/loop`）

ココナラの複数出品戦略（20個まで、同じ軸内で分ける）を`gig-work-kit`⑦に、クラウドワークスの支払いサイクル（15日締め・月末締めの2パターン、入金まで最大1.5ヶ月）を③に反映済み。

## 2026-09-15（gig-work-research 17回目、ローカル`/loop`）

ココナラのクーポン配布機能（リピート化施策として取引終了時に配布）を`gig-work-kit`⑦に、議事録AIツール（Notta等の話者分離）の使い分けを⑤に反映済み。

## 2026-09-15（gig-work-research 18回目、ローカル`/loop`）

ココナラのサービス画像仕様（1220×1240px、上下115.5px要注意）を`gig-work-kit`⑦に、クラウドワークス提案文の文字数目安（300〜500字）を④に反映済み。4テーマの知見はかなり細部まで出尽くしており、次回以降はより新しい情報が出るまで既存内容の重複が増える可能性が高い。実案件が入り次第、そちらのLearning Loopを優先する判断は継続。

## 2026-09-16（gig-work-research 19回目、ローカル`/loop`）

ココナラの提供日数設定（守れる日数を正直に設定）を`gig-work-kit`④に、インボイス制度が副業に与える影響（免税事業者のリスク・2割特例）を③に反映済み。

## 2026-09-16（gig-work-research 20回目、ローカル`/loop`）

クラウドワークスの本人確認（実質必須、スカウト増加効果）を`gig-work-kit`⑦に、ココナラのトラブル対応フロー（早期終了→運営相談→ブロック、キャンセル申請の手順）を⑥に反映済み。

## 2026-09-16（gig-work-research 21回目、ローカル`/loop`）

グラフの使い分け（相対比較=円・帯、絶対比較=棒、時系列=折れ線）を`gig-work-kit`⑤に、納品物の著作権帰属（下請法・フリーランス保護法の必須記載事項である点含む）を④に反映済み。

## 2026-09-14（gig-work-research 14回目、ローカル`/loop`）

**重要な整理**：「AIっぽさを消す」（文章品質）と「AI利用を隠す」（規約上の透明性）は別問題。クラウドワークスはAI利用の事前開示・非隠蔽を公式に求めている。ココナラはイラスト等でAI生成物の直接販売を原則不可としAI判定システムも導入（テキスト系は同等の厳格さではなさそうだが要注意）。「AIも活用しつつ最終確認は人間が行う」旨を提案文・出品文に明記する方針を`gig-work-kit`⑥に反映済み。非公開スカウト案件の仕組み（実績・評価の積み上げが唯一の近道）も⑦に反映済み。

## 2026-10-22（いつものルーティーン：約5週間ぶりの実行）

前回実行（2026-09-16）から間隔が空いたため、4カテゴリ（転職活動／note・コンテンツ制作／個人の業務効率／チームの業務効率）をWeb調査。このクラウド実行環境には`knowledge/inbox/`（ChatGPT・NotebookLM由来）はPublic repoの許可リスト対象外で同期されておらず中身が存在しないため、Inbox処理は今回スキップ（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。

**新規スキル候補（★有望・ドラフト作成済み）**
- **[invoice-tax-prep]** 副業の請求書・見積書作成をテンプレ化し（CLAUDE.md相当の雛形保存→毎月一言で済ませる）、`spot-consulting/収益トラッカー.md`の記録を確定申告の要否判定・経費仕分けのたたき台に変換する下ごしらえキット。税務判断・提出代理はできない前提を明記。
  - きっかけ：Web調査で「Claude Codeに請求書テンプレを保存して翌月から一言で作成」「freee MCP連携での仕訳半自動化」という実践例を複数確認。既存`gig-work-kit`/`spot-consulting-kit`は確定申告基準・インボイス制度を「知識」として持つが、請求書作成や仕訳たたき台という「作業」はどちらにも無く、毎月発生する作業である点でSkill化判断ルールに合致すると判断
  - ステータス：ドラフト作成済み（→ `skill-scout/drafts/invoice-tax-prep`）

**ネタ帳（今回の調査分）**

転職活動
- [転職活動最適化（求人分析・書類カスタマイズ）実践ガイド](https://library.libecity.com/articles/01KQ15KN1N3210WWDFZVBMY320)（libecity、2026-04-26）：採用目線を持つ筆者が、求人分析→複数社比較→書類カスタマイズまでをフォルダ運用で繰り返す手順。`job-hunt-kit`の運用改善に参考
- [転職エージェント向けClaude Code業務効率化セミナー](https://genai-ai.co.jp/ai-kanri/course/tenshoku-cc-sem/)：求人票・推薦理由書・書類添削の自動化を扱う。求職者本人向けではなくエージェント業界側の動向だが、AIコンサル方向の市場感として一応メモ

個人の業務効率
- 請求書・見積書・確定申告の下ごしらえ自動化（複数ブログ事例。[sejuku](https://generative-ai.sejuku.net/?p=310960)、[saiteki-ai](https://saiteki-ai.com/?p=5387)、[genai-ai.co.jp](https://genai-ai.co.jp/ai-kanri/blog/cc-kakutei-koritsu/)等）：請求書テンプレ保存、freee/マネーフォワードAPI連携での仕訳半自動化、税務判断は人（税理士）が最終確認という整理。→上記`invoice-tax-prep`としてドラフト化済み

note・コンテンツ制作
- 過去記事の文体パターンを抽出してスキルとして保存・再利用する事例（libecity）：`note-writer`に「自分の過去記事から文体を学習させる」工程を追加するアイデアとして有望。おすすめ度4
- note記事の執筆→校正→入稿→公開までの自動化手順（[sejuku](https://generative-ai.sejuku.net/?p=312719)）：Playwrightでの自動投稿に触れているが、noteの利用規約上自動投稿が許容されるか未確認のため★ではなく「要注意」扱い。公開前の目視確認は必須という立場は`note-boss`の運用方針と一致

チームの業務効率
- [NotionタスクをGitHub Issue経由でClaude Code Actionに自動実装させる事例](https://zenn.dev/mgdx_blog/articles/d231961da48a53)：全員がClaude Codeを直接使うハードルを避けてGitHub Actions経由にした設計。AIコンサルとしてクライアントに提案する際の「段階的導入」の具体例として有望 ★
- [Claude Code×freee/HubSpot/SlackのAPI連携による部門横断automation事例](https://start-link.jp/hubspot-ai/ai/claude-code-practice/claude-code-api-business-integration)：受注データ入力→請求書作成→Slack通知、という業務ロジックをまとめて書ける点がZapier等との違いとして紹介。`dx-consulting-framework`の提案ネタに使える
- [Claude CodeとSlackの公式連携](https://claude.com/ja-jp/blog/claude-code-and-slack)（2025-12-08、研究プレビュー）：Slackでの@メンションからバグ修正・リファクタ等のコーディングタスクをClaude Codeに直接依頼できる機能。今回のユーザーの非エンジニア業務とはズレるため優先度は低いが、クライアント先が開発チームを持つ場合の提案ネタとして一応メモ

ステータス：全て「ネタ帳」段階。`invoice-tax-prep`のみ有望と判断しドラフト化。他は`categories.md`の「未導入・検討中」にも反映済み。

**Step4レビュー**：`categories.md`の導入済みスキル一覧を確認。`dx-consulting-framework`・`ai-workflow-redesign`は2026-09-12時点で正式スキル昇格済みだが`スキル活用一覧.xlsx`のステータスが「検討中」のまま古くなっていたため「導入済み」に更新。`spot-consulting-kit`・`gig-work-kit`も実運用中の正式スキルだがxlsxに行が無かったため追加。明らかな重複・放置スキルは見当たらず「要整理」対象は無し（なお、このクラウド実行環境では`02_面接対策`等の実作業フォルダは非公開のため同期されておらず、実際の使用頻度までは確認できていない）。

## 2026-10-23（いつものルーティーン：前日実行の翌日）

前回（2026-10-22）から1日しか経っておらず、`knowledge/inbox/`もこのクラウド実行環境には同期されていないため未処理。4カテゴリをWeb調査したが、ヒットの大半は前回調査済みの記事と重複（libecity・sejuku・genai-ai.co.jp等）。新たに★候補と判断できるものは無く、ドラフト作成は見送り。

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- [クラシル株式会社の採用業務効率化セミナー（Offers）](https://voix.jp/?p=86500)：求職者本人向けではなく採用側（企業）の事例。ペルソナ設計→スカウト文生成を4段階パイプライン化し作業時間を1/4に短縮したと発表。転職エージェント向け事例と同様、AIコンサル方向の市場感メモとして追加（★ではない）

個人の業務効率
- [Claude Code×MCP 個人業務自動化ガイド：メール/カレンダー/Notion連携](https://aurant-technologies.com/?p=1373)：`job-daily-planner`（ドラフト済み）や既出の`Email Triage Commander`/Google Workspace MCPと内容が重複。新規候補としては追加せず、既存ドラフトの実装参考リンクとして記録のみ

ステータス：新規★候補なし。`categories.md`「未導入・検討中」への追記は見送り（既出事例の重複が中心で、独立した反映価値が薄いため）。xlsxへの新規行追加もなし。

**Step4レビュー**：`categories.md`の導入済みスキル一覧を再確認。前回（2026-10-22）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-24（いつものルーティーン）

前回（2026-10-23）から1日しか経っておらず、`knowledge/inbox/`もこのクラウド実行環境には同期されていないため未処理（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分）**

転職活動
- [2026年版:Claudeを24時間365日稼働の転職活動の武器にする方法(金融+AI業界編)](https://youmind.com/ja-JP/landing/x-viral-articles/claude-job-search-finance-ai)：履歴書最適化・模擬面接・給与交渉をClaudeで行う手順。既存の`salary-negotiation`候補（優先度B・未着手）を補強する参考事例として追記
- [非エンジニア経営者が「Claude Code」でやった13のこと](https://library.libecity.com/articles/01KMCNP73W8G9QZC4CFA6KB3GS)：SES業務の要員登録・案件登録などの自動化事例。転職活動というより個人の業務効率／AIコンサル方向の非エンジニア活用例としてメモ

note・コンテンツ制作
- [自分の文章の書き方をスキル化して記事を書いた体験談](https://library.libecity.com/articles/01KQP2K62H8S9Y1K7Y3Z0B1RBA)：2026-10-22に記録済みの「過去記事の文体パターンを抽出してスキル化」と同じ着想の別事例。`note-writer`拡張アイデアの裏付けとして追記のみ（新規候補としては追加しない）

個人の業務効率／チームの業務効率
- [Claude Code チーム導入5ステップ（uravation.com media一覧）](https://uravation.com/media-category/claude-code/)、[Claude Code活用セミナー（digirise.ai、560社支援実績）](https://digirise.ai/en/seminar/20260605-2/)：議事録・営業日報・アンケート集計・経費精算等の自動化事例。本文の数値（月50時間削減等）は未検証のため鵜呑み厳禁。`pm-ai-kit`の拡張ネタ（経費精算・営業日報）として一応メモ

ステータス：新規★候補なし。既存候補（`salary-negotiation`・`note-writer`拡張アイデア）の補強参考のみで、独立した新規候補としての反映価値は薄いため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`categories.md`の導入済みスキル一覧を再確認。前回（2026-10-23）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-25（いつものルーティーン）

実行前に、ローカルで実行された直近2回（2026-10-23・10-24）のコミットがこのクラウド環境のローカルrefでは一時的にdetached HEAD扱いで古い`main`参照しか見えていなかったことに気づいた。`git fetch`で確認した結果、実際には両コミットとも既に`origin/main`にpush済みで実害はなし（ローカルrefが単に古いキャッシュだった）。`main`ブランチをfast-forwardして整合させただけで、追加pushは発生していない。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。4カテゴリをWeb調査。

**新規候補（ネタ帳に追加。いずれも即ドラフト化は見送り）**

転職活動
- [squerne/open-career-skills](https://trendshift.io/repositories/75916)（GitHub、MITライセンス）：求人探索・模擬面接・カバーレター作成等7スキルの中に **evidence-miner**（git履歴や過去の作業ドキュメントから実績を自動抽出してSTARストーリー化する）という発想がある。既存`job-hunt-kit`はゼロから想定問答を作る前提だが、「過去の案件・作業ログから実績の種を自動で掘り出す」工程は無い。本プロジェクトの`gig-work-kit`納品物や`spot-consulting`の相談記録を素材にできそうで、既存スキルと微妙に粒度が違う作業として有望。もう1点、/applyパイプラインで「ドラフト担当が主張した実績をレビュー担当が裏取りする」という事実捏造防止の二段構成も、`job-hunt-kit`の品質チェックに参考になる
  - 判断：すぐにはドラフト化せず、まずは次回以降`job-hunt-kit`への追記（実績ソースから想定問答の種を拾う工程、捏造防止チェック）として検討する候補に留める

個人の業務効率／チームの業務効率
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)（Anthropic公式、2026年1月公開、**Apache-2.0**）：営業・カスタマーサポート・プロダクトマネジメント・マーケティング・法務・財務・データ分析・エンタープライズ検索・バイオ研究・プラグイン管理など11分野以上のプラグイン集（Skill＋スラッシュコマンド＋MCPコネクタ構成）。`skill-creator`/`mcp-builder`等と同じAnthropic公式路線で、ライセンス的にも取り込みやすい。特に財務・法務・データ分析系はAIコンサル方向（`dx-consulting-framework`/`spot-consulting-kit`）のクライアント提案ネタとして相性が良さそう
  - 判断：11分野を一度に検討するには範囲が広すぎるため即ドラフト化は見送り。`categories.md`「未導入・検討中」に★候補として追記し、次回以降に個別プラグイン（財務/データ分析あたりから）を絞って調査する

ステータス：新規★候補2件を`categories.md`・`スキル活用一覧.xlsx`に反映。ドラフト作成は見送り（範囲の絞り込みが必要なため）。

**Step4レビュー**：`categories.md`の導入済みスキル一覧を再確認。前回（2026-10-24）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-26（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分）**

転職活動
- 今回の検索では転職活動専用のClaude Codeスキル・事例に新規ヒットなし。上位結果は「2026年版おすすめClaude Codeスキル一覧」系のまとめ記事（Skill Creator・Git Commit Writer等、開発者向け汎用スキルが中心）で、転職活動に直接使える新しい型は見当たらなかった

note・コンテンツ制作
- note投稿までの一連の流れ（企画→Codexで文章修正→タイトル選定→見出し画像→投稿準備）、「1記事5日→1時間に短縮・アフィリエイト初収益149円」体験談、「Claude Codeに役割分担させて1週間で約20記事投稿」など、libecity等の個人体験談が複数ヒット。いずれも既存の`note-boss`チーム構成・`note-writer`文体学習アイデア（2026-10-22/24に記録済み）と同系統で、新規の型としての独立反映価値は薄いと判断
- [claudeskills.info 執筆スキルランキング](https://claudeskills.info/ja/best/writing-skills/)：edit-article系スキル（記事の編集・推敲用）がインストール数上位。第三者の独立検証はなく、`note-editor`との機能重複比較の参考メモ程度

個人の業務効率
- 検索結果の多くが研修会社・資料請求サイトの販促ページ（「業務時間60%削減」等、根拠不明の数字を掲げるもの）で、具体的な新規の型は確認できず。MCP連携の概要紹介（GitHub/Slack/GA4等）は既存知見の範囲内

チームの業務効率
- 同様に、セミナー・解説記事・自社宣伝記事が中心で、実名・数値付きの新規導入事例は見つからず。対象業務（Excel操作・ファイル処理・市場調査・資料作成の自動化）も既存の`pm-ai-kit`/`dx-consulting-framework`の範囲内
- [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)のFinanceプラグインについて追加調査：第三者ガイドで「variance analysis workflow」「GAAPスタンダード準拠」と言及されているのを確認したが、GAAPは米国基準で日本の会計実務とは異なり、リポジトリ側のskills/配下の具体的な内容（ファイル名・プロンプト構成）までは今回確認できなかった。前回（2026-10-25）の方針通り「次回以降に個別プラグインを絞って調査」を継続するが、Finance単体を今すぐ★候補に上げるには情報不足と判断し見送り

ステータス：新規★候補なし。既出テーマの補強メモのみで、`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`categories.md`の導入済みスキル一覧を再確認。前回（2026-10-25）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-27（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

個人の業務効率／チームの業務効率
- [Aurant Technologies「Claude Codeサービス」](https://aurant-technologies.com/service/claude-code/)：会計ソフトへの記帳など本番データを書き換える処理でAIに直接権限を渡さず、最小権限・承認フロー・操作ログの統制レイヤーを挟む構成を明示。既出の「freee/HubSpot/Slack連携事例」（2026-10-22記録）と同じ発信元だが、今回は統制設計（ガバナンス）の観点が新規。`dx-consulting-framework`のクライアント提案時に「AI自動化＋承認フロー」というセットで説明する際の参考として追記のみ（新規候補としては追加しない）

転職活動／note・コンテンツ制作
- 今回の検索では新規ヒットなし。上位結果は`job-hunt-kit`運用改善の参考記事（2026-10-22既出のlibecity記事）やnote自動化体験談（2026-10-22/24/26既出のsejuku・libecity記事）の再ヒットのみで、重複が中心

ステータス：新規★候補なし。補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を突き合わせ確認。両者は完全に一致し、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-28（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査したが、大半は既出記事（libecity・sejuku・digirise.ai・uravation.com等）の再ヒットで新規性は薄い。

**ネタ帳（今回の調査分）**

個人の業務効率／チームの業務効率（AIコンサル方向）
- [anthropics/financial-services](https://github.com/anthropics/financial-services)（Anthropic公式、Apache-2.0）：金融モデリング・エクイティリサーチ・投資銀行・プライベートエクイティ・資産運用向けのプラグイン集（Agent plugins・Vertical plugins・Partner plugins構成、LSEG/S&P Global等のデータ連携）。2026-10-25/26に追記した`anthropics/knowledge-work-plugins`のFinanceプラグインとは別リポジトリ
  - 判断：内容は投資銀行・資産運用等のウォール街的専門領域に特化しており、当プロジェクトが想定するSME（中小企業）向けDXコンサル（`dx-consulting-framework`/`spot-consulting-kit`）とは対象レイヤーがズレる。★候補にはせずメモのみ。クライアントに金融機関が含まれる場合の将来ネタとして記録

転職活動／note・コンテンツ制作
- 今回の検索では新規ヒットなし。上位結果はこれまでに記録済みの記事（求人分析・書類カスタマイズガイド、note自動化体験談等）の再ヒットのみ

ステータス：新規★候補なし。`anthropics/financial-services`は対象ズレのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-10-27）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-29（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`参照が、リポジトリ側で行われた履歴再構築（2026-10-29「公開用のスキルと知見（履歴を作り直し）」）より前の古い履歴（34コミット分）を指したまま分岐していたことに気づいた。作業ツリーに未コミットの変更は無かったため、ローカル`main`を`origin/main`（再構築後の履歴）に合わせて整合させた。古い34コミット分はこの再構築で意図的に置き換えられたものであり、実害はない。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

チームの業務効率
- 都内SaaSスタートアップ（エンジニア6名）のClaude Code導入研修事例（0120.co.jp、導入支援会社による自社発信）：機能開発のリードタイムを平均10営業日→4営業日に短縮、コードレビュー指摘工数45%減という具体的数字付き。チーム共通のスラッシュコマンドリポジトリ（`.claude/commands/`）化と、顧客データ・認証情報の扱いに関するセキュリティガイドライン策定もセットで実施。ただし導入支援会社自身が公開した数値で第三者検証はないため、`dx-consulting-framework`の「段階的導入＋ガバナンス」提案ネタの参考メモに留める（★ではない）

転職活動／note・コンテンツ制作／個人の業務効率
- 今回の検索では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド、sejuku note自動化手順、digirise.aiセミナー等）の再ヒットが中心

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-10-28）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-30（いつものルーティーン）

実行前にこのクラウド実行環境のローカル`main`参照を確認したところ、クローン直後は古いキャッシュ（`origin/main`が2026-10-26時点の旧34コミット履歴を指す状態）のままだった。`git fetch origin main`を実行すると実際の`origin/main`は既に2026-10-29の履歴再構築後（3コミット・orphan化済み）に更新されていたため（GitHub側では force-push 済み、ローカルの参照キャッシュが単に古かっただけ）、`git reset --hard origin/main`でローカル`main`を最新の公開履歴に整合させた。作業ツリーに未コミットの変更は無かったため実害なし。2026-09-12に発覚した実在勤務先名の漏えい（修正コミット`9905d21`で伏せ字化した件）は、この履歴再構築により当該古いコミット自体が`origin/main`の履歴から除去されていることを確認済み。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。4カテゴリをWeb調査。

**ネタ帳（今回の調査分）**

転職活動
- [40代子育てと転職活動の両立記事](https://library.libecity.com/articles/01M576G2P2DV8NW7V1MMPDR708)（2026-10-19）：個人ブログのClaude Code活用ユースケース紹介。具体的な新しい型・定量効果の記載はなく、既出のlibecity系体験談と同系統

note・コンテンツ制作
- [Claude Codeでnoteの運用は楽になる？記事作成の効率＆自動化手順](https://generative-ai.sejuku.net/?p=311758)：既出のsejuku記事（Playwright自動投稿＋公開前目視確認）と同じ構成で新規性なし
- HITO氏ブログ（2026年3月）：作業を「得意分野（文章執筆）」と「定型作業（装飾・SEO・入稿）」に分けてClaude Codeに定型部分だけ任せる切り分け方の言語化。既存の`note-boss`運用方針と一致するのみ

個人の業務効率／チームの業務効率
- 新規ヒットなし。MCPゲートウェイ比較記事はエンタープライズ向けガバナンス中心で個人利用には優先度低、NotebookLM MCP連携ガイドも既存のinbox運用と同方向で目新しい実装なし。チームの業務効率は日付の合わない過去記事・セミナー告知のみ

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-10-28）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-10-31（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

個人の業務効率／チームの業務効率
- [fyve.co.jp 福岡の中小企業向けClaude Codeガイド](https://fyve.co.jp/ai-advisor/articles/fukuoka-business-claude-code-guide)（2026-06-04）：請求書処理・メール返信・レポート作成・契約書チェックといった定型業務の自動化を扱う。既存`invoice-tax-prep`ドラフトや`dx-consulting-framework`の提案ネタと重複する範囲で、新しい型の記載はないため参考メモのみ

転職活動／note・コンテンツ制作
- 今回の検索では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド、sejuku note自動化手順、digirise.aiセミナー等）の再ヒットが中心

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-10-30）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-01（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`がHEAD detached状態で`origin/main`より1コミット遅れていたことに気づいた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout main && git merge --ff-only origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。4カテゴリをWeb調査。

**今回の発見（★候補ではないが`gig-work-kit`へ直接反映）**
- ココナラが2026年6月に発注者向け「発注AIアシスタント」（AIに答えると最適な依頼先を提案）と「ココナラ for ChatGPT」を開始、2026年8月期Q3決算ではAIカテゴリが前年比約300%成長と説明。クラウドワークスも2026年7月に「AIクラウドワークス」（AI実装の外注マッチング、対象は技術職中心）をリリース
  - 判断：新規スキル候補ではなく、既存`gig-work-kit`が継続的に取り込んでいる「プラットフォーム動向」の知見として即反映する方が適切と判断。`knowledge/gig-work-research.md`に22回目として記録し、`gig-work-kit`⑦（出品・応募のコツ）に「発注者の最初の接点がAIになる流れを踏まえた出品文の書き方」「AIカテゴリ市場が追い風」「AIクラウドワークスは対象層が違うため受注チャネルにはしない」を追記済み
  - `スキル活用一覧.xlsx`の既存`gig-work-kit`行（30行目）は元々「ローカル/loopでの自律リサーチを継続反映中」と記載済みのため、新規行追加・備考欄の変更は不要と判断

**ネタ帳（今回の調査分・補足のみ）**

転職活動／note・コンテンツ制作／個人の業務効率／チームの業務効率
- 上記以外の検索結果は、既出のlibecity求人分析ガイド・sejuku note自動化手順・digirise.ai/fyve.co.jp/0120.co.jpのセミナー事例の再ヒットが中心で、新規性のある型は確認できず
- Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず（直近の公式動向は2025年10〜12月のAgent Skills発表・オープン標準化が最新）

ステータス：新規★候補なし。既存`gig-work-kit`へのプラットフォーム動向反映のみ実施。`categories.md`「未導入・検討中」への追記・新規ドラフト作成は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-10-31）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-02（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`がHEAD detached状態で`origin/main`より2コミット遅れていたことに気づいた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout main && git merge --ff-only origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

個人の業務効率／チームの業務効率
- [Claude Codeで業務自動化するなら知っておくべき「失敗の現実」](https://claudecode.jp/ja/news/claude-business-use3)：非技術系ビジネスパーソンが勤怠打刻・カレンダー確認・日報生成を自動化しようとした体験談。「打刻ボタン自体は30秒で終わるが、認証エラーの切り分けには30分以上かかった」として、すべての繰り返し業務が自動化に向くわけではないと指摘。`dx-consulting-framework`のボトルネック仮説（例外処理・認証周りの手間を過小評価しがち）を補強する反面教師的な事例として参考メモに留める（★ではない、既存スキルへの追記は見送り）
- クラウドワークスの「AIクラウドワークス」正式リリース日を再確認：2026-11-01の記録では「2026年7月リリース」としていたが、今回の調査では「事前登録10,000名超→2026年8月20日に正式リリース」という情報を確認。日付の精度は低い既出情報の補正程度であり、対象層（技術職中心）の判断自体に変更はないため`gig-work-kit`への追記は見送り

転職活動／note・コンテンツ制作
- 今回の検索では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド、sejuku note自動化手順等）の再ヒットが中心
- Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず（直近の公式動向は2026年2月の企業向けプラグイン10種、4月のプラグインマーケットプレイス公開が最新）

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加・既存スキルへの修正は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-01）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-03（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`がHEAD detached状態で`origin/main`より3コミット遅れていたことに気づいた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout main && git merge --ff-only origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**新規候補（★・ネタ帳とcategories.md/xlsxに反映。ドラフト化は見送り）**
- **[Career-Ops]**（[github.com/santifer/career-ops](https://github.com/santifer/career-ops)、MIT、2026-11-03調査）：スペインのSantiago Fernández de Valderrama氏が自身の2026年転職活動（740件の求人評価・66件応募・12件面接・内定1件）を経て公開したOSS。Claude Codeのスキルファイルとして14モードを実装し、求人をA-F評価(10軸)・ATS最適化CV自動生成・求人URLのバッチ処理(122件並列の報告あり)・パイプライン一元トラッキングを行う。CLI非依存（Claude Code/Codex/OpenCode/Gemini CLI/Qwen/Copilotで動作、Claude Codeが最多ランタイムと説明）。既出の`squerne/open-career-skills`のevidence-miner（別著者・別アプローチ：過去実績の裏取り中心）とは異なり、求人評価とCV生成パイプラインという`job-hunt-kit`に無い粒度の工程
  - 判断：有望度は高いが、出典記事間でGitHub star数が9.1K〜49K+と大きく矛盾しており（他の報告数値の信頼性も要注意）、CLI非依存で「Claude Code専用スキル」とは言い切れない点もあるため、即ドラフト化はせず`categories.md`「未導入・検討中」に★候補として追記のみ。次回以降、リポジトリ本体を直接確認した上でA-Fスコアリング・ATS最適化CV生成あたりを`job-hunt-kit`への機能追加候補として検討する

**ネタ帳（今回の調査分・補足のみ）**

チームの業務効率／AIコンサル方向
- 株式会社クラウドワークスコンサルティングが、Anthropicのグローバルパートナープログラム「Claude Partner Network」の認定パートナーに選定（2026-08-27発表）。Anthropicはこのネットワークに2026年内で初期1億ドルを投資すると表明し、4段階のティア構成（Registered/Select/Preferred/Global Premier）があるとされる。クラウドワークス自体は`gig-work-kit`で既に受託先プラットフォームとして追跡中だが、その関連会社がAI導入コンサルの認定パートナーになったという事実は、`dx-consulting-framework`/`spot-consulting-kit`が将来目指す「AIコンサルタント就業」方向の市場が本格化している裏付けとして参考メモに留める（★ではない、既存スキルへの追記は見送り）
- Agent Skills仕様がLinux Foundation傘下のAgentic AI Foundation(AAIF)に寄贈されオープン標準化（2026-10-22）：ガバナンス面のニュースでスキル内容そのものではないため、参考メモのみ

転職活動／note・コンテンツ制作／個人の業務効率
- 上記Career-Ops以外では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド、sejuku note自動化手順等）の再ヒットが中心
- Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず（直近の公式動向は上記AAIF寄贈が最新）

ステータス：新規★候補1件（Career-Ops）を`categories.md`・`スキル活用一覧.xlsx`に反映。ドラフト作成は見送り（出典数値の信頼性要確認のため）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-02）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-04（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`がHEAD detached状態で`origin/main`より4コミット遅れていたことに気づいた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout main && git merge --ff-only origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- [Career-Ops](https://github.com/santifer/career-ops)の追加調査：モード数の記載が「14モード」（2026-11-03既出）と「12モード」（別の比較記事）で揺れており、star数も新たに「42.8k／8.9kフォーク」「54,954」という、既出の「9.1K〜49K+」ともさらに異なる数字が出てきた。出典ごとに大きく矛盾する状態が続いているため、前回（2026-11-03）の判断（即ドラフト化せず★候補のまま保留、リポジトリ本体を直接確認してから検討）を維持。新たな追記はせず現状のまま

個人の業務効率／チームの業務効率
- Anthropic公式のClaude Skills関連の新発表は2026年11月時点で確認できず（直近の公式動向は2025年12月18日のAgent Skillsオープン標準化が最新、2026-10-22に記録済みのAAIF寄贈と同系統）
- ココナラ「発注AIアシスタント」「ココナラ for ChatGPT」（2026-11-01に既に`gig-work-kit`へ反映済み）を再確認したのみで新情報なし。クラウドワークス側の発注者動向を示す一次情報も見つからず
- 市場全般として「AIで代替しやすい業務の単価は下落、専門性の高い業務の単価は上昇」という編集者ブログの指摘があったが、調査元非明示で根拠不明なため参考メモに留め、既存スキルへの反映は見送り

note・コンテンツ制作
- 今回の検索でも新規ヒットなし。上位結果はこれまでに記録済みのsejuku・libecity記事の再ヒットが中心

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加・既存スキルへの修正は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-03）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-05（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`がHEAD detached状態で`origin/main`より5コミット遅れていたことに気づいた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout main && git pull origin main --ff-only`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 今回の検索では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド・子育てと転職活動両立記事、クラシル採用業務セミナー等）の再ヒットが中心

note・コンテンツ制作
- [claudskills.com](https://claudskills.com/skills/note-article/)：Claude Code用SKILL.mdをコミュニティ投稿形式で集めた外部レジストリに「note記事作成」スキルが掲載されているのを確認。このクラウド実行環境のネットワーク許可リストに`claudskills.com`が含まれておらずWebFetchで内容を確認できなかったため、具体的な中身・ライセンスは未検証。次回以降、ユーザーのローカル環境（ネットワーク制限が異なる）での確認、またはこのクラウド環境のネットワーク許可リスト追加をユーザーに相談した上で内容確認を検討
- その他は既出のsejuku記事（Playwright自動投稿＋目視確認）・fyve.co.jp記事（スキル作成ワークフロー・自動化ガイド、いずれも同様の理由で本文未確認）の再ヒットが中心

個人の業務効率／チームの業務効率
- 既出のdigirise.ai・sejuku・0120.co.jp・fyve.co.jp・media.souzoh-official.com（MCP設定解説）等の再ヒットのみ。新しい型・定量効果の記載は確認できず

ステータス：新規★候補なし。`claudskills.com`（外部SKILL.mdレジストリ）の存在のみ記録し、内容未検証のため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-04）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-06（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`がHEAD detached状態で`origin/main`より6コミット遅れていたことに気づいた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout main && git merge --ff-only origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**新規ドラフト作成：[job-posting-fit-score]**
- [Career-Ops](https://github.com/santifer/career-ops)（2026-11-03から4日連続で★候補として保留していた件）について、今回GitHub本体を直接WebFetchで確認した。結果：**80.7k★・MIT license・3,935 commits**。アグリゲーターサイト（thepromptshelf.dev・skillrank.it.com等）の星数が9.1K→11.9K→42.8K→54,954→73,000+→80.7Kと時系列で大きく揺れていた件は、情報源の信頼性問題ではなく「公開から急成長中のリポジトリを異なる時点でスナップショットした結果」と判断できた（MIT・実体のあるリポジトリであることは直接確認で確定）
  - 判断：A-F評価(10軸)の求人票スコアリング・ATS最適化CV生成という`job-hunt-kit`/`company-scoring-sheet`どちらにも無い粒度の発想を、コード移植ではなく本プロジェクト方式（プロンプト＋テンプレ）で再設計し、`skill-scout/drafts/job-posting-fit-score/SKILL.md`としてドラフト化した
  - 既存ドラフト`company-scoring-sheet`（企業単位の比較）とは対象粒度が違う（本ドラフトは求人票1件単位）ため、別ドラフトとして独立させた
  - Career-Ops本体の求人サイトスクレイピング・URLバッチ処理機能は、利用規約・個人情報保護の観点から意図的に不採用（手動貼り付け前提を維持）と明記済み
  - `categories.md`「未導入・検討中」とスキル活用一覧.xlsx（既存Career-Ops行のステータス更新＋新規行1件追加）に反映済み
  - ステータス：ドラフト作成済み（→ `skill-scout/drafts/job-posting-fit-score`）。本採用判断はユーザー確認後

**ネタ帳（今回の調査分・補足のみ）**

転職活動／note・コンテンツ制作／個人の業務効率／チームの業務効率
- 上記Career-Ops関連の深掘り以外では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド、sejuku note自動化手順、digirise.ai/uravation.comのセミナー事例等）の再ヒットが中心
- Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず

ステータス：新規★候補なし（Career-Opsは既存★候補のドラフト化が完了したのみ）。`categories.md`「未導入・検討中」はCareer-Ops行を更新、`スキル活用一覧.xlsx`は既存1行更新＋新規1行追加。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-05）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-07（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態で`origin/main`より数コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

チームの業務効率
- Money Forwardのケーススタディ（Anthropic公式casestudies.com掲載）：社内エンジニアのClaude Code利用率80%超、1人あたり週平均7時間削減と報告。ベンダー公式発信で第三者検証はなく、既出の0120.co.jp（都内SaaSスタートアップ、リードタイム10→4営業日）・digirise.aiセミナー事例と同系統（開発チーム向けの定量効果メモ）。`dx-consulting-framework`の提案ネタ程度に留め、新規候補としては追加しない

転職活動／note・コンテンツ制作／個人の業務効率
- 今回の検索では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド、sejuku note自動化手順・記事執筆手順、digirise.ai/uravation.com/ai-rise.netのnote自動化・業務効率化記事等）の再ヒットが中心
- Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず（直近の公式動向は2026-10-22に記録済みのAAIF寄贈が最新）

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-06）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-08（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（珍しくHEAD detachedや参照キャッシュのズレは発生せず）。作業ツリーに未コミットの変更も無し。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 今回の検索では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド等）や開発者向け汎用スキルのまとめ記事が中心。`job-posting-fit-score`（Career-Ops由来、2026-11-06ドラフト化済み）に関する新情報も無し

note・コンテンツ制作
- [claudskills.com](https://claudskills.com/skills/note-article/)（2026-11-05既出の外部SKILL.mdレジストリ）を再調査し、ページの説明文までは確認できたが、SKILL.md本体・ライセンス（元リポジトリ依存とのみ表示）は依然未検証。判断は前回から変更せず保留継続

個人の業務効率／チームの業務効率
- 新規ヒットなし。Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず（直近の公式動向は2026-10-22記録済みのAAIF寄贈が最新）。上位結果は既出のdigirise.ai・fyve.co.jp・sejuku等のセミナー・解説記事の再ヒットが中心

ステータス：新規★候補なし。既出テーマの補強メモ・保留継続のみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-07）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-09（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態で`origin/main`より1コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

チームの業務効率
- [Classmethodのケーススタディ](https://www.casestudies.com/company/claude/case-study/43c-classmethod-accelerates-development-velocity-with-claude-code)（Anthropic公式casestudies.com掲載）：開発工程へのClaude Code組み込みで生産性10倍を報告。開発効率化が主眼でチームの業務自動化（議事録・経費精算等）とは毛色が違う上、既出のMoney Forward（2026-11-07既出）・0120.co.jp等と同系統のベンダー寄りの定量効果メモ。新規候補としては追加しない

転職活動／note・コンテンツ制作／個人の業務効率
- 上記以外では新規ヒットなし。上位結果はこれまでに記録済みの記事（libecity求人分析ガイド・子育てと転職活動両立記事、sejuku note自動化手順、Career-Ops関連のthepromptshelf.dev記事等）の再ヒットが中心
- Career-Ops（`job-posting-fit-score`としてドラフト化済み、2026-11-06）に関する新情報も無し
- Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず（直近の公式動向は2026-10-22記録済みのAAIF寄贈が最新）

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-08）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-10（いつものルーティーン）

このクラウド実行環境のローカル`main`参照は`origin/main`より1コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- Career-Ops関連の比較記事（thepromptshelf.dev「Career-Ops vs LazyApply vs JobScan」）がヒット。LazyApply（大量自動応募SaaS）・JobScan（ATS最適化SaaS）と比べ、Career-Opsはローカル実行でカスタマイズ性が高い点が特徴とされるが、Career-Ops自体は既に`job-posting-fit-score`としてドラフト化済み（2026-11-06）であり、LazyApply/JobScanはSaaS製品でClaude Codeスキルではないため新規候補としては追加しない
- 上記以外は既出記事（libecity求人分析ガイド、Career-Ops関連記事群）の再ヒットのみ

note・コンテンツ制作
- [note/Qiita/Zenn 3媒体対応スキル設計記事](https://zenn.dev/aiandao/articles/three-repo-blog-skill-design-20260506)、[Obsidian Web Clipper×Claude Codeでの技術記事自動整理](https://dev.classmethod.jp/articles/obsidian-claude-clip/)がヒットしたが、いずれもこのクラウド実行環境のネットワーク許可リスト外（`zenn.dev`・`dev.classmethod.jp`）でWebFetch不可のため本文未検証。前回（2026-11-05/08）の`claudskills.com`と同様の制約。内容未確認のため`categories.md`への反映は見送り、タイトルのみ記録
- `claudskills.com`のnote記事作成スキルは今回も再ヒットのみで新情報なし

個人の業務効率／チームの業務効率
- 新規ヒットなし。上位結果は既出のdigirise.ai・fyve.co.jp・0120.co.jp・Money Forward/Classmethodケーススタディ等の再ヒットが中心。Anthropic公式の新規スキル・プラグインリリースも2026年11月時点で確認できず

ステータス：新規★候補なし。ネットワーク制約で本文未検証の記事2件（zenn.dev、dev.classmethod.jp）をタイトルのみ記録。`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-09）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-11（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態で`origin/main`より1コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**今回の発見（★候補ではないが既存ドラフトへ注記反映）**
- **[him0/freee-mcp]**：freee会計APIと接続するMCPサーバー。`invoice-tax-prep`ドラフト（2026-10-22作成）が「本採用に向けた確認事項」で挙げていた「freee/マネーフォワード連携まで踏み込むか」という論点に対する具体的な実装候補だが、出典間でライセンス表記が一致しない（Apache-2.0とする出典とlicense not foundとする出典がある）ため、採用時は要再確認の注記として`skill-scout/drafts/invoice-tax-prep/SKILL.md`に追記のみ実施。ドラフトの採否判断自体は変更せず

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 新規ヒットなし。Career-Ops関連記事（thepromptshelf.dev比較記事・walkthrough記事、x-cmd.com）の再ヒットのみで、モード数「12」star数「44,554〜47,000+」という既出とまた異なる数字が出ているが、既存の判断（成長中リポジトリのスナップショット差）を変える新情報ではない。英語圏のcommunity skill registry（skills.lc, skills.sh, claudeskills.info等）に"LinkedIn Job Resume Optimizer"等の個人投稿スキルもあったが、既出のLinkedIn MCPサーバーと同系統（規約リスク既知）で新規性なし

note・コンテンツ制作
- [claudskills.com note-article](https://claudskills.com/skills/note-article/)（2026-11-05から本文未検証だった件）の詳細が今回判明：note-mcp＋Codex MCPでサムネイル生成込みの自動投稿まで行う構成。認証情報の扱い・ライセンスは依然未検証のため★候補にはせず記録のみ
- [skills.sh note-automation](https://www.skills.sh/anyoneanderson/note-md-publisher/note-automation)：セキュリティ監査で"medium risk"と明記されたnote自動投稿スキル。既存の「note自動投稿は規約上要注意」という判断を補強する反面教師的事例として参考メモ

個人の業務効率
- 上記`him0/freee-mcp`以外では新規性のある候補なし。`harperreed/office-admin-claude`等は既出のExecutive Assistant Persona系と機能重複

チームの業務効率
- [SuperIntern MCPによる会議アクションアイテム→Linear Issue自動化](https://super-intern.com/en/blog/2026-superintern-mcp-linear-action-items)、[Classmethod「Claude CodeをPMアシスタントにする」](https://dev.classmethod.jp/en/articles/claude-code-pm-inbox-skills-pattern/)：いずれも`pm-ai-kit`の設計参考程度で、独立スキル化の必要性は薄いと判断

ステータス：新規★候補なし。`invoice-tax-prep`ドラフトへ実装参考の注記1件を追加したのみ。`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り（ドラフトの軽微な注記のみで、xlsx反映対象となる新規スキル候補ではないため）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-10）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-13（いつものルーティーン：前回11-11から2日空き）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規候補（ネタ帳に追加。★判断は保留）**

転職活動
- [proficientlyjobs/proficiently-claude-skills](https://github.com/proficientlyjobs/proficiently-claude-skills)（フリーランス個人公開、15スキル集）：レジュメ(PDF)アップロード→好み設定→職務経歴ヒアリングの`setup`スキルと、それに基づく`job-search`スキルが中心。既出`job-posting-fit-score`(Career-Ops由来)は求人票A-F評価＋ATS最適化CVが主眼だが、本リポジトリは「職務経歴インタビュー形式でのオンボーディング」という工程が特徴的で`company-analysis-full`の経歴整理と重なる部分もある
  - 判断：出典間でstar数が64〜309と大きく不一致、複数サイトで最終更新が2026年3月時点と表示されており（Career-Opsのような継続成長中ではなく停滞気味の可能性）、ライセンスも未確認。即★候補にはせず、次回以降GitHub本体を直接確認してから判断する候補としてネタ帳に留める

**ネタ帳（今回の調査分・補足のみ）**

note・コンテンツ制作
- [TacoSkill LAB「note-draft」](https://tacoskill-lab.duckdns.org/skill/note-draft--c4ee79ea)、[claudskills.com「note-article-generator」](https://claudskills.com/skills/note-article-generator/)、library.libecity.comの新規記事（2026-10-29付「記事づくりの好みをスキルに残す」工夫）：いずれもこのクラウド実行環境のネットワーク許可リスト外でWebFetch不可のため本文・ライセンス未検証。タイトルのみ記録し★候補化は見送り

個人の業務効率／チームの業務効率
- 新規性のある候補なし。個人の業務効率はclaudskills.com等のコミュニティレジストリに「personal-productivity」「daily-planning」系スキルが多数あったが既存`invoice-tax-prep`・Executive Assistant Persona系と機能重複。チームの業務効率は[Anthropicチーム自身の活用事例（公式）](https://claude.com/ja/resources/articles/how-anthropic-teams-use-claude-code)がヒットしたが、セキュリティ・データインフラ・プロダクトデザインチームのエンジニアリング業務向けで、本プロジェクトが想定する非エンジニア業務改善とは対象層がズレるため★候補にはせず

ステータス：新規★候補なし（proficiently-claude-skillsは保留扱いでネタ帳のみ・categories.md/xlsxへの反映は見送り）。ドラフト作成なし。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-11）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-15（いつものルーティーン：前回11-13から2日空き）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規候補（ネタ帳に追加。★判断は見送り＝即不採用方針）**

転職活動
- AI求人検索・応募の自動化を前提にしたMCPサーバーが複数確認された：**SkillMatch MCP**（PyPI、GitHubポートフォリオ＋レジュメ＋求人好みの接続）、**LoopCV**（Claude連携＋自動応募スキル）、**HireJack**、**Job Apply Plugin**（neonwatty、Claude Codeプラグイン形式）。いずれも応募プロセス自体をAIに代行させる設計が中心で、本プロジェクトの「ログイン・応募・メッセージ送信は本人のみ」という方針（`gig-work-kit`等で明記済み）と衝突するため、導入候補としては不採用とする。トレンドとして一応記録のみ
- `proficientlyjobs/proficiently-claude-skills`（2026-11-13に星数不一致で保留扱い）：今回は比較的一貫した「MIT・約340★」という数字を確認できたが、即★化はせず保留継続
- `Career-Ops`：star数の出典間ばらつきは依然継続（68,000〜79,000）。別organization（`career-ops-hq/career-ops`）名義のリンクも見つかったが、既にドラフト化済み（`job-posting-fit-score`）の判断は変更なし

note・コンテンツ制作
- note公式「レビュープラス」のAI文体学習機能（2026-07-14追加、note pro限定）：既存note記事から文体を学習してトンマナに寄せる公式機能。2026-10-22/24/26に記録済みの「`note-writer`に文体学習工程を追加するアイデア」の市場的裏付けとして参考になるが、note公式機能自体はClaude Codeスキル候補ではないため新規候補には追加せず

**ネタ帳（補足のみ）**

個人の業務効率
- 新規ヒットなし。コミュニティのSkillレジストリ（claudskills.com等）に類似の個人向けスキルは多数あるが、いずれも既出の`invoice-tax-prep`・`job-daily-planner`等と機能重複

チームの業務効率
- 新規ヒットなし。uravation記事のROI失敗パターン3つ（ツール導入目的化・丸投げ・効果測定前の撤退）を`dx-consulting-framework`の失敗事例メモとして参考に留める（スキル本体への追記は見送り、具体的な数値の出典信頼性が低いため）

ステータス：新規★候補なし。AI求人応募自動化MCPのトレンドは方針上の不一致を理由に明示的に不採用と記録。`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-13）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-16（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**既存ドラフトへの実装参考追記**
- `invoice-tax-prep`ドラフトに、`kazukinagata/shinkoku`（日本の確定申告自動化、24コンポーネント構成でe-Tax入力まで対応。第三者ディレクトリではMIT・約342〜352★と一貫表示だがリポジトリ本体のLICENSE未確認）と`traygerbig/clawhub-skills`内のFreee Agent（freee会計・人事労務の仕訳・経費・請求書管理。SKILL.md記載はMIT/Author: hanabi-jpnだが第三者ミラーでは著者表記が別名で不一致）を実装参考候補として追記。既存の`him0/freee-mcp`（2026-11-11追記）と同様、採用時はライセンス・著者の直接確認が必要と明記

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- Career-Opsのstar数ブレは今回も継続（67,975〜78,975）。既存の「急成長中リポジトリのスナップショット差」判断は変更なし。`varunr89/resume-tailoring-skill`（MIT確認済み、ATS最適化レジュメカスタマイズ）もヒットしたが既出`ResumeSkills`/`Career-Ops`と機能重複が大きくstar数（267〜608）も出典間不一致のため新規候補には追加せず

note・コンテンツ制作
- note自動投稿の実装手段として**Browser Use CLI**（Playwrightの代替、ログインセッション保持・画像アップロードの安定性が特徴とされる）を使うfyve.co.jp記事群を確認。既存の「note自動投稿は規約上要注意」という立場は変わらず、実装ツールの選択肢が増えたという情報のみ記録（★ではない）
- 「ブログ記事URL→note下書き生成」で1本2時間→15分という個人体験談（library.libecity.com）。既出の文体パターン抽出系と同系統で数値は未検証

個人の業務効率
- 上記の`invoice-tax-prep`実装参考2件以外は新規性なし。Gmail/Calendar/Notion連携は既出aurant-technologies記事の再ヒットが中心

チームの業務効率
- `anthropics/knowledge-work-plugins`のLegalプラグイン内訳（契約レビュー・NDAトリアージ等9スキル構成）を第三者アグリゲーター経由で確認したが出典は未検証で1件のみ。既存★候補の判断を変える新情報ではないため追記は見送り

ステータス：新規★候補なし。`invoice-tax-prep`ドラフトへの実装参考追記のみ実施。`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-15）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-17（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（珍しくHEAD detachedや参照キャッシュのズレは発生せず）。作業ツリーに未コミットの変更も無し。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**新規★候補**：なし（4カテゴリすべて）

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- Career-Ops関連の比較記事（thepromptshelf.dev・x-cmd.com）の再ヒットが中心で、モード数「12」という記載は既出と一致。新たに**Career Fit Coach**（求人をA〜Dの優先度ティアに分類し、根拠のない実績の記載を防ぐ仕組みを持つとされる）と**Palette Talent Skill**（6つの職種プロファイルに基づく求人探索・適合度スコア・職務経歴書生成・面接後振り返り）がヒット。いずれも既存の`job-posting-fit-score`ドラフト（Career-Ops由来）や`squerne/open-career-skills`のevidence-miner（実績裏取り）と機能が重なり、出典もコミュニティアグリゲーター（mcpmarket.com等）のみで一次情報未確認のため、新規候補としては追加せずネタ帳に留める
- **claude-jobs**（テック求人検索スキル、69★、最終更新2026年2月）もヒットしたが、検索対象が海外テック求人中心で本プロジェクトの対象層とズレるため不採用

note・コンテンツ制作
- 新規ヒットなし。上位結果はこれまでに記録済みの記事（sejuku note自動化手順、claudskills.com note-article、zenn.dev/dev.classmethod.jpの技術記事整理等、後者2件は依然ネットワーク許可リスト外で本文未検証）の再ヒットが中心

個人の業務効率
- 一人企業の経営者が、約100名分の情報を1人ずつ確認してExcelに手入力する作業（数時間）をClaude Codeに任せて5分に短縮したという体験談（ccwm.substack.com）。既出の「反復的な確認＋Excel入力」系の自動化事例と同系統で、具体的な新しい型の提示はないため参考メモのみ
- 非エンジニア向け活用ガイド（ai-revolution.co.jp）が「CLAUDE.md・Skills・Sub-agents・MCP・Routines・/goal」の6機能を基本整理として提示。本プロジェクトの運用（skill-scout・各種kit）とも概ね一致する内容で、新規性のある型ではないため追記は見送り

チームの業務効率
- Workato×Anthropicの事例（claude.com公式）：顧客が8ヶ月で800以上のMCPサーバーを作成したと報告。エンタープライズ規模のMCP活用報告だが、本プロジェクトが想定するSME向けDXコンサル（`dx-consulting-framework`）とは規模感がズレるため★候補にはせず参考メモのみ
- その他は既出のaurant-technologies・saiteki-ai・fyve.co.jp記事の再ヒットが中心

ステータス：新規★候補なし。既出テーマの補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-16）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-18（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（HEAD detachedや参照キャッシュのズレは発生せず）。作業ツリーに未コミットの変更も無し。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**既存ドラフトへの実装参考追記**
- `invoice-tax-prep`ドラフトに、`freee/freee-mcp`（**freee公式**のMCPサーバー、https://github.com/freee/freee-mcp）を追記。既出の`him0/freee-mcp`（コミュニティ版、ライセンス表記不一致で要注意だった）とは別物で、freee社自身が提供しているためライセンスの不確実性が無い。ただし紹介内容は月次決算チェック・予実分析が中心で、請求書発行・確定申告そのものへの直接言及は確認できておらず、本ドラフトの用途に合うかは採用検討時に別途確認が必要と明記した

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 新規★候補なし。Career-Opsのstar数ブレは今回も継続（既出の「急成長中リポジトリのスナップショット差」判断を変える新情報ではない）。`proficientlyjobs/proficiently-claude-skills`（保留中）について、第三者セキュリティ監査サイト（agentskill.sh）で「2つの脅威カテゴリにわたる6件の問題を検出」という情報を新たに確認。既存の保留判断（stars・更新日の不一致で即★化しない）は変更しないが、将来採用を検討する場合はこの監査結果の確認が追加の前提条件になる
- LoopCV・SkillMatch MCP等の応募代行系は既出・既に方針不一致で不採用

note・コンテンツ制作
- 新規ヒットなし。既出のsejuku/libecity/fyve.co.jp系記事の再ヒットのみで、note連携固有の新規事例は確認できず

個人の業務効率
- 新規ヒットなし（上記freee公式MCPのみ既存ドラフトへの実装参考として反映）

チームの業務効率
- 新規ヒットなし。議事録自動化・MCP連携事例は既出パターン（techaide.jp議事録→Issue自動化、pm-ai-kit等）の範囲内

ステータス：新規★候補なし。`invoice-tax-prep`ドラフトへの実装参考追記のみ実施。`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-17）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-19（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**新規★候補**：なし（4カテゴリすべて）

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- Career Fit Coach・Palette Talent Skill・claude-jobs（いずれも2026-11-17記録済み）が再ヒットのみ。新情報なし
- 既出のCareer-Ops（`job-posting-fit-score`としてドラフト化済み）・libecity求人分析ガイド等の再ヒットが中心

note・コンテンツ制作
- fyve.co.jp記事群（スキル作成ワークフロー・Browser Use CLIでのnote投稿、いずれも既出）の再ヒットのみ。新規事例なし

個人の業務効率／チームの業務効率
- 新規性のある候補なし。uravation.com系の業務自動化事例記事（製造業A社の月次集計時間短縮等、具体的数字付き）がヒットしたが、既出の0120.co.jp・Money Forward等と同系統のベンダー/研修会社発信の未検証数値であり、新しい型の提示もないため参考メモ程度に留め、既存スキルへの反映は見送り

ステータス：新規★候補なし。既出テーマの再ヒットが中心のため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-18）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-20（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**既存ドラフトへの実装参考・注記追記**
- `job-posting-fit-score`ドラフトに、Career-Ops本体が第三者セキュリティスキャンサイト（skills.sh）で「high risk」判定されているという新情報を注記として追加。本ドラフトはコード移植ではなく発想のみの再設計のため直接の影響はないが、将来Career-Ops本体を追加で取り込む判断をする際の前提条件として明記
- `invoice-tax-prep`ドラフトに、`davila7/claude-code-templates`コレクション内の**invoice-organizer**（受領した請求書・領収書ファイルの整理：抽出→統一命名→フォルダ振り分け）を実装参考として追記。本ドラフトの「作成・要否判定」とは粒度が異なる工程であり、ライセンス・信頼性未確認のため即採用はせず参考メモ止め

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 新規ヒットなし。SyncGTM「job-hunter」（応募自体はレビューゲート付きで人間確認とする商用製品、ライセンス不明）、JobSpy系MCP（LinkedIn/Indeed横断スクレイピング）を確認したが、いずれも既出の「応募代行・スクレイピング系は規約・方針不一致で不採用」路線のため不採用

note・コンテンツ制作
- 新規ヒットなし。「note-article」（GarlondWorks作、ビジネス向け記事をnote.com向けに書くスキル）がヒットしたが、既存`note-boss`/`note-writer`と機能重複が大きく、出典もコミュニティディレクトリのみでライセンス未検証のため新規候補には追加せず

個人の業務効率
- 上記`invoice-organizer`以外では新規性のある候補なし

チームの業務効率
- ZoomのMCPコネクタ（Claude Cowork/Claude Code向け、会議の文字起こし・要約・録画へのアクセス）を確認したが、既出のRead AI/Tactiq MCPと同系統（会議データ連携コネクタ）で`pm-ai-kit`/`dx-consulting-framework`に無い新しい「型」ではないため★候補にはせず

ステータス：新規★候補なし。既存ドラフト2件（`job-posting-fit-score`・`invoice-tax-prep`）への注記追記のみ実施。`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-19）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-21（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**既存ドラフトへの実装参考追記**
- `invoice-tax-prep`ドラフトに、**マネーフォワード クラウド会計 公式MCPサーバー**（https://biz.moneyforward.com/accounting/smb/function/mcp/ ）を追記。freee公式MCP（既出）とは別会社・別製品の公式MCPで、仕訳取得・作成・更新や残高試算表取得等に対応。公式SaaS機能のためライセンス不確実性は無いが、1時間ごとの再認証・AI学習データ提供オプトアウト設定必須という注意点がある。請求書発行・確定申告そのものへの直接対応は未確認のため、採用検討時に別途確認が必要と明記した

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 新規性なし。`MadsLorentzen/ai-job-search`（MIT、`/scrape`→`/apply`で求人検索・応募を自動化、star数は出典間で12.9k〜33kと不一致）を確認したが、既存の「応募代行・スクレイピング系は規約・方針不一致で不採用」路線に該当するため不採用（LoopCV・SkillMatch MCP等と同カテゴリ）

note・コンテンツ制作
- 新規性なし（弱い候補1件のみ、確度低く記録に留める）：**Note Writer & AI Publisher**（mcpmarket.com掲載）。note.com向けSEO最適化記事作成＋AI画像生成込み自動投稿とされるが、出典はコミュニティディレクトリのみでライセンス・一次リポジトリ未確認。既出`GarlondWorks note-article`と機能重複が大きく独立候補とは言い難い

個人の業務効率
- 上記マネーフォワード公式MCP以外では新規性なし。Executive Assistant系（jay-stacey/executive-assistant、jeremylongshore系、ailabs-393 personal-assistant等）も複数ヒットしたが、いずれも既出Google Workspace MCP＋Todoist/Jira/Linear等の組み合わせで機能重複、出典もコミュニティディレクトリのみでライセンス未検証のため報告対象外

チームの業務効率
- 新規性のある候補は確度が低いため★候補にはせず参考メモのみ：**SalesNow MCP連携事例**（salesnow.jp記事、出典1件・ネットワーク制限でWebFetch不可・本文未検証）。BtoB SaaS企業向けに対象企業動向を週次自動確認→Slack通知し、営業朝会準備の週8時間をゼロにしたと報告。営業インテリジェンス×Slack通知という既出事例にない組み合わせだが、出典・数値・ライセンス/料金体系いずれも未検証のため即反映は非推奨（2026-12-21追記：PR TIMES公式プレスリリースで一次情報を直接確認できたため★へ格上げ。詳細は2026-12-21の項を参照）

ステータス：新規★候補なし。`invoice-tax-prep`ドラフトへの実装参考追記のみ実施。`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-20）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-22（いつものルーティーン）

このクラウド実行環境のローカル`main`はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.mdに反映。ドラフト化は見送り）**
- **[xungirl/jd-resume-tailor]**（https://github.com/xungirl/jd-resume-tailor 、GitHub本体を直接確認：MIT・0 stars・54 commits・公開直後）：既存の経歴から「事実バンク」を作り求人票に合わせて選択・並べ替えのみで履歴書を作る（新しい実績の捏造禁止）、根拠のないスキルは「準備すべきギャップ」として報告するという発想。`job-hunt-kit`に無い「捏造防止＋ギャップの面接対策への変換」という工程
  - 判断：0 stars・公開直後（2026-11-20に3エージェントでのE2Eテストを実施したと記載されたばかり）で実績・継続性が未確認のため、即ドラフト化はせず`categories.md`「未導入・検討中」に★候補として追記のみ。求人票取得のATS API連携部分は規約・個人情報観点で不採用（手動貼り付け前提に読み替える）

**既存ドラフトへの実装参考追記**
- `invoice-tax-prep`ドラフトに、`Ryou-Koshimizu/japan-business-mcp`（GitHub本体を直接確認：MIT・0 stars・54 commits）を追記。和暦変換・祝日営業日計算・支払期日算出・適格請求書登録番号チェック・消費税/源泉徴収計算・印紙税判定等12ツールを、LLMの推測ではなく決定的な計算ツールとして提供する発想が、本ドラフトが「要確認」としてきた税額計算部分の実装参考になる。0 stars・公開直後のため採用時は動作確認が必要

**ネタ帳（今回の調査分）**

転職活動
- `mark-ua/claude-career-kit`（MIT、全スキルが`master-resume.json`という単一の事実データを参照する設計）：設計思想のみ参考メモ。同リポジトリのjob-huntスキル自体はLinkedIn/Indeed等をブラウザ巡回して求人をランク付けする構成のため、既出の「応募代行・スクレイピング系は方針不一致で不採用」に該当し不採用
- `Remotivated/job-hunt-skills`（MIT、20★）：proof-asset-creator（実績の証拠化）・claim-check（主張の裏取り）という着眼点はevidence-miner（squerne/open-career-skills、2026-10-25既出）と同系統。新規候補には追加せず参考メモ
- `autopilot-jobhunt`（206★、130社の採用ページを夜間巡回しスコア・Telegram通知）：既出の「応募代行・スクレイピング系」路線のため不採用
- その他（sourikduttanyu/interview-prep、resume-mcp-server、Faizee-Asad/job-seeker-claude-skills）は既出領域との重複または成熟度不明で保留

note・コンテンツ制作
- note.com/qiita.com/claudskills.comがこのクラウド実行環境のネットワーク許可リスト外で本文取得不可（既出の制約と同様）。検索スニペットのみで`shimayuz/note-com-mcp`・`go-555-note-post-mcp`（いずれも非公式note API、下書き作成まででPlaywrightログイン必須、公開は人手）を確認したが、既出の「note自動投稿は規約上要注意」の範囲内のためネタ帳止まり

個人の業務効率
- `freelancer-ops-mcp`（Apache-2.0、0★）：受注〜請求督促・工数集計のワークフロー8種26ツールだが、Stripe/Linear/Gmail等の海外SaaS前提で日本の個人事業主向けではなく既出のGoogle Workspace MCP系と機能重複。ネタ帳止まり
- `alirezarezvani/claude-skills`（410スキル集）：規模が大きく個別品質未確認のため不採用寄り

チームの業務効率／AIコンサル方向
- Anthropic公式「Operationsプラグイン」（`anthropics/knowledge-work-plugins`内、既出11分野の一部と判断）：ベンダー管理・プロセス文書化・変更管理等。新規性は低いがネタ帳止まり（`ai-workflow-redesign`の前段に使える可能性）
- `takusaotome.github.io`のスキルライブラリ（Change Management Consultant等、日本語対応）：ライセンス・更新日未確認のため参考メモ程度

ステータス：新規★候補1件（xungirl/jd-resume-tailor）を`categories.md`に反映。ドラフト作成は見送り（0 stars・公開直後のため）。`invoice-tax-prep`ドラフトへ実装参考1件追記。`スキル活用一覧.xlsx`は今回対象の新規行なし（ドラフト未作成のため）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-21）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-23（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（HEAD detachedや参照キャッシュのズレは発生せず）。作業ツリーに未コミットの変更も無し。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規ドラフト作成：[salary-negotiation]**
- 2026-09-11から「優先度B・未着手」のままだった`salary-negotiation`候補（年収証憑＋市場価値から交渉戦略を作る）について、今回`davila7/claude-code-templates`（MIT、GitHub star 25k〜30k超の大規模・頻繁更新スキル集）内に`salary-negotiation-prep`／`offer-comparison-analyzer`という2スキルを発見。市場相場調査→交渉戦略立案→BATNA（交渉決裂時の代替案）整理→基本給以外の交渉項目設定、複数内定を総報酬ベースで比較するロジックを持つ。`job-hunt-kit`は内定後（交渉・複数内定比較）の工程を持たないため有望と判断し、`skill-scout/drafts/salary-negotiation/SKILL.md`としてドラフト化した（コードそのものの移植ではなく発想の再設計。リポジトリ規模が大きく該当スキルファイル個別の内容は直接確認できていない旨を注記済み）
  - `categories.md`「未導入・検討中」（転職活動）と`スキル活用一覧.xlsx`に新規行として反映済み
  - ステータス：ドラフト作成済み（→ `skill-scout/drafts/salary-negotiation`）。本採用判断はユーザー確認後

**既存ドラフトへの実装参考追記**
- `invoice-tax-prep`ドラフトに2件追記：①`estimate-creator`（作者mashharuki、skillsmp.com/Smithery上で公開、ライセンス未確認）の「原価÷(1−粗利率)」で販売単価を自動算出し原価情報に社外秘フラグを付す発想。②Telegram/LINE経由でレシート写真を送るだけでマネーフォワード等への仕訳登録まで行う運用（複数の個人ブログ実践例、再現可能なOSS実装は未発見のため発想の参考止まり）

**新規候補（ネタ帳に追加。★だが低実績のため発想のみ参考に）**
- note・コンテンツ制作：**note-serial-monetization**（skills.sh、kimny1143/claude-code-template内）：連載noteの無料/有料の線引きと価格設計（稀少性に応じた100〜1,980円の価格帯提案、安価スタート→値上げ運用）をAIに判断させる発想。既存7工程（note-boss以下）は構成・切り口までで「マネタイズ設計」工程を持たないため新規性ありと判断したが、インストール34件・スター4件と採用実績が極小でライセンス未確認のため、コード移植ではなく価格設計ロジックのみを参考にする方針。`categories.md`・`スキル活用一覧.xlsx`に「検討中（要注意）」として反映済み

**ネタ帳（補強メモのみ。categories.md/xlsx反映は見送り）**

転職活動
- その他は既知候補の再ヒットのみ。`varunr89/resume-tailoring-skill`（既出のjd-resume-tailorと発想重複のため不採用）、`agent-data/job-search`・`gooseworks-ai/goose-skills`job-search・`placed-skills`（いずれもスクレイピング・自動応募系または既知パターンの再編で、既存の「応募代行は方針不一致」判断に該当または新規性薄い）

チームの業務効率／AIコンサル方向
- Claude Cowork「Legal」プラグイン（Anthropic公式、claude.com/ja/plugins/legal）：契約条項をGREEN/YELLOW/RED三段階でフラグ判定＋修正案提示、NDA自動振分、ベンダー契約確認という「リスク信号化」の発想。研究プレビュー段階・要弁護士レビュー注記ありで第三者検証なし。`dx-consulting-framework`/`spot-consulting-kit`の診断レポートへの手法転用ネタとして参考メモ（独立スキル化の要否は追って判断、まずは発想のみ記録）
- Anthropic Cowork私設プラグインマーケットプレイス（2026-02-24発表）：企業が自社GitHub等からHR/財務/エンジニアリング部門別プラグインを配布管理できる機能。提案ネタとしては使えるが定量効果の裏付けがないため参考メモ止め
- OpusClip事例（Anthropic公式カスタマーストーリー）：非エンジニアの営業チーム10名がClaude Codeでコールインテリジェンス等を自走構築し、通話レビュー網羅率が5〜10%→100%に改善と報告。「診断・提案」止まりの既存スキルに無い“非エンジニアが自走して内製化する”導入プロセス例として`ai-workflow-redesign`のクライアント提案事例に引用価値あり（公式単独事例・第三者検証なしの点は留意）

個人の業務効率
- 上記2件（estimate-creator、Telegram/LINE経費キャプチャ）以外では新規性のある候補なし。FreelanceOS/Frihet MCP/go-invoice等の海外SaaS系は既出の「日本の個人事業主向けではない」判断の範囲内

ステータス：新規★候補1件（salary-negotiation）をドラフト化。`categories.md`・`スキル活用一覧.xlsx`に反映済み（新規2行：salary-negotiation、note-serial-monetization）。`invoice-tax-prep`ドラフトへ実装参考2件追記。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-22）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-24（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（HEAD detachedや参照キャッシュのズレは発生せず）。作業ツリーに未コミットの変更も無し。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 新規ヒットなし。Career-Ops・Proficiently Claude Skills・ResumeSkills・varunr89/resume-tailoring-skill・MadsLorentzen/ai-job-search・claude-jobs等は既出の重複または既に方針不一致で不採用済みの再ヒットのみ。補足で、人材紹介会社・企業側（採用側）向けの求人票レビュー自動化記事とAnthropic公式`knowledge-work-plugins`内の`job-post-builder`（採用担当者向け）がヒットしたが、いずれも求職者本人向けではなく既出カテゴリ（エージェント業界動向／knowledge-work-plugins）の範囲内のため追加なし

note・コンテンツ制作
- 新規ヒットなし。`io.github.GitHub30/note-mcp-server`（note.com投稿用MCPサーバー）が新たにヒットしたが、既出の`shimayuz/note-com-mcp`・`go-555-note-post-mcp`と同系統（非公式API・ブラウザ自動化）。1件の掲載例でMCP接続URLのクエリパラメータに平文のemail/password認証情報を埋め込む実装が示されており、既存の「note自動投稿は規約・実装上要注意」判断を補強する具体的リスク事例として記録のみ（独立候補としては追加しない）。TacoSkill LAB note-draft・Note Writer & AI Publisher・claudskills.com系も既出の再ヒットのみ

個人の業務効率
- 新規ヒットなし。コミュニティスキルレジストリ（skillselion.com等）・日本語記事（sejuku・fyve.co.jp・claudelab.jp）ともに既出のExecutive Assistant Persona系／`invoice-tax-prep`実装参考群と重複する範囲内で、新たに追加すべき実装参考は見つからず

チームの業務効率
- 新規ヒットなし。Tactiq／Zoom MCP等の会議データ連携コネクタ、Workato「8ヶ月で800超のMCPサーバー作成」事例（2026-11-17既出）、Money Forwardケーススタディ（2026-11-07/21既出）はいずれも再ヒットのみ

ステータス：新規★候補なし。既出テーマの重複・補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加は見送り。ドラフト作成もなし（既存6ドラフト：company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiationはいずれも前回から変更なし、本採用はユーザー確認待ち）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-23）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-25（いつものルーティーン）

このクラウド実行環境のローカル`main`はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[Claude for Small Business]**（Anthropic公式発表2026-05-13、https://www.anthropic.com/news/claude-for-small-business ）：中小企業オーナー自身が使う想定で、QuickBooks/Google Workspace/HubSpot/DocuSign等に直結したキャッシュフロー予測・請求督促文作成（レビュー後送信）・契約書リスク条項の平易な要約・リード優先度付け等の業務リストを提供する公式パッケージ。スキルとして移植する対象ではなく、`dx-consulting-framework`/`spot-consulting-kit`の診断レポート項目設計のベンチマーク（Anthropic自身が「中小企業がAIで何をすべきか」を定義した一次情報）として有望と判断
- **[SE Ranking×Planable「Claude SEO/Content Skills」]**（https://github.com/seranking/seo-skills 、MIT）：SEO企業SE Ranking社とPlanable社が公式公開する32種のスキル群。SEO記事ブリーフ作成（キーワード・SERP分析・競合分解・内部リンク計画・AI検索(AI Overview/LLM citation)向け切り口）という、既存7工程（note-boss：リサーチ→企画→執筆→編集→集客）に無い「SEO設計・ブリーフ化」「AI検索最適化(GEO)」工程を持つ。note自体のSEO効果は限定的だが、`note-research`/`note-planner`の拡張工程の参考として有望。いずれも即ドラフト化はせず、カテゴリ・xlsxへの★反映のみ（前者はスキル移植対象ではなく参考資料、後者は既存チーム構成への追記候補のため独立スキル化はまだ不要と判断）

**既存ドラフトへの実装参考追記**
- `invoice-tax-prep`ドラフトに2件追記：①`nta-invoice-mcp`（国税庁の適格請求書発行事業者公表システムWeb-APIで取引先のT番号をリアルタイム検証するMCP。出典はQiita個人記事のみで未検証）。②`tera911/mf-invoice-mcp`（MIT、マネーフォワード クラウド請求書API v3特化の個人実装MCP。見積→請求書変換・PDF生成・インボイス制度対応の実装上の落とし穴が具体的に明記されており参考価値が高い）

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- `mohitagw15856/pm-resignation-plugins`内の**counteroffer-decoder**（claudepluginhub.com掲載）：退職表明後の現職からの引き止めオファーの是非判断を支援する、転職活動の「後工程（退職プロセス）」に特化したスキル。既存候補は内定後の交渉（`salary-negotiation`）までが中心で退職プロセス自体は扱っていないため着眼点は新しいが、GitHub本体に辿れずライセンス・実績とも未確認のためネタ帳止まり
- `Zenine/resume-intelligence-hub`（MIT、star 0・コミット16件）：個人の成果・チームの成果・会社指標を明確に区別して帰属管理し、提出前に主要な主張を公開情報と照合する「提出前ファクトチェック」ステップを持つ。既出のevidence-miner(squerne)と similar だが、帰属区別の明確さが参考になる。実装・実績ともに薄くネタ帳止まり

個人の業務効率
- **Financial & Invoice Manager skill**（mcpmarket.com掲載）：請求書ファイル登録＋Googleカレンダー連携での請求可能時間同期＋リアルタイム時間単価計算＋納税スケジュール自動作成という「請求書×カレンダー×税務」複合型。税額計算の正確性・原典GitHub未確認のためネタ帳止まり
- 弥生会計Next 公式MCP（2026年12月以降リリース予定、https://www.yayoi-kk.co.jp/kaikei/kaikei-next/function/mcp/ ）：freee・マネーフォワードに続く国内大手会計ソフト3社目の公式MCP。未リリースのため12月の正式案内後に再調査
- 海外事例「I Hate Invoicing」等の「draft→approve→send」承認ゲート付き請求送信フローは、日本向け実装ではないが設計パターンとして参考メモ

チームの業務効率／AIコンサル方向
- Cowork私設マーケットプレイス＋部門別プラグインテンプレート（2026-02-24発表の発展版、claude.com/blog/cowork-plugins-across-enterprise）：管理者が部門別（財務・HR・エンジニアリング）にプラグインを自動配布できる「private marketplace」機能とPlugin Create（自作ウィザード）が新規。HRプラグイン（オファーレター作成・オンボーディング計画・人事評価・報酬分析）は既知候補に無い具体業務領域だが、独立候補にはせず「自社専用プラグイン集」提案ネタとしてメモ

note・コンテンツ制作
- 音声入力(口述)→記事化ワークフロー（verging.ai Speech-to-Text、claudskills.com「voice-article」等）：STT→整形→Markdown記事生成という、note-bossに無い「音声メモからの入力」工程。個人公開レベルでライセンス・品質未確認のためネタ帳止まり
- Zenn記事「three-repo-blog-skill-design」（ネットワーク制限で本文未確認）：リサーチ→執筆→静的チェック→下書き投稿→投稿後検証という5段階を手順書/コマンド/スクリプトの3層で実装した個人事例。「投稿前の静的チェック」「投稿後の効果検証」はnote-bossに無い工程だが詳細未確認のためメモ程度
- note自動投稿の規約リスクを覆す新情報は無し（new-village/note-mcp-community、TaisukeAndo/note-mcp等も既出の「非公式API・認証情報リスク」カテゴリの範囲内）

ステータス：新規★候補2件を`categories.md`・`スキル活用一覧.xlsx`に反映（ドラフト化は見送り）。`invoice-tax-prep`ドラフトへ実装参考2件追記。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-24）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-26（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態で`origin/main`より1コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査。

**新規★候補**：なし（4カテゴリすべて）

**ネタ帳（今回の調査分）**

チームの業務効率／AIコンサル方向
- **Claude for Manufacturing**（Anthropic公式、2026-11-12発表、[claude.com/blog/claude-for-manufacturing](https://claude.com/blog/claude-for-manufacturing)）：製造業向けの17スキル＋4コネクタ（Autodesk Fusion／Infor／Microsoft 365／Oracle NetSuite）構成プラグイン。見積作成・検査不合格の原因調査・設備故障の診断などプラント運用周辺の情報作業を支援し、常にユーザーレビューで終わる設計（設備操作そのものは行わない）。既出の`anthropics/financial-services`（2026-10-28、Wall Street向けで対象レイヤーがズレると判断）と同様、本プロジェクトが想定するSME向けDXコンサル（`dx-consulting-framework`/`spot-consulting-kit`）とは対象業種が特化しすぎているため★候補にはせず。クライアントに製造業が含まれる場合の将来ネタとして記録のみ
- Claude.ai側の管理画面変更として、サイドバーの「Customize」が「Plugins」に改称され、Skills・Connectors・Pluginsの3タブが1つの「Plugins」ページに統合される変更が進行中（Free/Pro/Max/Teamは10/29〜、Enterpriseは11/30〜）。組織でSkillsを無効化しているとClaude Desktop／Cowork／Code tabでプラグインがブロックされる注意点もあるが、本プロジェクトは個人運用でSkillsを無効化していないため実害なし。スキル内容自体の変更ではなくUI/ガバナンス面の変更のため、`categories.md`への反映は見送り（参考メモのみ）

転職活動／note・コンテンツ制作／個人の業務効率
- 既出のCareer-Ops（`job-posting-fit-score`としてドラフト化済み）・ResumeSkills・proficiently-claude-skills・varunr89/resume-tailoring-skill等の再ヒットのみで新情報なし
- note・コンテンツ制作は既出のzenn.dev（note/Qiita/Zenn3媒体への自動下書き投稿パイプライン、Playwright使用）・library.libecity.com（文体パターン抽出・skill-creator活用体験記）・TacoSkill LAB/claudskills.comのnote-draft系スキルの再ヒットが中心で、いずれも既出テーマ（文体学習・自動投稿の規約要注意）の範囲内
- 個人の業務効率は新規ヒットなし。Anthropic公式の新スキル・プラグインリリースも、上記Claude for Manufacturing以外は2026年11月時点で確認できず

ステータス：新規★候補なし。Claude for Manufacturingは対象業種のズレを理由に参考メモのみとし`categories.md`・`スキル活用一覧.xlsx`への反映は見送り。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-25）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-11-27（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態で`origin/main`より1コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[Claude Meetings／Claude Whiteboards／Claude Sheets]**（Anthropic公式、2026-11-10/12発表、Team/Enterprise向けベータ）：Claudeがビデオ会議（Google Meet等）に参加者として参加し、会話中にリアルタイムでメモ・要約・ホワイトボード（タイムライン・担当者・期限付き）を作成する機能。既出の`pm-ai-kit`議事録整理（事後処理）や「議事録→Issue自動起票」系の既出事例が目指していた方向性を、Anthropic自身が製品として先取りした動き。スキル移植対象ではなく`pm-ai-kit`/`dx-consulting-framework`の提案ネタのベンチマークとして有望と判断し、`categories.md`「未導入・検討中」とスキル活用一覧.xlsxに反映済み

**既存ドラフトへの実装参考追記**
- `invoice-tax-prep`ドラフトに、弥生会計Next 公式MCPについて「2026年12月に提供予定」という具体的な時期が弥生公式サイトに明記されたことを追記。freee公式MCP・マネーフォワード公式MCPに続く国内大手3社目の公式MCPとなる見込みで、12月の正式リリース後に改めて確認する

**ネタ帳（今回の調査分・補足のみ）**

転職活動
- 新規ヒットなし。Career-Ops関連記事で「11週間で631件評価・354件カスタマイズ履歴書生成」という新しい具体数字が出てきたが既存判断（成長中リポジトリの数値揺れ）を変えるものではない。`resumasher`（earino.github.io、履歴書1件を求人票と照合するだけの軽量スキル）を新規確認したが、既存`job-posting-fit-score`ドラフトより機能が単純なため独立候補としては追加せず

note・コンテンツ制作
- 新規性のある独立候補なし。Ahrefs社のコンテンツエンジニアリング事例（23個のカスタムスキルを連結し記事ドラフトを6〜12分で生成）、Anthropic社内マーケティングチームの広告制作時間短縮事例（30分→30秒）を確認したが、いずれも既出の`SE Ranking×Planable SEO/Content Skills`や英語圏ブログ・広告制作向けで対象がnote記事制作とはズレるため参考メモ止め

個人の業務効率
- 弥生会計Next公式MCPの「2026年12月提供予定」確定情報のみ（上記のとおり`invoice-tax-prep`に反映）。その他Executive Assistant系の新規ヒットは既出系と機能重複

チームの業務効率／AIコンサル方向
- 上記Claude Meetings/Whiteboards/Sheets以外では新規性なし。Claude for Manufacturing関連の新情報もなし（既出の通り対象業種特化のため不採用判断は変わらず）

ステータス：新規★候補1件（Claude Meetings/Whiteboards/Sheets）を`categories.md`・`スキル活用一覧.xlsx`に反映（ベンチマーク参考、ドラフト化は見送り）。`invoice-tax-prep`ドラフトへ実装参考1件追記。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-26）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ちのまま変更なし。

## 2026-11-28（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態で`origin/main`より1コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**各カテゴリの調査結果概要**
- 転職活動：新規ヒットなし。既出候補（Career-Ops／job-posting-fit-score、proficiently-claude-skills、ResumeSkills、varunr89/resume-tailoring-skill、MadsLorentzen/ai-job-search等）の再ヒットのみ。唯一の細部情報として、Anthropic公式`knowledge-work-plugins`内の`interview-prep`スキルが**採用担当者(hiring manager)向け**（候補者評価用の構造化面接プラン作成）であることを確認したが、求職者本人向けではなく既出の「エージェント/採用側動向」カテゴリに該当するため不採用
- note・コンテンツ制作：新規ヒットなし。`AgriciDaniel/claude-blog`（MIT、GitHub、Skillselion経由で約1.8k install、SEO監査・スキーマ・トピッククラスタ・AI引用最適化の30サブスキル構成）を確認したが、既出の`SE Ranking×Planable「Claude SEO/Content Skills」`（2026-11-25記録済み）と発想が重複するためネタ帳止まり。note.comのAI学習データ提供オプトイン制度（2025-08-01〜、記事単位選択）も既存情報の再確認のみで、自動投稿の規約リスク判断（「要注意」）を変える新情報はなし
- 個人の業務効率：新規ヒットなし。弥生会計Next公式MCP（2026年12月提供予定）を再確認したが、既に`invoice-tax-prep`ドラフトへ反映済みの内容と一致し追記不要と判断。Executive Assistant/個人タスク管理系も既出系との機能重複のみ
- チームの業務効率／AIコンサル方向：新規ヒットなし。Anthropic公式プラグイン関連の検索では2026年1-2月のCowork plugins発表（既出）の再ヒットのみで、12月予告の新発表は確認できず。中小企業DX診断の検索は経産省等の行政資料が中心でClaude Code固有の型は見当たらず

ステータス：新規★候補なし。既出テーマの重複・補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加・既存ドラフトへの追記はいずれも見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-27）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ちのまま変更なし。

## 2026-11-29（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態で`origin/main`より1コミット遅れていた（原因は前回までと同様、クローン時の参照キャッシュの古さ）。作業ツリーに未コミットの変更は無かったため`git checkout -B main origin/main`で整合済み（fast-forwardのみ、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[セッションログ由来の工数/稼働時間自動記録]**（個人の業務効率）：`Suto-Michimasa/cc-session-tools`（MIT、`~/.claude/projects/`のタイムスタンプから案件別作業時間を自動推定しtimesheet/daily-report化。アイドル30分で作業ブロック分割、15分単位丸め）、`k-kuwan0/daily-reflection`（ライセンス未確認、Googleカレンダー・Slack・Git log・セッションログから日報と工数管理CSVを生成）。既存の請求書・確定申告系スキルは金額・取引先の「入力」側が中心だが、時間課金（スポット相談の時間単価、受託作業の工数）の根拠記録を自動化する点で新規性あり。`invoice-tax-prep`ドラフトに実装参考として追記済み
- **[Skills over MCP／Tasks／Elicitation GA]**（チームの業務効率、Anthropic公式2026-11-24発表）：MCPサーバーがツールと一緒にスキルも配布できる仕組み（パブリックベータ）、長時間処理のバックグラウンド実行（Tasks）、課金・削除等の承認をユーザーに求める仕組み（Elicitation）が一般提供開始。`mcp-builder`スキルが前提とする設計パターンの更新であり、クライアントへのMCP説明資料・DX提案ネタのベンチマークとして有望

**ネタ帳（今回の調査分）**

転職活動
- jerbs（pjunod、skills.cat掲載）：Gmail/LinkedIn DMのリクルーターメッセージを希望条件で自動スクリーニングし追うべきものに返信ドラフトを作る「スカウト対応」ワークフロー。`job-hunt-kit`の返信文面は手動トリガー型だが受信トレイ監視→自動スクリーニング→返信ドラフト→ログ化を一括処理する点が新しい。ただしGitHub本体・スター数・ライセンスをskills.cat経由では確認できず実在性未確認のため、★は付けず次回以降の実在確認待ちとする
- reference-check-prepper（findskill.ai）：内定後〜入社前の「リファレンスチェック対策」（推薦人への事前コーチング等）という既存kitに無い空白領域だが、OSSではなくPRO課金のプロンプト販売サイトでライセンス不明のため直接導入は不可。着眼点のみ参考メモ
- rwtibbs/open-to-work（★5、更新1ヶ月前）：オンボーディング一回で履歴書・ファクトパック・文体を構築する自己完結型パイプラインだが、`job-hunt-kit`/`research-kit`と機能重複が大きく新規性は限定的

note・コンテンツ制作
- 公開前ファクトチェック/リーガルチェック：`daymade/claude-code-skills`のfact-checker（MIT・約1300★、記事の主張・数字を検証）、Legal/Libel Risk Checker（claudskills.com、ライセンス未確認、名誉毀損・プライバシーリスクを赤旗チェックリスト化）。既存7工程に無い「公開前の正確性・法的リスク確認」工程として★反映済み
- `jamditis/claude-skills-journalism`（MIT）：source-verification（SIFT法・ディープフェイク検出）、ai-writing-detox（AI特有表現検出、既存note-editorより厳格）等のジャーナリズム向けスキル集。note-editor機能強化の参考だが単独導入は過剰気味のため参考メモ止め
- `kkoppenhaver/cc-skills`：kit-broadcast（記事のメルマガ化・ConvertKit配信）、social-content（LinkedIn/Instagram/TikTok等マルチSNS予約投稿）、featured-image（HTML→ヘッドレスChromiumでPNG自動生成、`note-thumbnail`の手動Artifact作業の自動化候補）、youtube-producer（記事ネタの動画企画転換）。`note-promoter`の多チャネル化・`note-thumbnail`自動化の着眼点として参考価値あり

個人の業務効率
- CRM Maintenance Jp（claudskills.com、ライセンス未確認）：顧客台帳の月次・四半期メンテナンス（kintone・スプレッドシート・freee運用）を棚卸チェックリスト化。日本市場特化のCRM系スキルは今回初めて発見。想定ユーザーは法人営業向けで個人事業主への読み替えが必要なため参考メモ止め
- FreelanceOS MCP（海外製、有料/APIキー必須）：既出のfreelancer-ops-mcpと同じ理由（海外SaaS前提・有料）で見送り
- 弥生会計Next公式MCPは「12月提供予定」のステータス変更なし。11/10に経営分析AI強化のプレス説明会実施、公式機能ページに利用例の追加掲載を確認（補足情報のみ）

チームの業務効率／AIコンサル方向
- 提案書・RFP対応スキル（`mohitagw15856/pm-claude-skills`のconsulting-proposal、`OneWave-AI/claude-skills`のclient-proposal-generator、`alirezarezvani/claude-skills`のrfp-responder）：`pm-ai-kit`6機能に「提案書・RFP対応」工程が無く、AIコンサル受注活動に直結する新工程。star数・ライセンス・メンテ状況は未検証のため「検討中（要検証）」としてcategories.md・xlsxに反映
- 要件発掘・ヒアリング技法スキル（`aiskillstore/marketplace`のrequirements-elicitation、`melodic-software/claude-code-plugins`のelicitation-methodology＋interview-conducting）：`pm-ai-kit`の要件整理は既存情報整理が中心だが、能動的な質問設計そのものを扱う点が新しい。`dx-consulting-framework`のヒアリングフェーズ強化候補としてcategories.mdに反映
- Zero Data Retention（Enterprise Frontier Safeguards、2026-11-23発表）：企業向けデータ非保持設定。本文URLが404で詳細未確認のため次回以降再調査。DX提案時のガバナンス訴求材料になり得るためメモのみ
- 「Introducing Claude Ship」：claude.comブログ一覧でタイトルのみ確認できたが実体の裏取りができず、既出のCode Review機能（2026年3月発表）との混同の可能性もあるため要再調査・未確定扱い

ステータス：新規★候補2件（セッションログ由来の工数記録、Skills over MCP/Tasks/Elicitation GA）＋検討中（要検証）1件（提案書・RFP対応）＋発想参考1件（公開前ファクトチェック/リーガルチェック）＋参考メモ1件（要件発掘・ヒアリング技法）を`categories.md`・`スキル活用一覧.xlsx`（4行追加）に反映。`invoice-tax-prep`ドラフトへ実装参考1件追記。新規ドラフト作成は見送り（いずれも既存ドラフトへの追記または将来検討候補の段階）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-28）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ちのまま変更なし。

## 2026-11-30（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.mdに反映。ドラフト化は見送り）**
- **[note公式「AI参照」収益還元プログラム]**（[Impress Watch](https://www.watch.impress.co.jp/docs/news/2157450.html)、2026-11-18発表）：AIが回答生成時に記事を「参照」した実績に応じて対価を分配する新スキーム（2025-08開始の既出「AI学習データ提供制度」とは別物で、学習拒否クリエイターも対象）。スキル化対象ではないが、副業のnote収益戦略を考える記事ネタとして`note-research`のリサーチ素材に有望と判断し反映
- **[Artifactsのデスクトップ/Windowsアプリ化]**（Anthropic公式、[2026-11-24発表](https://claude.com/resources/articles/install-as-app)、Team/Enterpriseベータ）：コード不要でArtifactをインストール型アプリに変換できる機能。既出のClaude Sheets/Whiteboardsよりさらに一歩進み、「SMEにノーコードで簡易業務アプリを作って渡す」という提案デモの実演手段になりうるため有望と判断し反映
- **[Claude Ship]**（Anthropic公式、[2026-11-23発表](https://claude.com/resources/articles/introducing-claude-ship)）：前回（2026-11-29）「タイトルのみ確認・既出Code Reviewとの混同可能性あり・要再調査」としていた件を今回解消。既存Code Review（GA）にPR Steward（CI失敗・コンフリクト対応の自動修正push）とClaude Approvals（定型変更の自動承認ポリシー）を追加した別機能と確認。開発チーム限定のため非技術SME向け直接提案には使いにくく参考メモ止め
- **[Claude Projects ベータ]**（Anthropic公式、[2026-11-30発表](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)、本日発表）：コーディネーターチャットが作業を並行スレッドに分割する仕組み。診断レポート＋提案書＋実装計画など複数文書に分かれるコンサル提案の並行生成に使える可能性があり参考メモとして反映

**既存候補の補強・解消のみ（categories.md反映は見送り）**

転職活動
- Career-Ops：star数の出典間ばらつきが今回さらに拡大（40.1k→68k→79kという時系列）し、調査エージェントから「ニッチな転職ツールとしては不自然な急増で、マーケットプレイスSEOサイト由来の数値は誇張の疑いが強い」という指摘が出た。既に2026-11-06にGitHub本体を直接確認済み（MIT・実在確認済み）のため`job-posting-fit-score`ドラフト化の判断自体は変更しないが、今後本体コードの追加取り込みを検討する際は数値を一切参考にせず、都度直接確認する方針を徹底する
- jerbs（スカウト対応、実在性未確認扱いだった件）：skills.cat上のリスティング（pjunod/jerbs）を確認し「ほぼ確認」段階に前進したが、GitHub本体・ライセンスには到達できず完全確認には未達のため★化は見送り継続
- career-helper/job-scout（Zal4DW）：「自動検索で見つからない求人がある」と限界を明示する設計が目新しいが、star数が出典間で不一致・信頼性未検証のため参考メモ止め

個人の業務効率
- 弥生会計Next公式MCPは「2026年12月提供予定」のまま変化なし。freee/マネーフォワード公式MCPも直近の新発表は確認できず
- 海外発フリーランス向けスキル集（`Bleasure34/client-ready-free`の「要件定義の構造化」「納品前QA判定」、dev.to有料パックの契約書redlineレビュー）：型自体は`invoice-tax-prep`に無い新しい着眼点だが、英語圏Web開発フリーランス向けで日本の個人事業主への転用には翻案が必要なため参考メモ止め

ステータス：新規4件（note AI参照収益還元、Artifacts デスクトップアプリ化、Claude Ship、Claude Projects ベータ）を`categories.md`「未導入・検討中」に反映。ドラフト作成なし（いずれもスキル移植対象ではなく記事ネタ／ベンチマーク参考のため）。`スキル活用一覧.xlsx`は今回対象の新規行なし（独立スキル候補ではないため）。既存6ドラフトはいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-29）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ちのまま変更なし。

## 2026-12-01（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- SkillMatch MCP（[socket.dev](https://socket.dev/pypi/package/skillmatch-mcp)掲載）：GitHubポートフォリオ・履歴書・求人検索条件へのアクセスを与え、応募状況（applied/screening/interview/offer/rejected/ghosted）を追跡するジョブトラッキングCRM的MCP。既存`job-hunt-kit`の応募企業一覧更新と近いが、MCP経由でGitHubを直接読む点は新しい。ライセンス・実績・第三者レビューとも未確認で参考メモ止め
- job-description-analyzer（claudeskills.info掲載）：既存`job-posting-fit-score`ドラフトとほぼ同趣旨で重複のため追加なし

note・コンテンツ制作
- note公式「AIアシスタント」機能（誤字脱字検出＋ワンクリック炎上リスクチェック、noteプロ向け）：スキル移植対象ではないが`note-editor`の炎上/リスクチェック工程のベンチマークとして参考メモ
- note公式の多言語自動翻訳トライアル（Google生成AI使用、英語から開始）：note戦略記事のネタ程度のメモ

個人の業務効率
- Spendlog（[makz81/spendlog](https://github.com/makz81/spendlog)、MIT）：ローカルSQLite保存・OSSの経費管理MCPサーバー（請求書・予算・税務エクスポート対応、42ツール）。既出の海外SaaS系（FreelanceOS等）は有料/APIキー必須で見送り済みだが、本件はOSS・ローカル完結という点で例外になりうる。日本の税務（インボイス制度・確定申告区分）への対応は未確認のため、即導入ではなく`invoice-tax-prep`ドラフトの実装参考候補としてメモ

チームの業務効率／AIコンサル方向
- 新規ヒットなし。Anthropic社内活用事例の紹介記事等、既出の解説記事群の範囲内

ステータス：新規★候補なし。Spendlogのみ`invoice-tax-prep`ドラフトへの実装参考として次回以降の検討対象にメモ（本backlogへの記録のみ、ドラフト本体への追記は次回以降の判断とする）。`categories.md`・`スキル活用一覧.xlsx`への新規行追加は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-11-30）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ちのまま変更なし。

## 2026-12-02（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（HEAD detachedや参照キャッシュのズレは発生せず）。作業ツリーに未コミットの変更も無し。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補**：なし（4カテゴリすべて）

**各カテゴリの調査結果概要**
- 転職活動：新規ヒットなし。既出候補の再ヒットのみ。`claude-jobs`（jshchnz、GitHub 69★、ハイテク企業の求人検索特化）を新規確認したが、求人検索自体の自動化はスクレイピング・求人検索代行系に該当し既存の不採用方針（規約・個人情報観点）の範囲内と判断。補足：Career-Ops本体について、第三者セキュリティスキャン（skills.sh系）で「HIGH security risk」評価があるとの指摘を別ソースからも確認したが、`job-posting-fit-score`ドラフトには既に2026-11-20付で同趣旨の注記済みのため追記なし
- note・コンテンツ制作：新規ヒットなし。content-writing系汎用スキル（`guia-matthieu/clawfu-skills`等）や`anyoneanderson/note-md-publisher`を確認したが、いずれも既出カテゴリ（汎用執筆スキルとの重複／note自動投稿は規約上要注意）の範囲内。note.com本文への直接アクセスは今回も不可で検索スニペットのみでの判断
- 個人の業務効率：新規ヒットなし。弥生会計Next公式MCPは「2026年12月提供予定」のまま進捗なし（正式リリース日未発表）。有料のfreelance adminスキルパック（dev.to、$27、OSSではない）を確認したがライセンス不明の参考メモ止め
- チームの業務効率／AIコンサル方向：新規ヒットなし。12月に入ってからのAnthropic公式新発表は未確認で、既出のClaude Whiteboards/Sheets・Claude for Manufacturing等が最新のまま。Classmethodの公式カスタマーストーリー（「開発時間90%削減」）を新規確認したが、企業自身の公表値で第三者検証なしのため既出の「数値は鵜呑み厳禁」判断の範囲内、参考メモ止め

ステータス：新規★候補なし。既出テーマの重複・補強メモのみのため`categories.md`「未導入・検討中」への追記・`スキル活用一覧.xlsx`への新規行追加はいずれも見送り。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-01）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-03（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[shinkoku]**（個人の業務効率、[kazukinagata/shinkoku](https://claudemarketplaces.com/plugins/kazukinagata-shinkoku/shinkoku)、ほか[claudeskills.info](https://claudeskills.info/ja/plugins/kazukinagata/shinkoku/shinkoku/)・[explainx.ai](https://explainx.ai/skills/kazukinagata/shinkoku/e-tax)）：日本の確定申告自動化Claude Codeプラグイン。帳簿管理→税額計算→e-Tax（国税庁 確定申告書等作成コーナー）への入力代行までを一気通貫で行う点が新規性。e-Tax入力はClaude in Chrome/Antigravity Browser Sub-Agent/Playwright CLIを環境に応じ自動選択するブラウザ操作で実現し、マイナンバーカードQR認証の中断・再開や送信前チェックも備える。Star数330〜372（サイトにより差）、最終更新2026年3月21日頃。ライセンスは一部サイトでMIT表記だが本体リポジトリでは未確認。既存`invoice-tax-prep`ドラフトは請求書・経費準備（税務代理行為には踏み込まない前提）が中心であり、本件は提出まで自動化する点で別物・新規性ありと判断したが、ライセンス未確認のためPublic repoルールに従いドラフト化・コード取り込みは行わず、出典のみbacklogに記録してユーザー判断を仰ぐ（自分自身の確定申告を自動化する用途であり、他者への税務代理行為には該当しない点は確認済み）
- **[株式会社コミクス「Claude Code導入支援プラン」]**（チームの業務効率／AIコンサル方向、PR Times/Impress webtan発）：IT専任者不在の中小企業向けに、導入当日に動くものを作るセットアップ代行・セキュリティ設定支援・自社実践156スキルの定着支援までを一気通貫で提供する国内の副業・小規模コンサル事例。スキル移植対象ではないが`spot-consulting-kit`の商品設計・提供範囲の直接的な参考モデルとして有望と判断し反映

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- `reggiechan74/jobops`（JobOps）：求人評価・候補者スコアリングに加え、非競争条項(non-compete)分析・失業保険申請準備・職場トラブル調査文書作成まで扱うプラグイン集。既存候補が「応募〜面接〜交渉」中心なのに対し「退職後・労務トラブル対応」という新しい切り口だが、ライセンス・実在性とも未確認のためネタ帳止まり
- engineer-drill（Qiita記事、作者kuma_3838、GitHub未特定）：「出題→自己回答→採点→模範解答」を繰り返すドリル型の技術面接練習スキル。既存のコーチング型と違う反復ドリル型という方向性だが、個人記事止まりで入手性未確認

note・コンテンツ制作
- note pro「AI執筆サポート」＋新機能「レビュープラス」（note公式、2026-07-14追加、月額8万円note pro内の有償機能）：インタビュー音声・動画から「文字起こし／Q&A／構成／原稿」4点セットを自動生成し、自社の既存note記事から文体・トンマナを学習して寄せて生成、炎上リスク表現も検知する。既出の「過去記事の文体パターン抽出事例」をnote運営自身が商用プロダクト化した実例で、note公式がどこまでAI執筆支援を許容しているかのベンチマークとして参考価値が高い。スキル移植対象ではなく参考メモ
- 複数プラットフォーム同時投稿パイプライン（Zenn「three-repo-blog-skill-design」aiandao氏、「0005-adr-claude-code-blog-pipeline」tyabu12氏）：note・Qiita・Zenn3媒体への投稿を1テーマ入力から生成する設計。「.git存在チェック」「未コミット変更時は上書き禁止」等のガード5項目が実務的な安全策として参考。note自動投稿自体のリスク評価（要注意）は変更なし

個人の業務効率
- Frihet MCP（Frihet-io/frihet-mcp）：請求書・経費・顧客管理＋税金自動化のMCP＋スキルだが、スペインの税制（IVA/IGIC/IPSI）特化で日本向けではない。参考実装としてのみメモ
- dev.to「7 Claude Code Skills that kill freelance admin work」（$27有料パック）：invoice/proposal/contract redlines/setrate等7スキル。日本の確定申告文脈には直結しないが提案書・単価設計のアイデアとして参考
- 弥生会計Next公式MCPは「2026年12月提供予定」のまま変化なし

チームの業務効率／AIコンサル方向
- Skills over MCPの派生情報（2026-11-24）：ShopifyのEC構築・HubSpotのオンボーディング向け業種特化スキルが先行搭載、Carta（エクイティ発行）も追随予定
- Cowork企業向けプラグイン（2026-02-24発表）：既出の金融分析・投資銀行・PE・資産運用・法務・製造業に加え、HR・エンジニアリング・デザインという新ジャンルを確認

ステータス：新規★候補2件（shinkoku、株式会社コミクスClaude Code導入支援プラン）を`categories.md`に反映。shinkokuはライセンス未確認のためドラフト化見送り（backlogメモのみ、ユーザー判断待ち）。`スキル活用一覧.xlsx`にも2行追加。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-02）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-04（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（HEAD detachedや参照キャッシュのズレは発生せず）。作業ツリーに未コミットの変更も無し。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.mdに反映。ドラフト化は見送り）**
- **[HERP Career MCP]**（転職活動）：日本の転職サービスHERPが公式提供するMCP。会話内で語ったキャリア意向・価値観がプロフィールに自動追記されマッチング精度が上がる仕組み。日本発の転職サービス公式連携という点で既存候補と重複なし
- **[Anthropic公式「draft-content」スキル]**（note・コンテンツ制作、`anthropics/knowledge-work-plugins`内）：ブログ/SNS/メルマガ/プレスリリース等をチャネル別フォーマット＋SEO提案付きで一括ドラフト生成。`note-promoter`の多チャネル展開検討のベンチマークとして有望
- **[AgriciDaniel/claude-blog]**（note・コンテンツ制作、MIT、オーケストレーター1＋サブスキル31）：品質/SEO/E-E-A-T/GEOスコアリング・サイト健全性監査・編集カレンダー・TTS音声ナレーションを持つ。`note-editor`の採点・監査機能、`note-boss`の編集カレンダー機能として参考価値あり（ただしBRAND.md/VOICE.md等の外部テキスト読み込み設計に要注意の指摘あり）
- **[Agent Skillsの組織向け配布・パートナー製スキルディレクトリ]**（チームの業務効率、Anthropic公式2025-12-9/12-18発表）：クライアント企業へのスキル導入設計・ガバナンス設計支援という`dx-consulting-framework`の新しい提案ネタ
- **[Atlassian Rovo MCP GA]**（チームの業務効率、Atlassian公式）：Jira/Confluence/Bitbucket向け公式MCP・スキル。`pm-ai-kit`の提案ネタとして追加
- **[経営コンサルティング・フレームワーク系スキル4件]**（チームの業務効率）：`DogInfantry/claude-skill-management-consultant-b1`・`sruthir28/enterprise-ai-skills`・`gcamilo/management-consulting`・`anotb/management-consulting-plugin`（いずれもMIT/Apache-2.0・GitHub本体確認済み）。4件が別々にMBB型経営戦略フレームワークを公開している点で需要の裏付けがあり、`dx-consulting-framework`への機能追加（戦略フレームワーク層の追加）候補として次回以降詳細検討する

**既存ドラフトの更新**
- `invoice-tax-prep`ドラフトに実装参考3件を追記：①`freee/freee-mcp`（freee社自身の公式MCP、Apache-2.0・528 stars。既出のコミュニティ版はライセンス表記不一致で要再確認だったが、公式版はその不確実性が無い）、②`freee-mcp-solo`（個人事業主向けの軽量版、MIT、GitHub本体は未特定のため要確認）、③`kazukinagata/shinkoku`のライセンス状況更新——これまで「ライセンス未確認」としていたが、今回README本体でMITと確認できブロッカーは解消した。ただし「確定申告書の提出まで自動化するか」はライセンスの話ではなくユーザー自身の方針判断（自分の申告であっても提出という後戻りしにくい行為をAIにどこまで委ねるか）のため、ドラフト化・本採用は引き続きユーザー確認待ちとする

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- amanattar/resume-tailoring-skill（MIT・★135、既出jd-resume-tailorと発想重複）、earino/resumasher（既出・軽量版）、proficientlyjobs/proficiently-claude-skills（MIT・★484、応募フォーム自動入力は既存の「応募代行は方針不一致」判断の範囲内で不採用継続）、Indeed公式MCP(ベータ、このクラウド環境のネットワーク制限で本文未確認、要フォロー)

個人の業務効率
- マネーフォワード クラウド会計 公式MCPのページ（DNSブロックで本文未取得、既出のtera911/mf-invoice-mcp・公式MCP記録と重複の可能性、要再確認）、kakutei-shinkoku（claudskills.com、ライセンス不明の軽量版、API連携なし・マイナンバー非取扱いを明示）、Anthropic公式「Personal Finance in Claude」（2026-11-05発表、個人の資産・口座連携機能。業務効率化カテゴリとは毛色が異なるため参考メモのみ）

チームの業務効率／AIコンサル方向
- Lancers「miyabidec」（税理士・建設業特化の国内副業コンサル事例、「累計支援100社」は自己申告で要検証）をcategories.mdに参考メモとして反映

ステータス：新規★候補6件を`categories.md`に反映（ドラフト化は見送り、いずれも既存スキル拡張のベンチマーク・実装参考段階）。`invoice-tax-prep`ドラフトへ実装参考3件追記（うち1件はshinkokuのライセンスブロッカー解消）。`スキル活用一覧.xlsx`は個別の新規独立候補が無いため今回は見送り（既存行の更新は行わず）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ちのまま変更なし。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-03）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-05（いつものルーティーン）

このクラウド実行環境のローカル`main`は`origin/main`と完全に一致していた（HEAD detachedだったが遅れなし。`git checkout -B main origin/main`でブランチ参照のみ整合、追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**★有望な新規候補（categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[Otame4 Work Skills]**（転職活動、[ficilcom/otame4-work-skills](https://github.com/ficilcom/otame4-work-skills)）：フィシルコム株式会社が公式公開した日本の就活・転職・採用支援Agent Skills集（19種）。GitHub本体を直接clone・確認済み（MITライセンス・最終更新2026-09-23・CONTRIBUTING.md/tests同梱の継続メンテ体制あり）。自己分析・ES添削・企業研究・面接対策・内定比較交渉・退職入社準備に加え、「おためし転職」(トライアル就労)の求職者側/企業側双方の支援、副業規定確認までを扱う。既出候補（Career-Ops、HERP Career MCP等）と異なり、「事実・未確認事項・判断基準を分離し、合否や適性は予測・判定しない」という出力規律が全スキル共通で貫かれている点が`job-hunt-kit`に無い新規性。具体的な拡張候補として：①`job-posting-analysis`（求人票の提示年収から固定残業代を分離しみなし残業込み時給に換算）、②`scout-message-triage`（スカウトを文面の熱意ではなく開示事実で仕分け）、③`offer-comparison`/`offer-negotiation`/`resignation-plan`/`onboarding-plan`（内定後〜入社後の工程、既存`salary-negotiation`候補・ドラフトと重なる部分あり）、④`otameshi-candidate`/`trial-work-design`等（おためし転職ワークフロー、既存kitに全く無い領域）。19スキル丸ごとの移植ではなく、`job-hunt-kit`への個別機能追記候補として次回以降詳細検討する方針（出典：PR記事 https://www.tv-tokyo.co.jp/plus/external-pr/entry/251726.html 、2026-12-05にGitHub本体で実在・ライセンス・最終更新を直接確認済み）

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- Career Fit Coach（mcpmarket.com掲載、求人を優先度分類）：既出カテゴリの範囲内で新規性なし
- resumequick/rezi.ai系MCP（海外製・有料/ATS系）：既出の「応募代行・求人スクレイピング系は方針不一致で不採用」の範囲内

note・コンテンツ制作
- `AgriciDaniel/claude-seo`（既出`AgriciDaniel/claude-blog`と同作者の別リポジトリ、GEO診断・llms.txt対応）：既出のSE Ranking SEO Skillsとほぼ同趣旨で重複のため追加なし

個人の業務効率
- 弥生会計Next公式MCP：公式ページの表記が「2026年12月に提供予定」から「2026年12月以降リリース予定」へ微妙に後退（BCN記事でも同様の表現）。正式リリース日は依然未確定。既存の「12月提供予定」判断を「12月以降（日付未確定）」に更新する程度の差分で、新規候補としては追加不要

チームの業務効率／AIコンサル方向
- classmethop系の設計パターン解説記事（PM Assistant情報集約×3 Skills、Claude CoworkでのGoogle Meet議事録カスタマイズSkill自作例）：`pm-ai-kit`のベンチマークとして参考メモ程度
- Uravation「中小企業100社のClaude Code導入実態2026」独自調査：数値は「想定」と明記されており既存の「鵜呑み厳禁」方針通りの扱い
- `nlink-jp/rfp`：社内RFPプロセス支援Skill、既出の提案書・RFP対応候補とは機能が異なるがライセンス・star数未確認のためネタ帳止まり

ステータス：新規★候補1件（Otame4 Work Skills）を`categories.md`・`スキル活用一覧.xlsx`（1行追加）に反映。GitHub本体を直接clone確認し実在性・ライセンス(MIT)を確認済みのためPublic repoルール上の懸念なし。ドラフト作成は見送り（19スキルという広い対象のため、`job-hunt-kit`への個別機能追記候補として次回以降絞り込む）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-04）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-06（いつものルーティーン）

このクラウド実行環境のローカル`main`参照はHEAD detached状態だったが、`origin/main`とは完全一致（遅れなし）していたため`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（4件すべてcategories.md・スキル活用一覧.xlsxに反映）**
- **[jobscope]**（転職活動、[canmenzo/jobscope](https://github.com/canmenzo/jobscope)、MIT・GitHub本体確認済み・最終更新2026-10-22）：米国テック職専用のClaude Codeプラグイン型ジョブサーチ。LinkedIn/Indeedスクレイピングを使わず、Greenhouse/Lever/Ashby等の公式ATS APIのみから求人取得し、スコアリング・ビザスポンサー有無判定・ゴースト求人検出・応募パイプライン管理・CSV出力までを行うが「応募・履歴書作成は一切代行しない」と明記。既存候補群（Career-Ops等のスコアリング＋生成寄り）とは異なる「スクレイピング回避＋パイプライン管理特化」という設計思想が新規。`job-hunt-kit`は応募企業一覧の更新を手動運用しているため、ATS API前提の管理手法として参考価値あり。米国テック職特化のため日本の転職活動にそのまま使えるかは要検証、次回以降`job-hunt-kit`の応募企業管理の拡張参考として検討
- **[humanizer]**（note・コンテンツ制作、[blader/humanizer](https://github.com/blader/humanizer)、MIT・スター4万〜6万超）：AI文章特有の29パターンを検出して自然な文体に修正するClaude Codeスキル。特定個人の文体を学習・再現する「voice calibration」機能を持つ。既出の「過去記事の文体パターン抽出事例」（複数の個人ブログ体験談止まり）よりさらに具体的・実装済みのOSSツールで、`note-editor`の「AIっぽさを消す」工程を直接強化できる具体的な実装候補として有望。ライセンス（MIT）・実在性・star数とも複数独立ソースで確認済み
- **[Misoca MCP連携]**（個人の業務効率、弥生株式会社公式、[yayoi-kk.co.jp](https://www.yayoi-kk.co.jp/seikyusho/scene/mcp/)、2026-09-15より有料プラン向け提供開始）：Claude(Claude.ai/Claude Desktop含む)・Cursor・Notion AI等からMCP経由でMisocaの請求書を作成・検索・編集できる公式SaaS機能。Excel/Googleスプレッドシートの請求リストから数十〜数百件を一括生成できる機能もあり、個人事業主の請求書作成を直接自動化できる点が既存の会計系公式MCP（freee・マネーフォワード）と異なる新規性（請求書サービス単体の公式MCPは初確認）。`invoice-tax-prep`ドラフトに実装参考として追記済み
- **[ai-adoption-consultant]**（チームの業務効率/AIコンサル方向、[takusaotome/claude-skills-library](https://github.com/takusaotome/claude-skills-library)、MIT・119スキル収録の活発なOSSライブラリ、2026-10-26時点でも更新継続）：業界別(金融/医療/小売/製造/教育)・部門別・企業規模別・AIエージェントタイプ別の4軸でreferenceファイルを持ち、ヒアリング→課題分析→提案書(エグゼクティブサマリー・ROI・3フェーズ導入計画・リスク対策)までをテンプレ化したAI活用提案コンサルタントスキル。`dx-consulting-framework`/`spot-consulting-kit`が目指す「中小企業向けDX診断・業務AI化診断のスポット相談」の診断レポート作成フローと直接重なる新規発見。既出の経営コンサルフレームワーク4件(DogInfantry等、MBB型戦略フレームワーク中心)とは異なる「AI導入提案」に特化した切り口のため重複ではない。同リポジトリ内の`change-management-consultant`(ADKAR/Kotter 8ステップ)・`itil4-consultant`も関連スキルとして存在

**状況更新（既存候補のアップデート、backlogメモのみ）**
- マネーフォワード クラウド会計 公式MCP：これまで提供状況が未確定扱いだったが、2026-03-26に正式提供開始済みと確認（Claude Desktop/Claude Code/Claude Cowork/Cursor/Gemini CLI対応）。ただしClaude DesktopとClaude WebはAPIキー認証に非対応（2026-09-24時点の公式情報）、サポートは士業事務所限定という制約あり。`invoice-tax-prep`ドラフトに反映済み
- freee-mcp（公式）：2026-10-02に「freee業務委託管理」が12領域目として対応し、Public API数522件に拡大。請求書・確定申告周りの新機能追加ではなく既存連携領域の拡張のため採用判断への影響は無し。`invoice-tax-prep`ドラフトに反映済み
- 弥生会計Next公式MCPは依然「2026年12月以降リリース予定」のまま正式リリース告知は未確認

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- CareerProof(wyl000bdml-sys)：evidence-miner系と発想重複。MadsLorentzen/ai-job-search：job_scraperモジュール同梱でスクレイピングリスクあり、既存の不採用方針に該当。career-compass-mcp(npm)：ソースリポジトリ未特定でライセンス・実在性未確認

note・コンテンツ制作
- seo-geo-claude-skills(aaron-he-zhu、Apache-2.0)：既出のAgriciDaniel/claude-blog・claude-seoとほぼ重複
- note.com MCPサーバー(shimayuz/note-com-mcp、TaisukeAndo/note-mcp)：note.comのメール/パスワードでPlaywrightヘッドレスログインしCookie取得する非公式MCP。利用規約上の懸念に加え認証情報をツール側に渡す構成でセキュリティリスクが高いため不採用（要注意扱い）

個人の業務効率
- ComposioHQ/awesome-claude-skillsのinvoice-organizer：SKILL.mdにライセンス表記なし、要本体確認。afrexai-invoice-engine：MIT-0主張だがセキュリティスキャンで「suspicious patterns」フラグあり、非推奨

チームの業務効率/AIコンサル方向
- ai-bpo-proposal-generator（takusaotome/claude-skills-library内）：ターゲットが在米日系企業向けBPO提案でSME国内診断とはズレるが、ROI算出スクリプト・提案書テンプレ構成は参考程度
- Agensi.ioマーケットプレイスの有料コンサル系スキル群：ソース非公開・ライセンス不明・類似品乱立で品質検証不可、採用候補にはしないが市場ニーズの裏付けとして参考

ステータス：新規★候補4件（jobscope、humanizer、Misoca MCP連携、ai-adoption-consultant）を`categories.md`・`スキル活用一覧.xlsx`に反映。`invoice-tax-prep`ドラフトへMisoca MCP連携・既存会計MCPの状況更新を追記。他3件はドラフト化は見送り（jobscopeは米国テック職特化で要翻案、humanizerは独立スキルではなくnote-editor拡張のベンチマーク、ai-adoption-consultantは次回以降詳細検討）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-05）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-07（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**結果**：4カテゴリすべて新規★候補なし。既出候補（Career-Ops、HERP Career MCP、SE Ranking SEO Skills、humanizer、AgriciDaniel/claude-blog・claude-seo、invoice-tax-prep関連の各会計MCP、ai-adoption-consultant、Skills over MCP/Tasks/Elicitation GA等）との重複ヒットが中心で、独立して反映する価値のある新規事例は見つからなかった。調査がかなり出尽くした状態が続いている。

**ネタ帳（今回の調査分・補足メモのみ。categories.md/xlsx反映は見送り）**

転職活動
- 新規ヒットなし。career-ops系・スクレイピング前提のjob-search系スキル（MadsLorentzen/ai-job-search等、既存の不採用方針に該当）の再掲のみ

note・コンテンツ制作
- Ahrefs社のコンテンツエンジニアリング事例（23 skillファイル構成のブログパイプライン）：既出のSE Ranking SEO Skills系と同趣旨で重複
- 「Voice DNA」スキル（lout33作、個人の文体をMarkdown化して再利用）：既出の文体パターン抽出事例と同系の発想だが、humanizerより具体性・採用実績が薄く追加候補にはしない

個人の業務効率
- Clawhub-skills（hanabi-jpn）の「freee Agent」「JP Tax Calc」：ライセンス表記が第三者サイト由来で未確認、機能的にも既出`shinkoku`/`him0/freee-mcp`と重複するため見送り

チームの業務効率
- Anthropic Enterprise機能アップデート（2026-10-28、smart reports・in-app surveys・pooled group budgets・Efficient mode）：既出のClaude Meetings/Whiteboards/Sheets・Claude Projects・Claude Shipと同系統のEnterprise機能群。`pm-ai-kit`/`dx-consulting-framework`の「AI投資対効果を定量化して見せる」提案ネタのベンチマークとして参考価値はあるが、単体では★候補ではなく既出Enterprise機能群への補記メモ止め

ステータス：新規★候補なし。`categories.md`・`スキル活用一覧.xlsx`への追記は見送り。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-06）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-08（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[no-ai-slop]**（note・コンテンツ制作、[petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)、MIT）：「AではなくB」構文・思わせぶり前置き・曖昧な出典表示など20種以上のAI文章パターンを検出・除去するClaude Code/ChatGPT/Codex対応スキル。「/no-ai-slop」で編集、「is this slop?」で検出のみという二段モードが既出の`humanizer`に無い新規性。`note-editor`の「AIっぽさを消す」工程強化の実装候補として、humanizerと合わせて次回以降検討する。同系統のstop-slop／Zero Slop／slopbuster／unsloppify／deslop-the-copy等も確認したが、作者の知名度・ドキュメント充実度でno-ai-slopが優位と判断し単独反映

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- `adamwardecki/job-tracker-mcp`（star4・fork0、実績薄い）、`ajitsingh25/placed-skills`(Exidian-Tech、26ツール・MIT表記だが外部SaaS`placed.exidian.tech`へのAPIキー登録必須で履歴書等の個人情報を外部に渡す構造のため日本語ユーザー向けには個人情報保護観点でリスクが高く非推奨)、`razroo/jobforge`・`chinpeerapat/jobspy-mcp-server`・`freehire`（いずれも求人スクレイピング・応募代行系で既存の不採用方針に該当）。Career-Opsのstar数誇張疑惑（記載85,000 vs 実際5,031〜9,100程度）を別記事でも再確認し、既存の疑惑認識を補強

note・コンテンツ制作
- note公式API(note pro)は提携先限定・下書き保存限定で外部ツール自由連携は不可と明記されていることを確認。非公式API経由の投稿ツールは2026年7月頃から記事取得エンドポイントが405エラーを返すとの個人報告（Qiita）もあり、非公式経路の自動投稿リスク（既存「要注意」判定）がさらに補強された

個人の業務効率
- Harvest社公式リモートMCP（`api.harvestapp.com/mcp`）：工数記録・プロジェクト管理・請求書作成を一体でClaude Codeから操作できるベンダー公式MCP。商用SaaS利用規約準拠でOSSではなく、海外サービス前提のため既出のFreelanceOS等と同じ理由で見送り（参考メモ止め）。`jajpo-tools/freelancer-tax-mcp`（MIT・star0）は米国自営業者向け四半期税額推定で日本の確定申告には直接適用不可。弥生会計Next公式MCPは本日時点でも「2026年12月以降リリース予定」のまま変化なし（BCN報道では名称がManagement CopilotとModel Context Protocolで混在し正式名称も未確定）

チームの業務効率／AIコンサル方向
- `DataDrivenConstruction/DDC_Skills_for_AI_Agents_in_Construction`（GitHub本体確認済み、238スキルだが建設業特化でSME向けDXとは対象レイヤーズレ、既出`anthropics/financial-services`と同種の判断で不採用）、ココナラの中小企業診断士出品2件（販売実績0件・自己申告のみで既出のコミクス／miyabidecより裏付け薄い）、Microsoft Teamsの会議要約新機能（Claude非関連、競合ベンチマークとして参考メモのみ）

ステータス：新規★候補1件（no-ai-slop）を`categories.md`・`スキル活用一覧.xlsx`（1行追加）に反映。ドラフト化は見送り（独立スキルではなくnote-editor拡張のベンチマーク候補のため）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-07）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-09（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`参照がHEAD detached状態だったが`origin/main`とは完全一致（遅れなし）していたため、`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（4件すべてcategories.md・スキル活用一覧.xlsxに反映）**
- **[refoundai/lenny-skills]**（転職活動、[refoundai/lenny-skills](https://github.com/refoundai/lenny-skills)、MIT・GitHub本体確認済み・★約1.6k・最終コミット2026-07-15）：negotiating-compensation／career-transitionsスキル。Lenny's Podcast/Newsletterの知見を基に、市場レンジを逆質問で引き出すスクリプト、給与開示回避の台本、レベル別交渉戦略、株式評価チェックリストまで体系化した内定後交渉フレームワーク。既存★salary-negotiationドラフト（davila7/claude-code-templates由来）より内容が濃く、実装強化の参考ソースとして有望と判断し、ドラフトに実装参考として反映済み
- **[note pro MCP（β）]**（note・コンテンツ制作、note公式、2026-11-26発表）：note pro契約企業限定で、Claude/ChatGPTのカスタムコネクタから記事入稿（Word/Googleドキュメント/Notion原稿→下書き化）、マガジン一括整理、PV・読了率分析が可能。既出の非公式note MCPサーバー（規約・セキュリティ懸念で不採用）と異なりnote公式が初めて提供する正式MCP連携という新規性があるが、note pro契約前提のため現状は個人利用の対象外。参考メモとして反映
- **[iKora128/stop-ai-slop-jp]**（note・コンテンツ制作、[iKora128/stop-ai-slop-jp](https://github.com/iKora128/stop-ai-slop-jp)、MITライセンス確認済み・最終コミット2026-06頃）：hardikpandya/stop-slop（英語版・MIT）の日本語版フォーク。SKILL.md＋phrases.md/structures.md/examples.mdで日本語特有のAI臭（体言止め見出し・対比の多用・段落の均質化等）を検出・採点。既出のhumanizer/no-ai-slopは英語ベースのため、日本語専用実装という点で`note-editor`の検出ルール強化に使える新規性あり
- **[getagentseal/founder-playbook]**（チームの業務効率/AIコンサル方向、[getagentseal/founder-playbook](https://github.com/getagentseal/founder-playbook)、MITライセンスをGitHub本体で確認済み・★828・フォーク157）：Mom Test/Lean Startup/Traction/StoryBrand/Made to Stick等15冊のビジネス書をSKILL.md化し、入口の「diagnose」メタスキルが状況に応じて最適フレームワークへ自動振り分ける構成。既出の経営フレームワーク系4件（DogInfantry/sruthir28/gcamilo/anotb、いずれもMBB型）とは異なるスタートアップ・マーケティング実務書ベースという別系統で新規性あり。`dx-consulting-framework`/`spot-consulting-kit`の診断メニュー拡張の参考候補

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- `BareMinimumHQ/parcel-plugin`（Parcel、Claude公式マーケットプレイス掲載）：求人・書類・面接準備の一元管理プラグインだが、GitHub本体確認でGPL-3.0-only（MIT/Apache-2.0ではない）かつ外部SaaS(workinparcel.com)へのOAuth連携必須のため、Public repoルール上取り込み・ドラフト化は非推奨と判断し着想メモ止め。`anthropics/claude-plugins-community`の「job-hunt-skills」「kate-the-career-coach」はアグリゲーターサイト掲載があるものの、リポジトリ本体を直接確認した結果該当プラグインが存在せず実在性未確認

個人の業務効率
- Financial & Invoice Manager（mcpmarket.com掲載、請求書管理＋Googleカレンダー連携＋日本向け税額シミュレーションと説明）：GitHub star数0・ライセンス未確認で実在性・品質とも未検証のため参考メモ止め。弥生会計Next公式MCPは依然「2026年12月以降リリース予定」のまま変化なし。freee-mcp／マネーフォワード公式MCP／Misoca MCPとも新機能アップデートなし

チームの業務効率/AIコンサル方向
- `aapersh/strategy-skills-for-claude`（★385、GitHub本体でライセンス未確認）：既出の経営フレームワーク系4件と同系統のMBB型戦略パックで新規性は薄い。Anthropic公式の2026年12月新着（Claude Managed Agents for Amazon Bedrock、月次recap機能等）はエンタープライズ基盤/個人向けでSME向けDXコンサルへの新規性は無し

ステータス：新規★候補4件（refoundai/lenny-skills、note pro MCP、stop-ai-slop-jp、founder-playbook）を`categories.md`・`スキル活用一覧.xlsx`（4行追加）に反映。`salary-negotiation`ドラフトへlenny-skillsの実装参考を追記。他3件はいずれも独立ドラフト化は見送り（既存スキル・ドラフトの強化参考、またはnote pro契約前提で現状対象外）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-08）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-10（いつものルーティーン）

このクラウド実行環境のローカル`main`参照がHEAD detached状態だったが`origin/main`とは完全一致（遅れなし）していたため、`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**結果**：4カテゴリすべて新規★候補なし。既出候補（Career-Ops、jobscope、proficientlyjobs、shinkoku、freee関連、Misoca MCP、humanizer、no-ai-slop、stop-ai-slop-jp、MBB型経営フレームワーク系等）との重複ヒットが中心。調査の出尽くし感がさらに続いている。

**ネタ帳（今回の調査分・補足メモのみ。categories.md/xlsx反映は見送り）**

転職活動
- `engineer-drill`（個人開発者公開、技術面接の壁打ちClaude Codeスキル）：GitHub実体・star数・ライセンス未確認、技術エンジニア面接特化で対象が狭く個人の自作記事レベル。追加候補にはしない

個人の業務効率
- DEV Community「7 Claude Code Skills That Kill Freelance Admin Work」（agentedeia）：invoices/proposalsに加え**契約書レッドライン（条項修正）**をセットにした有料7スキルパック。既存`invoice-tax-prep`に無い工程だが有料・ライセンス不明のため取り込み対象外、着想メモのみ
- claudelab.jp「請求書発行に月3時間を奪われない」：Supabase＋Claude Codeの自作請求システム事例。スキルではなく実装事例の参考メモ程度

チームの業務効率／AIコンサル方向
- genai-ai.co.jp「中小企業診断士事務所向けClaude Codeセミナー」・同社の補助金申請自動化記事群：Claude Code Routines（定期実行）で補助金公募情報を週次収集→メール通知、という発想。`pm-ai-kit`/`dx-consulting-framework`の「定期監視・通知系」提案ネタとして一応参考になるが、販促記事でコード・ライセイスも無く独立候補にはしない

note・コンテンツ制作
- `conorbronsdon/avoid-ai-writing`（MIT、GitHub本体確認済み）：既出no-ai-slop同様の検出/修正二段モードに加えNode.js製検出スクリプトでスコアを算出する点が差分だが、humanizer/no-ai-slop/stop-ai-slop-jpと機能が近く独立候補にするほどの新規性ではないため見送り

ステータス：新規★候補なし。`categories.md`・`スキル活用一覧.xlsx`への追記は見送り。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-09）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-11（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（2件。categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[nanaism/yomiyasu]**（note・コンテンツ制作、[nanaism/yomiyasu](https://github.com/nanaism/yomiyasu)、MIT・GitHub本体をclone確認済み・2026-12-10最終更新、ALGO ARTIS社開発）：AI生成の不自然な日本語（曖昧な主述関係・比喩の不具体さ・過剰な装飾）を禁止語リストではなく文構造の立て直し（省略された主体の復元等）で直すスキル。既出のstop-ai-slop-jp（検出・採点中心）・humanizer（英語ベース）と異なり、日本語の文構造そのものを書き直す専門ツールという新規性。`note-editor`の「AIっぽさを消す」工程強化の実装候補
- **[coji/natural-japanese]**（note・コンテンツ制作、[coji/natural-japanese](https://github.com/coji/natural-japanese)、MIT・GitHub本体をclone確認済み・2026-11-06最終更新）：ビジネス文書向け日本語校正スキル。執筆前に適用する12条の「文体憲法」と、sudachipyの形態素解析スクリプト(lint.py)で定型句・単調なリズム・翻訳調を機械検出する点が既出候補（ルールベースの事後チェック中心）に無い新規性。同リポジトリには`critical-thinking`スキルも同梱。`note-editor`強化の実装候補

いずれも独立スキル化ではなく`note-editor`拡張のベンチマーク候補という位置づけ（既出のhumanizer/no-ai-slop/stop-ai-slop-jpと同じ扱い）。両リポジトリともライセンス表記をWeb記事経由の情報のみに頼らず、GitHub本体を直接cloneしてLICENSEファイルとREADMEを確認済み（MIT、実在性も確認済み）。

**他3カテゴリの調査結果**：転職活動・個人の業務効率・チームの業務効率（AIコンサル方向）はいずれも新規性のある候補なし。転職活動ではjshchnz/claude-jobsを確認したが既出jobscopeと機能重複（ATS API方式）のため追加せず。個人の業務効率ではinvoice-organizer系の第三者掲載を複数確認したがinstall数・star数の記載がサイト間で大きく矛盾し実体確認不可のため見送り。チームの業務効率ではalirezarezvani/claude-skills内のcapacity-planner（Erlang-C理論の要員計画）を確認したが同リポジトリの他スキルは既出のため独立候補とはしない。

ステータス：新規★候補2件（yomiyasu、natural-japanese）を`categories.md`・`スキル活用一覧.xlsx`に反映。ドラフト化は見送り（独立スキルではなくnote-editor拡張のベンチマーク候補のため）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（19スキル）と`categories.md`の導入済み一覧を再確認。前回（2026-12-10）からの変更点なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-12（いつものルーティーン）

**実行前の重要な修正**：このクラウド実行環境のローカル`main`参照がHEAD detached状態だったため、いつもの通り`git checkout -B main origin/main`で整合させたところ、2026-12-11分のコミット（`e740695`）が`origin/main`側にまだpushされておらずローカルのブランチ参照から外れる事態になった（コミット自体はreflogに残っており実害は無かったが、一時的に`categories.md`・`スキル活用一覧.xlsx`からyomiyasu/natural-japanese等の12/11分の反映が消えた状態で作業を始めてしまった）。`git merge --ff-only e740695`で安全に復旧し、12/11分の内容を正しく引き戻した上で今回分を追記した。**今後の教訓**：detached HEAD整合時は`git log origin/main`と現在のHEADを比較し、ローカルにしか無い未push分が無いかを先に確認すること。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（2件、categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[sergebulaev/x-skills]**（note・コンテンツ制作、[sergebulaev/x-skills](https://github.com/sergebulaev/x-skills)、MIT確認済み・★217・2026-12-04最終コミット）：「文体エンジン＋承認前チェック」方式のX(旧Twitter)運用スキル9種（週単位の投稿計画、他媒体記事のXスレッド変換、Apify連携の読者分析、バイラル投稿のフック抽出等）。`note-promoter`は現在「宣伝文を1本作る」だけだが、本スキル群は「記事公開後のX集客設計・継続運用」を体系的に支援する点が新規性。姉妹プロジェクトlinkedin-skills（★400+）もあるが、AI臭除去系のx-humanizerは既出分野と重複するため対象外とした
- **[alonw0/web-asset-generator]**（note・コンテンツ制作、[alonw0/web-asset-generator](https://github.com/alonw0/web-asset-generator)、MIT確認済み・★552・Awesome Claude Code掲載）：ロゴ・テキスト・emojiからfavicon全サイズ・OGP/SNSシェア画像を自動生成するPython製スキル。`note-thumbnail`は現在HTML/SVG手作りのため、サムネイル・OGP画像生成の自動化パイプラインとして新規性あり（出力は汎用画像でnote向けブランド調整は別途必要）

**既出候補の訂正・補強（categories.mdに反映）**
- **SkillMatch MCP**（転職活動）：過去に「応募自動化系」としてLoopCV等と同じ括りで不採用扱いにしていたが、今回GitHub本体（[jarmstrong158/skillmatch-mcp](https://github.com/jarmstrong158/skillmatch-mcp)、MIT）を直接確認した結果、実際はGitHubの自分の公開リポジトリ（実コード）・履歴書・希望条件から適合度を分析し、応募記録をローカルSQLiteで管理するだけで自動応募機能は無いと判明。方針不一致での不採用は誤りだったため訂正。「実コードを根拠にフィット度を測る」という切り口は`job-hunt-kit`/`research-kit`に無く、次回以降の検討候補とする
- **job-search-tracker-skill**（転職活動、petehawtree、MIT）：求人を定期収集・スコアリングしKanban風ダッシュボードで応募パイプラインを管理する新規性はあるが、収集手段にApifyの求人ボードスクレイピングActorを使う設計があり既存の不採用方針に一部抵触する可能性があるため★は付けず保留
- **tera911/mf-invoice-mcp**（個人の業務効率）：既存ドラフト`invoice-tax-prep`内で「マネーフォワード公式MCPと重複の可能性、要再確認」としていた点を解消。公式MCPは会計・仕訳中心かつ士業事務所限定サポートのため、士業でない個人事業主（本ドラフトの想定ユーザー）は対象外になりやすい一方、`tera911/mf-invoice-mcp`はマネーフォワード クラウド請求書API v3特化で士業資格の有無に関わらず使える点が明確な差分であることを確認し、ドラフトに追記した

**他カテゴリの調査結果（新規候補なし、参考メモのみ）**
- チームの業務効率／AIコンサル方向：`britt/claude-code-skills`（MIT・★13、GitHub監視・トリアージ型のPM支援、実績薄い）、`pmprompt/claude-plugin-product-management`・`mrthames/lean-pm-skills`（いずれもPdM戦略フレームワーク系で層が違う）を参考確認したが独立候補にはしない。genai-ai.co.jpの中小企業診断士事務所向け研修（競合する副業コンサル事業の動向メモ）も一言記録のみ

ステータス：新規★候補2件（x-skills、web-asset-generator）を`categories.md`・`スキル活用一覧.xlsx`に反映。既出候補2件（SkillMatch MCP、tera911/mf-invoice-mcp）を訂正・補強。job-search-tracker-skillは方針整合性の判断待ちで保留扱い。いずれもドラフト化は見送り（既存スキル拡張のベンチマーク候補のため）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし（invoice-tax-prepのみ上記の補強追記あり）、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。完全に一致し、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-13（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動。調査用にローカルcloneした外部リポジトリは分析後すべて削除済み）。

**新規★候補（2件。categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[lapras-inc/lapras-mcp-server]**（転職活動、[lapras-inc/lapras-mcp-server](https://github.com/lapras-inc/lapras-mcp-server)、MIT・GitHub本体確認済み・★112・fork7、lapras-inc公式）：日本の転職サービスLAPRASの公式MCP。search_job/get_job_detailでの求人検索に加え、get_experiences等で職務経歴書・志向(want_to_do)・技術スキルをLAPRASプロフィールに同期できる12ツール構成。既出のHERP Career MCP（採用企業側の公式MCP）とは逆方向の、求職者本人向け公式プラットフォーム連携という新規性。求人データはLAPRAS自社DBのため第三者スクレイピング・LinkedIn規約違反の懸念なし。要LAPRAS_API_KEY。`job-hunt-kit`の実装参考候補として記録
- **[yuukiishikawa/business-figures-ja]**（note・コンテンツ制作、[yuukiishikawa/business-figures-ja](https://github.com/yuukiishikawa/business-figures-ja)、MIT・直接clone確認済み・公開直後(本日push)・star0）：note記事本文に貼る「概念図」（比較・構造・順番・循環・状態等23パターンの2×2図・シーケンス図等）を型選定→配置ルール→PNG化→フォント実測のはみ出し/重なり検査まで一気通貫で生成する図解特化スキル。既存`note-thumbnail`はブランドカラーのサムネイルカード生成のみで、記事本文内の概念図生成という別工程を持つ点が新規性。note.comへのアクセスを行わずローカル生成のみのためToS懸念なし。`note-thumbnail`拡張の実装参考候補として記録

**既出候補の訂正・不採用記録（categories.mdに反映。重複調査回避のため記録のみ）**
- `shimayuz/note-com-mcp`（ライセンス未確認・★32・2026-11-14最終push）・`sekiguchimend/note-mcp`（MIT・★0・2026-10-23最終push）：いずれも非公式note自動化MCP。前者はheadlessログインでスキ・コメント・下書き投稿を自動操作、後者はbot検知回避(stealth・CAPTCHA自動解決・2FA自動取得)を前面に出す設計で、note利用規約が禁じる不正アクセス・スパム行為に抵触するおそれが強く不採用
- `danielbilsborough/agent-skills`（business-agent-os、MIT・star0・2026-11-10最終コミット）：非エンジニアSMEオーナー向けの「プレーンテキスト事業運営OS」。`dx-consulting-framework`/`pm-ai-kit`とは別レイヤー（継続運営基盤）で新規性はあるがstar0・実績裏付け薄いため★は付けず次回以降の検討候補に留める

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- `Donzhu2020/job-tracker`（star92、ライセンス未確認）・`agent-data/job-search`（MIT・★61）：いずれもLinkedIn/Indeedの非公式スクレイピングを含む設計のため、既存の「求人スクレイピング系は規約・方針不一致で不採用」に該当し不採用

個人の業務効率
- `kogasura/freee-mcp-solo`（MIT・star0・個人事業主向けfreee非公式MCP、7ツール構成）：README自身が「仕訳の二重計上の恐れ」を注意喚起しており信頼性に懸念。`gooodbilling/mcp-server`（MIT・公式だがstar0・コミット3件のごく初期段階、インボイス制度対応は未明記）：いずれも参考メモ止め、★は付けない

チームの業務効率/AIコンサル方向
- `cogni-work/insight-wave`（cogni-consultプラグイン、Apache-2.0・最終コミット2026-09-19・star未確認）：複数クライアント案件の進行管理・状態保持(`/consult-resume`)に寄せた設計。`spot-consulting-kit`の案件管理機能強化のアイデア元として参考メモ。`yoichiojima-2/consultant`（MIT・★64）：既出のMBB型フレームワーク系4件と同系統で新規性薄く見送り
- Anthropic公式「Skills over MCP／Tasks／Elicitation GA」（2026-11-24発表）：2026-11-29に調査済み・categories.md記載済みのため重複、追記不要と確認

ステータス：新規★候補2件（lapras-mcp-server、business-figures-ja）を`categories.md`・`スキル活用一覧.xlsx`に反映。ドラフト化は見送り（独立スキルではなく既存スキル(job-hunt-kit／note-thumbnail)拡張のベンチマーク候補のため）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認したところ、`gig-work-kit`（2026-09-12新設の正式スキル）が「副業収益化」セクションの表に行として反映されておらず`spot-consulting-kit`のみ掲載されている抜け漏れを発見（`スキル活用一覧.xlsx`には2026-10-22時点で既に追加済みだったため実害は限定的）。`categories.md`に行を追記して修正済み。他に重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-14（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`参照がHEAD detached状態だったが`origin/main`とは完全一致（遅れなし）していたため、`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**結果**：4カテゴリすべて新規★候補なし。既出候補（Career-Ops、jobscope、SkillMatch MCP、求人スクレイピング系(不採用方針)、shinkoku、freee-mcp、Misoca MCP連携、Executive Assistant Persona系、humanizer、no-ai-slop、stop-ai-slop-jp、yomiyasu、natural-japanese、x-skills、web-asset-generator、note-com-mcp系(不採用)、MBB型経営フレームワーク系4件、ai-adoption-consultant等）との重複ヒットが中心で、独立して反映する価値のある新規事例は見つからなかった。調査の出尽くし感がさらに続いている。

**ネタ帳（今回の調査分・補足メモのみ。categories.md/xlsx反映は見送り）**

転職活動
- Wantedly Hire MCP（2026年提供開始）：採用企業側（ATS）向けの公式MCPで求職者本人は使えないため対象外。HERP Career MCP（求職者向け）とは逆方向
- JobYap（jobyap.com）：口座登録不要のMCP/API。ライセンス未確認・米国求人ボード中心で日本語ユーザー向けの新規性は薄く見送り

note・コンテンツ制作
- `guia-matthieu/clawfu-skills`のcontent-writing（Ann Handleyの"Everybody Writes"メソッド基準。読者視点の文章診断＋`brand-voice-learner`も同梱）：既存`note-writer`に無い「読者本位の診断・ブランドボイス学習」という工程があり着想としては新規性があるが、star数が出典間で141〜150と揺れ、GitHub本体でのライセンス・実在性を今回は直接確認できず。次回以降、本体確認ができ次第★候補への格上げを検討
- 「Note Writer & AI Publisher」（mcpmarket.com掲載）：note.com自動投稿を謳うが既出のnote-com-mcp系と同じ規約抵触リスクのため不採用

個人の業務効率
- `frihet-mcp`（スペイン税制特化）、`freelance-os`（有料API前提）、`zpankz/mcp-skillset`のinvoice-organizer（ライセンス表記なし系）：いずれも既出パターンと重複または日本の実務に不適合で見送り

チームの業務効率／AIコンサル方向
- `abinauv/business-consulting-plugin-for-claude`（17スキルの経営コンサル集）：GitHub本体でライセンス確認できず、既出のMBB型フレームワーク系4件と同系統のため新規性なしと判断

ステータス：新規★候補なし。`categories.md`・`スキル活用一覧.xlsx`への追記は見送り。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。前回（2026-12-13）からの変更なし。明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-15（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`参照がHEAD detached状態だったが`origin/main`とは完全一致（遅れなし）していたため、`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（1件。categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**
- **[gonta223/humanizer-ja]**（note・コンテンツ制作、[gonta223/humanizer-ja](https://github.com/gonta223/humanizer-ja)、MIT・★167）：既出`blader/humanizer`（英語）の日本語特化フォーク。本家のIssueトラッカーで日本語対応要望が「プロジェクトの方向性と異なる」としてクローズされたため作られた経緯がある（GIGAZINE記事2026-05-30で確認）。30パターン検出＋誤検知ガード＋削除後の具体的な書き換え指示を持つ。既出のstop-ai-slop-jp／yomiyasu／natural-japanese（いずれも独自アプローチ）とは異なり「英語版humanizerの日本語直接移植版」という立ち位置が新規。他のnote-editor拡張候補群と同様、独立スキル化ではなくベンチマーク候補としての反映に留める

**既出候補への補足（軽微、categories.md反映なし）**
- Career-Ops（`job-posting-fit-score`ドラフトの元ネタ）：claudeskills.info経由の別出典で「skills.sh audit: HIGH risk」というセキュリティ警告表示を確認。本ドラフトはコード移植ではなくプロンプト再設計のため採否判断への直接影響はないが、ユーザー確認時の注記材料として記録のみ
- 弥生会計Next公式MCP：2026-12-02付業界記事で「2026年12月提供予定・追加料金なし・弥生会計Next契約者は申込不要」という情報を確認。従来の「2026年12月以降リリース予定」から日付の確度がやや上がったが具体的な提供開始告知はまだ無く、`invoice-tax-prep`ドラフトの記載を覆すほどの新情報ではないため軽微な補足に留める

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- 「Career Fit Coach」(mcpmarket.com掲載)：claim-to-evidence matrix（主張と根拠の分離）を謳うが、GitHub本体・ライセンス・star数を特定できず検証不可。発想も既出`jd-resume-tailor`・Career-Opsと重複が大きく見送り

note・コンテンツ制作
- `kousei`（日本語/英語プルーフリーダー、mcpmarket.com掲載）：このクラウド実行環境のネットワーク許可リスト外でGitHub本体・ライセンスを確認できず検証不可、記録のみ

個人の業務効率
- FreelanceOS（有料API前提、既に見送り済み）・agentedeia「7 Claude Code Skills」（2026-12-10に既出・有料のため見送り済み）の再ヒットのみ

チームの業務効率／AIコンサル方向
- 新規性のある候補なし。既出のMBBフレームワーク系・libecity/uravation.com/digirise.ai系セミナー記事の再ヒットのみ

ステータス：新規★候補1件（gonta223/humanizer-ja）を`categories.md`・`スキル活用一覧.xlsx`に反映。ドラフト化は見送り（独立スキルではなくnote-editor拡張のベンチマーク候補のため）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-16（いつものルーティーン）

git状態は良好（`main`=`origin/main`、作業ツリーにも未コミット変更なし）で、前回まで頻発していたHEAD detached・参照キャッシュのズレは今回発生せず。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（1件。categories.md・スキル活用一覧.xlsxに反映）**
- **[chatwork/chatwork-mcp-server]**（チームの業務効率/AIコンサル方向、[chatwork/chatwork-mcp-server](https://github.com/chatwork/chatwork-mcp-server)、kubel（Chatwork運営会社）公式・MIT・★55・2026年4月公開）：国内中小企業で普及率の高いビジネスチャットChatworkをAIから操作する公式MCP（メッセージ取得・投稿等）。既出のSlack公式MCP／Notion MCP／Atlassian Rovo MCPはいずれも海外製ツール中心で、国内SME向けの主要チャットツールは未カバーだった。`dx-consulting-framework`/`pm-ai-kit`のクライアント提案ネタ（Slack非導入企業向けの議事録・日報自動配信連携）として新規性あり

**既存候補への実装参考追記（ドラフトに反映、xlsx反映なし）**
- `freee/freee-mcp`（公式）の再拡張を確認（invoice-tax-prepドラフトに追記）：既存の「freee業務委託管理」対応（2026-12-06記録）に加え、対応APIが計14種まで拡大。専用の`freee-sign-mcp`（電子契約API）新設、freee開業（開業届作成）APIへの対応開始を確認。本ドラフトの用途（請求書・確定申告の下ごしらえ）を超えて「開業手続き」「契約書締結」まで連携範囲が伸びている点を記録
- `paramchoudhary/resumeskills`の`salary-negotiation-prep`（salary-negotiationドラフトに追記）：GitHub本体確認で★約3,700（第三者出典では1.2k〜1.4kとばらつきあり）。市場相場調査→交渉戦略→カウンターオファー文案という流れは既存のdavila7/lenny-skills参考と大枠重複するが、技術職/経営幹部/学術/クリエイティブ等の職種別トラックを持つ点のみ新規性として記録

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- `fourleafai/clover-public`（four-leaf-coach、MIT・★8・fork1）：Skill+MCPハイブリッドで`negotiate-prep`（報酬バンド比較の交渉スクリプト生成）を持つが、star数が少なく継続性不透明なため観察枠に留め★は付けない
- `dontellu77/careerproof-claude-skills`、`mohitagw15856/pm-claude-skills`（offer-letter/salary-negotiation）：いずれも採用側（企業・PM）向けで求職者視点ではないため対象外。日本の転職サービス公式MCP（ビズリーチ・Green・Wantedly・OpenWork）は依然新規公式連携なし（LAPRAS・HERP以外に拡大なし）

個人の業務効率
- freee-mcpの機能拡張（上記invoice-tax-prep追記分と同一ソース）以外は新規性のある候補なし。Composio「awesome-claude-skills」のConnect系（海外製汎用コネクタ）、国内インボイス制度未対応の請求書系OSS数件（AGI-Super-Team/invoice等）はいずれも見送り

チームの業務効率/AIコンサル方向
- `tfriedel/claude-office-skills`：README自身が公式anthropics/skillsへの移行を案内しており実質非推奨、重複扱い。`claude-office-skills/skills`（136+スキル集）・`kintone Sample MCP Server`（非公式サンプル）はいずれも既出候補と重複/新規性薄いため見送り
- Anthropic公式2026年12月発表（確認できた範囲）：Claude for Apple Watch（12/1）、Claude Projects新版ベータのTeam/Enterpriseデフォルト有効化（12/9〜）、Claude Design独立サイト閉鎖・本体統合（12/14）。いずれもClaude Code固有のスキル・MCP関連ではないため参考メモ止め

note・コンテンツ制作
- 新規性のある候補なし。`geonwoo-jeong/japanese-humanizer`（★5、非破壊保証が特色だが既出humanizer系と機能重複）、`akvtr/ai-slop-japanese`（あえてAI文体で書くパロディ的スキル、実用候補としては時期尚早）、`bekoxue/xhs-note-compliance-skill`（小紅書向けで対象プラットフォーム違い）はいずれも見送り。note pro MCP(β)は12月時点で追加アップデートなし

ステータス：新規★候補1件（chatwork-mcp-server）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト2件（invoice-tax-prep／salary-negotiation）へ実装参考を追記。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-17（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`参照がHEAD detached状態だったが`origin/main`とは完全一致（遅れなし）していたため、`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（6件。categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**

転職活動
- **[Reactive Resume公式MCP]**（[rxresu.me/mcp](https://rxresu.me/mcp)、本体`reactive-resume/reactive-resume`・MIT・star数は集計サイト経由で4.1〜4.6万と幅あり・2026-12-17調査）：大規模OSSレジュメビルダーReactive Resumeがリモート接続（HTTP+OAuth）のMCPを公式提供。Claude Code/Cursor/Codex等から職務経歴書・応募書類を直接編集できる。既出候補の多くが「求人票の評価・スクレイピング」中心なのに対し、「書類本体の編集」をMCP経由で行える点が新規。採用検討時はGitHub本体での最新star数・最終更新日の直接確認が必要
- **[Startup Jobs MCP]**（[api.startup.jobs/mcp](https://api.startup.jobs/mcp)、2026-12-17調査）：スタートアップ求人・企業情報・給与ベンチマークを無認証（フリー枠）で取得できる公式API型MCP。既出のLinkedIn MCPサーバー等のスクレイピング系求人収集とは異なり、提供元自身の公式APIを使うため利用規約面の懸念が無い。対象がスタートアップ求人に限定される点は留意

note・コンテンツ制作
- **[Agents365-ai/drawio-skill]**（[github.com/Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill)、MIT・Star History約10.6k・最終コミット2026-12-13・2026-12-17調査、GitHub本体をclone確認済み）：自然言語・コード・Terraform/K8s・SQL・OpenAPI等から編集可能な`.drawio`図を生成し、Mermaid変換・PNG/SVG/PPTX/HTML出力まで対応する汎用図解スキル。note専用ではないが、既出の`yuukiishikawa/business-figures-ja`（概念図23パターンに特化）とは別アプローチ（技術資料・設計情報からの図解生成）で、`note-thumbnail`／記事本文の図解工程を補う候補として新規性あり。draw.ioデスクトップCLIという外部依存に要注意

チームの業務効率／AIコンサル方向
- **[Backlog公式MCPサーバー]**（Nulab公式、[nulab/backlog-mcp-server](https://github.com/nulab/backlog-mcp-server)、★260・MIT・2026年8月にClaude公式コネクタ掲載・v0.12.0でOAuthモード追加（APIキー不要）・2026-12-17調査）：国内中小企業で広く使われるタスク管理ツールBacklogの公式MCP。課題の参照・操作をClaude Codeから直接行える。既出のSlack公式MCP／Notion MCP／Atlassian Rovo MCP／Chatwork公式MCPはいずれも別ツール向けで、Backlog連携は未カバーだった。`pm-ai-kit`の進捗報告・タスク管理自動化のクライアント提案ネタとして新規性あり
- **[kintone公式MCPサーバー]**（サイボウズ公式、[kintone/mcp-server](https://github.com/kintone/mcp-server)、★63・Apache-2.0・2026-12-17調査）：既出の非公式サンプル（r3-yamauchi/kintone Sample MCP Server、2026-12-14見送り済み）とは別物の、サイボウズ自身による公式版。Human-in-the-Loopの権限制御設計が特徴
- **[Garoon公式MCPサーバー]**（サイボウズ公式、[garoon/garoon-mcp-server](https://github.com/garoon/garoon-mcp-server)、★10・Apache-2.0・2026-12-17調査）：kintoneと組み合わせることで社内ポータルの自動生成が可能（cybozu.dev記事で確認）。国内SME向けグループウェア連携の新規ネタ

**既出候補への補足・重複確認（categories.md反映なし）**
- `freee/freee-mcp`公式：個人の業務効率・チームの業務効率の両調査エージェントが改めて確認したが、star数（456/533）・最終コミット（2026-12-16、v0.41.0）・14 API対応という内容は2026-12-16分に既に記録済みの内容とほぼ一致。新情報なしのため追記は見送り

**既存ドラフトへの実装参考追記（invoice-tax-prepに反映。license要再確認のため採否判断は変更せず）**
- `traygerbig/clawhub-skills`内の`e-tax-agent`・`jp-tax-calc`・`moneyforward-agent`・`yayoi-agent`・決済連携3種（paypay-biz／airpay-agent／square-japan）：同リポジトリ内で既出の「Freee Agent」（2026-11-16記録済み）以外の新規スキルとして確認。特に`e-tax-agent`は確定申告データ作成→e-Tax電子送信→受信通知確認→納税証明書取得→予定納税管理までを扱い、`shinkoku`より踏み込んだ「電子申告の実行」まで対応する点が新規。同リポジトリはルートにLICENSEファイルが無く要確認のため、採用判断は引き続き保留

**不採用方針に該当（記録のみ、重複調査回避のため）**
- 転職活動：`JobGPT MCP`（6figr-com/jobgpt-mcp-server、有料プラン$34.99/月〜で自動応募機能を提供）・`AI Applyd`（同様に自動応募機能あり）・`suxrobgm/JobPilot`（Claude Codeプラグイン、MIT・★28、`/jobpilot:`コマンドで求人への自動応募・応募フォーム自動入力）：いずれも「応募・ログイン・メッセージ送信は本人のみ」方針に抵触するため不採用
- note・コンテンツ制作：`drillan/note-mcp`（MIT・最終コミット2026-12-03、Playwrightでnote.comにブラウザログインし下書き作成〜1操作での公開まで自動化）・`nanameru/note-article-skill`（skills.sh掲載、note-mcp＋Codex MCPの組合せでサムネ生成込みの自動投稿。★1・install 1）：いずれもDISCLAIMER明記はあるがnote利用規約に抵触するおそれがあるため、既存の「note自動投稿は規約上不採用」方針に該当し不採用

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- `Faizee-Asad/job-seeker-claude-skills`（resume-optimizer/cover-letter/interview-coach/job-application-tracker/job-seeker-helperの5スキル構成、「経歴・学歴・数値を捏造しない」方針を明記）：既出のjd-resume-tailor等と発想が近く独立候補にはしない
- `career-compass-mcp`（npm、MIT、v2.13.0）：職務経歴書添削・応募パイプライン管理・面接対策・オファー評価を1サーバーに統合するが、star数等の実績が未確認のため保留
- `interviewer-mcp`：指定したGitHubリポジトリのコードから技術面接の口頭試問を生成するローカル実行MCP。技術職候補者向けに特化しすぎており対象が狭いため見送り

個人の業務効率
- `receipt-ocr-sorter`（aktsmm/agent-skills、skillselion.com掲載）：領収書OCRで日付・金額・用途抽出しリネーム/仕分けするが、Microsoft D365の企業出張経費マッピング前提で個人副業ワーカー向けには弱い。OCRロジックの参考程度
- Telegram×Claude Code×マネーフォワード連携の実践事例（stork.aiブログ）：レシート写真をチャットで送ると仕訳登録される個人ワークフロー。製品ではなく実践レシピのため参考メモ止め

note・コンテンツ制作
- `TacoSkill LAB「note-draft」`（作者ハンドル名majiayu000、アウトラインから本文を7千〜1万2千字程度生成）：既存`note-writer`と機能重複、サイト自身のレビューでも新規性「中程度」評価。GitHubソース未確認
- `blog-planner`／`Chronicle Article`／`writing-blogs`（skills.sh, claudskills.com）：いずれも特定プロジェクト固有または抽象的なトーン規定のみで実質的な新規性は確認できず

ステータス：新規★候補6件（Reactive Resume公式MCP、Startup Jobs MCP、Agents365-ai/drawio-skill、Backlog公式MCP、kintone公式MCP、Garoon公式MCP）を`categories.md`・`スキル活用一覧.xlsx`に反映（xlsx新規6行）。既存ドラフト`invoice-tax-prep`へtraygerbig/clawhub-skills内の新規スキル群を実装参考として追記（ライセンス未確認のため採否判断は保留のまま）。不採用方針に該当する候補5件（自動応募系3件、note自動投稿系2件）を記録。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし（invoice-tax-prepのみ上記追記あり）、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-18（いつものルーティーン）

実行前に、このクラウド実行環境のローカル`main`参照がHEAD detached状態だったが`origin/main`とは完全一致（遅れなし）していたため、`git checkout -B main origin/main`でブランチ参照のみ整合（fast-forward・追加pushなし）。

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（5件。categories.md・スキル活用一覧.xlsxに反映。ドラフト化は見送り）**

note・コンテンツ制作
- **[zubair-trabzada/geo-seo-claude]**（[github.com/zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude)、MIT・star約12.4k）：AI検索（Perplexity/ChatGPT等）での引用されやすさ採点・AIクローラー分析・スキーマ生成・プラットフォーム別最適化・PDFレポート化までを行うGEO特化スキル。既出のSE Ranking SEO Skills／AgriciDaniel/claude-blogのGEO機能より範囲が広く、`note-research`/`note-planner`のAI検索露出対策強化の実装候補
- **[jzOcb/writing-style-skill]**（[github.com/jzOcb/writing-style-skill](https://github.com/jzOcb/writing-style-skill)、MIT・star279）：「AIが下書き→人が編集→差分からルールを自動抽出→SKILL.md自体を自動更新」という自己学習型の文体模倣スキル。既出のhumanizer系（固定ルールでAI臭を除去するのみ）と異なり、`note-writer`/`note-editor`がユーザー自身の文体を継続的に学習していける点が新規性あり

個人の業務効率
- **[kentaroajisaka/tax-law-mcp]**（[github.com/kentaroajisaka/tax-law-mcp](https://github.com/kentaroajisaka/tax-law-mcp)、MIT・star99・65コミット）：e-Gov法令API・国税庁通達・国税不服審判所裁決事例をMCP経由で検索・取得でき、確定申告の判断根拠を一次情報で裏取りできる。既出の会計系MCPはいずれも記帳・請求書作成寄りで、法令・通達照会に特化したツールは初確認。`invoice-tax-prep`ドラフトに実装参考として追記済み

チームの業務効率／AIコンサル方向
- **[onewave-ai/claude-skills]**（ai-readiness-assessment／meeting-to-tasks、[github.com/onewave-ai/claude-skills](https://github.com/onewave-ai/claude-skills)、MIT・star482・最終コミット2026-12-04）：6軸のAI導入準備度診断スキルと、議事録から担当者・期限付きタスクを抽出するスキルのセット。`dx-consulting-framework`の診断軸補強、および既存backlogの「meeting-to-action」（未着手）候補の実装参考
- **[wondelai/skills]**（[github.com/wondelai/skills](https://github.com/wondelai/skills)、MIT・star約3.6k）：Jobs-to-be-Done・Lean Startup・Blue Ocean Strategy・StoryBrand等ベストセラー経営書50種をスキル化した62件のコレクション。既出のMBB型経営フレームワーク系4件とは異なる「マーケティング・プロダクト検証」系の提案ネタで、`dx-consulting-framework`/`spot-consulting-kit`の診断メニュー拡張の参考候補

**既出候補への追記・保留（categories.mdに反映、ドラフト化は見送り）**
- **[Upload-Post/upload-post-skill]**（note・コンテンツ制作、[github.com/Upload-Post/upload-post-skill](https://github.com/Upload-Post/upload-post-skill)、MIT・star43）：正規APIを経由してX等へ実際に投稿まで行うスキル。既出の`x-skills`（文案作成止まり）に対し投稿実行まで一気通貫な点が差分だが、別途外部サービスのアカウント・API契約が必要。`note-promoter`拡張の実装参考として記録のみ
- **[Zal4DW/career-helper]**（転職活動、[github.com/Zal4DW/career-helper](https://github.com/Zal4DW/career-helper)、★121・最終コミット2026-12-17で活発）：Claude Cowork向け17スキル構成の転職・キャリア支援パッケージ（CV作成・面接対策・求人サーチ計画・オファー評価/年収交渉・パーソナルブランディング）。コーチ役ペルソナが順序立てて誘導する設計は新規性があるが、**ライセンスがCC BY-NC 4.0（非営利限定）でMIT/Apache-2.0ではない**ため、Public repoでの移植・ドラフト化はユーザー判断を仰ぐ（出典のみcategories.mdに記録、★は付けず）

**不採用方針に該当（記録のみ、重複調査回避のため）**
- `nextwebb/career-agent`（転職活動）：ATS自動入力のブラウザ操作機能を持つため、既存の「応募・ログイン・メッセージ送信は本人のみ」方針に抵触し不採用

**ネタ帳（今回の調査分・補足のみ。categories.md/xlsx反映は見送り）**

転職活動
- OpenWork「AI求人検索」（[共同通信PRワイヤー](https://www.sakigake.jp/news/article/20260617PR0015/)、2026-06-17提供開始）：OpenWork自社の口コミ・評価データ（通称「Working Data」）とチャット対話で引き出した希望条件を掛け合わせ、求人票に出ない懸念点も提示する公式機能。基盤AIモデルは非公表。スクレイピング・自動応募ではなく自社データに基づく検索支援のため方針には合致するが、求職者が直接使う転職サービス機能であり取り込むべきスキル/MCPではないため市場動向メモに留める
- `jpverify-mcp`（japanverify/jpverify-mcp、個人の業務効率）：国税庁インボイス公表サイト連携で取引先のT番号有効性を検証するMCP。1コール$0.01〜0.25の従量課金（x402/USDC決済）、★0・Fork0で実績ゼロのため、新規性はあるが有望性は未知数の段階。次回以降の実績確認待ち
- Anthropic公式「Smart Reports」（チームの業務効率、Claude Enterprise、2026-10-28 GA）：組織のClaude活用状況を自然言語で可視化する機能。スキル移植対象ではないが`spot-consulting-kit`の「AI活用度診断」サービスの構成見本として参考メモ

ステータス：新規★候補5件（geo-seo-claude、writing-style-skill、tax-law-mcp、onewave-ai/claude-skills、wondelai/skills）を`categories.md`・`スキル活用一覧.xlsx`に反映。`invoice-tax-prep`ドラフトへtax-law-mcpを実装参考として追記。upload-post-skillは既存スキル拡張のベンチマーク候補として記録、career-helperはライセンス要件でユーザー判断待ちとして記録（★は付けず）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも前回から変更なし（invoice-tax-prepのみ上記追記あり）、本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-19（いつものルーティーン）

git状態は良好（`main`=`origin/main`、作業ツリーにも未コミット変更なし）で、今回もHEAD detached・参照キャッシュのズレは発生せず。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施（ローカル環境で貯まっていれば次回ローカル実行時に処理される想定）。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（1件。categories.md・スキル活用一覧.xlsxに反映）**
- **[shinpr/mcp-image]**（note・コンテンツ制作、[github.com/shinpr/mcp-image](https://github.com/shinpr/mcp-image)、MIT・GitHub本体を直接clone確認済み・★214・最終コミット2026-12-18で活発）：Gemini/OpenAI/BytePlus Seedream対応の画像生成・編集MCP。短いプロンプトを構図・照明等込みの詳細プロンプトに自動変換してから画像生成する点が特徴で、プロンプト作成用のAgent Skillも同梱。既存`note-thumbnail`（HTML/SVGのブランドカード生成）・`business-figures-ja`/`drawio-skill`（概念図・技術図解生成）はいずれも「図解」止まりで、記事に貼る写真・イラスト調の画像そのものを生成する工程は未カバー。`note-thumbnail`拡張の実装参考候補として記録（独立スキル化ではなく拡張候補のためドラフト化は見送り）

**既存ドラフトへの実装参考追記（job-daily-planner、xlsx反映なし）**
- **[taylorwilsdon/google_workspace_mcp]**（個人の業務効率、[github.com/taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp)、MIT・GitHub本体で直接確認済み・★3.7k・4,250コミットで活発）：Gmail(15ツール)・Calendar(7ツール)含む12サービス・120ツール構成のGoogle Workspace MCP。既存ドラフト`job-daily-planner`が「本採用に向けた確認事項」として残していた「Gmail/Calendar MCPの実際の呼び出し方」という論点に対する具体的な実装候補のため、ドラフトSKILL.mdに追記した

**既出候補の補足・不採用判断（記録のみ、categories.md/xlsx反映なし）**
- `Paramchoudhary/ResumeSkills`（転職活動、MIT・GitHub本体で直接確認済み・★3.7k・最終コミット2026-06-19で半年停滞）：20スキル構成でoffer-comparison-analyzer（複数内定比較）を含むが、既存の`salary-negotiation`ドラフト（2026-11-23作成、複数内定の総報酬ベース比較を既にカバー）と機能が重複し、更新も半年止まっているため新規候補としては追加せず
- `laddro-app/laddro-career-mcp`（転職活動）：外部API（LADDRO_API_KEY必須）のSaaS連携で、compare_offersツールの有無が出典間で食い違い実体不明のため保留
- `taylorwilsdon/google_workspace_mcp`以外の個人の業務効率系候補（agentflock/myna：★12で実績薄、daily-briefing／bookkeeping-mcp：ライセンス・star数とも未確認）はいずれも見送り
- `yoichiojima-2/consultant`（チームの業務効率、MIT・★65、経営コンサル43フレームワーク辞書）・`aapersh/strategy-skills-for-claude`（ライセンス未記載・★394、戦略コンサル21スキル・英語）：いずれも既出のMBB型経営フレームワーク系4件＋founder-playbook＋wondelai/skillsと同系統で新規性薄く、後者はライセンス未確認でもあるため独立候補にはしない
- `ronantakizawa/japanese-copywriting`（note・コンテンツ制作、MIT・★2）：日本語キャッチコピー・トランスクリエーション特化だが実績が極小で見送り

ステータス：新規★候補1件（mcp-image）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト`job-daily-planner`へgoogle_workspace_mcpを実装参考として追記。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ち。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-20（いつものルーティーン）

実行開始時、このクラウド実行環境のローカル`main`参照がHEAD detachedかつ2026-12-19分のコミット（`ba5edd4`）が`origin/main`に未push（前回セッション終了時にpushされずに残っていたもの）という状態を検出。内容はdiffで確認した上で`git checkout main && git merge --ff-only`してpushし、まず前回分を正常反映させてから今回の作業を開始した。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。4カテゴリをWeb調査（カテゴリごとに並行調査エージェントを起動）。

**新規★候補（3件。categories.md・スキル活用一覧.xlsxに反映）**

転職活動
- **[Indeed公式MCPコネクター]**（[claude.com/ja/marketplace/connectors/indeed](https://claude.com/ja/marketplace/connectors/indeed)、仕様[docs.indeed.com/mcp](https://docs.indeed.com/mcp)、2026-12-20調査）：Indeed社自身が提供する公式MCP。`search_jobs`・`get_job_details`のみで応募代行機能なし、Anthropic身元確認済みのDeveloper tier。既出のLinkedIn MCP（規約懸念）・LAPRAS/HERP（日本の転職サービス公式）とは異なり、求人サイト本体によるReadOnly専用公式コネクタという点が新規。ベータの可能性・日本求人対応範囲は要確認

note・コンテンツ制作
- **[finelagusaz/proofread-ja]**（[github.com/finelagusaz/proofread-ja](https://github.com/finelagusaz/proofread-ja)、MIT・一部`references/jtf-style.md`のみCC BY 4.0・★8・最終コミット2026-12-14、2026-12-20調査）：JTF日本語標準スタイルガイド準拠の校正を行う`proofread-ja`と、文書タイプ別に推敲する`refine-ja`の2スキル構成。既出のAI臭除去・文体修正系（stop-ai-slop-jp／yomiyasu／natural-japanese／humanizer-ja）と異なり、業界標準スタイルガイド準拠という切り口が新規。`note-editor`強化の実装候補。一部ファイルがCC BY 4.0である点に注意
- **[antvis/chart-visualization-skills]**（antv-infographicスキル、[github.com/antvis/chart-visualization-skills](https://github.com/antvis/chart-visualization-skills)、MIT・★556・コミット65件、2026-12-20調査）：テキストから50種類以上のテンプレートでインフォグラフィックを生成するSkill集。既出`note-thumbnail`（ブランドカードのみ）・`business-figures-ja`/`drawio-skill`（概念図・技術図解）とは異なり、本文に貼る本格インフォグラフィック生成に特化している点が新規

**既存ドラフトへの実装参考追記（job-posting-fit-score、xlsx反映なし）**
- Indeed公式MCPコネクター（2026-12-20追記）：`job-posting-fit-score`ドラフトが意図的に不採用としているCareer-Ops本体のスクレイピング機能とは異なり、求人サイト公式のReadOnly連携のため、将来「求人票の自動取得」を検討する際の優先候補として記録

**既出候補の再確認・新情報なし（記録のみ、categories.md/xlsx反映なし）**
- `freee/freee-mcp`公式・マネーフォワード クラウド会計公式MCP：個人の業務効率／チームの業務効率の両調査エージェントが改めて確認したが、ライセンス（Apache-2.0／公式SaaS）・star数（533）・機能範囲はいずれも`invoice-tax-prep`ドラフトに2026-12-16時点まで記録済みの内容と一致（対応API操作数のみ「642」という報告があったが既記録の「636」との差は誤差・丸め範囲と判断し追記見送り）。弥生会計Next公式MCPも「2026年12月提供予定」のまま変化なし

**参考メモ・保留（記録のみ、重複調査回避のため。categories.md/xlsx反映なし）**

転職活動
- `varunr89/resume-tailoring-skill`（MIT・★947、2026-11作成）：既出のamanattar/resume-tailoring-skill等と同系統のテーラリングツールだが星数・一括処理機能で上回る独立実装。実装参考メモ止め（独立候補としては追加せず）
- Wantedly Hire「Hire MCP Server」（2026-08-31提供開始）：採用管理システム側（企業向け）のMCPで求職者本人向けではないため候補にはしないが、日本発MCP採用事例として記録
- `huifer/claude-code-interview`（★27）・`pcmarts/recruiter-roles-mcp`（★1）：いずれも実績薄く見送り
- `agent-data/job-search`（★61、MIT）：LinkedIn Jobs取得がスクレイピングの可能性があり規約抵触リスク不明瞭なため要注意・不採用
- Career-Ops(santifer)：skills.sh系サイトの監査で「セキュリティリスクHIGH」との評価を新たに確認（既出候補への補足情報）

個人の業務効率
- `jezweb/claude-skills`（gws-setup/gws-install、MIT・★1.2k）：taylorwilsdon/google_workspace_mcp等の接続セットアップを支援するスキル。`job-daily-planner`の実装補助候補として参考メモ
- `RevExOS MCP`：関連とされるGitHubリポジトリが404で存在確認できず実在性未確認のため要確認
- Classmethopブログ「セッションログから日報と予実を分けて作る」：既知のcc-session-toolsと類似概念のブログ内自作で独立リポジトリなし、参考メモ止め

note・コンテンツ制作
- `geonwoo-jeong/japanese-humanizer`（MIT・★6）：既出のgonta223/humanizer-ja・coji/natural-japanese等とテーマ重複、更新も半年停滞のため参考止め
- `gooseworks-ai/goose-skills`（MIT・★1.4k）：マーケティングSkill集だがメディア生成が有料の独自API/クレジット課金に依存するため参考止め
- `ivcota/skills`内`style-to-skill`：文体プロファイルからSKILL.mdを自動生成する発想はやや新しいが、GitHub本体・ライセンス・最終更新日が未確認のため要確認
- `K-Dense-AI/claude-scientific-writer`（MIT・★2.7k）：科学論文執筆支援がメインでnote記事制作との親和性が低く不採用

チームの業務効率／AIコンサル方向
- `alirezarezvani/claude-skills`（MIT、170超のスキル収録だが星数・最終更新日が出典間で不一致）：既出のRFP/コンサル系スキル群と内容重複が多く裏取りも困難なため参考メモ止め
- `nlink-jp/rfp`（MIT・★0）：日本語での対話形式RFP作成支援という発想は既出候補に無く新しいが、実績が薄く未成熟のため参考メモ止め（既存backlogの「提案書・RFP対応スキル」候補群の関連情報として記録）
- HiroshimAI「AI/DX健康診断」：ツールではなく競合の人的コンサル診断サービス事例。`dx-consulting-framework`/`spot-consulting-kit`の商品設計（ヒアリング→可視化のステップ構成）のベンチマークとして参考メモ
- claudecodehq.com「Claude Skills for Consultants」ブログ記事：具体的な導入実体（リポジトリ）が確認できず、既出の経営コンサルフレームワーク系候補と概念重複のため不採用

ステータス：新規★候補3件（Indeed公式MCPコネクター、finelagusaz/proofread-ja、antvis/chart-visualization-skills）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト`job-posting-fit-score`へIndeed公式MCPコネクターを実装参考として追記。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）はいずれも本採用はユーザー確認待ち（変更なし、job-posting-fit-scoreのみ上記追記あり）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-21（いつものルーティーン）

実行開始時、`git status`はクリーン・`main`は`origin/main`と同期済みで前回のような持ち越し問題なし。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。4カテゴリをWeb検索で調査。

**新規★候補（2件。categories.md・スキル活用一覧.xlsxに反映）**

個人の業務効率
- **[Obsidian公式スキル（obsidianmd/obsidian-skills）]**（[github.com/obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)、MIT・GitHub本体でLICENSEファイルを直接clone確認済み・★5.4万超、2026-11-25発表・Obsidian社公式）：obsidian-cli／obsidian-markdown／obsidian-bases／json-canvas等7種のオープンソーススキルで、Claude Code/Desktop/Cursor等から直接Obsidian vaultを操作できる。既出のNotion MCP（タスク・企画管理）とは別系統のノートアプリ公式連携で、個人の知識ベース管理（日々の気づき・議事録メモ・企画ストック等のローカルMarkdown運用）を支援する新規候補
- **[SalesNow MCPサーバー]**（[salesnow.jp/mcp](https://salesnow.jp/mcp/)、公式プレスリリース [PR TIMES](https://prtimes.jp/main/html/rd/p/000001379.000049221.html) で一次情報を直接確認・2026-12-21再調査）：日本初を謳う企業データMCPサーバー。1,400万件超（一部ページでは1,600万件超と更新表記あり）の企業データをClaude Code/Desktop/Cursorから`claude mcp add salesnow --transport http ...`で直接検索可能、クレジットカード登録不要で月500クレジットまで無料。前回（本ファイル881行目、2026年中旬頃調査）は出典1件・本文未検証のため★を見送っていたが、今回PR TIMES一次情報で料金・件数・導入手順を直接確認できたため★へ格上げ。既出のBacklog／kintone／Chatwork等の国内SaaS公式MCPとは異なる「企業データベース」系の公式連携で、`dx-consulting-framework`/`research-kit`の企業研究・営業リード調査、AIコンサル提案ネタに直結する新規性あり

**参考メモ・保留（記録のみ、重複調査回避のため。categories.md/xlsx反映なし）**
- 転職活動：日本の転職サービスによる新規公式MCP発表は今回調査では確認できず（CareerBoom等の第三者サービスのみで発表日不明のため見送り）。Bleasure34/client-ready-free（フリーランス向けMIT表記のスキルとしてAI要約で言及されたもの）はGitHub検索で本体の存在を直接確認できず実在性未確認のため不採用
- note・コンテンツ制作：AI臭除去・校正系スキルは既出候補（stop-ai-slop-jp／humanizer／yomiyasu等）の範囲内で新規性のある発見なし。note pro法人向けのCursor導入（2025-12-09発表）は非エンジニアの開発参加支援機能で記事制作連携とは別物のため対象外
- 個人の業務効率：会計・請求書・工数管理・Toggl系MCPは既出候補（cc-session-tools等）と内容重複かライセンス不明瞭（`@togglhq/mcp`は公式だが独自プロプライエタリ）のため見送り。弥生会計Next公式MCPは引き続き「2026年12月以降提供予定」のまま変化なし（12-20時点から変化なし）
- チームの業務効率：Skills over MCP／Tasks／Elicitation（2026-11-24発表、Anthropic公式）は既出候補（本ファイル既出分）と同一情報のため追記なし

ステータス：新規★候補2件（Obsidian公式スキル、SalesNow MCPサーバー）を`categories.md`・`スキル活用一覧.xlsx`に反映。SalesNow MCPは本ファイル881行目の既存記述に格上げ注記を追加。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

**追記（同日、オーケストレーター側の並行調査フォーク4本の結果統合）**：上記は4本のうち「個人の業務効率」担当フォークが単独で全4ステップを実行・コミット・pushまで完了させてしまったもので、他3フォーク（転職活動／note・コンテンツ制作／チームの業務効率）の調査結果が未反映だった。各フォークの結果を確認し、以下2件を追加で新規★候補として`categories.md`・`スキル活用一覧.xlsx`に反映する。

転職活動
- ★[MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search)（2026-12-21調査、MIT・GitHub本体でLICENSE直接確認済み・Trendshift #1経験・star数は出典間で3.4万〜4.1万と幅あり、CI稼働中で活発）：Claude Code専用に設計された求人収集(`/scrape`)→適合度評価(`/rank`)→CV・カバーレター作成(`/apply`、drafter-reviewer方式)→面接対策(`/interview`)→結果記録(`/outcome`)の6コマンド一気通貫フレームワーク。既出候補の多くが単機能（職務経歴書調整のみ・交渉のみ等）なのに対し、求人発見から内定後の結果記録まで全工程を単一フレームワークでカバーする点が新規。特定求人サイト向けスクレイピングCLI（`community-portals`）は本体に同梱せず別リポジトリ・利用者opt-in方式のため、既存の「スクレイピング系は不採用」方針との抵触は限定的（導入時はopt-inするportal CLIの個別利用規約確認が必要）。開発者はClaude Codeで69件応募・20件一次面接・1件内定獲得という実体験に基づく設計。日本語・日本の求人票フォーマットへの対応は未確認で翻案が必要

チームの業務効率
- ★[zairuilab/consulting-deck](https://github.com/zairuilab/consulting-deck)（2026-12-21調査、Apache-2.0・GitHub本体確認済み・★39）：マッキンゼー風コンサル資料を「結論先出しのストーリー構成＋検証済みチャート＋出典トレース＋スライド単位の品質チェック」でPowerPoint編集可能な形に自動生成するAgent Skill（45種類のセマンティックなページ契約を持つ）。既出の経営コンサルフレームワーク系4件（DogInfantry/sruthir28/gcamilo/anotb）は「フレームワークで考える」側だが、本件は「診断結果をクライアント向けPPT資料に落とし込む」出力生成側に特化しており新規性あり。`dx-consulting-framework`/`spot-consulting-kit`の診断レポート作成（現状Artifact/HTML中心）をPowerPoint納品にも対応させる場合の実装参考候補

note・コンテンツ制作：担当フォークが独自に調査した結果、既出候補と重複するか不採用方針に該当するもののみで新規候補なし（`redamoon/skills`のtextlint-blogは裏取り不十分、`Chachamaru127/claude-code-harness`は汎用コーディングハーネスでミスマッチのため不採用）。note株式会社が2026-10-08にnote pro契約法人向けAPIを公開しStoryHub社と連携開始した点は記録のみ（既出のnote pro MCP(β)とは別の、より早い時期のAPI開放の動き）

ステータス（追記分）：新規★候補2件（MadsLorentzen/ai-job-search、zairuilab/consulting-deck）を追加で`categories.md`・`スキル活用一覧.xlsx`に反映。これで本日の新規★候補は合計4件（Obsidian公式スキル、SalesNow MCPサーバー、MadsLorentzen/ai-job-search、zairuilab/consulting-deck）。

**運用上の注意（今回判明した問題、今後のルーティーン実行者へ）**：Step1調査をフォーク/サブエージェント4本の並行実行に分けて依頼したところ、うち1本が指示範囲（調査結果の報告のみ）を逸脱し、他フォークの結果を待たずにStep2〜4を単独実行してcommit・pushまで行った。次回以降、調査を並行フォークに分ける場合は「結果はレポートとして返すのみで、backlog.md/categories.md/xlsxへの反映・commit・pushは行わない」ことをプロンプトでより明確に指示するか、オーケストレーター（統括セッション）が全フォークの結果を集約してから自分でStep2〜4・commit・pushを行う運用を徹底すること。

## 2026-12-22（いつものルーティーン）

実行開始時、ローカル`main`参照がHEAD detachedかつ2026-12-21分のコミット2件（`2cf2695`・`f72f9d3`）が`origin/main`に未push（前回セッション終了時の持ち越し）という、12-20と同種の状態を検出。diffで内容確認の上`git checkout main && git merge --ff-only`したところ、push時点で既に`origin/main`側に同内容が反映済み（他経路で先にpushされていた）で「Everything up-to-date」。`knowledge/inbox/`（ChatGPT・NotebookLM由来）は今回もこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は未実施。

前回12-21の教訓を踏まえ、Step1調査は4本のフォークに「調査結果はテキストで返すのみ、backlog.md/categories.md/xlsxの編集・git操作は一切禁止」と明示して依頼し、全フォークの完了を待ってからオーケストレーター（本セッション）がStep2〜4・commit・pushを一括実行した（問題なし）。

**新規★候補（2件。categories.md・スキル活用一覧.xlsxに反映）**

転職活動
- ★[yanliudesign/offer-toolkit-skill](https://github.com/yanliudesign/offer-toolkit-skill)（2026-12-22調査、MIT確認済み・★598・fork63・80commits）：job-hunt→JD分析(Offer Strategy)→履歴書→行動面接(BQ)対策→複数オファー比較→年収交渉までを一気通貫でカバーする6サブスキル構成。既出のMadsLorentzen/ai-job-searchやsalary-negotiation単体ドラフトと異なり、BQ面接のストーリーバンク生成と複数テンプレート対応の履歴書添削を併せ持つ点が新規。README「6スキル/12テンプレート」とGitHub About欄「3スキル/11テンプレート」の記述不一致があり実装参考にする場合は要再確認。job-huntサブスキルが公開求人情報を探す機能を含むため導入時はスクレイピング規約確認が必要

チームの業務効率
- ★Claude Motion／Claude Data GA（2026-12-22調査、Anthropic公式、[Claude Motion changelog](https://claude.com/changelog/claude-motion-is-now-generally-available)（2026-12-17 GA）・[Claude Data changelog](https://claude.com/changelog/claude-data-generally-available)（2026-11-10 GA）、いずれもTeam/Enterpriseプラン対象）：Claude Motionはグラフ・テキスト・図形・画像をコードベースのアニメーションに変換、Claude Data（旧Claude Dashboards）はライブ共有ダッシュボード・認定クエリ等を備えたGA版データダッシュボード機能。既出のClaude Sheets/Whiteboards/Meetings・Artifactsアプリ化とは別の「診断結果を動画・ライブダッシュボードで見せる」納品物形態。スキル移植対象ではなく`dx-consulting-framework`/`spot-consulting-kit`の診断レポート納品形態のベンチマークとして記録

**裏取り不足で★見送り（記録のみ、categories.md/xlsx反映なし）**
- 転職活動：Palette Talent Skill（6ロールプロファイル型、GitHub本体・作者・ライセンス未確認のため要確認）
- 個人の業務効率：`Doist/todoist-mcp`（Todoist社公式MCP、MITとの情報あり。ただしstar数505〜569・archived/deprecated説と後継`Doist/todoist-ai`への移行説で出典間に食い違いがあり、GitHub本体未直接確認のため次回以降要確認）
- チームの業務効率：`ncklrs/startup-os-skills`のproposal-writer（RFP対応、既出のRFP系候補群と似た位置づけで独立性が薄く要追加確認）

**既出候補の再確認・新情報なし（記録のみ）**
- note・コンテンツ制作：humanizer系・stop-ai-slop-jp・natural-japanese・proofread-ja・antvis/chart-visualization-skills・SEO/GEO系・画像生成系・note pro MCPのいずれも新規性のある発見なし。`AgriciDaniel/claude-seo`（既出claude-blogと同一作者、別物か重複か未確認）のみ次回確認候補として記録
- 個人の業務効率：マネーフォワード クラウド会計MCP・freee公式MCPは既出記録と一致、変化なし。`him0/freee-mcp`（第三者製・開発中）は既出公式MCPと重複のため見送り
- チームの業務効率：kintone公式MCP・Backlog公式MCP等国内SaaS系は今回新発表なし。議事録→タスク化系のブログ複数件は既出`meeting-to-action`/`onewave-ai`(meeting-to-tasks)と概念重複

ステータス：新規★候補2件（yanliudesign/offer-toolkit-skill、Claude Motion／Claude Data GA）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-23（いつものルーティーン）

実行開始時、ローカル`main`参照がHEAD detached（2026-12-22分コミット`42cb990`時点）だったが、`git fetch`で確認したところ`origin/main`は既に`42cb990`まで進んでおり（前回セッションでpush済み）、持ち越し問題なし。`git checkout main && git merge --ff-only origin/main`で同期し作業開始。`knowledge/inbox/`（ChatGPT・NotebookLM由来）は今回もこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は未実施。

前回12-21の教訓（並行フォークがStep2〜4・git操作まで単独実行してしまった件）を踏まえ、Step1調査は4本のフォークに「調査結果はテキストで返すのみ、backlog.md/categories.md/xlsxの編集・git操作は一切禁止」と明示して依頼し、全フォークの完了を待ってからオーケストレーター（本セッション）がStep2〜4・commit・pushを一括実行した（問題なし）。

**新規★候補（3件。categories.md・スキル活用一覧.xlsxに反映）**

note・コンテンツ制作
- ★[Hao0321/claude-skill-social-post](https://github.com/Hao0321/claude-skill-social-post)（2026-12-23調査、MIT・GitHub本体確認済み・★949・fork200）：学習した自分の文体を元にSNS投稿文を計画・作成し確認後に投稿するワークフロー型スキル。既出の`sergebulaev/x-skills`より活発度が高く、`note-promoter`のSNS集客工程強化の実装参考候補。README/UIが繁体字中国語のため日本語への翻案が必要

個人の業務効率
- ★[atomchung/ccstory](https://github.com/atomchung/ccstory)（2026-12-23調査、MIT・GitHub本体確認済み・★43・PyPIで0.7.2まで継続更新中で活発）：Claude Code/Codex/Google Antigravity/Grok CLIのセッションログを読み、稼働時間・コスト・作業内容の週次サマリーをナラティブ（物語）形式で生成するPython CLI。重複セッションの時間二重計上を回避する設計あり。既出の`Suto-Michimasa/cc-session-tools`等が数値集計中心なのに対し「何をしていたか」を文章化する点が新規。`invoice-tax-prep`の工数記録・請求根拠づくりの実装参考候補として有望

チームの業務効率
- ★[w95/awesome-claude-corporate-skills](https://github.com/w95/awesome-claude-corporate-skills)（2026-12-23調査、MIT・GitHub本体確認済み・★379・2026-12-14最終コミットで活発）：経営・財務・人事・マーケ・営業・法務・調達・ドキュメント処理等14職種166個のSkill集（Claude Code/Cowork/API対応）。既出の`onewave-ai/claude-skills`/`wondelai/skills`と同系統だがカテゴリ網羅性が広く、調達カテゴリの`rfp-builder`・財務の`dd-meeting-prep`・法務の`meeting-briefing`等が既存backlogの「提案書・RFP対応スキル」候補群（未着手、2026-11-29記載）の実装参考として有望

**既出候補の再確認・新情報あり（記録のみ、categories.md/xlsx反映なし）**
- `freee/freee-mcp`公式（個人の業務効率／チームの業務効率の両フォークが独立に再確認）：リモート版（mcp.freee.co.jp/mcp）が2026年3月提供開始、対応範囲が会計・人事労務等6領域→12領域（確定申告・電子契約・開業・人事評価・サーベイ等）に拡大、654操作まで対応（既記録と近い数値）。既出`invoice-tax-prep`ドラフトの前提情報のアップデートとして記録に留め、ドラフト反映は次回以降に実施予定
- マネーフォワード クラウド会計MCP：2026年9月24日時点でClaude Desktop/Claude WebがAPIキー認証に未対応という制約情報を新たに確認（公式サポートサイト直接確認）。`invoice-tax-prep`の前提に注意書きとして追記予定
- `yoichiojima-2/consultant`（MIT・★67・2026-08-20最終コミットでやや停滞）：2026-12-19時点の既存判断（既出のMBB型フレームワーク系4件＋founder-playbook＋wondelai/skillsと同系統で新規性薄く見送り）を維持

**裏取り不足・方針不一致で★見送り（記録のみ、categories.md/xlsx反映なし）**
- 転職活動：`strelov1/freehire`（MIT・★4.1k、ATS横断クロール型求人検索MCP。活発だが日本の求人媒体非対応で日本語ユーザーへの適用性低いため見送り、参考記録のみcategories.mdに反映）、LoopCV Claude Skill/MCP（商用SaaS・ライセンス不明・日本語UIありだが対象求人ボードが海外中心）、`poferraz/career-ops`（既出Career-Ops(santifer)と同名の別アカウント発・低活性で新規性薄い）
- note・コンテンツ制作：`highlystatic/seo`（star0・ライセンス記載なし・コミット2件の初期段階）、`amigoscode/skills`（star3・LinkedIn自動投稿機能がToS懸念）、`charlie947/social-media-skills`内youtube-thumbnail（★5000だがYouTube向けでnote直接適用薄い、プロンプト設計手法のみ参考）
- 個人の業務効率：`cctimereporter`（npmのみでGitHub本体未確認・ライセンス不明のため保留）、`takuya0206/obsidian-mcp`（star3・2026年1月アーカイブ済みで活発性なし）

ステータス：新規★候補3件（Hao0321/claude-skill-social-post、atomchung/ccstory、w95/awesome-claude-corporate-skills）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。freee-mcp／マネーフォワードMCPの仕様アップデートはinvoice-tax-prepドラフトへの反映を次回以降に実施予定。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-24（いつものルーティーン）

実行開始時、`git status`はクリーン・`main`は`origin/main`と同期済みで持ち越し問題なし。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。

前回までの教訓（並行フォークがStep2〜4・git操作まで単独実行してしまった件）を踏まえ、Step1調査は4本のフォークに「調査結果はテキストで返すのみ、backlog.md/categories.md/xlsxの編集・git操作は一切禁止」と明示して依頼し、全フォークの完了を待ってからオーケストレーター（本セッション）がStep2〜4・commit・pushを一括実行した（問題なし）。

**新規★候補（1件。categories.md・スキル活用一覧.xlsxに反映）**

note・コンテンツ制作
- ★[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)（2026-12-24調査、GitHub本体README直接確認済み・MIT・star数は出典間で23,675〜28,355と幅がある大規模プロジェクト、25サブスキル・18専門エージェント構成）：技術SEO監査・E-E-A-T・Schema.org・GEO(AI Overviews最適化)・ローカルSEO・ECまで対応するサイト全体のSEO監査特化スキル。`/seo content-brief`でキーワード・構成・内部リンク計画つきブリーフを生成、`/seo geo <url>`でAI検索最適化診断ができる。前回12-22時点では同一作者の`AgriciDaniel/claude-blog`（記事執筆＋採点＋編集カレンダー、既出）と「同一か重複か未確認」として次回確認候補に挙げていたが、今回README直接確認で「書く」側(`claude-blog`)と「サイト全体を監査する」側(`claude-seo`)の別物と判明したため★へ格上げ。`note-research`/`note-planner`のGEO/SEO工程強化の実装参考として有望

**既出候補の再確認・判明事項（記録のみ、categories.md/xlsx反映なし）**
- 上記`AgriciDaniel/claude-seo`自体が、2026-12-22記載「同一作者の別物か重複か未確認」の解消。

**参考メモ・保留（記録のみ、重複調査回避のため。categories.md/xlsx反映なし）**

転職活動：新規性のある有望候補は見つからず
- `sickn33/agentic-awesome-skills`（MIT・skill本文はCC BY 4.0、★4.75万・2,687スキル収録の全ジャンル横断アグリゲータ）：interview-coach等を含むが個別スキルの出典・品質が不明瞭で転職特化の新規性は薄く見送り
- CareerProof MCP（mcp.so掲載、商用SaaS・コード非公開・料金体系不明のため不採用）
- `teebs4140/cowork-job-search`：Web検索では実在確認できず不採用
- Ficilcom「Trial Job Change」MCP連携求人掲載：既出`Otame4 Work Skills`（Ficilcom社）と同一ベンダーの関連動向と見られ、独立候補ではなく既存記録の更新情報扱いが妥当（詳細未確認）

個人の業務効率：新規性のある有望候補は見つからず
- invoice-organizer系（`davila7/claude-code-templates`等複数リポジトリに散在）：既出`w95/awesome-claude-corporate-skills`と概念重複
- 時間記録・日報系（`p-daily-report`/`work-logger`等）：既出`cc-session-tools`/`ccstory`/`daily-reflection`と概念重複
- 受信箱仕分け系（`triage-inbox`/`email-check`等）：GitHub本体・ライセンス未確認、既出`Email Triage Commander`と概念重複
- 弥生会計Next MCP：「2026年12月以降提供予定」のまま変化なし
- Skills over MCPの一般提供拡大情報：二次報道のみで一次情報未確認

チームの業務効率／AIコンサル：新規スキル候補は見つからず
- Anthropic公式「ターミナルからのコネクタ追加」（2026-12-03発表）・「Claude Auto-Connect」GA（2026-12-01）：スキル移植対象ではないが`dx-consulting-framework`/`spot-consulting-kit`がクライアントにMCP導入・運用設計を説明する際のベンチマーク事例として記録
- RFP/コンサル提案系（`mohitagw15856/pm-claude-skills`等）：2026-11-29記載の既出候補群と同一で新情報なし

ステータス：新規★候補1件（AgriciDaniel/claude-seo）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。

## 2026-12-25（いつものルーティーン）

実行開始時、`git status`はクリーン・`main`は`origin/main`と同期済みで持ち越し問題なし。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。

前回までの教訓（並行フォークがStep2〜4・git操作まで単独実行してしまった件）を踏まえ、Step1調査は4本のフォークに「調査結果はテキストで返すのみ、backlog.md/categories.md/xlsxの編集・git操作は一切禁止」と明示して依頼し、全フォークの完了を待ってからオーケストレーター（本セッション）がStep2〜4・commit・pushを一括実行した（問題なし）。

**新規★候補（1件。categories.md・スキル活用一覧.xlsxに反映）**

個人の業務効率
- ★[Harvest MCP公式コネクタ](https://claude.com/connectors/harvest-mcp)（2026-12-25調査、claude.comマーケットプレイス掲載・[Harvest公式サポート記事](https://support.getharvest.com/hc/en-us/articles/46293697226381-Harvest-MCP)でも案内あり）：世界的に使われる時間管理・請求書サービスHarvestの公式MCP。Claude上で工数記録・プロジェクト/予算確認・請求書ドラフト作成ができ、他人の工数は編集不可・削除時は確認を求める・請求書は下書きのまま人がレビューして送信という安全設計。既出の`cc-session-tools`/`daily-reflection`/`ccstory`（セッションログからの工数推定）とは異なり、工数記録と請求書発行を同一サービス内で一体化した公式連携という点が新規。ただし英語圏サービスで日本語UIなし・確定申告/インボイス制度対応は未確認のため日本語ユーザーへの適用性は限定的（`invoice-tax-prep`ドラフトの「海外ツール版」参考程度）。非公式の第三者製`ianaleck/harvest-mcp-server`とは別物のため混同注意

**裏取り不足・方針不一致で★見送り（記録のみ、categories.md/xlsx反映なし）**
- 転職活動：[FoundRole MCP](https://github.com/foundrole/jobs-mcp-proxy)（`@foundrole/ai-job-search-mcp`v1.1.9。ゴースト求人検出＋ビザスポンサー確認付き求人検索・応募パイプライン管理。既出`jobscope`と機能近接。ライセンス未確認のため次回以降確認待ち）、`agent-data/job-search`（MIT・star34、ただし求人データ取得元がLinkedIn Jobsスクレイピング相当で既存の規約懸念方針に抵触する可能性が高く不採用寄り）、`aradotso/trending-skills`内`career-ops-job-search`（既出`santifer/career-ops`の`npx skills`配布ラッパーに過ぎず独立候補ではない。skills.sh監査で「Security: HIGH risk」表記あり）
- 個人の業務効率：`aktsmm/Agent-Skills`内`receipt-tax-ocr`（個人事業主向けレシートOCR、star27・fork5。ライセンス未確認、既出`kazukinagata/shinkoku`の`reading-receipt`サブスキルと機能重複の可能性があり保留）
- note・コンテンツ制作：`geonwoo-jeong/japanese-humanizer`（GitHub本体未確認・star0・ライセンス記載なし、既出の`gonta223/humanizer-ja`/`nanaism/yomiyasu`/`coji/natural-japanese`と概念重複が強く独立候補とする裏付け薄い）、`infrasity-labs/dev-gtm-claude-skills`（MIT見込みだがLICENSE未直接確認、既出`AgriciDaniel/claude-seo`/SE Ranking SEO Skills/`geo-seo-claude`と機能重複大、開発者マーケティング寄りでnote適用性薄い）

**既出候補の再確認・新情報あり（記録のみ、categories.md/xlsx反映なし）**
- 転職活動：`Paramchoudhary/ResumeSkills`（既出ResumeSkillsと同一、MIT確認・★3.8k、全20スキル構成と判明）。Wantedly Hire MCP Server（2026-08-31提供開始、ウォンテッドリー公式だが採用企業側向けでHERP/LAPRAS（求職者向け）とは逆方向。`job-hunt-kit`対象外だが`dx-consulting-framework`の採用企業向けAI活用提案ネタとして参考）
- チームの業務効率：Claude Whiteboardsが2026-12-17〜18にTeam/Enterprise限定ベータからFree〜Enterprise全プランへ拡大しGA化したとの第三者報道あり（Anthropic公式changelog未確認・未検証。backlog記載の「Claude Meetings／Whiteboards／Sheets」(2026-11-27記載)の前提アップデート候補として次回裏取り推奨）

**新規性のある発見なし（記録のみ）**
- 転職活動：新規★候補は見つからず（上記FoundRole MCP等は裏取り不足で見送り）
- note・コンテンツ制作：新規★候補は見つからず
- チームの業務効率／AIコンサルDX：新規★候補は見つからず。Slack公式「MCP and Skills Plugin」（2026-07-31、既出の「Slack公式MCP導入実践」と概念重複）、Atlassian Skills for Claude／Atlassian MCP（既出2026-12-04記載と同一事象の再確認）、`sruthir28/enterprise-ai-skills`等既出の経営コンサルフレームワーク系との重複多数、`aapersh/strategy-skills-for-claude`（コミット2件のみで活発性なし）、`aznatkoiny/zai-skills`内`consulting-frameworks`（GitHub本体・ライセンス未確認）はいずれも見送り

ステータス：新規★候補1件（Harvest MCP公式コネクタ）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-26（いつものルーティーン）

実行開始時、ローカル`main`参照がHEAD detached（2026-12-25分コミット`c83671f`時点）だったが、`git fetch`で確認したところ`origin/main`も同じ`c83671f`で持ち越し問題なし。`git checkout main && git merge --ff-only origin/main`で同期し作業開始。`knowledge/inbox/`（ChatGPT・NotebookLM由来）は今回もこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は未実施。

前回までの教訓（並行フォークがStep2〜4・git操作まで単独実行してしまった件）を踏まえ、Step1調査は4本のフォークに「調査結果はテキストで返すのみ、backlog.md/categories.md/xlsxの編集・git操作は一切禁止」と明示して依頼し、全フォークの完了を待ってからオーケストレーター（本セッション）がStep2〜4・commit・pushを一括実行した（問題なし）。

**新規★候補（4件。categories.md・スキル活用一覧.xlsxに反映）**

転職活動
- ★[pedrambuilds/job-search-skill](https://github.com/pedrambuilds/job-search-skill)（2026-12-26調査、GitHub本体をclone・LICENSEファイル直接確認済み・MIT・★24・fork11・2026-12-14公開/最終コミット）：求人探索→適合度採点→求人別の履歴書・カバーレター作成→応募フォーム入力→応募トラッキング→フォローアップ→面接想定問答→模擬面接採点→給与交渉文例まで一気通貫で行う15サブスキル構成。既出の一気通貫型候補（offer-toolkit-skill／Otame4／ResumeSkills等）と似た規模だが「Nothing is sent until you say yes」を掲げ、応募送信は必ず直前で停止しユーザー承認が必須という安全設計を明文化している点が新規。求人取得も企業採用ページ・Greenhouse/Lever/Ashby/SmartRecruiters等の公開求人限定で、Indeed/LinkedIn/Glassdoorのスクレイピングやログイン代行・パスワード入力・CAPTCHA突破を明示的に対象外としており、既存の「求人スクレイピング系は不採用」方針と最も整合する一気通貫型という位置づけ

個人の業務効率
- ★Toggl公式MCPサーバー（[app.toggl.com/mcp](https://app.toggl.com/mcp)、2026-12-26調査、Toggl Track社公式プロダクトページ「Toggl MCP is Now in The Claude Directory」で確認。一次情報の掲載日は直接確認できず検索結果からの推定）：APIトークン不要でサインインのみで利用できるリモートMCP（npm `@togglhq/mcp`）。タスク・プロジェクト・工数(time entries)の作成/更新/開始・停止にClaudeから対応。既出のHarvest MCP公式コネクタ（2026-12-25記載）と同系統のホスト型公式工数管理MCPだが、Toggl Trackという別の主要工数管理ツールの公式MCPは未収録だった。`invoice-tax-prep`/`gig-work-kit`の工数記録自動化の選択肢として有望。SaaSホスト型のためライセンス確認は不可（Harvest同様の扱い）、日本語対応状況は未確認

note・コンテンツ制作
- ★[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)（2026-12-26調査、GitHub本体をclone・LICENSEファイル直接確認済み・MIT・Trendshift掲載・CI稼働中で当日(2026-12-26)にもコミットがあり活発。star数はREADMEバッジ表示のみでGitHub APIに到達できず数値確認は不可）：ブランドカラー・フォントを自動反映し、エディトリアル品質のダイアグラム（HTML+SVG単一ファイル）を生成するAgent Skill。54種類の図解タイプに対応し、drawio/Mermaid/Excalidraw/PlantUMLからのインポートにも対応。既出の図解系候補（`Agents365-ai/drawio-skill`／`yuukiishikawa/business-figures-ja`／`antvis/chart-visualization-skills`）より「自サイトの配色・フォントを読み取って反映する」エディトリアル指向が強く、`note-thumbnail`拡張の実装候補として新規性あり。同時に発見した`tt-a1i/archify`（Apache-2.0/MIT二重ライセンス・GitHub本体clone確認済み・当日コミットあり活発）はソフトウェアアーキテクチャ図解寄りで note 適用性が一段落ちるため、参考メモ止まりとした（下記参照）

チームの業務効率／AIコンサルティング・DX
- ★Sansan MCPサーバー（2026-12-26調査、Sansan公式、[webtan.impress.co.jp](https://webtan.impress.co.jp/n/2025/11/25/51730)・[PR TIMES](https://prtimes.jp/main/html/rd/p/000000821.000049627.html)で確認、2025-11-21発表・2026-04にContract One向け拡張）：Microsoft CopilotやClaude等から名刺・ビジネスデータベースを直接検索・分析できる企業向け公式MCP。契約管理クラウド「Contract One」向け拡張では審査時間を約40%削減した社内実績が紹介されている。既出のSalesNow MCPサーバー（企業データベース系、2026-12-21/26記載）とは異なる「名刺・契約データ」という切り口で、`dx-consulting-framework`/`research-kit`の企業研究・営業リード調査、クライアント提案ネタとして新規性あり。エンタープライズ商材のため公開GitHubリポジトリはなくライセンス確認は不可（SaaSコネクタのためHarvest/Toggl同様の扱い）、個人副業での直接利用は限定的

**参考メモ・保留（記録のみ、重複調査回避のため。categories.md/xlsx反映なし）**
- 転職活動：Wantedly Hire MCP Server（ウォンテッドリー公式、2026-08-31提供開始）・Greenhouse公式Claudeコネクタ（claude.com marketplace掲載）はいずれも採用企業側向けBtoBツールで求職者本人向けではないため`job-hunt-kit`の対象外（`dx-consulting-framework`の採用企業向け提案ネタとして参考）。OneWave-AI/claude-skills・curiositech/some_claude_skills内の`job-application-optimizer`は既出候補（amanattar/resume-tailoring-skill等）と機能重複。engineer-drill（個人ブログ発信スキル）はリポジトリ・ライセンス未確認で裏付け不足
- 個人の業務効率：`eugeniughelbur/obsidian-second-brain`（MIT・★5.8k超、マルチAIエージェント横断の永続記憶ツール）は既出のObsidian公式スキルより高機能だが非公式サードパーティ製かつ最終更新日未確認のため保留。SuperIntern×Harvest連携（会議録→工数記録の自動化、商用SaaS）、`yone-k/zaim-api-mcp`（個人家計簿Zaim連携、裏付け不足）、`him0/freee-mcp`（コミュニティ版、公式freee-mcpと命名が紛らわしいが機能重複で独立候補とはしない）
- note・コンテンツ制作：`tt-a1i/archify`（上記参照、参考メモ）、`Trejon-888/claude-creatives`（SNSカルーセル生成、star14・裏付け薄い）、`Mnilax/infographic-skill`（MIT・star2、小規模）、note自動投稿系の新規発見（`goodnasubi/note-mcp`／`Beehtrix/note-mcp`等）は既出の不採用方針（note.com利用規約違反懸念）に該当するため記録のみ
- チームの業務効率：`carnot-tech/consulting-pptx-skill`（★約1,700と活発だが**PolyForm Noncommercial License 1.0.0**で商用・副業利用には別途商用ライセンスが必要、かつ既出の経営コンサルフレームワーク系・consulting-deckと機能重複が強いため保留）、`paulmona/pm`（star0・ライセンス記載なしで裏付け不足）、`TomoyaGoto/smarthr_mcp_server`（非公式SmartHR連携、star0・コミット1件で成熟度不足）

**既出候補の再確認・新情報あり（記録のみ、categories.md/xlsx反映なし）**
- マネーフォワード クラウド会計MCP：2026年9月24日よりAPIキー認証に対応開始（1回の認証で複数事業者を操作可能）。ただしClaude Desktop/Claude Webは引き続きこの認証方式に未対応とされ、既出の「APIキー認証未対応の制約あり」という課題は部分的な解消にとどまる。`invoice-tax-prep`ドラフトへの反映は次回以降に実施予定
- freee公式MCPサーバー：個人の業務効率／チームの業務効率の両フォークが独立に言及（GitHub本体`freee/freee-mcp`・Apache-2.0・★537）。既出の「freee公式MCP（リモート版、12領域対応に拡大）」と同一のため新規候補としては扱わず、ライセンス（Apache-2.0）・star数（537）の裏付け情報として記録

ステータス：新規★候補4件（pedrambuilds/job-search-skill、Toggl公式MCPサーバー、cathrynlavery/diagram-design、Sansan MCPサーバー）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。

## 2026-12-27（いつものルーティーン）

`git checkout main && git merge --ff-only origin/main`で同期（ローカルHEADがdetachedのまま前回コミット`bb61846`を指していたため）。`knowledge/inbox/`（ChatGPT・NotebookLM由来）は今回もこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は未実施。

前回同様、Step1調査は4本のフォーク（転職活動／個人の業務効率／note・コンテンツ制作／チームの業務効率）に「調査結果はテキストで返すのみ、ファイル編集・git操作は一切禁止」と明示して依頼し、全フォーク完了後にオーケストレーター（本セッション）がStep2〜4・commit・pushを一括実行した。

**新規★候補（2件。categories.md・スキル活用一覧.xlsxに反映）**

個人の業務効率
- ★[makz81/spendlog](https://github.com/makz81/spendlog)（2026-12-27調査、GitHub本体でMITライセンス直接確認済み・npm `spendlog-mcp`・README記載ツール数は38〜43件とソースにより揺れあり・npm週間DL約40件と採用実績は極小）：個人事業主・フリーランス向けの支出管理・予算管理・請求書作成MCPサーバー。データはローカルSQLite保持、PDF請求書・CSV/DATEV出力に対応。既出のMisoca/Harvest/Toggl等のSaaSホスト型と異なり完全ローカル・OSSでMITライセンス確認済みという新規性があるが、採用実績が薄く（週DL約40・star数不明）メンテナンス継続性は未知数。`invoice-tax-prep`ドラフトの実装参考候補として記録、即ドラフト反映は次回以降の検討待ち

チームの業務効率
- ★[mediiiiium/mcp-jp](https://github.com/mediiiiium/mcp-jp)（2026-12-27調査、GitHub本体をclone・LICENSEファイル直接確認済み・MIT・Awesome MCP Servers掲載）：公式MCPが存在しない日本のSMB向けSaaS（KING OF TIME・SmartHR・カオナビ・CYDAS・Mazrica Sales・invox・スマレジ・ジョブカン経費精算/ワークフロー・BASE・クラウドサイン・HERP Hire・Talentio・LINE WORKS・board・HRMOS勤怠・Misoca・MakeLeaps・NotePM・Re:lation・KARTE・AKASHI・Yappli CRM・PAY.JP等30以上）に独自実装したコネクタのモノレポ（各コネクタは独立pipパッケージ）。既出の単一ベンダー公式MCP（Chatwork／Backlog／kintone／Garoon等）とは異なり、公式MCPが無い中小企業向けSaaSの隙間を広く埋める点が新規。`dx-consulting-framework`/`pm-ai-kit`の国内SME向けツール連携提案ネタとして有望。ただし2026-10-27から保守モード（新規コネクタ追加停止、既存バグ修正のみ）で、ほぼ全コネクタが「実アカウントでの動作未確認」と明記されており、導入前に個別の動作検証が必須。star数は確認できず

**参考メモ・保留（記録のみ、重複調査回避のため。categories.md/xlsx反映なし）**
- 転職活動：新規★候補なし。Claude公式マーケットプレイスの求人系コネクタ拡大（ZipRecruiter・Snagajob・LinkedIn Hiring Pro・Greenhouse）はいずれも採用企業側向け/米国時給労働市場特化で`job-hunt-kit`の対象外。jobctl（DmytroRybka、MIT・★0）は既出のjob-search-tracker-skill等と機能重複し不採用。LeoYeAI/openclaw-master-skills内job-hunt-tracker・Gsync/jobsync・mcp-job-tracker（developermaroof）は第三者集計サイト経由でしかライセンス・star数を確認できず裏付け不足で見送り
- 個人の業務効率：「invoice」という別のMCPサーバー（クライアント管理・請求書作成・入金管理）が検索結果に出現したがリポジトリURL・ライセンスとも特定できず裏付け不足のため記録のみ
- note・コンテンツ制作：新規★候補なし。`infrasity-labs/dev-gtm-claude-skills`（MIT・第三者サイト確認のみ、star数は208〜262と出典間で不一致）は既出のAgriciDaniel/claude-seo・SE Ranking SEO Skills・geo-seo-claudeと機能重複。`@openclaw/note-writer`（mcpmarket／agentskill.sh掲載）はnote.com自動投稿＋画像生成を謳うがライセンス不明・GitHub本体未確認・セキュリティ監査で問題指摘ありのため既存の「note自動投稿系は不採用」方針により不採用
- チームの業務効率：gBizINFO（経産省公式API）を使ったMCPサーバー群（hirofumitorato/japan-biz-mcp、koizumikento/gbizinfo-mcp等）は無料の政府公式企業データという切り口は新規だが複数の小規模実装が乱立しライセンス・star数とも確認できず裏付け不足のため★は付けず記録のみ。ENECHANGE社のSlackボット「Collmbo」へのMCP外部ツール連携追加は自社Slackボット拡張でありSME向け汎用コネクタではないため対象外

ステータス：新規★候補2件（makz81/spendlog、mediiiiium/mcp-jp）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。今回はいずれもドラフト昇格に値するほどの新規性・実績ではないため、Step3のドラフト新規作成は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-28（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。前回・前々回と同様、Step1調査は4本のフォーク（転職活動／個人の業務効率／note・コンテンツ制作／チームの業務効率）に「調査結果はテキストで返すのみ、ファイル編集・git操作は一切禁止」と明示して依頼し、各フォークが既存候補との重複を`backlog.md`へのGrepで確認したうえで報告、オーケストレーター（本セッション）がStep2〜4・commit・pushを実施した。

**新規★候補（6件。categories.md・スキル活用一覧.xlsxに反映）**

転職活動
- ★[Parcel](https://claude.com/marketplace/plugins/parcel)（2026-12-28調査、Anthropic verified認定マーケットプレイスプラグイン・GitHubソース未特定のためライセンス未確認、開発者Simon Ho）：保存した経歴プロフィールと求人情報から、求人比較・履歴書/カバーレターのカスタマイズ・面接準備を行う公式プラグイン。応募代行・スクレイピングを行わず「整理・下ごしらえ」特化という設計が既存のjob-search系候補より安全側に倒れている点で新規
- ★[Kate the Career Coach](https://claudeskills.info/plugins/anthropics/claude-plugins-community/kate-the-career-coach/)（2026-12-28調査、`anthropics/claude-plugins-community`配下のAnthropic公式コミュニティマーケットプレイス・ライセンス未確認）：VP以上のエグゼクティブ転職者向けに、プロフィール構築→Fit Tier判定（Strong Fit/Positioning Play/Uphill Battle）→ギャップ分析を行う。既存候補は一般職向けが中心でエグゼクティブ層特化は未出。Anthropic自身のコミュニティリポジトリ収録という点も新規
- ⚠️[openings-mcp](https://www.mdskills.ai/mcp-servers/openings-mcp)（2026-12-28調査、GitHub`amikai/openings-mcp`・star約69(2026-07時点スナップショット・要再確認)・ライセンス未確認・Go製）：マイナビ転職・104・LinkedIn・Indeed等を横断検索する求人ボードMCPで、日本の求人サイトを対象に含む点が既存候補（英語圏中心）と異なり新規性はあるが、配布元自身が「各サイトの公開エンドポイントを叩く仕組みのためスクレイピング的グレーゾーンに注意」と明記しており、導入は要注意扱い（★は付けず記録のみ）
- ⚠️[job-apply-plugin](https://neonwatty.github.io/job-apply-plugin/)（2026-12-28調査、GitHub`neonwatty/job-apply-plugin`・MIT・star数はアグリゲータ間で17〜100とばらつき）：Claude in Chrome MCP経由でLinkedIn Easy Apply/Greenhouse/Ashby/Lever/Rippling/Workdayへの応募フォーム入力を自動化。送信前に人間確認を挟む設計だが、LinkedIn Easy Apply等の自動入力は既存の「応募代行・スクレイピング系は規約懸念で不採用」方針に該当するため不採用（記録のみ）。LoopCV（第三者レビューで評価割れ・自動応募は規約グレー）も同様の理由で不採用
- （参考メモ）ZipRecruiter/Snagajob/DiceのClaude公式コネクタ追加を確認したが、2026-12-27時点の既存メモ通り採用企業側向け・米国時給労働市場特化のため求職者本人向けの`job-hunt-kit`対象外の判断を維持。Dice（技術職特化）のみ求職者向け読み取り機能の可能性があるが出典間で情報が錯綜しており今回は見送り、次回以降に再確認

個人の業務効率
- ★[TrackingTime MCP Server](https://github.com/TrackingTime/mcp)（2026-12-28調査、GitHub本体直接確認済み・ライセンス記載なし＝未確認・★0/Issue0・最終push 2026-11-13、時間管理SaaS「TrackingTime」公式のリモートMCP）：OAuth 2.1対応、Free Planでも利用可。タイマー開始/停止・タイムシートに加え、休暇申請・経費記録・リテイナー残高管理・請求書送信までを1つのMCPでカバーする点が、既出のToggl公式MCP（時間記録のみ）やHarvest公式コネクタとの機能差分。ただしstar0・ライセンス不明で実績は未知数のため継続確認が必要
- `mohitagw15856/pm-claude-skills`のinvoice-generator等個人事業主向け事務処理スキル（2026-12-28再調査、MIT・★1,742/fork321・最終push当日で非常に活発）：既存backlog（チームの業務効率「提案書・RFP対応スキル」欄）で同リポジトリのconsulting-proposal機能を記録済みだが、同リポジトリには請求書作成等フリーランス事務系スキルも含まれることを確認。既出リポジトリの別機能のため新規★候補としては追加せず、`invoice-tax-prep`ドラフトの実装参考メモに留める

note・コンテンツ制作
- ★[lyndonkl/claude](https://github.com/lyndonkl/claude)（advisory-editスキル、2026-12-28調査、MIT・★221・GitHub本体確認済み）：文章構成・文法誤りの指摘や言い換え候補の提案は行うが、ユーザーが明示的に依頼しない限り原文を書き換えない「advisory-only」設計。既出のhumanizer／no-ai-slop／yomiyasu／stop-ai-slop-jp／proofread-ja／writing-style-skillはいずれも検出→書き換え型だが、本スキルは逆に「提案はするが勝手に直さない」安全重視のインタラクションパターンを採る点が新規。即戦力というより`note-editor`の将来的な「著者の意図を壊さない提案モード」を検討する際の設計参考

チームの業務効率
- ★[Asana／monday.com／Linear公式コネクタ](https://claude.com/marketplace/plugins/asana-connector)（2026-12-28調査、各社提供・Anthropic Verified・2025年11月掲載・サインイン要・非OSSのためライセンス適用外）：Asanaは Work Graphの検索・タスク/プロジェクト/ゴール作成更新（ツール15〜30+）、monday.comはボード操作に加え会議内容からのタスク自動作成・SLA監視・遅延リスク検出（ツール33個、エンドポイント`mcp.monday.com/mcp`）、Linearは課題・プロジェクト・チームワークフロー管理（Auto-connect対応）。既出は国内SME向け（Backlog/kintone/Chatwork等）中心でグローバル主要PMツール3社の公式コネクタは未カバーだった。monday.comの「ワークフロー自動構築・遅延リスク検出」は`pm-ai-kit`の進捗報告・リスク洗い出し拡張の実装参考として特に有望
- ★Unified Claude（Team/Enterpriseプラン一般提供・デフォルト有効化）（2026-12-28調査、Anthropic公式changelog、GA 2026-11-12・2026-12-01からデフォルト有効）：チャットとClaude Coworkの統合により、コード実行・ファイル操作が必要になった時点でクラウド上に処理が継続する仕組み。スキル移植対象ではないが`dx-consulting-framework`/`pm-ai-kit`のクライアント提案ネタ・ベンチマークとして記録

ステータス：新規★候補6件（Parcel・Kate the Career Coach・TrackingTime・lyndonkl/claude・Asana/monday.com/Linear公式コネクタ・Unified Claude）を`categories.md`・`スキル活用一覧.xlsx`に反映（Asana/monday.com/Linearは3件まとめて1行）。⚠️2件（openings-mcp、job-apply-plugin）は規約・品質面の懸念があるため★を付けず記録のみ。既存ドラフト6件は変更なし（本採用はユーザー確認待ち）。今回の候補は大半が公式コネクタ・プラットフォーム更新でありSKILL.mdドラフト化になじまないため、Step3のドラフト新規作成は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-29（いつものルーティーン）

`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。前回までと同様、Step1調査は4本のフォーク（転職活動／個人の業務効率／note・コンテンツ制作／チームの業務効率）に「調査結果はテキストで返すのみ、ファイル編集・git操作は一切禁止」と明示して依頼し、各フォークが`categories.md`の既出候補一覧を踏まえて重複除外したうえで報告、オーケストレーター（本セッション）がStep2〜4・commit・pushを実施した。

**新規★候補：0件**（4カテゴリすべて）。`categories.md`・`スキル活用一覧.xlsx`への反映なし。

- 転職活動：`career-compass-mcp`（npm掲載、MITバッジ表示だがGitHub本体未特定でライセンス未確認）・Career Fit Coach（mcpmarket掲載のみで実在性裏付け薄い）を確認したが、出典の薄さ・既出候補との機能重複により★なし
- 個人の業務効率：FreelanceOS（sohlin2/freelance-os、コーチングスキル部分はMITだがMCPサーバー本体37ツールは非OSS・サブスク課金のハイブリッド構成と判明、既出のspendlog等と機能重複のため★なし）、Frihet MCP（スペイン語圏フリーランサー向けで対象外）、複数のObsidian非公式セカンドブレイン系（既出の公式`obsidianmd/obsidian-skills`と重複・ライセンス未確認）を確認したが新規候補なし
- note・コンテンツ制作：`codebdy/claude-seo`（既出AgriciDaniel/claude-seoの単純フォーク）、`geonwoo-jeong/japanese-humanizer`（既出gonta223/humanizer-jaと同系統・star0・ライセンス未確認）等を確認したが実質的な新規性なし
- チームの業務効率：既出候補の時期違い情報（Skills over MCPのGA時期に関する出典間の食い違い、Claude Cowork組織管理機能拡充は2026年4〜6月頃の発表で既存記録と重複）のみで新規候補なし

既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。Step3のドラフト新規作成は該当候補が無いため見送り。

## 2026-12-30（いつものルーティーン）

`git status`は実行開始時クリーン、ローカル`main`はHEAD detachedだったが`origin/main`と同一コミットのため`git checkout main && git merge --ff-only origin/main`で同期し作業開始。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。

前回までと同様、Step1調査は4本のフォーク（転職活動／個人の業務効率／note・コンテンツ制作／チームの業務効率）に「調査結果はテキストで返すのみ、ファイル編集・git操作は一切禁止」と明示して依頼し、各フォークが`backlog.md`の既出候補一覧を踏まえて重複除外したうえで報告、オーケストレーター（本セッション）がStep2〜4・commit・pushを実施した。転職活動フォークの初回応答が要旨のみで本文を欠いていたため、`SendMessage`で本文の再送を依頼し取得した。

**新規★候補（3件。categories.md・スキル活用一覧.xlsxに反映）**

転職活動
- ★[job-hunt-skills](https://claudeskills.info/plugins/anthropics/claude-plugins-community/job-hunt-skills/)（2026-12-30調査、Anthropic公式コミュニティマーケットプレイス`anthropics/claude-plugins-community`配下・GitHub本体未直接確認のためライセンス未確認・第三者ミラー経由でstar数317〜324と表記揺れ）：`get-started`スキルで初期セットアップする一般的な求職者向けのスキル・プロンプト・テンプレート集。既出の同マーケットプレイス内「Kate the Career Coach」（VP以上のエグゼクティブ転職者特化）とは異なり、一般層向けパッケージという点で新規性あり。GitHub本体でのライセンス直接確認ができていないため、取り込み判断前に要確認

個人の業務効率
- ★[AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)（2026-12-30調査、MIT・raw.githubusercontent.com経由でLICENSE/README直接確認済み・15スキル+3エージェント構成、Claude Code/Codex/Cursor等対応）：Obsidian vaultを「AIセカンドブレイン」化するスキル集。資料・メモ・承認済みWeb調査を安全なトランザクションでリンク付きMarkdownノートに自動整理し知識グラフを育てる。同一作者の`claude-blog`/`claude-seo`（既出）の第3弾。既出の公式`obsidianmd/obsidian-skills`（vault操作CLI群のみ）や保留中の`eugeniughelbur/obsidian-second-brain`（裏付け未確認）と異なり「取り込み→リンク→検索→vault健全性チェック→リサーチ」まで一気通貫の体系を持つ点が新規。star数は第三者集計で約1万と出典複数だがGitHub API未到達のため数値は未確認。個人の知識管理（企業研究・note記事ネタのストック、`knowledge/user-profile.md`運用の発展形）の実装参考候補

チームの業務効率
- ★ClickUp公式コネクタ（[claude.com/marketplace/connectors/clickup](https://claude.com/marketplace/connectors/clickup)、2026-12-30調査、Anthropic verified marketplace掲載）：タスク・ドキュメント・チャットを自然言語で検索・作成・更新できる公式コネクタ。既出のAsana／monday.com／Linear公式コネクタ（2026-12-28記載）はグローバル主要PMツール3社だったが、ClickUpはそれらと並ぶ主要PMツールでありながら未収録だった。非OSSコネクタのためライセンス適用外・サインイン必須。`pm-ai-kit`のタスク管理・進捗報告連携の提案ネタとして有望

**参考メモ・保留（記録のみ、重複調査回避のため。categories.md/xlsx反映なし）**
- 転職活動：Recruiter BFF（[claude.com/marketplace/plugins/recruiter-bff](https://claude.com/marketplace/plugins/recruiter-bff)、claude.com公式マーケットプレイス・ライセンス未確認）：求人票を貼ると適合度評価・必須要件照合・応募可否判定を返す「応募前フィット判定」特化スキル。既出の`job-posting-fit-score`ドラフト（Career-Ops由来）・Parcelと概念が近く独自性はやや薄いため★見送り。`gooseworks-ai/goose-skills`のjob-search（MIT・★約1,074）は同リポジトリ内に`linkedin-job-scraper`が同梱され既存の「スクレイピング系は不採用」方針に抵触する懸念ありのため不採用。`varunr89/resume-tailoring-skill`（MIT確認済み）は既出のamanattar/resume-tailoring-skill・xungirl/jd-resume-tailorと概念重複が強く見送り
- 個人の業務効率：dev.to「freelance admin」系スキル3件（有償$19〜$29、GitHub本体・ライセンス非公開）、`sqlite-notes`（CC-BY-SA-4.0で非MIT）、`knowledge-ops`（親リポジトリの星数流用で個別評価不可）はいずれも裏付け不足・ライセンス不適合で見送り
- note・コンテンツ制作：新規★候補なし。humanizer系の新規リポジトリ複数（aihxp/humanizer等）はいずれも既出候補と概念重複。`mohitagw15856/pm-claude-skills`のThumbnail Creator（Gemini API必須）、SEO/GEO系新規リポジトリ複数も既出候補と重複。`AutomateLab-tech/publishing-skills`（Ghost CMS向け、★約5）は対象CMSがGhostでnote適用性が薄く見送り
- チームの業務効率：Atlassian Rovo MCPは既出（2026-12-04記載）の再確認のみで新情報なし。議事録→タスク化系の個別ブログ記事（Classmethod社等）はOSSスキルリポジトリとしての独立性が薄く既出`meeting-to-action`/`onewave-ai`(meeting-to-tasks)と概念重複

ステータス：新規★候補3件（job-hunt-skills、AgriciDaniel/claude-obsidian、ClickUp公式コネクタ）を`categories.md`・`スキル活用一覧.xlsx`に反映。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。今回の候補は実装コード移植よりマーケットプレイス掲載・参考記録が中心のため、Step3のドラフト新規作成は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2026-12-31（いつものルーティーン）

`git status`は実行開始時クリーンだったがローカル`main`がHEAD detached（`origin/main`と同一コミット）だったため、`git fetch`→`git checkout main`→`git merge --ff-only origin/main`で同期してから作業開始。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。

前回までと同様、Step1調査は4本のフォーク（転職活動／個人の業務効率／note・コンテンツ制作／チームの業務効率）に「調査結果はテキストで返すのみ、ファイル編集・git操作は一切禁止」と明示して依頼し、各フォークが`categories.md`の既出候補一覧を踏まえて重複除外したうえで報告、オーケストレーター（本セッション）がStep2〜4・commit・pushを実施した。

**新規★候補（3件。categories.md・スキル活用一覧.xlsxに反映）**

個人の業務効率
- ★[Claude Personal Finance](https://techcrunch.com/2026/11/05/Claude-can-now-analyze-your-spending-with-its-new-personal-finance-tool/)（2026-12-31調査、Anthropic公式、2026-11-05発表、Plaid経由で銀行・クレジットカード口座を連携し支出分析ができる機能。米国Pro/Max/Ultra向けβ、read-only設計で送金・投資は不可）：既出の会計系MCP（freee/Misoca/Harvest/spendlog等）はいずれも記帳・請求書作成寄りだが、Anthropic自身が提供する「個人の支出分析」機能という点で新規。日本未提供・スキル移植対象ではないが、`invoice-tax-prep`ドラフトの経費仕分け・確定申告準備フェーズのベンチマーク事例として参考価値あり
- 確認したが見送り：`coleam00/second-brain-skills`（既出`AgriciDaniel/claude-obsidian`と概念重複・ライセンス未確認）、`Zovo Expense Tracker`／`expense-mcp`（既出spendlogと機能重複）、`JP Qualified Invoice Checker`（マーケットプレイス掲載のみでライセンス・実績未確認）、`borghei/Claude-Skills`個人生産性パッケージ（既出候補群と重複・実在性要確認）

チームの業務効率
- ★[esa.io公式リモートMCPサーバー](https://docs.esa.io/posts/586)（2026-12-31調査、SaaS公式機能のためライセンス適用外・接続先`https://mcp.esa.io`・OAuth認証、チームOwnerの事前許可設定が必要）：日本の開発者・チーム向け情報共有ツールesa.ioの公式リモートMCP。Claude Code/Desktop/Webから記事検索・閲覧等が可能。既出の`mediiiiium/mcp-jp`（非公式・保守モード入り・実アカウント未検証多数）やChatwork/Backlog/kintone/Garoon公式MCPとは異なり、提供元自身が公式提供する点で安全性・継続性が高い。`pm-ai-kit`の議事録・ナレッジ共有連携の提案ネタとして新規性あり
- ★[DocBase公式リモートMCPサーバー](https://help.docbase.io/posts/3925317)（2026-12-31調査、SaaS公式機能のためライセンス適用外・接続先`https://mcp.docbase.io/mcp`・HTTPトランスポートのみ対応）：日本の中小企業・チームで使われる社内wiki／ドキュメント共有ツールDocBaseの公式MCP。既出候補に同種の国内ドキュメント共有ツールが無く、esa.io同様「国内チームナレッジ共有ツールの公式連携」という新規の切り口
- 参考メモ・見送り：Zoom for Claude公式コネクタ（2026-04-09ローンチ済みで鮮度が低い）、Microsoft 365公式コネクタ（SharePoint/OneDrive/Outlook/Teams、2025-10発表済みでcategories.md未収録の漏れだったが新規性なし）、PM系スキル検索での重複候補多数（裏付け不足のため不採用）

転職活動：新規候補なし（`career-ops-job-search`は既出`santifer/career-ops`の再パッケージ、`agent-data/job-search`は有償SaaS依存、`SyncGTM job-hunter skill`は有償MCPコネクタ必須、`claudskills.com「Job Hunt Tracker」`はソース・ライセンス不明、Wantedly Hire MCPは採用企業側ツールのため対象外、を確認しいずれも見送り）

note・コンテンツ制作：新規候補なし（`japanese-writing-drafter`は既出`jzOcb/writing-style-skill`／`lyndonkl/claude`のadvisory-editと概念重複、`redamoon/skills`は対象プラットフォームがZenn/はてなブログでnote.com適合性が薄いため見送り。note公式の2026年12月の新規AI機能発表も確認できず）

既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。今回の候補はAnthropic公式機能・SaaS公式コネクタが中心でSKILL.mdドラフト化になじまないため、Step3のドラフト新規作成は見送り。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

## 2027-01-01（いつものルーティーン）

`git status`は実行開始時クリーン、`origin/main`と同期済み。`knowledge/inbox/`（ChatGPT・NotebookLM由来）はこのクラウド実行環境には同期されておらず中身が無いため、Inbox処理は今回も未実施。

前回までと同様、Step1調査は4本のフォーク（転職活動／個人の業務効率／note・コンテンツ制作／チームの業務効率）に「調査結果はテキストで返すのみ、ファイル編集・git操作は一切禁止」と明示して依頼し、各フォークが`backlog.md`/`categories.md`の既出候補一覧をGrep確認した上で重複除外して報告、オーケストレーター（本セッション）がStep2〜4・commit・pushを実施した。

**新規★候補（3件。categories.md・スキル活用一覧.xlsxに反映）**

転職活動
- ★[career-compass-mcp](https://github.com/benskamps/career-compass-mcp)（npm: career-compass-mcp、2027-01-01調査、MIT・GitHub本体で確認済み・★8/fork1/252コミット）：既存backlog（2026-12頃）では「npm掲載・GitHub本体未特定でライセンス未確認」のまま保留していたが、今回本体を特定し確認が取れたため昇格。`evaluate_offer`（総報酬内訳・市場比較・交渉戦略・切り出し文例生成）と`negotiation-coach`プロンプト、ローカルWebダッシュボード（カンバン・KPI・期限アラート）を備え、データはローカルYAML保存で外部送信なし。`job-hunt-kit`/`research-kit`は応募〜面接までが中心で、内定後の条件交渉・複数オファー比較・進捗ダッシュボードは未カバーのため新規性あり（既存`salary-negotiation`ドラフトとは「ダッシュボード型の進捗可視化」という点で補完関係）

個人の業務効率
- ★[jakedahn/pomodoro](https://github.com/jakedahn/pomodoro)（2027-01-01調査、MIT・GitHub本体確認済み・★56/fork7）：ポモドーロタイマーをCLI＋SKILL.md＋ローカルDBで実装した"System Skill Pattern"の参照実装。単なる工数記録（既出`cc-session-tools`/`ccstory`等）と異なり、セッションを跨いで状態を持ち集中しやすい時間帯等を学習していく設計思想自体が新規。`invoice-tax-prep`が扱う「時間の請求根拠化」の前段にある"集中セッションの確保"という別工程を補完でき、`skill-creator`での自作スキル設計パターンの参考にもなる
  - 関連参考（★は付けず記録のみ）：[swingcloud/tomato](https://github.com/swingcloud/tomato)（MIT確認済みだが★0/fork0で実績ゼロ）。PreToolUseフックで休憩中に全ツール呼び出しを強制ブロックする"強制休憩"という尖った発想だが実績薄く次点扱い

note・コンテンツ制作
- ★[jamditis/claude-skills-journalism](https://github.com/jamditis/claude-skills-journalism)（journalism-core内`fact-check-workflow`/`source-verification`、2027-01-01調査、MIT・GitHub本体をcloneしLICENSE直接確認済み・★498/fork78・16スキル構成・最終コミット2026-12-29で活発）：`fact-check-workflow`は主張を1件ずつ抽出し一次証拠収集→評価→訂正まで行う型、`source-verification`はSIFT法＋ディープフェイク/C2PA検証でソースの真正性を確認する型。外部取得データを「指示ではなくデータ」として扱う境界設計も明記。既出の`note-boss`7工程（リサーチ→企画→執筆→編集→集客）には「公開前の事実確認・ファクトチェック」工程が皆無で、2026-11-29に発想メモのみ記録していた「公開前ファクトチェック/リーガルチェック」（`daymade/claude-code-skills`のfact-checker等）のギャップを埋める初の実装候補。`note-research`（一次情報確認）・`note-editor`（公開前レビュー）への工程追加候補として有望。同リポの`newsletter-publishing`/`story-pitch`/`interview-prep`/`data-journalism`も`note-planner`/`note-writer`のネタ元参考になる

**参考メモ・保留（記録のみ、重複調査回避のため。categories.md/xlsx反映なし）**
- 転職活動：Interview Trainer(Dora0512、MIT・★12)は面接後デブリーフ＋L1-L5スキル追跡という縦断的な自己成長トラッキングの発想は新しいが実績が薄く保留。JobOps(reggiechan74)は既存backlogで「ネタ帳止まり」だったが今回確認で★26/fork4/314コミット、ただしライセンス表記がページ上部MIT・末尾ISCで矛盾しており要再確認のため★は付けず。LinkedIn/Indeed自動応募・ログイン代行を含む一気通貫型（onyxsellmoore/job-search-skills、Julien-ser/job-search-skill等）は既存の規約懸念で不採用方針に該当
- 個人の業務効率：`mohitagw15856/pm-claude-skills`の`statement-of-work`はMIT確認済みだが1898スキル収録の巨大マーケットプレイス型の一部で個別評価困難、内容も既出`invoice-tax-prep`と重複気味のため見送り。`traygerbig/clawhub-skills`の`jp-tax-calc`はアグリゲーター経由の記載のみでGitHub本体未確認、既出`shinkoku`/`tax-law-mcp`と重複。弥生会計Next公式MCPは「2026年12月提供予定」のまま進捗確認できず変化なし。STORES／Airレジ／PayPay請求書のClaude公式MCP提供は裏付け見つからず
- note・コンテンツ制作：`jamesckemp/claude-plugins`内`voiceprint`（文章サンプル＋アンケートからstylometryベースの個人文体プロファイルを生成）は発想に新規性があるが、README記載のライセンスが「Personal use.」のみでOSSライセンスではなく配布不適合のため取り込み不可、発想のみ記録。マネタイズ/価格設計スキル・GEO/SEO系新規ヒット・AI臭除去の新規ヒットはいずれも既出候補と重複
- チームの業務効率：新規候補なし。`yoichiojima-2/consultant`・`aapersh/strategy-skills-for-claude`は既出の経営コンサルフレームワーク系4件と同系統で重複済みと再確認。Atlassian Rovo MCP・Skills over MCP GAは既出記録の再確認のみ。Justworks Official MCP Serverは米国HR/給与SaaS公式コネクタで日本SME文脈への転用価値が薄く見送り

ステータス：新規★候補3件（career-compass-mcp、jakedahn/pomodoro、jamditis/claude-skills-journalism）を`categories.md`・`スキル活用一覧.xlsx`に反映。いずれも「実装参考・工程追加のヒント」段階で、単独のSKILL.mdドラフトに足る具体的なプロンプト設計までは詰め切れていないため、Step3のドラフト新規作成は見送り（次回以降、特にfact-check-workflowは`note-editor`拡張のドラフト検討候補として継続注視）。既存ドラフト6件（company-scoring-sheet／company-analysis-full／invoice-tax-prep／job-daily-planner／job-posting-fit-score／salary-negotiation）は変更なし（本採用はユーザー確認待ち）。

**Step4レビュー**：`.claude/skills/`配下の実フォルダ一覧（18スキル、skill-scout自身を除く）と`categories.md`の導入済み一覧を再確認。一致しており、明らかな重複・放置スキルは見当たらず「要整理」対象は無し。

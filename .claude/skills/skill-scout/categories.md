# スキル・カテゴリ整理

`.claude/skills/` にあるスキルを「転職活動」「個人の業務効率」「チームの業務効率」「AIコンサルティング/DX」で棚卸しした一覧。新しいスキルを追加/導入したら、ここにも追記する。

---

## 転職活動で使えるもの

| スキル | 何をするか |
|---|---|
| `job-hunt-kit` | 面接想定問答の作成、企業別面接対策資料、エージェント・企業への返信文面、応募企業一覧の更新 |
| `research-kit`(①企業研究) | 求人票・企業研究の整理、逆質問のネタ出し、懸念点の洗い出し |

---

## 個人の業務効率

| スキル | 何をするか |
|---|---|
| `research-kit` | 汎用リサーチ(企業研究・トレンド調査・情報整理)。目的設定→収集→整理→ファクトチェックの型 |
| `pm-ai-kit`(①⑤ 議事録整理・要件整理) | 会議メモ・ヒアリングメモを構造化する下ごしらえ |
| `note-boss`以下(note記事制作チーム) | note記事のリサーチ→企画→執筆→編集→集客までを一気通貫で回す(副業収益化) |
| `note-thumbnail` | note記事のサムネイルをHTML/SVGで作成 |
| `skill-creator` | 自分専用のスキルを対話的に設計・作成する(Anthropic公式) |
| `web-artifacts-builder` | note記事に埋め込む診断ツールなど、凝ったインタラクティブコンテンツを作る(Anthropic公式) |

---

## チームの業務効率

| スキル | 何をするか |
|---|---|
| `pm-ai-kit`(②③④⑥ 言いにくい文面・比較検討・進捗報告・リスク洗い出し) | PM/PL業務で発生する調整・報告系の下ごしらえ。将来クライアント先で提案する際のネタにもなる |
| `mcp-builder` | 外部API/サービスと連携するMCPサーバーを作る(Anthropic公式。将来チーム/クライアントのツール連携提案に使える) |
| `webapp-testing` | Webアプリの動作確認・UIテストを自動化する(Anthropic公式。チーム開発の品質担保) |

---

## メタ（スキル化の仕組みそのもの）

| スキル | 何をするか |
|---|---|
| `skill-scout` | 日々の作業からスキル化候補を見つけて`backlog.md`に貯め、ネットの公開スキル事例も収集する |

---

## AIコンサルティング／DX（AIコンサルタント就業を見据えたチーム/クライアント向け）

| スキル | 何をするか |
|---|---|
| `dx-consulting-framework` | DX案件を業務・人・組織・技術・定着・成果の6視点で分析するフレームワーク。2026-09-12、スポット相談サービスの診断レポート骨格として正式スキル昇格 |
| `ai-workflow-redesign` | ある業務を人・顧客・AI・システムの誰に任せるべきか再設計する型（負担移転ではなく負担消滅を目指す）。2026-09-12、正式スキル昇格 |
| `ai-onboarding-agent`（検討中） | 会社固有のルール・文化・判断基準をAIに蓄積し新人OJTを支援 |

## 副業収益化（2026-09-12、方向転換により新設）

| スキル | 何をするか |
|---|---|
| `spot-consulting-kit` | AI活用相談・業務AI化診断のスポット相談サービスを運営（商品設計・出品文・問い合わせ対応・診断レポート・収益トラッキング）。noteは「読み物」から「相談への導線」に位置づけ直した |
| `gig-work-kit` | ココナラ・クラウドワークス等の受託案件を、スコアリング→適性判定→提案文作成→納品物作成→学習まで支援（2026-09-12新設。表に行が無かったため2026-12-13のレビューで追記） |

---

## 未導入・検討中（ネット調査 + ChatGPT knowledge由来：2026-09-11時点、以降の「いつものルーティーン」で随時追記。最終更新2027-01-01）

詳細な出典URLは `backlog.md` のネタ帳セクション参照。★は特に有望と判断したもの。（最終更新2027-01-01）

### 転職活動
- ★[career-compass-mcp](https://github.com/benskamps/career-compass-mcp)（2027-01-01調査、MIT・GitHub本体確認済み・★8・fork1・252コミット）：内定後の条件交渉・複数オファー比較を支援するMCP（`evaluate_offer`による総報酬比較・交渉戦略生成、ローカルWebダッシュボードでの応募進捗管理）。データはローカルYAML保存で外部送信なし。`job-hunt-kit`/`research-kit`は応募〜面接までが中心で内定後工程は未カバーのため新規性あり。既存`salary-negotiation`ドラフトと補完関係
- ★[job-hunt-skills](https://claudeskills.info/plugins/anthropics/claude-plugins-community/job-hunt-skills/)（2026-12-30調査、Anthropic公式コミュニティマーケットプレイス`anthropics/claude-plugins-community`配下・GitHub本体未直接確認のためライセンス未確認）：一般的な求職者向けのスキル・プロンプト・テンプレート集。既出の同マーケットプレイス内「Kate the Career Coach」（エグゼクティブ特化）とは異なり一般層向けという点で新規
- ★[pedrambuilds/job-search-skill](https://github.com/pedrambuilds/job-search-skill)（2026-12-26調査、MIT・GitHub本体でライセンス直接確認済み・★24・fork11・2026-12-14公開/最終コミット）：求人探索→適合度採点→求人別の履歴書・カバーレター作成→応募フォーム入力→応募トラッキング→フォローアップ→面接想定問答→模擬面接採点→給与交渉文例まで一気通貫で行う15サブスキル構成。既出の一気通貫型候補（offer-toolkit-skill等）と異なり「Nothing is sent until you say yes」を掲げ、応募送信は必ず直前で停止しユーザー承認が必須という安全設計を明文化。求人取得も企業採用ページ・Greenhouse/Lever/Ashby/SmartRecruiters等の公開求人限定で、Indeed/LinkedIn/Glassdoorのスクレイピングやログイン代行・パスワード入力・CAPTCHA突破を明示的に対象外としている点が既出候補より一段踏み込んだ規約配慮
- ★[yanliudesign/offer-toolkit-skill](https://github.com/yanliudesign/offer-toolkit-skill)（2026-12-22調査、MIT確認済み・★598・fork63・80commits）：job-hunt→JD分析(Offer Strategy)→履歴書(複数テンプレート)→行動面接(BQ)対策→複数オファー比較→年収交渉までを一気通貫でカバーする6サブスキル構成。既出のMadsLorentzen/ai-job-search（求人収集〜結果記録の全工程型）やsalary-negotiation単体ドラフトとは異なり、BQ面接のストーリーバンク生成と複数テンプレート対応の履歴書添削を併せ持つ点が新規。README「6スキル/12テンプレート」とGitHub About欄「3スキル/11テンプレート」の記述が食い違っており実装時は要再確認。job-huntサブスキルに公開求人情報を探す機能が含まれるため、導入時はスクレイピング規約面の確認が必要
- ★[Indeed公式MCPコネクター](https://claude.com/ja/marketplace/connectors/indeed)（2026-12-20調査、claude.comマーケットプレイス掲載・仕様は[docs.indeed.com/mcp](https://docs.indeed.com/mcp)）：Indeed社自身が提供する公式MCP。ツールは`search_jobs`（求人検索）・`get_job_details`（詳細取得）の2つのみで応募代行機能は無く、Anthropicが身元確認済みのDeveloper tier。既出のLinkedIn MCP（規約懸念で要注意）・LAPRAS/HERP（日本の転職サービス公式）とは異なり、求人サイト本体が提供する**ReadOnly専用の公式コネクタ**という点が新規。ベータの可能性・日本求人の対応範囲は要確認
- ★[refoundai/lenny-skills](https://github.com/refoundai/lenny-skills)（2026-12-09調査、MIT・GitHub本体確認済み・★約1.6k・最終コミット2026-07-15）：negotiating-compensation／career-transitionsスキル。Lenny's Podcast/Newsletterの知見を基に、市場レンジを逆質問で引き出すスクリプト、給与開示回避の台本、レベル別交渉戦略、株式評価チェックリストまで体系化した内定後交渉フレームワーク。既存★salary-negotiationドラフト（davila7/claude-code-templates由来）より内容が濃く、実装強化の参考ソースとして有望。`skill-scout/drafts/salary-negotiation`に実装参考として反映済み
- ★[Otame4 Work Skills](https://github.com/ficilcom/otame4-work-skills)（フィシルコム株式会社、2026-12-05調査、GitHub本体でMITライセンス・最終更新2026-09-23を直接確認済み）：日本の就活・転職・採用支援Agent Skills集（19種）。自己分析・ES添削・企業研究・面接対策・内定比較交渉・退職入社準備に加え、「おためし転職」(トライアル就労)の求職者側/企業側双方の支援、副業規定確認までを扱う。「事実・未確認事項・判断基準を分離し、合否や適性は予測・判定しない」という出力規律が`job-hunt-kit`に無い観点。固定残業代分離＋みなし残業込み時給換算(`job-posting-analysis`)、スカウト文の事実仕分け(`scout-message-triage`)、内定条件比較・交渉準備(`offer-comparison`/`offer-negotiation`)、おためし転職ワークフロー(`otameshi-candidate`/`trial-work-design`等)が`job-hunt-kit`拡張の具体的な参考候補。19スキル全体の移植ではなく個別機能の取り込みを次回以降検討
- ★[Career-Ops](https://github.com/santifer/career-ops)（MIT、2026-11-06にGitHub本体を直接確認済み：80.7k★・MIT license・3,935 commits。出典間の星数の揺れ(9.1K〜80.7K)は改ざんではなく短期間での急成長のスナップショット差と判断）：A-F評価(10軸)の求人票評価・ATS最適化CV生成という発想を`job-posting-fit-score`としてドラフト化（→ `skill-scout/drafts/job-posting-fit-score`、2026-11-06）。求人URLスクレイピング等のツール機能は規約・個人情報観点で意図的に不採用
- interview-coach-skill／The Claude Code Job Search OS：面接想定問答を「スコアリング」する発想、面接準備〜交渉までの工程拡張の参考
- ResumeSkills：ATS(採用管理システム)通過視点の素材
- LinkedIn MCPサーバー：求人・企業情報の自動収集（⚠️LinkedIn利用規約との兼ね合いを要確認。導入するなら本人アカウントでの手動相当の使い方に留めるのが無難）
- ★Claude Projectで転職活動を一元管理した実例：応募企業一覧管理の運用改善に直接参考
- **job-daily-planner**：Calendar＋Gmail＋応募企業一覧から日次の転職活動プランを生成（既存のGmail/Calendar MCP連携基盤で実装できそう）
- **salary-negotiation**：年収証憑（`lessons-learned.md`参照）＋市場価値から交渉戦略を作る
- [転職活動最適化（求人分析・書類カスタマイズ）実践ガイド](https://library.libecity.com/articles/01KQ15KN1N3210WWDFZVBMY320)（2026-10-22調査）：フォルダ運用で複数社の求人比較→書類カスタマイズを繰り返す手順。`job-hunt-kit`の運用改善に参考
- 転職エージェント向けClaude Code活用セミナー（2026-10-22調査）：求職者本人向けではなくエージェント業界側の動向。AIコンサル方向の市場感として一応メモ
- jerbs（pjunod、2026-11-29調査、skills.cat掲載）：Gmail/LinkedIn DMのリクルーターメッセージを希望条件で自動スクリーニングし返信ドラフトまで作る「スカウト対応」ワークフロー。job-hunt-kitの返信文面は手動トリガー型だが受信トレイ監視〜ログ化まで一括処理する点が新しい。GitHub本体・スター数・ライセンスをskills.cat経由では確認できず実在性未確認のため★は付けず次回以降の実在確認待ち
- ★[HERP Career MCP](https://herp.careers/careers/mcp-guide)（2026-12-04調査）：日本の転職サービスHERPが公式提供するMCP。Claude Desktopから求人を自然言語検索でき、会話内で語ったキャリア意向・価値観がプロフィールに自動追記されマッチング精度が上がる仕組み。既存候補（応募代行・スクレイピング系）とは異なり日本発の転職サービス公式連携という点で新規性あり。アカウント登録・APIキー発行が前提のため導入検討は要検証
- amanattar/resume-tailoring-skill（2026-12-04調査、MIT・★135）：求人ごとの職務経歴書調整＋適合度スコア＋カバーレター＋面接対策を一括生成。既出のxungirl/jd-resume-tailorと発想は近いが出力一式が充実。新規候補としては追加せず実装参考メモ止め
- ★[jobscope](https://github.com/canmenzo/jobscope)（2026-12-06調査、MIT・GitHub本体確認済み・最終更新2026-10-22）：米国テック職専用のClaude Codeプラグイン型ジョブサーチ。LinkedIn/Indeedスクレイピングを使わず公式ATS API(Greenhouse/Lever/Ashby等)のみから求人取得し、スコアリング・ビザスポンサー判定・ゴースト求人検出・応募パイプライン管理までを行うが「応募・履歴書作成は代行しない」と明記。「スクレイピング回避＋パイプライン管理特化」という設計思想が既存候補と異なり新規。米国テック職特化のため日本向けには翻案が必要
- proficientlyjobs/proficiently-claude-skills（2026-12-04調査、MIT・★484）：`/proficiently:apply`でGreenhouse/Lever/Workdayの応募フォーム入力まで自動化（Claude in Chrome前提）。既存の「応募代行・求人スクレイピング系は方針不一致で不採用」に該当するため採用しない方針を再確認
- ★[squerne/open-career-skills](https://trendshift.io/repositories/75916)（2026-10-25調査、MITライセンス）：evidence-miner（git履歴・過去資料から実績を自動抽出しSTARストーリー化）という発想が`job-hunt-kit`に無い工程。実績の裏取りをレビュー担当が行う二段構成も品質チェックの参考
- ★[xungirl/jd-resume-tailor](https://github.com/xungirl/jd-resume-tailor)（2026-11-22調査、GitHub本体を直接確認：MIT・0 stars・公開直後）：既存の経歴から「事実バンク」を作り、求人票に合わせて箇条書きを選択・並べ替えるだけで新しい実績を作らない（捏造禁止）、根拠のないスキルは「準備すべきギャップ」として報告するという発想。`job-hunt-kit`にない「捏造防止＋ギャップの面接対策への変換」という工程。求人票の自動取得(ATS API)部分は規約・個人情報観点で不採用、求人票の手動貼り付け前提に読み替える想定。0 stars・公開直後で実績が無いため、即ドラフト化はせず次回以降`job-hunt-kit`への機能追加候補として検討
- ★**salary-negotiation**（2026-11-23ドラフト化）：内定後の年収交渉準備（市場相場整理・交渉戦略・BATNA整理）と複数内定の総報酬ベース比較を支援。`davila7/claude-code-templates`（MIT）内の`salary-negotiation-prep`/`offer-comparison-analyzer`を実装参考に`skill-scout/drafts/salary-negotiation`としてドラフト化。`job-hunt-kit`は内定後の工程を持たないため有望
- [SkillMatch MCP](https://github.com/jarmstrong158/skillmatch-mcp)（2026-12-12再調査、MIT確認済み・PyPI配布あり・2026-08-02最終コミット）：過去に「応募自動化系」としてLoopCV等と同じ括りで不採用扱いにしていたが、GitHub本体を直接確認した結果、実際はGitHubの自分の公開リポジトリ（実コード）・履歴書・希望条件から職務記述書との適合度を分析し、応募記録をローカルSQLiteで管理するだけで、自動応募機能は無いと判明（README上「自分のGitHub公開APIコール以外は外部送信なし」と明記）。「実コードを根拠にフィット度を測る」という切り口は`job-hunt-kit`/`research-kit`に無く、方針不一致での不採用は誤りだったため訂正。ただし採用実績・第三者レビューは未確認で、即ドラフト化はせず次回以降の検討候補とする
- job-search-tracker-skill（petehawtree、2026-12-12調査、MIT・2026-08-03最終更新・実在確認済み）：求人を定期収集・スコアリングしKanban風ダッシュボードで応募パイプラインを管理。「絶対に自動応募しない」ガードレールは明記されているが、収集手段にApifyの求人ボードスクレイピングActorを使う設計があり、既存の「求人スクレイピング系は規約・方針不一致で不採用」に一部抵触する可能性がある。新規性はあるが方針との整合性が要検討のため★は付けず保留
- ★[LAPRAS MCP Server](https://github.com/lapras-inc/lapras-mcp-server)（2026-12-13調査、MIT・GitHub本体確認済み・★112・fork7、lapras-inc公式。日本の転職サービスLAPRASの公式MCP）：search_job/get_job_detailでの求人検索に加え、get_experiences等で職務経歴書・志向(want_to_do)・技術スキルをLAPRASプロフィールに同期できる12ツール構成。既出のHERP Career MCP（採用企業側の公式MCP）とは逆方向の、求職者本人向け公式プラットフォーム連携という新規性。求人データはLAPRAS自社DBのため第三者スクレイピング・LinkedIn規約違反の懸念なし。要LAPRAS_API_KEY
- ★[Reactive Resume公式MCP](https://rxresu.me/mcp)（2026-12-17調査、本体`reactive-resume/reactive-resume`・MIT・star数は集計サイト経由で4.1〜4.6万と幅あり）：大規模OSSレジュメビルダーReactive Resumeがリモート接続（HTTP+OAuth）のMCPを公式提供。Claude Code/Cursor/Codex等から職務経歴書・応募書類を直接編集できる。既出候補の多くが「求人票の評価・スクレイピング」中心なのに対し「書類本体の編集」をMCP経由で行える点が新規
- ★[Startup Jobs MCP](https://api.startup.jobs/mcp)（2026-12-17調査）：スタートアップ求人・企業情報・給与ベンチマークを無認証（フリー枠）で取得できる公式API型MCP。既出のスクレイピング系求人収集（LinkedIn MCP等）とは異なり、提供元自身の公式APIを使うため利用規約面の懸念が無い。対象がスタートアップ求人に限定される点は留意
- [Zal4DW/career-helper](https://github.com/Zal4DW/career-helper)（2026-12-18調査、★121・最終コミット2026-12-17で活発）：Claude Cowork向け17スキル構成の転職・キャリア支援パッケージ。CV作成・面接対策・求人サーチ計画・オファー評価/年収交渉・パーソナルブランディングまで、コーチ役ペルソナが順序立てて誘導する設計が新規性あり。ただしライセンスが**CC BY-NC 4.0（非営利限定）でMIT/Apache-2.0ではない**ため、Public repoでの移植・ドラフト化はユーザー判断待ちとし、出典のみ記録
- ★[MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search)（2026-12-21調査、MIT・GitHub本体でLICENSE直接確認済み・Trendshift #1経験・star数は出典間で3.4万〜4.1万と幅あり、CI稼働中で活発）：`/setup`→`/scrape`（求人収集）→`/rank`（適合度評価）→`/apply`（CV・カバーレター作成、drafter-reviewer方式）→`/interview`（面接対策）→`/outcome`（結果記録）という求人発見〜内定後の結果記録までを単一フレームワークでカバーする6コマンド構成。既出候補の多くが単機能（職務経歴書調整のみ、交渉のみ等）なのに対し全工程一気通貫な点が新規。特定求人サイト向けスクレイピングCLIは本体に同梱せず別リポジトリ・opt-in方式のため、既存の「求人スクレイピング系は不採用」方針との抵触は限定的（導入時は個別確認要）。日本語・日本の求人票フォーマットへの対応は未確認で翻案が必要
- [strelov1/freehire](https://github.com/strelov1/freehire)（2026-12-23調査、MIT・GitHub本体確認済み・★4.1k・fork440・commit6,292件で非常に活発）：企業ATSページから直接求人を収集するOSS求人検索エンジン（クローラー+MCPサーバー+CLI+ブラウザ拡張+CV作成+応募管理）。既出のIndeed/LinkedIn系MCPと異なり自前クロールでATS横断統合する点が新規だが、対応求人は海外企業中心で日本の求人媒体は非対応のため★は見送り、参考記録に留める
- ★[Parcel](https://claude.com/marketplace/plugins/parcel)（2026-12-28調査、Anthropic verified認定マーケットプレイスプラグイン・ライセンス未確認）：保存した経歴プロフィールと求人情報から、求人比較・履歴書/カバーレターのカスタマイズ・面接準備を行う公式プラグイン。応募代行・スクレイピングを行わない「整理・下ごしらえ」特化の安全設計が新規
- ★[Kate the Career Coach](https://claudeskills.info/plugins/anthropics/claude-plugins-community/kate-the-career-coach/)（2026-12-28調査、Anthropic公式コミュニティマーケットプレイス`anthropics/claude-plugins-community`配下・ライセンス未確認）：VP以上のエグゼクティブ転職者向けにプロフィール構築→Fit Tier判定→ギャップ分析を行う。エグゼクティブ層特化という点が既出候補にない新規性
- ⚠️openings-mcp／job-apply-plugin（2026-12-28調査）：日本の求人サイト横断検索（前者）、LinkedIn Easy Apply等への自動応募フォーム入力（後者）を行うが、いずれもスクレイピング・自動応募の規約懸念があり不採用。記録のみで★は付けず

### 個人の業務効率
- ★[jakedahn/pomodoro](https://github.com/jakedahn/pomodoro)（2027-01-01調査、MIT・GitHub本体確認済み・★56・fork7）：ポモドーロタイマーをCLI＋SKILL.md＋ローカルDBで実装した"System Skill Pattern"の参照実装。セッションを跨いで状態を持ち集中しやすい時間帯等を学習していく設計思想が新規。`invoice-tax-prep`の工数記録の前段にある"集中セッションの確保"を補完でき、`skill-creator`での自作スキル設計パターンの参考にもなる
- ★[AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)（2026-12-30調査、MIT・raw.githubusercontent.com経由でLICENSE/README直接確認済み）：Obsidian vaultを「AIセカンドブレイン」化する15スキル+3エージェント構成。既出の公式`obsidianmd/obsidian-skills`（vault操作CLI群のみ）と異なり「取り込み→リンク→検索→vault健全性チェック→リサーチ」まで一気通貫の体系を持つ点が新規。個人の知識管理（企業研究・note記事ネタのストック）の実装参考候補
- ★Toggl公式MCPサーバー（[app.toggl.com/mcp](https://app.toggl.com/mcp)、2026-12-26調査、Toggl Track社公式プロダクトページ「Toggl MCP is Now in The Claude Directory」で確認。一次情報の掲載日は直接確認できず検索結果からの推定）：APIトークン不要でサインインのみで利用できるリモートMCP（npm `@togglhq/mcp`）。タスク・プロジェクト・工数(time entries)の作成/更新/開始・停止にClaudeから対応。既出のHarvest MCP公式コネクタと同系統のホスト型公式工数管理MCPだが、Toggl Trackという別の主要工数管理ツールの公式MCPは未収録だった。`invoice-tax-prep`/`gig-work-kit`の工数記録自動化の選択肢として有望。SaaSホスト型のためライセンス確認は不可（Harvest同様の扱い）、日本語対応状況は未確認
- ★[Obsidian公式スキル（obsidianmd/obsidian-skills）](https://github.com/obsidianmd/obsidian-skills)（2026-12-21調査、MIT・GitHub本体でLICENSEファイルを直接clone確認済み・★5.4万超、2026-11-25発表・Obsidian社公式）：obsidian-cli／obsidian-markdown／obsidian-bases／json-canvas等7種のオープンソーススキルで、Claude Code/Desktop/Cursor等から直接Obsidian vaultを操作できる。既出のNotion MCP（タスク・企画管理）とは別系統のノートアプリ公式連携で、個人の知識ベース管理（日々の気づき・議事録メモ・企画ストック等のローカルMarkdown運用）を支援する新規候補
- ★Executive Assistant Persona／Claude Blattmanの非エンジニア向けツールキット：「コードを書かずにAIに運用を任せる」という自分のスタンスに最も近く、note記事の切り口としても使える
- Email Triage Commander：転職エージェントからの連絡整理への応用
- Google Workspace MCP／Notion MCP：Gmail/Calendar連携の拡張、Notionでのタスク・企画管理の選択肢
- **secure-document-prep**：機密資料のPDFマスキング〜ZIP暗号化送付までの自動化（`lessons-learned.md`の失敗事例が土台）
- ★**invoice-tax-prep**（2026-10-22調査・ドラフト作成済み）：請求書・見積書作成のテンプレ化と、確定申告の要否判定・経費仕分けのたたき台作成。`gig-work-kit`/`spot-consulting-kit`の収益記録と直結する副業の定常作業。詳細は`backlog.md`参照
- ★セッションログ由来の工数/稼働時間自動記録（2026-11-29調査）：`Suto-Michimasa/cc-session-tools`（MIT、`~/.claude/projects/`のタイムスタンプから案件別作業時間を自動推定しtimesheet/daily-report化）、`k-kuwan0/daily-reflection`（ライセンス未確認、Googleカレンダー・Slack・Git log・セッションログから日報と工数管理CSVを生成）。`invoice-tax-prep`の工数ベース請求書作成、`gig-work-kit`/`spot-consulting-kit`の実績記録の根拠データ自動化に接続できる新規性あり
- ★[kentaroajisaka/tax-law-mcp](https://github.com/kentaroajisaka/tax-law-mcp)（2026-12-18調査、MIT・star99・65コミット）：e-Gov法令API・国税庁通達（17件）・国税不服審判所裁決事例（約1,950件）をMCP経由で検索・取得でき、確定申告の「経費の可否」「控除適用要件」等を条文・通達原文で裏取りできる。既出の会計系MCP（freee/MF/弥生/shinkoku等）はいずれも記帳・請求書作成寄りで、法令・通達の一次情報照会に特化したツールは初確認。`invoice-tax-prep`ドラフトの判断精度を補強する実装参考として反映済み
- ★[atomchung/ccstory](https://github.com/atomchung/ccstory)（2026-12-23調査、MIT・GitHub本体確認済み・★43・PyPI 0.7.2まで継続更新で活発）：Claude Code/Codex/Google Antigravity/Grok CLIのセッションログから稼働時間・コスト・作業内容をナラティブ形式で週次サマリー生成するPython CLI。既出のcc-session-tools等が数値集計中心なのに対し「何をしていたか」を文章化する点が新規。`invoice-tax-prep`の工数記録・請求根拠づくりの実装参考候補
- shinkoku（2026-12-03調査、[kazukinagata/shinkoku](https://claudemarketplaces.com/plugins/kazukinagata-shinkoku/shinkoku)）：日本の確定申告を帳簿管理→税額計算→e-Tax(国税庁 確定申告書等作成コーナー)への入力代行まで一気通貫で自動化するClaude Codeプラグイン（ブラウザ操作でe-Tax送信、マイナンバーカードQR認証の中断・再開対応）。`invoice-tax-prep`は請求書・経費準備（税務代理行為に踏み込まない前提）が中心だが、本件は提出まで踏み込む点で別物。Star数330〜372（出典間で差）、最終更新2026-03-21頃。**2026-12-04追記**：README本体でMITライセンスと確認できブロッカーは解消。ただし「提出まで自動化する範囲に踏み込むか」はライセンスではなくユーザー自身の方針判断（自分の申告であっても提出という後戻りしにくい行為をAIにどこまで委ねるか）のため、ドラフト化は引き続きユーザー確認待ちとする（詳細は`backlog.md`参照）
- ★Misoca MCP連携（2026-12-06調査、弥生株式会社公式、[yayoi-kk.co.jp](https://www.yayoi-kk.co.jp/seikyusho/scene/mcp/)、2026-09-15より有料プラン向け提供開始）：Claude・Cursor・Notion AI等からMCP経由でMisocaの請求書を作成・検索・編集できる公式SaaS機能。Excel/Googleスプレッドシートの請求リストから一括生成も可能。個人事業主の請求書作成を直接自動化できる点が既存の会計系公式MCP（freee・マネーフォワード）と異なる新規性。`invoice-tax-prep`ドラフトに実装参考として反映済み
- ★[Harvest MCP公式コネクタ](https://claude.com/connectors/harvest-mcp)（2026-12-25調査、claude.comマーケットプレイス掲載・[Harvest公式サポート記事](https://support.getharvest.com/hc/en-us/articles/46293697226381-Harvest-MCP)でも案内あり）：世界的に使われる時間管理・請求書サービスHarvestの公式MCP。Claude上で工数記録・プロジェクト/予算確認・請求書ドラフト作成ができ、他人の工数は編集不可・削除時は確認を求める・請求書は下書きのまま人がレビューして送信という安全設計。既出の`cc-session-tools`/`daily-reflection`/`ccstory`（セッションログからの工数推定）とは異なり、工数記録と請求書発行を同一サービス内で一体化した公式連携という点が新規。ただし英語圏サービスで日本語UIなし・確定申告/インボイス制度対応は未確認のため日本語ユーザーへの適用性は限定的（`invoice-tax-prep`ドラフトの「海外ツール版」参考程度）。非公式の第三者製`ianaleck/harvest-mcp-server`とは別物のため混同注意
- ★[makz81/spendlog](https://github.com/makz81/spendlog)（2026-12-27調査、MIT・GitHub本体で直接確認済み・npm `spendlog-mcp`・README記載ツール数は38〜43件とソースにより揺れあり）：個人事業主・フリーランス向けの支出管理・予算管理・請求書作成MCPサーバー。データはローカルSQLite保持、PDF請求書・CSV/DATEV出力に対応。既出のMisoca/Harvest/Toggl等のSaaSホスト型と異なり完全ローカル・OSSでMITライセンス確認済みという新規性。`invoice-tax-prep`ドラフトの実装参考候補だが、採用実績は極小（npm週間DL約40件、star数不明）でメンテナンス継続性は未知数
- ★[TrackingTime MCP Server](https://github.com/TrackingTime/mcp)（2026-12-28調査、GitHub本体直接確認済み・ライセンス未確認・★0、時間管理SaaS「TrackingTime」公式リモートMCP）：タイマー・タイムシートに加え休暇申請・経費記録・リテイナー残高管理・請求書送信まで1つのMCPでカバーする点がToggl/Harvestとの差分。実績は未知数で継続確認が必要
- ★[Claude Personal Finance](https://techcrunch.com/2026/11/05/Claude-can-now-analyze-your-spending-with-its-new-personal-finance-tool/)（2026-12-31調査、Anthropic公式、2026-11-05発表。Plaid経由で銀行・クレジットカード口座を連携し支出分析ができる機能。米国Pro/Max/Ultra向けβ、read-only設計で送金・投資は不可）：既出の会計系MCP（freee/Misoca/Harvest/spendlog等）はいずれも記帳・請求書作成寄りだが、Anthropic自身が提供する「個人の支出分析」機能という点が新規。日本未提供・スキル移植対象ではないが、`invoice-tax-prep`ドラフトの経費仕分け・確定申告準備フェーズのベンチマークとして参考価値あり

### note・コンテンツ制作
- ★[jamditis/claude-skills-journalism](https://github.com/jamditis/claude-skills-journalism)（journalism-core内`fact-check-workflow`/`source-verification`、2027-01-01調査、MIT・GitHub本体でLICENSE直接確認済み・★498・fork78・16スキル構成、最終コミット2026-12-29で活発）：主張を1件ずつ抽出し一次証拠収集→評価→訂正まで行う`fact-check-workflow`と、SIFT法＋ディープフェイク/C2PA検証でソースの真正性を確認する`source-verification`の2スキル。既出の`note-boss`7工程には「公開前の事実確認・ファクトチェック」工程が皆無で、そのギャップを埋める初の実装候補。`note-research`/`note-editor`への工程追加候補として有望
- ★[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)（2026-12-26調査、MIT・GitHub本体をclone確認済み・Trendshift掲載・CI稼働中で2026-12-26当日にもコミットがあり活発、star数はバッジ表示のみでAPI未到達のため確認不可）：ブランドカラー・フォントを自動反映し、エディトリアル品質のダイアグラム（HTML+SVG単一ファイル）を生成するAgent Skill。54種類の図解タイプに対応し、drawio/Mermaid/Excalidraw/PlantUMLからのインポートにも対応。既出の図解系候補（`Agents365-ai/drawio-skill`／`yuukiishikawa/business-figures-ja`／`antvis/chart-visualization-skills`）より「自サイトの配色・フォントを読み取って反映する」エディトリアル指向が強く、`note-thumbnail`拡張の実装候補として新規性あり
- ★[finelagusaz/proofread-ja](https://github.com/finelagusaz/proofread-ja)（2026-12-20調査、MIT・一部`references/jtf-style.md`のみCC BY 4.0・★8・最終コミット2026-12-14で活発）：JTF（日本翻訳連盟）日本語標準スタイルガイド準拠の校正を行う`proofread-ja`（誤字脱字・表記揺れ・文法）と、小説/ブログ/技術文書/ビジネス等モード別に推敲する`refine-ja`の2スキル構成。既出のstop-ai-slop-jp／yomiyasu／natural-japanese／humanizer-ja（いずれもAI臭除去・文体修正が主眼）と異なり、業界標準スタイルガイド準拠という切り口が新規。`note-editor`の校正工程強化の実装候補。取り込む場合は一部ファイルがCC BY 4.0である点に留意
- ★[antvis/chart-visualization-skills](https://github.com/antvis/chart-visualization-skills)（antv-infographicスキル、2026-12-20調査、MIT・★556・コミット65件で活発）：テキストからインフォグラフィックを生成するAIエージェント向けSkill集。比較・時系列・階層・関係等50種類以上のテンプレートに対応。既出`note-thumbnail`（HTML/SVGのブランドカードのみ）・`business-figures-ja`/`drawio-skill`（概念図・技術図解）とは異なり、本文中に貼る本格的なインフォグラフィック生成に特化している点が新規
- note pro MCP（β）（2026-12-09調査、note公式、2026-11-26発表）：note pro契約企業限定で、Claude/ChatGPTのカスタムコネクタから記事入稿（Word/Googleドキュメント/Notion原稿→下書き化）、マガジン一括整理、PV・読了率分析が可能。既出の非公式note MCPサーバー（規約・セキュリティ懸念で不採用）とは異なりnote公式が初めて提供する正式MCP連携という点で新規性があるが、note pro契約前提のため現状は個人利用の対象外。note公式の動向ベンチマークとして記録
- ★[iKora128/stop-ai-slop-jp](https://github.com/iKora128/stop-ai-slop-jp)（2026-12-09調査、MITライセンス確認済み・最終コミット2026-06頃）：hardikpandya/stop-slop（英語版）の日本語版フォーク。SKILL.md＋phrases.md/structures.md/examples.mdで日本語特有のAI臭（体言止め見出し・対比の多用・段落の均質化等）を検出・採点。既出のhumanizer/no-ai-slopは英語ベースのため、日本語専用実装という点でnote-editorの検出ルール強化に使える新規性あり
- ★[SE Ranking×Planable「Claude SEO/Content Skills」](https://github.com/seranking/seo-skills)（2026-11-25調査、MIT）：SEO企業公式の32種スキル群。SEO記事ブリーフ作成（キーワード・SERP分析・競合分解・内部リンク計画・AI検索(AI Overview/LLM citation)向け切り口）という、既存7工程（リサーチ→企画→執筆→編集→集客）に無い「SEO設計・ブリーフ化」「AI検索最適化(GEO)」工程。note自体のSEO効果は限定的だが、`note-research`/`note-planner`の拡張工程の参考として有望
- 過去記事の文体パターンを抽出してスキル化し再利用する事例（2026-10-22調査）：`note-writer`に「自分の過去記事から文体を学習する」工程を追加するアイデア。おすすめ度4
- note記事の執筆〜入稿・公開までの自動化手順（2026-10-22調査）：Playwrightでの自動投稿に触れるが、note利用規約上の扱いが未確認のため「要注意」。公開前の目視確認は必須という立場は`note-boss`の運用方針と一致
- 公開前ファクトチェック/リーガルチェック（2026-11-29調査、発想参考）：`daymade/claude-code-skills`のfact-checker（MIT・約1300★、記事の主張・数字を検証）、Legal/Libel Risk Checker（ライセンス未確認、名誉毀損・プライバシーリスクを赤旗チェックリスト化）。既存7工程（リサーチ→企画→執筆→編集→集客）に無い「公開前の正確性・法的リスク確認」工程。有料記事・スポンサー記事の保険として参考価値あり
- ★[note-serial-monetization](https://www.skills.sh/kimny1143/claude-code-template/note-serial-monetization)（2026-11-23調査）：連載noteの無料/有料の線引きと価格設計（稀少性に応じた100〜1,980円の価格帯提案、安価スタート→値上げ運用）をAIに判断させる発想。既存7工程（リサーチ→企画→執筆→編集→集客）は構成・切り口までで「どこで切って何円にするか」というマネタイズ設計を持たないため新規性あり。ただしインストール34件・スター4件と採用実績が極小でライセンス未確認のため、コードを直接取り込むのではなく価格設計ロジックのみを参考にする方針が安全
- note公式「AI参照」収益還元プログラム（2026-11-30調査、[Impress Watch](https://www.watch.impress.co.jp/docs/news/2157450.html)、2026-11-18発表）：AIが回答生成時に記事を「参照」した実績に応じて対価を分配する新スキーム（2025-08開始の「AI学習データ提供制度」とは別物で、学習拒否クリエイターも対象）。対象は2026年4〜7月参照分、支払いは12月中旬。スキル化対象ではないが、副業のnote収益戦略を考える記事ネタ（`note-research`のリサーチ素材）として有望
- ★Anthropic公式「draft-content」スキル（2026-12-04調査、[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)内）：ブログ/SNS/メルマガ/ランディングページ/プレスリリース/ケーススタディをチャネル別フォーマット＋SEO提案付きで一括ドラフト生成。`note-boss`は「note記事」特化の一気通貫チームだが、これはAnthropic公式のマルチチャネル横断スキル。スキル移植対象ではなく`note-promoter`の多チャネル展開（メルマガ化等）を検討する際のベンチマークとして有望
- ★AgriciDaniel/claude-blog（2026-12-04調査、MIT、オーケストレーター1＋サブスキル31の大規模構成）：記事執筆に加え「5カテゴリ100点満点の品質/SEO/E-E-A-T/AI引用(GEO)スコアリング」「サイト全体の健全性監査（孤立ページ・トピック重複・コンテンツ陳腐化検知）」「編集カレンダー作成」「Gemini TTSによる音声ナレーション生成」を持つ。`note-editor`にはこの採点・監査機能が無く、`note-boss`には編集カレンダー機能が無いため新規性あり。ただしBRAND.md/VOICE.md等を外部テキストとして読み込む設計に関する指摘があり、導入前のファイル内容確認が必要。star数は出典間で319〜1365と不一致のため本体確認済みの数値のみ参考にする
- ★[humanizer](https://github.com/blader/humanizer)（2026-12-06調査、MIT・スター4万〜6万超）：AI文章特有の29パターンを検出し自然な文体に修正するClaude Codeスキル。特定個人の文体を学習・再現する「voice calibration」機能を持つ。既出の「過去記事の文体パターン抽出事例」より具体的・実装済みのOSSツールで、`note-editor`の「AIっぽさを消す」工程を直接強化できる実装候補として有望
- ★[no-ai-slop](https://github.com/petergyang/no-ai-slop)（2026-12-08調査、MIT）：「AではなくB」構文・思わせぶり前置き・曖昧な出典表示など20種以上のAI文章パターンを検出・除去するClaude Code/ChatGPT/Codex対応スキル。「/no-ai-slop」で編集、「is this slop?」で検出のみという二段モードがhumanizerに無い新規性。`note-editor`強化の実装候補として、humanizerと合わせて次回以降検討
- ★[nanaism/yomiyasu](https://github.com/nanaism/yomiyasu)（2026-12-11調査、MIT・GitHub本体でライセンス直接確認済み、ALGO ARTIS社開発、2026-12-10最終更新）：AI生成の不自然な日本語（曖昧な主述関係・比喩の不具体さ・過剰な装飾）を、禁止語リストではなく文構造そのものの立て直し（省略された主体の復元等）で直すスキル。既出のstop-ai-slop-jp（検出・採点中心）・humanizer（英語ベース）と異なり、日本語の文構造を書き直す専門ツールという新規性。`note-editor`強化の実装候補
- ★[coji/natural-japanese](https://github.com/coji/natural-japanese)（2026-12-11調査、MIT・GitHub本体でライセンス直接確認済み、2026-11-06最終更新）：ビジネス文書向け日本語校正スキル。12条の「文体憲法」を執筆前に適用し、sudachipyの形態素解析スクリプト(lint.py)で定型句・翻訳調を機械検出する点が既出候補（ルールベースの事後チェック中心）に無い新規性。`note-editor`強化の実装候補
- ★[sergebulaev/x-skills](https://github.com/sergebulaev/x-skills)（2026-12-12調査、MIT確認済み・★217・2026-12-04最終コミット、姉妹プロジェクトlinkedin-skills（★400+）あり）：「文体エンジン＋承認前チェック」方式のX(旧Twitter)運用スキル9種。x-content-planner（週単位の投稿計画）、x-repurposer（他媒体記事をXスレッドに変換）、x-audience-insights（Apify連携で自分のニッチ・競合の実データ分析）、x-hook-extractor（バイラル投稿のフック抽出）等。`note-promoter`は現在「宣伝文を1本作る」だけだが、本スキル群は「記事公開後のX集客設計・継続運用」を体系的に支援する点が新規（AI臭除去系のx-humanizerは既出分野と重複するため対象外）
- ★[alonw0/web-asset-generator](https://github.com/alonw0/web-asset-generator)（2026-12-12調査、MIT確認済み・★552・Awesome Claude Code掲載）：ロゴ・テキスト・emojiからfavicon全サイズ・OGP/SNSシェア画像を自動生成するPython製スキル。アクセシビリティ検証・フレームワーク別HTMLタグ組込みまで対応。`note-thumbnail`は現在HTML/SVG手作りのため、サムネイル生成パイプラインの自動化候補として新規性あり（出力は汎用画像でnote向けブランド調整は別途必要）
- ★[yuukiishikawa/business-figures-ja](https://github.com/yuukiishikawa/business-figures-ja)（2026-12-13調査、MIT・直接clone確認済み・公開直後(本日push)・star0）：note記事本文に貼る「概念図」（比較・構造・順番・循環・状態等23パターンの2×2図・シーケンス図等）を型選定→配置ルール→PNG化→フォント実測のはみ出し/重なり検査まで一気通貫で生成する図解特化スキル。既存`note-thumbnail`はブランドカラーのサムネイルカード生成のみで、記事本文内の概念図生成という別工程を持つ点が新規性。note.comへのアクセスを行わずローカル生成のみのためToS懸念なし
- ★[gonta223/humanizer-ja](https://github.com/gonta223/humanizer-ja)（2026-12-15調査、MIT・★167）：既出`blader/humanizer`（英語）の日本語特化フォーク。本家humanizerのIssueトラッカーで日本語対応要望が「プロジェクトの方向性と異なる」としてクローズされたため作られた経緯がある（GIGAZINE記事2026-05-30で確認）。30パターン検出＋誤検知ガード（正当な文章を書き換えすぎない仕組み）＋「削除後に何を入れるか」の具体的指示を持つ。既出のstop-ai-slop-jp（検出・採点中心）・yomiyasu（文構造の立て直し）・natural-japanese（執筆前の文体憲法）のいずれとも異なり「英語版humanizerの日本語直接移植版」という立ち位置が新規。`note-editor`強化の実装候補
- ⚠️[shimayuz/note-com-mcp](https://github.com/shimayuz/note-com-mcp)（2026-12-13調査、ライセンス未確認・LICENSEファイルなし・★32・2026-11-14最終push）、[sekiguchimend/note-mcp](https://github.com/sekiguchimend/note-mcp)（2026-12-13調査、MIT・★0・2026-10-23最終push）：いずれも非公式note自動化MCP。前者はPlaywrightのheadlessログインでスキ・コメント・下書き投稿等を自動操作、後者はさらにbot検知回避(stealth・CAPTCHA自動解決・2FA自動取得)を前面に出す設計で、note利用規約が禁じる不正アクセス・スパム行為に抵触するおそれが強い。★は付けず不採用、次回以降の重複調査回避のため記録のみ
- ★[Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill)（2026-12-17調査、MIT・Star History約10.6k・最終コミット2026-12-13、GitHub本体をclone確認済み）：自然言語・コード・Terraform/K8s・SQL・OpenAPI等から編集可能な`.drawio`図を生成し、Mermaid変換・PNG/SVG/PPTX/HTML出力まで対応する汎用図解スキル。note専用ではないが、既出の`yuukiishikawa/business-figures-ja`（概念図23パターンに特化）とは別アプローチ（技術資料・設計情報からの図解生成）で、`note-thumbnail`／記事本文の図解工程を補う候補として新規性あり。draw.ioデスクトップCLIという外部依存に要注意
- ★[zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude)（2026-12-18調査、MIT・star約12.4k）：AI検索（Perplexity/ChatGPT等）での引用されやすさ採点・AIクローラー分析・スキーマ生成・プラットフォーム別最適化・PDFレポート化までを行うGEO(Generative Engine Optimization)特化スキル。既出のSE Ranking SEO Skills／AgriciDaniel/claude-blogのGEO機能より範囲が広く、`note-research`/`note-planner`のAI検索露出対策強化の実装候補として新規性あり
- ★[jzOcb/writing-style-skill](https://github.com/jzOcb/writing-style-skill)（2026-12-18調査、MIT・star279）：「AIが下書き→人が編集→差分からルールを自動抽出→SKILL.md自体を自動更新」という自己学習型の文体模倣スキル。既出のhumanizer系（固定ルールでAI臭を除去するのみ）とは異なり、`note-writer`/`note-editor`がユーザー自身の文体を継続的に学習していける点が新規性あり
- [Upload-Post/upload-post-skill](https://github.com/Upload-Post/upload-post-skill)（2026-12-18調査、MIT・star43）：Upload-Post社の正規APIを経由してX等へ実際に投稿まで行うスキル（note.com自動投稿と違い公式API連携のため規約リスクが低い）。既出の`x-skills`（文案作成止まり）に対し投稿実行まで一気通貫な点が差分だが、別途外部サービスのアカウント・API契約が必要。`note-promoter`拡張の実装参考として記録
- ⚠️[drillan/note-mcp](https://github.com/drillan/note-mcp)（2026-12-17調査、MIT・最終コミット2026-12-03）、[nanameru/note-article-skill](https://www.skills.sh)（skills.sh掲載、★1・install1）：いずれもPlaywrightでnote.comにブラウザログインし下書き作成〜自動公開までを行う非公式スキル/MCP。DISCLAIMER明記はあるが既存の「note自動投稿は規約上不採用」方針に該当するため不採用、記録のみ
- ★[shinpr/mcp-image](https://github.com/shinpr/mcp-image)（2026-12-19調査、MIT・GitHub本体直接clone確認済み・★214・最終コミット2026-12-18で活発）：Gemini/OpenAI/BytePlus Seedreamに対応した画像生成・編集MCP。短いプロンプトを構図・照明等を補った詳細プロンプトに自動変換してから生成する点が特徴で、プロンプト作成用のAgent Skillも同梱。既存`note-thumbnail`（ブランドカラーのHTML/SVGカード生成）・`business-figures-ja`/`drawio-skill`（概念図・技術図解生成）はいずれも「図解」止まりで、記事に貼る写真・イラスト等の実写調/イラスト調画像そのものの生成は未カバー。`note-thumbnail`拡張の実装参考候補として記録
- ★[Hao0321/claude-skill-social-post](https://github.com/Hao0321/claude-skill-social-post)（2026-12-23調査、MIT・GitHub本体確認済み・★949・fork200）：学習した自分の文体を元にSNS投稿文を計画・作成し、確認後に投稿するワークフロー型スキル。既出の`sergebulaev/x-skills`より活発度が高く、`note-promoter`のSNS集客工程強化の実装参考候補。README/UIが繁体字中国語のため日本語への翻案が必要
- ★[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)（2026-12-24調査、GitHub本体README直接確認済み・MIT・star数は出典間で23,675〜28,355と幅がある大規模プロジェクト、25サブスキル・18専門エージェント構成）：技術SEO監査・E-E-A-T・Schema.org・GEO(AI Overviews最適化)・ローカルSEO・ECまで対応するサイト全体のSEO監査特化スキル。`/seo content-brief`でキーワード・構成・内部リンク計画つきブリーフを生成、`/seo geo <url>`でAI検索最適化診断ができる。既出の同一作者`AgriciDaniel/claude-blog`（執筆・採点・編集カレンダー中心）とは「サイト全体を監査する」側という別物。`note-research`/`note-planner`のGEO/SEO工程強化の実装参考として有望
- ★[lyndonkl/claude](https://github.com/lyndonkl/claude)（advisory-editスキル、2026-12-28調査、MIT・★221）：文章構成・文法誤りの指摘や言い換え提案は行うが、依頼がない限り原文を書き換えない「advisory-only」設計。既出のhumanizer系（検出→書き換え型）と逆の「提案はするが勝手に直さない」安全重視のインタラクションパターンが新規。`note-editor`の将来的な設計参考

### チームの業務効率
- ★ClickUp公式コネクタ（[claude.com/marketplace/connectors/clickup](https://claude.com/marketplace/connectors/clickup)、2026-12-30調査、Anthropic verified marketplace掲載）：タスク・ドキュメント・チャットを自然言語で検索・作成・更新できる公式コネクタ。既出のAsana／monday.com／Linear公式コネクタ（2026-12-28記載）と並ぶ主要PMツールでありながら未収録だった。非OSSコネクタのためライセンス適用外・サインイン必須。`pm-ai-kit`のタスク管理連携提案ネタとして有望
- ★Sansan MCPサーバー（2026-12-26調査、Sansan公式、[webtan.impress.co.jp](https://webtan.impress.co.jp/n/2025/11/25/51730)・[PR TIMES](https://prtimes.jp/main/html/rd/p/000000821.000049627.html)で確認、2025-11-21発表・2026-04にContract One向け拡張）：Microsoft CopilotやClaude等から名刺・ビジネスデータベースを直接検索・分析できる企業向け公式MCP。契約管理クラウド「Contract One」向け拡張では審査時間を約40%削減した社内実績が紹介されている。既出のSalesNow MCPサーバー（企業データベース系）とは異なる「名刺・契約データ」という切り口で、`dx-consulting-framework`/`research-kit`の企業研究・営業リード調査、クライアント提案ネタとして新規性あり。エンタープライズ商材のため公開GitHubリポジトリはなくライセンス確認は不可（SaaSコネクタのためHarvest/Toggl同様の扱い）、個人副業での直接利用は限定的
- ★Claude Motion／Claude Data GA（2026-12-22調査、Anthropic公式、[Claude Motion changelog](https://claude.com/changelog/claude-motion-is-now-generally-available)（2026-12-17 GA）・[Claude Data changelog](https://claude.com/changelog/claude-data-generally-available)（2026-11-10 GA）、いずれもTeam/Enterpriseプラン対象）：Claude Motionはグラフ・テキスト・図形・画像をコードベースのアニメーションに変換する機能（単語・数値・タイミングを後から編集可能）、Claude Data（旧Claude Dashboards）はライブ共有ダッシュボード・認定クエリ等を備えたGA版データダッシュボード機能。既出のClaude Sheets/Whiteboards/Meetings・Artifactsアプリ化とは別物で、「診断結果を動画・ライブダッシュボードで見せる」という新しい納品物形態。スキル移植対象ではなく`dx-consulting-framework`/`spot-consulting-kit`の診断レポート納品形態のベンチマークとして記録
- ★[SalesNow MCPサーバー](https://salesnow.jp/mcp/)（公式プレスリリース[PR TIMES](https://prtimes.jp/main/html/rd/p/000001379.000049221.html)で一次情報を直接確認・2026-12-21調査）：日本初を謳う企業データMCPサーバー。1,400万件超（一部ページでは1,600万件超と更新表記あり）の企業データをClaude Code/Desktop/Cursorから直接検索可能、クレジットカード登録不要で月500クレジットまで無料。既出のBacklog／kintone／Chatwork等の国内SaaS公式MCPとは異なる「企業データベース」系の公式連携で、`dx-consulting-framework`/`research-kit`の企業研究・営業リード調査、AIコンサル提案ネタに直結する新規性あり（backlog.md 2026-11頃の未検証メモから今回のPR TIMES一次情報確認で★へ格上げ）
- ★[getagentseal/founder-playbook](https://github.com/getagentseal/founder-playbook)（2026-12-09調査、MITライセンスをGitHub本体で確認済み・★828・フォーク157）：Mom Test/Lean Startup/Traction/StoryBrand/Made to Stick等15冊のビジネス書をSKILL.md化し、入口の「diagnose」メタスキルが状況に応じて最適フレームワークへ自動振り分ける構成。既出の経営フレームワーク系4件（DogInfantry/sruthir28/gcamilo/anotb、いずれもMBB型）とは異なるスタートアップ・マーケティング実務書ベースという別系統で新規性あり。`dx-consulting-framework`/`spot-consulting-kit`の診断メニュー拡張の参考候補
- ★議事録→Issue自動起票（techaide.jp／Qiita事例）：「30分→5分」「週5時間削減」という具体的数字付き。pm-ai-kitの議事録整理をMCP連携で完全自動化する設計図であり、AIコンサルとしてクライアントに提案する際の一枚目スライド候補
- Slack公式MCP導入実践／Async Standupワークフロー：チーム向け提案の具体的な導入手順・ROI訴求ネタ
- claude-skills/project-management：pm-ai-kitとの機能重複比較に使える
- Claude Code部署別・業種別活用事例10選：業種別トークの元ネタ
- **meeting-to-action**：議事録→課題→Action→担当→期限→Issue化（`pm-ai-kit`①の拡張候補）
- ★Notion→GitHub Issue→Claude Code Action自動実装事例（2026-10-22調査）：全員がClaude Codeを直接使うハードルを避ける段階的導入の具体例。AIコンサル提案ネタとして有望
- Claude Code×freee/HubSpot/SlackのAPI連携による部門横断automation事例（2026-10-22調査）：`dx-consulting-framework`の提案ネタに使える具体例
- Claude Code×Slack公式連携（2025-12-08研究プレビュー、2026-10-22調査で確認）：コーディングタスク特化のため今回のユーザー業務とはズレるが、開発チームを持つクライアント向けの提案ネタとして一応メモ
- ★[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)（2026-10-25調査、Anthropic公式・Apache-2.0）：営業・法務・財務・データ分析・マーケティング等11分野以上のプラグイン集。Anthropic公式でライセンス的にも取り込みやすく、財務/法務/データ分析系は`dx-consulting-framework`/`spot-consulting-kit`のクライアント提案ネタとして相性が良い。範囲が広いため次回以降に個別プラグインを絞って調査予定
- ★[Claude for Small Business](https://www.anthropic.com/news/claude-for-small-business)（2026-11-25調査、Anthropic公式発表2026-05-13）：中小企業オーナー自身が使う想定で、QuickBooks/Google Workspace/HubSpot/DocuSign等に直結したキャッシュフロー予測・請求督促文作成（レビュー後送信）・契約書リスク条項の平易な要約・リード優先度付け等の業務リストを提供。スキル移植対象ではないが、`dx-consulting-framework`/`spot-consulting-kit`の診断レポート項目設計のベンチマークとして有望
- ★Claude Meetings／Claude Whiteboards／Claude Sheets（2026-11-27調査、Anthropic公式、2026-11-10/12発表、Team/Enterprise向けベータ）：Claudeがビデオ会議（Google Meet等）に参加者として参加し、会話中にリアルタイムでメモ・要約・ホワイトボード（タイムライン・担当者・期限付き）を作成する機能。`pm-ai-kit`の議事録整理は事後処理の下ごしらえだが、本機能は「会議中にリアルタイムで構造化する」という一段進んだ方向性をAnthropic自身が製品化した動き。スキル移植対象ではなく、`pm-ai-kit`/`dx-consulting-framework`のクライアント提案ネタのベンチマークとして有望
- ★Skills over MCP／Tasks／Elicitation GA（2026-11-29調査、Anthropic公式、2026-11-24発表）：MCPサーバーがツールと一緒にスキルも配布できる仕組み（パブリックベータ）、長時間処理のバックグラウンド実行（Tasks）、課金・削除等の承認をユーザーに求める仕組み（Elicitation）が一般提供開始。`mcp-builder`スキルが前提とする設計パターンの更新、クライアントへのMCP説明資料・DX提案ネタのベンチマークとして有望
- 提案書・RFP対応スキル（2026-11-29調査、発想参考・要検証）：`mohitagw15856/pm-claude-skills`のconsulting-proposal（MIT表記）、`OneWave-AI/claude-skills`のclient-proposal-generator、`alirezarezvani/claude-skills`のrfp-responder。`pm-ai-kit`6機能（議事録・言いにくい文面・比較検討・進捗報告・要件整理・リスク洗い出し）に「提案書・RFP対応」工程が無く、AIコンサル受注活動に直結する新工程。star数・ライセンス・メンテ状況は未検証のため導入前に要確認
- 要件発掘・ヒアリング技法スキル（2026-11-29調査、発想参考）：`aiskillstore/marketplace`のrequirements-elicitation、`melodic-software/claude-code-plugins`のelicitation-methodology＋interview-conducting（AIがステークホルダー役を演じてヒアリング練習ができる機能つき）。`pm-ai-kit`の要件整理は既存情報の整理が中心だが、能動的な質問設計そのものを扱う点が新しい。`dx-consulting-framework`の診断（ヒアリング）フェーズ強化に使える可能性
- ★Artifactsのデスクトップ/Windowsアプリ化（2026-11-30調査、Anthropic公式、[2026-11-24発表](https://claude.com/resources/articles/install-as-app)、Team/Enterpriseベータ）：コード不要でArtifactを独自アイコン・ウィンドウ・通知を持つインストール型アプリに変換できる機能。既出のClaude Sheets/Whiteboardsよりさらに一歩進み、「SMEにノーコードで簡易業務アプリを作って渡す」という提案デモ・納品物の形を実演できる点で`dx-consulting-framework`/`spot-consulting-kit`に有望。要検証（β版の安定性・配布運用面、HIPAA等の対象外条件）
- Claude Ship（2026-11-30調査、Anthropic公式、[2026-11-23発表](https://claude.com/resources/articles/introducing-claude-ship)、Team/Enterpriseベータ）：既存のCode ReviewにPR Steward（CI失敗・コンフリクト対応の自動修正push、マージはしない）とClaude Approvals（定型変更の自動承認ポリシー）を追加。開発チーム限定機能で非技術SMEへの直接提案には使いにくいが、開発チームを持つ中堅企業向けDX提案の引用事例として参考メモ
- Claude Projects ベータ（2026-11-30調査、Anthropic公式、[2026-11-30発表](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)、Teamは12/9〜デフォルトオン）：コーディネーターチャットが作業を並行スレッドに分割し、各スレッドがプロジェクトの指示・過去決定・メモリを継承する仕組み。診断レポート＋提案書＋実装計画など複数文書に分かれるコンサル提案の並行生成に使える可能性があり参考メモ
- ★株式会社コミクス「Claude Code導入支援プラン」（2026-12-03調査、PR Times/Impress webtan発）：IT専任者不在の中小企業向けに、導入当日に動くものを作るセットアップ代行・セキュリティ設定支援・自社実践156スキルの定着支援までを一気通貫で提供する国内の副業・小規模コンサル事例。スキル移植対象ではないが`spot-consulting-kit`の商品設計・提供範囲の直接的な参考モデルとして有望
- ★Agent Skillsの組織向け配布・パートナー製スキルディレクトリ（2026-12-04調査、Anthropic公式、[organization-skills-and-directory](https://claude.com/blog/organization-skills-and-directory)・[skills](https://claude.com/blog/skills)、2025-12-9/12-18発表）：管理者がスキルを組織全体に一括配布し個人単位でON/OFF制御できる機能と、Notion・Canva・Figma・Atlassian等のパートナー製スキル集(claude.com/connectors)が新規。既出の「Skills over MCP」とは別物。「クライアント企業へのスキル導入設計・ガバナンス設計支援」という`dx-consulting-framework`の新しい提案ネタになる
- ★Atlassian Rovo MCP GA＋Atlassian Skills for Claude（2026-12-04調査、[atlassian.com公式発表](https://www.atlassian.com/blog/announcements/atlassian-rovo-mcp-ga)）：Jira/Confluence/Bitbucket向けの公式MCP・スキル・「Claude Agent for Jira」。既出のSlack公式MCP／Notion MCPはカバー済みだがAtlassian系は未調査だった。`pm-ai-kit`の提案ネタ（開発チームを持つクライアント向けの連携事例）として追加
- ★経営コンサルティング・フレームワーク系スキル4件（2026-12-04調査、いずれもGitHub本体確認済み）：`DogInfantry/claude-skill-management-consultant-b1`(Apache-2.0、★177、ケース面接・戦略フレームワーク・市場規模推定)、`sruthir28/enterprise-ai-skills`(MIT、★168、元McKinsey作、マッキンゼー流フレームワーク13種)、`gcamilo/management-consulting`(MIT、★137、構造化問題解決＋40以上のフレームワーク)、`anotb/management-consulting-plugin`(MIT、★70、マルチエージェント対応)。4件が別々に同種のMBB型経営戦略フレームワークを公開している点で需要の裏付けがあり、既存`dx-consulting-framework`/`pm-ai-kit`とは「経営戦略フレームワーク(MBB型)」という毛色の違いがある。独立スキル化ではなく`dx-consulting-framework`への機能追加候補として次回以降検討
- Lancers「miyabidec」（2026-12-04調査、国内個人/小規模事業者のClaude Code導入支援事例。税理士・建設業特化、「累計支援100社」を自称だがLancers上の実績表示は10件のみで自己申告の信頼性は要検証）：コミクスに続く国内副業コンサル事例として`spot-consulting-kit`の商品設計参考に追記（数値は鵜呑み厳禁）
- ★[ai-adoption-consultant](https://github.com/takusaotome/claude-skills-library)（2026-12-06調査、MIT・119スキル収録の活発なOSSライブラリ）：業界別・部門別・企業規模別・AIエージェントタイプ別の4軸でヒアリング→課題分析→提案書(エグゼクティブサマリー・ROI・3フェーズ導入計画)までをテンプレ化したAI活用提案コンサルタントスキル。`dx-consulting-framework`/`spot-consulting-kit`の診断レポート作成フローと直接重なる新規発見。同リポジトリ内の`change-management-consultant`・`itil4-consultant`も関連
- [danielbilsborough/agent-skills](https://github.com/danielbilsborough/agent-skills)（business-agent-os、2026-12-13調査、MIT・GitHub本体確認済み・star0・2026-11-10最終コミット）：非エンジニアの個人事業主・中小企業オーナー向けに「プレーンテキストのみで作る事業運営OS」（クライアント別フォルダ・日次ログ・Obsidian互換知識ベース・`/pickup`等のセッションコマンド）を提供し、同内容を読み取り専用MCPとしても配布。`dx-consulting-framework`/`pm-ai-kit`が「診断・提案の作り方」であるのに対し、こちらは「AIでスモールビジネス運営そのものを継続管理する基盤」という別レイヤーで新規性あり。ただしstar0・個人開発で実績の裏付けが薄いため★は付けず次回以降の検討候補とする
- ★[chatwork/chatwork-mcp-server](https://github.com/chatwork/chatwork-mcp-server)（2026-12-16調査、kubel（Chatwork運営会社）公式・MIT・★55・2026年4月公開）：国内中小企業で普及率の高いビジネスチャットChatworkをAIから操作する公式MCP（メッセージ取得・投稿等）。既出のSlack公式MCP／Notion MCP／Atlassian Rovo MCPはいずれも海外製ツール中心で、国内SME最大手級のチャットツールは未カバーだった。`dx-consulting-framework`/`pm-ai-kit`のクライアント提案ネタ（議事録・日報の自動配信連携）として、Slack非導入の国内中小企業向けの切り口に使える新規性あり
- ★[Backlog公式MCPサーバー](https://github.com/nulab/backlog-mcp-server)（Nulab公式、2026-12-17調査、★260・MIT・2026年8月にClaude公式コネクタ掲載・v0.12.0でOAuthモード追加）：国内中小企業で広く使われるタスク管理ツールBacklogの公式MCP。課題の参照・操作をClaude Codeから直接行える。既出のSlack/Notion/Atlassian Rovo/Chatwork各公式MCPはいずれも別ツール向けで、Backlog連携は未カバーだった。`pm-ai-kit`の進捗報告・タスク管理自動化のクライアント提案ネタとして新規性あり
- ★[kintone公式MCPサーバー](https://github.com/kintone/mcp-server)（サイボウズ公式、2026-12-17調査、★63・Apache-2.0）：既出の非公式サンプル（kintone Sample MCP Server）とは別物の、サイボウズ自身による公式版。Human-in-the-Loopの権限制御設計が特徴
- ★[Garoon公式MCPサーバー](https://github.com/garoon/garoon-mcp-server)（サイボウズ公式、2026-12-17調査、★10・Apache-2.0）：kintoneと組み合わせることで社内ポータルの自動生成が可能。国内SME向けグループウェア連携の新規ネタ
- ★[onewave-ai/claude-skills](https://github.com/onewave-ai/claude-skills)（ai-readiness-assessment／meeting-to-tasks、2026-12-18調査、MIT・star482・最終コミット2026-12-04）：6軸でAI導入準備度を評価する診断スキルと、議事録から担当者・期限付きタスクを抽出しLinear/GitHub Issues形式で出力するスキルのセット。`dx-consulting-framework`の診断軸補強、および既存backlog「meeting-to-action」（未着手）候補の実装参考として新規性あり
- ★[wondelai/skills](https://github.com/wondelai/skills)（2026-12-18調査、MIT・star約3.6k）：Jobs-to-be-Done・Lean Startup・Blue Ocean Strategy・StoryBrand等ベストセラー経営書50種をスキル化した62件のコレクション。既出のMBB型経営フレームワーク系4件とは異なる「マーケティング・プロダクト検証」系の提案ネタで、`dx-consulting-framework`/`spot-consulting-kit`の診断メニュー拡張の参考候補（`founder-playbook`と近い系統だが別の書籍群）
- Anthropic公式「Smart Reports」（Claude Enterprise、2026-10-28 GA）：チーム・期間・利用製品別の組織のClaude活用状況を自然言語で可視化する機能。スキル移植対象ではないが、`spot-consulting-kit`の「AI活用度診断」サービスの構成見本・提案デモ素材として参考価値あり
- ★[zairuilab/consulting-deck](https://github.com/zairuilab/consulting-deck)（2026-12-21調査、Apache-2.0・GitHub本体確認済み・★39）：マッキンゼー風コンサル資料を「結論先出しのストーリー構成＋検証済みチャート＋出典トレース＋スライド単位の品質チェック」でPowerPoint編集可能な形に自動生成するAgent Skill（45種類のセマンティックなページ契約を持つ）。既出の経営コンサルフレームワーク系4件（DogInfantry/sruthir28/gcamilo/anotb）は「フレームワークで考える」側だが、本件は「診断結果をクライアント向けPPT資料に落とし込む」出力生成側に特化しており新規性あり。`dx-consulting-framework`/`spot-consulting-kit`の診断レポート作成（現状Artifact/HTML中心）をPowerPoint納品にも対応させる場合の実装参考候補
- ★[w95/awesome-claude-corporate-skills](https://github.com/w95/awesome-claude-corporate-skills)（2026-12-23調査、MIT・GitHub本体確認済み・★379・2026-12-14最終コミットで活発）：経営・財務・人事・マーケ・営業・法務・調達・ドキュメント処理等14職種166個のSkill集（Claude Code/Cowork/API対応）。既出の`onewave-ai/claude-skills`/`wondelai/skills`と同系統だがカテゴリ網羅性が広く、調達カテゴリの`rfp-builder`・財務の`dd-meeting-prep`・法務の`meeting-briefing`等が既存backlogの「提案書・RFP対応スキル」候補群（未着手）の実装参考として有望
- ★[mediiiiium/mcp-jp](https://github.com/mediiiiium/mcp-jp)（2026-12-27調査、MIT・GitHub本体をclone確認済み・Awesome MCP Servers掲載、star数は確認できず）：公式MCPが存在しない日本のSMB向けSaaS（KING OF TIME・SmartHR・カオナビ・Mazrica Sales・invox・ジョブカン経費精算/ワークフロー・BASE・クラウドサイン・HERP Hire・board・HRMOS勤怠・Misoca・NotePM・KARTE・AKASHI等30以上）に独自実装したMCPコネクタのモノレポ。既出の単一ベンダー公式MCP（Chatwork／Backlog／kintone／Garoon等）と異なり、公式MCPが無い国内SME向けSaaSの隙間を広く埋める点が新規。`dx-consulting-framework`/`pm-ai-kit`の国内SME向けツール連携提案ネタとして有望だが、2026-10-27から保守モード（新規コネクタ追加停止）で、ほぼ全コネクタが実アカウントでの動作未確認と明記されており導入前の個別検証が必須
- ★[Asana／monday.com／Linear公式コネクタ](https://claude.com/marketplace/plugins/asana-connector)（2026-12-28調査、各社提供・Anthropic Verified・2025年11月掲載・非OSSのためライセンス適用外）：グローバル主要PMツール3社の公式コネクタ。既出は国内SME向け（Backlog/kintone/Chatwork等）中心でAsana/monday.com/Linearは未カバーだった。monday.comの「会議内容からのタスク自動作成・SLA監視・遅延リスク検出」が`pm-ai-kit`の進捗報告・リスク洗い出し拡張の実装参考として有望
- ★Unified Claude（Team/Enterpriseプラン一般提供・デフォルト有効化、2026-12-28調査、Anthropic公式changelog、GA 2026-11-12）：チャットとClaude Coworkの統合により、処理が必要になった時点でクラウド上に継続する仕組み。スキル移植対象ではないが`dx-consulting-framework`/`pm-ai-kit`のクライアント提案ネタ・ベンチマークとして記録
- ★[esa.io公式リモートMCPサーバー](https://docs.esa.io/posts/586)（2026-12-31調査、SaaS公式機能のためライセンス適用外・接続先`https://mcp.esa.io`・OAuth認証、チームOwnerの事前許可設定が必要）：日本の開発者・チーム向け情報共有ツールesa.ioの公式リモートMCP。記事検索・閲覧等が可能。既出の`mediiiiium/mcp-jp`（非公式・保守モード入り）やChatwork/Backlog/kintone/Garoon公式MCPとは異なり、esa.io自身が公式提供する点で安全性・継続性が高い。`pm-ai-kit`の議事録・ナレッジ共有連携の提案ネタとして新規性あり
- ★[DocBase公式リモートMCPサーバー](https://help.docbase.io/posts/3925317)（2026-12-31調査、SaaS公式機能のためライセンス適用外・接続先`https://mcp.docbase.io/mcp`・HTTPトランスポート対応）：日本の中小企業・チームで使われる社内wiki/ドキュメント共有ツールDocBaseの公式MCP。既出候補に同種の国内ドキュメント共有ツールが無く、esa.io同様「国内チームナレッジ共有ツールの公式連携」という新規の切り口

# line_archive_proposal - Design Spec

> Human-readable design narrative. Machine-readable execution contract: `spec_lock.md` (Executor re-reads before every SVG page; on divergence `spec_lock.md` wins).

## I. Project Information

| Item | Value |
| ---- | ----- |
| **Project Name** | line_archive_proposal |
| **Canvas Format** | PPT 16:9 (1280×720) |
| **Page Count** | 12 |
| **Design Style** | Mode: pyramid / Visual style: soft-rounded |
| **Target Audience** | 診療科教授(意思決定者)および医局メンバー(医師・研修医) |
| **Use Case** | 科内会議での「LINE資料アーカイブシステム」試験導入の提案プレゼン(投影+配布) |
| **Delivery Purpose** | `balanced` — 投影して説明しつつ、そのまま配布資料としても読める密度 |
| **Content Strategy** | balanced default — ソース原稿(提案企画書)の構成を尊重しつつ、pyramidモードで結論先行に再構成。事実はすべてソース由来 |
| **Created Date** | 2026-07-16 |

---

## II. Canvas Specification

| Property | Value |
| -------- | ----- |
| **Format** | PPT 16:9 |
| **Dimensions** | 1280×720 |
| **viewBox** | `0 0 1280 720` |
| **Margins** | left/right 60px, top/bottom 50px |
| **Content Area** | 1160×620 (60,50 → 1220,670) |

---

## III. Visual Theme

### Theme Style

- **Mode**: pyramid — 提案型。冒頭で「何を提案し何をお願いするか」を明示し、課題→解決→根拠(仕組み・安全性・コスト)→リスク開示→行動要請の順で支える。各ページに1行の結論(lead)を置く。
- **Visual style**: soft-rounded — 角丸カード(rx 12-16)、やわらかな面色、親しみやすいプロダクト調。医療チームへ「安心して使える道具」を紹介するトーンに合致。
- **Theme**: Light theme
- **Tone**: 誠実・落ち着き・親しみやすさ。誇張せず、制限事項も率直に示す。

### Color Scheme

| Role | HEX | Purpose |
| ---- | --- | ------- |
| **Background** | `#FFFFFF` | ページ背景 |
| **Secondary bg** | `#F2F8F7` | カード背景(淡ティール面色) |
| **Tint bg** | `#E3F0EE` | 章帯・強調カード背景・表ヘッダ |
| **Primary** | `#00796B` | 主色(医療系ティール)— タイトル装飾、アイコン、キー図形 |
| **Primary dark** | `#004D40` | 濃ティール — 見出し文字、カバー帯 |
| **Accent** | `#F5A623` | アンバー — 数値ハイライト、キー情報、After側マーク |
| **Secondary accent** | `#4DB6AC` | 淡ティール — 補助強調、図解の副要素 |
| **Body text** | `#263238` | 本文 |
| **Secondary text** | `#5C6B70` | 注釈・キャプション |
| **Tertiary text** | `#90A4AE` | 脚注・ページ番号 |
| **Border/divider** | `#D5E5E2` | カード枠・区切り線 |
| **Success** | `#2E7D32` | 肯定・After・チェックマーク |
| **Warning** | `#C05621` | 課題・Before・注意マーカー(焦げオレンジ、Accentと区別) |
| **LINE brand** | `#06C755` | LINEブランド緑 — LINEロゴ/チャットバブルのモチーフ限定 |

> 1ページ4色以内(ニュートラル除く)。60-30-10: 白+淡ティール面 60% / ティール主色 30% / アンバー強調 10%。

### Gradient Scheme

```xml
<!-- カバー・章面の淡い装飾のみ。多用しない -->
<radialGradient id="bgDecor" cx="80%" cy="20%" r="60%">
  <stop offset="0%" stop-color="#00796B" stop-opacity="0.10"/>
  <stop offset="100%" stop-color="#00796B" stop-opacity="0"/>
</radialGradient>
```

---

## IV. Typography System

### Font Plan

**Typography direction**: 日本語モダンサンセリフ(游ゴシック一族・コンコード)— ウェイトコントラスト(題700 / 本文400)で階層を作る。soft-roundedの「親しみやすいサンセリフ」の性格を、日本語環境で最も確実に再現できるPPT安全構成。

| Role | Japanese (CJK) | Latin | Fallback tail |
| ---- | ------- | ------- | ------------- |
| **Title** | `"Yu Gothic"`(Bold), `"Hiragino Kaku Gothic ProN"`(macOS preview) | Yu Gothic内蔵Latin | `Meiryo, sans-serif` |
| **Body** | `"Yu Gothic"`, `"Hiragino Kaku Gothic ProN"` | 同上 | `Meiryo, sans-serif` |
| **Emphasis** | same as Body(weight/colorで強調) | — | — |
| **Code** | — | `Consolas, "Courier New"` | `monospace` |

**Per-role font stacks**:

- Title: `"Yu Gothic", "Hiragino Kaku Gothic ProN", Meiryo, sans-serif`(weight 700)
- Body: `"Yu Gothic", "Hiragino Kaku Gothic ProN", Meiryo, sans-serif`(weight 400)
- Emphasis: same as Body
- Code: `Consolas, "Courier New", monospace`(P05のファイル名・フォルダツリー表記)

> Yu Gothic は Windows 8.1+ プリインストール、コンバータの安全リスト掲載済み。macOSプレビュー用に Hiragino Kaku Gothic ProN を1つだけ挟む。コンコード構成のため役割間の「似て非なるフォント混在」は発生しない。

### Font Size Hierarchy

**Baseline (unitless px)**: Body = **24**(`balanced` 固定値)

| Purpose | Ratio | Locked px | Weight |
| ------- | ----- | --------- | ------ |
| Cover title | 3x | **72** | Bold |
| Page title | 1.75x | **42** | Bold |
| Hero number | 2x | **48** | Bold |
| Subtitle | 1.33x | **32** | SemiBold/Bold |
| Lead(各ページの結論1行) | 1.25x | **30** | Medium(≥ body 必須) |
| **Body** | **1x** | **24** | Regular |
| Annotation / caption | 0.75x | **18** | Regular |
| Page number / footnote | 0.67x | **16** | Regular |

> 構造ロールは全ページ同一サイズ。lead は pyramid モードの毎ページ結論行として全ページで再帰するため専用スロット宣言。hero_number は P09 コストKPI・P07/P11 の大数字用。

---

## V. Layout Principles

### Page Structure

- **Header area**: y 50-130。ページタイトル(42px)+ lead(結論1行、30px)を左揃え。ティールの短いアクセントバー(60,58 付近)。
- **Content area**: y 150-640。カード/図解の主領域。
- **Footer area**: y 660-690。左: 出典・注記(16px tertiary)、右: ページ番号(16px)。

### Layout Pattern Library

| Pattern | Used on |
| ------- | ------- |
| Single column centered / negative-space | P12(クロージング)、P06(モック中心) |
| Asymmetric split (4:6) | P05(フォルダツリー × references.mdサンプル) |
| Three-column cards | P02(課題3点)、P07(3ステップ) |
| Comparison table | P03(Before/After) |
| Horizontal flow | P04(処理フロー)、P11(パイロット3フェーズ) |
| 2×2 grid cards | P08(セキュリティ4項目)、P09(KPI 4枚) |
| Numbered vertical list | P10(制限5項目) |

> 全ページ同型のカードグリッドに落とさない。P06/P12 は余白主導で緩急を作る。

### Spacing Specification

**Universal**: 安全マージン 60/50px、ブロック間 28-36px、アイコン-テキスト間 12px。

**Card-based**: カード間 24px、カード内パディング 24-28px、角丸 rx=14(全ページ統一)、3カラム幅 ≈370px、2×2カード ≈565×205px。

**Non-card**(P06/P12): 行送り1.6-1.8、余白で律動を作る。ブラウザモックは中央 ≈900px 幅。

---

## VI. Icon Usage Specification

### Source

- **Built-in icon library**: `tabler-filled`(fill・曲線ベース・丸み — soft-rounded と同族性格)。1デッキ1ライブラリ厳守。
- **Brand marks**: `simple-icons`(LINE / Google Drive の実ブランド言及のみ。汎用アイコンの代用禁止)
- **Usage**: `<use data-icon="tabler-filled/<name>" .../>`。プロジェクト `icons/` に同期済み(icon_sync 済・全実在確認済)。

### Recommended Icon List

| Purpose | Icon Path | Page |
| ------- | --------- | ---- |
| LINE投稿/チャット | `tabler-filled/message` | P01,P04 |
| Bot(公式アカウント) | `tabler-filled/message-chatbot` | P04,P07 |
| 本文抽出/資料 | `tabler-filled/file-description` | P04,P05 |
| AI要約 | `tabler-filled/sparkles` | P03,P04 |
| Drive保存(クラウド) | `tabler-filled/cloud` | P04 |
| 索引追記 | `tabler-filled/list-details` | P04,P05 |
| 閲覧ダッシュボード | `tabler-filled/dashboard` | P04,P06 |
| 流れて消える(時間) | `tabler-filled/clock` | P02 |
| 二重投稿(手作業) | `tabler-filled/copy` | P02 |
| 属人化 | `tabler-filled/user` | P02 |
| 解決/チェック | `tabler-filled/circle-check` | P03,P11,P12 |
| セキュリティ総論 | `tabler-filled/shield-check` | P08 |
| 最小権限 | `tabler-filled/lock` | P08 |
| 暗号化 | `tabler-filled/shield-lock` | P08 |
| 運用ルール | `tabler-filled/clipboard-list` | P08 |
| データ所有 | `tabler-filled/database` | P08 |
| コスト | `tabler-filled/coin-yen` | P09 |
| 無料枠 | `tabler-filled/rosette-discount-check` | P09 |
| 制限事項 | `tabler-filled/alert-triangle` | P10 |
| パイロット開始 | `tabler-filled/flag` | P11 |
| 運用期間 | `tabler-filled/calendar-event` | P11 |
| 評価 | `tabler-filled/zoom-check` | P11 |
| リンクタップ | `tabler-filled/click` | P07 |
| Google許可 | `tabler-filled/circle-key` | P07 |
| 原本へジャンプ | `tabler-filled/external-link` | P06 |
| 検索 | `tabler-filled/search` | P06 |
| タグ | `tabler-filled/label` | P06 |
| 期待効果 | `tabler-filled/bulb` | P12 |
| アーカイブ | `tabler-filled/archive` | P01,P05 |
| 月別フォルダ | `tabler-filled/folder` | P05 |
| 自動/手間ゼロ | `tabler-filled/bolt` | P03,P07 |
| LINEロゴ | `simple-icons/line` | P01,P04 |
| Google Driveロゴ | `simple-icons/googledrive` | P01,P04 |

---

## VII. Visualization Reference List

Catalog read: 71 templates

| Page | Template | Path | Summary-quote (verbatim from `charts_index.json`) | Usage |
| ---- | -------- | ---- | ------------------------------------------------- | ----- |
| P02 | vertical_list | `templates/charts/vertical_list.svg` | "Pick for 3-6 numbered key points each with a short description — design principles, core tenets, action items, key takeaways, recommendations, executive summary points. Skip for icon-style cards (use icon_grid) or sequential steps (use numbered_steps)." | 現状の課題3点(流れて消える/在庫化が手作業/属人化)を番号+説明で提示 — 実装は3カラムカードに翻案可 |
| P03 | comparison_table | `templates/charts/comparison_table.svg` | "Pick for 2-4 plans/products compared across many feature rows (dense matrix). Skip for pricing-tier marketing layout (use comparison_columns)." | Before/After を6項目×2列で対比 |
| P04 | process_flow | `templates/charts/process_flow.svg` | "Pick for 3-8 sequential steps connected by simple arrows — approval workflows, customer onboarding, request handling, lifecycle stages. Skip if cyclical (use circular_stages) or stages produce named outputs (use pipeline_with_stages)." | 投稿→受信→抽出→要約→保存→索引の6ステップ自動フロー |
| P07 | numbered_steps | `templates/charts/numbered_steps.svg` | "Pick for 3-6 horizontal sequential steps with numeric emphasis — how-it-works section, getting-started guide, methodology overview, implementation phases. Skip if steps need connector arrows (use process_flow) or named output artifacts (use pipeline_with_stages)." | 導入3ステップ(Bot追加→リンクタップ→許可) |
| P08 | labeled_card | `templates/charts/labeled_card.svg` | "Pick for 3-4 parallel aspects of one subject with per-aspect titles + short body (self-introduction, four-pillar overview, capability quadrant). Skip for plain feature lists (use icon_grid), sequential steps (use numbered_steps), or strategic quadrants (use quadrant_text_bullets / matrix_2x2)." | セキュリティ設計4本柱(データ所有/最小権限/暗号化/運用ルール)の2×2カード |
| P09 | kpi_cards | `templates/charts/kpi_cards.svg` | "Pick for 4-8 standalone numeric metrics shown as overview cards (2x2 or 1x4) — exec summary opener, dashboard headline, quarterly recap, results-at-a-glance. Skip if metrics have target baselines (use bullet_chart) or single hero number (use gauge_chart)." | コスト4指標(月50件無料/初期費用0/追加機器不要/ストレージ費0) |
| P10 | vertical_list | `templates/charts/vertical_list.svg` | "Pick for 3-6 numbered key points each with a short description — design principles, core tenets, action items, key takeaways, recommendations, executive summary points. Skip for icon-style cards (use icon_grid) or sequential steps (use numbered_steps)." | 制限事項5点を番号+短い説明で率直に列挙 |
| P11 | chevron_process | `templates/charts/chevron_process.svg` | "Pick for 3-6 phase methodology with chunky arrow-chain progression and deliverables per phase. Skip for <=2 phases or non-linear flow (use process_flow), or chain ending in an aggregate outcome wedge (use chevron_chain_with_tail)." | パイロット3フェーズ(導入→運用3ヶ月→評価)+各フェーズの成果物/評価指標 |

**Runners-up considered**:

- `snake_flow` | rejected for P04: 6ステップは1段の水平フローに収まる。蛇行レイアウトは「長い旅路」の含意が強く、数十秒で完了する自動処理の軽さと合わない
- `icon_grid` | rejected for P08: セキュリティ4項目は各項目に説明本文が必要。icon_gridはラベル中心のカードでaspectごとの本文を持たない(labeled_cardが本文つき並列に合致)
- `timeline` | rejected for P11: 3フェーズは期間と成果物(評価指標)を持つ「フェーズ」であり、時点イベントの列ではない(chevron_processのdeliverables per phaseが合致)
- `comparison_columns` | rejected for P03: Before/Afterは行単位の変化を読ませる密なマトリクスで、料金プラン型のマーケカードではない

P05(フォルダツリー+索引サンプル)、P06(ダッシュボードモック)、P12(クロージング)は no-template-match — 構造がファイルシステム表現/ブラウザUI/単一メッセージであり、カタログに対応形なし。カスタムレイアウトで描画(P05: code フォント使用のツリー+ドキュメントカード、P06: ブラウザフレームのネイティブSVGモック)。

---

## VIII. Image Resource List

なし — 画像方式 A(画像不使用)。全ビジュアルはアイコン+ネイティブSVG図解(フロー図、ブラウザモック、フォルダツリー)で構成。数式なし(text-only)。

---

## IX. Content Outline

### Part 1: 提案の骨子(課題と解決)

#### Slide 01 - 表紙

- **Cover impact**: フック=コア主張「LINEに貼るだけで、診療科の論文・資料が"探せる資産"になる」を大書き。コンポジション=タイポグラフィックポスター+左下にLINEチャットバブル(simple-icons/line)→矢印→Driveフォルダ(simple-icons/googledrive)の変換モチーフを一列に置き、システムの本質を1つの図で予告。右上に淡いradialGradient装飾。「タイトル+サブタイトル+飾り背景」への退行禁止。
- **Layout**: negative-space主導。上60%にタイトルブロック(縦積み)、下部帯に変換モチーフ。
- **Title**: LINEに貼るだけで、資料が"探せる資産"になる
- **Subtitle**: LINE資料アーカイブシステム 診療科導入のご提案
- **Info**: 提案者名プレースホルダ / 2026年7月 / 診療科会議資料

#### Slide 02 - 現状の課題

- **Layout**: 3カラムカード(vertical_listを3カード横並びに翻案、番号サークル+アイコン+説明)
- **Title**: 共有は活発。問題は「共有した後」
- **Core message**: 論文共有の文化はすでにある — 欠けているのは共有後に資料を残す仕組みで、それが1人の手作業に依存している。
- **Visualization**: vertical_list(3カラムカード翻案)
- **Content**:
  - ① 流れて消える(clock)— LINEは会話のための道具。数週間前の論文はトーク履歴を延々遡るしかない
  - ② 在庫化が手作業(copy)— 残すには「LINEに貼る+Dropboxに再アップ」の二重投稿。命名も整理も手作業
  - ③ 属人化(user)— 整理を担うのは特定の1人。善意依存で、忙しくなれば止まる。新入局員は過去の蓄積に届かない

#### Slide 03 - 提案:貼るだけ自動アーカイブ(Before/After)

- **Layout**: 上部にlead、中央にBefore/After比較表(comparison_table)。After列をティール面+チェックで強調
- **Title**: 提案:LINEに貼るだけで、あとは全部自動
- **Core message**: 投稿者の操作は今と変わらない — 変わるのは後工程で、命名・整理・要約・索引がすべて自動になる。
- **Visualization**: comparison_table
- **Content**(6行×2列):
  - 投稿者の操作: LINEに貼る+Dropboxに再共有 → LINEに貼る**だけ**
  - 命名: 手作業 → 自動(日付_種別_内容ラベル)
  - 整理: 手作業/されない → 月別フォルダに自動分類
  - 要約: なし → AIによる日本語の要点+タグ
  - 探す: LINEを遡る/Dropboxを探す → 索引を時系列で一覧・検索
  - 継続性: 担当者の善意に依存 → 投稿するだけで自動継続

### Part 2: 仕組みと成果物

#### Slide 04 - 仕組み:全自動パイプライン

- **Layout**: 水平フロー6ステップ(process_flow、アイコン+ラベル+矢印)。下部に信頼性の注記帯
- **Title**: 投稿から数十秒、6ステップ全自動
- **Core message**: 投稿を起点にBotが抽出→要約→保存→索引まで自動実行する — 要約に失敗しても保存だけは必ず完了する設計。
- **Visualization**: process_flow
- **Content**:
  - LINE投稿(message)→ Bot受信・署名検証(message-chatbot)→ 本文抽出(file-description)→ AI要約+タグ(sparkles)→ Drive保存(cloud)→ 索引追記(list-details)
  - 注記帯: 「資料を取りこぼさない」設計 — 要約AIが失敗しても保存は必ず実行される

#### Slide 05 - Driveに残るもの

- **Layout**: 非対称4:6分割 — 左にフォルダツリー(codeフォント)、右にreferences.md記載例カード
- **Title**: 命名・整理・索引済みの状態で残る
- **Core message**: 保存されるのは「整理済みの資産」— 日付と内容ラベルで命名され、月別に分類され、要約つき索引から引ける。
- **Content**:
  - フォルダツリー: LINE資料アーカイブ/ ─ references.md ─ files/2026-06/2026-06-27_PDF_糖尿病診療ガイドラインの外来管理.pdf ─ web/2026-06/2026-06-27_URL_抗菌薬選択の初期対応.md
  - references.md記載例: 日付見出し / タイトル / 投稿日時・投稿者・保存先リンク / タグ(#糖尿病 #外来)/ 要約の箇条書き2点
  - 注記: ファイル名=「日付_種別_内容ラベル」。ラベルは要約の先頭要点から自動生成

#### Slide 06 - 閲覧ダッシュボード(開発中)

- **Layout**: breathing — 中央に大きなブラウザフレームのSVGモック(検索バー+タグチップ+資料リスト3行)、下に機能4点を1行ずつ
- **Title**: 蓄積した資料を「探せる」画面へ
- **Core message**: Driveに貯まった索引を、検索・絞り込み・要約プレビューつきのWeb画面で開ける閲覧レイヤーを開発中。
- **Content**:
  - モック内: 検索バー(search)、タグチップ(#糖尿病 #感染症 #救急)、リスト行(日付+種別バッジ+タイトル+要約1行+Driveリンク external-link)
  - 機能: 時系列一覧(新着順)· タグ/キーワード検索 · 要約プレビュー · ワンクリックで原本へ
  - 注記: 抄読会準備・過去論文の振り返り・新入局員のキャッチアップに

### Part 3: 導入のハードルが低い理由

#### Slide 07 - 導入の手間:3ステップ・約5分

- **Layout**: 水平3ステップ(numbered_steps、大きな番号+アイコン+説明)。下部に「不要なもの」注記
- **Title**: 現場の操作は3ステップだけ
- **Core message**: 管理者の先生がやるのはBot追加・リンクタップ・許可の3操作のみ — Google Cloud ConsoleもAPI設定も一切触らない。
- **Visualization**: numbered_steps
- **Content**:
  - 1 Botをグループに招待(message-chatbot)— LINE公式アカウントを友だち追加してグループへ
  - 2 接続リンクをタップ(click)— Botがチャットに出すリンク(出ない場合は「/接続」と送信)
  - 3 Googleで「許可」を1回(circle-key)— 標準の同意画面のみ
  - 注記: サーバー運用・API管理・課金管理は提供側(開発者)が担当。完了後は自動でフォルダと索引が作られる

#### Slide 08 - セキュリティとデータの取り扱い

- **Layout**: 2×2カード(labeled_card翻案、アイコン+見出し+本文)。下部に運用前提の注記帯
- **Title**: 資料は診療科のDriveから出ない
- **Core message**: データの実体は診療科自身のGoogle Driveにあり、アプリは自分が作ったフォルダしか触れない — 医療現場を前提にした最小権限設計。
- **Visualization**: labeled_card(2×2)
- **Content**:
  - データは自科のDriveに保存(database)— 外部サーバーに資料を溜めない。利用をやめてもデータは全て手元に残る
  - 最小権限スコープ(lock)— アクセスできるのはアプリ自身が作成したフォルダ・ファイルのみ(drive.file)。他のファイルには技術的に届かない
  - 通信・認証の保護(shield-lock)— LINE受信はHMAC署名検証。Google認証情報はAES-256-GCMで暗号化保管
  - 運用ルール(clipboard-list)— 対象は論文・公開資料。患者情報・個人情報はLINEに投稿しない(現行ルールを踏襲)
  - 注記: パイロット段階はGoogleの「未検証アプリ」枠(100ユーザー)で動作、接続時に確認画面が出る。一般公開前に検証申請予定

#### Slide 09 - コスト

- **Layout**: KPIカード4枚(kpi_cards、hero_number)+下部にコスト構造の説明1行
- **Title**: 科側の費用負担なしで始められる
- **Core message**: 抄読会・カンファ規模(週数件)なら月50件の無料枠に収まり、初期費用・機器・ストレージ費もかからない。
- **Visualization**: kpi_cards
- **Content**:
  - 月50件まで 要約・保存 無料(rosette-discount-check)/ 初期費用 ¥0 / 追加機器 不要 / ストレージ費 ¥0(自科のDriveを使用)
  - 構造: 従量コストはAI要約+サーバーのみで提供側が負担・管理。50件超の活発利用が定着した場合のみ有料プランを別途相談
  - 脚注: 無料枠は診療科グループ単位・日本時間の月次

### Part 4: 判断材料とお願い

#### Slide 10 - 制限事項(正直な現状)

- **Layout**: 番号付き縦リスト5項目(vertical_list)+右端に対応方針の短い列
- **Title**: いま、できないこと
- **Core message**: 導入判断の材料として、現時点の限界を先に共有する — いずれも把握済みで、利用状況を見て優先順位をつけて対応する。
- **Visualization**: vertical_list
- **Content**:
  - ① Bot参加以前の履歴は取得できない(対象は導入後の投稿から)
  - ② スキャンPDFのOCR未対応(保存はされるが要約不可)
  - ③ 長文PDFは冒頭部分からの要約(保存は全文)
  - ④ 同一URL・ファイルの重複排除は未対応(2回貼ると2件保存)
  - ⑤ 送信取消に未対応(取り消しても保存済み資料は残る — 必要ならDriveで手動削除)

#### Slide 11 - ご提案:3ヶ月パイロット

- **Layout**: シェブロン3フェーズ(chevron_process、各フェーズに期間+やること+成果物)+下部に評価観点3点
- **Title**: まず3ヶ月、試験導入させてください
- **Core message**: 導入5分・運用負担ゼロ・いつでも停止可能 — 3ヶ月で「二重投稿が本当に消えるか」を実データで判断できる。
- **Visualization**: chevron_process
- **Content**:
  - フェーズ1 導入日(flag)— Botをグループに追加しDrive接続。所要約5分
  - フェーズ2 運用 約3ヶ月(calendar-event)— 通常どおり共有するだけ。自動で蓄積
  - フェーズ3 評価(zoom-check)— 継続可否を判断
  - 評価観点: 二重投稿の手作業が消えたか / アーカイブ件数・参照のされ方 / メンバーの体感(邪魔にならないか・探しやすいか)
  - 注記: 停止してもアーカイブは全て自科のDriveに残る。開発者が科内にいるため不具合対応・要望反映は迅速

#### Slide 12 - まとめ・お願い

- **Closing impact**: 持ち帰ってもらう一点=「お願いは、診療科LINEグループへの3ヶ月試験導入のご承認です」。コンポジション=negative-space主導の単一メッセージ大書き(中央上)+下部に期待効果3点を横一列(アイコン+1行)+最下部に「いつでも停止可・データは手元に残る」の安心材料1行。カバーの再掲や「ご清聴ありがとうございました」への退行禁止。
- **Layout**: negative-space-driven、単一メッセージ+3点帯
- **Content**:
  - 大書き: お願いは1つ — 3ヶ月の試験導入のご承認です
  - 期待効果: 二重投稿・手作業整理がゼロに(bolt)/ 論文が流れず共有知として蓄積(archive)/ 要約つき索引で検索・準備・キャッチアップが容易に(bulb)
  - 安心材料: パイロットはいつでも停止可能。それまでのアーカイブは全て診療科のDriveに残ります

---

## X. Speaker Notes Requirements

- **Filename**: SVG名に一致(`01_cover.svg` → `notes/01_cover.md`)
- **総時間**: 約10分(1ページ約45-60秒)
- **Style**: フォーマル(教授向け・敬体)、purpose: persuade(承認要請)
- **Content**: 各ページの結論→根拠→次ページへの橋渡し。P10は「正直に限界を示す」トーンを明示

---

## XI. Technical Constraints Reminder

### SVG Generation Must Follow:

1. viewBox: `0 0 1280 720`
2. Background uses `<rect>` elements
3. Text wrapping uses `<tspan>`(`<foreignObject>` FORBIDDEN)
4. Transparency uses `fill-opacity` / `stroke-opacity`; `rgba()` FORBIDDEN
5. FORBIDDEN: `mask`, `<style>`, `class`, `foreignObject`
6. FORBIDDEN: `textPath`, `animate*`, `script`
7. Text: raw Unicode(`—` `→` など); HTML named entities FORBIDDEN; XML予約文字は `&amp;` `&lt;` `&gt;` でエスケープ
8. `marker-start`/`marker-end`: `<marker>` in `<defs>`, `orient="auto"`, triangle/diamond/circle のみ
9. `clipPath` は `<image>` のみ(本デッキは画像なしのため不使用)

### PPT Compatibility Rules:

- `<g opacity="...">` FORBIDDEN — 各子要素に個別設定
- Inline styles only; external CSS / `@font-face` FORBIDDEN

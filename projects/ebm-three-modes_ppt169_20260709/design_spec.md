# ebm-three-modes - Design Spec

> Human-readable design narrative — rationale, audience, style, color choices, content outline. Read once by downstream roles for context.
>
> Machine-readable execution contract: `spec_lock.md`. Executor re-reads `spec_lock.md` before every SVG page.

## I. Project Information

| Item | Value |
| ---- | ----- |
| **Project Name** | ebm-three-modes |
| **Canvas Format** | PPT 16:9 (1280×720) |
| **Page Count** | 3 |
| **Design Style** | instructional × swiss-minimal(白背景・黒文字・赤1色強調・細罫線のみの院内勉強会スタイル) |
| **Target Audience** | 研修医(院内勉強会) |
| **Use Case** | 小型スライドショーを複数詰め合わせる勉強会スライドの1ユニット。単独のカバー/クロージングページは持たない(3枚とも内容ページ) |
| **Delivery Purpose** | `presentation` — 投影向け。1ページ1アイデア、キーワード中心、本文32px |
| **Content Strategy** | ユーザー確認済み:「書籍の内容に忠実、ただし3枚に凝縮(要約・表形式化は可、事実の追加はしない)」。出典は書籍ページの文字起こし `sources/ebm_three_modes_source.md` のみ |
| **Created Date** | 2026-07-09 |

---

## II. Canvas Specification

| Property | Value |
| -------- | ----- |
| **Format** | PPT 16:9 |
| **Dimensions** | 1280×720 |
| **viewBox** | `0 0 1280 720` |
| **Margins** | 左右 60px / 上下 40px |
| **Content Area** | 1160×640(タイトル帯 約90px + 本文領域 約540px + 出典行 約30px) |

---

## III. Visual Theme

### Theme Style

- **Mode**: instructional — 概念を分解し、3つのモードを1枚ずつ順に理解させる教育型構成
- **Visual style**: swiss-minimal — ユーザーの既存勉強会スライド(写真2枚)に合わせる:白背景、装飾ゼロ、角丸なし、細罫線、赤枠ボックスで定義を囲む、矢印(→)で因果を示す
- **Theme**: Light theme
- **Tone**: 質実剛健・臨床実務的。既存の院内勉強会スライド群に違和感なく混ざること最優先

### Color Scheme

ユーザー指定が真実:白背景・最小限の色・強調は赤のみ。

| Role | HEX | Purpose |
| ---- | --- | ------- |
| **Background** | `#FFFFFF` | ページ背景 |
| **Secondary bg** | `#EFEFEF` | 非アクティブStepの塗り(委ねる/省くStep)、表ヘッダー行 |
| **Primary** | `#000000` | 見出し・アクティブStep枠・表罫線の主要線 |
| **Accent** | `#E60000` | 赤枠ボックス・赤字強調・「委ねる/省く」注記・×印 |
| **Body text** | `#000000` | 本文 |
| **Secondary text** | `#595959` | 補足注釈・非アクティブStepのラベル |
| **Tertiary text** | `#595959` | 出典行 |
| **Border/divider** | `#B7B7B7` | 細罫線・図の補助線 |

1ページの色数は 黒・赤・グレー系・白 の4系統以内。グラデーション不使用。

### Gradient Scheme

不使用(swiss-minimal / 既存スタイルとも装飾なし)。

---

## IV. Typography System

### Font Plan

**Typography direction**: ユーザー指定の concord — 見出し・本文とも「メイリオ」。ウェイト差(見出しbold / 本文regular)で階層を作る。swiss-minimal の「単一ファミリー+ウェイトコントラスト」の性格とも一致。

| Role | Japanese | Latin | Fallback tail |
| ---- | ------- | ------- | ------------- |
| **Title** | `Meiryo`(bold) | Meiryo 内蔵ラテン | `sans-serif` |
| **Body** | `Meiryo` | Meiryo 内蔵ラテン | `sans-serif` |
| **Emphasis** | `Meiryo`(bold + 赤) | 同左 | `sans-serif` |
| **Code** | — | 不使用 | — |

**Per-role font stacks**:

- Title: `Meiryo, "Hiragino Kaku Gothic ProN", sans-serif`
- Body: `Meiryo, "Hiragino Kaku Gothic ProN", sans-serif`
- Emphasis: same as Body(bold + `#E60000` で表現)
- Code: 不使用

> メイリオは Windows 標準搭載(日本語環境の PowerPoint で確実に表示)。`"Hiragino Kaku Gothic ProN"` は macOS プレビュー用の1フォントのみ許容の nicety。変換器は先頭の Meiryo を PPTX に書き込む。

### Font Size Hierarchy

**Baseline (unitless px)**: Body = **32**(`presentation` 固定値。ユーザー指定「本文32」と一致)

| Role | Ratio | Locked px | Weight |
| ---- | ----- | --------- | ------ |
| Page title | 1.5-2x | **60**(ユーザー指定「見出し60」) | Bold |
| Lead(赤枠内の定義文) | 1.1-1.4x | **36** | Bold |
| **Body** | 1x | **32** | Regular |
| Annotation(図中Stepラベル・注記) | 0.7-0.85x | **24** | Regular |
| Footnote(出典) | 0.5-0.65x | **18** | Regular |

構造ロールは全ページ同一サイズで固定。表のセル本文は body 32 を基本とし、収まらない場合も annotation 24 を下限とする。

---

## V. Layout Principles

### Page Structure

- **Header area**: 上部 約90px — ページ見出し(60px bold、**中央揃え** — ユーザー恒常指示 2026-07-09)
- **Content area**: 中央 約540px — 各ページ共通の「5Stepストリップ図」(高さ約110px)+ 定義赤枠ボックス + 本文ブロック
- **Footer area**: 下部 約30px — 出典(18px、グレー、左揃え)

### Layout Pattern

- 3ページ共通の骨格:**上=見出し / その下=5Stepストリップ図 / 中央=定義赤枠 / 下=要点ブロック**。同じ位置に同じ図が3回現れることで、モード間の差(どのStepが黒→自分、グレー→委ねる/省く)が並べて比較できる — 本デッキの核となる視覚装置
- 5Stepストリップ図:5つの矩形(角丸なし)を→でつなぐ横一列。自分で実行するStep=黒枠白地に黒字、委ねる/省くStep=グレー塗り(`#EFEFEF`)+グレー字+赤の注記(「二次資料に委ねる」「行わない」)
- 要点ブロックは左揃えの素のテキスト+細罫線区切り(カード・角丸・影は使わない)
- P03下段のみ3モード比較ミニ表(basic_table 準拠の素朴な罫線表)

### Spacing Specification

| Element | Current Project |
| ------- | --------------- |
| Safe margin | 左右60px / 上下40px |
| Content block gap | 28-36px |
| 罫線 | 1-2px、`#B7B7B7`(主要線は `#000000` 2px) |
| 角丸 | 0(swiss-minimal) |
| 行送り | 本文 1.5× |

---

## VI. Icon Usage Specification

**アイコン不使用**(ユーザー確認済み)。既存スライドのスタイルに合わせ、文字・罫線・矢印(SVGネイティブ描画)のみで構成する。`<use data-icon>` プレースホルダーは一切使わない。

---

## VII. Visualization Reference List

Catalog read: 71 templates

| Page | Template | Path | Summary-quote (verbatim from `charts_index.json`) | Usage |
| ---- | -------- | ---- | ------------------------------------------------- | ----- |
| P01 | process_flow | `templates/charts/process_flow.svg` | "Pick for 3-8 sequential steps connected by simple arrows — approval workflows, customer onboarding, request handling, lifecycle stages. Skip if cyclical (use circular_stages) or stages produce named outputs (use pipeline_with_stages)." | EBM 5Stepストリップ(全Step黒=自分で実行)。矢印接続の5段横一列に適合 |
| P02 | process_flow | `templates/charts/process_flow.svg` | "Pick for 3-8 sequential steps connected by simple arrows — approval workflows, customer onboarding, request handling, lifecycle stages. Skip if cyclical (use circular_stages) or stages produce named outputs (use pipeline_with_stages)." | 同ストリップ、Step3のみグレーアウト+赤注記「二次資料に委ねる」 |
| P03 | process_flow | `templates/charts/process_flow.svg` | "Pick for 3-8 sequential steps connected by simple arrows — approval workflows, customer onboarding, request handling, lifecycle stages. Skip if cyclical (use circular_stages) or stages produce named outputs (use pipeline_with_stages)." | 同ストリップ、Step2・3グレーアウト+赤注記「行わない」 |
| P03 | basic_table | `templates/charts/basic_table.svg` | "Pick for plain tabular text/number grid, 3-8 columns. Skip if cells need visual bars (use consulting_table) or qualitative scores (use harvey_balls_table)." | 下段の3モード比較ミニ表(4列×3行:モード/自分でやるStep/出番/位置づけ) |

> 書籍の原図は循環図(cyclical)だが、本デッキでは3枚並列比較のために意図的に横一列へ線形化する(振り返り→定式化の循環は本文で言及)。Skip 条項に該当する cyclical 表現自体を採らないため process_flow を採用。ページあたり主可視化は1つ(P03 は process_flow が上部の共通装置、basic_table が本欄の主対象)。

**Runners-up considered**:

- `circular_stages` | rejected for P01-P03: 原図どおりの5段閉ループに合致するが、白ミニマル3枚でのモード間並列比較には横一列ストリップが優る。グレーアウトStepの読み取りも円環では困難
- `numbered_steps` | rejected for P01-P03: 数字強調の水平ステップだが矢印コネクタがなく、「委ねる/省く」の状態表現に不向き(summary も "Skip if steps need connector arrows (use process_flow)")
- `comparison_table` | rejected for P03: "many feature rows (dense matrix)" 向け。本表は3行の小さなまとめ表であり、既存スタイルの素朴な罫線表=basic_table が適合

---

## VIII. Image Resource List

画像行なし(`image_usage: none` — ユーザー確認済み)。5Stepストリップ図・比較表はすべてSVGネイティブ図形として描画し、PPTXでそのまま編集可能にする。数式レンダリングなし(該当コンテンツなし)。

---

## IX. Content Outline

> 3枚とも内容ページ。勉強会詰め合わせの1ユニットのため独立したカバーは置かないが、P01が本ユニットの視覚的第一印象を担う。

### Part 1: EBM実践の3つのモード

#### Slide 01 - Doing mode ── 自分で論文を批判的に吟味する

- **Cover impact**: フック=「外来患者1人につき疑問は約1個 ── 全部論文を読んでいたら日が暮れる」という定量ジャブ+『いざというときに抜く刀』のメタファー。構成=タイポグラフィポスター的な黒見出し+5Stepストリップ図(全Step黒)を上部に置き、本ユニットの共通視覚言語を最初に確立する
- **Layout**: 共通骨格(見出し/ストリップ図/定義赤枠/左右2分割の要点)
- **Title**: Doing mode ── 自分で論文を批判的に吟味する
- **Core message**: Doing mode は5Stepすべてを自分で行うフルバージョンのEBMであり、万能ツールではなく「いざというときに抜く刀」である。
- **Visualization**: process_flow(5Stepストリップ:疑問の定式化→情報検索→批判的吟味→患者への適用→振り返り、全Step黒=自分で実行)
- **Content**:
  - 定義(赤枠・lead 36):5Stepすべてを自分自身で実行する"フルバージョンのEBM"
  - 強み:診療方針を見直したいとき / 難解なケースで納得できる判断をしたいとき / 学会発表・診療ガイドラインの批判的検討 ── 大きな武器
  - 限界:外来患者1人につき疑問 約1個(0.16〜1.85)→ すべてDoingでは日が暮れる/"知識"だけでなく"経験"も問われる → 経験が浅い時期・専門外では誤解や危険につながることも
  - 位置づけ(赤・bold):「いつでも使う万能ツール」ではなく「いざというときに抜く刀」── 継続的に磨いておく
  - 出典(footnote):Del Fiol G, et al. JAMA Intern Med. 174(5): 710-718, 2014

#### Slide 02 - Using mode ── 批判的吟味を"信頼できる二次資料"に委ねる

- **Layout**: 共通骨格(見出し/ストリップ図/定義赤枠/要点ブロック)
- **Title**: Using mode ── 吟味を"信頼できる二次資料"に委ねる
- **Core message**: 日常臨床で最も現実的なEBM ── Step3だけを専門家に委ね、自分は「探す・使う」に集中する。これを実践する人がエビデンスユーザーであり、EBMの王道である。
- **Visualization**: process_flow(同ストリップ、Step3「批判的吟味」のみグレー+赤注記「信頼できる二次資料に委ねる」)
- **Content**:
  - 定義(赤枠・lead 36):5StepのうちStep3「批判的吟味」を信頼できる"他者"に委ねるスタイル
  - 信頼できる二次資料:UpToDate / DynaMed / BMJ Best Practice ── 専門家が吟味してまとめ直した"プロのまとめサイト"(定期更新・査読プロセスあり)
  - 効果:診療の質を高め、検索時間を短縮したというエビデンスあり
  - たとえ話:「パンが食べたいとき、小麦畑へ行ってパンを作るか?」── 日常のほとんどの疑問は、まず二次資料が合理的
  - 位置づけ(赤・bold):Using mode を実践するあなたは「エビデンスユーザー」── 最も現実的で持続可能な"EBMの王道"
  - 出典(footnote):Isaac T, et al. J Hosp Med. 7(2): 85-90, 2012
- **Page rhythm**: dense

#### Slide 03 - Replicating mode ── 信頼できる人に聞く(あくまで"通過点")

- **Closing impact**: 聴衆が持ち帰る一文=「日常はUsing、いざはDoing、困ったらReplicating ── そして必ず『なぜ?』を振り返る」。構成=下段の3モード比較ミニ表で全体を一望させ、その直下に赤boldの使い分けメッセージで締める(汎用の「ご清聴ありがとうございました」は置かない)
- **Layout**: 共通骨格+下段に比較ミニ表
- **Title**: Replicating mode ── 信頼できる人に聞く
- **Core message**: 急変時や見当もつかない領域では「聞く」が最も安全で合理的 ── ただし頼りきりは危険。あくまで"通過点"であり、後で「なぜ?」を必ず振り返る。
- **Visualization**: process_flow(同ストリップ、Step2「情報検索」・Step3「批判的吟味」グレー+赤注記「行わない」)+ basic_table(3モード比較)
- **Content**:
  - 定義(赤枠・lead 36):検索すらせず、信頼できる誰かに聞いて判断を仰ぐ・模倣するスタイル
  - 役立つ場面:患者の急変で一刻を争うとき / 何を検索すべきか見当すらつかない専門外
  - 注意(赤):頼りきると「自分で考えない人」「調べない人」に ── そのあとが大事:「なぜその答えになったのか」「自分ならどう調べたか」
  - 比較ミニ表(4列):
    | モード | 自分でやるStep | 出番 | 位置づけ |
    | Doing | 5Step全部 | 方針見直し・学会・GL検討 | いざという時に抜く刀 |
    | Using | 吟味以外(委ねる) | 日常臨床のほぼすべて | EBMの王道・診療のベース |
    | Replicating | 定式化・適用・振り返り | 急変・見当がつかない時 | 通過点(後で必ず振り返る) |
  - 締め(赤・bold):日常はUsing、いざはDoing、困ったらReplicating ── そして必ず振り返る

---

## X. Speaker Notes Requirements

- **Filename**: SVG名と一致(`01_doing.md` / `02_using.md` / `03_replicating.md`)、`notes/` に保存
- **総時間**: 約5分(勉強会ユニットとして1枚 約90秒)
- **Style**: 口語・研修医への語りかけ(conversational / instruct)
- **Content**: 各モードの定義→具体例→注意点の順。P03では比較表を指しながら使い分けを締める

---

## XI. Technical Constraints Reminder

### SVG Generation Must Follow:

1. viewBox: `0 0 1280 720`
2. Background uses `<rect>` elements
3. Text wrapping uses `<tspan>`(`<foreignObject>` FORBIDDEN)
4. Transparency uses `fill-opacity` / `stroke-opacity`; `rgba()` FORBIDDEN
5. FORBIDDEN: `mask`, `<style>`, `class`, `foreignObject`, `textPath`, `animate*`, `script`
6. Text: raw Unicode(`──` `→` など); HTML named entities FORBIDDEN; XML予約文字は `&amp;` 等でエスケープ
7. `marker-end` は `<defs>` 内 `<marker orient="auto">`(三角形)のみ許容
8. `<g opacity>` FORBIDDEN(各子要素に個別指定)
9. Inline styles only; external CSS / `@font-face` FORBIDDEN

# ebm-three-modes-split - Design Spec

> 3枚版 `projects/ebm-three-modes_ppt169_20260709` の姉妹デッキ。ユーザー指示(2026-07-09)により、同じ内容を「1モード=2枚」に小分けした6枚構成。デザイン上の全確認事項(視覚スタイル・配色・フォント・アイコン/画像なし)は3枚版で確認済みの値を継承する。ページ分割構造はユーザー指定(user-authored)。

## I. Project Information

| Item | Value |
| ---- | ----- |
| **Project Name** | ebm-three-modes-split |
| **Canvas Format** | PPT 16:9 (1280×720) |
| **Page Count** | 6(1モードあたり2枚:①流れ図+定義 / ②詳細) |
| **Design Style** | instructional × swiss-minimal(白背景・黒文字・赤1色強調・細罫線) |
| **Target Audience** | 研修医(院内勉強会) |
| **Use Case** | 勉強会スライド詰め合わせの1ユニット。情報量を抑えたテンポ重視版 |
| **Delivery Purpose** | `presentation`(本文32px) |
| **Content Strategy** | 書籍内容に忠実、3枚版と同一の素材を2枚/モードに再配分(事実の追加なし)。分割構造はユーザー指定 |
| **Created Date** | 2026-07-09 |

## II. Canvas Specification

3枚版と同一:1280×720 / viewBox `0 0 1280 720` / 左右60px・上下40pxマージン。

## III. Visual Theme

3枚版と同一(instructional × swiss-minimal / Light)。

| Role | HEX |
| ---- | --- |
| Background | `#FFFFFF` |
| Secondary bg(非アクティブStep・表ヘッダー) | `#EFEFEF` |
| Primary(見出し・枠線) | `#000000` |
| Accent(赤枠・赤字) | `#E60000` |
| Body text | `#000000` |
| Secondary text | `#595959` |
| Border/divider | `#B7B7B7` |

## IV. Typography System

3枚版と同一。Meiryo concord(`Meiryo, "Hiragino Kaku Gothic ProN", sans-serif`)。
サイズ(px):title 60(**中央揃え** — ユーザー恒常指示)/ lead 36 / body 32 / annotation 24 / footnote 18。

## V. Layout Principles

- **①ページ(各モードの導入)**: breathing — 中央揃え見出し/5Stepストリップ図(キャンバス中央帯に大きく)/赤枠定義ボックス(中央揃えテキスト)。要点列挙は置かない
- **②ページ(各モードの詳細)**: dense — 中央揃え見出し/2カラム要点(細罫線区切り)/赤の締め行/出典。P06のみ下段に3モード比較ミニ表
- ストリップ図・赤枠・罫線の意匠は3枚版と同一(自分でやるStep=黒枠、委ねる/省く=グレー+赤注記、Replicatingは赤斜線)

## VI. Icon Usage Specification

アイコン不使用(3枚版と同一)。

## VII. Visualization Reference List

Catalog read: 71 templates(3枚版の Strategist 段階で全読済み。本デッキは同一可視化の再配置)

| Page | Template | Path | Summary-quote (verbatim from `charts_index.json`) | Usage |
| ---- | -------- | ---- | ------------------------------------------------- | ----- |
| P01 | process_flow | `templates/charts/process_flow.svg` | "Pick for 3-8 sequential steps connected by simple arrows — approval workflows, customer onboarding, request handling, lifecycle stages. Skip if cyclical (use circular_stages) or stages produce named outputs (use pipeline_with_stages)." | Doing:5Stepストリップ(全Step黒) |
| P03 | process_flow | `templates/charts/process_flow.svg` | 同上 | Using:Step3グレー+赤注記 |
| P05 | process_flow | `templates/charts/process_flow.svg` | 同上 | Replicating:Step2・3グレー+赤斜線 |
| P06 | basic_table | `templates/charts/basic_table.svg` | "Pick for plain tabular text/number grid, 3-8 columns. Skip if cells need visual bars (use consulting_table) or qualitative scores (use harvey_balls_table)." | 3モード比較ミニ表 |

Runners-up:3枚版 §VII に記載のとおり(circular_stages / numbered_steps / comparison_table を同じ理由で不採用)。

## VIII. Image Resource List

画像行なし(`image_usage: none`)。

## IX. Content Outline

> 3枚版の内容ブロックを2枚/モードへ再配分。文言は3枚版と同一(分割に伴う最小限の調整のみ)。

#### Slide 01 - Doing ①(導入)
- **Cover impact**: 5Stepストリップ(全Step黒)を中央帯に大きく置き、「全部自分でやる」を視覚1発で伝える。赤枠定義で締める
- **Layout**: breathing — 見出し/キャプション/ストリップ/赤枠定義のみ
- **Title**: Doing mode ── 自分で論文を吟味する
- **Core message**: Doing modeは5Stepすべてを自分で行うフルバージョンのEBM。
- **Visualization**: process_flow(全Step黒+循環点線)
- **Content**: 定義(赤枠・中央):5Stepのすべてを自分で実行する“フルバージョンのEBM”

#### Slide 02 - Doing ②(強みと限界)
- **Layout**: dense — 2カラム(強み/限界)+締め+出典
- **Title**: Doing mode ── 強みと限界
- **Core message**: 万能ツールではなく「いざというときに抜く刀」。
- **Content**: 3枚版P01の強み/限界ブロック・締め行・出典と同一

#### Slide 03 - Using ①(導入)
- **Layout**: breathing — 見出し/ストリップ(Step3グレー+赤注記)/赤枠定義
- **Title**: Using mode ── 吟味を二次資料に委ねる
- **Core message**: Step3「批判的吟味」だけを信頼できる“他者”に委ねる、最も現実的なEBM。
- **Visualization**: process_flow(Step3委譲)
- **Content**: 定義(赤枠・中央):「Step3 批判的吟味」だけを、信頼できる“他者”に委ねるスタイル

#### Slide 04 - Using ②(二次資料と王道の理由)
- **Layout**: dense — 2カラム(信頼できる二次資料とは?/なぜ王道なのか)+締め+出典
- **Title**: Using mode ── なぜ“王道”なのか
- **Core message**: Using modeを実践するあなたは「エビデンスユーザー」── EBMの王道。
- **Content**: 3枚版P02の2カラム・締め行・出典と同一

#### Slide 05 - Replicating ①(導入)
- **Layout**: breathing — 見出し/ストリップ(Step2・3赤斜線+行わない)/赤枠定義
- **Title**: Replicating mode ── まず人に聞く
- **Core message**: 検索すらせず、まず信頼できる誰かに聞いて判断を仰ぐスタイル。
- **Visualization**: process_flow(Step2・3省略)
- **Content**: 定義(赤枠・中央):検索すらせず、まず信頼できる誰かに聞いて判断を仰ぐスタイル

#### Slide 06 - Replicating ②(注意と使い分け)— Closing
- **Closing impact**: 3モード比較表で全体を一望させ、「日常はUsing、いざはDoing、困ったらReplicating ── そして必ず振り返る」の赤boldで締める
- **Layout**: dense — 2カラム(役立つ場面/注意)+3モード比較表+締め
- **Title**: Replicating mode ── 注意と使い分け
- **Core message**: 「聞く」は最も安全な選択になり得るが、あくまで通過点 ── 必ず振り返る。
- **Visualization**: basic_table(3モード比較)
- **Content**: 3枚版P03の2カラム・比較表・締め行と同一

## X. Speaker Notes Requirements

`notes/` に SVG 名一致で6ファイル。1枚約45〜60秒、合計約5分。口語・研修医向け(3枚版の台本を2枚に分けて自然につなぐ)。

## XI. Technical Constraints Reminder

3枚版と同一(viewBox `0 0 1280 720`、tspan改行、rgba/mask/style等禁止、`<g opacity>`禁止、raw Unicode)。

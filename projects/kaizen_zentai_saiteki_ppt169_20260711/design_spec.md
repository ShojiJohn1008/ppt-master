# kaizen_zentai_saiteki - Design Spec

> Human-readable design narrative — rationale, audience, style, color choices, content outline. Read once by downstream roles for context.
>
> Machine-readable execution contract: `spec_lock.md`. Executor re-reads `spec_lock.md` before every SVG page. Keep both in sync; on divergence, `spec_lock.md` wins.

## I. Project Information

| Item | Value |
| ---- | ----- |
| **Project Name** | kaizen_zentai_saiteki(カイゼンは工程全体で考える) |
| **Canvas Format** | PPT 16:9 (1280×720) |
| **Page Count** | 1(ユーザー明示指定「1枚のスライド」) |
| **Design Style** | instructional × soft-rounded — メイリオ基調の日本型ビジネス研修スタイル |
| **Target Audience** | 職場の改善活動メンバー・現場リーダー(社内) |
| **Use Case** | 社内研修・改善活動の勉強会・朝礼での1枚説明資料 |
| **Delivery Purpose** | `balanced`(投影しつつ配布資料としても読める) |
| **Content Strategy** | ユーザー指定 — 提供された書籍2ページ(1-5 全体最適/Q8 自工程完結)を1枚に凝縮。「自分の工程だけでなく工程全体に注目」「後工程はお客様」の2視点を必ず含む。事実は出典(sources/kaizen_source.md)に忠実 |
| **Created Date** | 2026-07-11 |

---

## II. Canvas Specification

| Property | Value |
| -------- | ----- |
| **Format** | PPT 16:9 |
| **Dimensions** | 1280×720 |
| **viewBox** | `0 0 1280 720` |
| **Margins** | 左右 60px / 上 44px / 下 36px |
| **Content Area** | 1160×640(x: 60–1220, y: 44–684) |

---

## III. Visual Theme

### Theme Style

- **Mode**: instructional — 研修・知識共有向け。概念を分解して教える骨格(1枚ものなので、ページ内の説明順序と語り口に適用)
- **Visual style**: soft-rounded — ユーザー指定「メイリオスタイル」を、日本のビジネス研修資料の定番(丸角カード・穏やかな配色・メイリオ)として最も近いプリセットにマップし直接ロック
- **Theme**: Light theme
- **Tone**: 親しみやすく実務的。現場でそのまま使える研修トーン

### Color Scheme

日本のビジネス資料の定番である紺(信頼・製造業)を主軸に、ユーザー追加要望の「後工程はお客様」をオレンジの帯で際立たせる。NG例(部分最適の失敗)は警告赤で対比。

| Role | HEX | Purpose |
| ---- | --- | ------- |
| **Background** | `#FFFFFF` | ページ背景 |
| **Secondary bg** | `#EEF4F9` | カード背景・工程フロー帯の面 |
| **Primary** | `#1F4E79` | タイトル・構造要素・工程ボックス・アイコン |
| **Accent** | `#B5500D` | 「後工程はお客様」帯・キーワード強調(白文字とのコントラスト 5.0:1 以上を確保した深いオレンジ) |
| **Secondary accent** | `#2E75B6` | 工程フローの補助・サブ構造 |
| **Body text** | `#333333` | 本文 |
| **Secondary text** | `#5F6B76` | 補足・キャプション |
| **Tertiary text** | `#8A939B` | フッター・出典 |
| **Border/divider** | `#D5DEE7` | カード枠・区切り線 |
| **Success** | `#257247` | ○(全体最適パネルの見出し・チェック。白地で 4.5:1 以上) |
| **Warning** | `#C0392B` | ✗(部分最適パネルの警告・ムダ表示) |

### Gradient Scheme

なし(フラット基調。soft-rounded の淡い同系色ティントのみ使用し、グラデーションは使わない)

---

## IV. Typography System

### Font Plan

**Typography direction**: メイリオ単一ファミリーのコンコルド構成(ユーザー明示指定「私が好きなメイリオスタイル」)。タイトルは太字(700)、本文は標準(400)のウェイト差で階層を作る。

> メイリオは Windows 標準搭載の日本語フォントであり PPT-safe(コンバータは `Meiryo`/`メイリオ` を EA フォントとして正式サポート)。macOS プレビュー用に Hiragino Kaku Gothic ProN / Yu Gothic を後置。**汎用 `sans-serif` を末尾に置かない**: コンバータは汎用名を Latin=Segoe UI に解決するため、EA フォントのみのスタックにして Latin/EA とも Meiryo を書かせる(数字・英字もメイリオ字形)。末尾はクロスプラットフォームの PPT-safe フォールバック(実運用では未使用)。

| Role | Japanese | English | Fallback tail |
| ---- | ------- | ------- | ------------- |
| **Title** | `Meiryo`(+ `"Hiragino Kaku Gothic ProN"`, `"Yu Gothic"`) | Meiryo(ラテン字形もメイリオ) | `"Microsoft YaHei"` |
| **Body** | `Meiryo`(+ `"Hiragino Kaku Gothic ProN"`, `"Yu Gothic"`) | Meiryo | `"Microsoft YaHei"` |
| **Emphasis** | 本文と同一(太字+色で強調) | 同左 | `"Microsoft YaHei"` |
| **Code** | — | `Consolas, "Courier New"` | `monospace` |

**Per-role font stacks**(CSS `font-family` strings):

- Title: `Meiryo, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Microsoft YaHei"`
- Body: `Meiryo, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Microsoft YaHei"`
- Emphasis: same as Body
- Code: `Consolas, "Courier New", monospace`

### Font Size Hierarchy

**Baseline (unitless px)**: Body font size = **24**(PPT 16:9 × `balanced`)

| Purpose | Ratio to body | Locked value (px) | Weight |
| ------- | ------------- | ----------------- | ------ |
| Page title | 1.5-2x | **40** | Bold |
| Subtitle(「後工程はお客様」帯見出し) | 1.2-1.5x | **30** | Bold |
| Lead(タイトル直下のキーメッセージ行) | 1.1-1.4x | **28** | Regular |
| Subheading(対比パネル見出し) | 1.1-1.3x | **26** | Bold |
| **Body content** | **1x** | **24** | Regular |
| Annotation / caption(フロー内ラベル・補足) | 0.7-0.85x | **18** | Regular |
| Page number / footnote | 0.5-0.65x | **16** | Regular |

### Formula Rendering Policy

`text-only` — 出典に数式は存在しない。数式レンダリングは行わない。

---

## V. Layout Principles

### Page Structure(1枚構成)

- **Header area**(y ≈ 44–150): ページタイトル(40px Bold・紺)+ lead キーメッセージ(28px)
- **Content area**(y ≈ 160–560): 上=工程フロー帯(前工程→自工程→後工程を横断する process_flow、全体を俯瞰する視点アイコン付き)/ 下=✗部分最適 vs ○全体最適 の左右対比パネル(5:5)
- **Footer area**(y ≈ 570–684): オレンジの「後工程はお客様」テイクアウェイ帯 + フッター行(16px)

### Layout Pattern Library

本ページは **Top-bottom split(3帯構成)** を主構造に、中段で **Symmetric split (5:5)** を組み合わせる。工程フロー帯が視覚の背骨、対比パネルが論拠、オレンジ帯が結論(テイクアウェイ)。

### Spacing Specification

| Element | Recommended Range | Current Project |
| ------- | ---------------- | --------------- |
| Safe margin from canvas edge | 40-60px | 左右 60px / 上 44px / 下 36px |
| Content block gap | 24-40px | 24px |
| Icon-text gap | 8-16px | 10px |
| Card gap | 20-32px | 24px |
| Card padding | 20-32px | 20-24px |
| Card border radius | 8-16px | **14px**(soft-rounded、全カード統一) |

---

## VI. Icon Usage Specification

### Source

- **Built-in icon library**: `tabler-filled`(塗り・丸み・親しみやすい — soft-rounded と調和)。1プレゼン=1ライブラリ厳守
- **Usage method**: `<use data-icon="tabler-filled/icon-name" .../>`(プロジェクト `icons/` に同期済み・実在検証済み)

### Recommended Icon List

| Purpose | Icon Path | Page |
| ------- | --------- | ---- |
| 自工程(作業・改善) | `tabler-filled/settings` | Slide 01 |
| 後工程はお客様 | `tabler-filled/user` | Slide 01 |
| 全体を俯瞰する視点 | `tabler-filled/binoculars` | Slide 01 |
| 視点・注目 | `tabler-filled/eye` | Slide 01 |
| 部分最適の落とし穴 | `tabler-filled/alert-triangle` | Slide 01 |
| ○ 全体最適の要点 | `tabler-filled/circle-check` | Slide 01 |
| ✗ NG例 | `tabler-filled/circle-x` | Slide 01 |
| 運搬のムダ | `tabler-filled/truck` | Slide 01 |
| 造り過ぎ・中間在庫のムダ | `tabler-filled/box-multiple` | Slide 01 |
| 前後工程との相談 | `tabler-filled/message` | Slide 01 |
| 気づき・ポイント | `tabler-filled/bulb` | Slide 01 |

---

## VII. Visualization Reference List

Catalog read: 71 templates

| Page | Template | Path | Summary-quote (verbatim from `charts_index.json`) | Usage |
| ---- | -------- | ---- | ------------------------------------------------- | ----- |
| P01 | process_flow | `templates/charts/process_flow.svg` | "Pick for 3-8 sequential steps connected by simple arrows — approval workflows, customer onboarding, request handling, lifecycle stages. Skip if cyclical (use circular_stages) or stages produce named outputs (use pipeline_with_stages)." | 前工程→自工程→後工程(=お客様)の3ステップ工程フロー帯。構造の出発点として採用し、密度・配色・装飾は本デッキに適応 |

**Runners-up considered**(fewer than 3 viz pages — 1ページ構成のため、P01 の次点のみ列挙):

- `pros_cons_chart` | rejected for P01: ✗/○の対比は含むが、このページの主役は工程の流れ帯であり、対比は流れ帯に従属する2パネルのカスタムレイアウトとして描く方が核メッセージ(工程全体への注目)が立つため
- `pipeline_with_stages` | rejected for P01: 各工程が名前付き成果物(output artifact)を持つ構造ではなく、単純な矢印接続の流れで十分なため
- `chevron_process` | rejected for P01: フェーズ別成果物を伴う方法論チェーンではなく、3ブロックの流れに矢羽根チェーンは過剰なため

---

## VIII. Image Resource List

なし — 画像使用方針は **A) No images**(`image_usage: none`)。工程フロー・対比パネル・帯はすべてネイティブ SVG シェイプで描画し、PowerPoint 上での編集可能性を最大化する。画像行が存在しないため AI Image Strategy(h.5)も適用外。

---

## IX. Content Outline

### Part 1: カイゼンの視点

#### Slide 01 - カイゼンは「工程全体」で考える

- **Cover impact**: フック=逆説の主張「自分の工程“だけ”の改善は、新たなムダを生むことがある」。構図=横断する工程フロー帯(前工程→自工程→後工程=お客様)を視覚の背骨に置く3帯構成 — 上段:主張型タイトル+リード、中段:フロー帯と✗/○対比パネル、最下段:オレンジの「後工程はお客様」テイクアウェイ帯で締める。汎用の「タイトル+飾り背景」にはしない
- **Layout**: Top-bottom split(3帯)+ 中段下部 Symmetric split (5:5)
- **Title**: カイゼンは「工程全体」で考える
- **Lead**: 自分の工程だけの改善(部分最適)は、後工程に新たなムダを生むことがある。目指すのは全体最適。
- **Core message**: カイゼンは自分の工程だけでなく工程全体に注目して全体最適を追求する — そして後工程はお客様である。
- **Visualization**: process_flow(工程フロー帯。VII 参照)
- **Content**:
  - 工程フロー帯: 「前工程」→「自工程(カイゼン!)」→「後工程(=お客様)」を矢印で接続。帯の右上に binoculars アイコン+「全体最適の視点で俯瞰する」ラベル
  - ✗ パネル「自分の工程だけを見ると(部分最適)」: 必要以上に速く造ってしまう → 造り過ぎのムダ(中間在庫)/ 一時保管・運搬のムダが新たに発生 / 先入れ先出しが困難に — 本末転倒
  - ○ パネル「工程全体を見ると(全体最適)」: 売れるスピード(タクトタイム)で全工程の作業バランスを取る / 前後工程と相談し、待ち時間分の作業を引き受ける / リーダーは全体の流れで判断する
  - テイクアウェイ帯「後工程はお客様」: 自分の仕事の品質は自分の工程で保証する(自工程完結)。次の工程をお客様と考え、不良もムダも流さない。
- **Closing impact**: (1枚構成のため独立した結びページは設けない)最下段のオレンジ帯が結論を兼ねる — 聴き手が持ち帰る一句は「後工程はお客様」

---

## X. Speaker Notes Requirements

One speaker note file per page, saved to `notes/`:

- **Filename**: match SVG name(`01_kaizen_zentai.svg` → `notes/01_kaizen_zentai.md`)
- **Content**: 研修調・話し言葉。所要 約2分。構成=①逆説フックの提示 → ②書籍の失敗例(2倍生産→運搬・保管のムダ)→ ③全体最適の実践(タクトタイム・前後工程との相談)→ ④「後工程はお客様」で締め
- **Style**: conversational(研修・勉強会向け)/ Purpose: instruct

---

## XI. Technical Constraints Reminder

### SVG Generation Must Follow:

1. viewBox: `0 0 1280 720`
2. Background uses `<rect>` elements
3. Text wrapping uses `<tspan>`(`<foreignObject>` FORBIDDEN)
4. Transparency uses `fill-opacity` / `stroke-opacity`; `rgba()` FORBIDDEN
5. FORBIDDEN: `mask`, `<style>`, `class`, `foreignObject`
6. FORBIDDEN: `textPath`, `animate*`, `script`
7. Text characters: raw Unicode(`→`, `—`, `○`, `✗` など); HTML named entities FORBIDDEN; XML 予約文字は `&amp;` `&lt;` `&gt;` `&quot;` `&apos;` でエスケープ
8. `marker-start` / `marker-end` は条件付き許可(`<marker>` は `<defs>` 内、`orient="auto"`、三角/菱形/円のみ)
9. `clipPath` は `<image>` 要素のみ条件付き許可(本デッキは画像なしのため不使用)

### PPT Compatibility Rules:

- `<g opacity="...">` FORBIDDEN(子要素に個別設定)
- Inline styles only; external CSS and `@font-face` FORBIDDEN

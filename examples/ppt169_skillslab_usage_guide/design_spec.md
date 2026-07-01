# スキルズラボ予約システム 使い方ガイド（事務担当者向け）- Design Spec

> 人間可読の設計ナラティブ。機械可読の実行契約は `spec_lock.md`（Executor が各ページ生成前に再読）。相違時は `spec_lock.md` を優先。

## I. Project Information

| Item | Value |
| ---- | ----- |
| **Project Name** | skillslab_usage_guide |
| **Canvas Format** | PPT 16:9 (1280×720) |
| **Page Count** | 20 |
| **Design Style** | soft-rounded（丸角カード・親しみやすく実務的）|
| **Target Audience** | スキルズラボを運営する**事務担当者**（臨床キャリア支援部）。管理者画面と代理入力フォームの両方を扱う人。 |
| **Use Case** | 新システムの使い方説明会・オンボーディング資料。使用場面ごとに機能と操作を解説。 |
| **Delivery Purpose** | `balanced`（説明会で投影しつつ、後から手引きとして読み返す）。body 24px。 |
| **Content Strategy** | balanced〜やや free。ソース（実装コード＋各docs＋議事録）を再構成し「使用場面別」に組み替える。事実（コード挙動・数値・運用決定）は改変せずソースに忠実。 |
| **Created Date** | 2026-07-01 |

---

## II. Canvas Specification

| Property | Value |
| -------- | ----- |
| **Format** | PPT 16:9 |
| **Dimensions** | 1280×720 |
| **viewBox** | `0 0 1280 720` |
| **Margins** | 左右 64px / 上下 52px |
| **Content Area** | 1152×616 |

---

## III. Visual Theme

### Theme Style

- **Mode**: instructional（教える構成。概念を順序立てて分解し、場面ごとに1トピック）
- **Visual style**: soft-rounded（丸角カード rx12–16・やさしい陰影・実システムの Bootstrap 丸角UIに呼応）
- **Theme**: Light theme
- **Tone**: 実務的・信頼感・親しみやすい・医療現場の業務ツール

### Color Scheme

医療・ヘルスケア基調のティール（`#0E7A6E`）を主役に、暖色アンバーと情報ブルーを差し色に。ステータス色（保留=アンバー／承認=グリーン／差戻し・取消=レッド・グレー）を意味の固定色として全ページ共通で使用。60-30-10（白60・ティール30・差し色10）。

| Role | HEX | Purpose |
| ---- | --- | ------- |
| **Background** | `#FFFFFF` | ページ背景 |
| **Secondary bg** | `#F2F7F6` | カード背景・セクション背景（淡いティールグレー） |
| **Primary** | `#0E7A6E` | 見出し装飾・キーセクション・アイコン（ティール） |
| **Primary dark** | `#0B5D53` | 章扉・カバー背景の濃色 |
| **Accent** | `#E08A2C` | 重要ハイライト・強調（アンバー） |
| **Secondary accent** | `#2F6FB0` | 補助強調・リンク・情報（ブルー） |
| **Body text** | `#1F2A2E` | 本文（ダークスレート） |
| **Secondary text** | `#566268` | 注釈・キャプション |
| **Tertiary text** | `#8A979C` | 補足情報・フッター |
| **Border/divider** | `#DCE6E4` | カード枠線・区切り線 |
| **Grid/hairline** | `#EAF1EF` | 面の持ち上げ・薄い罫 |
| **Success** | `#2E9E6B` | 承認済み（グリーン） |
| **Warning** | `#E0A72E` | 保留中（アンバー） |
| **Danger** | `#D45B4E` | 差戻し・強制入力の警告（レッド） |
| **Muted state** | `#8A979C` | 取消済（グレー） |

> ステータス固定色: 保留中=Warning `#E0A72E` / 承認済み=Success `#2E9E6B` / 差戻し=Danger `#D45B4E` / 取消済=Muted `#8A979C`。

---

## IV. Typography System

**Typography direction**: 和文モダンゴシック（親しみやすいヒューマニスト系サンセリフ）。soft-rounded の「開いた・やわらかい字面」に合わせ、游ゴシックを主役に。タイトルは太ウェイトで、本文と同族のコンコード＋ウェイト差でヒエラルキーを付ける。

> **PPT-safe**: 先頭に来る和文フォントは Windows/Office 標準の「Yu Gothic（游ゴシック）」。Meiryo（メイリオ）と Hiragino Kaku Gothic ProN（macOS プレビュー）をフォールバックに。すべてプリインストール前提でフォント欠落による Calibri 置換を回避。

| Role | 和文 | 欧文 | Fallback tail |
| ---- | ---- | ---- | ------------- |
| **Title** | `"Yu Gothic", "Hiragino Kaku Gothic ProN", "Meiryo"` | ― | `sans-serif` |
| **Body** | `"Yu Gothic", "Hiragino Kaku Gothic ProN", "Meiryo"` | ― | `sans-serif` |
| **Emphasis** | same as Body（ウェイト差で強調） | ― | `sans-serif` |
| **Code** | ― | `Consolas, "Courier New"` | `monospace` |

**Per-role font stacks**:

- Title: `"Yu Gothic", "Hiragino Kaku Gothic ProN", "Meiryo", sans-serif`
- Body: `"Yu Gothic", "Hiragino Kaku Gothic ProN", "Meiryo", sans-serif`
- Emphasis: same as Body
- Code: `Consolas, "Courier New", monospace`

### Font Size Hierarchy

**Baseline (px)**: Body = 24（balanced）。すべて body からの比率でクリーンな偶数 px に丸める。

| Purpose | Slot | Size (px) |
| ------- | ---- | --------- |
| Cover title | cover_title | 72 |
| Chapter / section opener | chapter_title | 54 |
| Hero number（場面番号・KPI） | hero_number | 56 |
| Page title | title | 40 |
| Subtitle | subtitle | 30 |
| Subheading（ブロック見出し） | subheading | 28 |
| Lead（各ページの核メッセージ） | lead | 26 |
| **Body** | body | **24** |
| Annotation / caption / モック内テキスト | annotation | 18 |
| Page number / footnote / タグ | footnote | 16 |

---

## V. Layout Principles

### Page Structure

- **Header area**: 上 52–120px。ページタイトル＋核メッセージ（lead）＋左のティールアクセントバー。章番号/場面バッジは右上。
- **Content area**: 中央 616px 高。場面ページは「左=手順ステップ／右=UIモック」の非対称分割（4:6 または 5:5）を基本に。
- **Footer area**: 下 40px。左にプロジェクト名、右にページ番号（`NN / 20`）。

### Layout Patterns（ページごとに使い分け）

- **表紙/章扉/まとめ**: 単一カラム中央＋濃色背景（anchor）。
- **Before/After・比較**: 対称分割（5:5）カード。
- **場面ページ**: 非対称分割（左ステップ 4 : 右モック 6）。
- **機能マップ・ステータス**: 多列カード／バッジグリッド（dense）。
- **優先順位（ヒエラルキー）**: 中央集約・積み上げ（breathing）。
- **フロー**: 左右の帯（レーン）＋矢印。

### Spacing

- 安全マージン 64px（上下 52px）／ブロック間 28–36px／アイコン-テキスト 12px。
- カード: gap 24px・padding 24–28px・角丸 rx14。
- モック（UI再現）: 外枠 rx16、内部要素は rx8–10。淡いティールのウィンドウバー＋タブ。

---

## VI. Icon Usage Specification

### Source

- **Built-in icon library**: `tabler-filled`（丸みのある塗りアイコン。soft-rounded に調和）。viewBox `0 0 24 24`。
- **Usage**: `<use data-icon="tabler-filled/icon-name" .../>`。以下の承認済みリストのみ使用。

### Recommended Icon List（インベントリ）

| Purpose | Icon Path |
| ------- | --------- |
| システム/ホーム | `tabler-filled/home` |
| ダッシュボード | `tabler-filled/dashboard` |
| カレンダー/予約 | `tabler-filled/calendar` |
| 単発予約/利用日 | `tabler-filled/calendar-event` |
| 複数予約/期間 | `tabler-filled/calendar-month` |
| テンプレート/一括 | `tabler-filled/stack` |
| 承認/完了 | `tabler-filled/circle-check` |
| 差戻し/却下 | `tabler-filled/circle-x` |
| 申請者/人数 | `tabler-filled/user` |
| 予約一覧 | `tabler-filled/clipboard-list` |
| 承認待ち | `tabler-filled/clipboard-check` |
| 代理入力/編集 | `tabler-filled/edit` |
| 直接編集 | `tabler-filled/pencil` |
| 削除/キャンセル | `tabler-filled/trash` |
| 入室コード/鍵 | `tabler-filled/key` |
| コード（丸） | `tabler-filled/circle-key` |
| 臨時枠/強制入力 | `tabler-filled/bolt` |
| 注意/警告 | `tabler-filled/alert-triangle` |
| 準備物品 | `tabler-filled/basket` |
| 研修/医療 | `tabler-filled/medical-cross` |
| エクスポート | `tabler-filled/download` |
| 操作ログ/履歴 | `tabler-filled/versions` |
| 重複防止/セキュリティ | `tabler-filled/shield-check` |
| 通知（ベル） | `tabler-filled/bell` |
| メール通知 | `tabler-filled/mail` |
| 病院行事 | `tabler-filled/hospital-circle` |
| 情報 | `tabler-filled/info-circle` |
| FAQ/ヘルプ | `tabler-filled/help-circle` |
| フロー矢印 | `tabler-filled/circle-arrow-right` |
| 空き確認/検索 | `tabler-filled/search` |
| 閲覧/確認 | `tabler-filled/eye` |
| 端末/スマホ | `tabler-filled/device-mobile` |
| 設定/管理 | `tabler-filled/settings` |
| チェックリスト | `tabler-filled/list-check` |
| 送信/申請 | `tabler-filled/send` |
| 集計/レポート | `tabler-filled/report-analytics` |
| 絞り込み | `tabler-filled/filter` |

---

## VII. Visualization Reference List

データチャート・チャートテンプレートの使用なし（フロー図・比較カード・UIモックはすべてネイティブSVGで手描き）。`page_charts` は空。

---

## VIII. Image Resource List

画像リソースなし（Acquire Via: none）。**「モック」はAI画像・写真ではなく、ネイティブSVGでUI画面を再現**（角丸ウィンドウ枠・タブ・カード・ボタン・フォーム部品を図形とテキストで構築）。編集可能な PPTX 図形として出力され、フォント欠落・ラスタ劣化がない。

---

## IX. Content Outline

### Part 1: 導入 ― このシステムとは

#### Slide 01 - Cover
- **Cover impact**: 「紙とExcelの往復を、1画面に。」— システムの提供価値を一言で掲げるタイポグラフィポスター。濃いティール背景に大きな和文タイトル、右下に予約カードの小さなモック片を添えて実物感を出す。
- **Layout**: 濃色フルブリード＋左寄せ大タイトル＋サブタイトル＋対象/日付の情報行。
- **Title**: スキルズラボ予約システム 使い方ガイド
- **Subtitle**: 事務担当者向け ― 機能と、使用場面ごとの使い方
- **Info**: 臨床キャリア支援部 / 2026年

#### Slide 02 - このガイドの読み方（アジェンダ）
- **Layout**: 単一カラム＋4ブロックの縦リスト（Part 1–4）。
- **Title**: このガイドで分かること
- **Core message**: 「機能一覧」ではなく「あなたの業務の場面ごと」に、何をどう操作するかが分かる。
- **Content**: Part1 導入（なぜ・全体の流れ）／ Part2 機能の全体像とダッシュボード／ Part3 使用場面別ガイド（承認・代理入力・臨時枠・複数予約・入室コード・物品・エクスポート）／ Part4 仕組みと運用（重複防止・ステータス・優先順位・運用ルール・FAQ）。

#### Slide 03 - なぜ導入するのか（Before / After）
- **Layout**: 対称分割 5:5。左=As-Is（赤系・痛み）／右=To-Be（ティール・改善）。下部に工数削減の要点バー。
- **Title**: なぜ導入するのか ― 紙とExcelのムダをなくす
- **Core message**: 核心は「紙申請 → Excel転記」というムダ作業の撲滅と、利用者の来訪 2回→1回。
- **Content**: As-Is（紙申請・2回来訪・事務がカレンダー手記入・Excel転記・口頭でパスワード）／ To-Be（Webフォーム・当日1回・自動重複チェック・承認と同時にカレンダー自動反映・入室コードはアプリ内表示）。

#### Slide 04 - 全体の流れ（申請 → 承認 → 利用）
- **Layout**: 3レーン（利用者／システム／事務）横帯＋矢印で申請〜利用を1本の流れに。
- **Title**: 全体の流れ ― 申請から利用まで
- **Core message**: 事務の出番は「内容確認して承認/差戻し」。承認すれば後は自動（カレンダー反映＋通知）。
- **Content**: 利用者=Web申請→予約一覧で状況確認→当日利用。システム=重複チェック→受付(保留中)→承認時にカレンダー登録＋通知メール。事務=ダッシュボードで確認→承認/差戻し→準備物品確認。

### Part 2: 機能の全体像

#### Slide 05 - 機能マップ
- **Layout**: 3カラムカード（利用者向け／事務・管理者向け／共通基盤）。
- **Title**: 何ができるのか ― 機能マップ
- **Core message**: 利用者は「申請」、事務は「承認と管理」、その裏で共通基盤（重複チェック・カレンダー同期・通知）が自動で動く。
- **Content**: 利用者=空き確認・単発/複数予約・予約一覧・キャンセル。事務=承認WF・代理入力・臨時枠・入室コード記録・物品セット・エクスポート・操作ログ。共通=重複チェック・排他制御・カレンダー同期・メール通知。

#### Slide 06 - 事務ダッシュボードの見方【モック】
- **Layout**: 非対称分割 6:4。左=ダッシュボードのUIモック（大）／右=4つの見どころ注釈。
- **Title**: 事務ダッシュボードの見方
- **Core message**: 1画面で「承認待ち・対象日の予約・準備物品・入室コード送付状況」を把握できる。
- **Content**: モック=上部に日付フィルタ、承認待ちリスト（保留中バッジ）、対象日の予約一覧、準備物品サマリ、パスワード送付管理。注釈=①承認待ちは要対応 ②対象日の予約 ③物品は自動集計 ④コード送付状況。

### Part 3: 使用場面別ガイド

#### Slide 07 - 使用場面別ガイド（章扉）
- **Layout**: 濃色 anchor。中央に章タイトル＋6場面のピル一覧。
- **Title**: 使用場面別ガイド
- **Core message**: ここからは、事務の実務を「場面」に分けて、機能と操作をひとつずつ。
- **Content**: A 承認 / B 代理入力 / C 臨時枠 / D 複数予約 / E 入室コード / F 物品・G エクスポート。

#### Slide 08 - 場面A：スポット利用の承認【モック】
- **Layout**: 非対称分割 5:5。左=3ステップ手順／右=承認待ちカードのモック（承認・差戻しボタン）。
- **Title**: 場面A ― スポット利用の承認
- **Core message**: 最も多い日常業務。届いた「保留中」を確認して、承認か差戻しを押すだけ。
- **Content**: 手順=①ダッシュボードの承認待ちを開く ②内容（区画・日時・人数・目的）を確認 ③承認/差戻し。承認→カレンダー自動反映＋承認メール。差戻し→理由を添えて通知。補足=スポットは紙・電話を廃止し原則100%アプリ。承認は毎週月曜MTGのリズムでも。

#### Slide 09 - 場面B：定期利用の代理入力【モック】
- **Layout**: 非対称分割 5:5。左=対象と手順／右=予約追加フォームのモック。
- **Title**: 場面B ― 定期利用の代理入力
- **Core message**: 病院行事・看護部行事・クリクラ等の定期利用は、事前提出スケジュールを事務がシステムへ代理入力して枠を確保する。
- **Content**: 対象=事前にスケジュール提出される定期利用。手順=予約追加（またはパターン/日付で定期予約追加）→区画・日時・人数・目的→即時承認で登録。管理者は1年以上先も登録可・即時承認可。端末を持てない職員のフォールバックも兼ねる。

#### Slide 10 - 場面C：臨時枠 ／ 強制入力【モック】
- **Layout**: 非対称分割 5:5。左=いつ使う＋退避の仕組み／右=強制追加ダイアログのモック（警告色）。
- **Title**: 場面C ― 臨時枠（強制入力）で最優先枠を確保
- **Core message**: 病院行事など突発の最優先事項は、既存予約を退避してでも枠を確保できる。ただし強い権限、確認必須。
- **Content**: いつ=口頭で急に決まる病院行事・視察。仕組み=重複する既存予約を退避（取消）→操作ログに記録→最優先枠を承認済みで登録→カレンダー反映。注意=退避予約への自動メールは送らず、事務が口頭で通知する運用。乱用しない。

#### Slide 11 - 場面D：複数予約の承認【モック】
- **Layout**: 非対称分割 5:5。左=テンプレート→子予約の考え方／右=プレビュー（重複警告）のモック。
- **Title**: 場面D ― 複数予約（定期）の承認
- **Core message**: 複数予約はテンプレート（親）で届く。承認すると、重複しない日付だけ個別予約（子）が自動生成される。
- **Content**: 種類=パターン指定（毎週/隔週/毎月×曜日）・日付指定（自由選択）。承認時に再度重複チェック→重複日はスキップし「N件重複」を警告。承認メールに生成件数を記載。上限=1申請100件・パターン最長1年。

#### Slide 12 - 場面E：入室コードの受け渡し【モック】
- **Layout**: 非対称分割 5:5。左=方式Aのルール／右=予約詳細のコード表示モック。
- **Title**: 場面E ― 入室コードの受け渡し
- **Core message**: コードはメールに載せない。承認済み＋本人だけがアプリの予約詳細で確認。月次でローテーション。
- **Content**: 方式A=アプリ内表示＋月次ローテ。表示条件=承認済み＋申請者本人・利用前日〜利用時間帯。承認メールは「承認した/コードはシステムで確認」だけ。事務の「パスワード送付(SENT)」は「アプリで閲覧可能にした」記録に読み替え。

#### Slide 13 - 場面F：準備物品の確認
- **Layout**: 非対称分割 6:4。左=物品サマリのモック／右=研修別の物品セット3種。
- **Title**: 場面F ― 準備物品の確認
- **Core message**: 対象日の予約から必要物品を自動集計。橋井さんの準備がダッシュボードだけで完結する。
- **Content**: ダッシュボードで「今日/日別の予約」＋物品（品目×数量）を確認。研修別セット=縫合練習／腹腔鏡練習／BLS研修。物品はマスタ管理（物品セット）。

#### Slide 14 - 場面G：エクスポートと変更履歴
- **Layout**: 対称分割 5:5。左=エクスポート／右=操作ログ（監査）。
- **Title**: 場面G ― エクスポートと変更履歴
- **Core message**: 実績集計はワンクリックでエクスポート。誰が・いつ・何を変えたかは操作ログに残る。
- **Content**: エクスポート=人数・日時・品目を `SkillLab Exports` フォルダへ出力。操作ログ=承認/編集/削除/強制入力を記録。複数人での入力にも対応。

### Part 4: 仕組みと運用

#### Slide 15 - 重複が起きない仕組み
- **Layout**: 上=排他制御の流れ（ロック→重複チェック→作成→解放）／下=重複判定ルール3点。
- **Title**: 二重予約が起きない仕組み
- **Core message**: 申請処理を1件ずつ直列化し、「申請中」も予約済み扱いにするから、早い者勝ちで二重予約が起きない。
- **Content**: 排他制御=ロック取得(最大30秒)→重複チェック→レコード作成→必ず解放。判定=同一区画/全区画×時間重複、対象は承認済み＋申請中。現場の変化=管理者は重複調整から手を引き、区画を分けたい時は利用者同士で交渉。

#### Slide 16 - ステータスの見方【バッジ】
- **Layout**: 4カードのバッジグリッド＋対応早見。
- **Title**: ステータスの見方
- **Core message**: 「保留中」だけが事務の要対応。色で一目で分かる。
- **Content**: 保留中(承認待ち・要対応)／承認済み(利用可能・カレンダー反映済)／差戻し(再申請待ち)／取消済(キャンセル)。補足=利用者画面は英語表示、管理画面は日本語でバラつき→日本語バッジ統一を検討中。

#### Slide 17 - 予約の優先順位（ヒエラルキー）
- **Layout**: breathing。中央にピラミッド/積み上げ4段。
- **Title**: 予約の優先順位
- **Core message**: 枠が競合したときの判断軸。上ほど優先。
- **Content**: 病院行事（MMC共催・視察）＞ 看護部行事 ＞ 定期利用（クリクラ等）＞ スポット利用。臨時枠（場面C）はこの最優先対応のための手段。

#### Slide 18 - 運用ルール・注意点
- **Layout**: 2×2カード。
- **Title**: 運用ルール・注意点
- **Core message**: システムの外側で握っておくべき4つの約束事。
- **Content**: ①BLS研修は窓口申請（Webフォーム対象外の可能性）②区画選択の目安づくり（暗黙知の形式知化）③端末制約→代理入力でフォールバック ④まず一部部署でテスト運用→トップダウンで公式ルール化（看護部の取り込みがカギ）。

#### Slide 19 - よくある質問（FAQ）
- **Layout**: 2カラム Q&A リスト。
- **Title**: よくある質問
- **Core message**: 現場で聞かれやすい疑問に先回りで答える。
- **Content**: 承認まで1〜2営業日／変更はキャンセル→再申請／「重複あり」は別枠か管理者判断／承認メール未着は迷惑メール・ドメイン確認／複数予約は最大100件・最長1年。

#### Slide 20 - Closing
- **Closing impact**: 「迷ったら、この1枚。事務の実務は“場面”で覚える。」— 6場面のミニ早見＋事務局連絡先で締める。
- **Layout**: 濃色 anchor。中央にキーメッセージ、下に場面早見ピルと問い合わせ先。
- **Content**: まとめ=場面A承認/B代理入力/C臨時枠/D複数予約/E入室コード/F物品/Gエクスポート。問い合わせ=スキルズラボ事務局（平日9:00〜17:00）。

---

## X. Speaker Notes Requirements

1ページ1ファイル、`notes/` に保存（Executor 後に total.md へ集約）。説明会でそのまま話せる口調（patient・explanatory）。各ページの核メッセージ→具体例→次ページへの橋渡し。

---

## XI. Technical Constraints Reminder

- viewBox `0 0 1280 720`。背景は `<rect>`。テキスト折返しは `<tspan>`（`<foreignObject>` 禁止）。
- 透明度は `fill-opacity`/`stroke-opacity`（`rgba()` 禁止）。`<g opacity>` 禁止（各子要素に個別指定）。
- 禁止: `mask`/`<style>`/`class`/`foreignObject`/`textPath`/`animate*`/`script`/`@font-face`。
- 文字は生Unicode（`—` `→` `©` 等）。XML予約語は `&amp; &lt; &gt;` でエスケープ。
- モックのUI部品は全てネイティブ図形（`<rect rx>`・`<line>`・`<circle>`・`<text>`・`<use data-icon>`）で構築。

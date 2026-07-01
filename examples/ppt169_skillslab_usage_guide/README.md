# skillslab_usage_guide

スキルズラボ予約システムの使い方を、**事務担当者向け**に解説する日本語スライド（全20ページ）。機能を「使用場面ごと」に分けて説明し、管理画面のUIモックをネイティブSVGで再現している。

- Canvas format: ppt169 (1280×720)
- Created: 20260701
- Language: 日本語
- Mode / Visual style: instructional / soft-rounded
- Icons: tabler-filled ／ Images: なし（モックはネイティブSVGでUI再現）

## 構成（使用場面ベース）

1. 表紙 ／ 2. このガイドで分かること ／ 3. 導入の背景（Before/After）／ 4. 全体の流れ（申請→承認→カレンダー反映）
5. 機能マップ ／ 6. 事務ダッシュボードの見方【モック】
7. 章扉：使用場面別ガイド ／ 8. 場面A 承認【モック】／ 9. 場面B 代理入力【モック】／ 10. 場面C 臨時枠・強制入力【モック】
11. 場面D 複数予約の承認【モック】／ 12. 場面E 入室コード【モック】／ 13. 場面F 準備物品【モック】／ 14. 場面G エクスポート・操作ログ【モック】
15. 二重予約が起きない仕組み ／ 16. ステータスの見方 ／ 17. 予約の優先順位 ／ 18. 運用ルール ／ 19. FAQ ／ 20. まとめ・問い合わせ先

## Directories

- `svg_output/`: raw SVG output（Executor 生成物）
- `svg_final/`: finalized SVG output（アイコン埋め込み・角丸→path 済み）
- `notes/`: 発表用スピーカーノート（`total.md` ＋ ページ別）
- `sources/`: 内容ソース（Skillslab 実装コード・docs・議事録から整理した Markdown）
- `icons/`: 使用アイコン（tabler-filled）
- `exports/`: 生成 PPTX（20ページ・16:9・スピーカーノート埋め込み）
- `design_spec.md` / `spec_lock.md`: 設計仕様と実行ロック

## 出典

Skillslab リポジトリ（`my-gas/` の GAS 実装、`docs/仕様書.md`・`docs/ユーザーガイド.md`・`docs/設計の整理_UX5段階モデル.md`、`meetings/` の議事録）を一次情報として整理。コードの現状挙動（`AdminService.js` ほか）を最優先の事実とした。

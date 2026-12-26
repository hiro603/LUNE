# CLAUDE.md

ヘアサロン LUNE のサイト（ポートフォリオ用の架空案件）。静的 HTML + SCSS、ビルドツールなし。

## 構成

- トップ / about / menu / news / contact + スタイル紹介ページ群（`style-*.html`: short / medium / long / bob / perm / hilight）
- `assets/scss/` → `assets/css/`（FLOCSS × BEM。規約は web-coding スキルが正）
- `_assets-src/` — 書き出し前の素材置き場（コミット対象外の運用）

## 開発

- 開発サーバー起動は dev スキル（sass watch + live-server）
- 納品前チェックは `/qa-scan` → `/pre-deploy`

## 注意

- スタイル紹介ページはテンプレート複製で増える。1ページ直したら `style-*.html` 全部に同じ修正が要るか確認
- 架空案件（納品していない）。不具合は直してよい。トップに架空案件の注記（`c-notice`）を置く

# ゴールドジム南船橋千葉 キッズスクール LP

Gold's Gym Minamifunabashi Chiba — Kids School Landing Page

## 概要

- **スタイル**: California Beach（砂・オーシャン・オレンジ）
- **構成**: Pure HTML/CSS/JS single-file（`index.html` 1本）
- **デプロイ**: Cloudflare Pages（`ggminamifunabashi-kids` プロジェクト）
- **URL**: https://ggminamifunabashi-kids.pages.dev

## ファイル構成

```
index.html          ← LP本体（HTML/CSS/JS全て1ファイル）
school-info.md      ← スクール情報の原本（クラス・料金・講師）
*.jpg / *.png       ← 画像ファイル（必ずASCII名）
```

## セクション構成

| # | セクション | 内容 |
|---|-----------|------|
| ① | Hero | キャッチコピー + フルスクリーン写真 |
| ② | Identity | RESULTS FOR EVERYBODY. + 詩的サブコピー + クラスバッジ |
| ③ | Philosophy | 「これは習い事じゃない。人生の経験だ。」 |
| ④ | Story | 体験者の変化をストーリー形式で |
| ⑤ | Stage | ステージがこの子を変える + 発表会4枚グリッド |
| ⑥ | California | ゴールドジムの歴史・世界観 |
| ⑦ | Reassure | 安心ポイント3つ |
| ⑧ | Voice | 保護者の声（testimonials） |
| ⑨ | Partners | 協力スクール一覧 |
| ⑩ | Classes | 6クラス詳細カード |
| ⑪ | FAQ | よくある質問 |
| ⑫ | Final CTA | 申込ボタン + 電話番号 |

## デザインシステム

```css
:root {
  --sand: #F4EDD8;    /* ベージュ背景 */
  --ocean: #1A5F8C;   /* メイン青 */
  --ocean-dk: #0F3D5E;
  --orange: #E8541A;  /* CTAボタン */
  --mustard: #D4920A; /* アクセント金 */
  --text: #2A1F0F;
  --max: 900px;       /* 最大幅 */
}
```

- フォント: **Oswald**（英語見出し）+ **Zen Kaku Gothic New**（日本語）
- ブレークポイント: `640px`（スマホ/PC切り替え）
- フェードイン: `.fi` クラス → スクロール時に `.up` 付与（IntersectionObserver）

## デプロイ方法

```bash
mkdir -p /tmp/lp-deploy
cp index.html /tmp/lp-deploy/
cp *.jpg *.png /tmp/lp-deploy/ 2>/dev/null || true
cd /tmp/lp-deploy
npx wrangler pages deploy . --project-name ggminamifunabashi-kids --branch main
```

## 注意事項

- **画像ファイル名は必ずASCII**（英数字のみ）。日本語名はCloudflare PagesでURLエンコードが崩れる
- 例: `チアダンス.png` → `hero-cheer.png` にコピーして使う
- `.heic` ファイルはWeb非対応 → `sips -s format jpeg` でJPGに変換する
- `school-info.md` が情報の原本。コピー変更時はこちらも更新する

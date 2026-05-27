# CLAUDE.md — Claude Code 用プロジェクト指示

## このプロジェクトについて

ゴールドジム南船橋千葉キッズスクールのランディングページ（LP）。
Pure HTML/CSS/JS single-file構成。デプロイ先はCloudflare Pages。

---

## 作業ルール

### ファイル編集
- **編集対象は基本 `index.html` 1本**
- コピー変更があれば `school-info.md` も合わせて更新する
- HEICファイルは直接使えない → `sips -s format jpeg` でJPG変換 → ASCII名でコピーして使う

### 画像ファイル名
- **日本語ファイル名は絶対にNG**（CloudflareでURL崩れ）
- 必ずASCII名にコピーしてからHTMLに記述する
- 例: `千葉ジェッツ.png` → `class-cheer.png`

### デプロイ
```bash
cp index.html /tmp/kids-lp-b/
cp *.jpg *.png /tmp/kids-lp-b/ 2>/dev/null || true  # 新しい画像があるとき
cd /tmp/kids-lp-b
npx wrangler pages deploy . --project-name goldsgym-kids-lp --branch main
```

---

## デザインシステム

```css
:root {
  --sand: #F4EDD8; --sand-lt: #FAF6EC; --sand-dk: #E2D4B0;
  --cream: #FDFAF3;
  --ocean: #1A5F8C; --ocean-dk: #0F3D5E; --ocean-lt: #3D8AB5;
  --orange: #E8541A; --orange-dk: #B83A08;
  --mustard: #D4920A; --mustard-lt: #F0B830;
  --text: #2A1F0F; --text-mid: #5A4828; --text-lt: #8A7050;
  --white: #FFFFFF; --max: 900px;
}
```

- フォント: Oswald（英語）/ Zen Kaku Gothic New（日本語）
- CTAボタン: `--orange`、大きめ・rounded-full
- ブレークポイント: `640px`

---

## 写真カード（クラスバッジ）の注意点

横長写真を縦カード（aspect-ratio: 3/4）に入れる場合：
```html
<!-- background-size: auto 130% で縦にはみ出させてtopで文字を隠す -->
<div class="sport-badge-img" style="
  background-image: url('photo.jpg');
  background-size: auto 130%;
  background-position: center top;
"></div>
```
- 文字が上にある場合: `background-position: center bottom`
- 文字が下にある場合: `background-position: center top`

---

## SP/PC改行の切り替え方

```html
<p class="sp-text">スマホ用テキスト（<br>改行あり）</p>
<p class="pc-text">PC用テキスト（改行少なめ）</p>
```
```css
.pc-text { display: none; }
@media (min-width: 640px) {
  .sp-text { display: none; }
  .pc-text { display: block; }
}
```

---

## スクール情報

`school-info.md` 参照。6クラス：
1. キッズ・ジュニアバレエ（講師：河波佐結里）
2. テーマパークダンス（講師：YO-KO）
3. チアダンス・千葉ジェッツ（講師：Kotone）
4. ストリートダンス PEACE ONE（講師：hide）
5. 空手 三浦道場（講師：杉浦隆一 / シカゴ修業3年・指導歴20年）
6. テーマパークバレエ（講師：NANA）

お問い合わせ: 047-495-2525 / 無料体験随時受付中

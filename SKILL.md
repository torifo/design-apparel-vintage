---
name: design-apparel-vintage
description: "apparel / fashion brand landing-page design study — 'vintage' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'vintage'-style apparel / fashion brand site aesthetic. Worn with intention. apparel / fashion brandの「vintage」テーマLPのデザイン参照スキル。"
---

# design-apparel-vintage

A landing-page **design study** for a fictional **vintage**-theme apparel / fashion brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「vintage」テーマのapparel / fashion brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'vintage'-style apparel / fashion brand site — match its palette, typography and layout discipline.
- **JP:** 「vintage」系のapparel / fashion brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, design tokens (`:root` custom properties in `<style>`) and vanilla JS (`<script>` at the end) / ページ全体。CSS の変数も JS もこの中
- `spec.md` — decisions and values (buttons, header, spacing, text colors) / 決めた値
- `DESIGN_LEARNINGS.md` — what to watch for next time / 次に作るときに効くこと
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | FRAY |
| **Persona** | vintage |
| **Live Site** | [design.apparel-vintage.riumu.net](https://design.apparel-vintage.riumu.net/) |
| **Custom Domain** | `design.apparel-vintage.riumu.net` |

### Design Concept
- **Color**: Oatmeal `#F2EBE0` × terracotta `#8B5C3E` × deep walnut `#3D3028`. Amber `#C4914A` is for lines and decoration only; amber text uses the darker `--amber-ink`, secondary text `--fg-muted`
- **Typography**: Playfair Display (display) × DM Serif Text (body), with Noto Serif JP for Japanese — serif everywhere
- **Aesthetic**: Letterpress poster × vintage shop shelf
- **Buttons**: two type sizes (16px / 14px), one height (48px), one weight (600), 2px corners. No filled primary button: lines and text only, with oatmeal filling in from the left on hover
- **Header & menu**: 64px on phones, 104px from 761px up, not sticky. On phones a menu button drops a slightly tilted `popover` shaped like stitched cloth with a frayed hem
- **Signature motion**: the divider is one thread; pull it and it bows, let go and it quivers and settles in 1.2s (modeled on "Elastic String" in UI Moments)
- **Photos**: garments that match each product name, led by an old jacket with visible fraying; one shared `sepia` + slight `hue-rotate` pulls them to a faded brown, and hover brings the color back
- **UX**: Paper texture overlay, intentionally irregular grid, sepia image filter, text-heavy philosophy section, a thread divider that quivers when plucked

### 概要
| | |
|---|---|
| **ブランド** | FRAY（フレイ） |
| **ペルソナ** | vintage |
| **公開URL** | [design.apparel-vintage.riumu.net](https://design.apparel-vintage.riumu.net/) |
| **独自ドメイン** | `design.apparel-vintage.riumu.net` |

### デザインコンセプト
- **カラー**: オートミール × テラコッタ × 深ウォルナット。琥珀 `#C4914A` は線と飾りだけ。琥珀の文字は濃い `--amber-ink`、補足の文字は `--fg-muted`
- **フォント**: Playfair Display（見出し）× DM Serif Text（本文）。日本語は Noto Serif JP で、全体をセリフ体にそろえる
- **世界観**: 活版印刷ポスター × 古着屋の棚
- **ボタン**: 文字は 16px と 14px の 2 つ、高さ 48px・太さ 600・角丸 2px は共通。塗りの主ボタンは置かず、線と文字だけにする。触れると生成りが左から満ちる
- **頭の帯とメニュー**: スマホ 64px・761px 以上 104px、固定しない。スマホは「メニュー」ボタンで、縫い目のある布の形の `popover` が少し傾いて降りてくる。裾はほつれている
- **その店らしい動き**: 区切りの線は 1 本の糸。引くとたわみ、離すとふるえながら 1.2 秒で収まる（手本は UI Moments の「Elastic String」）
- **写真**: 商品名と合う服だけを選び、最初の1枚はほつれの見える古い上着にする。同じ `sepia` と軽い `hue-rotate` で褪せた茶にそろえ、触れると元の色に近づく
- **UX**: 紙テクスチャ、不規則グリッド、セピアフィルター、テキスト重視の哲学セクション、引くとふるえる区切りの糸

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the `:root` custom properties in `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, photos and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **文字の色 / Text color**: 琥珀は地の生成りに対して薄いので、線と飾りだけ。文字には `--amber-ink` か `--accent` を使う。 / Amber is too light for text on oatmeal; keep it to lines and use `--amber-ink` or `--accent` for type.
- **折れ方 / Line breaks**: 大きな店名とボタンは `nowrap`。日本語の段落は `word-break: keep-all` にして、文節に `<wbr>` を入れる。 / Never wrap the big brand name or buttons; in Japanese paragraphs use `keep-all` and put `<wbr>` between phrases.
- **傾き / Tilt**: 写真は -1deg、札は -2deg まで。`rotate` で書き、現れる演出の `translate` とぶつけない。 / Tilt photos by -1deg and stamps by -2deg with `rotate`, so the reveal's `translate` does not erase it.
- **商品の並び / Product grid**: 幅を少しずつ変えて下端をそろえる。最後の段に 1 点だけ残すと、横に穴が空く。 / Vary the widths and align the bottoms like a shelf; one leftover card on the last row leaves a hole.
- **動き / Motion**: 糸のふるえは 1 か所だけ。必ずまっすぐに戻して止め、指で縦に流すのを止めない。 / Use the thread once, always let it settle flat, and never block vertical scrolling on it.
- **写真 / Photos**: 目で見て、商品名と合う服だけを使う。ハンガーや札に写ったほかのブランドの名も確かめる。 / Use only photos you have looked at; check hangers and tags for other brands' names.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.

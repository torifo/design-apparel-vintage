# FRAY — design-apparel-vintage Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-18  
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
サステナブルファッション・古着好きの若い女性（22–27歳）は、エコ系ブランドのサイトが「地味・説教的・デザインが古い」と感じており、思想には共感しても購買意欲が沸かない。古さを美学として昇華したビジュアル表現が不足している。

### Goal
活版印刷ポスターと古着屋の棚を美学的出発点とした架空ブランド「FRAY」のランディングページを実装する。テクスチャ・セリフ体・アース系カラーで「古さを愛でる」世界観を検証する。

### Non-Goals
- 実際の古着在庫検索
- カート・決済機能
- CMS連携

### Background
- FRAYは本デザイン研究のために作成した架空ブランドであり、実在のブランド・店舗・商品ではない
- `design-apparel-vintage` リポジトリ、`design.apparel-vintage.riumu.net` 独自ドメイン予定
- 同シリーズ4作のうちの1作（他3作と明確に異なるライトモード・温暖色設計）

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | vintage（22–27歳女性・クリエイター） | ページを開いた瞬間にブランドの哲学を感じたい | 「このブランドは本物だ」と信頼できる |
| US-02 | vintage | ブランドの思想をじっくり読みたい | 共感してから購入を検討できる |
| US-03 | vintage | 商品の素材・ストーリーを知りたい | 「意志ある消費」ができる |
| US-04 | vintage | スマートフォンでゆっくり閲覧したい | 通勤中でも没入できる |

### Acceptance Criteria (EARS notation)

**US-01: ファーストビューでの哲学提示**
- WHEN ページが読み込まれた THEN オートミール背景・セピア写真・Playfair Displayフォントのヒーローが表示される
- WHEN ヒーローが表示された THEN ブランド名「FRAY」とタグライン「Worn with intention」が読める
- WHEN ページを見た THEN デジタルっぽさが感じられず、印刷物を見ているような質感がある

**US-02: テキスト重視のブラウズ**
- WHEN ユーザーがブランドストーリーに到達した THEN 2段組テキスト（各150字以上）が読める
- WHEN ユーザーが読んだ THEN 素材・直し・サステナビリティへの言及がある

**US-03: 商品とプロセスの確認**
- WHEN ユーザーが商品セクションに到達した THEN 「入荷ラベル」付き商品カードが不規則グリッドで表示される
- WHEN プロセスセクションに到達した THEN 素材→直し→配慮の3ステップが確認できる

**US-04: モバイル対応**
- WHEN 360px幅で閲覧した THEN 全セクションが横スクロールなしで表示され、文字が切れない
- WHEN 360×740の画面で開いた THEN 写真・ブランド名・紹介文までが最初の画面に入る
- WHEN テキストを読む THEN Playfair Display が正しく表示され読みやすい

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | セピア写真フルスクリーンヒーロー | P0 | Unsplashの写真 + CSS filter |
| FR-02 | 紙テクスチャオーバーレイ | P0 | SVG noise, ライトモード向け薄め |
| FR-03 | 不規則商品グリッド（4商品、入荷ラベル付き） | P0 | |
| FR-04 | ブランドストーリーセクション（テキスト重視） | P0 | 2段組 |
| FR-05 | テクスチャブレークセクション（余白・呼吸） | P1 | 区切りの糸を1本渡す。引いて離すとふるえて収まる |
| FR-06 | プロセスセクション（3ステップ） | P1 | 素材・直し・サステナ |
| FR-07 | カテゴリセクション（2カラム） | P1 | OUTER / DRESSES。押すと合う商品へ移る |
| FR-08 | フッター（ニュースレター欄） | P2 | どこにも送らない。押すと、架空のブランドで便りが届かないことを伝える |
| FR-09 | スクロールリビール（opacity主体、ゆっくり） | P1 | translateY 少なめ |
| FR-10 | ナビゲーション（固定しない、活版印刷体ロゴ） | P0 | 固定なしで古道具感。760px以下は「メニュー」ボタンで開く |
| FR-11 | モバイルファースト対応（360px基準） | P0 | |

---

## 4. Architecture

### Page Structure

```
index.html
├── body::before                   # fixed, ペーパーテクスチャ
├── <header>                       # 固定しない、横長活版ロゴ + リンク（スマホはボタンで開くメニュー）
├── <section class="hero">         # 傾けたセピア写真 + 大型セリフ体
├── <section id="story">           # ブランド思想テキスト（2段組）
├── <section id="shop">            # 不規則商品グリッド
├── <div class="texture-break">    # 余白と区切りの糸
├── <section id="process">         # 3ステップ + 2カラムのカテゴリ
└── <footer>                       # ニュースレター
```

### Component Responsibilities

| Component | Responsibility |
|-----------|---------------|
| Texture overlay | 紙の質感。全体に固定オーバーレイ（ライトモード） |
| Nav | 固定しないことで「ページをめくる」感覚 |
| Hero | セピア写真+セリフ体で世界観を即座に提示 |
| Story | テキストで共感を育てる主役セクション |
| Shop | 不規則配置で「古着を発見する」感覚 |
| Texture break | 呼吸。読者に一息つかせる。糸に触れると、ふるえて収まる |
| Process | 透明性の提示。思想の証明 |

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| テーマ | ライトモード（オートミール） | 古着・自然素材の暖かさ | ダークモード（ARCHと被る） |
| Display font | Playfair Display | 活版印刷感、品格あるクラシック | Cormorant Garamond（LUEURに割当済） |
| Body font | DM Serif Text | セリフ体統一で古書感、読みやすい | Georgia（汎用すぎ） |
| カーソル | デフォルト | 古道具屋にデジタルカーソルは不要。思想と一致 | カスタム（デジタルすぎる） |
| Nav固定 | しない | ページをめくる感覚。固定は現代的すぎる | sticky nav（他3サイトと同質化） |
| Grain種類 | ペーパーノイズ（暖色調） | 紙の質感。ARCHの film grain と差別化 | ARCHと同じ blue-gray grain |
| アニメーション | opacity主体（移動少なめ） | 「現れる」感覚。スライドは現代的すぎる | slideUp（ARCHと同質化） |
| 商品グリッド | 幅の違う4点を、棚の同じ線に立てて並べる（下端をそろえる） | 上端がばらつき「古着屋の棚」に見える。右に大きな穴が空かない | 3点＋下に1点（右下が空き、置き忘れに見える） |
| 写真 | 商品名・見出しと中身が合う服だけ。最初の1枚は、ほつれの見える古い上着。セピアと軽い色回しで、褪せた茶にそろえる | 最初の1枚で服の店と分かり、ほつれがブランド名の説明になる | 番号で引く見本写真（山や車が出る）、ほかのブランドの名が写った写真 |

---

## 5. Design System

### Color Palette
```css
--bg:           #F2EBE0;   /* オートミール・羊皮紙 */
--bg-sub:       #E8DDD0;   /* やや沈んだ生成り */
--bg-card:      #FDFAF6;
--fg:           #2C2018;   /* 深コーヒー */
--fg-muted:     #6E5A41;   /* ウォームタン（補足の文字） */
--border:       #D4C5B0;   /* くすんだベージュ */
--accent:       #8B5C3E;   /* テラコッタ（小見出し・ボタン・糸） */
--accent-warm:  #C4914A;   /* アンバー（線と飾りだけ） */
--amber-ink:    #8F6127;   /* 同じ色相の濃いアンバー（番号の文字） */
--accent-deep:  #3D3028;   /* 深ウォルナット（長い文章） */
```

### Typography
```css
--font-display: 'Playfair Display', 'Noto Serif JP', serif;
--font-body:    'DM Serif Text', 'Noto Serif JP', serif;
```
- Google Fonts CDN から読み込み（返事を待たずに画面を出し、届いたら差し替える）
- 読み込む太さ：DM Serif Text 400（正体・斜体）、Playfair Display 500・600・700、Noto Serif JP 400・600
- 全体をセリフ体で統一（body もセリフ）

### Spacing & Motion
```css
--ease: cubic-bezier(0.4, 0, 0.2, 1);  /* ゆったり・機械的 */
/* reveal: opacity 1s, translateY 8px（少なめ） */
/* hero: fade-in 1.1s, no loader animation */
/* 触ったときの動き: 200〜350ms、押したとき 60ms で scale .97 */
```

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタンの大きさ | 標準＝文字16px（Send）、小＝文字14px（メニュー）。どちらも高さ48px・太さ600・角丸2px |
| 主ボタン | 塗りのボタンは置かない。線と文字だけにし、触れると生成りが左から満ちる |
| 頭の帯 | 高さ64px（761px以上は104px）。ロゴと「メニュー」を1行に収める。固定しない |
| スマホのメニュー | `popover`。縫い目のある布の形で、裾がほつれている。少し傾いて降りてくる。1行の高さ58px |
| 節の間隔 | `--gap-y`：72px（761px以上は112px） |
| 左右の余白 | `--gutter`：画面幅の5%（19〜64px）。ロゴ・見出し・商品・フッターの左端を同じ線にそろえる。中身の幅は1440pxまで |
| 文字の色 | 本文 `--fg`、長い文章 `--accent-deep`、補足 `--fg-muted`、小見出し・ボタン `--accent`、番号 `--amber-ink`。`--accent-warm` は線と飾りだけに使う |
| 写真の色 | ふだん `--worn`、触れたとき・リンクで来たとき `--fresh`。2つは同じ順の filter で書き、なめらかに変わるようにする |
| その店らしい動き | 区切りの糸。引くとたわみ、離すと上下にふるえながら1.2秒で収まる。横切る・触れる・キーで押すだけでも弾ける。手本はUI Moments「Elastic String」 |

---

## 9. Testing Strategy (Visual QA)

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | テクスチャ可視性、2段組テキスト、不規則グリッド配置 |
| Mobile (360px) | シングルカラム表示、セリフ体可読性、横スクロールなし、タップターゲット44px以上 |
| アニメーション | ゆっくりフェードイン確認、loaderなし（直接表示）、糸が必ずまっすぐに戻る、動きを減らす設定 |
| ホバー | 商品カードセピア解除、ゆっくりズーム |
| フォント | Playfair Display・DM Serif Text 正常適用確認 |

---

## 10. Implementation Notes

- **画像**: Unsplash の写真を `w`・`h` で切り出し、`srcset` で表示の大きさに合わせる。最初の写真だけ先に、ほかは近づいてから読む
- **セピアフィルター**: 商品と分類は `--worn`（`sepia(.5) hue-rotate(-5deg) brightness(.96)`）、ヒーローは `sepia(.6) hue-rotate(-5deg) contrast(1.03)`
- **ペーパーテクスチャ**: SVG `feTurbulence` を `position:fixed` 疑似要素、`opacity:0.045`、ライトモード向けに暖色（baseFrequency下げめ）。840px のタイルで繰り返し、画面いっぱいには描かない
- **不規則グリッド**: 1200px以上は `grid-template-columns: 1.3fr 1fr 1.14fr .98fr` と `align-items: end`。幅の違いで高さが変わり、下端だけがそろう。560〜1199px は2列、それより狭い画面は1列
- **ナビ非固定**: `position: static` — スクロールで上に消える（意図的）
- **入荷ラベル**: `rotate: -2deg` で手書き感、枠線スタイルにstamp風border
- **ローダー不使用**: 直接ヒーロー表示。派手な演出はブランド思想と矛盾
- **区切りの糸**: 1本の `<path>` を `preserveAspectRatio="none"` の SVG に描き、太さは `vector-effect: non-scaling-stroke` で保つ。引く形は `d`、ふるえは `scaleY` の正負を入れ替えるアニメーション。縦に流す指を止めないよう `touch-action: pan-y` にする
- **傾き**: `rotate` で付ける。`transform` に書くと、現れる演出や縮む動きに上書きされて消える
- **スクロールリビール**: 隠すのは JS が動いたときだけ（`html.js`）。上側の余白を大きく取り、一気に下へ飛んでも通り過ぎた分を必ず出す

---

## 11. Open Questions

| # | Question | Owner | Due | Status |
|---|----------|-------|-----|--------|
| 1 | ブランドストーリーのテキスト量（現在2段落）は増やすか | torifo | 実装時 | Open |
| 2 | `design.apparel-vintage.riumu.net` のDNS設定タイミング | torifo | 後日 | Open |
| 3 | 商品画像はセピア単色か、わずかに色付きか | torifo | 実装時 | わずかに色付き。触れると元の色に近づく |

---

## References

- [spec.md（ナビゲーター）](../spec.md)
- Font: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display), [DM Serif Text](https://fonts.google.com/specimen/DM+Serif+Text)
- Inspiration: [Flamingo vintage](https://flamingo-vintage.com), [Ragtag](https://ragtag.jp)

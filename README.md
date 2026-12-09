# tent-sale — WILD-1 tent sale page / テント特売ページ

**[日本語](#日本語) | [English](#english)**

<img src="docs/screenshot.jpg" alt="Tent sale page: red banner, item count, grid of discounted tents" width="70%">

## 日本語

### どんなアプリ？

モンゴル・エルデネットの店「WILD-1」の**テント特売**を紹介する、1ページだけのWebサイトです。最大40%引きのテント24点を、ブランド・定員・元値・特売価格つきのカードで並べます。画面の文言はモンゴル語です。

- 商品は `src/data/tents.ts` の配列に入っています（現在24点）。
- 「ДУУССАН（売り切れ）」「ЭРЭЛТТЭЙ（人気）」「ХОВОР ҮЛДСЭН（残りわずか）」のタグを付けられます。
- 割引率は元値と特売価格から自動で計算して、カードに表示します。
- 商品画像はまだ無く、仮のアイコンを表示しています。
- ビルド前に、モンゴル語のスペルチェック（`scripts/check-mn-spelling.js`）が走ります（Vercel上では省略）。

### 動かし方

```bash
npm install
npm run dev     # http://localhost:3000
```

使っている技術: Next.js 16 · React 19 · TypeScript · Tailwind CSS 4。

## English

### What is it?

A one-page site for the **tent sale** of the "WILD-1" shop in Erdenet, Mongolia. It shows 24 discounted tents (up to 40% off) as cards with brand, capacity, original price and sale price. The page text is in Mongolian.

- Products live in an array in `src/data/tents.ts` (24 items at the moment).
- A card can carry a tag: ДУУССАН (sold out), ЭРЭЛТТЭЙ (popular), ХОВОР ҮЛДСЭН (few left).
- The discount percentage is computed from the original and sale price and shown on each card.
- There are no product photos yet; a placeholder icon is shown.
- Before a build, a Mongolian spell check (`scripts/check-mn-spelling.js`) runs (skipped on Vercel).

### Run it

```bash
npm install
npm run dev     # http://localhost:3000
```

Built with Next.js 16 · React 19 · TypeScript · Tailwind CSS 4.

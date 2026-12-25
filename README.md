<div align="center">

# alonatanuki

A cute, round, pink portfolio for my illustrations, stickers, charms and animated profile pictures.

**[See the site](https://alonatanuki.vercel.app)** · [Instagram](https://www.instagram.com/alonatanuki/) · [Etsy](https://alonatanuki.etsy.com) · [ACGGoods](https://alonatanuki.acggoods.com)

<img src="docs/screenshot.webp" alt="The alonatanuki home page, with the profile picture, shop links and illustration gallery" width="800" />

</div>

## What's on the site

- **Illustrations:** full pieces in a masonry gallery
- **Stickers & charms:** chibis and Pokémon fan art
- **Animated pfps:** short looping videos that only play while they're on screen

Click any piece to see it larger, then browse with the arrow buttons, arrow keys or a swipe.

<img src="docs/stickers.webp" alt="Sylveon, Umbreon, Rowlet, Wooper, Snom and Togepi stickers" width="800" />

## Run it locally

You need [Node.js](https://nodejs.org) 22.12 or newer.

```sh
git clone https://github.com/anglerona/alonatanuki.git
cd alonatanuki
npm install
npm run dev
```

The optimized art is in the repo, so the site works without the original files.

| Command | What it does |
| --- | --- |
| `npm run dev` | Start a local server that updates as you edit |
| `npm run build` | Build the site into `dist/` |
| `npm run preview` | Preview the built site |
| `npm run lint` | Check the code with oxlint |
| `npm run optimize` | Turn the original art into small web files |

## Add new art

The original files stay out of the repo, so this only works on a computer that has **all** of them.

1. Put the new file in one of the source folders:

   | Art | Default folder | Use another folder |
   | --- | --- | --- |
   | Illustrations, chibis, videos, `Profile.png` | `~/Downloads/Art/Art` | `ART_DIR` |
   | Pokémon | `~/Downloads/alonatanuki/alonatanuki` | `STICKER_DIR` |

   `ART_DIR` and `STICKER_DIR` are environment variables.

2. Add it to the matching list in [`scripts/catalog.mjs`](scripts/catalog.mjs). The list order is the order on the site.

   ```js
   // illustrations: file, slug, title, options
   ['MyDrawing.png', 'my-drawing', 'My Drawing', { watermark: true }],
   ```

   The slug names the output files, and the title is used as alt text. `watermark` is optional and adds a small "@alonatanuki" in the corner. Chibis take a file, slug and title. Pokémon take just a file and title.

3. Run `npm run optimize`, then check the result with `npm run dev`.

4. Commit the changes to `scripts/catalog.mjs`, `public/media/` and `src/data/gallery.json`.

Files that are already optimized are skipped. If you change an option such as `watermark` on existing art, run `npm run optimize -- --force` to rebuild everything.

## How it stays fast

The optimize script shrinks about 380 MB of originals to about 12 MB.

- Each image gets a 640px thumbnail for the gallery and a version up to 1800px for the enlarged view, both in WebP.
- A tiny blurred preview shows while an illustration loads.
- Images further down the page load as you scroll.
- Videos are compressed to 1200px wide MP4s.

## Where things live

```
scripts/catalog.mjs     list of all the art
scripts/optimize.mjs    image and video processing
public/media/           optimized art (generated)
src/data/gallery.json   gallery data (generated)
src/App.jsx             page layout, tabs and tagline
src/components/         enlarged view, icons and other pieces
src/links.js            Instagram, Etsy and ACGGoods links
src/index.css           colors and styles
docs/                   images for this README
```

Built with [React](https://react.dev) and [Vite](https://vite.dev), and hosted on [Vercel](https://vercel.com). The font is [Fredoka](https://fonts.google.com/specimen/Fredoka).

## Using the art

© alonatanuki. Please don't repost the art without credit.

Pokémon and other characters in the fan art belong to their respective owners.

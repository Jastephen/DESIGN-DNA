# Jason Jonathan — Product Design Portfolio

Static multi-page portfolio prepared from the four HTML exports supplied from Google Stitch.

## Pages
- `index.html` — Home
- `works.html` — Selected Works (SHIFT, WEAVE, CARRY)
- `design-dna.html` — Design philosophy and visual system
- `about.html` — About the designer

## Assets
All main product images are stored locally in `assets/` so the site does not depend on the temporary Stitch image URLs:
- `home-hero.png`
- `shift-coffee-table.jpg`
- `weave-strap-chair.png`
- `carry-messenger-bag.png`

## Preview locally
Open `index.html` in a browser. For a more accurate local preview, run a static server from this folder, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to Vercel
Import this folder/repository in Vercel. Choose **Other** as the framework preset, leave the build command blank, and set the output directory to `.`.

The site uses Tailwind CDN and Google Fonts, so visitors need an internet connection for those external resources to load.

## Before publishing
The exported Stitch pages contain placeholder social links and an email address (`HELLO@JASONJONATHAN.DESIGN`). Replace these with your actual contact details before sharing the site publicly. Review any highly specific product specifications in the Works page to make sure they match your final product.

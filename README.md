# Gentlemen's Club — Traditional barbering, London

A concept site for a two-chair barbershop: one HTML file with its own stylesheet and script, plus a
folder of WebP plates. No framework, no bundler, no dependencies.

Live: <https://alexsaraev020.github.io/Gentlemens_Club/>

**This shop does not exist.** The address, phone number, prices, timings, staff names and gift-card
figures are illustrative, and the page labels them where a reader would otherwise take them as real.
The booking form validates and then states that nothing was sent — there is no booking system behind it.

## Run it

Open `index.html`, or serve the folder statically:

```powershell
npx serve .
```

## What is where

| | |
|---|---|
| `index.html` | everything: tokens, layout, the eleven sections, the inline SVG plan map, the script |
| `barbershop-exterior.webp` | the storefront photograph — the hero, the awning, the chairs, the mirrors and the pavement crops are all this one file framed by CSS |
| `images*.webp` `wall-0*.webp` | the five cuts and the close crops in *The Work* and *The Wall* |
| `barber-01.webp` `barber-02.webp` | the two chairs |
| `club-room.webp` `gift-card.webp` | the room (16:9, shown whole) and the printed gift card (16:10) |
| `logo.webp` | the emblem, also used as the favicon |
| `docs/portfolio/` | 16:9 screenshots used by `PORTFOLIO.md` |
| `PORTFOLIO.md` | this project's entry on the [Signal Field](https://github.com/AlexSaraev020/My_Online_CV) portfolio |

## How the interesting parts work

- **The pinned lookbook.** `pinWork()` measures `#workTrack`'s width, sets the section's height to that
  distance plus the viewport, and the scroll frame translates the track by the section's scroll progress.
  Under 900px, or with `prefers-reduced-motion`, it un-pins and the plates stack.
- **One scroll frame.** Pole progress, nav stuck state, hero dissolve, lookbook translation, club
  parallax and the ritual line all read from a single `requestAnimationFrame` loop fed by a passive
  scroll listener.
- **Reduced motion and no-JS.** `prefers-reduced-motion` disables the pinned track, the dissolves, the
  magnetic hero button, the preloader and smooth scroll; `<html class="no-js">` is removed by the script
  so motion-hidden states never hide content when the script does not run.
- **Prices and crops.** Colours are derived with `color-mix(in oklab, …)` from six brand values; the
  interior crops are one file positioned by `--cx`, `--cy`, `--rw`.

## Deploy

GitHub Pages publishes the `main` branch root directly — no build job, because there is nothing to build.

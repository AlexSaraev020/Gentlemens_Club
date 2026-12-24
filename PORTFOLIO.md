---
name: Gentlemen's Club
subtitle: A traditional London barbershop as a single HTML file — a pinned lookbook, a six-movement ritual, a booking form that sends nothing
description: A concept site for a traditional barbershop at number 205: a lookbook that scrolls sideways while the page scrolls down, a menu that expands in place, a booking form that validates honestly, all built in one file with no framework and no build step.
category: Concept site
stack:
  - HTML
  - CSS
  - JavaScript
  - WebP
  - Inline SVG
  - Google Fonts
status: live
year: 2026
role: Solo — concept, art direction, interface, interaction, deployment
cover: docs/portfolio/gc-hero.jpg
gallery:
  - docs/portfolio/gc-ritual.jpg
  - docs/portfolio/gc-services.jpg
  - docs/portfolio/gc-work.jpg
  - docs/portfolio/gc-chairs.jpg
  - docs/portfolio/gc-wall.jpg
  - docs/portfolio/gc-club.jpg
  - docs/portfolio/gc-booking.jpg
live: https://alexsaraev020.github.io/Gentlemens_Club/
repo: https://github.com/AlexSaraev020/Gentlemens_Club
tags:
  - barbering
  - concept-ui
  - single-file
  - scroll-driven
  - css-tokens
  - accessibility
updated: 2026-12-24
---

## Overview

Gentlemen's Club is a concept site for a two-chair traditional barbershop — 205 Hallowell Row,
Marylebone, London. One page, eleven sections: the storefront, the house line, the ritual of a cut in
six timed movements, the menu, the lookbook of five recent chairs, the two barbers, a wall of close
crops, the room itself, the gift card and the yearly club, the house rules, and the booking book.

The page is built as a printed thing rather than an app: ink `#0B0B0C`, ivory `#EFE6D2`, antique gold
`#B8975A`, a serif display face (Cinzel), an italic accent (Cormorant Garamond) and a plain body face
(Manrope). Prices, timings, the address and the phone number are illustrative, and the page says so
next to them.

## Problem

Barbershop sites usually present the cut as a service list: photos in equal cards, prices in a table,
a booking widget that is really someone else's iframe. None of that says what an hour in the chair is
actually like, which is the only thing a barber has to sell.

The brief was to make the visit legible instead — the order of the hour, who does which part of it, and
what the work looks like close up — without a framework, a CMS or a booking integration, and without
pretending the shop exists.

## Solution

The lookbook is the centre of the page. The five plates run sideways in a track, but there is no
horizontal scrollbar: the script measures the track once, makes the section that much taller than the
viewport, and translates the track by the section's own scroll progress. Vertical scrolling reads as
lateral movement, and each plate dissolves into the next with its own crop point, scrim and offset.
Below 900px, or with `prefers-reduced-motion`, the section simply un-pins and the plates stack.

The menu items are buttons with `aria-expanded`, not accordions made of divs: the row is the control,
the description is the thing it reveals, and the same click works on a pointer device and on a keyboard.

The booking form is the honest part. It validates service, slot, name and phone, focuses the first
field that failed, and then reports what it is holding — "Skin Fade (£42, 60 min) · Marcus Vale · 16:00
— noted locally. No booking system is connected, so nothing has been sent." The status line is an
`aria-live` region, and the same sentence is what sits there before you touch anything. "Book this
chair" under a barber checks that chair in the form before the jump lands.

Photography is treated as one set. Four of the interior crops in *The Club* are the same storefront
file cropped through CSS variables (`--cx`, `--cy`, `--rw`), so the room is re-photographed by framing
rather than by shooting again; the wall of close crops applies one graded overlay and a per-image
object position so five different photographs sit in one tonal family.

## Key features
- Lookbook pinned to vertical scroll: five plates, dissolve between them, ghost lettering behind, un-pinned under 900px or reduced motion
- Menu of five services with in-place expansion and four add-ons, priced and timed as one line
- The ritual: six movements with minutes, and a gold line that draws itself down as you scroll the list
- Booking form with real validation, chair pre-fill from a barber's card, and a status line that says plainly that nothing is sent
- A drawn plan map (inline SVG), labelled "not to scale"
- Sticky mobile book bar that appears only when no other primary call to action is on screen
- Scroll-driven barber pole in the header, word-by-word manifesto reveal, magnetic hero button on fine pointers only
- `prefers-reduced-motion` honoured everywhere: no pinned track, no dissolve, no magnetic button, no smooth scroll, no preloader

## Architecture

One file: `index.html` with its own `<style>` and `<script>`, plus a folder of WebP plates and the
wordmark. No dependencies, no bundler, no framework — GitHub Pages serves the folder as it is.

Tokens come first: brand colours are literals and everything derived from them goes through
`color-mix(in oklab, …)` — rules, hairlines, muted text at contrast ratios written in the comments next
to the values. Type is `clamp()`ed rather than breakpoint-switched, and the gutter is one fluid
variable used everywhere.

The script is one IIFE. It owns the scroll frame (pole progress, nav stuck state, hero dissolve,
lookbook translation, club parallax, ritual line) in a single `requestAnimationFrame` loop fed by a
passive scroll listener, so scroll costs one frame, not one listener per effect. Reveal, mobile-bar
and section-visibility logic use `IntersectionObserver`; the anchor nav removes the hash it would
write and focuses the target section, so keyboard and screen-reader users land where sighted users do.

`document.documentElement` starts as `no-js` and the script removes it, so the motion-hidden states only
apply once the script is actually running.

## Challenges

The pinned lookbook is a layout problem, not an animation problem: the section height has to be derived
from the track's own width, and that number has to be recomputed on resize before the next frame, or
the plates run out of road. It also had to degrade to a plain stacked row without duplicating the markup.

The other one was honesty. A concept site wants to look finished, and the fastest way to look finished
is a fake confirmation, a fake review count, or a photograph of a shop that does not exist. Every one
of those is labelled instead: the price note says illustrative, the map says not to scale, the status
line says nothing is sent.

## Future

The next real step is the booking form's other half — a service that holds a chair and answers by
message. Deliberately not here: no accounts, no reviews, no third-party booking embed, and no online
payment for the gift card, which is issued at the counter in the copy.

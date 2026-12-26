---
title: "Little Saporito Press: A Children's Author's Site, Built From a Messy Brief"
card_title: Little Saporito Press
slug: little-saporito-press
summary: "A static site for an independent children's author — book pages, a trailer, printable activities with in-page previews, real security headers, and accessibility-safe seasonal decorations, three themes so far, that can be switched off."
date: 2026-10
status: "Client work"
verified: "Confirmed directly against the live repo as of 2026-10-21 (13 commits, most recent 2026-10-17): the security headers in _headers, reduced-motion handling (covers the seasonal twinkle animation via a sitewide rule), the decorations on/off toggle, in-page PDF preview and download for both current printables, and the privacy page's own disclosure of Cloudflare Web Analytics and Google Fonts. Featured with the author's (Gina's) written permission — screenshots, the live-site link, her first name, and a description of the work. The repo link is also included since that repo is itself public (confirmed 2026-10-21). Re-checked against the repo's main branch on 2026-12-26: the three season windows in seasonal/seasons.js (Halloween 2026-10-06 to 11-05, fall 11-06 to 12-10, winter 12-11 to 2027-02-20, with the Snow Playground button from 12-22); the Strict-Transport-Security header added on 2026-11-06; the ?season= preview limited to real season names; and the sitewide reduced-motion rule, which cuts every CSS animation and transition, including the playground's, while the playground also hides its falling snow."
verified_summary: "Confirmed against the live repo and the live site 2026-10-21; the seasonal work re-checked 2026-12-26. Featured with the author's written permission."
audience: [web]
stack: [HTML, CSS, JavaScript, Cloudflare Pages]
repo: https://github.com/MgnCoding2020/gina-author-site
demo: https://www.littlesaporitopress.com
---

<!-- DRAFT: fifth and final launch-set case study, written per CLAUDE.md §3 template. Diagram is a placeholder -- no visual design yet (content-first step, §5.2 step 3). Repo link included -- the gina-author-site repo is public, confirmed 2026-10-21. -->

## At a glance

- **Problem:** An independent children's author needed a home for her book series, free printable activities, and seasonal updates — with no technical background and a long, loosely organized planning document to work from.
- **What I built:** A hand-built static site: book pages, an embedded trailer, printable PDFs with in-page previews before download, a dated privacy page, and a seasonal decoration layer that's accessibility-safe and fully removable.
- **Evidence:** real security headers (a working CSP, HSTS, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`); reduced-motion support covering every animation on the site, including the seasonal decorations; a working decorations toggle; in-page preview plus download for both current printables; a privacy page that names its own analytics provider.
- **Status:** Client work, live at littlesaporitopress.com, featured with the author's written permission.

## The problem

Gina needed a home for *The Selena Stories*, her children's book series — book pages, free printable activities parents could hand their kids, and the ability to dress the site up seasonally without it ever looking unfinished the rest of the year. She had a long, loosely organized planning document and no technical background to turn it into a site herself. My job was most of the real work in a project like this: turning that brief into something buildable, catching the places where it disagreed with itself, and building it in a way she could trust wouldn't break.

## What I built

<figure>
<svg viewBox="0 0 506 176" role="img" aria-labelledby="dtitle5 ddesc5" xmlns="http://www.w3.org/2000/svg">
  <title id="dtitle5">Brief to spec to site, with a separate seasonal layer</title>
  <desc id="ddesc5">A planning brief becomes a spec, which becomes the static site. A seasonal decoration layer connects to it but stays separate and toggleable, never part of the permanent design.</desc>
  <defs>
    <marker id="mb5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--brand)"/>
    </marker>
  </defs>
  <rect x="10" y="20" width="130" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="75" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Planning brief</text>
  <rect x="168" y="20" width="100" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="218" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Spec</text>
  <rect x="296" y="20" width="109" height="46" rx="8" fill="var(--surface)" stroke="var(--brand)" stroke-width="1.5"/>
  <text x="350" y="43" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Static site</text>
  <line x1="140" y1="43" x2="168" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb5)"/>
  <line x1="268" y1="43" x2="296" y2="43" stroke="var(--brand)" stroke-width="1.5" marker-end="url(#mb5)"/>
  <rect x="276" y="120" width="220" height="46" rx="8" fill="var(--surface)" stroke="var(--text-muted)" stroke-width="1.5"/>
  <text x="386" y="143" text-anchor="middle" dominant-baseline="middle" font-family="var(--font-sans)" font-size="13.5" fill="var(--text)">Seasonal layer (toggleable)</text>
  <line x1="350.5" y1="66" x2="386" y2="120" stroke="var(--text-muted)" stroke-width="1.5" stroke-dasharray="4 4"/>
</svg>
<figcaption>A planning brief becomes a spec, which becomes the static site. A seasonal decoration layer connects to it but stays separate and toggleable, never part of the permanent design.</figcaption>
</figure>

The live site has a page for the first book (*A Puppy for Selena*), a teaser card for the second (*Selena and the Storm*, "currently in development," with a "be the first to know" contact link rather than a fake release date), an embedded trailer with a plain download link for browsers that can't play it inline, two printables (coloring pages, bookmarks) with a click-to-preview step before download, and a dated privacy page. A seasonal decoration layer lives in its own folder with its own CSS/JS, separate from the permanent site design. It launched with a Halloween theme and has since carried fall and winter.

### Three seasons on the same layer

Since launch the seasonal layer has run three themes back to back: Halloween (October 6 to November 5), fall (November 6 to December 10) and winter (December 11 to February 20). None of them changed a permanent page. That's the test the separate-folder decision was made for.

- **Halloween into fall.** Rather than retire the Halloween puzzles, the maze, connect-the-dots and matching printables each grew from 3 to 6, because Gina wanted them to keep running through fall. The decor changed around them: falling leaves, a leaf pile that bursts apart when clicked, a vine-and-acorn border, a pumpkin cluster, a pacing scarecrow, and a squirrel that peeks over the cards.
- **Winter.** All four printables were replaced: 8 coloring pages, 6 mazes, 6 connect-the-dots puzzles, and 3 matching sheets with no picture repeated across them, plus a combined activity pack. The decor is a light string with a chasing glow, falling snow, icicle lights, a snow-covered version of the homepage tree, and an animated scene of Selena building a snowman while her puppy Buttons watches.
- **The Snow Playground,** opening December 22: a build-a-snowman pop-up where kids stack the snowballs themselves and dress the snowman from tabs of hats, scarves, faces and stickers, then save their picture. Pieces can be moved with the arrow keys as well as dragged, and the picture is made in the browser, so nothing is uploaded.

The domain itself was already registered through Squarespace before this project started; rather than migrate registrars, I pointed its DNS at Cloudflare so the site could be hosted and served there instead — the kind of unglamorous setup work that's still part of delivering a real site to a real client.

## Decisions and trade-offs

- **Chose a hand-built static site over a website builder or CMS**, because it gave direct control over real security headers (`_headers`, which a page builder generally won't let you touch) and avoids platform risk and recurring fees.
- **Chose to keep the seasonal layer in its own folder rather than build it into the main design**, so the permanent site never depends on whatever's seasonally live. The project's own planning notes describe new seasonal work as "additive, not a redesign" — a constraint the file structure enforces, not just a stated intention.
- **Chose Cloudflare Web Analytics over something like Google Analytics** for the site's one piece of visit measurement, since it's cookieless and collects no personal information — consistent with the privacy page's promise of no tracking cookies. (Google Fonts is also loaded for typography — both are disclosed plainly on the privacy page rather than left for a visitor to discover themselves.)
- **Chose date-gated seasons over switching themes by hand.** Each season's start and end dates sit in one config file and the visitor's browser turns it on and off, so a new season can be merged weeks early and stay dormant, and nothing has to be touched on the day it starts. A `?season=` preview link shows a season before it opens, and it only accepts the names of real seasons, so an unexpected value in the address can't break the page.
- **Chose to hold every new animation to the rules the first one set.** The winter light chase switches off for reduced motion; phones and reduced-motion visitors see the snowman scene finished and standing still; the decorations toggle covers every season. On phones the toggle becomes a 44px corner button, so it never sits over the "See the new book" button.
- **Chose to rebuild every seasonal asset from Gina's original art by script,** rather than hand-edit exported files. Her source images stay out of the repo, and the mazes use fixed seeds, so regenerating a page keeps its layout the same.
- **Chose to load the Snow Playground only when someone opens it.** It's the heaviest piece on the site, so visitors who never click it don't download it.
- **Chose an in-page preview before download for the printables**, so a parent can see what they're getting before committing to a PDF.
- **Chose six genuinely distinct hand-drawn icon shapes for the matching-game printable, instead of one shape recolored** — plus a derangement algorithm (a shuffle that guarantees nothing lands back in its own starting position) — so a child matches by shape, not by process of elimination. That lesson is now written into the planning notes for every future seasonal activity, not just applied once.

## What's verified, and what isn't

- **Verified (confirmed 2026-10-21):** the CSP and security headers in `_headers`; reduced-motion handling applies sitewide, confirmed to cover the seasonal twinkle animation specifically, not just the main site; the decorations toggle persists via `localStorage` with a graceful fallback if that's unavailable; both printables have a working in-page preview and a working download link; the privacy page is dated and names Cloudflare Web Analytics and the site's external links by name rather than vaguely.
- **Self-reported, not independently verifiable:** the original planning brief itself isn't part of the public repo, so the specific back-and-forth of turning it into a spec isn't something I can re-check against a saved document — it's accurately represented here from direct experience doing the work, not reconstructed from a file.
- **Not yet done:** a header scan against the live site (Mozilla HTTP Observatory or similar) hasn't been run and screenshotted for this case study yet.

## What I'd do next

- Run an actual header scan against the live site and put the result here, rather than just showing the `_headers` file's contents.
- When the next season after winter ships, add it here; each season is another data point on whether the separate, switch-off-able layer keeps holding up.

## Links

- Live site: [littlesaporitopress.com](https://www.littlesaporitopress.com)
- Repo: [github.com/MgnCoding2020/gina-author-site](https://github.com/MgnCoding2020/gina-author-site)

<!-- parable:beautified -->
<div align="center">

<h1>Driftline</h1>

<p><strong>Ocean-conservation nonprofit — wave-fields + scroll-depth descent.</strong></p>

<p>
  <a href="https://bswxyz.github.io/driftline-ocean/"><img alt="Live demo" src="https://img.shields.io/badge/demo-live-8b5cf6?style=flat-square&labelColor=1a1a1a"></a>
  <img alt="Family" src="https://img.shields.io/badge/family-Parable-ec4899?style=flat-square&labelColor=1a1a1a">
  <img alt="Stack" src="https://img.shields.io/badge/stack-HTML%2FJS-f5a623?style=flat-square&labelColor=1a1a1a">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-22c55e?style=flat-square&labelColor=1a1a1a"></a>
</p>

<p>
  <a href="https://bswxyz.github.io/driftline-ocean/"><b>Live demo</b></a>
  &nbsp;·&nbsp;
  <a href="https://bswxyz.github.io/driftline-ocean/guide/">Build notes</a>
  &nbsp;·&nbsp;
  <a href="https://parable-three.vercel.app/templates">More templates</a>
</p>

<a href="https://bswxyz.github.io/driftline-ocean/">
  <img src=".github/preview.jpg" alt="Driftline — live preview" width="100%">
</a>

</div>

**Use this template** — copy the source into a new project:

```bash
npx degit bswxyz/driftline-ocean my-app
```



An ocean-conservation nonprofit concept — coastal cleanups, marine-protected-area advocacy and a
citizen debris-logging program — told through drawn water and hard numbers. Part of the
[Parable 25 design showcase](https://parable-three.vercel.app).

---

## The concept

Driftline is a data-driven conservation nonprofit whose pitch is receipts, not guilt: every cleanup
kilogram is weighed, sorted and logged into an open dataset that its policy team argues from in
marine-protected-area hearings. The site sells that in structure — scrolling is a literal descent
from the sunlit surface (0 m) to the midnight zone (1000 m), sections are labelled by depth, and a
mono HUD reads out the metres. The imagery is entirely procedural: layered animated wave-forms are
the visuals, and the data — a rising "counter-tide" chart, animated counters, live donation
equivalences — is the story. Voice: elegant, urgent-hopeful ("The tide remembers everything we
give it.").

## Design system

- **Palette (deep water):**
  `--bg:#0a2a43` surface blue deepening to `#020a16` midnight · `--panel:#0e3450` ·
  `--ink:#eaf4f7` · `--dim:#9dbccb` · `--faint:#5c7d8e` · `--teal:#2bb4a6` working accent ·
  `--foam:#bfe9df` wave crests & highlights · `--coral:#ff7a59` urgency, rationed to ~3 uses ·
  `--line:rgba(234,244,247,.10)`.
- **Type:** `Spectral` (light serif display — the tide's voice) · `Inter` (body/UI) ·
  `IBM Plex Mono` (every number, depth label, kicker — instrument readouts).
- **Signature motion:** the "swell" ease `cubic-bezier(.34,1.16,.24,1)` (buoyant rise with a soft
  crest) for interactive elements, and a long "drift" settle `cubic-bezier(.24,.82,.16,1)` for
  reveals; a clipped-line hero intro; canvas wave-fields flowing across every section boundary.
- **Why it fits:** conservation lives or dies on trust, so the identity is calm, deep and
  numerate — a serif that testifies, a mono that measures, one coral flare where the alarm
  actually is.

## Stack

- **Plain HTML / CSS / vanilla JS.** No framework, no build step, no image assets at all.
- **[GSAP 3.12](https://gsap.com/) + ScrollTrigger** (CDN, deferred) — used narrowly for two
  scrubbed effects: the depth-veil that darkens with descent and the hero waves' parallax.
  Everything else is IntersectionObserver + `requestAnimationFrame`.
- **Canvas 2D** for the six wave-fields (hero + four dividers) and the tide chart.
- Chosen because the two signature effects — summed-sine wave bands and a document-length descent
  gradient — are nearly free in the browser. The descent color shift is *pure CSS* (one body
  gradient), so it works with JavaScript disabled.

## Running it locally

No install. Any static server works because all paths are relative:

```bash
git clone https://github.com/bswxyz/driftline-ocean
cd driftline-ocean
python3 -m http.server 8000      # or: npx serve .
# open http://localhost:8000
```

There is nothing to build. Edit `index.html` / `styles.css` / `main.js` and refresh.

## Structure

```
index.html          the page (semantic sections labelled by depth; .js gate)
styles.css          all styling — design tokens live in :root at the very top
main.js             wave-field system, depth HUD/veil, tide chart, counters,
                    event join-state, donation equivalence logic
guide/index.html    the "how it was built" write-up (self-contained, styled to match)
.nojekyll           tells GitHub Pages to serve files as-is
```

Design tokens: `styles.css` `:root`. The wave layer recipes live in `main.js` under
`HERO_LAYERS` / `DIV_LAYERS`; donation copy lives in the `PRESET` map.

## Demo vs. real — what a production version would need

This is an intentionally-scoped demo. What's **mocked/static** today:

- **The organisation and all figures are fictional.** Tonnage, volunteer counts, MPA wins, the
  tide chart and the where-a-dollar-goes split are illustrative, written to be plausible. A real
  org needs a real impact-data pipeline (field scales → database → audited annual report) feeding
  these numbers.
- **No payment processing.** The donate form is a real, accessible form, but submitting shows a
  demo notice. Production needs a payment processor (Stripe, PayPal Giving Fund), recurring-gift
  management, receipts and donor records (CRM — e.g. Salesforce NPSP, EveryAction).
- **No event backend.** "Join a cleanup" holds a spot in-page only. Production needs event
  management with capacity, registration, reminders and waivers.
- **No citizen-logging app.** The debris-logging program described would be its own mobile app +
  open-data API.
- **No CMS.** Events, stats and copy are hardcoded; a real nonprofit team needs a CMS
  (Sanity/Contentful/Decap) to update them.

What's **real** and reusable as-is: the wave-field renderer, the scroll-descent system (CSS
gradient + HUD + veil), the canvas tide chart, the fully accessible donation control pattern
(radio groups + `aria-live` equivalence), and the entire responsive / reduced-motion / keyboard
layer.

## License

[MIT](LICENSE). Design & build by **Parable**. No photographic assets — all
visuals are procedural (SVG + Canvas 2D).

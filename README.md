# From Asking to Orchestrating

A conference talk on the eight levels of leveraging AI, by **Fredrik Rönnlund** (`fredu@fredu.com`).

20 slides, ~25–35 minutes spoken. For people who already know what ChatGPT is and want the rest of the map.

## What this is

A single self-contained HTML presentation: [`from-asking-to-orchestrating.html`](from-asking-to-orchestrating.html). No build, no `npm install`, no dependencies. Open it in any modern browser.

A Finnish-language mirror is also available: [`from-asking-to-orchestrating-fi.html`](from-asking-to-orchestrating-fi.html) — kept in sync with the English version.

## How to view

```bash
open from-asking-to-orchestrating.html
```

Or just double-click the file.

## How to navigate

| Action | Key / gesture |
| --- | --- |
| Next / previous slide | `↑` `↓` `←` `→`, `Space`, `PgUp` / `PgDn` |
| First / last slide | `Home` / `End` |
| Jump to slide | Click the dots on the right edge |
| Mobile | Swipe up/down, tap dots |

The progress bar at the top of the viewport shows where you are.

## Customising the look

Everything lives in `from-asking-to-orchestrating.html` (one file, ~2000 lines, all CSS + JS inline).

- **Colours** — the `:root { ... }` block near the top of `<style>`. Pastel palette: `--pill-pink`, `--pill-mint`, `--pill-sage`, `--pill-lavender`, `--pill-violet`, `--pill-cream`. Change these once and the whole deck reskins.
- **Fonts** — the `<link>` tag in `<head>` (Plus Jakarta Sans + JetBrains Mono via Google Fonts). Swap for any Fontshare or Google Fonts pair.
- **Animations** — `.reveal` / `.reveal-scale` / `.reveal-left` classes on elements; staggered children via `.stagger`. Triggered on scroll by an Intersection Observer.
- **Slide content** — plain HTML inside each `<section class="slide">`. Each slide is independently editable.

## Slide order

1. Title — *From asking to orchestrating*
2. Our starting point — the hook
3. Roadmap — three acts
4. AI ≠ LLMs — the constellation (text, image, video, audio, code, 3D)
5. Neural network = a really fancy line of best fit (CSS scatter plot)
6. …at scale — 12,288 dimensions, billions of examples, + Humans (RLHF)
7. Today's LLM landscape — closed (API-only) vs open weights (self-hostable)
8. The 8 levels — overview grid
9. **L1 · Ask** — Q&A with a chatbot
10. **L2 · Create** — generate text, images, audio
11. **L3 · Vibecode** — AI builds whole systems
12. **L4 · Co-develop** — AI as a coding partner
13. **L5 · Embed** — AI inside your product
14. **L6 · Expose** — apps for non-humans (MCP)
15. **L7 · Delegate** — autonomous agents
16. **L8 · Orchestrate** — agent platforms (OpenClaw)
17. What AI is bad at — math, hallucination, irreversible calls; *use deterministic tools for deterministic things*
18. Open questions & dilemmas — data, lock-in, speed, custom vs frontier
19. Where are you on the map? — call to action
20. Pick the next level — concrete tips table for L1→L2 through L7→L8 + "where to learn" links
21. The Average Prediction Machine fallacy — closing reflection
22. Thank you — contact (LinkedIn, email)

## Sharing

### Deploy to a public URL (Vercel)

```bash
npx vercel deploy from-asking-to-orchestrating.html
```

Free, works on phones, the URL stays live until you delete the project at <https://vercel.com/dashboard>.

### Export to PDF (static, no animations)

```bash
bash ~/.claude/plugins/cache/frontend-slides/frontend-slides/1.0.0/skills/frontend-slides/scripts/export-pdf.sh \
  from-asking-to-orchestrating.html
```

Renders each slide at 1920×1080 and combines them into a single PDF next to the HTML file. Add `--compact` for a smaller file at 1280×720.

## Notes

- The OpenClaw slide (L8) describes the *category* — persistent memory, skills system, pluggable LLM backend, messaging-app native — without citing specific incidents I couldn't independently verify.
- The talk uses "Spring 2026" as its dating — adjust the title-slide footer and roadmap if you present it later.

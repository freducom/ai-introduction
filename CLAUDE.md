# CLAUDE.md — Project memory for this repo

This file is loaded into Claude Code's context whenever you work in this repo. Read it before making changes.

## What this project is

A **conference talk** by Fredrik Rönnlund titled *"From Asking to Orchestrating — An Introduction to AI"*. 22 slides covering the eight levels of leveraging AI: Ask → Create → Vibecode → Co-develop → Embed → Expose → Delegate → Orchestrate.

Audience: people who already know what ChatGPT is and have done some Q&A with it, but don't know the rest of the landscape.

## Files

| File | Role |
| --- | --- |
| `from-asking-to-orchestrating.html` | **English deck — primary source of truth.** Single self-contained HTML, all CSS/JS inline. |
| `from-asking-to-orchestrating-fi.html` | **Finnish deck — mirror.** Must be kept in sync with the English version. |
| `from-asking-to-orchestrating.pdf` | English PDF export (regenerated automatically — see auto-regen rule below) |
| `from-asking-to-orchestrating-fi.pdf` | Finnish PDF export (regenerated automatically — see auto-regen rule below) |
| `README.md` | Public project docs |
| `CLAUDE.md` | (This file) project memory for Claude |
| `.gitignore` | macOS/IDE/build artefacts ignore list |

## ⚠️ Sync rule — READ THIS FIRST when editing any slide

**English (`from-asking-to-orchestrating.html`) is the primary deck. Finnish (`from-asking-to-orchestrating-fi.html`) must mirror it.**

When the user asks you to **add, edit, or remove a slide** (or any visible content within a slide) — text, bullets, table rows, tool badges, kicker, title, subtitle, footer, etc. — you must apply the change to **both files**:

1. **First**, edit the English file with the user's change.
2. **Then**, apply the equivalent change to the Finnish file, translating any new text into natural Finnish.

Use the same CSS classes, same HTML structure, same slide numbering, same accent colours. Only the user-visible *strings* differ.

If a change is **structural / CSS / JS** (not text content): mirror it verbatim to both files. Do not translate code.

If a change is **text content**: translate it for the Finnish file. See "Translation conventions" below.

If a single edit unintentionally drifts the two files apart, fix it before considering the task done.

### ⚠️ PDF auto-regeneration rule

**Whenever any version of the presentation changes (any language), regenerate ALL the corresponding PDFs as part of the same task** — before reporting the work as done. This applies to:

- Any text edit, addition, or removal in any slide
- Any structural / CSS / JS change
- Any new slide inserted or existing slide deleted
- Any time slide numbering shifts

The PDFs (`from-asking-to-orchestrating.pdf` and `from-asking-to-orchestrating-fi.pdf`) are user-facing artefacts shared via email/Slack/print. A stale PDF is a broken deck for anyone consuming the PDF instead of opening the HTML.

The user does not need to remind you to do this. Always do it, every time.

See "Regenerate the PDFs" below for the commands. Run them in parallel via `run_in_background: true` so you don't block on either render.

### Translation conventions (English → Finnish)

- **Tool / brand names** stay in English: ChatGPT, Claude, Gemini, Cursor, MCP, OpenClaw, NotebookLM, etc.
- **Generic AI terms** are localised: *neural network* → *neuroverkko*, *large language model* → *suuri kielimalli (LLM)*, *prompt* → *kehote*, *agent* → *agentti*.
- **Level names** are translated:
  - 01 Ask → **Kysy**
  - 02 Create → **Luo**
  - 03 Vibecode → **Viibikoodaa** (a coined Finnish equivalent — keep)
  - 04 Co-develop → **Kehitä yhdessä**
  - 05 Embed → **Upota**
  - 06 Expose → **Avaa rajapinta**
  - 07 Delegate → **Delegoi**
  - 08 Orchestrate → **Orkestroi**
- **Numbers**: Finnish uses space as thousands separator and comma as decimal: `12,288` → `12 288`; `15.7%` → `15,7 %`.
- **Quotes**: Finnish typographic quotes are `"..."` (low-9 + high-6) but ASCII `"..."` is acceptable for code-friendliness — just stay consistent within the file.
- **Tone**: keep it friendly, conversational, and precise — match the English voice.
- The Finnish title is **"Kysymisestä orkestrointiin — Johdanto tekoälyyn"**. The card kicker is **"Johdanto tekoälyyn · 8 tasoa"**.

## Visual style — Pastel Geometry

Both decks use the same Pastel Geometry preset (from the `frontend-slides` skill).

- **Palette** lives in `:root` near the top of `<style>`. Pastels: pink, mint, sage, lavender, violet, cream. Background `#c8d9e6`. Card `#faf9f7`.
- **Fonts**: Plus Jakarta Sans (display + body), JetBrains Mono (mono accents).
- **Card sizing**: `max-width: clamp(720px, 95vw, 1720px)` and `height: clamp(420px, 92vh, 980px)` — the white card claims ~89% of a 1920×1080 viewport. Don't shrink this; the user explicitly tuned it.
- **Animations**: `.reveal` / `.reveal-scale` / `.reveal-left` driven by an Intersection Observer adding `.visible` to each `.slide`. Stagger via `.stagger`.
- **Viewport fitting**: every slide must fit within 100vh — no scrolling within a slide. All sizing uses `clamp()`. Density limits per slide are enforced by the `frontend-slides` skill ([reference](~/.claude/plugins/cache/frontend-slides/frontend-slides/1.0.0/skills/frontend-slides/SKILL.md)).
- **No emojis** in slide content unless the user explicitly asks.

## Slide order (both decks)

1. Title — *From asking to orchestrating* / *Kysymisestä orkestrointiin*
2. Our starting point — the hook
3. Roadmap — three acts
4. AI ≠ LLMs — constellation diagram
5. Neural network = line of best fit (CSS scatter plot)
6. ...at scale — 12 288 dimensions, 15T tokens, +Humans (RLHF)
7. Today's LLM landscape — closed (API-only) vs open weights (self-hostable)
8. The 8 levels — overview grid
9. **L1 · Ask / Kysy** — Q&A with a chatbot
10. **L2 · Create / Luo** — generate text, images, audio
11. **L3 · Vibecode / Viibikoodaa** — AI builds whole systems
12. **L4 · Co-develop / Kehitä yhdessä** — AI as a coding partner
13. **L5 · Embed / Upota** — AI inside your product
14. **L6 · Expose / Avaa rajapinta** — apps for non-humans (MCP)
15. **L7 · Delegate / Delegoi** — autonomous agents (incl. Claude Cowork)
16. **L8 · Orchestrate / Orkestroi** — agent platforms (OpenClaw)
17. What AI is bad at — math, hallucination, irreversibility (deterministic-tools rule)
18. Open questions & dilemmas — data/IP/GDPR, lock-in, speed, custom vs frontier
19. Where are you on the map? — diagnosis
20. Pick the next level — concrete tips table + "Where to learn" links
21. The Average Prediction Machine fallacy — closing reflection
22. Thank you — LinkedIn + email + name

When inserting a new slide, **renumber every downstream slide's**:
- `<div class="card-corner">` (e.g. `17 · what's bad`)
- HTML section comment header (e.g. `SLIDE 17 — WHAT AI IS BAD AT`)
- The README slide list

## OpenClaw note

The OpenClaw slide (L8) and any references to it should stay at the **conceptual** level — what the category adds (persistent memory, skills system, pluggable LLM backend, messaging-app native interface). Do not cite specific incidents from external blurbs unless they can be independently verified.

## Common commands

### View

```bash
open from-asking-to-orchestrating.html       # English
open from-asking-to-orchestrating-fi.html    # Finnish
```

### Regenerate the PDFs (⚠️ MANDATORY after every slide change)

```bash
bash ~/.claude/plugins/cache/frontend-slides/frontend-slides/1.0.0/skills/frontend-slides/scripts/export-pdf.sh \
  from-asking-to-orchestrating.html \
  from-asking-to-orchestrating.pdf

bash ~/.claude/plugins/cache/frontend-slides/frontend-slides/1.0.0/skills/frontend-slides/scripts/export-pdf.sh \
  from-asking-to-orchestrating-fi.html \
  from-asking-to-orchestrating-fi.pdf
```

Add `--compact` for a smaller PDF (1280×720 instead of 1920×1080).

### Deploy to a public URL

```bash
npx vercel deploy from-asking-to-orchestrating.html
```

### Git / GitHub

The repo is published at <https://github.com/freducom/ai-introduction>. The user is `freducom` on GitHub. Default branch is `main`.

When committing, include the Co-Authored-By trailer per the harness commit protocol.

## User identity (Fredrik)

- **Name**: Fredrik Rönnlund
- **GitHub**: `freducom`
- **LinkedIn**: <https://www.linkedin.com/in/fredu/>
- **Public email** (use in slide footers, README bylines, etc.): `fredu@fredu.com` — written with the literal `@` sign. (He once asked for AT-obfuscation but reversed that decision; default to `@` until told otherwise.)

## Conventions Claude has learned about this project

- **No emojis** in slide content unless explicitly requested.
- **Don't add new content unprompted** — the user drives the deck. Only translate or restructure existing content.
- **Card-corner labels and HTML section comments** are part of the deck's bookkeeping — keep them in sync with slide numbers.
- **The Finnish deck is a mirror** — it should never have content the English deck doesn't have, and vice versa.
- **Sources matter**: when adding facts/links/resources via web search, include sources in the chat reply (per the WebSearch tool's contract).

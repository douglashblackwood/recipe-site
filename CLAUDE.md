# recipe-site

History before 10/12/2026: notes/history/CLAUDE-history-2026-12-10.md (read only when needed).

Static household cookbook site, published via GitHub Pages from `docs/` on `main`.

**Live URL**: https://douglashblackwood.github.io/recipe-site/

## ⚠️ PUBLIC REPO — the one exception

This is Douglas's only **public** GitHub repo (free GitHub Pages requires it). Hard rules:

- **Never commit personal data**: no family first names, no calendars, no meal plans, no cooking history, no health/finance anything. Recipes and the BIR reference only.
- Name-bearing source attributes are published generically ("Easy cook?"); dietary rules are phrased as "the house no-heavy-dairy rule" etc.

## Architecture

- **Source of truth stays in `~/Projects/meal-planner/`** (recipe `.md` files + `recipes-index.json`) and `~/Projects/bir-curry-reference/index.html`. This repo holds only the generated/published site.
- Pages are **hand-crafted by Claude** (Douglas's choice, 11/06/2026): no build script. Units were cleaned up from the meal-planner files (e.g. "Chicken Breast: 1000" → "1 kg chicken breast") with per-recipe judgment.
- `docs/style.css` is the shared design system (cookwell.com-inspired: Fraunces + Inter, warm cream, category colours). `docs/index.html` has the search/filter JS; each recipe page has a small inline script for tickable ingredients and tap-to-complete steps (persisted in localStorage).
- **Design (03/07/2026):** no Jekyll: `docs/.nojekyll` makes Pages serve files raw (a Jekyll build jammed 03/07; don't remove it). New recipe and component pages must include the cookbtn button + its script block (copy from any existing page) before `</body>` (no feedback include: the form was removed 02/09/2026). The BIR reference is a normal card in Curries, deliberately demoted 03/07 (not a hero banner; don't re-elevate it). Light and dark palettes follow `prefers-color-scheme`. Visual detail is in `docs/style.css` and the history file.
- **Feedback loop REMOVED 02/09/2026**: cook reports come from the Nutrition Bot (or Claude on the Mac) into the household platform; no recipe page carries a form.
- `docs/bir-curry-system.html` is a copy of `bir-curry-reference/index.html` with a back link injected after `<div class="wrap">`.

## Current state

- **Components rule (Douglas's):** a component gets its own page in `docs/components/` only if MULTIPLE recipes depend on it. Current three: BIR Mix Powder, Chicken Tikka, Homemade Chilli Powder. Single-recipe sub-parts stay inline; the BIR base stays in the BIR reference only.
- **Trials' meal-planner paperwork** (`.md` files, recipes-index, recipe-discovery registration) is deliberately deferred until first cook; see memory `recipe_critique_pending.md`.
- Macaroni Cheese stays listed with a "retired" pill (dairy rule).

## Imagery

- `docs/assets/*.webp` are bespoke gouache-style food illustrations (transparent, work on light + dark), generated 03/07/2026 via the Codex CLI image pipeline (memory `codex_game_art_pipeline`): generate on solid `#00ff00` with `codex exec` (FOREGROUND, background runs silently fail), strip with `remove_chroma_key.py --auto-key border --soft-matte --despill`, export WebP q82 at 720w (hero 1200w).
- **House style prompt (reuse verbatim for new images):** "Flat editorial gouache food illustration, warm palette of terracotta, burnt orange, ochre, deep teal, rose and sage green, confident visible brush strokes, clean crisp edges suitable for chroma-key cutout, no outlines, no text, no watermark, subject centred with generous margin, on a completely solid flat pure green #00ff00 background. Landscape 3:2."
- Content rules for artwork: illustrations must match the actual recipe (the pho is chicken pho, not beef); beef itself is fine (cooked in this house, e.g. bolognese). Illustrations get descriptive alt text.

## Weekly pool page (pool model since 11/07/2026)

- `docs/this-week.html` renders the week's POOL of dinners (no dates: the household cooks any pool meal any night). **No plan data lives in this repo**: the page fetches the pool from the household platform's public feed `https://tsyqmdozrlqotcjkinxk.supabase.co/functions/v1/recipe-feedback?this_week=1` (published pool plus the ids cooked so far this week, one call; since 02/09/2026, replacing the gist). The Kitchen Bot publishes a pool by marking it published on the platform; nothing is pushed to GitHub.
- A pool meal only gets a click-through on this-week.html if a matching page exists in `docs/recipes/` (the platform's `recipes` table holds each recipe's page link, loaded from `recipes-index.json` by `household-platform/scripts/load_meals.py`) - create the site page BEFORE pooling a new recipe, or it renders as plain text (bit us 28/07/2026 with the Tommy Cole trials).
- The index masthead strip now shows "This week · N dinners in the pool" (was "Tonight: <meal>", retired with dates).

## Updating

- **Recipe changed/added in meal-planner** → ask Claude to add/update the matching page in `docs/recipes/` (follow an existing page as the template), add a card to `docs/index.html`, commit, push. Live in ~1 min.
- **BIR reference changed** → re-copy with the back link:
  `python3 -c "from pathlib import Path; src=Path.home()/'Projects/bir-curry-reference/index.html'; out=Path('docs/bir-curry-system.html'); h=src.read_text(); out.write_text(h.replace('<div class=\"wrap\">','<div class=\"wrap\">\n<p style=\"margin:0 0 14px\"><a href=\"index.html\" style=\"color:#b5471f;font-weight:600;text-decoration:none;font-size:.9rem\">&larr; All recipes</a></p>',1))"`

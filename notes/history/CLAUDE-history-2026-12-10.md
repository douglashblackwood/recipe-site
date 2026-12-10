# recipe-site CLAUDE.md history, moved out 10/12/2026

Blocks removed from CLAUDE.md on 10/12/2026, verbatim, in their original order. (This repo is PUBLIC; nothing personal is held here, same as before.)

---

<!-- old CLAUDE.md lines 19-20 -->
- **Design refresh (03/07/2026):** light + dark palettes via `prefers-color-scheme` (auto, no toggle); illustrated editorial index: poster-scale masthead ("Blackwood *Kitchen*", hero still-life), sections (Curries, Everyday Mains, Pasta, Fish & Seafood, Korean & Vietnamese, Project Cooks, Components) each headed by a colour-washed band with its own gouache illustration, filter JS hides empty sections; a "Tonight" strip appears in the masthead when the plan feed has today's dinner; the BIR reference is a normal card in Curries (deliberately demoted 03/07, not a hero banner — don't re-elevate it); cards get a category-colour wash + hover lift; recipe meta pills are a hairline strip (CSS-only, same HTML); every recipe/component page has a fixed "Cook mode" button (bigger type + screen wake-lock; wake-lock needs HTTPS so it works live but not on file://); print stylesheet included. `docs/.nojekyll` makes Pages serve files raw (a Jekyll build jammed 03/07; don't remove it). New recipe pages must include the cookbtn button + its script block (copy from any existing page) (no feedback include: the form was removed 02/09/2026) before `</body>`.
- **Feedback loop REMOVED 02/09/2026** (Douglas: the website form never worked the way we wanted). Cook reports now come from the Nutrition Bot (or Claude on the Mac) into the household platform; `docs/feedback.js` is deleted and no recipe page carries a form.

<!-- old CLAUDE.md lines 23-27 -->
## Current state (28/07/2026)

- **33 recipes + 3 components + the BIR reference.** Frittata (feta rejected) and Parmesan Crumbed Fish removed; 6 Korean/Vietnamese trial recipes added (green "trial" pills), Jalfrezi + Saag Balti converged onto the BIR system, pizza upgraded (cold ferment, pizza oven). Four Tommy Cole trials added 28/07/2026 (Tahini Miso Chicken, Chicken Katsu in Curries, Miso Glazed Salmon with Kimchi Fried Rice, Bibimbap) — pages were needed so the This Week pool could link them; family names in the source .md notes rephrased generically.
- **Best-version pass (23/06/2026):** a free-improvements red-team and a best-version audit (named/primary sources) were applied across the book. 20 recipes upgraded (e.g. pressure-cooker bolognese, pizza dough fix, dry-brine + spatchcock roast chicken, sumac burger sauce, panko meatballs, vodka + rice-flour fish batter, Korean/Vietnamese trial refinements, seed-oil swaps); the previously-blank Fajitas page was researched and written. Reports + rationale in `meal-planner/notes/recipe-redteam-2026-06-23.html` and `recipe-best-version-audit-2026-06-23.html`. Owner overrides kept: Thai chicken keeps its veg, Norma keeps parmesan, shawarma keeps breast. Method: red-team (executed well?) then best-version audit (right recipe?), now the default for cookbook work.
- **Spaghetti Bolognese v2 (08/09/2026):** rewritten to fit an hour in the Ninja (bacon rendered first, crust on the mince, purée cooked out, chicken stock powder + Marmite in place of beef stock, frozen garlic, 20 min pressure, pasta finished in the sauce). Site page and meal-planner source updated together; not yet cooked, so no cook report logged.

<!-- old CLAUDE.md lines 42-42 -->
- Publishing a week: `python3 ~/.claude/scripts/publish_meal_plan.py [--week YYYY-MM-DD]` reads the week's `pool` from meal-planner's `meal-plan.json` and updates the gist. Apple Reminders sync was REMOVED the same day; this page is the household's only meal interface.

<!-- old CLAUDE.md lines 50-53 -->
## Data notes

- The source-file defects found at launch (Norma's missing tomatoes, Pregnant Jools and Shawarma truncations) were fixed at source in meal-planner on 11/06/2026; site and sources now agree.
- Macaroni Cheese stays listed with a "retired" pill (dairy rule).

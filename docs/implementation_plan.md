# MealRAM v1 — Implementation Plan

## Goal Description

Build **MealRAM**, a responsive, local-first web application backed by **SQLite** that unifies personal nutrition tracking, recipe management, deterministic meal/grocery planning, and decision history—all running offline on your Mac with zero cloud setup or API keys.

MealRAM is organized around **3 top-level workspaces** plus a **global live Pantry drawer**:

1. **Planner (Smart Planning Studio — `Find Meals` & `Active Plan`)**
   - **`Find Meals` (Clean Live Suggestions):** A single compact **Plan Preferences** bar (no weight sliders or ingredient-scope filter) above **one** full-width ranked **`Suggested Recipes`** list. Each suggested meal renders as a **2-column row**:
     - **Left column (Meal & Parameters):** Recipe title, overall score, meal slot, prep time, dish format, shelf-life/preservability badge, multi-dish components, nutrition stats (kcal, protein, fiber, anti-inflammatory %, peak GI, expiring items used), and the transparent 4-score strip (`Pantry`, `Nutrition`, `Preservability`, `Ease`). Clicking opens the full scaled Recipe Detail drawer.
     - **Right column (Groceries to Buy):** That meal's dedicated duration-scaled grocery list (`+ List` toggles per item) plus `+ Select Meal` — displaying an explicit empty state (`No groceries needed — All ingredients are in your pantry`) when nothing needs to be bought.
     - **Duration (`1 Meal` · `3 Days` · `5 Days`):** Same-meal batch prep selector. Selecting `3 Days` or `5 Days` automatically emphasizes **Preservability** & **Nutrition** behind the scenes, flags fridge-life compatibility (`Fits Xd` vs `Short for Xd`), and scales each meal's grocery quantities to `×N` servings.
     - **Meal Slot (`Any` · `Breakfast` · `Lunch` · `Dinner`)** and **Dish Format (`Either` · `All-in-One` · `Multi-Dish`)**.
     - **One-Click Selection:** Clicking **`+ Select Meal`** adds the dish (at the chosen duration) to **`Active Plan`** and automatically queues its missing scaled ingredients onto the consolidated active **Shopping List**; individual items inside any meal row can also be toggled via **`+ List`**.
   - **`Active Plan` (Current Choices & Execution → Archive When Done — Separate Quick-Add Bar & Clean Lists):**
     - **Separate Quick-Add Bar (top card):** Dedicated 2-column quick-add bar above the lists — **Quick Add Meal** (recipe selector + `1 Meal` / `3 Days` / `5 Days` + optional auto-include missing groceries) on the left and **Quick Add Shopping Item** (searchable database ingredient autocomplete or custom one-off item + quantity) on the right, cleanly separated from the lists below.
     - **Selected Meals:** Clean list of meals currently planned to cook/prep with live readiness (`Ready to Cook` vs `Need X`), click-to-open scaled cooking steps, and **`Done & Archive →`** (moves completed meals & batch-prep plans into **Archive → Meal History**). Meals can also be added directly from **Database → Recipes** and the **Recipe Detail Drawer**.
     - **Shopping List:** Clean interactive checklist (also fed by direct `+ Active Plan` toggles from **Database → Ingredients** and **Recipe Detail**) with **Check All** and **`Done Shopping → Archive`** (restocks **My Pantry** for database ingredients, logs the trip in **Archive → Grocery Log**, appends `Restocked` events to **Archive → Pantry Log**, and updates waiting meals to `Ready to Cook`).

2. **Database (Reference Library — `Ingredients` & `Recipes`)**
   - **Ingredients Nutrition Table:** Per-100g library across **6 categories** (`Protein`, `Produce`, `Grain`, `Dairy`, `Pantry`, **`Seasoning`**) tracking:
     - Calories, macros (`protein`, `carbs`, `fat`, `fiber`), and key micronutrients (`sodium`, `potassium`, `iron`, `calcium`, `vitamin C`, `vitamin D`)
     - **`Seasonality`** (`Year-round`, `Spring`, `Summer`, `Fall`, `Winter`)
     - **`Anti-Inflammatory`** (`Yes` / `Neutral`)
     - **`GI` (Glycemic Index)** (numeric value + color-coded `Low ≤55` / `Med 56–69` / `High ≥70` tier)
     - **`Gas / Bloating`** (`Low` / `Moderate` / `High` digestive gas-inducing risk)
     - Clickable category filter pills with live counts, attribute filters (`Season`, `Anti-Inflam`, `GI`, `Gas / Bloating`), sorting (including `GI Low → High`), quick **`+ Pantry`** & **`+ Active Plan`** (Shopping List) toggles on every row and in the Ingredient Editor, a top-bar **`Active Plan [count]`** shortcut, and **click-any-row slide-over editing** (no redundant `Edit` button).
   - **Recipes Catalog:** Linked directly to ingredients with dynamically computed nutrition, auto-rolled-up **`Gas / Bloating`** rating (derived from constituent ingredients with trigger list and optional manual override in Recipe Editor, plus a `Gas / Bloating` filter), transparent **4-factor score ratings** (`Pantry`, `Nutrition`, `Preservability`, `Ease` + overall score, sortable by any score — no sliders), `dish_format` (`all-in-one` vs `multi-dish`), `components` list, `keeps_days`, `reheat_quality`, prep/cook time, difficulty, batch-prep flag, dietary tags, short description, step-by-step instructions, a top-bar **`Active Plan [count]`** shortcut, and per-card duration selector (`1 Meal` / `3 Days` / `5 Days`) + **`+ Active Plan`** toggle. **Click any recipe card** to open the full **Recipe Detail Drawer** (with score breakdown, Gas/Bloating badge + trigger ingredients, live servings scaler, pantry & active-plan ingredient toggles, cooking steps, duration + `+ Active Plan`, `Log as Cooked`, and `Edit Recipe` button inside).

3. **My Pantry (Global Live Kitchen Inventory Drawer)**
   - Always accessible from the **Sidebar**, **Planner**, and **Database** (`My Pantry [count]`) without losing your place.
   - Shows **only items currently in stock** (expiring items sorted first) with `In Stock` / `Expiring Soon` counters, a compact **`+ Add to Pantry`** picker for adding unstocked ingredients, search & category/expiring filters, and one-click `Expiring` / `Discard` / `Used` actions (with **Undo**) synced everywhere in real time.

4. **Archive (Editable, Date-Stamped History of Past Decisions — NOT a live stock dashboard)**
   - **Undo Support:** Completing/archiving a meal or shopping run from **Active Plan** (or deleting an archive record) immediately offers a one-click **`Undo`** button that atomically reverses the action (restoring active meals/shopping items and reverting pantry/archive writes).
   - **Standardized Dates (`YYYY-MM-DD`, displayed as `MMM D, YYYY`):** Every archived meal plan, cooked meal, grocery trip, and pantry event carries an explicit editable date and sorts newest-first.
   - **Full Click-to-Edit & Manual Logging:** Click any entry in **Meal History** (Saved Batch-Prep Plans + Cooked Meals Log), **Grocery Log** (past shopping trips + items), or **Pantry Log** (past `Restocked` / `Used Up` / `Expired` events) to edit its date, details, recipe/items, or delete it (with Undo). Also supports `+ Add Plan`, `+ Log Meal`, `+ Add Trip`, and `+ Add Event`.

---

## User Review Required

> [!IMPORTANT]
> **Tech Stack & One-Time Prerequisite (`node`)**
> Your Mac currently has `python3` (3.9.6) and `sqlite3`, while Node.js is not installed yet. For a fast, unified, responsive full-stack web app, this plan proposes **Next.js (App Router, TypeScript) + Tailwind CSS + SQLite (`better-sqlite3`) + Vitest**.
> - Prerequisite: running `brew install node` once (using the Homebrew you already installed).
> - If you prefer a **Python (FastAPI + SQLite)** backend instead of Node/Next.js, let me know before proceeding and I will adapt the plan.

> [!IMPORTANT]
> **Canonical Grams for Exact Nutrition & Pantry Math**
> Every ingredient stores nutrition **per 100g** plus a default serving size and optional friendly unit conversions (e.g., `1 egg = 50g`, `1 cup cooked rice = 158g`, `1 tbsp olive oil = 14g`). Both recipes and pantry items store the user-entered `amount + unit` alongside normalized `amount_g`. This guarantees accurate nutrition aggregation and exact pantry-minus-recipe grocery quantities.

---

## Project Rules (Automated Sync)

See [AGENTS.md](../AGENTS.md) at the repository root:
- Every change to features, schema, scoring, or UI automatically updates this plan (`docs/implementation_plan.md`), the interactive prototype (`docs/mealram_prototype.html`), and—once built—the full application codebase and tests.
- All UI copy stays strictly in English.

---

## Architecture & Data Model

### System Overview

```mermaid
flowchart LR
    UI["Responsive Web UI\n(Next.js App Router + Tailwind\nPlanner / Database / Archive + Global Pantry Drawer)"]
    API["Local API Routes\n(/api/ingredients, /api/recipes,\n/api/pantry, /api/optimizer, /api/archive)"]
    OPT["Deterministic Optimizer Engine\n(Pure TypeScript + Vitest)"]
    DB[("Local SQLite DB\ndata/mealram.db")]

    UI <--> API
    API <--> DB
    API --> OPT
    OPT --> API
```

### Database Schema (`SQLite`)

```mermaid
erDiagram
    INGREDIENTS ||--o{ RECIPE_INGREDIENTS : used_in
    RECIPES ||--o{ RECIPE_INGREDIENTS : contains
    INGREDIENTS ||--o| PANTRY_ITEMS : stocked_as
    INGREDIENTS ||--o{ PANTRY_EVENTS : logged_in
    RECIPES ||--o{ ACTIVE_MEALS : queued_as
    INGREDIENTS ||--o| ACTIVE_SHOPPING_ITEMS : queued_to_buy
    RECIPES ||--o{ MEAL_PLANS : prepped_as
    RECIPES ||--o{ COOKED_MEALS : logged_as
    GROCERY_TRIPS ||--o{ GROCERY_TRIP_ITEMS : contains
    INGREDIENTS ||--o{ GROCERY_TRIP_ITEMS : bought_as

    INGREDIENTS {
        text id PK
        text name
        text category
        text seasons_json
        int anti_inflammatory
        int glycemic_index
        text gas_risk
        real default_serving_g
        text unit_conversions_json
        real calories_per_100g
        real protein_g
        real carbs_g
        real fat_g
        real fiber_g
        real sodium_mg
        real potassium_mg
        real iron_mg
        real calcium_mg
        real vitamin_c_mg
        real vitamin_d_mcg
        text dietary_tags_json
        text notes
    }

    RECIPES {
        text id PK
        text name
        text description
        text meal_type
        text dish_format
        text components_json
        int keeps_days
        text reheat_quality
        text gas_risk_override
        int servings
        int prep_time_min
        int cook_time_min
        text difficulty
        int batch_prep_friendly
        text dietary_tags_json
        text instructions_json
    }

    RECIPE_INGREDIENTS {
        text id PK
        text recipe_id FK
        text ingredient_id FK
        real amount
        text unit
        real amount_g
        int is_optional
    }

    PANTRY_ITEMS {
        text id PK
        text ingredient_id FK
        real amount
        text unit
        real amount_g
        text expires_on
        int is_expiring_soon
        text updated_at
    }

    PANTRY_EVENTS {
        text id PK
        text ingredient_id FK
        text action
        text detail
        text event_date
    }

    GROCERY_TRIPS {
        text id PK
        text label
        text mode_label
        text trip_date
    }

    GROCERY_TRIP_ITEMS {
        text id PK
        text trip_id FK
        text ingredient_id FK
        text amount_display
        real amount_g
    }

    MEAL_PLANS {
        text id PK
        text name
        int days
        text meal_type
        text recipe_id FK
        text notes
        text plan_date
    }

    COOKED_MEALS {
        text id PK
        text recipe_id FK
        text meal_type
        text notes
        text cooked_date
    }

    ACTIVE_MEALS {
        text id PK
        text recipe_id FK
        int days
        text added_at
    }

    ACTIVE_SHOPPING_ITEMS {
        text id PK
        text ingredient_id FK
        text custom_name
        real amount_g
        text qty_label
        int checked
        text from_recipes_json
    }
```

### Deterministic Optimizer Algorithm

All scoring runs as pure, deterministic TypeScript functions (100% unit-testable, zero randomness unless the user explicitly clicks "Regenerate Unlocked"):

1. **Recipe Nutrition & Health Aggregation**
   - For each recipe, sum `(recipe_ingredient.amount_g / 100) * ingredient.<nutrient>` across all non-optional ingredients and divide by `recipe.servings`.
   - Derive recipe-level **Anti-Inflammatory %** (share of anti-inflammatory ingredients), **Peak GI** (`max(ingredient.glycemic_index)`), and **Gas / Bloating** risk (highest `gas_risk` across ingredients, with trigger ingredient list and optional per-recipe `gas_risk_override`).
2. **Per-Recipe Multi-Objective Score (`0–100`)**
   - **Pantry Fit & Waste Score (`w_pantry`):** Fraction of required ingredients covered by `pantry_items` + expiry bonus for recipes consuming expiring items.
   - **Nutrition Fit Score (`w_nutrition`):** Rewards protein density, fiber, anti-inflammatory ratio, and low-GI profile against meal targets.
   - **Preservability Score (`w_preserve`):** Rewards longer `keeps_days` (1–7 days), better `reheat_quality` (`Great` > `Good` > `Best Fresh`), and `batch_prep_friendly`, and applies a shelf-life penalty when `days > 1` and `keeps_days < days`. Automatically given higher weight for **3/5-Day Prep** (`30%`) vs. **1 Meal** (`5%`).
   - **Prep Ease Score (`w_effort`):** Rewards shorter prep/cook time, `Easy` difficulty, and `all-in-one` simplicity.
   - **Hard Duration, Slot & Format Filters:**
     - `days`: `1` (Single Meal) | `3` | `5` (Same-meal batch prep, scaling required ingredient weights to `days` servings)
     - `mealType`: `'all'` | `'Breakfast'` | `'Lunch'` | `'Dinner'`
     - `dishFormat` → `'all'` | `'all-in-one'` | `'multi-dish'`
3. **Per-Meal Duration-Scaled Grocery Lists**
   - Every ranked meal carries its own missing ingredient list scaled to `(item_g / recipe.servings) * days` (empty when all required ingredients are in pantry).
   - Recipes with fewer missing ingredients naturally rank higher via `Pantry Fit & Waste Score`, eliminating the need for a manual scope filter.
   - Supports saving any chosen `3`-day or `5`-day batch-prep meal directly to **Archive → Meal History**.

---

## Proposed Changes

### 1. Project Scaffold & Configuration
Initialize Next.js (App Router, TypeScript), Tailwind CSS, Vitest, and project hygiene files in `/Users/luccaliu/Projects/mealram`.

#### [NEW] `package.json`
Dependencies: `next`, `react`, `react-dom`, `better-sqlite3`, `zod`, `lucide-react`; devDependencies: `typescript`, `@types/better-sqlite3`, `tailwindcss`, `vitest`. Scripts: `dev`, `build`, `start`, `test`, `db:seed`.

#### [NEW] `.gitignore`
Ignore `node_modules/`, `.next/`, `data/*.db`, `data/*.db-wal`, `data/*.db-shm`, `.env*`, `.DS_Store`.

#### [MODIFY] `README.md`
Document local setup (`npm install`, `npm run db:seed`, `npm run dev`), architecture overview, and test commands.

---

### 2. SQLite Database Layer & Seed Data
Local persistence stored in `data/mealram.db` (auto-created on first run with WAL mode and foreign keys enabled).

#### [NEW] `src/db/client.ts`
Singleton SQLite connection helper using `better-sqlite3`, pragma setup (`journal_mode = WAL`, `foreign_keys = ON`), and schema bootstrap.

#### [NEW] `src/db/schema.ts`
Idempotent `CREATE TABLE IF NOT EXISTS` migrations for `ingredients`, `recipes`, `recipe_ingredients`, `pantry_items`, `pantry_events`, `active_meals`, `active_shopping_items`, `grocery_trips`, `grocery_trip_items`, `meal_plans`, and `cooked_meals`.

#### [NEW] `src/db/seed.ts`
Starter dataset (~40–50 whole-food ingredients across all 6 categories including `Seasoning`, with USDA-based macros/micros, `seasons`, `anti_inflammatory`, and `glycemic_index` + ~14 balanced `all-in-one` and `multi-dish` starter recipes with `keeps_days`, `reheat_quality`, and instructions) plus idempotent CLI runner (`npm run db:seed`).

#### [NEW] `src/lib/types.ts` & `src/lib/validation.ts`
Shared TypeScript interfaces and `zod` schemas for all entities and optimizer payloads.

---

### 3. Deterministic Nutrition & Optimizer Engine
Pure TypeScript business logic decoupled from UI and HTTP so it can be thoroughly unit-tested.

#### [NEW] `src/lib/units.ts`
Unit conversion helpers (`toGrams`, `formatQuantity`) using standard mass conversions and per-ingredient conversion maps.

#### [NEW] `src/lib/nutrition.ts`
Computes per-serving/total recipe nutrition, anti-inflammatory %, peak GI, and multi-day plan totals vs. targets.

#### [NEW] `src/lib/optimizer.ts`
Implements:
- `scoreRecipes(recipes, pantry, config)` — transparent 4-factor scoring (`pantry`, `nutrition`, `preservability` with shelf-life duration fit, `effort`) + meal slot & dish format filtering, returning each recipe's duration-scaled missing grocery list (empty if all in pantry)

---

### 4. Local REST API Routes
Thin Next.js Route Handlers validating inputs with `zod` and calling the DB/optimizer modules:
- `src/app/api/ingredients/route.ts` & `[id]/route.ts` — CRUD with safe reference check on delete
- `src/app/api/recipes/route.ts` & `[id]/route.ts` — CRUD with computed nutrition & safe plan remapping on delete
- `src/app/api/pantry/route.ts` & `[id]/route.ts` — live stock upsert/toggle/discard that automatically appends `pantry_events`
- `src/app/api/optimizer/route.ts` — deterministic live scoring & duration-scaled grocery suggestions endpoint
- `src/app/api/active-plan/route.ts` — manage active selected meals and shopping checklist, plus atomic `complete-shopping`, `complete-meal`, and `undo` endpoints
- `src/app/api/archive/route.ts` (and `/meal-plans/[id]`, `/grocery-trips/[id]`, `/cooked-meals/[id]`, `/pantry-events/[id]`) — full date-stamped `GET`/`POST`/`PATCH`/`DELETE` CRUD across all historical records

---

### 5. Responsive Web UI
Matches the approved interactive wireframe in [mealram_prototype.html](./mealram_prototype.html):

- **`src/components/AppShell.tsx`**: Left sidebar with 3 workspaces (`Planner`, `Database`, `Archive`) + pinned global **`My Pantry`** live drawer trigger + live snapshot sidebar.
- **`src/components/PantryDrawer.tsx`**: Global slide-over live kitchen stock drawer accessible from Sidebar, Planner, and Database — displays **only items currently in stock** (`In Stock` / `Expiring Soon` counters, compact `+ Add to Pantry` picker, search + expiring/category filters, and `Expiring` / `Discard` / `Used` actions with `Undo`).
- **`src/app/planner/page.tsx`**: Two-tab Planning Studio (**`Find Meals`** & **`Active Plan`**):
  - `Find Meals`: Clean 3-control preferences bar (`1 Meal` / `3 Days` / `5 Days`, `Any` / `Breakfast` / `Lunch` / `Dinner`, `Either` / `All-in-One` / `Multi-Dish` — no priority sliders or ingredient-scope filter) feeding **one** full-width ranked **Suggested Recipes** list where each row has **Meal & Parameters** on the left (`Pantry` / `Nutrition` / `Preservability` / `Ease` scores, nutrition, shelf-life) and its own duration-scaled **Groceries to Buy** list on the right (empty state when all in pantry, `+ List` toggles, and `+ Select Meal`).
  - `Active Plan`: Separate top **Quick Add** card (`Quick Add Meal` on the left, `Quick Add Shopping Item` supporting database ingredients or custom items on the right) above two clean list cards (**Selected Meals** and **Shopping List**); checking off groceries and clicking **`Done Shopping → Archive`** restocks **My Pantry** and archives the trip, and clicking **`Done & Archive →`** on a meal moves it to **Archive → Meal History**.
- **`src/app/database/page.tsx`**: Contextual `Ingredients` | `Recipes` sub-nav with category pills (including `Seasoning`), seasonality/anti-inflammatory/GI/Gas-Bloating filters, top-bar **`Active Plan [count]`** shortcut, direct **`+ Active Plan`** toggles on every Ingredient (adds to Shopping List) and every Recipe (with `1 Meal` / `3 Days` / `5 Days` duration picker, adding to Selected Meals + missing groceries), click-any-row Ingredient Editor drawer, and click-any-card Recipe Detail + Editor drawer (no redundant `Edit` buttons).
- **`src/app/archive/page.tsx`**: Purely historical, date-stamped, editable decision archive with `Meal History` (saved plans + cooked meals), `Grocery Log` (past trips), and `Pantry Log` (past restock/used/expired timeline). Every card/row is click-to-edit (date picker, notes, recipe/items, delete with Undo) and supports adding past entries manually.

---

## Verification Plan

### Automated Tests
Run unit tests for all core logic with Vitest:
```bash
npm test
```
Test suites to create and verify:
- `src/lib/__tests__/units.test.ts` — mass & custom ingredient unit conversions, edge cases.
- `src/lib/__tests__/nutrition.test.ts` — recipe nutrient aggregation, anti-inflammatory %, peak GI, per-serving math.
- `src/lib/__tests__/optimizer.test.ts` — `Meal Slot` & `All-in-One` vs `Multi-Dish` filtering, preservability weighting in Multi-Day mode, per-meal duration-scaled grocery list generation (including empty list when fully in pantry), and active shopping list consolidation.

### Manual Verification
1. Run `npm run db:seed` and `npm run dev`, open `http://localhost:3000` on desktop and mobile viewports.
2. **Database:** Filter ingredients by category pills (including `Seasoning`), season, anti-inflammatory, and GI; click a row to edit and verify linked recipes recalculate immediately; click a recipe card to open details, scale servings, and edit instructions.
3. **Global My Pantry Drawer:** Open from both Database and Planner, toggle stock/expiring/discard, and confirm live re-scoring plus automatic entries in **Archive → Pantry Log**.
4. **Planner, Active Plan, Undo & Editable Archive Lifecycle:** In **Find Meals**, verify live updates with a single **Suggested Recipes** list (each row showing **Meal & Parameters** on the left and its own **Groceries to Buy** column on the right—empty when all ingredients are in pantry); click **`+ Select Meal`** on a recipe needing groceries, open **Active Plan**, check off the Shopping List item and click **`Archive Bought →`**, test **`Undo`** (confirming Shopping List & Pantry revert cleanly), then archive again and click **`Done & Archive →`** on the meal. Open **Archive**, confirm all entries display dates, click entries in **Meal History**, **Grocery Log**, and **Pantry Log** to edit dates/notes/items or delete (with **Undo**).

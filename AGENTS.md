---
description: Project-wide MealRAM rules for automatic plan synchronization, implementation consistency, and UI/product conventions.
---

# MealRAM Project Rules

## 1. Living Plan Synchronization (Mandatory)
- [docs/implementation_plan.md](docs/implementation_plan.md) is the living architectural specification for MealRAM.
- **Whenever any change is made** to features, data fields, scoring logic, UI layout, or workflows (whether in [docs/mealram_prototype.html](docs/mealram_prototype.html) or in application source code), **automatically update `docs/implementation_plan.md` in the same turn** so the architecture, SQLite schema, optimizer rules, and UI sections always match the latest design.

## 2. Automatic End-to-End Implementation
- Whenever the user requests a feature or behavior update—or edits the plan/prototype—**automatically carry the change through all affected layers** in the same workflow:
  1. Update [docs/implementation_plan.md](docs/implementation_plan.md).
  2. Update [docs/mealram_prototype.html](docs/mealram_prototype.html) while in the prototyping phase.
  3. Once the production app is scaffolded, automatically implement the matching changes across database schema, optimizer/business logic, API routes, UI components, and unit tests without waiting for a separate prompt.

## 3. Core Product & UI Conventions
- **Language:** Keep all UI copy strictly in English.
- **Information Architecture:**
  - **Planner (`Find Meals` & `Active Plan`):**
    - `Find Meals`: Unified live planning view (`1 Meal` / `3 Days` / `5 Days` same-meal batch prep, `Any`/`Breakfast`/`Lunch`/`Dinner`, `Either`/`All-in-One`/`Multi-Dish` — no priority sliders or ingredient-scope filter) displaying **one** full-width ranked **Suggested Recipes** list where every meal row has **Meal & Parameters** on the left (`Pantry` / `Nutrition` / `Preservability` / `Ease` scores, nutrition, shelf-life) and its own duration-scaled **Groceries to Buy** list on the right (empty when all ingredients are in pantry, with `+ List` toggles and `+ Select Meal`)—never a merged grocery sidebar across unselected meals or multiple competing recipe boxes.
    - `Active Plan`: Dedicated top **Quick Add** card (`Quick Add Meal` & `Quick Add Shopping Item` for database or custom items) visually separated above the clean **Selected Meals** and **Shopping List** cards—plus direct `+ Active Plan` toggles on every item in **Database** (`Ingredients` → Shopping List, `Recipes` with `1 Meal`/`3 Days`/`5 Days` → Selected Meals + missing groceries) and a live `Active Plan [count]` shortcut so items never require going through `Find Meals`; completing shopping restocks **My Pantry** and archives to **Grocery Log** & **Pantry Log**, and completing a meal archives it to **Meal History**—both with instant one-click **Undo**.
  - **Database:** Reference library (`Ingredients` & `Recipes`). Ingredients include `Seasonality`, `Anti-Inflammatory`, `GI`, `Gas / Bloating` (`Low` / `Moderate` / `High`), macros/micros, and the `Seasoning` category. Recipes include `dish_format`, `components`, `keeps_days`, `reheat_quality`, auto-derived `Gas / Bloating` (with trigger list & optional manual override), description, step-by-step instructions, and transparent `Pantry` / `Nutrition` / `Preservability` / `Ease` score ratings (sortable, no sliders).
  - **My Pantry (Global Live Drawer):** Live current kitchen inventory accessible from Sidebar, Planner, and Database—showing **only items currently in stock** (with a compact `+ Add to Pantry` picker and `Expiring` / `Discard` / `Used` + `Undo`), never buried inside Archive.
  - **Archive:** Purely historical, date-stamped (`YYYY-MM-DD` / `MMM D, YYYY`), click-to-edit record of past decisions (`Meal History`, `Grocery Log`, `Pantry Log`) with edit/add/delete + **Undo**—never a live stock dashboard.
- **Interaction Cleanliness:** Prefer direct click-to-open / click-to-edit on rows and cards over redundant `Edit` buttons.
- **Local-First & Deterministic:** All persistence uses local SQLite and all nutrition/optimizer scoring remains pure, transparent, and deterministic.

# Gather

Gather is a **standalone static meal-prep planner**. Open the HTML files directly in a browser. No Java, Maven, or backend setup is required.

This branch keeps three editions side by side so they can be compared:

| File | Edition | Who it is for |
|---|---|---|
| [`index.html`](index.html) | **Personal Use Edition** | Classic home meal prep: recipes, serving-size scaling, one consolidated shopping list |
| [`modern-demo.html`](modern-demo.html) | **Modern personal redesign** | Bright mobile-first kitchen app with Cook Mode, structured recipe entry, and grocery-aisle shopping |
| [`business-demo.html`](business-demo.html) | **Business Ops Edition** | Dump-meal production: container batches, shopper vs assembler views, ~$5/serving costs |

A small switcher on each page links to the other editions.

## Preview

Any of these work:

- Double-click `index.html`, `modern-demo.html`, or `business-demo.html`, or drag a file into a browser.
- Serve the folder with any static server:

```bash
python3 -m http.server 8080
```

Then open <http://127.0.0.1:8080/index.html>, <http://127.0.0.1:8080/modern-demo.html>, or <http://127.0.0.1:8080/business-demo.html>.

- GitHub HTML preview: all three files are self-contained (HTML, CSS, and JavaScript in one document).

Each edition stores its own data in the browser:

- Personal classic: `localStorage` key `gather-personal-v2`
- Modern personal: `localStorage` key `gather-modern-v1`
- Business ops: `localStorage` key `gather-ops-v2`

Use **Reset to sample data** on the Recipes page of an edition to restore the starter content. Export/import JSON backups from the same place.

## Personal Use Edition (`index.html`)

This is the primary classic app. It is meant to be useful at home without commercial controls.

- Recipe box with add / edit / delete and an inline serving scaler
- Dynamic serving-size scaling
- Master ingredient catalog with aliases, so “chicken breast”, “Chicken Breasts”, and “boneless skinless chicken breasts” become one shopping line
- Mixed-unit totals stay on one line, such as `2 cups + 1 lb`
- Unit conversion within weight, volume, and count
- Aisle-grouped shopping list with pack hints and check-off
- Persistent weekly plan
- Printable shopping list
- JSON export/import and reset

## Modern personal redesign (`modern-demo.html`)

Same calculation rules as the classic personal edition, with a brighter mobile-first layout:

- Top tabs on desktop and a bottom tab bar on phones
- Recipe cards with cook-method badges, times, Add to Week, inline scaler, and Cook Mode
- Structured ingredient rows with catalog autocomplete, plus quick-paste import
- Grocery shopping mode with In Cart progress, collapsed cart items, and a Have at home pantry toggle

## Business Ops Edition (`business-demo.html`)

This page models a possible single-step dump-meal business: customers open a container and cook it in a crockpot, oven, or microwave.

- Batch production runs by container size: Small (2 servings), Family (4), Party (6)
- Shopper view: aisle-grouped, pack-rounded, checkable, printable list with estimated spend
- Assembler view: dump-in amounts per container and per batch, cook-method badges, label previews
- Live cost per serving from catalog prices plus shopper and assembler labor, compared with a ~$5 benchmark
- Sample weekly production run loaded on first open

## What was in the original upload

The first commit described a local Spring Boot app that saved recipes to `data/recipes.csv` and documented `install-dependencies.cmd` plus `.\mvnw.cmd spring-boot:run`.

Those instructions cannot run from this repository as uploaded:

- The Java application sources under `src/` were **missing**.
- The Maven wrapper configuration under `.mvn/` (including `maven-wrapper.properties`) was **missing**.
- `pom.xml`, `mvnw`, `mvnw.cmd`, and `install-dependencies.cmd` are leftover scaffold from that incomplete backend. They are unused by these demos.

The original `index.html` also called `/api/recipes` and showed a “Java backend unavailable” banner when opened as a file. This branch removes that backend dependency so the editions are honest and immediately previewable.

## Recommendations

See [RECOMMENDATIONS.md](RECOMMENDATIONS.md) for bugs fixed here, the customer-facing business/website plan, and lowest-cost backend options.

## Branches

Work for this upgrade lives off `demo`. `main` is left unchanged.

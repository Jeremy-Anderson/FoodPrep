# Gather recommendations

This branch keeps **Personal Use** as the primary `index.html` and adds **Business Ops** as `business-demo.html` so the two ideas can be compared in a browser. `main` is unchanged.

## Bugs fixed from the original demo

- **Print CSS hid the shopping list.** The old rule `#planner-page .panel:first-of-type` also matched the shopping-list panel. Both editions now print the shopping list (and the business assembler sheet) on purpose.
- **Plans were not saved.** Selected meals, servings or container counts, catalog edits, and shopping check-offs persist in `localStorage`, with reset-to-sample and JSON export/import.
- **Backend error banners.** Neither page calls the missing `/api/recipes` service or dumps raw HTTP error pages into the UI.
- **Fraction and unit parsing.** Recipe entry accepts `1/2`, `1 1/2`, Unicode fractions, `lbs.`, and loose lines such as `2 lb chicken breast`.
- **Duplicate saves and duplicate IDs.** Save is ignored while a write is in flight; duplicate recipe IDs are reassigned on load/import.
- **Unsafe or brittle rendering.** User text is escaped before HTML insertion. Corrupt cached data is validated instead of blanking the page. Long names wrap.
- **Silent servings substitution.** Invalid serving or container counts are rejected instead of quietly falling back to another number.
- **Tiny and huge quantities.** Amounts that would display as `0` show `< 0.01`; ingredient quantities are capped.

## What each edition models

**Personal Use Edition (`index.html`)** is the daily tool: recipe management, serving scaling, catalog aliases, aisle grouping, pack hints, a persistent week plan, and a clean printable shopping list. It does not include employee labor or production-run controls.

**Business Ops Edition (`business-demo.html`)** models the dump-meal workflow: Small / Family / Party containers, Shopper vs Assembler views, crockpot / oven / microwave cook labels, and live cost per serving against the ~$5 benchmark (ingredients + shopper labor + assembler labor).

Shared calculation ideas: canonical ingredient names, alias/plural/prep-word normalization, unit conversion (`oz`/`lb`, `tsp`/`tbsp`/`cup`, `g`/`kg`, count), and pack-size rounding that still shows the exact recipe total.

## Business and customer-facing website plan

If the dump-meal experiment becomes a real offer, the customer site and the internal ops tool should stay separate.

### Customer website

1. **Weekly menu.** Publish the meals available that week, with cook method, servings per container, allergens, and a photo.
2. **Container-size selection.** Customers choose Small (2), Family (4), or Party (6) for each meal.
3. **Pickup or delivery slots.** Offer a small set of windows rather than open-ended scheduling.
4. **Checkout.** Pay in full at order time. No custom cart engine is required at the start.
5. **Order confirmation.** Email the pickup/delivery window, cook instructions, and a receipt.
6. **Cutoff.** Close ordering on a fixed weekday so the shopper and assembler have a stable batch.

### Internal ops (can start as `business-demo.html`, then become a logged-in app)

1. Roll paid orders into one production run.
2. Generate the shopper list: consolidated, aisle-grouped, pack-rounded.
3. Generate assembler sheets: dump-in amounts per container, batch totals, cook method.
4. Print container labels: meal, size, cook method, time/temperature, allergens, pack date.
5. Track planned vs actual ingredient spend and labor time so the $5/serving target can be measured.

Do not put labor rates, supplier costs, or staff checklists on the customer site.

## Lowest-cost backend recommendations

The current demos cost **$0/month** because they are static files plus browser storage. That is the right stack until a second person, or a customer, needs the same data.

Prioritize **function first, then the lowest bill that still supports orders, auth, and shared batch sheets**.

### Stage 0 — now: $0/month

- Host `index.html` and `business-demo.html` on **Cloudflare Pages** (free) or GitHub Pages.
- Keep calculation logic in the browser.
- Use this until orders are real.

### Stage 1 — first customers: about **$0–$25/month**

Recommended default stack:

| Need | Lowest-cost choice | Why |
|---|---|---|
| Website + static assets | Cloudflare Pages | Free tier is enough for a weekly menu site |
| API / order webhooks | Cloudflare Workers | Free tier covers early traffic; no always-on server |
| Database | **Neon** or **Supabase** Postgres free tier, or **Turso** | Shared recipes, orders, and runs; SQL is enough |
| Auth | Supabase Auth or Cloudflare Access for staff; magic link for customers if needed | Avoid building passwords |
| Payments | **Stripe Checkout** | Hosted checkout; no PCI scope beyond Stripe’s |
| Email | **Resend** free tier | Order receipts and pickup reminders |
| Optional all-in-one | **PocketBase** on a $5–$6 VPS | One binary for DB + auth + files if you prefer a single cheap server |

Realistic early-scale bill:

- 0–50 orders/week, menu site + checkout + staff sheets: **$0–$10/month** on free tiers, plus Stripe’s per-transaction fee (about 2.9% + 30¢).
- If free-tier database limits or email volume are exceeded: **about $25/month** (Neon/Supabase paid starter, or a small VPS for PocketBase, plus Resend if needed).
- Domain name is extra, typically ~$12/year.

Use Stripe Checkout + a Worker webhook that writes a paid order to Postgres. A weekly job (or a staff button) rolls those orders into the shopper list, assembler sheet, and label CSV/PDF.

### Stage 2 — repeat weekly volume: about **$25–$75/month**

Move up only when one of these is true:

- Free Postgres storage, compute, or connection limits are hit
- You need daily backups and point-in-time restore
- Staff need reliable phone access during a shop or pack-out
- Email volume exceeds the free Resend tier

At that point a paid Neon/Supabase plan plus Cloudflare Workers is still usually cheaper than running Spring Boot on a VPS, and cheaper than rebuilding the missing Java/CSV scaffold.

### What not to do first

- Do not stand up Kubernetes, a dedicated app server, or a custom payment form.
- Do not sync live grocery-supplier APIs until catalog prices are actually blocking margin.
- Do not rebuild `src/` and `.mvn/` unless there is a specific reason to keep a local Java desktop app.

## Suggested build order

1. Keep using the two static editions to agree on the personal vs business workflow.
2. Put the customer menu on Cloudflare Pages.
3. Add Stripe Checkout and a Workers + Postgres order table.
4. Generate shopper/assembler sheets from paid orders.
5. Add label printing and actual-cost capture.
6. Revisit hosting only when free tiers or backups become the constraint.

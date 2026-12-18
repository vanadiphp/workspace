---
name: "Filament gap ranking"
overview: "Rank Filament plugin gaps for Coolsam. Current lead: Kenya eTIMS + fiscal invoicing/receipting; demote clones of Packstub/Aureus/FilamentCraft/Tomato."
todos:
  - id: "score-alternatives"
    content: "User lists remaining plugin ideas; score each on the 5 criteria above"
    status: pending
  - id: "pick-flagship"
    content: "Confirm Kenya eTIMS + invoicing/receipting as flagship (or reject and pick Print/Knowledge)"
    status: pending
  - id: "website-builder-decision"
    content: "Skip Odoo-style website builder; FilamentCraft/Layup/CMS suite already cover it"
    status: completed
  - id: "payments-decision"
    content: "Skip payment provider engine; Tomato/Cashier/SubKit already cover multi-gateway + billing"
    status: completed
  - id: "events-decision"
    content: "Events/ticketing is a soft maybe as Modules vertical only — not a thin plugin; payments demoted separately"
    status: completed
  - id: "mvp-scope"
    content: "If eTIMS wins: define OSCU MVP, invoice contracts, receipt PDF, certification path, out-of-scope"
    status: pending
  - id: "etims-decision"
    content: "eTIMS ranked #1 unique Coolsam bet — empty Filament shelf, KRA urgency, Kona/Shamar prior art"
    status: completed
  - id: "custom-fields-decision"
    content: "Accept Aureus covers fields MVP; only pursue tenant-safe Studio if differentiated"
    status: completed
  - id: "automation-decision"
    content: "Skip Coolsam automation engine; Packstub Flow owns free MIT workflows"
    status: completed
isProject: false
---

# Biggest Filament gaps Coolsam can bridge

## Context

You already own a clear lane: **Odoo-shaped Filament** — [filament-modules](Projects/filament-modules), [filament-panel-launcher](Projects/filament-panel-launcher), [filament-chatter](Projects/filament-chatter), global tenancy, chrome.

Filament core is strong at **developer CRUD**. The market is weak at **end-user composition** (automate, customize, print, approve, analyze without shipping PHP). Warp is aggressively covering **specialized business screens** (Sheet, Scheduler, Pivot, Flow, Print, Documents). Official Custom Dashboards covers **drag-drop KPI pages**.

```mermaid
flowchart LR
  subgraph strong [Already strong]
    CRUD[CRUD forms tables]
    Auth[Shield Breezy]
    Media[Media Curator]
    Dash[Official Custom Dashboards]
  end
  subgraph contested [Contested paid]
    WarpUI[Warp Sheet Pivot Flow Print]
    Cal[Guava Saade calendars]
    Kanban[Flowforge]
  end
  subgraph openGap [Largest open gaps]
    Etims[Kenya eTIMS TIS]
    PrintOS[Report Print Designer OS]
    Knowledge[Knowledge Documents]
  end
  subgraph partialGap [Partially filled]
    AureusCF[Aureus Custom Fields]
    PackstubFlow[Packstub Flow]
    TomatoPay[Tomato Payments]
  end
  CRUD --> PackstubFlow
  CRUD --> AureusCF
  CRUD --> Etims
  Etims --> PrintOS
```

## Ranked gaps (gap size × demand × Coolsam fit ÷ competition)

### 1. Kenya eTIMS + fiscal invoicing/receipting — strongest unique Coolsam bet so far

**What Odoo ships:** `l10n_ke` + `l10n_ke_edi_oscu` (+ POS/MRP variants): OSCU init, send invoices/credit notes, KRA receipt no + signature + internal data + QR on PDF, item classification, purchases/stock sync; third-party apps add VSCU / X-Z reports.

**Filament marketplace:** **No dominant Filament eTIMS plugin.** Landscape is SDKs and SaaS middleware, not a Coolsam-style panel product.

| Layer | Competitors |
|---|---|
| Laravel / PHP SDKs | `flavytech/laravel-etims`, `simiyu-samuel/vscu-sdk`, `paybillke/kra-etims-php-sdk`, `mitigoa/kra-php-sdk` |
| SaaS / middleware | Beep Africa eTIMS API + Woo/ERPNext/Odoo connectors; DigiTax |
| Full TIS in Filament | **Missing** — no Odoo-parity Filament invoicing + SCU receipt block |
| Your prior art | [kona-erp](Projects/kona-erp) P6 (queued eTIMS, soft-fail, Firefly Kenya nav); [shamar-erp](Projects/shamar-erp) OSCU client + TIS layouts |

**Why this wins the ranking:**
- **Regulatory urgency** in Kenya (every VAT invoice needs a control unit) — paid willingness is high
- **Brand fit** (Vanadibits / Coolsam / East Africa) — not competing with Packstub/Warp global toys
- **Empty Filament shelf** for a polished TIS UI (unlike payments/automation/website builders)
- You already solved half the hard parts in Kona/Shamar (outbox, soft-fail, device fields, receipt lines)

**Hard constraints (not optional):**
- KRA **third-party integrator certification** (bio-data, TCC, staff CVs, TIS on optical disk, sandbox then interim cert) if you sell this as a product others install
- OSCU (always-online API) vs VSCU (local jar) — Odoo-like product should support both eventually; MVP can be OSCU-first
- Fiscal rules: posted KRA docs cannot reset to draft; credit notes only; sequential `invcNo` per branch; tax types A–E; SCU block layout on PDF/thermal

**Suggested product shape (Vanadi placeholder brand — see eTIMS layers plan):**
1. **`vanadiphp/account`** — Odoo-like accounting core (invoices as moves)
2. **`vanadiphp/l10n-ke`** — Kenya CoA/taxes/PIN fields
3. **`vanadiphp/etims`** — OSCU outbox, SCU/QR receipting on posted moves

Do **not** only ship an SDK wrapper — value is the TIS + receipting. Brand: Vanadi (`vanadiphp/*`).

**Risks:** certification lead time; KRA API churn; liability if fiscalization fails (soft-fail + clear receipt states like Kona); “full invoicing engine” scope creep vs eTIMS bridge.

**Urgency:** **Highest** among options reviewed — localized moat, real demand, empty Filament shelf, prior art in-house.

---

### 2. Print / Report Template Designer (admin-designed PDFs)
**What:** In-panel layout for invoices, packing slips, letters; bind Eloquent fields; PDF/Excel output.

**Why high value:** Every commerce/ERP app needs it; Warp Print owns the **paid** niche — a strong open Coolsam alternative still has room if UX is excellent and Eloquent-native. **Natural companion to eTIMS** (SCU block / QR as printable regions).

**Fit:** Completes Modules demos (Finance/Sales) visually.

**Urgency:** High — especially if eTIMS is the flagship (shared PDF/receipt engine).

---

### 3. Knowledge / Controlled Documents
**What:** Internal wiki + revisioned SOPs with read-acknowledgement (lighter than full ISO Warp Documents).

**Why:** Compliance and ops teams ask for it constantly; Filament has no strong open default.

**Urgency:** Medium-high demand; differentiate by integrating Chatter followers + activities (“ack this SOP”).

---

### 4. Spreadsheet → Dashboard (your option 1)
**What:** Excel mental model → live Eloquent → publish dashboard (Odoo Spreadsheet/Dashboards).

**Reality check:** Official Custom Dashboards + Warp Sheet/Pivot/Chart already cover adjacent jobs. True sheet-as-composer is still open, but **build cost is the highest** and MVP risk is high.

**Urgency:** Medium demand, **low next-plugin urgency** unless you want an Enterprise wow flagship.

---

### 5. Discuss / Team Inbox (not record chatter)
**What:** Channels + DMs + mail-like inbox across the app.

**Competition:** Chat Pro, filament-inbox — fragmented but present. You already shipped record Chatter.

**Urgency:** Lower unless you want a unified “Coolsam Collaborate” suite (Chatter + Discuss).

---

### Evaluated: Event booking / ticketing engine — partial gap, product-sized

**What this means:** Odoo Events-style stack — events, ticket types, checkout, QR e-tickets, door check-in, optional seat maps, waitlists, refunds.

**Competitors (split by slice, not one winner):**

| Slice | Competitors |
|---|---|
| Appointments / slots | [Athena](https://filamentphp.com/plugins/lara-zeus-athena) ($69), [filament-appointments](https://github.com/xavicabot/filament-appointments), [filament-booking-engine](https://github.com/mhdeveloperYs/filament-booking-engine), Warp Scheduler |
| Seat maps / venues | [Warp Floor](https://filamentphp.com/plugins/yuichi-okada-warp-floor) (paid, strong), Cine Reserve |
| Full event ticketing | [laravel-modules-events](https://github.com/OzanKurt/laravel-modules-events) (catalog, tiers, QR, check-in, waitlist, refunds + Filament resources) |
| Apps / demos | Eventix-Theatre, TicketReservationSystem (full apps, not reusable engines) |

**Verdict:** More open than automation/website builder — **no single FilamentCraft-equivalent owns “Eventbrite for Filament.”** But this is a **vertical product** (events + inventory + payments + check-in + seats), not a focused Coolsam plugin. Warp Floor already owns seats; payments must be solved separately. Only pursue if you want an **Events module** for the Modules demo stack (Odoo Events parity), not a thin “workflow engine” wrapper.

---

### Evaluated: Payment Provider Engine — contested, weak Coolsam bet

**What this means:** Multi-gateway abstraction + Filament admin for gates, charges, webhooks, refunds (Stripe/PayPal/regional + Cashier subscriptions).

**Competitors:**

| Product | Focus | Notes |
|---|---|---|
| [TomatoPHP filament-payments](https://github.com/tomatophp/filament-payments) | Multi-gateway Filament UI + drivers | Filament 5; Stripe, PayPal, Paymob, Tap, Myfatoorah, … |
| [FilaSAAS](https://github.com/mhmadahmd/FilaSAAS) | Plans + Cash/Stripe/PayPal subscriptions | Multi-gateway billing |
| [SubKit](https://filamentphp.com/plugins/ihor-k-subscription-kitsubkit) | Stripe Cashier subscriptions UI | Paid SaaS billing |
| [Cashier Billing Provider](https://filamentphp.com/plugins/maartenpaauw-cashier-billing-provider) | Tenant Stripe via Cashier | Official Filament tenancy billing hook |
| [filament-payment-manager](https://github.com/amidesfahani/filament-payment-manager) | Shetabit / 30+ gates (strong MENA) | Gateway admin UI |
| [laravel-pay](https://github.com/Spanu18/laravel-pay) | Laravel multi-gateway (no Filament) | Adyen, Mollie, Stripe, … |

**Verdict:** Same failure mode as Packstub/Aureus. **Tomato already is the Filament payment provider engine.** Rebuilding gate drivers + webhook plumbing is high compliance risk and low brand upside. At most: integrate Tomato/Cashier into Modules demos — do not ship a competing Coolsam payments core.

---

### Evaluated: Odoo-style Website Builder — contested, weak Coolsam bet

**What Odoo ships:** live on-page WYSIWYG, themes, drag-drop building blocks, mobile preview, dynamic/business blocks (shop, appointments, forms) wired to ERP apps.

**Competitors (Filament ecosystem):**

| Product | Model | License | Closest to Odoo? |
|---|---|---|---|
| [FilamentCraft](https://filamentphp.com/plugins/hocein-el-idrissi-craft-website-builder) | Visual editor + live iframe, themes, multi-tenant sites, 38+ sections, no-code section builder | Paid ($49–$799) | **Yes — primary peer** |
| [Layup](https://filamentphp.com/plugins/chase-miller-layup) | Divi-style field + optional Pages CMS, 96 widgets, revisions, SEO | MIT free | Visual builder yes |
| [Fabricator](https://filamentphp.com/plugins/z3d0x-fabricator) | Block skeleton; Filament Builder forms; you write blocks/layouts | MIT free | Dev CMS, not WYSIWYG |
| [TomatoPHP filament-cms](https://github.com/tomatophp/filament-cms) | CMS + page builder + theme manager | Open | CMS suite |
| [MKSine](https://github.com/MiranSalehi/mksine) | CMS foundation: builder, themes, menus, plugins, media | MIT | Full CMS platform |
| [TallCMS](https://github.com/tallcms/tallcms) | TALL CMS + daisyUI blocks (app or plugin) | Open | Full CMS |
| [Lara Zeus Sky](https://filamentphp.com/plugins/lara-zeus-sky) | Posts/pages/nav/SEO + frontend scaffolding | Free | Blog/CMS, not site builder |

**Verdict:** Same failure mode as Automated Actions. The “visual website builder for Filament” job is already taken — **FilamentCraft** owns the paid Odoo/Shopify-like slot; **Layup** is a free visual builder. A Coolsam clone only makes sense if the differentiator is **ERP-live business blocks** (Modules/Chatter/catalog data on the storefront). That is closer to a product/SaaS than a focused plugin, and FilamentCraft already ships commerce/marketing sections. **Do not chase as next plugin** unless you explicitly want a multi-year CMS product.

---

### Demoted: Automated Actions (Packstub Flow already owns it)

**Plugin:** [Packstub Flow](https://filamentphp.com/plugins/packstub-flow) (`packstub/filament-flow`, **MIT free**).

**What it already ships:** visual workflows, model/date/schedule/webhook/event triggers, conditions, mail/notify/HTTP/CRUD/wait/approval actions, queue, tenancy, run logs, extensibility.

**Verdict:** Do **not** build a Coolsam automation engine. Odoo-style form UX is not enough moat. At most, a tiny optional Chatter action bridge into Packstub if users ask. See [Automated Actions decision](automated_actions_plugin_bd717d60.plan.md).

---

### Demoted: Studio-lite / custom fields (Aureus already covers the MVP)

**Plugin:** [Custom Fields by Aureus ERP](https://filamentphp.com/plugins/aureus-erp-custom-fields) (`aureuserp/custom-fields`, MIT, Filament 5).

**What it already ships:**
- Admin CRUD for field definitions per model/resource
- 11 field types + validation/formatting
- Eloquent `HasCustomFields` → auto `$fillable` / casts
- Resource merge helpers for forms, tables, filters, query builder, infolists
- Runtime `CustomFieldsColumnManager` that **ALTER TABLE**s real columns on create/delete
- Soft deletes, sortable, Shield-compatible policies, en/ar

**What that means for Coolsam:** “Add custom fields without migrations” is **no longer an empty gap**. Competing head-on is a weak use of your brand unless you deliberately beat Aureus on the hard SaaS/Studio pieces they skip.

**Remaining Studio gaps Aureus does not close:**
- **Per-tenant field defs** as a first-class model (override hook exists; not productized)
- **EAV / JSON storage** instead of ALTER TABLE (safer for multi-tenant shared DBs, rollbacks, managed hosts)
- **Layout Studio** — sections/tabs, drag base+custom fields, visibility rules
- **New models / resources** (true Odoo Studio)
- **Polish + Coolsam integrations** (Modules discovery, Chatter tracking of custom fields, Panel Launcher settings)

**Verdict:** Treat custom fields as **partially filled**. Do not build a me-too fields CRUD. Only revisit if you want a **tenant-safe Studio** (JSON/EAV + layout) that complements Modules — otherwise skip.

---

## What not to chase soon
- Another calendar/kanban/chart wrapper (saturated).
- Workflow / automated actions engine (Packstub Flow already free MIT).
- Odoo-style website / page builder (FilamentCraft + Layup + Fabricator/CMS suite).
- Payment provider / multi-gateway engine (Tomato filament-payments + Cashier/SubKit/FilaSAAS).
- Generic custom-fields CRUD (Aureus already ships a solid v5 MVP).
- Generic RBAC/impersonation (Shield + others exist).
- Headless/API Filament (core/community direction, not a plugin moat).
- Full accounting engine (product, not plugin).

## Softer maybe (only as Modules verticals, not thin plugins)
- **Events + ticketing** — real Odoo Events gap in Filament as a *product module*, not a generic “workflow engine”; expect multi-month build and payment dependency.

## Recommendation for Coolsam
**Lead with Kenya eTIMS + fiscal receipting** — first idea in this brainstorm with a real empty Filament shelf, regulatory demand, and in-house prior art (Kona/Shamar). Pair later with a Print/receipt template engine for SCU/QR layouts.

Still skip: automation, custom-fields, website-builder, payment-engine clones.

Backup bets: Knowledge, Events-as-Modules-vertical, Spreadsheet dashboards.

## Decision criteria to use on your other ideas
Score each candidate 1–5 on: **pain frequency**, **no strong open (free) winner**, **Coolsam brand fit**, **MVP in &lt;6 weeks**, **paid willingness**. Disqualify anything Packstub/Aureus/official already covers well for free.
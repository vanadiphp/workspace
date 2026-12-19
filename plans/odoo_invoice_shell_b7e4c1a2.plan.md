---
name: "Odoo invoice shell"
overview: "Make Vanadi invoices look and behave like Odoo: form shell, chatter side-pane preview, document layout, and flexible payment modals. Keep chatter/form-shell optional so account still boots without those plugins."
todos:
  - id: "invoice-presentation"
    content: "Odoo-style invoice editor, status tracker, document layout, print, and 2-decimal totals"
    status: completed
  - id: "optional-plugins"
    content: "Load chatter, form-shell, and flexible modal only when those packages exist"
    status: completed
  - id: "side-pane-preview"
    content: "Chatter side pane can host invoice preview content"
    status: completed
  - id: "flexible-modal-hang"
    content: "Stop flexible-modal MutationObserver loop that exhausted RAM/swap"
    status: completed
  - id: "handoff-prs"
    content: "Persist handoff, commit package work, open PRs"
    status: in_progress
isProject: false
---

# Odoo invoice shell + plugin hang fix

**Date:** 19 Dec 2026  
**Demo:** `/home/smaosa/Projects/filament-chrome-demo` at `http://127.0.0.1:8000`  
**Login:** `admin@example.com` / `password`  
**Invoice to reopen:** `/accounting/nairobi-demo-traders/moves/1/edit` (INV/0001, posted / partially paid)

Do not recreate packages. Continue the existing trees.

## What landed locally

### `vanadiphp/account`

- Invoice editor, journal items, print/document layout, layout picker, preview pane.
- `InvoiceStatus`: Draft → Posted → Partially paid / Paid; Cancelled has its own track.
- Totals use `Money::round()` and two decimal places.
- `MoveResource::$slug = 'moves'` so chatter subclassing does not change invoice URLs to `moves/chatter-moves`.
- Optional UI via `MovePages`:
  - chatter present → `ChatterMoveResource` + chatter edit pages
  - form-shell present → shell create/edit pages
  - both present → `ShellChatterEditMove`
  - neither present → plain `MoveResource` / `EditMove` / `CreateMove`
- Detect plugins with `class_exists` for plugin classes and `trait_exists` for traits. `class_exists()` is false for traits.
- Trait collisions (`HasMoveFormShell` vs `HasFormShell`, `HasMoveSidePanePreview::sidePanePreview` vs `HasChatterPanel`) are resolved with `insteadof`.
- `AccountPlugin` registers Chatter / FormShell / FlexibleModal only when those classes exist.
- Chart install is idempotent (`firstOrCreate`) so reinstall does not duplicate accounts/journals/taxes.

### `vanadiphp/l10n-ke`

- Kenya chart install is idempotent, including HQ branch `00`.

### Coolsam plugins (outside TIS boundary)

| Path | Package | Role |
|---|---|---|
| `/home/smaosa/Projects/filament-chatter` | `coolsam/filament-chatter` | Side pane can show Activity or host preview content |
| `/home/smaosa/Projects/filament-form-shell` | `coolsam/filament-form-shell` | Odoo control bar, pager, smart buttons, status, sheet |
| `/home/smaosa/Projects/filament-flexible-modal` | `coolsam/filament-flexible-modal` | Drag / resize / fullscreen on Filament action modals |
| `/home/smaosa/Projects/filament-grid` | `coolsam/filament-grid` | Invoice lines; dark notebook tokens; locale numbers/translations |

`filament-form-shell` and `filament-flexible-modal` started as local trees with no git remote. Persist them before relying on the demo path repos.

## Flexible modal hang (fixed 19 Dec 2026)

Symptom: after opening Register payment, the browser and then the machine hung; RAM went to swap.

Cause: `resources/js/flexible-modal.js` observed **every class change** on `document.documentElement`. After a modal had been opened (`data-ffm-ready="1"`), each scan called `resetWindow()`, which always did `classList.remove('ffm-moved', 'ffm-resized', 'ffm-fullscreen')`. Chrome still queues a class mutation when removing absent tokens, so the observer retriggered itself forever.

Fix:

- `windowNeedsReset()` — skip reset when the window has nothing to restore
- `removeClass()` — only remove tokens that are present
- `if (scanning)` plus `observer.disconnect()` during a scan
- ignore mutations that do not touch `.fi-modal`
- do not append duplicate resize handles or rebind drag listeners

Verified on INV/0001: open/close Register payment twice, then Preview. JS heap stayed ~11–12 MB; host swap stayed 0.

Hard-refresh the invoice after pulling the JS. Filament’s `?v=` asset hash did not change when the file changed.

## Resume checklist

1. Read [`HANDOFF.md`](../HANDOFF.md) and [`CERTIFICATION.md`](../CERTIFICATION.md)
2. Confirm nested package git status (`account`, `l10n-ke`, chatter, grid, form-shell, flexible-modal, demo)
3. Demo: `php artisan serve` in `filament-chrome-demo`; migrate company layout columns if needed
4. Open INV/0001, check form shell, Partial status, Preview pane, Register payment modal
5. Before push: `gh pr view` — only push if the PR is OPEN; if MERGED/CLOSED, new branch from default base + new PR
6. Do not commit `.env`, vendor, or probe HTML

## Tests

```bash
cd ~/Projects/vanadiphp/account && vendor/bin/pest
cd ~/Projects/vanadiphp/l10n-ke && vendor/bin/pest
cd ~/Projects/filament-chatter && composer test
cd ~/Projects/filament-form-shell && composer test
cd ~/Projects/filament-flexible-modal && composer test
cd ~/Projects/filament-grid && composer test
cd ~/Projects/filament-chrome-demo && php artisan test
```

Account Pest: 73 passed on 19 Dec 2026.

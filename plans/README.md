# Vanadi workspace plans

Cursor plans that drove the `vanadiphp` packages. Nested package repos (`account/`, `l10n-ke/`, `etims/`, `filament/`, `docs/`) stay separate; this folder is the durable record for continuing work.

## Core Vanadi

| Plan | Focus |
|---|---|
| [`etims_invoicing_layers_1cb3ca4b.plan.md`](etims_invoicing_layers_1cb3ca4b.plan.md) | account → l10n-ke → etims stack |
| [`vanadi_company_tenancy_d5a76828.plan.md`](vanadi_company_tenancy_d5a76828.plan.md) | Company as Filament tenant |
| [`vanadi_core_panels_ab9ffcab.plan.md`](vanadi_core_panels_ab9ffcab.plan.md) | `vanadiphp/filament` panels, launcher, Apps |
| [`filament_gap_ranking_62af6475.plan.md`](filament_gap_ranking_62af6475.plan.md) | Why eTIMS / fiscal invoicing |
| [`odoo_invoice_shell_b7e4c1a2.plan.md`](odoo_invoice_shell_b7e4c1a2.plan.md) | Odoo invoice shell, chatter preview, flexible modal hang fix |

## Related Coolsam foundations (`plans/related/`)

Global tenancy, Panel Launcher, Filament Chrome, and per-actor module access — prerequisites Vanadi composition depends on.

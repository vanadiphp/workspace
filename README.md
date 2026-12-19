# Vanadi (`vanadiphp`)

Odoo-shaped accounting for Laravel / Filament, built as separate Composer packages.

This directory is the **workspace meta repo** (handoff, certification, [plans](plans/)). Nested package folders are separate git checkouts.

| Path | Package | GitHub |
|---|---|---|
| [`filament/`](filament/) | `vanadiphp/filament` | https://github.com/vanadiphp/filament |
| [`account/`](account/) | `vanadiphp/account` | https://github.com/vanadiphp/account |
| [`l10n-ke/`](l10n-ke/) | `vanadiphp/l10n-ke` | https://github.com/vanadiphp/l10n-ke |
| [`etims/`](etims/) | `vanadiphp/etims` | https://github.com/vanadiphp/etims |
| [`docs/`](docs/) | Starlight site | https://github.com/vanadiphp/docs |

See [HANDOFF.md](HANDOFF.md) for current architecture, [CERTIFICATION.md](CERTIFICATION.md) for the Kenya TIS boundary, and [plans/](plans/) for Cursor plans.

**Status:** Company tenancy + Settings Apps panel + module dependency rules + eTIMS company settings merged to `main` (18 Dec 2026). VSCU driver stub (`VANADI_ETIMS_DRIVER=vscu`). Odoo-style invoice shell, document layout, chatter preview, and the flexible-modal hang fix are in local package trees as of 19 Dec 2026 — see [HANDOFF.md](HANDOFF.md).

**Next:** Land the invoice-shell PRs, Starlight Settings/Apps docs, bank recon UI, Packagist publish, certified VSCU signer.

Local path deps (from `etims` while developing side-by-side):

```json
"repositories": [
  { "type": "path", "url": "../account" },
  { "type": "path", "url": "../l10n-ke" }
]
```

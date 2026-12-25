# 12-State Construction Lien Waiver & Draw Auditor

A free, in-browser desk for general contractors and construction bookkeepers. Draft a lien waiver workpaper for the 12 statutory-form states (plus a standard informational draft for the other states), audit a QuickBooks or Excel draw CSV against signed waivers, and estimate preliminary notice reference dates.

**Live tool:** https://maplineops-lien-waivers.pages.dev

**Pro Pack ($29 one-time):** [Construction Lien Waiver & Draw Pro Pack](https://whop.com/checkout/ch_XkRjtjMmUYrb942/)

![Lien waiver and draw auditor desk](docs/desktop.png)

## Features

- **Waiver draft generator** for Arizona, California, Florida, Georgia, Massachusetts, Michigan, Mississippi, Missouri, Nevada, Texas, Utah, and Wyoming, across conditional/unconditional and progress/final selections. Where a state does not prescribe the selected type, the draft is labeled as a standard informational draft. Each draft shows the statute citation and a last-checked date of December 25, 2026.
- **Printable PDF** generated in the browser, with the informational disclaimer on every page.
- **Draw-vs-waiver CSV audit** for a combined CSV or a payments CSV plus a waiver-status CSV. Flags a scheduled payment missing a signed conditional waiver, a dollar mismatch between the payment and the waiver, and a prior-period cleared payment still missing a signed unconditional waiver. Vendor names match case-insensitively and ignore common company suffixes.
- **Gap report CSV, chase list, and draw packet ZIP**, all generated locally.
- **Preliminary notice reference dates** for the 12 statutory-form states, with an editable day-count override.
- **Local draw ledger** saved in the browser, with JSON backup and restore.

## Sample data

`sample/sample-draw-waiver-audit.csv` covers the 12 statutory-form states and is built to show 2 missing conditional waivers, 2 dollar mismatches, and 2 prior unconditional gaps, plus a retainage row.

## Privacy

Your draw schedules, waiver drafts, and subcontractor data stay 100% in your browser; page views use cookieless Cloudflare Web Analytics and Google Fonts.

## Disclaimer

Informational draft workpapers only — not legal advice, and not a substitute for a licensed construction attorney. Verify the current state statutory text before execution. This tool does not notarize documents, provide e-signature attestation, or file a mechanics lien.

Mapline Ops is independent and not affiliated with the American Institute of Architects, Intuit, or QuickBooks.

## Construction Compliance Suite

- [AIA-Style Progress Billing Calculator](https://maplineops-progress-billing.pages.dev/)
- [Subcontractor COI Tracker](https://maplineops-coi-tracker.pages.dev/)

## Mobile

<img src="docs/mobile.png" alt="Lien waiver and draw auditor on a mobile phone" width="320">

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops

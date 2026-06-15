# Parking & Car Wash PWA

Offline-first Progressive Web App that replaced a 15-tab manual spreadsheet for a small parking lot and car wash business.

![PWA](https://img.shields.io/badge/PWA-offline--first-blue) ![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![iOS](https://img.shields.io/badge/iOS-Safari-lightgrey) ![Android](https://img.shields.io/badge/Android-Chrome-green)

---

## What it does

- Daily revenue entry (8 payment columns matching the original spreadsheet layout)
- Car wash log (per-plate, per-service)
- Monthly expense tracking (payroll + operating costs)
- Dashboard: revenue vs. expenses, charts, reconciliation tab
- Full backup/restore as JSON — importable on any device
- Installable on iPhone and Android home screen (no app store needed)

---

## Architecture

**Single HTML file.** No build step, no bundler, no CDN. Everything — styles, logic, icons, Service Worker registration, PWA manifest — is embedded in `index.html`. Copy the file to any static server and it works.

Data is stored in **localStorage** on the user's device. Nothing is sent anywhere.

```
index.html          ← the entire app
```

---

## How to host (self-hosted, free)

The simplest option is a phone running Termux + a static server + Tailscale, so any device on your Tailscale network can install it:

```bash
# On the phone (Termux):
pkg install python nodejs
cd /path/to/app
python3 -m http.server 8080

# On any other device on the same Tailscale network:
# Open http://<tailscale-ip>:8080 in Safari/Chrome
# Tap Share → Add to Home Screen
```

Any static host works: GitHub Pages, Netlify, Caddy, nginx, etc. HTTPS is required for the Service Worker (and therefore offline mode) on iOS.

---

## Key technical decisions

| Decision | Reason |
|---|---|
| Single self-contained HTML file | Zero deployment complexity. Copy one file, done. Works on every static host without configuration. |
| localStorage, no backend | Data stays on the device. No server costs, no auth, no sync complexity for a single-user app. |
| JSON backup with `meta.updatedAt` | With no server, you need a way to know which device has the freshest data. The timestamp lets you pick the right backup when restoring across devices. |
| Playwright WebKit for QA (not Chromium) | iOS Safari has a completely different rendering engine. Chromium headless missed every iOS-specific bug found in testing: date input sizing, overscroll background, sticky header with `overflow-x`. |
| `-webkit-appearance:none` on date inputs | iOS renders `input[type=date]` as a large native control that breaks grid layouts. This resets it to a normal-looking input that still opens the native picker. |
| `overflow-x:clip` instead of `overflow-x:hidden` | `hidden` disables `position:sticky` on child elements. `clip` clips the overflow without creating a scroll container, preserving sticky behavior. |
| 16px minimum font size on inputs | iOS auto-zooms the viewport when a focused input has `font-size < 16px`. This prevents that zoom. |
| Receipts calculated from daily entries, not spreadsheet totals | The original spreadsheet had truncated SUM ranges — some monthly totals were wrong. Recalculating from granular data gives correct results. |

---

## What the spreadsheet had that this fixes

- SUM ranges that didn't cover the last rows of the month → wrong monthly totals
- No way to know which device/copy of the spreadsheet was current
- 15 separate tabs with no cross-sheet validation
- No mobile-friendly layout

The app's reconciliation tab surfaces any row where the app's calculated total differs from an imported historical value, so discrepancies are visible rather than silent.

---

## Customization

The app is intentionally built for one specific business. To adapt it:

- Change the business name: update the title and branding strings in `index.html`
- Change payment columns: edit the `PAYMENT_COLS` array and the corresponding UI section
- Change car wash services: edit the `SERVICES` array

---

## License

MIT

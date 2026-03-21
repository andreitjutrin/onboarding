# VFS Global Onboarding Plan — GitHub Pages Project

## What this project is

An interactive Gantt chart (`vfs_gantt_final_35.html`) tracking Andre's 9-week onboarding plan at VFS Global, starting **13 April 2026**. Covers technology/product leadership onboarding for UKVI (UK Visas and Immigration) and Ireland accounts.

## GitHub repository

**https://github.com/andreitjutrin/onboarding**
**Live site: https://andreitjutrin.github.io/onboarding/**

Deployed via GitHub Pages — `main` branch, root folder. The HTML is served as `index.html`.

## Files in repo

| File | Purpose |
|------|---------|
| `index.html` | The Gantt chart app (renamed from `vfs_gantt_final_35.html`) |
| `vfs_onboarding_plan.json` | Exported plan state — bar positions, statuses, notes, sections |

> Locally the JSON is named `vfs_onboarding_plan (1).json`. On GitHub it is stored clean as `vfs_onboarding_plan.json`.

## How the update workflow works

1. User opens the live site → HTML fetches `vfs_onboarding_plan.json` from GitHub on first load
2. User makes changes in the browser (drag bars, mark tasks done, add notes)
3. Changes are auto-saved to `localStorage` (persist across page refreshes on same browser)
4. When ready to publish: user clicks **Export** button → browser downloads updated JSON
5. User tells Claude "push new JSON" → Claude pushes the file → site updates within ~1 minute

## Recurring task: push new JSON

When user says "push new JSON" or "update the site":
1. Read the exported JSON from `C:\Users\andre\Downloads\` (usually named `vfs_onboarding_plan (1).json` or similar)
2. Push it to the `andreitjutrin/onboarding` repo as `vfs_onboarding_plan.json`
3. Commit message: `"Update onboarding plan data"`
4. GitHub Pages auto-deploys — live within ~1 minute

## Onboarding plan sections

- Product Portfolio — mapping VFS product and service landscape
- Business Onboarding — VAC visits, stakeholder meetings, Kingsley sign-off
- Client Relationships — UKVI/Ireland contracts, SLAs, vendor governance
- Architecture & Technical Design — reading system architecture docs
- Tenancy Model & Hosting — shared vs. isolated, on-premise constraints
- Integration & Data Flow — government client integrations, data residency
- Reporting & Analytics — ETL, data platform, AI usage
- Product Teams & Operating Model — team structure, delivery, ways of working

## Technical notes

- HTML is a single-file app — all CSS and JS inline, only Google Fonts external
- `localStorage` keys: `vfs_onboarding_plan`, `vfs_onboarding_sections`, `vfs_data_version`
- `DATA_VERSION` constant in HTML controls cache busting — bump to force fresh JSON load
- HTML modified to `fetch('vfs_onboarding_plan.json')` on first load (seeds from JSON; localStorage takes precedence on return visits)
- Export button downloads `vfs_onboarding_plan.json`
- Section objects always use `sec.title` (not `sec.name`) — confusing these will crash item rendering

## Mobile interface — bottom sheet

Tapping any task label on mobile (≤768px) slides up a detail sheet with the full task name and section.

**How it works:**
- Each `.item-label` div has `data-sheet-text` and `data-sheet-sec` HTML attributes (HTML-entity-encoded with `replace(/"/g,'&quot;')`)
- A single delegated `document.addEventListener('click', ...)` handles all taps — reads `label.dataset.sheetText` / `label.dataset.sheetSec` and opens the sheet
- Sheet element: `#mobileSheet` (backdrop) > `#mobileSheetCard` > `#mobileSheetSec`, `#mobileSheetText`, `#mobileSheetClose`
- CSS lives inside `@media (max-width: 768px)` — sheet is invisible on desktop
- JS guard `if (window.innerWidth > 768) return;` in the click handler — sheet never opens on desktop

**Critical rules when editing item row HTML template (`row.innerHTML = ...`):**
1. Never use `onclick="showMobileSheet('${text}', ...)"` style inline handlers for task text — any `"` in the text will corrupt the attribute and break all row rendering silently
2. Always use `data-` attributes + event delegation for passing arbitrary text into event handlers
3. The `.item-label` div must keep its `data-sheet-text` and `data-sheet-sec` attributes — removing them breaks the mobile sheet
4. `sec.title` is the correct property for section name — `sec.name` is undefined and will throw on `.replace()`, crashing the entire `sec.items.forEach` loop and leaving all sections empty

## Key people

- **Kingsley** — needs to endorse the onboarding plan (week 1)
- **UKVI and Ireland counterparts** — to meet weeks 3–4

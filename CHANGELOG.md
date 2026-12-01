# SplitBill — Version History & Changelog

All notable changes and milestones for the SplitBill web application are documented in this file.

---

## [v4] - 2026-12-01

### Added
- **Service Charge / Tip Field:** Expanded the taxes section to **Taxes & Charges**, adding a 3rd card for **Service / Tip** supporting both **Amount (`৳`)** and **Rate (`%`)**, apportioned proportionally across diners and reflected across totals, breakdown cards, settlement, and exports.
- **Full Bill Receipt Image Export:** Offline HTML5 Canvas generator that renders a 2× Retina PNG receipt showing the header & timestamp, every ordered item and who shared it, Subtotal/VAT/SD/Service/Grand Total, individual diner breakdowns, and settlement details.
- **Receipt Preview Modal:** In-app preview dialog with **Download PNG** and **Share** (via Web Share API when supported).

### Changed
- **Summary Totals Bar:** Expanded to 5 overview metrics (`Subtotal`, `VAT`, `SD`, `Service`, `Total`) with a full-width Grand Total card on mobile.
- **Summary Actions:** Added **Full Bill Receipt** alongside **Copy Summary** in a responsive action grid.

### Preserved
- `index_v3.html` archived to preserve the complete v3 release snapshot.

---

## [v3] - 2026-11-25

### Added
- **Minimum-Transaction Settlement Algorithm:** Unified greedy pairing that solves peer transfers and restaurant change distribution together with the absolute minimum number of transactions.
- **Dedicated Restaurant Change Card:** Clear breakdown showing the total change returned by the restaurant and which individuals collect what amount directly from the restaurant.
- **Settlement Transfers Breakdown:** Plain-language peer transfer instructions (`Person A pays Person B`).
- **Individual Paid Inputs & Live Net Status:** "Paid: ৳ [ ]" input on each person's card with real-time balance status (`+৳ Gets back`, `-৳ Owes`, `✓ Settled`).
- **Offline Support via Service Worker:** Fully functional without internet via `sw.js` (no install prompts or app popups).
- **Network-First Caching Strategy:** Ensures online visitors always receive the latest version immediately while gracefully falling back to cache when offline.
- **Auto-Save Persistence (`localStorage`):** Retains people, items, tax configuration, and paid amounts across refreshes under `splitbill_state_v2`.
- **In-App Reset Confirmation Modal:** Custom editorial modal confirming bill reset, replacing standard browser alert dialogs.
- **Floating Jump-to-Summary Button:** Sticky bottom-right pill showing real-time Grand Total (`Summary · ৳ ... ↓`) that glides directly to the summary section and auto-hides when viewing results.
- **Orphan Item Navigation & Pulse Animation:**
  - Notice alert in the Summary section highlighting unassigned items with one-tap jump buttons.
  - Smoothly centers the orphan card on screen and triggers an amber pulse animation (`highlight-pulse`).
  - Item section header badge displaying live unassigned item count with direct jump action.
- **Copy Summary:** One-tap export to clipboard formatted for sharing via chat or messages, accompanied by a custom toast notification.
- **Vector Favicon:** Vector `favicon.svg` with regular `S` glyph from Instrument Serif and crimson dot.

### Changed
- **Editorial Copy & Tone:** Refined in-app text across all dialogs, settlement notices, and warnings to maintain a dignified publication aesthetic.
- **Label Refinements:** "Food Share" simplified to "Food"; "Copy for WhatsApp" updated to "Copy Summary".
- **Currency Input Formatting:** Fixed Taka symbol (`৳`) padding so typed amounts never overlap the currency symbol.
- **Responsive Layout Polish:** Single-row items layout on desktop (`[Name] [Price] [Delete]`); ergonomic 2-row layout on mobile devices.

### Preserved
- `index_v2.html` archived to preserve the complete v2 release snapshot.

---

## [v2] - 2026-11-03

### Added
- **Mobile Keypad Optimization:** Added `inputmode="decimal"` on all item price, VAT, and SD inputs for instant calculator-style numeric pad on phones.
- **Safari Viewport Zoom Prevention:** Enforced 16px font-size rule on mobile inputs to eliminate iOS screen jumping.
- **Ergonomic Touch Targets:** Enlarged mobile tap areas for person sharing pills (36px min height) and item/person deletion buttons.

### Changed
- **Color System Overhaul:**
  - Introduced **Slate Periwinkle** (`#a5b4fc`) as the secondary accent for active states.
  - Refined person pills to a clean outline style (transparent background with colored border and text).
  - Reserved crimson red (`#e11d48`) strictly for section title dots and the Grand Total.
  - Card share totals switched to Slate Periwinkle to balance the visual hierarchy.
- **VAT & SD Controls:**
  - Switcher labels clarified from `৳ Flat` / `%` to `Amount` and `Rate (%)`.
  - In `Amount` mode, the redundant "Total:" preview line is hidden.
  - In `Rate (%)` mode, shows the computed taka amount preview.
- **Summary Section:**
  - Removed table view and view-switcher toggle; app now standardizes exclusively on responsive cards.
  - Summary header label updated from `FOOD SUBTOTAL` to `SUBTOTAL`.

### Preserved
- `index_v1.html` archived to preserve the initial v1.0 release snapshot.

---

## [v1.0] - 2026-10-27

### Initial Release
- **Core Functionality:**
  - Instant live recalculation on every keystroke/tap (no calculate button needed).
  - Add/remove people with custom inline names (starts with 3 by default, minimum 2).
  - Add/remove line items with item name, price in BDT (৳), and per-person sharing pills with "All" toggle.
  - Proportional tax distribution: VAT and Supplementary Duty (SD) allocated based on each person's food subtotal ratio.
  - Flat amount or percentage modes for VAT and SD.
  - Real-time Summary overview: Subtotal, VAT, SD, and Grand Total.
  - Split cards breakdown showing each person's food share, VAT share, SD share, and total.
- **Design & Architecture:**
  - Single self-contained HTML file (CSS + JS inline, zero frameworks, zero external dependencies).
  - Dark minimalist aesthetic: pure black (`#000000`), hairline borders, Instrument Serif headings, and Plus Jakarta Sans body font.
  - Hosted and deployed on GitHub Pages (`https://ahnafpatwary.github.io/splitbill`).

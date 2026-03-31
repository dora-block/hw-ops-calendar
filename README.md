# HW Ops Key Dates 2026

A key dates dashboard for the Hardware Operations team, tracking NPI build milestones, quarterly financial workflows, holidays, and ops team gates across 2026.

**Live site:** https://blockcell.sqprod.co/sites/hw-ops-calendar/

## Features

### Dual View Modes
- **Key Dates** (default): Event-forward layout showing only days with events, with color-coded cards
- **Calendar**: Full grid layout with multi-day event spanning and lane-based swim lanes (like Google Calendar)

### Scope Toggles
Both view modes support Week, Month, Quarter, and Year scopes.

### 10 NPI Product Lines with Brand-Aligned Colors
| Product | Program | Color |
|---------|---------|-------|
| $Tags | $Tags | Cash App green |
| W3 | Bitkey W3 | Bitcoin orange |
| R2-B4 | Proto R2-B4 | Burnt orange |
| CT1 | Proto CT1 | Amber orange |
| K1 | Kiosk K1 | Square blue |
| X2c | Register X2c | Medium blue |
| T2b | Terminal T2b | Lighter blue |
| T3 | Handheld T3 | Slate blue |
| E1 | Solo Station E1 | Periwinkle |
| R12d | Reader R12d | Dark navy |

### 5 Event Categories (filterable)
1. **Ops Team** (Blue) - Key gate milestones
2. **NPI Builds & PRVs** (Purple base) - Per-product sub-filters
3. **Holidays & CM Closures** (Red) - US holidays
4. **Feedback Cycle** (Teal)
5. **Budget, Cost, Forecast** (Amber) - Quarterly financial workflows

### Event Management
- Add, edit, and delete events via modal
- Conditional project dropdown for NPI events (10 products + custom "Other")
- Multi-day event support with date range badges
- Data persists in browser localStorage

### Navigation
- Prev/Next arrows and "Today" button
- Keyboard arrow keys for quick navigation
- Click any calendar cell for a day popover with full event details
- Click any year-view month to jump to month view

## Tech Stack

Single-file static app (`index.html`). No build step, no dependencies.

- HTML + inline CSS + inline JavaScript
- [Inter](https://fonts.google.com/specimen/Inter) font via Google Fonts
- Dark mode, Linear-inspired design
- Hosted on [Blockcell](https://blockcell.sqprod.co)

## Running Locally

Open `index.html` in a browser. That's it.

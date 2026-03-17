# 📡 Comm Health Tracker

A standalone, browser-based SCADA communication health comparison tool for **GeoSCADA** and **Ignition** networks.

No server. No install. Just open `index.html`.

---

## Features

- **Auto-detects** report type (Ignition vs GeoSCADA) from uploaded file headers
- **Compares** historical and current barometer readings across all devices
- **Classifies** each device into one of 9 health statuses automatically
- **AI Filter Assistant** — type natural language queries to filter the table (e.g. *"show critical and escalating"*, *"tier 3 failed polls"*)
- **Dashboard** — status summary cards, sortable/filterable data table, column picker
- **Visualizations** — bar chart (historical vs current barometer) and pie/donut chart (status distribution)
- **Export** — one-click XLSX export with summary sheet + filtered data sheet
- Supports `.csv`, `.xlsx`, `.xls` uploads

---

## Status Classification

| Status | Condition |
|---|---|
| **Healthy** | Current barometer = 0 |
| **Critical** | Current barometer = 100 |
| **Improving** | Delta is negative (barometer dropped) |
| **Degrading** | Delta is positive, current < 50 |
| **Escalating** | Delta is positive, current ≥ 50 |
| **Stable** | No change in barometer |
| **Lost** | Device present in historical but missing from current |
| **New** | Device present in current but missing from historical |
| **No Data** | Current barometer value is null/missing |

---

## Usage

1. Open `index.html` in any modern browser
2. Upload a **Historical** report (CSV or XLSX)
3. Upload a **Current** report (CSV or XLSX)
4. Click **▶ RUN COMPARISON**
5. Use the sidebar filters, status cards, or AI chat to explore results
6. Export filtered data via **↓ EXPORT XLSX**

---

## AI Filter Assistant

The chat panel uses the **Anthropic Claude API** (`claude-sonnet-4-20250514`) to translate natural language into filters.

> ⚠️ Requires the artifact to be run inside [Claude.ai](https://claude.ai) for the API calls to work. If running standalone, you'll need to add your own Anthropic API key and update the fetch headers in `callAI()`.

Example queries:
- `"show critical meters"`
- `"critical or escalating"`
- `"tier 3 failed polls"` *(Ignition)*
- `"which are improving?"`
- `"worst delta first"`
- `"show all"` *(reset filters)*

---

## File Structure

```
comm-health-tracker/
├── index.html   # Entire app — self-contained single file
└── README.md
```

---

## Supported Report Formats

### Ignition
Required columns: `DeviceName`, `Barometer`, `OpcServer`, `ConnectionString`, `Channel`, `schedule`

### GeoSCADA
Required columns: `Device`, `Barometer`, `Station`, `Connect String`, `Network`, `Schedule`

---

## Built With

- [React 18](https://react.cdn.org) (via CDN, no build step)
- [SheetJS / xlsx](https://sheetjs.com) — file parsing and XLSX export
- [Anthropic Claude API](https://docs.anthropic.com) — AI filter assistant

---

## Development

Since this is a single-file app with no build tooling, editing is straightforward:

```bash
git clone https://github.com/YOUR_USERNAME/comm-health-tracker.git
cd comm-health-tracker
# Open index.html in your browser or use a local server:
npx serve .
```

---

*Built for WIPRO SCADA Operations.*

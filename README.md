# Cursor Token Usage Viewer

Single-page HTML tool for analyzing Cursor Cloud Agent token usage from CSV billing exports. Upload a CSV, filter by date and model, and get a breakdown of token consumption across models.

## Features

- **File upload** — load your Cursor Cloud Agent usage CSV directly in the browser
- **Date range filter** — narrow down to a specific period
- **Model filter** — toggle individual models on/off with a select-all option
- **Summary cards** — total tokens, input, cache read, output, and event count at a glance
- **Horizontal bar chart** — token usage by model, sorted descending
- **Detail table** — sortable, paginated event list with 25/50/100/all rows per page

## Usage

Open `token-usage.html` in any browser and upload a CSV exported from Cursor Cloud Agent billing. No server or build step required — just a single HTML file with Papa Parse loaded from CDN.

## CSV Format

Expects the standard Cursor Cloud Agent billing export with these columns:

```
Date,Model,Input (w/o Cache Write),Cache Read,Output Tokens,Total Tokens
```

## Tech

- Vanilla HTML/CSS/JS — no framework, no build step
- [Papa Parse](https://github.com/mozilla/PapaParse) (CDN) for CSV parsing
- Dark theme, ~20KB total

# Offline Weekly Report Demo

## What This Demo Is
This is a **single-file, fully front-end, offline weekly-report product demo** built for product-management scenario evaluation.

It simulates a real operations analysis workflow:
- Upload local Excel data
- Select analysis view and metrics
- Auto-calculate local statistics
- Render interactive charts
- Auto-generate weekly report copy

No backend, no API calls, no AI service integration. All processing is done in-browser.

## Why This Demo Matters
This demo reflects core PM capabilities in one product:
- Data-structure understanding for real business tables
- Flexible analysis perspectives for different decision scenarios
- Clear information output (metrics + charts + narrative)
- Practical delivery quality (offline, easy to run, easy to review)

## Core Features
- Local Excel parsing (`xlsx.js`)
- Multi-metric checkbox selection
- Four analysis modes:
  - Metrics across all periods (ignore lifecycle)
  - Lifecycle split within one selected period
  - Metrics across all lifecycles (ignore period)
  - Period trend within one selected lifecycle
- Trend chart with **dual y-axes**:
  - Left: numeric indicators
  - Right: percentage indicators
- Chart metric visibility control (show/hide by checkbox)
- Auto weekly-report text generation
- One-click copy for report text
- One-click chart PNG download

## Tech Stack
- HTML
- CSS
- JavaScript
- ECharts
- xlsx.js

## How to Run
1. Open `index.html` directly in browser.
2. Upload sample data: `sample_weekly_report_detail.xlsx`.
3. Choose analysis mode and metrics.
4. Click `计算并生成周报`.

## Sample Data
- `sample_weekly_report_detail.xlsx` (active sample)
- `sample_weekly_report_detail.csv` (csv version)

## Notes for Reviewers
This is intentionally built as a **lightweight demo artifact** for fast review and interaction.
The product focus is on **analysis flexibility + output clarity + offline usability**.

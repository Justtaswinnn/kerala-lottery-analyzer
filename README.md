# Kerala Lottery Analyzer 🎰

A beautiful **paper-themed** statistical analysis tool for Kerala State Lottery results — hosted as a fully static single-page app.

🔗 **[Live Demo →](https://justtaswinnn.github.io/kerala-lottery-analyzer/)**

---

## Features

- 📄 **PDF Upload** — drop official Kerala lottery result PDFs; 6-digit winning numbers are extracted automatically (client-side, using PDF.js)
- ✏ **Manual Entry** — add results one-by-one or bulk-paste CSV / raw numbers
- 📋 **Record Management** — search, delete, and export your data as CSV
- 📊 **Statistical Analysis**
  - Digit frequency chart (0–9)
  - Draws per year trend line
  - Per-position digit analysis (6 positions)
  - Hot & Cold number detection (12-month window)
- 🎯 **10 Predicted Numbers** with Win Score %, ranked by 4 methods:
  - Pure Frequency
  - Due Number Theory
  - Pattern Recognition
  - Composite (default)
- 🗂 **8 Kerala Lotteries** supported: Karunya, Nirmal, Win-Win, Sthree Sakthi, Akshaya, Pournami, Karunya Plus, Fifty-Fifty
- 💾 Falls back to realistic sample data when no real data is uploaded

## Usage

1. Open `index.html` in any modern browser — **no server needed**.
2. Upload result PDFs from [keralalotteries.net](https://keralalotteries.net) (optional).
3. Choose your lottery type, period, and prediction method.
4. Click **Generate Report**.

## Disclaimer

Lottery draws are independent random events. This tool identifies historical statistical patterns only and does **not** guarantee future outcomes. Win scores are relative confidence values derived from multi-factor statistical models.

## Tech Stack

- Vanilla HTML / CSS / JavaScript
- [Chart.js](https://www.chartjs.org/) — charts
- [PDF.js](https://mozilla.github.io/pdf.js/) — PDF parsing
- Google Fonts — Playfair Display, IM Fell English, Special Elite, Courier Prime

## License

MIT

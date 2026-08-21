# Tech Trackers

Two standalone HTML dashboards that pull live news from public RSS feeds. No build step, no dependencies, just open the file in a browser.

## Trackers

### `ai.html` - AI Tracker
AI company and industry news, pulled from:
- TechCrunch AI
- VentureBeat AI
- MIT Technology Review AI
- Ars Technica AI
- Wired AI

### `biotech.html` - BioTech Tracker
Dutch and global biotech news, pulled from:
- Labiotech.eu
- GEN News
- BioPharma Dive
- STAT News

## How it works

Each tracker fetches its RSS feeds client-side via [rss2json.com](https://rss2json.com), with a CORS proxy fallback if that fails. Everything runs in the browser, no server or API key required.

## Usage

Open `ai.html` or `biotech.html` directly in a browser, or serve them with any static file host (e.g. GitHub Pages).

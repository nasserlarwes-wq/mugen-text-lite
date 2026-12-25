# M.U.G.E.N Text Lite v3.0

A lightweight, mobile-first text-based M.U.G.E.N fighting simulator with a modern dark UI, offline + AI Judge hybrid engine, featured challenges, and `.html` / `.txt` / `.def` / `.json` fighter file import.

## What's New in v3.0
- Full English UI (`LTR`) with a sleek modern cyber-dark glass aesthetic.
- **File Import**: Upload `.html`, `.htm`, `.txt`, `.md`, `.def`, `.cns`, or `.json` files straight from your phone. HTML markup is automatically stripped to clean lore & abilities text.
- **6 Featured Challenges**: David vs. Goliath, Speed vs. Iron Wall, Flame vs. Time, Short Circuit, Blink & You Lose, and M.U.G.E.N Classic Finale.
- **Remote Sync (`roster.json` & `version.json`)** + optional **AI Judge Mode** via Gemini API or Cloudflare Worker (`worker.js`).

## Updating on GitHub Pages
Upload `index.html`, `roster.json`, `version.json`, `sw.js`, `manifest.json`, `icon-192.png`, and `icon-512.png` to the root of your repository and commit. `sw.js` (`mugen-text-lite-v3`) will automatically refresh installed phones.

# CineSpotle (`CineMovies-v2`)

**CineSpotle** is a daily movie, TV series, and anime guessing game powered by live TMDB metadata and optional Google AI Search enrichment. Identify the mystery title within 10 guesses using color-coded attribute cards, directional numeric clues, cross-role cast highlights, and unlockable hints.

**Live App:** [https://cinemovies-v2.pages.dev](https://cinemovies-v2.pages.dev)

---

## Features

- **10-Guess Mystery Gameplay:** Search any movie, TV series, or anime with live autocomplete. Each guess adds an attribute card (newest first) alongside a 10-segment quick-scroll progress bar.
- **Format & Industry Filters:** Narrow rounds by Format (`All`, `Movies`, `TV Series`, `Anime`) and Industry/Region (`All Industries`, `Hollywood`, `Bollywood`, `Kannada`, `Tamil`, `Telugu`, `Pan India`, `Rest of the World`).
- **Color-Coded Feedback & Cast Matching:**
  - **Neon Emerald:** Exact attribute match.
  - **Neon Amber:** Close numeric value (within 3 years, 0.5 IMDb, 0.3 Letterboxd, or 30% box office) or a **cross-role cast match** (guessed Lead Actor appears in the target's Supporting Cast, or vice versa).
  - **Directional Arrows (`↑` / `↓`):** Indicate whether the target's year, ratings, or box office are higher or lower.
- **Unlockable Hints (After 5 Tries):** Choose up to 3 of 5 clue categories—Tagline/Quote, Lead Actor's Other Works, Director's Other Works, 3–5 Word Essence, and Production Company & Distributor.
- **Multiple Modes & Hub Drawer:**
  - **Daily Mystery** & **New Mystery** (unlimited random rounds).
  - **Rewatch Archive:** Replay 50 past daily mysteries (`#93`–`#142`).
  - **Create Challenge:** Pick any title, add an optional note, and share a custom `#challenge=...` URL with friends.
  - **Leaderboard & Stats:** Local session stats (games played, win rate, current streak, best streak) plus spoiler-free emoji grid sharing (`🟩` / `🟨` / `⬛`).
- **Tile Studio & Project Exporter:** Customize, reorder, resize, or add from 26+ preset attribute tiles (Rotten Tomatoes, Metacritic, Budget, ROI, Composer, Cinematographer, Streaming/Network, Franchise, and more), and export separated `index.html`, `styles.css`, `tiles-config.js`, and `app.js` files.
- **Themes, Accents & Fonts:** 7 color themes (`Neon High`, `Midnight Slate`, `Pure Obsidian`, `Abyssal Carbon`, `Shadow Eclipse`, `Velvet Cinema`, `Matinee Ivory`), 6 accent colors, 4 font pairings, and toggles for Neon High Glow Overdrive, Ambient Spotlight, and Cursor Aura/Stardust.
- **Keyboard Shortcuts:** `/` to focus search, `↑` / `↓` + `Enter` to select from autocomplete, and `Escape` to close modals or dropdowns.

---

## Mobile & Phone Compatibility

- **Responsive Phone Layouts (360px–430px+):** Adapts cleanly to narrow screens with a 6-column mobile tile grid (scaling to 12 columns on larger screens), compact header controls (hiding the brand icon at `<= 440px`), viewport-clamped dropdowns/popovers/toasts, and expanded touch targets with `touch-action: manipulation`.
- **Safe-Area Insets:** Supports notched and gesture-bar devices via `viewport-fit=cover` and `env(safe-area-inset-*)` padding across the header, main stage, slide-out drawer, modals, and toast notifications.
- **Virtual Keyboard & Viewport Stability:** Uses `interactive-widget=overlays-content`, a width-locked `--stable-vh` controller that ignores height-only resize events (preventing layout and canvas jumps when the mobile keyboard or browser bar toggles), `16px` input/select/textarea font sizing to prevent iOS Safari auto-zoom, contained modal scrolling, and automatic scroll-position restoration on input blur.

---

## Tech Stack

- **Frontend:** Single-file static web app (`index.html`) built with HTML5, CSS3 custom properties, Tailwind CSS (CDN), Google Fonts, Canvas 2D ambient starfield/stardust, and Vanilla JavaScript (`localStorage` persistence).
- **Data Sources:** TMDB v3 REST API (configurable in Settings) and optional Gemini Search grounding.
- **Hosting:** Cloudflare Pages ([https://cinemovies-v2.pages.dev](https://cinemovies-v2.pages.dev)).

---

## Run Locally

No build step is required.

1. Open `index.html` directly in a browser, or serve the folder with any static server:
   ```bash
   python -m http.server 8080
   ```
2. Visit `http://localhost:8080` in your browser.
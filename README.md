# SoundSoul — Music Personality Analyzer

> A Spotify-connected personality profiler that turns listening habits into shareable archetypes, genre DNA charts, mood spectrums, and music alter egos.

**[→ Live Demo](https://your-username.github.io/soundsoul)** · **[→ Loom Walkthrough](https://loom.com/share/YOUR_LOOM_ID)**

![SoundSoul Screenshot](./screenshots/04-results-full.png)

---

## What it does

Connect your Spotify account (or try the instant demo) and get:

- **Listening Archetype** — one of 8 personality types classified by a composite audio feature scoring algorithm
- **Genre DNA** — donut chart of your top genres extracted from artist tags
- **Mood Spectrum** — 5 animated bars from Spotify's audio feature API (valence, energy, danceability, acousticness, instrumentalness)
- **Music Alter Ego** — a persona card unique to your archetype ("The Midnight Architect", "The Storm Generator", etc.)
- **Personality Read** — psychology-flavored breakdown of what your taste says about you
- **Share** — one-tap image export (PNG) + copy pre-formatted caption

---

## The 8 Archetypes

| Archetype | Signal | Color |
|---|---|---|
| 🌙 Night Drifter | Low valence + low energy | `#a78bfa` |
| ⚡ Energy Seeker | High energy + high danceability | `#f97316` |
| 🎨 Indie Curator | High acousticness + low popularity | `#38bdf8` |
| 🌊 Mood Surfer | High valence range (emotional span) | `#4ade80` |
| 🔮 Deep Diver | Low genre diversity + high repeat rate | `#c084fc` |
| 🎭 Eclectic Soul | High genre diversity | `#fb923c` |
| 🏆 Trend Oracle | High artist popularity average | `#facc15` |
| 💎 Nostalgist | High acousticness + warm valence + low energy | `#f43f5e` |

---

## How the algorithm works

Each archetype competes with a **composite score** — not a simple if/else:

```javascript
// For each archetype:
score = booleanConditionMatch ? 1 : 0
      + continuousFeatureContributions  // weighted per archetype

// Example — Night Drifter:
score += (1 - data.valence) * 0.5 + (1 - data.energy) * 0.3

// Winner = highest composite score
```

This means users near archetype boundaries get nuanced, accurate results rather than arbitrary cutoffs.

---

## Stack

- **Vanilla HTML/CSS/JS** — single file, zero build step
- **Spotify Web API** — implicit grant OAuth, no backend
- **Chart.js** (CDN) — genre DNA donut chart
- **html2canvas** (CDN) — PNG image export
- **Google Fonts** — Syne, DM Mono, DM Sans

---

## Running locally

```bash
# Clone the repo
git clone https://github.com/your-username/soundsoul
cd soundsoul

# Open directly — no build step needed
open index.html

# OR serve locally (needed for OAuth redirect)
npx serve . -p 3000
# → Add http://localhost:3000/index.html as redirect URI in Spotify Dashboard
```

**To use with real Spotify data:**
1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard)
2. Create an app → add your page URL as a Redirect URI
3. Copy your Client ID → paste into the app when prompted

Or just click **"✦ Try demo"** — no setup needed.

---

## File structure

```
soundsoul/
├── index.html              # Full app (single file)
├── README.md
├── REFLECTION.md
├── screenshots/
│   ├── 01-landing.png
│   ├── 02-oauth-setup.png
│   ├── 03-loading.png
│   ├── 04-results-full.png
│   ├── 05-mood-spectrum.png
│   ├── 06-genre-dna.png
│   ├── 07-alter-ego.png
│   ├── 08-top-artists.png
│   ├── 09-personality-read.png
│   ├── 10-share-buttons.png
│   ├── 11-demo-energy-seeker.png
│   ├── 12-demo-eclectic-soul.png
│   ├── 13-exported-card.png
│   └── 14-mobile-view.png
└── ai-logs/
    ├── session-01-initial-build.md
    └── session-02-iteration.md
```

---

## AI Development

This project was built with Claude Sonnet 4.6. Full prompt/response logs in [`/ai-logs`](./ai-logs/).

Key AI-assisted decisions:
- Composite archetype scoring system (vs simple threshold rules)
- Data-driven config architecture (ARCHETYPES, ALTER_EGOS, PERSONALITY_READS as parallel objects)
- RAF + setTimeout two-frame delay for CSS transition animations
- Module-level Chart.js instance pattern for destroy/recreate

---

## Known limitations

- **Image export**: Spotify CDN images (artist photos, user avatar) don't render in html2canvas due to CORS. Text, charts, and CSS render correctly. Fix: Puppeteer/Playwright server-side screenshot.
- **Audio features API**: Spotify deprecated this endpoint for new apps in late 2024. Works for existing app credentials; new apps may need to use track analysis instead.

---

*Built for the Spotify-Wrapped Style Analyzer challenge · May 2025*

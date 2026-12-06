# Gridwork

An infinite-grid social panel demo. Single-file HTML/JS — open `gridwork.html` in a browser, no build step.

## What it is

A canvas-rendered infinite grid where each cell is a user's "panel." Built as a UI/UX demo for a social-networking concept that blends a spatial map view with a TikTok/Instagram-style feed.

## Features

**Map view** — the grid
- Pan (drag) and infinite zoom (scroll / `+` / `-`) without moving your own panel
- ~4,000 generated neighbour panels with varied clustering and density (seeded, deterministic)
- 1×1 / 2×1 / 1×2 panel shapes
- Double-click any panel to open a fullscreen focus view (solid colour + comments)
- `Home` recenteres on your panel

**Posts view** — the feed
- Top tab bar switches between `▦ Map` and `☰ Posts`
- Scrollable, card-based feed of every panel (Instagram/TikTok-style)
- Like, comment, and "take me to this panel" actions per card
- Click a hashtag pill on a card to filter the feed by that tag

**Tags & search**
- 258 real-world hashtags/subreddits, 1–5 random tags per panel
- Click a tag to enter tag mode: zooms out, rings every panel with that tag, `Next ▸` flies to the closest one
- Top-left search with autocomplete (post counts) — `Enter` commits the literal input
- Non-matching panels dim out during tag/search mode
- Followed tags are tracked (profile display planned)

## Tech

Vanilla JS + Canvas 2D. No dependencies, no build tools, no server. Everything lives in `gridwork.html`.

## Videos

Every clip is a file in the repository root, on disk next to `gridwork.html`. Paths below are from that root. Five clips are over GitHub's 100 MB limit, so git stores a pointer and the file itself stays local, uploaded through Git LFS (`.gitattributes`). The other twenty are ordinary files in git.

### Local copies (Git LFS)

| Path | Size |
|---|---|
| `videoplayback.mp4` | 203.3 MB |
| `videoplayback12.mp4` | 116.9 MB |
| `videoplayback15.mp4` | 243.2 MB |
| `videoplayback20.mp4` | 172.8 MB |
| `videoplayback24.mp4` | 189.4 MB |

### In git

| Path | Size |
|---|---|
| `videoplayback1.mp4` | 6.3 MB |
| `videoplayback2.mp4` | 5.4 MB |
| `videoplayback3.mp4` | 4.2 MB |
| `videoplayback4.mp4` | 4.3 MB |
| `videoplayback5.mp4` | 3.9 MB |
| `videoplayback6.mp4` | 4.1 MB |
| `videoplayback7.mp4` | 3.6 MB |
| `videoplayback8.mp4` | 1.3 MB |
| `videoplayback9.mp4` | 5.3 MB |
| `videoplayback10.mp4` | 4.2 MB |
| `videoplayback11.mp4` | 4.3 MB |
| `videoplayback13.mp4` | 72.5 MB |
| `videoplayback14.mp4` | 1.1 MB |
| `videoplayback16.mp4` | 26.1 MB |
| `videoplayback17.mp4` | 75.6 MB |
| `videoplayback18.mp4` | 50.8 MB |
| `videoplayback19.mp4` | 44.9 MB |
| `videoplayback21.mp4` | 14.6 MB |
| `videoplayback22.mp4` | 12.2 MB |
| `videoplayback23.mp4` | 81.4 MB |

## Repo

Public. https://github.com/aytaoLimited/panels

Versioning follows `VERSION` (semantic versioning): MAJOR.MINOR.PATCH. New features bump MINOR, fixes/internal changes bump PATCH, breaking changes bump MAJOR.

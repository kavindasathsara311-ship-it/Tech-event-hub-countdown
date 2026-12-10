# Tech Event Hub — Launch Countdown

A single-page, zero-dependency "coming soon" countdown website for **Tech Event Hub** — a platform for discovering and sharing conferences, meetups, workshops, and hackathons.

Built as a self-contained `index.html` with inline CSS and JavaScript for instant loading on any static host.

## Features

- **Calendar Page-Flip Countdown**: Split-flap 3D turning page animation for **Days**, **Hours**, **Minutes**, and **Seconds** using `tabular-nums` to prevent layout jitter.
- **Automatic Launch Switch**: Transitions automatically to `"We're live. Welcome to Tech Event Hub."` when the target timestamp reaches zero (including immediately on load if the launch time has already passed).
- **Single-Variable Configuration**: Change the launch date and timezone in one `LAUNCH_DATE` ISO 8601 constant at the top of the `<script>` block; both the countdown and the displayed launch text update automatically.
- **Responsive Single-Row Layout**: All four countdown cards stay aligned in a single row on both phones and desktops.
- **Accessible & Motion-Aware**: High-contrast dark palette, visible `:focus-visible` outlines, skip-to-content link, `aria-live="polite"` launch announcement, and full `prefers-reduced-motion` support.

## Project Structure

```text
.
├── index.html   # Complete self-contained countdown page (HTML, inline CSS, inline JS)
└── README.md    # Project documentation
```

## Configuration

Open `index.html` and update the `LAUNCH_DATE` constant at the top of the `<script>` tag:

```js
// Change this single ISO 8601 date and timezone string to update the launch target.
const LAUNCH_DATE = "2026-12-20T00:00:00+05:30";
```

- Supported formats include any valid ISO 8601 timestamp with a UTC offset (e.g., `+05:30`, `-08:00`, or `Z`).
- Updating `LAUNCH_DATE` automatically updates the `"Launching <Day> <Month>."` headline line and the full launch date/time label below the clock.

## Design Tokens

| Role | Value |
| :--- | :--- |
| Page background | `#0B0B0C` |
| Surface / card | `#141210` |
| Gold (primary) | `#C9A063` |
| Light gold / cream | `#EBCB94` |
| Headline white | `#FFFFFF` |
| Body text | `#C9C4BC` |
| Muted text | `#9A9690` |
| Gold border | `rgba(201, 160, 99, 0.30)` |
| Gold glow | `rgba(201, 160, 99, 0.15)` |
| Typeface | `Bricolage Grotesque` (system sans-serif fallback) |

## Deployment

No build step is required:

1. **Preview locally**: Open `index.html` directly in your browser or serve the folder with any static server.
2. **Deploy anywhere**: Upload `index.html` to GitHub Pages, Cloudflare Pages, Netlify, Vercel, or any standard web server.

# GATE·AI — CCTV Gate Attendance System

Browser-based face recognition attendance system. **No server, no Python, no installs.**

## Deploy on Vercel (30 seconds)

```bash
# Option A — CLI
npx vercel           # from the gateai/ folder

# Option B — GitHub
# Push this folder to a GitHub repo, then import at vercel.com/new
```

That's it. Vercel serves HTTPS automatically, so camera access works.

## Local Development

Open `index.html` from `localhost` (camera needs HTTPS or localhost):

```bash
npx serve .          # or: python -m http.server 3000
```

## Stack

| Layer | Technology |
|-------|-----------|
| Face detection | face-api.js (TinyFaceDetector, TF.js) |
| Face recognition | ArcFace 128-dim descriptors |
| Storage | IndexedDB (browser-local, persists across sessions) |
| Excel export | SheetJS (client-side .xlsx generation) |
| Fonts | IBM Plex Mono + Syne (Google Fonts) |
| Framework | None — vanilla JS + HTML |

## First-Time Load

On first load, ~7MB of face model weights are downloaded from CDN and cached by the browser. Subsequent loads are instant.

## Features

- **Gate Monitor** — Live camera feed with virtual crossing line. Tracks faces across the line and logs IN/OUT events automatically.
- **Register Employee** — Multi-angle face capture (5 angles) or single photo upload. More angles = better accuracy.
- **Employee Database** — View, manage, and remove registered persons.
- **In/Out Logs** — Full event history, daily summary, and one-click Excel export.
- **Settings** — Tune recognition threshold, event cooldown, and detection input size.

## Configuration Tips

- **Recognition Threshold** (default 0.50): Lower = stricter matching, fewer false positives. Range 0.35–0.70.
- **Gate Cooldown** (default 20s): Prevents duplicate events for the same crossing.
- **Detection Input** (default 320px): Higher = more accurate but slower; lower = faster.
- Register each person with **3–5 angles** for best gate accuracy.
- All data is stored in **your browser's IndexedDB** — use the Excel export to back up regularly.

## Files

```
gateai/
├── index.html     ← complete application (single file)
└── vercel.json    ← Vercel deployment config
```

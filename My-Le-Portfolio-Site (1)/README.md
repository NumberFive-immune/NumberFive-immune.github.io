# My Le's Portfolio — Site Structure

## What changed

### 1. Homepage (`index.html`)
All 5 project buttons were changed from external absolute links with `target="_blank"` to **relative, same-tab links**:

| Project | Old | New |
|---|---|---|
| NASA ORBIT | `https://numberfive-immune.github.io/NASA-Orbit/#` (new tab) | `./nasa-orbit/` (same tab) |
| AI-Powered Computer Vision | `https://numberfive-immune.github.io/Computer-Vision-Fatigue-Test-/` (new tab) | `./computer-vision/` (same tab) |
| RIDER (IEEE × Caltrans) | `https://numberfive-immune.github.io/RIDER/` (new tab) | `./ride/` (same tab) |
| Real-Time Gesture Control | `https://numberfive-immune.github.io/Hand-Gesture/#what-the-system-does` (new tab) | `./gesture-control/#what-the-system-does` (same tab) |
| Remote Hydraulic Lift | `https://numberfive-immune.github.io/RIO/#` (new tab) | `./hydraulic-lift/` (same tab) |

`target="_blank"` and `rel="noopener noreferrer"` were removed from all five, so they now navigate in the same tab and the browser Back button returns to the homepage, as requested.

### 2. Project subpages
Each subpage got a **"← Back to Portfolio"** link added next to its existing "Back to top" link in the footer, linking to `../` (the homepage one level up). This wasn't strictly required — the browser Back button already returns to the homepage on its own — but it gives visitors an explicit way back without relying on the browser's history.

### 3. JavaScript / `window.open` audit
None of these pages use any JavaScript (no `<script>` tags at all — they're static HTML/CSS). So there was no `window.open(url, "_blank")` to convert to `window.location.href`. Nothing needed changing here.

### 4. External links left untouched (correctly)
These still open in a new tab, since they're genuinely external:
- "Click Here to view Video" (YouTube) and "Click Here to view Technical Paper" (Adobe) on the NASA ORBIT page
- "Click Here to View PROJECT VIDEO" (YouTube) on the Gesture Control page

### 5. New card: ONEIROS (NASA Space Apps Challenge 2026)
Added as the sixth project card at the bottom of the homepage. It links to https://oneiros.health/, which is an outside website, so it opens in a new tab (`target="_blank"` with `rel="noopener noreferrer"`). To make it open in the same tab like the others, delete those two attributes from that one link. The card thumbnail is the One Humanity / ONEIROS team logo, shown in a dark 4:3 frame so the circular emblem isn't cropped.

### 6. New card: I-405 Bridge Vertical Clearance Scanning (Geospatial / CAD)
Added as the seventh card at the bottom of the homepage. It links to a new detail page, `./i-405-bridge-clearance/`, which opens in the same tab and has a "Back to Portfolio" link. The text comes from your LinkedIn project entry. Note: the headline says "$90K–$248K" while the description says "over $248,000", so you may want to make those match.

### 7. New card: Featured in Forbes / IEEE Worldcon 2026 Student Challenge Winner
Added as the eighth card at the bottom of the homepage. It links to `./memory-cartographer/` (same tab), which shows your description and the full Memory Cartographer poster. The "READ THE FORBES ARTICLE" button on that page goes to the Forbes article and opens in a new tab because it's an outside site.

### 8. New card: Featured in Voice of OC (NASA ORBIT Challenge & Team MEKAH)
Added as the ninth card at the bottom of the homepage. It links to `./voice-of-oc/` (same tab), which has your description and a "READ THE VOICE OF OC ARTICLE" button that goes to the article and opens in a new tab. The thumbnail uses the Voice of OC logo and headline only, not the article's photo.

## Folder structure

```
/
├── index.html              ← homepage
├── nasa-orbit/
│   └── index.html          ← Project THRESHOLD write-up (the NASA ORBIT project)
├── computer-vision/
│   └── index.html          ← placeholder — not yet built, see note below
├── i-405-bridge-clearance/
│   └── index.html          ← I-405 vertical clearance scanning write-up
├── memory-cartographer/
│   └── index.html          ← Memory Cartographer / Forbes feature
├── voice-of-oc/
│   └── index.html          ← Voice of OC feature
├── ride/
│   └── index.html          ← placeholder — not yet built, see note below
├── gesture-control/
│   └── index.html          ← Real-Time Gesture Control write-up
└── hydraulic-lift/
    └── index.html          ← Remote Hydraulic Lift write-up
```

Each page is a single self-contained `index.html` with all its images embedded directly in the file (no separate `/css`, `/js`, or `/assets` folders needed) — this keeps every page independently robust on GitHub Pages with nothing that can go missing.

## ⚠️ Two pages are still placeholders

I've only ever built full project write-ups for **NASA ORBIT** (nasa-orbit/), **Gesture Control** (gesture-control/), and **Hydraulic Lift** (hydraulic-lift/). I never received a design or content for:
- **AI-Powered Computer Vision** (`computer-vision/`)
- **RIDER (IEEE × Caltrans)** (`ride/`)

So those two folders currently contain a simple "page coming soon" placeholder with a working back link, just so the homepage buttons don't 404. Send me the Figma design (or even just the content/photos) for either of those whenever you're ready and I'll build the full page the same way as the others.

## Publishing to GitHub Pages

1. Create (or reuse) your repo — if named exactly `<your-username>.github.io`, it serves at the root domain automatically.
2. Upload this entire folder structure (all 6 folders/files) to the repo root, preserving the folder names exactly.
3. Commit.
4. **Settings → Pages** → Source: `Deploy from a branch`, branch `main`, folder `/ (root)` → Save.
5. Test the flow: homepage → click a project → same tab navigates to the project page → press browser Back → returns to homepage.

## Homepage redesign + contact (latest)
- index.html restyled: dark technical theme, hero section, 2-column project grid, Press section, sticky nav, Contact section (email, phone, LinkedIn, GitHub).
- Project links and same-tab behavior unchanged. LinkedIn/GitHub open in a new tab.
- Detail pages (nasa-orbit, gesture-control, etc.) still use the earlier light style.
- Fonts (Inter, JetBrains Mono) load from Google Fonts with system-font fallbacks.

## Latest
- Oneiros card now shows the NASA International Space Apps Challenge logo.
- All project pages use the same dark theme as the homepage.
- IMPORTANT: open the site from the unzipped folder (or GitHub Pages). Opening only index.html in a preview pane cannot follow project links, so the project pages look blank.
- Computer Vision and RIDER are still "coming soon" placeholders until their content is added.

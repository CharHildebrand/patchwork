# AI-First SAP Testing with Praman — Presentation

20-minute talk (+ 10 min Q&A) for a mixed technical/management audience, built
from the presentation plan. Self-contained [reveal.js](https://revealjs.com)
deck — no build step.

## How to use

- **Present:** open `index.html` in a browser (reveal.js loads from CDN, so the
  first load needs internet; for offline venues see below). Press `F` for
  fullscreen.
- **Speaker view:** press `S` — every slide carries the full talk track, timing
  budget, layer-switching cues (VP ↔ tech), and cut lines from the plan as
  speaker notes.
- **Export to PDF:** open `index.html?print-pdf` in Chrome → Print → Save as PDF.
- **Offline venue:** download the four CDN files referenced in `<head>`/`<script>`
  (reveal.css, theme, reveal.js, notes plugin) next to the deck and update the
  paths — do this as part of the venue tech check.

## Deck structure

| Slides | Content | Timing |
|---|---|---|
| 1 | Title | 0:00 |
| 2 | Origin story (hook) | 0:00–1:30 |
| 3 | The pain: SAP testing today | 1:30–4:00 |
| 4 | Why UI5 defeats generic automation | 4:00–5:30 |
| 5 | The shift: Planner → Generator → Healer | 5:30–7:30 |
| 6 (+ vertical) | Demo holding slide + beat sheet | 7:30–14:30 |
| 7 | Business case: five value levers | 14:30–17:00 |
| 8 | ROI worked example | 17:00–18:30 |
| 9 | Adoption maturity (honest scope) | ~18:30, 40s |
| 10 | Close: pilot call to action | 18:30–20:00 |
| A1–A4 | Appendix: full ROI calc · architecture · tool comparison · security (Q&A defense only) | — |
| Last | One-line story arc (presenter memory aid) | — |

The demo beat sheet is a **vertical slide** under the demo holding slide
(press `↓`) — presenter reference and recording fallback, normally skipped.

## Open items before delivery (from the plan — placeholders are marked in the deck)

1. **Title slide:** fill in name/role; **close slide:** fill in repo URL and contact.
2. **Slide 2:** insert a real anonymized project anecdote + broken-test-report
   screenshot; confirm with Mahesh how the authorship story is played.
3. **ROI (slide 8 / appendix A1):** the ~70% headline (280 PD → 72 PD) is computed
   from the plan's placeholder assumptions (1 PD/test manual, 80% creation
   reduction, 40% annual maintenance rate, 60% maintenance reduction). Validate
   with at least one real project data point before external use.
4. **Demo:** choose and rehearse the actual Fiori app + SAP system; pre-stage the
   Healer break; record the chaptered fallback video to local disk; verify venue
   network/VPN and screen resolution.
5. **Language:** decide German vs. English delivery and translate slides if needed.

## Run-over cut lines (in order)

1. Demo Beat 3 (code walkthrough): 90s → 30s
2. Slide 4 (UI5 vs generic): one sentence instead of a slide
3. ROI: headline number only, point to appendix

**Never cut:** origin story · self-healing demo moment · ROI headline number.

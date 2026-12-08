# Qissa Khwani Night Bazaar

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/qissa-khwani-night-bazaar

Z-Coder (@codedailyML) used one Step 5 run in Claude Code (high effort, about 29.7k output tokens, 38 minutes, no "continue") to build a cinematic 3D website of Qissa Khwani, the old storytellers' bazaar in Peshawar, at night — lanterns, chai steam, textile stalls, and the whole street in a single HTML file with no pre-made 3D assets. After writing the page, the model opened it in headless Chrome, tested scroll, free-fly, and mobile, then cleaned up its test files. Source: https://x.com/codedailyML/status/2127819363910832256

| | |
|---|---|
| Model | [Step 5](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Tags | Three.js |
| Author | [@codedailyML](https://x.com/codedailyML) |
| Original post | 49k views · 147 likes · 44 reposts · 12 replies (as of 2026-12-07) |

## Prompt

```text
SCENE
- A narrow bazaar street at night: two rows of 3-4 storey old buildings with wooden jharokha balconies, carved arches, shutters and hanging cloth awnings.
- Hundreds of glowing hanging lanterns (warm amber, a few teal/red) using instancing, gently swaying.
- Shop fronts: a chai stall with steaming kettles (particle steam), a spice stall with coloured piles, a textile shop with hanging fabrics that move slightly.
- Soft fog, warm bloom on lights, a deep blue night sky with stars and a crescent moon.
- Ambient life: small glowing particles (dust/embers) drifting in the air.
SCROLL EXPERIENCE (camera follows a smooth spline as the user scrolls)
1. Hero: camera high above the rooftops, title "Qissa Khwani" fades in with subtitle "The Storytellers' Bazaar".
2. Descend into the street entrance through an arch. Text card: "For centuries, travellers on the road to the Khyber stopped here to trade stories."
3. Glide past the chai stall, camera slows, steam rises. Text: "Stories were traded over chai."
4. Pass the spice and textile stalls, lanterns brighten. Text: "Every shop, a chapter."
5. Finale: camera rises up to look down the whole glowing street. Text: "Built with one prompt." + small credit line "Made with Step 5".
- Text cards are HTML overlays with elegant serif typography, fading in/out per section.
- Scrolling backwards reverses everything smoothly.
POLISH
- Smooth damped camera motion, no jitter.
- A thin progress bar showing scroll position.
- A "Free fly" toggle button that switches to mouse orbit control of the street.
- Responsive: works on desktop and mobile widths.
- Target 60fps on a mid-range laptop: use instancing, limit lights, keep draw calls low.
ACCEPTANCE CHECKLIST (test your own output before you finish)
- [ ] index.html opens directly in Chrome with no console errors
- [ ] all 5 scroll sections trigger in order, forwards and backwards
- [ ] lanterns, steam and fabric animations all run
- [ ] free-fly toggle works and can be switched back to scroll mode
- [ ] no external assets requested except Three.js
- [ ] start a local server, open the page, and fix anything that fails
When done, give me a short summary of what you built and any trade-offs.
```

## Output

**Settings:** reasoning effort high

[![Qissa Khwani Night Bazaar — play on EvalCases](https://files.evalcases.com/cases/qissa-khwani-night-bazaar/x-image-cd0ac339d2bc.jpg)](https://www.evalcases.com/cases/qissa-khwani-night-bazaar)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/qissa-khwani-night-bazaar) · [Video file](https://files.evalcases.com/cases/qissa-khwani-night-bazaar/x-video-01af99b8b5da.mp4)

**Run metrics:** total 2280.0s · 29700 output tokens

**Note:** Original run from @codedailyML, Step 5 in Claude Code, high effort, 1 run. Author reported ~29.7k output tokens and 38 minutes. After writing the page, the model tested it in headless Chrome (scroll, animations, free-fly, mobile), fixed failures, and cleaned up test files. The author said they did not type "continue" once. The one-shot tag was omitted because the post says "One prompt" rather than a keyword the intake checker accepts.

---
[Original post](https://x.com/codedailyML/status/2127819363910832256) by @codedailyML · added to EvalCases on 2026-12-04 · [View on evalcases.com](https://www.evalcases.com/cases/qissa-khwani-night-bazaar)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-step-5-cases/issues/new)._

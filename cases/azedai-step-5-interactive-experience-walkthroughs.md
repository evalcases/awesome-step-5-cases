# Step 5: Interactive Experience Walkthroughs

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/azedai-step-5-interactive-experience-walkthroughs

azed_ai (@azed_ai) tests Step 5 (formerly HungerG) on several interactive experiences described in prompts for click, drag, and movement, then records browser walkthroughs of the results.

| | |
|---|---|
| Model | [Step 5](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Author | [@azed_ai](https://x.com/azed_ai) |
| Original post | 14k views · 73 likes · 16 reposts · 6 bookmarks · 23 replies (as of 2026-12-16) |

## Prompt

```text
Build a single self-contained HTML file using three.js loaded from a CDN, with no external images, models or textures, every visual generated procedurally in code or shaders, that creates an interactive 3D experience called "The Infinite Gallery". The viewer starts inside a quiet, softly lit art museum with warm marble floors, tall arched walls and five large gilded frames, each holding a living painting rendered as an animated shader: a swirling post-impressionist night sky with thick moving brushstrokes, a Moorish courtyard of glowing geometric zellige tiles under a desert sunset, a calm watercolor sea with drifting paper boats, a neon rain-soaked street seen through a window, and a slowly blooming garden of origami flowers. The viewer moves with WASD and the mouse, and clicking any painting triggers a smooth, cinematic camera flight that pushes forward through the frame while the 2D painting unfolds into a fully explorable 3D world built in that same art style, so the swirling sky becomes a hilly village under a moving painted sky, the tile courtyard becomes walkable architecture with a fountain, the watercolor sea becomes an ocean you glide over, the neon street becomes a city block in the rain, and the origami painting becomes a forest of folding paper plants. Hidden somewhere in every world is a small doorway leading into a new gallery whose paintings are generated variations of the world you just left, so the journey loops forever with no last level, and each new depth subtly shifts the color palette and mood so the viewer feels they are going deeper. Add a minimal elegant HUD showing the current depth number and a breadcrumb of the worlds visited, a key to fly back up one level, an auto-tour mode that flies the camera through the whole loop on its own for screen recording, soft ambient sound generated with the Web Audio API that changes per world, smooth transitions with no loading pauses, and stable performance on a normal laptop. Keep the code organized, comment each world, and keep working until everything runs without errors in a single file

---

Build an interactive 3D browser artwork called “The Garden of Four Seasons” in a single HTML file using Three.js from a CDN. Generate the garden geometry, materials, weather effects, and ambient sounds in code. Set the scene in a small walled garden with a cherry tree over a curved stone path, a shallow pond with stepping stones, a wooden bench, and an arched gate. Open from a fixed three-quarter camera angle that frames the tree, pond, and path together so the viewer can see how the same place changes over a year.

After a gentle fade-in, play a short preview that moves through spring, summer, autumn, and winter, then settles on an autumn afternoon. Keep the camera still during the preview and transform the garden in place. In spring, blossoms open along the branches, petals drift into the pond, and fresh green shoots appear along the path. In summer, the canopy fills out and throws dappled shade across the stones while water lilies open on the pond. In autumn, the leaves change from green to amber and rust, loosen in gusts, and gather around the bench. In winter, the branches become bare, snow collects along the wall and stepping stones, and a thin layer of ice spreads inward from the pond’s edges.

Add a draggable year timeline with markers for all four seasons. Make the transitions gradual enough that the viewer can stop between seasons and see a mix of both, such as the first amber leaves appearing while most of the canopy is still green. Make the timeline work in both directions, so dragging backward melts the snow, brings leaves back onto branches, and restores the pond. Drive plant growth and accumulation from the selected point on the timeline so scrubbing quickly always produces the correct scene.

Include a separate time-of-day slider that changes the sun’s position, shadow length, sky color, and garden lighting. Show the difference between the long light of a summer evening and the low winter sun at the same hour. Let viewers orbit and zoom after the opening preview, with a reset button that returns to the original composition for side-by-side comparisons. Add a replay button and an option to hide the controls for a clean screen recording.

Keep the interface limited to the year timeline, the time-of-day slider, and the view controls. Test the preview, timeline scrubbing in both directions, season shortcuts, and mouse and touch input. Verify that seasonal effects reset correctly and that the four seasons are visually distinguishable with the controls hidden.

---

Build a playable 3D browser puzzle game called “The Shadow Foundry” in a single HTML file using Three.js from a CDN. Set it inside a miniature desk workshop at night, with a brass lamp, wooden rulers, binder clips, stacked books, and a tiny paper character trying to reach a window. The player sees the workshop from a fixed three-quarter angle, with the paper character moving along a pale wall where the objects cast their shadows.

Make light the central mechanic. The player drags the lamp along a curved rail, and the shadows stretch, tilt, and move across the wall in real time. The paper character stands on the upper edges of those shadows and can walk or jump between them using the arrow keys or WASD. For each puzzle object, project its silhouette onto the wall from the current lamp position and use that same projection to define the walkable edges, so the character always lands where the player expects. Let the player move the lamp while the character is standing on a shadow and ride it as it shifts.

Create three connected puzzles. First, the player stretches the shadow of a wooden ruler across a gap. Next, they turn a small crank that rotates three objects at different speeds, then move the lamp until the three shadows form a staircase. In the final puzzle, the player lines up the shadows of a ring, a pencil, and a binder clip to complete a key shape on the wall. When the key fits, the shadow of the locked door swings open and the paper character steps through it onto the real windowsill.

Make the lamp feel warm and physical, with a soft pool of amber light on the desk, crisp silhouettes on the puzzle wall, and a cool blue glow coming from the window. Keep the first puzzle visible as soon as the game opens, with a small hint that disappears after the player moves the lamp. Add checkpoints, a restart button, and simple touch controls. When the player solves the last puzzle, pull the camera back to reveal what the shadow shapes were made from.

Generate the objects, materials, and sound effects in code. Before delivering the file, play through all three puzzles in a browser and verify that the projected shadows match their collision surfaces throughout the lamp’s range, that the character can ride a moving shadow, and that a fall returns the player to a usable checkpoint. Include a short note about what you actually tested.
```

## Output

[![Step 5: Interactive Experience Walkthroughs — watch on EvalCases](https://files.evalcases.com/cases/azedai-step-5-interactive-experience-walkthroughs/x-image-afc32dac4f87.jpg)](https://www.evalcases.com/cases/azedai-step-5-interactive-experience-walkthroughs)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/azedai-step-5-interactive-experience-walkthroughs)

**Note:** Author records browser walkthroughs of several interactive experiences built with Step 5.

---
[Original post](https://x.com/azed_ai/status/2128518871749685261) by @azed_ai · added to EvalCases on 2026-12-06 · [View on evalcases.com](https://www.evalcases.com/cases/azedai-step-5-interactive-experience-walkthroughs)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-step-5-cases/issues/new)._

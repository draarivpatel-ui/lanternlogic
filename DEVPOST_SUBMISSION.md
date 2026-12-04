# Lantern Logic Devpost submission

## Tagline

A cozy pumpkin-carving puzzle where every visitor's wish becomes a test of shape, symmetry, shell conservation, and time.

## Live demo

[Open the live demo](https://aariv.xyz/lanternlogic/)

## What judges should notice

- Twelve hand-authored levels escalate from free carving to mirror cuts, protected stems, strict cut budgets, and a final combined challenge.
- The scoring engine weighs shape match, symmetry, saved shell, time bonus, and peek cost, then reports a grade and verdict through the Lantern Report.
- Keyboard, mouse, and touch play use the same deterministic carving engine.
- The Solvability and Symmetry Lab proves every level beatable through the real carving rules, compares four carving strategies, and exports SHA-256 stamped proof briefs.
- The game is a zero-dependency static page. Its art is drawn in code on canvas, and the committed demo video is available at `video/demo.mp4`.

## 60-second judge demo script

1. **0 to 8 seconds:** Open the live demo. On the title screen, point to `Start Carving`, `Choose a Level`, `Solvability Lab`, and the `How To Play` disclosure.
2. **8 to 18 seconds:** Click `Solvability Lab`. The `Twelve Level Solvability` table lists target cells, minimum cuts, budgets, headroom, stem status, and best score; the chart compares minimum cuts with budget.
3. **18 to 28 seconds:** Click strategy buttons such as `Exact Optimal` and `Noisy Overcarve`. The strategy table and grid diff blueprint update. Point to the SHA-256 digest in `Audited Proof Brief`.
4. **28 to 34 seconds:** Click `Verify` and the status begins `Verified. The payload matches SHA-256`. Click `Tamper Demo` to show the digest failure message, then `Run Self Tests` to show the lab pass count.
5. **34 to 40 seconds:** Click `Jump to Level`. The game opens Level 1, `First Spark`, with the ghost visitor, the wish text, the timer, and the `Free carving` constraint.
6. **40 to 52 seconds:** Use the arrow keys and space, or tap the pumpkin grid, to carve several cells. Click `Peek` once; the live message says the wish shows for a moment and costs 5 points. Click `Undo` or `Reset` if desired.
7. **52 to 60 seconds:** Click `Light It`. The `Lantern Report` shows total score, grade, Shape Match, Symmetry, Shell Saved, Time Bonus, Peek Cost, and a verdict, with `Next Level`, `Carve Again`, and `All Levels` available.

## Evidence and limits

The build notes document 409 node tests, 62 DOM smoke checks, and a 56-check headless Chromium audit. Those checks cover the engine, level data, scoring, shell, solver lab, wiring, overflow, console errors, and external requests. They are still bounded automated evidence: the notes state that no human playtesting has happened yet and that real-screen visual QA remains limited.

## AI assistance disclosure

AI tools assisted with drafting, implementation, and review. Aariv Patel directed the design, checked the outputs, and remains responsible for the repository. Automated playtesting and audits are bounded evidence, not a claim of human playtesting, perfect accessibility, or real-world outcomes.

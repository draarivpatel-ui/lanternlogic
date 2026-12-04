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
- A 1-click `Run 30s Judge Demo` button solves the final mirror, stem, and budget level through real engine carve calls while an accessible live proof card reports computed metrics and the verdict.
- The game is a zero-dependency static page. Its art is drawn in code on canvas, and the committed demo video is available at `video/demo.mp4`.

## 60-second judge demo script

1. **0 to 6 seconds:** Open the live demo. Read the one-sentence problem statement above the fold, then click `Run 30s Judge Demo` once.
2. **6 to 30 seconds:** Watch the live proof card carve Level 12, `The Great Lantern`. Every accepted cut is a real `applyCarve` call, so mirror pairing, the protected stem, and the 26-cell budget are enforced by the game engine.
3. **30 to 36 seconds:** The proof card reports the computed score, grade, shape, symmetry, shell saved, time bonus, accepted cuts, elapsed time, constraints, and deterministic verdict.
4. **36 to 43 seconds:** Click `Solvability Lab`. The `Twelve Level Solvability` table lists target cells, minimum cuts, budgets, headroom, stem status, and best score; point to the SHA-256 digest in `Audited Proof Brief`.
5. **43 to 49 seconds:** Click `Verify` and the status begins `Verified. The payload matches SHA-256`. Click `Tamper Demo` to show the digest failure message.
6. **49 to 54 seconds:** Click `Jump to Level`. The game opens Level 1, `First Spark`, with the ghost visitor, the wish text, the timer, and the `Free carving` constraint.
7. **54 to 60 seconds:** Carve two cells with the arrow keys and space or a tap, then click `Light It`. The `Lantern Report` shows total score, grade, Shape Match, Symmetry, Shell Saved, Time Bonus, Peek Cost, and a verdict.

## Evidence and limits

The build notes document 409 node tests, 62 DOM smoke checks, and a 56-check headless Chromium audit. Those checks cover the engine, level data, scoring, shell, solver lab, wiring, overflow, console errors, and external requests. They are still bounded automated evidence: the notes state that no human playtesting has happened yet and that real-screen visual QA remains limited.

## AI assistance disclosure

AI tools assisted with drafting, implementation, and review. Aariv Patel directed the design, checked the outputs, and remains responsible for the repository. Automated playtesting and audits are bounded evidence, not a claim of human playtesting, perfect accessibility, or real-world outcomes.

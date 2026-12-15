# TypeFlow v7 — Feedback-based improvements

Base: TypeFlow Forest Green v6, November 2026. Changes are additive; no server required. 

| Peer feedback (original wording) | TypeFlow v7 change | Where to demonstrate |
|---|---|---|
| 1143501: “add a blindfolded version ... covered until the practice is over, then show the accuracy percentage” | Blind mode hides correctness colors and accuracy/errors until test completion; final result remains visible. | Test → feedback → blind mode → type → see result. |
| 1143570: “personalized practice system that identifies frequently mistyped letters or words” | Mistyped expected keys are recorded for completed tests/lessons and used to generate a personalized lesson. | Make mistakes, complete a test, Practice → Your tricky keys. |
| 1143540: “overall design feels a little dark, and some of the text is difficult to read” | Persistent high-contrast option (Aa) makes text and visual controls clearer; default forest green is preserved. | Toggle Aa in top navigation. |
| 1143526: “The leaderboard would be good to have” / 1143540: “achievements” | Added local achievement milestones (not a fake online leaderboard), mistake key insights and test-type breakdown. | Progress → Insights & milestones. |

Other peer comments about hard-to-read slides and showing more of the website belong to the presentation/video improvements rather than website code.

## How it works

- Test results and error profiles are saved in `localStorage` in the current browser. They do not sync between devices.
- Mistakes are counted only for newly inserted, incorrect expected characters. Backspace itself does not count as a mistake. A corrected mistype still counts towards personalized practice; the final accuracy metric follows the existing v6 rules.
- Blind mode hides correctness feedback while typing; the target text and cursor are still visible.
- The personalized lesson uses frequently mistyped letters from previous completed tests; with no previous data, it offers sample words.
- The achievements are local, not a global leaderboard. The original v6 modes and cursor are retained.

## Presentation demonstration (3–6 minutes)

1. Open Test → turn on Blind Mode. Type a short words test; show the final accuracy and WPM.
2. Turn on Aa High Contrast and show how the same UI becomes easier to read.
3. Open Progress → view frequently mistyped keys, achievements, and test mix.
4. Open Practice → Your tricky keys and explain how the exercise is based on the typing errors.
5. Mention exactly which peer feedback led to each change and how everything is saved locally.

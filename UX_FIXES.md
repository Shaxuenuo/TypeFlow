# TypeFlow v7.1 — Usability fixes

Two improvements made after direct user testing, built on top of v7 (the student feedback update). These are additional usability improvements, not falsely attributed to student survey comments.

## 1. Remember preferred typing mode

**Before:** Returning from another page or reloading the website reset the test to Words → Time → 30 seconds.

**After:** The user's selected options are saved in the browser (localStorage) and restored the next time the Test page opens:
- Content type: Words, Quotes, Code
- Test type: Time or Words (for Words/Code)
- Time: 15 / 30 / 60 seconds
- Word count: 10 / 25 / 50 / 100
- Quote length: All / Short / Medium / Long / Thicc
- Code language: JavaScript / Python / C++ / HTML / CSS

Example: Choose **Words → Words → 25** and then visit Progress or reload; the selection stays Words → Words → 25.

**Implementation:** `assets/app.js` uses `typeflow.testSettings.v1` in `localStorage`, validates saved values and restores them before the test prompt is built. The text of a partially completed test is not saved, so the next visit starts a fresh prompt using the saved options.

## 2. Open personalized training from the Progress page

**Before:** Progress → “practice these keys” opened the Practice page with lesson 1 active.

**After:** The link opens `practice.html?lesson=7#lesson-workspace`. The Practice page reads this parameter and automatically selects **Lesson 07 — Your Tricky Keys**. It also jumps to the lesson workspace. Ordinary Practice navigation still starts with lesson 1.

**Changed files**
- `assets/app.js`
- `practice.html`
- `progress.html`

**Testing:** Browser checks covered preferences surviving page changes/reload, Words / Code / Quotes selections, lesson-7 deep link, usual Practice navigation, invalid lesson parameters, and absence of JavaScript errors.

**Privacy:** All data stays in the user's browser; no user account or backend was added.

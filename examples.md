# Worked Examples — KoiScore v1.0

> ⚠️ **The base score 72 in all three examples is an assumed value, used only to show how the BaZi layer changes the order. It is not a measured score.** The real base score comes from `CalendarService.evaluate`; the VM has no LunarSwift library, so the real base score cannot be computed there. The candidate-day stems and the member's chart data were calculated with the BaZi skill engine (`pai_pan.py`, the same charting system as the app's `bazi-engine.js`). Machine-readable version: `examples.json`.

Member: male, born 1990-05-15 12:00, Four Pillars Geng Wu / Xin Si / Geng Chen / Ren Wu, **Day Master Geng Metal**; age 36 in December 2026, current Major Luck Cycle **Jia Shen** (ages 27–36). Activity: Marriage (嫁娶).

## Example 1 — ranked first: 2026-12-20 (Wu Chen, 12th day of the 11th lunar month)

| Item | Fact | Points |
| --- | --- | --- |
| Base score | Assumed: Suitable for Marriage, no Avoid, no zodiac clash | 72 |
| ① Ten Gods | Day stem Wu (Earth) nourishes Geng Metal → Indirect Resource, Nourished by | +6 |
| ② Spirit stars | Day branch Chen: Canopy Star (day branch) favourable +3, Heavenly Doctor (day branch) favourable +3, Widow Star (day branch) unfavourable −3 → net +3 | +3 |
| ③ Major Luck Cycle | Wu Chen vs Jia Shen, no shared stem / branch | 0 |
| **Total** | 72 + 6 + 3 + 0 | **81** |

## Example 2 — ranked middle: 2026-12-21 (Ji Si, 13th day of the 11th lunar month)

| Item | Fact | Points |
| --- | --- | --- |
| Base score | Assumed: same as Example 1 | 72 |
| ① Ten Gods | Day stem Ji (Earth) nourishes Geng Metal → Direct Resource, Nourished by | +6 |
| ② Spirit stars | Day branch Si: Academy Star (month branch) favourable +3, Robbery Sha (month branch) unfavourable −3, Death God (month branch) unfavourable −3 → net −3 | −3 |
| ③ Major Luck Cycle | Ji Si vs Jia Shen, no shared stem / branch | 0 |
| **Total** | 72 + 6 − 3 + 0 | **75** |

## Example 3 — ranked last: 2026-12-18 (Bing Yin, 10th day of the 11th lunar month)

| Item | Fact | Points |
| --- | --- | --- |
| Base score | Assumed: same as Example 1 | 72 |
| ① Ten Gods | Day stem Bing (Fire) controls Geng Metal → Seven Killings, Controlled by | −4 |
| ② Spirit stars | Day branch Yin: no spirit star from this member's chart lands on Yin, no hit | 0 |
| ③ Major Luck Cycle | Bing Yin vs Jia Shen, no shared stem / branch | 0 |
| **Total** | 72 − 4 + 0 + 0 | **68** |

Order: **81 (Wu Chen) > 75 (Ji Si) > 68 (Bing Yin)**. Example 2 shows: a day can be "Nourished by" and still be pulled down by unfavourable stars.

## Major Luck Cycle display examples (shown only, not scored)

- 2026-12-16 (Jia Zi): the day stem Jia matches the stem of the current Major Luck Cycle Jia Shen — 0 points.
- 2026-12-12 (Geng Shen): the day branch Shen matches the branch of the luck cycle — 0 points.
- 2026-12-24 (Ren Shen): the day branch Shen matches the branch of the luck cycle — 0 points.

## Two-person matching

Each person's total is calculated separately (same formula, each person's own BaZi chart); the combined score takes **min (the lower of the two totals)**. Show both breakdowns.

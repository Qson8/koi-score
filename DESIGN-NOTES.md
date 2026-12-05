# Design Notes (not user-facing)

This file records design facts about how the method was put together. It is **not** part of the app's user-facing copy: nothing in this file goes into the app, the store listing, or the METHOD documents.

## Weight structure: borrowed structure, not borrowed numbers

- The method's combination structure — score each part, add the parts into one score, show a reason for each part — was informed by the structure of Auspio's public method page (getauspio.com/how-auspio-calculates), which publishes its parts, weights and reasoning in the open.
- Auspio's weight numbers (40% Day Officer, 30% zodiac compatibility, 20% element harmony, 10% lunar month) were **not** adopted: they score a generic auspicious day, not a day for one person's BaZi chart, and this app already has a 0–100 base score (CalendarService.evaluate) that a replacement would have disturbed. The v1 design keeps the base score and adds BaZi as a bounded adjustment layer (−10 to +12).
- Auspio appears **only** in this file. It does not appear in METHOD.md, METHOD.en.md, the app copy (app/APP-USAGE.md), the store copy, or the site article.

## Why the weights are KoiDay's own

- The classical texts are rule books, not formula books: they state which days suit which activities and which spirit stars are favourable or unfavourable, but they never gave weight numbers. Every number in this method is KoiDay's own design choice — a digital interpretation of classical rules.
- The Ten Gods table is a heuristic (see METHOD.md, Layer 3, "Limitation"): the engine does not determine a Favourable Element, so "Nourished by / Same as Me helps, Controlled by presses" is taken as the common-sense direction, capped at small weights so the simplification cannot swing the result.
- The Major Luck Cycle is 0 in v1 because the classical schools disagree on Fu Yin (a day stem-branch matching the luck-cycle stem-branch): some treat it as unfavourable, some as a neutral resonance. v1 does not pick a side.

## Other references used

- Jade Codex's Sources page was used as a model for naming sources (it cites the Tong Shu and the Qinding Xieji Bianfang Shu, 1741, and gives a reason for every recommendation). Jade Codex's scoring formula was not published and was not used.
- No other competitor published a scoring formula that could be referenced.

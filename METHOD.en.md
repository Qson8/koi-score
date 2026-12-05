# KoiScore v1.0

- **Version**: v1.0 (final), 2026-12-05
- **What it is**: KoiDay's own date-scoring methodology — the rules, weights and formula for ranking days by a family member's BaZi chart. It is the app's methodology asset, referenced from the app (BaZi chart page, date-ranking results page, store trust copy).
- **Status**: Final. It closes gap G-26 of the KoiDay improvement plan (the BaZi scoring rules for task 2.2 were undefined); with this method final, 2.2 is unblocked.
- **Honest sourcing**: The rules are grounded in the *Qinding Xieji Bianfang Shu* (Imperially Commissioned Book of Harmonizing Times and Distinguishing Directions, Qing dynasty, 1741) and the *Tong Shu* — two classical texts in the public domain. They are the **source of the rules**, not our invention; the weights and the formula are **KoiDay's own design**, not quotations from the classics. Wherever this document says "grounded in the classics", it means exactly this.
- **Open**: This document is published in full (CC BY 4.0, see LICENSE). The *Qinding Xieji Bianfang Shu* and the *Tong Shu* are public-domain classical texts and are not the subject of this repository's licence.

## Final decisions (2026-12-05, all seven settled)

1. **Weights**: the values below ("Scoring rules", Layer 3). Ten Gods: Nourished by +6 / Same as Me +4 / Nourishing +2 / Controlling +2 / Controlled by −4; auspicious/inauspicious spirit stars: favourable +3 each (cap +6), unfavourable −3 each (cap −6), neutral 0; Major Luck Cycle: 0 in v1.
2. **Ten Gods simplification**: accepted — the heuristic without a Favourable Element determination (small weights, capped). See "Limitation" in Layer 3.
3. **Major Luck Cycle**: 0 in v1 — shown, not scored.
4. **Full formula published**: yes, weights and formula are published in full.
5. **Source note, level of detail**: book title + one line of explanation — the *Qinding Xieji Bianfang Shu* is an imperially commissioned Qing-dynasty date-selection classic; the *Tong Shu* is the traditional almanac book.
6. **Two-person date matching**: take the min (a day only counts as good if it is good for both).
7. **Publication**: yes. This open-source repository is the first place of publication; a post on the personal site follows and links here.

---

## 1. Scoring rules

### 0. Design principles

1. **Almanac first, BaZi second**: the base score (Suitable/Avoid + zodiac clash) decides whether a day can be used at all; the BaZi layer only reorders days that are already usable.
2. **BaZi only reorders, never overrides**: no BaZi score, however high, rescues a day with an Avoid match or a zodiac clash; no BaZi score, however low, vetoes a day whose base score passes on its own.
3. **Every point must be explainable**: every point in the total must be traceable to a reason shown on the results page (task 2.2 acceptance: ranked results must give reasons, not just a score).

### Layer 1 — Classical grounding: what counts as favourable / unfavourable

This layer answers: for a candidate day, relative to a member's BaZi chart, which facts count as "favourable" and which as "unfavourable".

| Rule | Source | Role in this method |
| --- | --- | --- |
| Suitable/Avoid match (for a given activity) | *Tong Shu* (values taken from the LunarSwift library) | The body of the base score (see Layer 3); a Suitable match adds, an Avoid match subtracts |
| Favourable / unfavourable spirit stars | The spirit-star system of classics such as the *Sanming Tonghui*; the single authority in this app is `shensha-table.md` (the same system as the chart engine) | BaZi item ②: when a spirit star from the birth chart lands on the day's branch, score by its nature |
| The Twelve Day Officers (Jian Chu) | The *Qinding Xieji Bianfang Shu* system | Not scored separately in v1. Reason: the app does not currently display Day Officers / Day Spirits, and whether CalendarService outputs these fields is pending verification (plan task 2.6); their effect is currently reflected inside the Suitable/Avoid match. If the fields become available after 2.6, we will decide whether to add a separate item |

**Two things that must be said plainly**:

- The classical books are **rule books, not formula books**. They state which days suit which activities and which spirit stars are favourable or unfavourable; they never gave weight numbers. Every score in this method (Layer 3) is KoiDay's own design — a digital interpretation of the classical rules, not a quotation from the classics.
- **This method makes no claim about the data pipeline**. The app's Suitable/Avoid data comes from the LunarSwift library (`lunar.dayYi / dayJi`); which system that library follows and which lunar-calendar standard it uses are **pending verification** (plan task 2.6, reading the live CalendarService file once the Mac is online). Until 2.6 reports, this method only says "the scoring rules are grounded in classical texts" — it does not say "this app's Suitable/Avoid data is calculated by the Xieji Bianfang Shu system". That second sentence may only be written after 2.6 (the same applies to the store trust copy, task 3.4).

### Layer 2 — Weight structure: how the parts combine

This method uses the structure "score each part, add them into one score, show a reason for each part". It does not adopt any competitor's weight numbers, for two reasons: ① a generic auspicious-day weight is not about one person, while this method **ranks days for one person's BaZi chart**, so the parts differ; ② the app already has a ready-made 0–100 base score (CalendarService.evaluate, covering Suitable/Avoid + zodiac clash), and replacing it with another set of weights would disturb the arc's existing scoring. In v1: **keep the base score, and let BaZi be a bounded adjustment layer** (see Layer 3).

### Layer 3 — Computable inputs: what can actually be calculated

Only facts the engine already outputs. No new system is invented.

#### Base score (0–100, existing logic unchanged)

`CalendarService.evaluate` (VM 11-30 baseline, lines 173–207):

```
base score = 50
  + min(suitable matches × 14, 42)
  − min(avoid matches × 24, 48)
  + min(day's favourable day-spirits, 4) × 2
  − min(day's unfavourable day-spirits, 4) × 2
  − min(clashing members × 18, 36)
  clamped to 0–100
```

Note: the "favourable / unfavourable day-spirits" here are the **day's** 28 day-spirits, not the spirit stars of a member's birth chart — do not confuse the two. `isRecommended = no avoid matches && no clashing members && base score ≥ 55`.

#### ① Ten Gods score (day stem vs Day Master): −4 to +6

Uses fact class ① from `L2AnnotationService` (`BaziTenGods.relationCategory`, the five generating/controlling relations), scored by relation:

| Relation of the day stem to the Day Master | Ten Gods example (Day Master Geng Metal) | Points |
| --- | --- | --- |
| Nourished by | Wu / Ji → Indirect Resource / Direct Resource | **+6** |
| Same as Me | Geng / Xin → Friend / Rob Wealth | **+4** |
| Nourishing | Ren / Gui → Eating God / Hurting Officer | **+2** |
| Controlling | Jia / Yi → Indirect Wealth / Direct Wealth | **+2** |
| Controlled by | Bing / Ding → Seven Killings / Direct Officer | **−4** |

**Limitation**: in classical chart reading, whether a Ten God is favourable depends on whether the Day Master is strong or weak and on the chart's Favourable Element — a Resource that helps a weak Day Master harms a strong one, and the same holds for Friend, Eating God, Wealth and Officer. This app's engine **does not determine a Favourable Element** (the BaZi skill states: the Five Elements strength is "only a reference for strength, it does not directly determine the Favourable Element"). So the v1 table is a **heuristic**: it takes the common-sense direction "nourished by / same as me helps, controlled by presses", capped at small weights (−4 to +6) so the simplification cannot swing the result. Accepting this simplification is the premise of v1.

#### ② Spirit-star score (birth-chart spirit stars landing on the day's branch): −6 to +6

Uses fact class ② from `L2AnnotationService` (`shensha-hit-rules.md` R1–R9), scored by the nature in `shensha-table.md`:

- Favourable star hit: **+3 each**, cap **+6** (Nobleman Star, Heavenly Virtue, Monthly Virtue, Literary Star, Academy Star, Hall of Literature, General Star, Canopy Star, Travelling Horse, Heavenly Doctor, Salary Star, Golden Carriage).
- Unfavourable star hit: **−3 each**, cap **−6** (Robbery Sha, Calamity Sha, Death God, Lone Star, Widow Star, Primordial Spirit, Blood Blade).
- Neutral: **0** (Peach Blossom / Salty Pool, Goat Blade, Emptiness).
- Hit rules follow the existing L2 rules, nothing new is invented: branch only (R2); Monthly Virtue is always a stem label and never counts (R3); Heavenly Virtue only counts when the month branch is Mao / Wu / You (R3); the same star hit from several pillars counts once (R9); if the birth hour is unknown, the hour branch is excluded (R5).

#### ③ Major Luck Cycle score (day stem-branch vs current Major Luck Cycle stem-branch): 0 in v1, shown only

Uses fact class ③ from `L2AnnotationService` (a note is generated when the day stem-branch shares a stem or a branch with the current Major Luck Cycle stem-branch, adults only). **v1 does not score it**; it is shown on the results page as one reason line (e.g. "The day stem matches the stem of the current Major Luck Cycle"). Reason: when the day stem-branch matches the luck-cycle stem-branch (a "Fu Yin" recurrence), the classical schools disagree — some treat it as unfavourable, some as a neutral resonance — and there is no citable consensus, so v1 does not assign it a good/bad value.

#### Scoring and display rules

- Scoring counts **all hits**, not limited by the L2 display cap (D5, "at most 2 notes per member"); the reasons shown take the top 3 by point contribution.
- Minors: the Major Luck Cycle does not apply (no luck-cycle note); Ten Gods / spirit stars are factual and still count.
- Birth hour unknown: spirit-star hits exclude the hour branch (R5), same as the existing L2 rule.

### Complete formula (v1.0)

```
BaZi adjustment = Ten Gods score (−4 to +6) + spirit-star score (−6 to +6) + Major Luck Cycle score (0 in v1)
                range: −10 to +12

total score = clamp(base score + BaZi adjustment, 0, 100)
```

**Hard rule**: an Avoid match or a zodiac clash → that day's `isRecommended = false`, no matter how high the BaZi score; a negative BaZi score never vetoes on its own, it only lowers the rank. In other words, the BaZi layer can only re-order days whose base score already passes — it cannot whitewash a forbidden day, nor single-handedly reject a usable one.

### Worked examples (day stems calculated for real; base scores are assumed values)

> ⚠️ **Important note: the base score 72 in all three examples is an assumed value, used only to show how the BaZi layer changes the order. It is not a measured score.** The real base score comes from `CalendarService.evaluate`; the VM has no LunarSwift library, so the real base score cannot be computed there. The candidate-day stems and the member's chart data were calculated with the BaZi skill engine (`pai_pan.py`, the same charting system as the app's `bazi-engine.js`).

Member: male, born 1990-05-15 12:00, Four Pillars Geng Wu / Xin Si / Geng Chen / Ren Wu, **Day Master Geng Metal**; age 36 in December 2026, current Major Luck Cycle **Jia Shen** (ages 27–36). Activity: Marriage (嫁娶).

**Example 1 — ranked first: 2026-12-20 (Wu Chen, 12th day of the 11th lunar month)**

| Item | Fact | Points |
| --- | --- | --- |
| Base score | Assumed: Suitable for Marriage, no Avoid, no zodiac clash | 72 |
| ① Ten Gods | Day stem Wu (Earth) nourishes Geng Metal → Indirect Resource, Nourished by | +6 |
| ② Spirit stars | Day branch Chen: Canopy Star (day branch) favourable +3, Heavenly Doctor (day branch) favourable +3, Widow Star (day branch) unfavourable −3 → net +3 | +3 |
| ③ Major Luck Cycle | Wu Chen vs Jia Shen, no shared stem / branch | 0 |
| **Total** | 72 + 6 + 3 + 0 | **81** |

**Example 2 — ranked middle: 2026-12-21 (Ji Si, 13th day of the 11th lunar month)**

| Item | Fact | Points |
| --- | --- | --- |
| Base score | Assumed: same as Example 1 | 72 |
| ① Ten Gods | Day stem Ji (Earth) nourishes Geng Metal → Direct Resource, Nourished by | +6 |
| ② Spirit stars | Day branch Si: Academy Star (month branch) favourable +3, Robbery Sha (month branch) unfavourable −3, Death God (month branch) unfavourable −3 → net −3 | −3 |
| ③ Major Luck Cycle | Ji Si vs Jia Shen, no shared stem / branch | 0 |
| **Total** | 72 + 6 − 3 + 0 | **75** |

**Example 3 — ranked last: 2026-12-18 (Bing Yin, 10th day of the 11th lunar month)**

| Item | Fact | Points |
| --- | --- | --- |
| Base score | Assumed: same as Example 1 | 72 |
| ① Ten Gods | Day stem Bing (Fire) controls Geng Metal → Seven Killings, Controlled by | −4 |
| ② Spirit stars | Day branch Yin: no spirit star from this member's chart lands on Yin, no hit | 0 |
| ③ Major Luck Cycle | Bing Yin vs Jia Shen, no shared stem / branch | 0 |
| **Total** | 72 − 4 + 0 + 0 | **68** |

With the same base score (72), the BaZi adjustment decides the order: **81 (Wu Chen) > 75 (Ji Si) > 68 (Bing Yin)**. Example 2 shows: a day can be "Nourished by" and still be pulled down by unfavourable stars.

**Major Luck Cycle display examples (shown only, not scored)**: 2026-12-16 (Jia Zi) — the day stem Jia matches the stem of the current Major Luck Cycle Jia Shen; 2026-12-12 (Geng Shen) and 2026-12-24 (Ren Shen) — the day branch Shen matches the branch of the luck cycle. Each of the three days shows one luck-cycle reason line on the results page, worth 0 points.

### Score, not a pass/fail label

Task 2.2 outputs a **ranked score + a reason for each part**, not a "favourable / unfavourable" label. Users need to know "which day is better"; a binary label loses information (two "favourable" days cannot be ordered), and the 2.2 acceptance criteria already require each candidate day to say why it is suitable or not. The only hard binary stays in one place: a day with an Avoid match or a zodiac clash is directly not recommended (see hard rule) — that is a floor, not a score.

### Two-person date matching (task 2.3)

Each person's total is calculated separately (same formula, each person's own BaZi chart); the combined score takes **min (the lower of the two totals)** — a day only counts as good if it is good for both. The results page shows both people's breakdowns (e.g. "good for him, clashes for her" must be shown, not just one overall "good").

### Boundaries and disclaimer

- This method is a **digital reference to traditional date-selection rules**, not a prediction of fate; it never uses absolute wording such as "will succeed" or "great luck / great misfortune", and it never predicts a specific outcome.
- Consistent with the app's existing disclaimer. Every complete result page involving BaZi ends with the disclaimer — Chinese: “命理分析仅供传统文化学习与娱乐参考，人生在于自身的努力和选择。” English: "The record is the same for everyone on the same date. It describes the day as tradition sees it and cannot tell how a plan will turn out for one person."
- Minors: no Major Luck Cycle interpretation; only factual display (Ten Gods / spirit stars).

---

## 2. How the app cites its sources

### Wording

The app cites no competitor. The single wording is:

- Chinese: **“依据 KoiScore（基于《欽定協紀辨方書》《通書》）”**
- English: **“Based on KoiScore, grounded in the Qinding Xieji Bianfang Shu (1741) and the Tong Shu.”**

The *Qinding Xieji Bianfang Shu* is rendered in English by transliteration + year (Qinding Xieji Bianfang Shu, 1741); *Tong Shu* uses the terminology-table translation; Ten Gods, Day Master, Major Luck Cycle and Suitable / Avoid use the terminology-table translations. Book title + one line of explanation:

- *Qinding Xieji Bianfang Shu* — an imperially commissioned Qing-dynasty date-selection classic.
- *Tong Shu* — the traditional almanac book.

### Where the app states its sources

| Place | What it says | Note |
| --- | --- | --- |
| BaZi chart page (ChartView), "About the method" entry | One line with the method name + link: "KoiScore (based on the Qinding Xieji Bianfang Shu and the Tong Shu)", opening the method page | The method page is the public version of this document |
| Date-ranking results page, the "why" next to each candidate day | Each reason line is tagged with its source layer, e.g. "Suitable for Marriage (Tong Shu)", "Day stem is Direct Resource, nourishing the Day Master (KoiScore)", "Nobleman Star hit (spirit-star table)" | Reason lines are a hard requirement of the 2.2 acceptance criteria; source layers map one-to-one onto them |
| Settings, "About the Method" entry (new, ships with 2.2) | The same "About the method" entry as the chart page, pointing to the same method page | So users can find it without opening the BaZi chart |
| Store description trust copy (task 3.4) | The same sentence ("Based on KoiScore…"), linked to the public method document | The data-pipeline part of the wording must wait for the 2.6 verification result (see below) |

### The public method document

The final version of this method is published in this repository, and the app's "About the method" entries link to it. It serves three purposes: ① the scoring rules can be checked (users see the formula and the worked examples); ② the store trust copy (3.4) has a citable source; ③ it is the app's own methodology asset — tasks 2.3 and 3.1's "filter by BaZi" cite the same document instead of writing their own.

### What not to say

- Do not write "scientifically verified", "accuracy rate" or "proven effective" — classical rules are not modern scientific conclusions.
- Do not present a classical rule as a modern scientific conclusion (e.g. do not write "Direct Resource adds 6 points, as proven by science").
- Do not mention any competitor, and do not write any competitor "certification / endorsement / partnership".
- Do not present the method as a classical text — the weights and the formula are our own design, and the wording must show that ("Based on KoiScore (grounded in…)" already makes the distinction: the method is ours, the grounding is classical).
- Any wording about "which system the Suitable/Avoid data follows, and which lunar-calendar standard" **must wait for the 2.6 verification result**; until then, neither the app nor the store may assert it.

---

## Sources (what this method is based on; nothing invented)

- Plan document: task 2.2 (ranking + 90-day good days, reasons required by acceptance criteria), gap G-26 (rules undefined), task 3.4 store trust copy (name the sources; write only after 2.6).
- G-17 verification report: the existing `CalendarService.evaluate` formula, the three L2 fact classes, no BaZi logic in the arc today, no date-ranking function in BaziEngine.
- Localisation benchmark: Jade Codex Sources page (NASA JPL DE440, Tong Shu, *Qinding Xieji Bianfang Shu* 1741; a reason for every recommendation).
- BaZi skill and its references: `shensha-table.md` (the 22 spirit stars, the single authority), `wuxing-tables.md` (Ten Gods / hidden stems), hard boundaries (traditional-culture learning and entertainment reference only, no absolute predictions, mandatory disclaimer at the end).
- VM code (11-30 baseline): `CalendarService.evaluate`, `L2AnnotationService` (three fact classes, R1–R9, D5 display cap), `BaziModels.swift` `BaziTenGods` (Ten Gods and the five relations), `BaziPreferenceSummary` (Day Master / Major Luck Cycle / spirit stars / Four Pillars).
- Worked-example data: calculated with the BaZi skill engine `pai_pan.py` — member born 1990-05-15 12:00, male (Geng Wu / Xin Si / Geng Chen / Ren Wu, Day Master Geng Metal, current Major Luck Cycle Jia Shen) and the day stems of 2026-12-12 to 2026-12-25; the member's spirit-star list and luck-cycle table come from the same engine.
- English terminology: the complete terminology table `koiday-terminology-complete-2026-12-05.md` (Ten Gods, Day Master, Major Luck Cycle, spirit stars, Suitable / Avoid, Day Officers, disclaimer English).

## Not yet verified / not adopted (honest record)

- Day Officers / Day Spirits are not scored in v1: the app does not display them, and whether CalendarService outputs them is pending 2.6.
- The actual basis of the LunarSwift Suitable/Avoid data (which system, which lunar-calendar standard) is pending 2.6; this method asserts nothing about it.
- No Favourable Element is determined: the engine does not determine one, so the v1 Ten Gods score is a heuristic (see the Layer 3 limitation).
- This method's conclusions rest on the VM 11-30 baseline; if the Mac versions of CalendarService / BaziEngine have changed, the base score and the L2 fact definitions must be re-checked.

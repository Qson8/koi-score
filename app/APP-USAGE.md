# App Usage — KoiScore v1.0

Deliverable for the KoiDay app (task 2.2 / 2.3 implementation). Copy the strings below into the app; do not paraphrase the source wording. English is the app's primary language; Chinese is shown alongside for the heritage anchor where the plan allows it (date detail and BaZi chart pages only).

Source of truth for the method: `../METHOD.md` (Chinese) and `../METHOD.en.md` (English). If the method changes, update this file with it. Do **not** mention any competitor in the app, and do **not** write "scientifically verified", "accuracy rate" or "proven effective" anywhere.

## 1. Source wording (single wording, used everywhere)

- Chinese: **“依据 KoiScore（基于《欽定協紀辨方書》《通書》）”**
- English: **“Based on KoiScore, grounded in the Qinding Xieji Bianfang Shu (1741) and the Tong Shu.”**

Book title + one line of explanation (use when the surface allows a second line):

- Chinese: 《欽定協紀辨方書》——清代钦定择日典籍。／《通書》——传统通书。
- English: *Qinding Xieji Bianfang Shu* — an imperially commissioned Qing-dynasty date-selection classic. / *Tong Shu* — the traditional almanac book.

## 2. The three in-app surfaces

### 2.1 BaZi chart page (ChartView) — "About the method" entry

- Row label:
  - EN: "About the Method"
  - ZH: "算法依据"
- Row value (one line + link to the method page):
  - EN: "KoiScore (based on the Qinding Xieji Bianfang Shu and the Tong Shu)"
  - ZH: "KoiScore（基于《欽定協紀辨方書》《通書》）"
- Method page: the public method document (this repository: `METHOD.en.md` in English mode, `METHOD.md` in Chinese mode; or the personal-site article once published, linking here).

### 2.2 Date-ranking results page — the "why" next to each candidate day

Each candidate day shows its total score and one reason line per scoring part, each tagged with its source layer. Show the top 3 by point contribution.

Reason-line templates (fill in the actual values):

| Part | EN template | ZH template | Source layer shown |
| --- | --- | --- | --- |
| Suitable/Avoid | "Suitable for {activity} (Tong Shu)" / "Avoid: {activity} (Tong Shu)" | "宜{事项}（通書）"／"忌{事项}（通書）" | Tong Shu |
| Ten Gods | "Day stem {stem} is {Ten God}, {relation} the Day Master (KoiScore) +{points}" | "当日天干{天干}为{十神}，{生克关系}日主（KoiScore）+{分}" | KoiScore |
| Spirit stars | "{Star} lands on the day branch (spirit-star table) +{points} / −{points}" | "{神煞}命中当日地支（神煞表）+{分}／−{分}" | Spirit-star table |
| Major Luck Cycle | "The day stem matches the stem of the current Major Luck Cycle (shown only, 0 points)" / "The day branch matches the branch of the current Major Luck Cycle (shown only, 0 points)" | "当日天干与当前大运天干相同（仅展示，不计分）"／"当日地支与当前大运地支相同（仅展示，不计分）" | Major Luck Cycle (display only) |
| Zodiac clash | "Clashes with {zodiac} — not recommended" | "冲{生肖}——不推荐" | Almanac clash rule |

Hard-rule display: a day with an Avoid match or a zodiac clash shows `isRecommended = false` and is labelled not recommended, no matter how high its BaZi score. A negative BaZi score only lowers the rank.

### 2.3 Settings — "About the Method" entry (new, ships with 2.2)

Same entry as 2.1, pointing to the same method page, so users can find it without opening the BaZi chart.

- Row label:
  - EN: "About the Method"
  - ZH: "关于算法"
- Row value: same as 2.1.

## 3. Disclaimer (every complete BaZi result page ends with this)

- Chinese: “命理分析仅供传统文化学习与娱乐参考，人生在于自身的努力和选择。”
- English: "The record is the same for everyone on the same date. It describes the day as tradition sees it and cannot tell how a plan will turn out for one person."

Also: no absolute wording anywhere ("will succeed", "great luck / great misfortune", "必成", "大吉／大凶"). Minors: no Major Luck Cycle interpretation; only factual display (Ten Gods / spirit stars).

## 4. Two-person date matching (task 2.3)

- Each person's total is calculated separately (same formula, each person's own BaZi chart).
- Combined score = **min (the lower of the two totals)** — a day only counts as good if it is good for both.
- Show both breakdowns, e.g.:
  - EN: "Good for {A}, clashes for {B}" / "Good for both"
  - ZH: "对{A}合、对{B}冲"／"对两人都合"

## 5. Formula (for the implementation)

```
BaZi adjustment = Ten Gods score (−4 to +6)
                + spirit-star score (−6 to +6)
                + Major Luck Cycle score (0 in v1)
                range: −10 to +12

total score = clamp(base score + BaZi adjustment, 0, 100)
```

Base score (unchanged, `CalendarService.evaluate`):

```
base score = 50
  + min(suitable matches × 14, 42)
  − min(avoid matches × 24, 48)
  + min(day's favourable day-spirits, 4) × 2
  − min(day's unfavourable day-spirits, 4) × 2
  − min(clashing members × 18, 36)
  clamped to 0–100

isRecommended = no avoid matches && no clashing members && base score ≥ 55
```

Ten Gods points (relation of day stem to Day Master): Nourished by +6, Same as Me +4, Nourishing +2, Controlling +2, Controlled by −4.

Spirit-star points: favourable +3 each (cap +6), unfavourable −3 each (cap −6), neutral 0. Hit rules follow the existing L2 rules (R1–R9): branch only; Monthly Virtue never counts; Heavenly Virtue only when the month branch is Mao / Wu / You; the same star hit from several pillars counts once; if the birth hour is unknown, the hour branch is excluded. Scoring counts all hits; display shows the top 3 by point contribution.

**Pending verification (do not assert before task 2.6 reports)**: which system the LunarSwift Suitable/Avoid data follows, and which lunar-calendar standard it uses. Until then, neither the app nor the store may assert it. The Day Officers / Day Spirits are not scored in v1.

# KoiScore

> **How KoiDay ranks days by a family member's BaZi chart — the full rules, weights and formula, published in the open.**

KoiDay is an English-first Chinese almanac app for overseas users. This repository publishes the method its "rank days by BaZi" feature (Pro) uses, so anyone can check how a score was produced.

## The formula

```
total score = clamp(base score + BaZi adjustment, 0, 100)
BaZi adjustment = Ten Gods score (−4 to +6)
                + spirit-star score (−6 to +6)
                + Major Luck Cycle score (0 in v1)
                range: −10 to +12
```

- **Base score (0–100)** — the day's almanac score: Suitable/Avoid matches for the activity plus zodiac clash. It decides whether a day can be used at all.
- **BaZi layer** — only reorders days that are already usable. It never rescues a day with an Avoid match or a zodiac clash, and a negative BaZi score never vetoes a usable day on its own.
- **Every point is explainable** — the results page shows a reason for each part, tagged with its source layer.

Worked examples (member: Day Master Geng Metal; activity: Marriage; base score 72 assumed — see the note in the method document):

| Date | Day stem-branch | Total |
| --- | --- | --- |
| 2026-12-20 | Wu Chen | **81** |
| 2026-12-21 | Ji Si | **75** |
| 2026-12-18 | Bing Yin | **68** |

## Documents

| File | Contents |
| --- | --- |
| [METHOD.en.md](METHOD.en.md) | The full method, v1.0 (English) |
| [METHOD.md](METHOD.md) | The full method, v1.0 (Chinese) |
| [examples.md](examples.md) / [examples.json](examples.json) | The three worked examples, in words and machine-readable form |
| [app/APP-USAGE.md](app/APP-USAGE.md) | The app deliverable: in-app copy (EN + ZH), reason-line templates, disclaimer, two-person matching |
| [DESIGN-NOTES.md](DESIGN-NOTES.md) | Design notes (not user-facing): how the weight structure was arrived at |

## Sources

The rules are grounded in two classical texts in the public domain:

- **Qinding Xieji Bianfang Shu** (Imperially Commissioned Book of Harmonizing Times and Distinguishing Directions, Qing dynasty, 1741) — an imperially commissioned Qing-dynasty date-selection classic.
- **Tong Shu** — the traditional almanac book.

The classical books are rule books, not formula books: they state which days suit which activities and which spirit stars are favourable or unfavourable, but they never gave weight numbers. **The weights and the formula are KoiDay's own design** — a digital interpretation of classical rules, not a quotation from the classics.

## Boundaries

- This method is a digital reference to traditional date-selection rules, not a prediction of fate. It makes no claim of scientific verification and states no accuracy rate.
- The Ten Gods score is a stated heuristic: the engine does not determine a Favourable Element, so the table uses the common-sense direction ("nourished by / same as me helps, controlled by presses") capped at small weights. See METHOD.md, Layer 3, "Limitation".
- The Major Luck Cycle is shown, not scored, in v1: the classical schools disagree on Fu Yin, so v1 does not pick a side.
- The basis of the LunarSwift Suitable/Avoid data (which system, which lunar-calendar standard) is pending verification (KoiDay improvement plan, task 2.6); this method asserts nothing about it.

## Disclaimer

> The record is the same for everyone on the same date. It describes the day as tradition sees it and cannot tell how a plan will turn out for one person.

命理分析仅供传统文化学习与娱乐参考，人生在于自身的努力和选择。

## Licence

CC BY 4.0 (see [LICENSE](LICENSE)) — share and adapt freely with attribution to KoiDay. The classical texts above are public-domain works and are not the subject of this licence.

---

# KoiScore

> **KoiDay 按成员八字给日子排名的方法——规则、权重与公式，完整公开。**

KoiDay 是一款面向海外用户的英文黄历 App。本仓库公开其“按八字排日子”（Pro 功能）所用的方法，任何人都可以核对分数是怎么算出来的。

## 公式

```
总分 = clamp(基础分 + 八字调整, 0, 100)
八字调整 = 十神分（−4 ~ +6）＋ 神煞分（−6 ~ +6）＋ 大运分（v1 为 0）
         范围：−10 ~ +12
```

- **基础分（0–100）**——当日的黄历分：某事项的宜忌匹配＋生肖冲，决定日子能不能用。
- **八字层**——只在能用的日子里调顺序。八字分再高也救不回有忌、有冲的日子；八字负分也不会单独否决一个可用的日子。
- **每一分都可解释**——结果页给每项理由，并标出来源层。

算例（成员：日主庚金；事项：嫁娶；基础分 72 为假设值，见方法文档注）：

| 日期 | 日干支 | 总分 |
| --- | --- | --- |
| 2026-12-20 | 戊辰 | **81** |
| 2026-12-21 | 己巳 | **75** |
| 2026-12-18 | 丙寅 | **68** |

## 文档

| 文件 | 内容 |
| --- | --- |
| [METHOD.md](METHOD.md) | 方法全文 v1.0（中文） |
| [METHOD.en.md](METHOD.en.md) | 方法全文 v1.0（英文） |
| [examples.md](examples.md)／[examples.json](examples.json) | 三个算例，文字版＋机器可读版 |
| [app/APP-USAGE.md](app/APP-USAGE.md) | 给 App 的交付物：应用内文案（中英文）、理由行模板、免责句、双人合日 |
| [DESIGN-NOTES.md](DESIGN-NOTES.md) | 设计说明（不面向用户）：权重结构是怎么来的 |

## 依据

规则依据两部公共领域古典文献：

- **《欽定協紀辨方書》**（清，1741）——清代钦定择日典籍。
- **《通書》**——传统通书。

古典书是规则书，不是公式书：它们规定了什么日子配什么事、什么神煞是吉是凶，但没有给过权重数字。**权重与公式是 KoiDay 自己的设定**——是对古典规则的数字化解释，不是古典原文。

## 边界

- 本方法是传统择日规则的数字化参考，不是命运预测；不声称科学验证，不写准确率。
- 十神分是明示的启发式：引擎不判定喜用神，故用“生我／同我为助、克我为压”的常识方向，小权重封顶。见 METHOD.md 第 3 层“简化局限”。
- 大运 v1 只展示、不打分：古典各派对伏吟吉凶说法不一，v1 不替它定吉凶。
- LunarSwift 宜忌数据的实际依据（按什么体系、农历按什么标准）待核实（KoiDay 完善计划任务 2.6），本方法不作断言。

## 免责

命理分析仅供传统文化学习与娱乐参考，人生在于自身的努力和选择。

## 授权

CC BY 4.0（见 [LICENSE](LICENSE)）——署名 KoiDay 即可自由分享与改编。上述古典文献为公共领域作品，不属于本授权对象。

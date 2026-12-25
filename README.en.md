<p align="center">
  <img src="assets/insight-first-writing-en.png" alt="Before: a draft that opens with a platitude, is held together by a false “However” and “This shows that”, and ends by urging caution. After: the first sentence says why visitors rose 25% while revenue rose only 7%" width="100%">
</p>

# Insight-First Writing

**English** · [Tiếng Việt](README.md)

**Read the first sentence and you know the finding. Read the paragraph and you know why.**

[![Version](https://img.shields.io/badge/version-1.16.0-blue)](CHANGELOG.md) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Many report paragraphs hold all the right figures and still leave the reader asking what the point is. Insight-First Writing is an agent skill that rewrites them: the answer goes first, the evidence follows in one line of reasoning, false connectors and needless caveats go, and your figures and recommendations stay as you meant them.

It is for people who write policy, economic and sector reports **in Vietnamese**, and it works in Claude Code, ChatGPT Codex and Google Antigravity.

[Before and after](#before-and-after) · [Compared with just asking the AI](#compared-with-just-asking-the-ai) · [What it fixes](#what-it-fixes) · [Get started](#get-started) · [Three ways to use it](#three-ways-to-use-it) · [Where the rules come from](#where-the-rules-come-from)

## Before and after

The section asks: ***Why are visitor numbers rising fast while tourism revenue grows slowly?*** The example is translated here; the Vietnamese original is below.

**Before.** Nine sentences with all the figures, and none of them answers.

> Tourism is an important sector of the province's economy. In 2025 the province received 500,000 visits, while in 2024 it was 400,000. Overnight visitors spend 1.8 million dong per visit on average. **However**, day visits reached 350,000, against 240,000 the year before. **This shows that** revenue was 410 billion dong, compared with 384 billion in 2024. The number of **staying guests** fell from 160,000 to 150,000. Day visitors spend 0.4 million dong. **Therefore**, revenue has not grown in line with visitor numbers. The spending figures come from a survey, so they **should be used with caution**.

**After.** Five sentences. The first answers, and the other four prove it.

> **Tourism revenue is growing slowly because all the added visitors are day visitors, who spend little, while overnight visitors, who spend a lot, are falling.** According to the Department of Tourism, total visits in 2025 rose 25% on 2024, but revenue rose only about 7%, from 384 to 410 billion dong. Average spending in each group was the same in both years, so revenue moved only with the number of visits in each group. Day visits rose by 110,000, but at 0.4 million dong each they added only 44 billion dong. Overnight visits fell by just 10,000, but at 1.8 million dong each that cost 18 billion dong.

| Draft | Rewrite |
| --- | --- |
| Opens with what everyone knows: "an important sector" | Opens with the answer |
| "However" and "This shows that" join sentences that have nothing to do with each other | Each sentence picks up from the last: spending did not change, so only visits did, and here is what each group added or cost |
| Figures sit side by side and the reader does the sums | Works out what the table does not say: 44 billion gained on one side, 18 billion lost on the other |
| Two names for one group: "overnight visitors" and "staying guests" | One name throughout |
| Ends with "should be used with caution" | Moves this to the editor's notes, with the reason the comparison holds: both years used the same questionnaire |

<sub>The paragraphs in all three examples are unedited output from Claude Code with version 1.16; the one above is translated. This example and example 3 were chosen from three runs. Bold type was added for this page. Drafts and data in all examples are made up.</sub>

<details>
<summary><b>The Vietnamese original and the data</b></summary>

**Before**

> Du lịch là ngành kinh tế quan trọng của tỉnh. Năm 2025, tỉnh đón 500 nghìn lượt khách, trong khi năm 2024 là 400 nghìn lượt. Khách ở qua đêm chi bình quân 1,8 triệu đồng một lượt. **Tuy nhiên**, khách đi trong ngày đạt 350 nghìn lượt, năm trước là 240 nghìn lượt. **Điều này cho thấy** doanh thu đạt 410 tỷ đồng, so với 384 tỷ đồng năm 2024. Lượng khách **lưu trú** giảm từ 160 xuống 150 nghìn lượt. Mức chi của khách đi trong ngày là 0,4 triệu đồng. **Vì vậy**, doanh thu chưa tăng tương xứng với lượng khách. Số liệu về mức chi lấy từ khảo sát nên **cần thận trọng khi sử dụng**.

**After**

> **Doanh thu du lịch tăng chậm vì khách tăng thêm đều là khách đi trong ngày, nhóm chi ít, trong khi khách ở qua đêm, nhóm chi nhiều, lại giảm.** Theo Sở Du lịch, năm 2025 tổng lượt khách tăng 25% so với năm 2024, nhưng doanh thu chỉ tăng gần 7%, từ 384 lên 410 tỷ đồng. Mức chi bình quân của mỗi nhóm giữ nguyên giữa hai năm, nên doanh thu chỉ thay đổi theo số lượt của từng nhóm. Khách đi trong ngày tăng thêm 110 nghìn lượt nhưng mỗi lượt chi 0,4 triệu đồng, nên chỉ đem lại thêm 44 tỷ đồng. Khách ở qua đêm chỉ giảm 10 nghìn lượt, nhưng mỗi lượt chi 1,8 triệu đồng, nên doanh thu mất 18 tỷ đồng.

| | 2024 | 2025 |
| --- | ---: | ---: |
| Total visits (thousand) | 400 | 500 |
| Overnight visits (thousand) | 160 | 150 |
| Day visits (thousand) | 240 | 350 |
| Average spending, overnight (million dong per visit) | 1.8 | 1.8 |
| Average spending, day (million dong per visit) | 0.4 | 0.4 |
| Revenue (billion dong) | 384 | 410 |

</details>

<details>
<summary><b>Example 2: a draft with the wrong cause and a recommendation to keep</b></summary>

The section asks: ***Why are building permits taking longer?*** The table shows days per step.

| Step (days) | 2024 | 2025 |
| --- | ---: | ---: |
| Intake | 2 | 2 |
| Drawing review | 10 | 11 |
| Fire-safety opinion | 8 | 17 |
| Signing and return | 3 | 3 |
| All four steps | 23 | 33 |

**Before**

> Sở đã mở cổng nộp hồ sơ trực tuyến từ tháng 6 năm 2025, **vì vậy** thời gian cấp phép đã lên tới 33 ngày. Số hồ sơ phải xin ý kiến phòng cháy tăng từ 260 lên 540. **Tuy nhiên**, số cán bộ phụ trách vẫn là 4 người. **Điều này cho thấy** khâu thẩm duyệt mất nhiều thời gian hơn. Năm 2024, thời gian xử lý là 23 ngày. **Trong khi đó**, ngưỡng phải lấy ý kiến đã hạ từ bảy tầng xuống năm tầng từ tháng 1 năm 2025. Bước phòng cháy tăng từ 8 lên 17 ngày. Do đó, sở cần bố trí thêm cán bộ cho **việc này**.

**After**

> **Thời gian cấp phép kéo dài chủ yếu ở bước lấy ý kiến phòng cháy, khi số hồ sơ phải qua bước này tăng hơn gấp đôi mà số cán bộ không đổi.** Năm 2025, cả bốn bước mất bình quân 33 ngày, tăng 10 ngày so với năm 2024, trong đó 9 ngày ở bước lấy ý kiến phòng cháy. Khi ngưỡng phải lấy ý kiến phòng cháy hạ từ bảy tầng xuống năm tầng từ tháng 1 năm 2025, số hồ sơ phải lấy ý kiến tăng từ 260 lên 540. Bốn cán bộ phòng cháy phụ trách cả hai năm, nên mỗi người xử lý bình quân 135 hồ sơ, so với 65 hồ sơ năm 2024. Sở cần bố trí thêm cán bộ cho bước lấy ý kiến phòng cháy.

The draft blames the new online portal, although intake still takes two days. The rewrite drops that link, shows that 9 of the 10 added days sit in the fire-safety step, and keeps the author's recommendation to add staff, now naming the step instead of saying "this work".

</details>

<details>
<summary><b>Example 3: a new paragraph from a table</b></summary>

The section asks: ***Which course should the college add classes in?***

| Course | Places 2025 | Applications 2025 | In work after six months, class of 2024 |
| --- | ---: | ---: | ---: |
| Refrigeration | 60 | 210 | 92% |
| Cooking | 80 | 150 | 84% |
| Accounting | 120 | 130 | 61% |
| Sewing | 100 | 70 | 88% |

> **Trường nên mở thêm lớp cơ điện lạnh buổi tối, vì ngành này có nhiều hồ sơ nhất so với chỉ tiêu và tỷ lệ có việc cao nhất.** Năm 2025, ngành này nhận 210 hồ sơ cho 60 chỉ tiêu, tức 3,5 hồ sơ mỗi chỉ tiêu, so với gần 1,9 ở ngành nấu ăn. Của khóa tốt nghiệp năm 2024, 92% học viên cơ điện lạnh có việc sau sáu tháng, so với 61–88% ở ba ngành kia. Lớp mới có thể dùng xưởng, vốn còn trống buổi tối. Theo phòng đào tạo, lớp buổi tối cần thêm hai giáo viên, và một doanh nghiệp trong tỉnh đã đề nghị cử thợ sang dạy.

The section asks what to do, so the first sentence names the action and the reason: add evening refrigeration classes, because that course has the most applications per place and the best job rate. Twelve figures come down to the two comparisons that settle the choice.

</details>

## Compared with just asking the AI

The same tourism draft and the same Claude model, three times with the skill and three times without:

| | Just asking | With the skill |
| --- | ---: | ---: |
| Added a recommendation the author never wrote | 3 of 3 | **0 of 3** |
| Length in syllables, for a draft of 120 | 196–228 | **129–143** |
| First sentence answers the section's question | 2 of 3 | **3 of 3** |

One sentence the AI added without the skill, translated: "For revenue to keep pace with visitor numbers, the province needs to keep visitors overnight, not just attract more visits." It sounds sensible, but you did not write it. Once it is in the report, it is a recommendation under your name.

In blind tests of version 1.12, paragraphs with a needless caveat fell from **33 of 36** to **3 of 36** on Codex and Antigravity, and from **12 of 12** to **2 of 12** on Claude Code. [See the full figures and method](docs/test-results.en.md).

## What it fixes

| Common problem in reports | What the skill does |
| --- | --- |
| **The point comes last, or never** | The first sentence answers the section's question: the reason when the heading asks why, the action when it asks what to do. |
| **The text reads the table aloud** | Keeps the figures that decide how to read the finding, groups the rest, and says what the table does not. |
| **Sentences that do not connect** | Each sentence picks up from the one before. What the reader needs first comes first. |
| **"Therefore" and "however" used as filler** | Uses a connector only when the data or the source supports the relation. |
| **A vague "this"** | Names the thing, and keeps one name for it throughout. |
| **Caveats everywhere** | Keeps a limit when leaving it out would mislead the reader. The others move to the editor's notes. |
| **Recommendations dropped, changed or invented** | Keeps who should act, what they should do, under what conditions and how firmly. |
| **Conclusions that outrun the data** | If the data cannot settle a choice, says so and names the missing figure. |

The **editor's notes** that come with each paragraph explain the main changes, so you can check them quickly and take back anything you need. If a draft already reads well, the skill returns it as it was.

## Get started

**1. Install** with the [`skills`](https://github.com/vercel-labs/skills) installer, which needs Node.js. Name only the agents you use:

```bash
npx skills add trongtrd/insight-first-writing --global --copy --agent claude-code codex antigravity
```

**2. Start a new session and send a request** with the section's question, the data and the source:

```text
Viết lại đoạn này cho báo cáo.
Mục này trả lời câu hỏi: [the section's question or heading]
Số liệu và nguồn: [paste the table and source note]
Bản nháp: [paste the draft]
```

No paragraph at hand? Paste the Vietnamese tourism draft and its table from above.

The agent picks up the skill from the request. You can also call it by name: `/insight-first-writing` in Claude Code and Antigravity, `$insight-first-writing` in Codex. If you have many skills installed in Codex, use the name.

Before a paragraph goes into your report, recalculate any ratios the AI worked out itself. The editor's notes usually list them.

<details>
<summary><b>Install by hand</b></summary>

Copy `skills/insight-first-writing` into the agent's skills folder:

| Agent | Personal skills folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| ChatGPT Codex | `~/.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` |

</details>

## Three ways to use it

| You want | You get | Example request |
| --- | --- | --- |
| **A rewrite** (default) | A replacement of about the same length, with editor's notes | "Viết lại đoạn này cho báo cáo." |
| **A new paragraph from data** | A paragraph that answers the section's question within what the data supports | "Viết một đoạn 120 tiếng từ bảng này, trả lời câu hỏi…" |
| **Comments only** | Prioritised comments with location and reason, and no replacement text | "Chỉ góp ý đoạn này, đừng viết lại." |

The skill works on one paragraph at a time, in Vietnamese. For whole chapters, translation or proofreading, use another tool.

## Where the rules come from

**From 90 published report paragraphs.** The project classified every sentence in 90 paragraphs from McKinsey, BCG and KPMG, 30 from each, and revised the skill's rules to match:

| In the 90 paragraphs | The skill's rule |
| --- | --- |
| 61 state the main point in the first sentence | The first sentence answers the section's question |
| Of the 49 with figures, only 11 put one in the first sentence | State the finding in words first, then give the figures |
| 59 include a sentence that explains what the finding means | Add one interpreting sentence when the reader needs it |

**From controlled tests.** A rule that does not improve the writing is revised or dropped. [See every test](docs/test-results.en.md).

**From related work.** The approach to ordering ideas and linking sentences comes from [Linear Writing](https://github.com/trongtrd/linear-writing). The rule on defensive writing draws on [anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) by Adkid-Zephyr and [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) by Kiterlin, both under the MIT License. The guidance on pairing text with figures draws on Sophie Wang's [Behind the Scenes of Paper Writing](https://www.sophielwang.com/blog/paper-writing).

The full rules are in [SKILL.md](skills/insight-first-writing/SKILL.md), in Vietnamese. Changes in each version are in the [CHANGELOG](CHANGELOG.md).

## License

[MIT](LICENSE) © 2026 Trương Đức Trọng

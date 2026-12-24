<p align="center">
  <img src="assets/insight-first-writing-en.png" alt="A draft about badminton court bookings reordered so that the finding, midday 20% and morning 35% of slots booked, comes first, followed by context and the recommendation, with the call for caution moved to the editor’s notes" width="100%">
</p>

# Insight-First Writing

**English** · [Tiếng Việt](README.vi.md)

**Turn a draft and its data into an analytical paragraph that opens with the finding.**

[![Version](https://img.shields.io/badge/version-1.14.0-blue)](CHANGELOG.md) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Insight-First Writing is an agent skill for writing and editing analytical paragraphs in Vietnamese, for policy, economic and sector reports. It keeps every number tied to its source, keeps the author's recommendations, and cuts caveats the reader does not need. It works in Claude Code, ChatGPT Codex and Google Antigravity. The skill's instructions and output are in Vietnamese.

[Example](#example) · [Get started](#get-started) · [Three ways to use it](#three-ways-to-use-it) · [What a good paragraph does](#what-a-good-paragraph-does) · [When to use it](#when-to-use-it) · [Test results](#test-results)

## Example

The section asks: *Which time slots on the badminton courts are still largely empty?* The table gives the share of slots booked in September 2025: morning 35%, midday 20%, afternoon 60%, evening 95%. All figures are made up.

**Draft**

> Nhu cầu chơi cầu lông của người dân ngày càng tăng. Tại 12 nhà thi đấu, buổi tối có 95% số suất được đặt, trong khi buổi trưa chỉ có 20% và buổi sáng là 35%. Trung tâm có thể giảm giá thuê sân buổi trưa cho sinh viên nếu cân đối được chi phí vận hành. Vào buổi chiều, 60% số suất được đặt. Số liệu mới chỉ phản ánh một tháng nên cần thận trọng khi sử dụng.

**Result** (unedited output from Claude Code, version 1.12)

> Trong tháng 9 năm 2025, ở 12 nhà thi đấu của trung tâm, sân cầu lông còn trống nhiều nhất vào buổi trưa và buổi sáng, khi chỉ 20% và 35% số suất có người đặt. Buổi chiều có 60% số suất được đặt, còn buổi tối gần kín với 95%. Trung tâm có thể giảm giá thuê sân buổi trưa cho sinh viên nếu cân đối được chi phí vận hành.

| In the draft | What the skill does |
| --- | --- |
| Opens with a general claim that has no data behind it | Opens with the answer: midday and morning |
| Places the recommendation (a midday discount for students) among the figures | Moves it to the end, still as something the centre "could" do if costs allow |
| Ends by urging caution because the data cover one month | Puts "September 2025" in the first sentence and moves the remark to the editor's notes |

The editor's notes also tell the author that the booking system does not record age, so the recommendation about students needs more support.

<details>
<summary><b>Example: a new paragraph from a table</b></summary>

The section asks: *Which age group drops out of swimming classes most?* All figures are made up.

| Age group | Enrolled | Completed |
| --- | ---: | ---: |
| 6–8 | 240 | 120 |
| 9–11 | 300 | 255 |
| 12–14 | 160 | 144 |

**Result** (unedited output from Claude Code, version 1.12)

> Trong lớp học bơi hè năm 2025 của Nhà thiếu nhi thành phố, nhóm 6–8 tuổi có tỷ lệ chưa hoàn thành cao nhất: 120 trong 240 trẻ đăng ký, tức một nửa, không dự đủ 12 buổi. Tỷ lệ này ở nhóm 9–11 tuổi là 15% và ở nhóm 12–14 tuổi là 10%. Do chênh lệch lớn như vậy, nhóm 6–8 tuổi chỉ chiếm hơn một phần ba số trẻ đăng ký nhưng chiếm 120 trong 181 trẻ chưa hoàn thành của toàn chương trình, tức khoảng hai phần ba. Tình trạng không học đủ buổi vì vậy tập trung ở nhóm nhỏ tuổi nhất, chứ không dàn đều giữa các nhóm tuổi.

The paragraph names the 6–8 group first, then shows that it makes up about a third of enrolments but two thirds of the children who did not finish.

</details>

## Get started

**1. Install** with the [`skills`](https://github.com/vercel-labs/skills) installer, which needs Node.js:

```bash
npx skills add trongtrd/insight-first-writing --global --copy --agent claude-code codex antigravity
```

Name only the agents you use, then start a new session.

**2. Send a request** with the section's question, the data and the source:

```text
Viết lại đoạn này cho báo cáo.
Mục này trả lời câu hỏi: [the section's question or heading]
Số liệu và nguồn: [paste the table and source note]
Bản nháp: [paste the draft]
```

The agent picks up the skill from the request. You can also call it by name: `/insight-first-writing` in Claude Code and Antigravity, `$insight-first-writing` in Codex. Use the name in Codex if you have many skills installed, because Codex then drops their descriptions.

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

| Ask for | You get | Example request |
| --- | --- | --- |
| **A rewrite** (default) | A replacement paragraph of about the same length, with editor's notes | "Viết lại đoạn này cho báo cáo." |
| **A new paragraph from evidence** | A paragraph that answers the section's question within what the data supports | "Viết một đoạn 120 tiếng từ bảng này, trả lời câu hỏi…" |
| **Comments only** | Prioritised comments with location and reason, and no replacement text | "Chỉ góp ý đoạn này, đừng viết lại." |

## What a good paragraph does

| Standard | What the skill does |
| --- | --- |
| **Answer first** | Opens with the finding, or with the action when the section asks what to do. If the data cannot settle a choice, it says so and names the missing figure. |
| **Numbers in scope** | Checks period, population, denominator and unit before any comparison. |
| **Claims at the right strength** | Keeps observation, association, estimate and effect apart. |
| **Text that adds to the figure** | Explains the chart, table or box next to it and avoids repeating it. |
| **Limits that matter** | Keeps a limit in the paragraph when leaving it out would mislead the reader. Other limits move to the editor's notes. |
| **The author's recommendations** | Keeps every recommendation in the draft, with who should act, under what conditions and how firmly. If the source does not support one, the editor's notes say so. |

## When to use it

| You need to | Use this skill? |
| --- | --- |
| Sharpen the point of an analytical paragraph | Yes |
| Write the text beside a table, chart or box | Yes |
| Find out where a paragraph is weak before editing it yourself | Yes, ask for comments only |
| Draft a whole chapter or report | No, it works one paragraph at a time |
| Fix spelling, translate or recalculate data | No, use another tool |
| Write in another language | Not yet, it writes only in Vietnamese |

## Test results

The blind-test figures below are for version 1.12. Version 1.14 changes how paragraphs open and close, and has been checked directly on the tasks where Codex went wrong, without blind scoring.

Version 1.12 has been through two blind tests on all three agents, using made-up data and scoring criteria fixed beforehand. Three AI reviewers scored every paragraph, and each score is the majority view. The table combines Codex and Antigravity.

| Paragraphs with the problem | Baseline | Version 1.12 |
| --- | ---: | ---: |
| **New paragraphs, compared with no skill** | | |
| Added an unneeded caveat | 33 of 36 | **3 of 36** |
| Suggested action the section did not ask for | 11 of 36 | **1 of 36** |
| **Rewrites, compared with version 1.9** | | |
| Dropped or replaced the author's recommendation | 15 of 18 | **0 of 18** |
| Added or kept an unneeded caveat | 21 of 30 | **2 of 30** |

No paragraph in either test dropped a limit the reader needs.

**Worth a second look:**

- **Calculated figures,** when you use Codex. It sometimes gets a ratio wrong, such as calling 70 "more than double" 40.
- **The length and the last sentence,** when you use Codex. With version 1.12, about half of its rewrites ran more than 20% over the draft, and all the remaining caveats in the table above are from Codex.

<details>
<summary><b>Full figures and method</b></summary>

**New paragraphs from a table, compared with no skill.** Six tasks, 100–140 Vietnamese syllables each, 48 paragraphs per side. Both sides received the same tasks, and the copy of the skill already installed on the machine was blocked.

| Paragraphs with the problem | Codex and Antigravity, no skill | 1.12 | Claude Code, no skill | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Added an unneeded caveat | 33 of 36 | 3 of 36 | 12 of 12 | 2 of 12 |
| Suggested action the section did not ask for | 11 of 36 | 1 of 36 | 0 of 12 | 0 of 12 |
| Dropped a limit the reader needs | 0 of 12 | 0 of 12 | 0 of 4 | 0 of 4 |
| Claimed more than the source, or miscalculated | 5 of 36 | 1 of 36 | 0 of 12 | 0 of 12 |
| Missed a main point | 1 of 36 | 1 of 36 | 0 of 12 | 0 of 12 |
| First sentence did not answer the section's question | 10 of 36 | 16 of 36 | 4 of 12 | 2 of 12 |

The data in one task contradicted itself. Without that task, unneeded caveats on Codex and Antigravity were 27 of 30 with no skill and 3 of 30 with version 1.12; all five no-skill paragraphs that claimed too much or miscalculated came from it. The reviewer run on Codex also saw large drops in the first two problems, but marked five Claude Code paragraphs written with version 1.12 as claiming more than the source; the other two reviewers did not agree.

**Rewrites, compared with version 1.9.** Five short paragraphs, 40 rewrites per version. Length was counted by a script.

| Rewrites with the problem | Codex and Antigravity, 1.9 | 1.12 | Claude Code, 1.9 | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Dropped or replaced the author's recommendation | 15 of 18 | 0 of 18 | 0 of 6 | 0 of 6 |
| Added or kept an unneeded caveat | 21 of 30 | 2 of 30 | 2 of 10 | 0 of 10 |
| Dropped a limit the reader needs | 0 of 12 | 0 of 12 | 0 of 4 | 0 of 4 |
| Claimed more than the evidence | 0 of 30 | 0 of 30 | 0 of 10 | 0 of 10 |
| Ran more than 20% over the draft's length | 7 of 30 | 8 of 30 | 1 of 10 | 1 of 10 |

Two of the three reviewers scored dropped recommendations. The third, run on Codex, left that criterion blank and did not favour the change; all three found fewer unneeded caveats in 1.12.

**Direct check of version 1.14.** Codex wrote paragraphs for ten short tasks, and one AI reviewer who knew the version read them. In the last three rounds, all 26 paragraphs that had enough data to recommend an action opened with it, and 1 of 26 repeated it at the end. None of the 8 paragraphs with a missing deciding figure picked an option anyway. Antigravity has not been run on the final wording.

**Models:** GPT-6 Luna, Gemini 4 Neon and Claude Opus 5.5, for both writing and scoring. Long lists of recommendations and paragraphs drawn from several sources have not been tested with this version.

</details>

## Repository

```text
skills/insight-first-writing/
├── SKILL.md                      Workflow and quality rules
├── references/ky-thuat-doan.md   Choosing numbers, stating limits, writing beside figures
├── references/mach-lap-luan.md   Argument patterns with worked paragraphs
└── agents/openai.yaml            Display name for Codex
```

Changes in each version are listed in the [CHANGELOG](CHANGELOG.md).

## Credits

The rule on defensive writing draws on [anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) by Adkid-Zephyr and [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) by Kiterlin, both under the MIT License. The guidance on pairing text with figures draws on Sophie Wang's [Behind the Scenes of Paper Writing](https://www.sophielwang.com/blog/paper-writing).

## License

[MIT](LICENSE) © 2026 Trương Đức Trọng

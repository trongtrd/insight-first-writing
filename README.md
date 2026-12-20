# Insight-First Writing

**English** · [Tiếng Việt](README.vi.md)

An agent skill that turns a draft and its data into a clear analytical paragraph in Vietnamese. It opens with the finding, keeps every number tied to its source, and cuts caveats the reader does not need.

It is written for policy, economic and sector reports, and works in Claude Code, ChatGPT Codex and Google Antigravity. The skill's instructions and output are in Vietnamese.

## Example

The section asks when new bus trips happen. The table gives trips on the 12 routes that ran in both years: peak hours rose from 1.2 to 1.3 million, off-peak hours from 0.8 to 1.2 million. All figures are made up.

**Draft**

> Trong những năm qua, giao thông công cộng luôn được thành phố quan tâm. Số liệu cho thấy lượt khách đi xe buýt có tăng, tuy nhiên cần thận trọng khi diễn giải vì số liệu chưa phản ánh mức hài lòng của hành khách. Cụ thể, 12 tuyến hoạt động trong cả hai năm có 2,5 triệu lượt khách năm 2025 so với 2,0 triệu lượt năm 2024. Giờ cao điểm tăng từ 1,2 lên 1,3 triệu lượt, giờ thấp điểm tăng từ 0,8 lên 1,2 triệu lượt. Số liệu cũng chưa cho biết hành khách có chuyển từ xe máy sang xe buýt hay không.

**Result** (unedited output from Claude Code, version 1.9)

> Lượt khách xe buýt tăng thêm chủ yếu rơi vào giờ thấp điểm. Trên 12 tuyến hoạt động cả hai năm (không gồm 4 tuyến mới mở năm 2025), lượt khách tăng 0,5 triệu, trong đó 0,4 triệu thuộc giờ thấp điểm. Lượt khách giờ thấp điểm tăng 50%, còn giờ cao điểm chỉ tăng khoảng 8%. Nhờ đó, giờ thấp điểm nay chiếm gần một nửa lượt khách của các tuyến này: 48% năm 2025, so với 40% năm 2024.

The result answers the question in its first sentence: most of the added trips are off-peak. It keeps the limit that matters, because the network total includes four new routes. The remarks about passenger satisfaction and motorbike users go to the editor's notes, since the section is about time of day.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) installer, for all three agents:

```bash
npx skills add trongtrd/insight-first-writing --global --copy --agent claude-code codex antigravity
```

Name only the agents you use. To install by hand, copy `skills/insight-first-writing` into the agent's skills folder:

| Agent | Personal skills folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| ChatGPT Codex | `~/.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` |

Start a new session after installing.

## Use

Paste the draft with its data and source, and say what the section is about:

```text
Viết lại đoạn này cho báo cáo. Mục này trả lời câu hỏi: … Nguồn: … Bản nháp: …
```

The agent picks up the skill from the request. You can also call it by name: `/insight-first-writing` in Claude Code and Antigravity, `$insight-first-writing` in Codex. Use the name in Codex if you have many skills installed, because Codex then drops their descriptions.

| Ask for | You get |
| --- | --- |
| A rewrite (default) | A replacement paragraph of about the same length, with editor's notes |
| A new paragraph from evidence | A paragraph that answers the section's question within what the data supports |
| Comments only | Prioritised comments with location and reason, and no replacement text |

For spelling, translation, recalculating data or drafting a whole chapter, use another tool.

## What it checks

- **Finding first.** The paragraph opens with what the data shows and why it matters.
- **Numbers in scope.** Period, population, denominator and unit are checked before any comparison.
- **Strength of claim.** Observation, association, estimate and effect are kept apart.
- **Text beside a figure.** The paragraph explains the chart, table or box next to it and avoids repeating it.
- **Limits that matter.** A limit stays in the paragraph when leaving it out would mislead the reader. Other limits move to the editor's notes.
- **Recommendations.** Every recommendation in the draft stays, with who should act, under what conditions and how firmly. If the source does not support one, the editor's notes say so.

## Test results

Version 1.12 was compared with version 1.9 in a blind test: five short paragraphs with made-up data, 40 rewrites per version, on all three agents. Three AI reviewers scored the rewrites using criteria fixed beforehand, and each score below is the majority view. Length was counted by a script.

| Rewrites with the problem | Codex and Antigravity, 1.9 | 1.12 | Claude Code, 1.9 | 1.12 |
| --- | --- | --- | --- | --- |
| Dropped or replaced the author's recommendation | 15 of 18 | 0 of 18 | 0 of 6 | 0 of 6 |
| Added or kept an unneeded caveat | 21 of 30 | 2 of 30 | 2 of 10 | 0 of 10 |
| Dropped a limit the reader needs | 0 of 12 | 0 of 12 | 0 of 4 | 0 of 4 |
| Claimed more than the evidence | 0 of 30 | 0 of 30 | 0 of 10 | 0 of 10 |
| Ran more than 20% over the draft's length | 7 of 30 | 8 of 30 | 1 of 10 | 1 of 10 |

Two of the three reviewers scored dropped recommendations. The third, run on Codex, left that criterion blank and did not favour the change; all three found fewer unneeded caveats in 1.12.

Codex accounts for both remaining caveats and ran long in about half of its rewrites, so check the last sentence and the length there. The models were GPT-6 Luna, Gemini 4 Neon and Claude Opus 5.5. Long lists of recommendations and new paragraphs written from evidence have not been tested with this version.

## Repository

```text
skills/insight-first-writing/
├── SKILL.md                      Workflow and quality rules
├── references/ky-thuat-doan.md   Choosing numbers, stating limits, writing beside figures
├── references/mach-lap-luan.md   Argument patterns with worked paragraphs
└── agents/openai.yaml            Display name for Codex
```

## Credits

The rule on defensive writing draws on [anti-defensive-writing-Skill](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill) by Adkid-Zephyr and [anti-defensive-writing](https://github.com/Kiterlin/anti-defensive-writing) by Kiterlin, both under the MIT License. The guidance on pairing text with figures draws on Sophie Wang's [Behind the Scenes of Paper Writing](https://www.sophielwang.com/blog/paper-writing).

## License

[MIT](LICENSE) © 2026 Trương Đức Trọng

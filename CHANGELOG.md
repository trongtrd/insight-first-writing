# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

- Added a Claude plugin marketplace manifest and installation steps, so the skill can be installed from this repository on claude.ai. The skill itself is unchanged.

## [1.16.0] - 2026-12-25

How paragraphs open and close, based on a count of 90 published paragraphs from McKinsey, BCG and KPMG:

- The first sentence answers the section's question in words, including the reason when the heading asks why. Figures follow in the next sentence.
- When readers need it, one sentence says what the finding means before the figures arrive.
- A paragraph about what is happening ends on its last new piece of evidence, meaning or mechanism. A paragraph about what to do ends on a step, condition or result named in the source, and does not work out targets of its own.
- Comparisons with several items use the closest one or a range instead of repeating the table.

How sentences connect, drawing on [Linear Writing](https://github.com/trongtrd/linear-writing):

- What the reader needs first comes first, and each sentence picks up from the one before it.
- "Because", "so" and "however" are used only when the source, a rule or the arithmetic supports the relation.
- One name for each measure, step or group. "This" always comes with a noun and points to something in the previous sentence.
- Facts that do not help answer the section's question move to the editor's notes.
- A draft that already reads well comes back word for word.
- A new section in `mach-lap-luan.md` covers disconnected drafts, with a table of relations and a worked example.

The README has new examples, and the full test figures now have [their own page](docs/test-results.en.md). The repository now opens in Vietnamese; the English README is [README.en.md](README.en.md).

Version 1.15 was an internal version and was not released.

## [1.14.0] - 2026-12-21

- The first sentence answers the section's question. When the heading asks what to do, it names the action and the main reason; when the heading asks what is happening, it states the finding.
- When the source leaves the deciding figure blank for some options, the paragraph says the data cannot settle the choice and names the missing figure. Otherwise it makes the choice.
- The recommended action is stated once. The last sentence adds a comparison and no longer repeats the opening.
- A final check covers advice the section did not ask for, repeated recommendations, recommendations missing from a rewrite, and calculated figures.
- One worked example revised to match.

Version 1.13 was an internal trial and was not released.

## [1.12.0] - 2026-12-20

- Every recommendation in the draft stays in the paragraph, including a single sentence inside an analytical paragraph. If the source does not support it, the editor's notes say so.
- What a source note leaves unrecorded goes to the editor's notes, unless the paragraph would be misread without it.
- A limit stays in the paragraph only when a number, comparison or causal claim would be misread without it.
- Comparison conditions are stated only when the source shows that something changed.
- The skill no longer adds suggested actions that the draft, the user or the section's question did not call for.
- Worked examples revised to match.

## [1.9.0] - 2026-12-19

First packaged version, not released publicly.

- Three ways to work: rewrite a draft, write from evidence, or comment only.
- Rules for matching numbers to their scope, stating claims at the right strength, writing beside figures and boxes, and editing recommendations.
- A rule against defensive writing: limits stay in the paragraph only when the reader needs them.
- Installs in Claude Code, ChatGPT Codex and Google Antigravity.

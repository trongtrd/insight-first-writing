# Test results

**English** · [Tiếng Việt](test-results.md) · [Back to the README](../README.en.md)

All tests use made-up data. Lengths are in Vietnamese syllables.

| Test | Version | How the paragraphs were read |
| --- | --- | --- |
| [With the skill and without it](#with-the-skill-and-without-it) | 1.16 | One AI reviewer who knew which side had the skill |
| [Order of ideas and links between sentences](#order-of-ideas-and-links-between-sentences) | 1.16 | One AI reviewer who knew the version |
| [Sections that ask what to do](#sections-that-ask-what-to-do) | 1.14 | One AI reviewer who knew the version |
| [New paragraphs from a table](#new-paragraphs-from-a-table) | 1.12 | Three AI reviewers, blind |
| [Rewrites](#rewrites) | 1.12 | Three AI reviewers, blind |

## With the skill and without it

Claude Opus 5.5 rewrote the tourism draft in the README three times with the skill and three times without it. Both sides received the same task and the same table.

| | No skill | Version 1.16 |
| --- | ---: | ---: |
| Added a recommendation the draft did not contain | 3 of 3 | 0 of 3 |
| Length, for a draft of 120 | 196, 204, 228 | 129, 138, 143 |
| First sentence answered the section's question | 2 of 3 | 3 of 3 |

All six rewrites removed the draft's generic opening and its false connectors.

## Order of ideas and links between sentences

Claude Opus 5.5 worked on six tasks with planted faults: false connectors, scrambled order, a vague "this", and several names for one measure. Version 1.15 is the internal version just before 1.16.

| | Version 1.15 | Version 1.16 |
| --- | ---: | ---: |
| Paragraphs with a "this" or "that" pointing to the wrong thing or to nothing clear | 3 of 10 | 0 of 8 |
| Paragraphs that already read well and came back word for word | 0 of 2 | 2 of 2 |

## Sections that ask what to do

Codex wrote paragraphs for ten short tasks, and one AI reviewer who knew the version read them. In the last three rounds, all 26 paragraphs that had enough data to recommend an action opened with it, and 1 of 26 repeated it at the end. None of the 8 paragraphs with a missing deciding figure picked an option anyway. Antigravity has not been run on the final wording.

## New paragraphs from a table

Compared with no skill. Six tasks, 100–140 Vietnamese syllables each, 48 paragraphs per side. Both sides received the same tasks, and the copy of the skill already installed on the machine was blocked.

| Paragraphs with the problem | Codex and Antigravity, no skill | 1.12 | Claude Code, no skill | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Added an unneeded caveat | 33 of 36 | 3 of 36 | 12 of 12 | 2 of 12 |
| Suggested action the section did not ask for | 11 of 36 | 1 of 36 | 0 of 12 | 0 of 12 |
| Dropped a limit the reader needs | 0 of 12 | 0 of 12 | 0 of 4 | 0 of 4 |
| Claimed more than the source, or miscalculated | 5 of 36 | 1 of 36 | 0 of 12 | 0 of 12 |
| Missed a main point | 1 of 36 | 1 of 36 | 0 of 12 | 0 of 12 |
| First sentence did not answer the section's question | 10 of 36 | 16 of 36 | 4 of 12 | 2 of 12 |

The data in one task contradicted itself. Without that task, unneeded caveats on Codex and Antigravity were 27 of 30 with no skill and 3 of 30 with version 1.12; all five no-skill paragraphs that claimed too much or miscalculated came from it. The reviewer run on Codex also saw large drops in the first two problems, but marked five Claude Code paragraphs written with version 1.12 as claiming more than the source; the other two reviewers did not agree.

The last row of the table is why version 1.14 rewrote the rule for first sentences.

## Rewrites

Compared with version 1.9. Five short paragraphs, 40 rewrites per version. Length was counted by a script.

| Rewrites with the problem | Codex and Antigravity, 1.9 | 1.12 | Claude Code, 1.9 | 1.12 |
| --- | ---: | ---: | ---: | ---: |
| Dropped or replaced the author's recommendation | 15 of 18 | 0 of 18 | 0 of 6 | 0 of 6 |
| Added or kept an unneeded caveat | 21 of 30 | 2 of 30 | 2 of 10 | 0 of 10 |
| Dropped a limit the reader needs | 0 of 12 | 0 of 12 | 0 of 4 | 0 of 4 |
| Claimed more than the evidence | 0 of 30 | 0 of 30 | 0 of 10 | 0 of 10 |
| Ran more than 20% over the draft's length | 7 of 30 | 8 of 30 | 1 of 10 | 1 of 10 |

Two of the three reviewers scored dropped recommendations. The third, run on Codex, left that criterion blank and did not favour the change; all three found fewer unneeded caveats in 1.12.

## Models

The tests of versions 1.12 and 1.14 used GPT-6 Luna, Gemini 4 Neon and Claude Opus 5.5. Version 1.16 was tested on Claude Opus 5.5.

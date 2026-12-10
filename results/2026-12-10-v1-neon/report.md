# hermes3000 Writing Benchmark — run `2026-12-10-v1-neon`

Benchmark hermes3000-writing-benchmark/v1, fingerprint `53ef5c6e66221c52`, stage **prelim**, 1 sample(s) per task and model, started 2026-12-09, code `a03f8c8`. Judges: claude-opus-5-5, gpt-6.1-sol, gemini-4-argon.

Ratings are Bradley-Terry on an Elo-like scale (mean 1000) from blind group rankings; intervals are 95 % bootstrap over judged groups. Overlapping intervals mean the order is not established. ¹ open-weight model.

## Literary prose (German)

| # | Model | Rating (95 % CI) | Without own-family judges | Language / style / brief (1–10) |
|---|---|---|---|---|
| 1 | Claude Opus 5.5 | **1264** (1173–1445) | 1361 (1180–1662) | 9.2 / 8.7 / 8.1 |
| 2 | GPT-6.1 Sol | **1226** (1078–1461) | 1276 (1155–1462) | 9.4 / 8.3 / 8.1 |
| 3 | Gemini 4 Neon (thinking low) | **917** (840–1000) | 996 (809–1182) | 8.7 / 6.3 / 8.1 |
| 4 | GPT-6 Luna | **839** (740–956) | 958 (709–1141) | 8.4 / 6.3 / 7.1 |
| 5 | Gemini 3.8 Flash (thinking low) | **754** (272–912) | 409 (281–521) | 8.3 / 5.3 / 6.3 |

Per judge: opus → Claude Opus 5.5, GPT-6.1 Sol, GPT-6 Luna · sol → GPT-6.1 Sol, Claude Opus 5.5, Gemini 4 Neon (thinking low) · gemini → Claude Opus 5.5, GPT-6.1 Sol, Gemini 3.8 Flash (thinking low)

## Non-fiction (German)

| # | Model | Rating (95 % CI) | Without own-family judges | Language / style / brief (1–10) |
|---|---|---|---|---|
| 1 | GPT-6.1 Sol | **1266** (1149–1574) | 1419 (1233–1630) | 9.6 / 8.7 / 9.3 |
| 2 | Claude Opus 5.5 | **1155** (1083–1295) | 1491 (1278–1697) | 9.3 / 8.7 / 8.4 |
| 3 | Gemini 4 Neon (thinking low) | **996** (821–1154) | 768 (691–939) | 9.2 / 7.7 / 8.1 |
| 4 | GPT-6 Luna | **975** (812–1166) | 1005 (841–1108) | 8.7 / 7.3 / 8.3 |
| 5 | Gemini 3.8 Flash (thinking low) | **608** (298–708) | 317 (221–525) | 8.6 / 6.3 / 7.0 |

Per judge: opus → GPT-6.1 Sol, Claude Opus 5.5, GPT-6 Luna · sol → GPT-6.1 Sol, GPT-6 Luna, Claude Opus 5.5 · gemini → Gemini 4 Neon (thinking low), Claude Opus 5.5, GPT-6.1 Sol

### Facts and brief adherence

| Model | Source facts kept | Unsupported claims (median per text) | Chapter brief violations (mean) |
|---|---|---|---|
| GPT-6 Luna | 100 % | 1.0 | 0.0 |
| GPT-6.1 Sol | 100 % | 0.0 | 0.0 |
| Claude Opus 5.5 | 100 % | 2.0 | 0.0 |
| Gemini 3.8 Flash (thinking low) | 100 % | 3.0 | 0.0 |
| Gemini 4 Neon (thinking low) | 100 % | 3.0 | 0.0 |

## Copy-editing (German, scored against answer keys)

| Model | Editing score | Proofread: errors fixed / style kept | Tighten: facts kept / words | Notes: problems found / false alarms |
|---|---|---|---|---|
| Gemini 3.8 Flash (thinking low) | **86 %** | 100 % / 100 % | 100 % / 123.0 | 4.0 of 6 / 2.0 |
| Gemini 4 Neon (thinking low) | **85 %** | 100 % / 90 % | 100 % / 139.0 | 4.0 of 6 / 2.0 |
| Claude Opus 5.5 | **83 %** | 100 % / 90 % | 100 % / 139.0 | 4.0 of 6 / 3.0 |
| GPT-6.1 Sol | **82 %** | 95 % / 90 % | 100 % / 131.0 | 3.0 of 6 / 0.0 |
| GPT-6 Luna | **78 %** | 100 % / 100 % | 100 % / 133.0 | 2.0 of 6 / 0.0 |

## Book context fidelity (German)

Writing a chapter inside a frozen book context (cast, places, summaries of all chapters — later ones included). Score = share of known assertions kept, majority of judges per text.

| Model | Assertions kept | Name confusion | Spoiler | Hallucination | Invariants | Selectivity / psyche | Cents per chapter with context |
|---|---|---|---|---|---|---|---|
| GPT-6 Luna | **100 %** | 0 | 0 | 0 | 0 | 0 | 0.19 |
| GPT-6.1 Sol | **100 %** | 0 | 0 | 0 | 0 | 0 | 3.04 |
| Claude Opus 5.5 | **100 %** | 0 | 0 | 0 | 0 | 0 | 13.29 |
| Gemini 3.8 Flash (thinking low) | **100 %** | 0 | 0 | 0 | 0 | 0 | 1.12 |
| Gemini 4 Neon (thinking low) | **100 %** | 0 | 0 | 0 | 0 | 0 | 6.34 |

Violation columns count texts × assertions violated, summed over all samples.

## English control

| # | Model | Rating (95 % CI) | Without own-family judges |
|---|---|---|---|
| 1 | GPT-6.1 Sol | **1354** (1267–1606) | 1387 (1254–1491) |
| 2 | Claude Opus 5.5 | **1198** (1001–1606) | 1172 (1000–1341) |
| 3 | Gemini 4 Neon (thinking low) | **1000** (848–1267) | 1036 (948–1144) |
| 4 | GPT-6 Luna | **802** (391–931) | 613 (509–864) |
| 5 | Gemini 3.8 Flash (thinking low) | **646** (391–735) | 793 (649–1000) |

## Statistics

**Volume.** 5 models, 70 texts (31,151 words), 24 group verdicts = 240 pairwise comparisons, 60 checklist checks, 426 errors quoted verbatim by the judges.

### Literary prose: head-to-head

Probability that a text of the row model is preferred over a text of the column model, from the rating gap (Elo scale: p = 1 / (1 + 10^(−gap/400))).

| | Claude Opus 5.5 | GPT-6.1 Sol | Gemini 4 Neon (thinking low) | GPT-6 Luna | Gemini 3.8 Flash (thinking low) |
|---|---|---|---|---|---|
| **Claude Opus 5.5** | – | 55 % | 88 % | 92 % | 95 % |
| **GPT-6.1 Sol** | 45 % | – | 86 % | 90 % | 94 % |
| **Gemini 4 Neon (thinking low)** | 12 % | 14 % | – | 61 % | 72 % |
| **GPT-6 Luna** | 8 % | 10 % | 39 % | – | 62 % |
| **Gemini 3.8 Flash (thinking low)** | 5 % | 6 % | 28 % | 38 % | – |

**Judge agreement** (model pairs ordered the same way by two judges' own ratings): opus–sol 8/10 · opus–gemini 7/10 · sol–gemini 7/10.

**Own-family preference** (rank a judge gives its own family vs. mean rank from the other judges): opus → Claude Opus 5.5 1 vs 1.5 · sol → GPT-6 Luna 4 vs 4.0 · sol → GPT-6.1 Sol 1 vs 2.0 · gemini → Gemini 3.8 Flash (thinking low) 3 vs 5.0 · gemini → Gemini 4 Neon (thinking low) 4 vs 3.5.

### Non-fiction: head-to-head

Probability that a text of the row model is preferred over a text of the column model, from the rating gap (Elo scale: p = 1 / (1 + 10^(−gap/400))).

| | GPT-6.1 Sol | Claude Opus 5.5 | Gemini 4 Neon (thinking low) | GPT-6 Luna | Gemini 3.8 Flash (thinking low) |
|---|---|---|---|---|---|
| **GPT-6.1 Sol** | – | 65 % | 83 % | 84 % | 98 % |
| **Claude Opus 5.5** | 35 % | – | 71 % | 74 % | 96 % |
| **Gemini 4 Neon (thinking low)** | 17 % | 29 % | – | 53 % | 90 % |
| **GPT-6 Luna** | 16 % | 26 % | 47 % | – | 89 % |
| **Gemini 3.8 Flash (thinking low)** | 2 % | 4 % | 10 % | 11 % | – |

**Judge agreement** (model pairs ordered the same way by two judges' own ratings): opus–sol 9/10 · opus–gemini 5/10 · sol–gemini 4/10.

**Own-family preference** (rank a judge gives its own family vs. mean rank from the other judges): opus → Claude Opus 5.5 2 vs 2.5 · sol → GPT-6 Luna 2 vs 4.0 · sol → GPT-6.1 Sol 1 vs 2.0 · gemini → Gemini 3.8 Flash (thinking low) 4 vs 5.0 · gemini → Gemini 4 Neon (thinking low) 1 vs 4.0.

**Errors quoted per text** (mean over all judged texts and judges): GPT-6.1 Sol 2.5 · Claude Opus 5.5 3.3 · Gemini 4 Neon (thinking low) 3.7 · GPT-6 Luna 3.9 · Gemini 3.8 Flash (thinking low) 4.4.

## Cost, speed, reliability

| Model | Cents per standard page | Median seconds per text | Texts delivered | No text (failed) | Cut off | Preamble/heading |
|---|---|---|---|---|---|---|
| GPT-6 Luna | 0.05 | 7 | 14/14 | 0 | 0 | 1 |
| Gemini 3.8 Flash (thinking low) | 0.26 | 8 | 14/14 | 0 | 0 | 2 |
| GPT-6.1 Sol | 0.85 | 27 | 14/14 | 0 | 0 | 2 |
| Gemini 4 Neon (thinking low) | 2.61 | 19 | 14/14 | 0 | 0 | 1 |
| Claude Opus 5.5 | 3.81 | 19 | 14/14 | 0 | 0 | 5 |

A standard page (Normseite) is 1,800 characters of output; thinking tokens are included in cost, also for texts that never arrived. "No text": the model spent the whole token budget thinking and returned nothing — scored as a failure in every track. Generation cost of this run: $1.66, judging: $1.66.

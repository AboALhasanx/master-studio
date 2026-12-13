# MCSQuiz — Bank State

> **AUTO-GENERATED — DO NOT EDIT BY HAND.**
> Source: `90_Shared_Toolbox/tools/quiz_bank_state.py`.
> Regenerate: `python -X utf8 90_Shared_Toolbox/tools/quiz_bank_state.py`
> Drift gate: `python -X utf8 90_Shared_Toolbox/tools/quiz_bank_state.py --check`
>
> This is the **only** place live bank numbers, chapter counts and versions are
> recorded. `ACTIVE_STATE.md`, `AGENT_HANDOFF_QUIZ_BANKS.md` and
> `QUIZ_PUBLISH_RUNBOOK.md` must point here, never copy numbers out of it.
> A table keyed only by `ChNN` is forbidden — every row carries its subject id.

> Generated at: 2026-12-13T21:06:57+03:00

## Current versions

| Thing | Value |
|---|---|
| Live content version | **132** |
| Portal shell `VERSION` | **1.13.4** |
| Live manifest source | Supabase content_manifest (live) |

> No git hash is recorded here on purpose: a commit would change it and make
> `--check` report a false drift. Hashes belong in commit messages and session
> logs, and must never be cited before they are on `origin/master`.

**Totals:** vault 382 banks / 4086 questions · live 363 banks / 3896 questions · **MISMATCH — investigate before publishing**

## By subject (vault = live)

| Subject | Chapters | Banks | Questions | Live banks | Live questions | Drift |
|---|---:|---:|---:|---:|---:|---|
| `01_Cyber_Security` | 10 | 99 | 1139 | 99 | 1139 | — |
| `02_English_Language` | 3 | 18 | 200 | 18 | 200 | — |
| `03_Data_Mining` | 10 | 75 | 731 | 75 | 731 | — |
| `04_Advanced_Software_Eng` | 9 | 93 | 913 | 93 | 913 | — |
| `05_Soft_Computing` | 7 | 36 | 348 | 17 | 158 | **DIFF** |
| `06_Artificial_Intelligence` | 7 | 61 | 755 | 61 | 755 | — |

## By subject and chapter — measured quality gates

The following shape metrics and counts apply to **practice banks only**.
Source banks are separately checked against their reviewed manifests below.

`refs` = questions naming the handout (must be 0). `long/short` = correct option is the
unique longest / shortest, EN then AR (cap 30% each). `fx` = options containing a
formula or backslash (must be 0). `spr` = option-length spread violations
(EN > 1.40, AR > 1.30). `local audit` is a measured snapshot, **not** a substitute for
`preflight.py N --strict` and `quiz_quality_gate.py --shape-gate`.

| Subject | Ch | Banks | Q | refs | long EN/AR | short EN/AR | fx | spr | local audit |
|---|---:|---:|---:|---:|---|---|---:|---:|---|
| `01_Cyber_Security` | 01 | 6 | 71 | 0 | 7/10 | 7/6 | 0 | 0 | clean |
| `01_Cyber_Security` | 02 | 8 | 92 | 0 | 6/9 | 6/5 | 0 | 0 | clean |
| `01_Cyber_Security` | 03 | 9 | 103 | 0 | 3/14 | 6/10 | 0 | 0 | clean |
| `01_Cyber_Security` | 04 | 9 | 118 | 0 | 18/15 | 17/15 | 0 | 0 | clean |
| `01_Cyber_Security` | 05 | 17 | 221 | 0 | 36/30 | 32/24 | 0 | 0 | clean |
| `01_Cyber_Security` | 06 | 10 | 106 | 0 | 18/17 | 12/12 | 0 | 0 | clean |
| `01_Cyber_Security` | 07 | 10 | 107 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `01_Cyber_Security` | 08 | 10 | 101 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `01_Cyber_Security` | 09 | 10 | 113 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `01_Cyber_Security` | 10 | 10 | 107 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `02_English_Language` | 01 | 6 | 64 | 0 | 6/0 | 8/0 | 0 | 0 | clean |
| `02_English_Language` | 02 | 6 | 64 | 0 | 9/0 | 2/0 | 0 | 0 | clean |
| `02_English_Language` | 03 | 6 | 72 | 0 | 7/0 | 4/0 | 0 | 0 | clean |
| `03_Data_Mining` | 01 | 5 | 40 | 1 | 5/4 | 4/2 | 0 | 0 | needs work |
| `03_Data_Mining` | 02 | 7 | 70 | 1 | 10/14 | 9/7 | 0 | 0 | needs work |
| `03_Data_Mining` | 03 | 7 | 60 | 5 | 9/11 | 6/5 | 0 | 0 | needs work |
| `03_Data_Mining` | 04 | 4 | 43 | 1 | 6/2 | 5/6 | 0 | 0 | needs work |
| `03_Data_Mining` | 05 | 10 | 82 | 4 | 10/4 | 7/5 | 0 | 0 | needs work |
| `03_Data_Mining` | 06 | 7 | 86 | 1 | 9/6 | 8/10 | 0 | 0 | needs work |
| `03_Data_Mining` | 07 | 7 | 86 | 0 | 11/9 | 11/6 | 0 | 0 | clean |
| `03_Data_Mining` | 08 | 8 | 64 | 0 | 7/6 | 4/3 | 0 | 0 | clean |
| `03_Data_Mining` | 09 | 10 | 100 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `03_Data_Mining` | 10 | 10 | 100 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `04_Advanced_Software_Eng` | 01 | 7 | 56 | 0 | 8/6 | 4/6 | 0 | 0 | clean |
| `04_Advanced_Software_Eng` | 02 | 8 | 82 | 0 | 16/15 | 7/6 | 0 | 0 | clean |
| `04_Advanced_Software_Eng` | 03 | 8 | 68 | 1 | 19/17 | 4/8 | 0 | 0 | needs work |
| `04_Advanced_Software_Eng` | 04 | 6 | 73 | 0 | 6/10 | 7/7 | 0 | 0 | clean |
| `04_Advanced_Software_Eng` | 05 | 24 | 198 | 3 | 53/43 | 23/19 | 0 | 0 | needs work |
| `04_Advanced_Software_Eng` | 06 | 12 | 110 | 0 | 11/10 | 27/15 | 0 | 0 | clean |
| `04_Advanced_Software_Eng` | 07 | 7 | 74 | 0 | 18/10 | 4/9 | 0 | 0 | clean |
| `04_Advanced_Software_Eng` | 08 | 0 | 0 | 0 | 0/0 | 0/0 | 0 | 0 | not applicable |
| `04_Advanced_Software_Eng` | 09 | 0 | 0 | 0 | 0/0 | 0/0 | 0 | 0 | not applicable |
| `05_Soft_Computing` | 01 | 2 | 23 | 1 | 3/4 | 2/3 | 0 | 0 | needs work |
| `05_Soft_Computing` | 02 | 1 | 10 | 0 | 1/1 | 0/2 | 0 | 0 | clean |
| `05_Soft_Computing` | 03 | 4 | 39 | 0 | 2/3 | 1/0 | 0 | 0 | clean |
| `05_Soft_Computing` | 04 | 4 | 33 | 0 | 5/2 | 3/5 | 0 | 0 | clean |
| `05_Soft_Computing` | 05 | 6 | 53 | 0 | 3/9 | 1/5 | 0 | 0 | clean |
| `05_Soft_Computing` | 06 | 10 | 100 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `05_Soft_Computing` | 07 | 9 | 90 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `06_Artificial_Intelligence` | 01 | 6 | 61 | 0 | 0/1 | 0/0 | 0 | 0 | clean |
| `06_Artificial_Intelligence` | 02 | 7 | 83 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `06_Artificial_Intelligence` | 03 | 9 | 108 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `06_Artificial_Intelligence` | 04 | 9 | 128 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `06_Artificial_Intelligence` | 05 | 10 | 123 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `06_Artificial_Intelligence` | 06 | 10 | 124 | 0 | 0/0 | 0/0 | 0 | 0 | clean |
| `06_Artificial_Intelligence` | 07 | 10 | 128 | 0 | 0/0 | 0/0 | 0 | 0 | clean |

## Source track — local reviewed content

A source item with an unresolved key remains ungraded. Shape exceptions do not waive fidelity checks.
Local/live differences can be approved content awaiting publication; they are not permission to sync.

| Subject | Ch | Source banks | Source questions | Ungraded | Manifest fidelity |
|---|---:|---:|---:|---:|---|
| `04_Advanced_Software_Eng` | 01 | 2 | 20 | 0 | clean |
| `04_Advanced_Software_Eng` | 02 | 2 | 25 | 1 | clean |
| `04_Advanced_Software_Eng` | 03 | 2 | 25 | 0 | clean |
| `04_Advanced_Software_Eng` | 04 | 2 | 25 | 0 | clean |
| `04_Advanced_Software_Eng` | 05 | 1 | 12 | 1 | clean |
| `04_Advanced_Software_Eng` | 06 | 2 | 20 | 4 | clean |
| `04_Advanced_Software_Eng` | 07 | 4 | 50 | 4 | clean |
| `04_Advanced_Software_Eng` | 08 | 4 | 50 | 0 | clean |
| `04_Advanced_Software_Eng` | 09 | 2 | 25 | 0 | clean |

## What remains

- `03_Data_Mining` Ch01 — 1 handout refs
- `03_Data_Mining` Ch02 — 1 handout refs
- `03_Data_Mining` Ch03 — 5 handout refs
- `03_Data_Mining` Ch04 — 1 handout refs
- `03_Data_Mining` Ch05 — 4 handout refs
- `03_Data_Mining` Ch06 — 1 handout refs
- `04_Advanced_Software_Eng` Ch03 — 1 handout refs
- `04_Advanced_Software_Eng` Ch05 — 3 handout refs
- `05_Soft_Computing` Ch01 — 1 handout refs

**Not measured here (deliberate):** whether a chapter's source is annotated,
whether crossed-out material was excluded, and whether answers are factually
correct. Those need `W0N_Annotation_Map.md` and source review, not a counter.


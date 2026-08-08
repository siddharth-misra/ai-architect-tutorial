# AI Solution Architect Roadmap

A 25-week, 10-phase roadmap for experienced software engineers moving into AI Solution
Architect roles. **263 topics**, each with the mechanism explained, why an architect cares,
the question an interviewer actually asks, and the pitfall that bites in production.

**→ [Read it](https://siddharth-misra.github.io/ai-architect-tutorial/)**

## What it assumes

That you can already build and operate production software — services, databases, queues,
cloud infrastructure, CI. It deliberately skips re-teaching software engineering and spends
all of its time on the AI architecture gaps.

Deliberately out of scope: training models from scratch, implementing transformers by hand,
Kaggle, CUDA. None of it shows up in the job, and each can absorb a month.

## The phases

| # | Phase | Weeks | Topics |
|---|---|---|---|
| 1 | AI Foundations | 2 | 21 |
| 2 | LLM Fundamentals | 3 | 19 |
| 3 | Prompt Engineering | 2 | 21 |
| 4 | RAG | 3 | 23 |
| 5 | AI Agents | 3 | 19 |
| 6 | Cloud AI Platform Services | 3 | 40 |
| 7 | AI System Design | 4 | 29 |
| 8 | AI Security | 2 | 19 |
| 9 | MLOps / LLMOps | 2 | 13 |
| 10 | AI Evaluation | 1 | 18 |
| — | Cross-Cutting Reference | — | 41 |

Every topic carries a depth marker — **Skim** (hours), **Working** (days), **Deep** (weeks) —
because not everything here deserves equal time.

AWS is used as the worked example for the platform layer, since it is the one most commonly
encountered. Phase 6 opens with an AWS ⇄ Azure ⇄ Google Cloud mapping and is explicit about
which decisions transfer between clouds and which do not.

## Progress tracking

Tick topics off as you go. Progress is saved in your browser's `localStorage` — it is not
synced across devices or browsers, and clearing site data erases it. Use **Export** to save a
JSON backup and **Import** to restore it.

## Files

| File | |
|---|---|
| `index.html` | The whole thing — content, styles and behaviour in one self-contained file. No build step, no dependencies, no network requests. |
| `index.md` | The original outline the site was built from. |
| `.nojekyll` | Disables GitHub Pages' Jekyll pipeline, which would otherwise mangle `{{ }}` in code samples. |

## Editing

Content lives in the `const ROADMAP = [...]` array inside `index.html`, pretty-printed so it
diffs and edits sanely. Find a topic by its `slug`, edit the field, commit — the page rebuilds
itself in the browser.

Topic IDs are derived from slugs (`p4.vector-stores.pgvector`), so **changing a slug orphans
anyone's saved progress for that item.** Edit the prose freely; leave slugs alone.

Note that GitHub's web editor won't open a file this size — edit locally.

## Licence

Content is provided as-is for personal study.

# GEO Architecture

Public, architecture-only LikeC4 model of GEO (Generative Engine Optimization), a private project. The model describes component structure, data flow, and design; it contains no source code, secrets, hostnames, or proprietary content.

**Published site:** https://sjarmak.github.io/geo-architecture/ (landing page with rendered figures, plus an interactive explorer under `/explore/`)

## What GEO is

GEO is the AI-era analogue of SEO: instead of optimizing for search-engine rankings, it measures and optimizes how generative answer engines (chat and coding agents) surface, recommend, and describe a target product when developers ask questions. The source repository is private; this repo exists so the design can be reviewed and discussed in the open.

## Why architecture-as-code

The `.c4` files are the source of truth, not the rendered pictures. Diagrams regenerate from the model on every push, a CI drift guard (`architecture/site/check-links.mjs`) fails the build if model references stop resolving, and `npx likec4 validate` gives a strict correctness check. Reviewing a pull request against this repo is reviewing the architecture itself.

## Published views

Thirteen views, in three groups.

**Structure** (the static map):

| View | Scope |
|---|---|
| `index` | system landscape: GEO in context of chat engines, agent engines, the web-search surface, the judge model, and the public content estate |
| `geoSystem` | the GEO system decomposed into containers, built vs planned |
| `sharedContainer` | the shared measurement pipeline: config, client, runner, 3-layer scoring, storage, dashboard, analysis |
| `agentsContainer` | the coding-agent test harness: scenarios, session, analyzer, collector, runner |
| `regressionContainer` | the model-update regression harness: snapshot, detector, CLI |
| `interventionsContainer` | intervention experiments, implemented trackers vs scaffolded tactics |
| `planned` | planned and research work, with built dependencies dimmed |
| `deployment` | where each piece runs: process and data boundaries |

**Walkthrough flows** (dynamic, numbered-step views for a design review):

| View | Flow |
|---|---|
| `measureRun` | one measurement run end-to-end: corpus, fan-out, score, store, report |
| `agentRunFlow` | a coding-agent session: fixture, multi-turn run, collect, analyze |
| `regressionFlow` | a model-update regression gate: run, snapshot, effect size plus z-test, PASS/WARN/FAIL |
| `interventionFlow` | measuring one intervention tactic: estate signal, probe set, score, report |

**Risk lens:**

| View | Scope |
|---|---|
| `risks` | elements with an open question stated in-box |

## Delivery state is tagged, not guessed

Every element carries a tag so planned and research work renders distinctly from what is already built (legend in `spec.c4`):

| Tag | Meaning | Render |
|---|---|---|
| `#built` | code path exists and is exercised | solid |
| `#evolving` | built, but the metric or contract is still moving | solid, amber |
| `#planned` | designed; scaffold and methodology only | dashed, dimmed |
| `#research` | speculative research track | dashed, indigo |

## Viewing locally

Requires Node.js; LikeC4 runs via `npx`, no install step.

```bash
# Interactive, hot-reloading explorer
npx likec4 start architecture

# Strict model validation
npx likec4 validate architecture
```

In `npx likec4 start`, the dynamic views animate step by step. A suggested review order: `index`, `geoSystem`, the four walkthrough flows, `deployment`, `risks`, `planned`.

## Repository layout

```
architecture/
  spec.c4         element kinds, tags, deployment node kinds
  model.c4        the system model
  views.c4        structure, walkthrough, and risk views
  deployment.c4   generalized runtime topology
  site/           landing-page builder and CI drift guard
.github/workflows/
  likec4-pages.yml  builds figures + explorer, deploys to GitHub Pages
```

`architecture/README.md` carries the full model documentation, including the per-view notes for a design-review walkthrough.

## Deployment

Pushes to `main` that touch `architecture/**` trigger the Pages workflow: it runs the link drift guard, exports PNG figures, builds the LikeC4 explorer, assembles the landing page from an exported model JSON, and deploys the result. No build artifacts are checked in.

## Related repositories

- [`geo`](https://github.com/sjarmak/geo) (private): the GEO source. Measures how LLM tools surface and describe a target product across a large prompt corpus, scoring presence, prominence, and misrepresentation, with a share-of-voice dashboard. This repo is its public architecture view.
- [`GEO_public`](https://github.com/sjarmak/GEO_public): a public, runnable demo of the measurement idea. Scores mention rate, answer position, and competitive rank per model, with repetitions to separate signal from sampling noise; ships with a fictional product.

## Status

Active. The model tracks the private repo's design; planned and research elements are tagged as such rather than drawn as if they existed. Current open items are stated in the `risks` view.

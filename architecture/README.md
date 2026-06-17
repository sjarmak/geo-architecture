# Architecture diagram (LikeC4)

A **public architecture view of a private project**. The GEO source repository
is private; this directory is an architecture-as-code model of its design and
data flow, rendered with [LikeC4](https://likec4.dev) and safe to publish. It
describes structure and flow only — no source links, secrets, credentials,
hostnames, identifiers, or proprietary content appear here.

GEO — **Generative Engine Optimization** — is the AI-era analogue of SEO:
instead of optimizing for search-engine rankings, it measures and optimizes how
generative answer engines (chat and coding agents) **surface, recommend, and
describe a target product** when developers ask questions.

The model is the source of truth across [`spec.c4`](spec.c4) (element kinds,
tags, deployment node kinds), [`model.c4`](model.c4) (the system),
[`views.c4`](views.c4) (structure, walkthrough, and risk views), and
[`deployment.c4`](deployment.c4) (the generalized runtime topology).

## Delivery state is tagged, not guessed

Every element carries a tag so **planned and research work renders distinctly
from what is already built** (legend in `spec.c4`):

| Tag | Meaning | Render |
|---|---|---|
| `#built` | code path exists and is exercised | solid |
| `#evolving` | built, but the metric/contract is still moving | solid (amber) |
| `#planned` | designed; scaffold + methodology only, not yet implemented | **dashed, dimmed** |
| `#research` | speculative research track | **dashed, indigo** |

Planned/research items in the model: the web-search-mode (retrieval) harness,
the scaffolded intervention tactics (deferred to the shared runner), and
longitudinal monitoring.

## Views

**Structure** — the static map:

| View | Scope |
|---|---|
| `index` | system landscape — GEO in context of chat engines, agent engines, the web-search surface, the judge model, and the public content estate |
| `geoSystem` | the GEO system decomposed into containers (built vs planned) |
| `sharedContainer` | the shared measurement pipeline — config / client / runner / 3-layer scoring / storage / dashboard / analysis |
| `agentsContainer` | the coding-agent test harness — scenarios / session / analyzer / collector / runner |
| `regressionContainer` | the model-update regression harness — snapshot / detector / CLI |
| `interventionsContainer` | the intervention experiments — implemented trackers vs scaffolded tactics |
| `planned` | planned + research work, with built dependencies dimmed |
| `deployment` | where each piece runs — process & data boundaries (Python processes, on-disk artifact, external engine surfaces) |

**Walkthrough flows** (dynamic / numbered-step views) — the narrative spine for
a design-review walkthrough:

| View | Flow |
|---|---|
| `measureRun` | one measurement run end-to-end (corpus → fan-out → score → store → report) |
| `agentRunFlow` | a coding-agent session (fixture → multi-turn run → collect → analyze) |
| `regressionFlow` | a model-update regression gate (run → snapshot → effect-size + z-test → PASS/WARN/FAIL) |
| `interventionFlow` | measuring one intervention tactic (estate signal → probe set → score → report) |

**Risk lens:**

| View | Scope |
|---|---|
| `risks` | the elements with an open question stated in-box — misrepresentation contract still moving, agent session has stubbed tools / one unwired provider, most intervention tactics still scaffolded, web-search baseline not yet captured |

### Running the walkthrough

For a design review, present in this order: `index` → `geoSystem` (orient on
structure) → the four walkthrough flows in sequence (what actually happens) →
`deployment` (where it runs) → `risks` (what to probe) → `planned` (what's
next). In `npx likec4 start`, the dynamic views animate step-by-step and each
view's notes panel carries the gotchas (deterministic vs opt-in scoring, the
effect-size-plus-significance gate, the parametric-vs-retrieval surface split).

## Viewing & validating

```bash
# Interactive, hot-reloading explorer (recommended)
npx likec4 start architecture

# Validate the model (strict — the source of truth for correctness)
npx likec4 validate architecture
```

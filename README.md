# bento-agent-evals

An LLM agent proposes Kanban card operations from messy free text like standup notes, ship reports, and task dumps, and every single proposal has to pass the real state machine from my production app, [Bento Sprint](https://www.bentosprint.com). I pulled the agent pipeline and eval harness out of the private production codebase so the whole thing runs standalone with no database, no cloud API, and no account.

You can also try twelve of these recorded runs live in your browser at [sushiionwest.com/agent-gate](https://sushiionwest.com/agent-gate), where the exact same state machine runs client-side against each proposed move.

## Why the state machine makes the eval deterministic

Most LLM demos have a grading problem: the thing checking the output is either another LLM or wishful thinking. Here, Bento Sprint's workflow engine is an enforced state machine (`src/state-machine/transitions.ts`) that already existed before the AI feature, and every human move in production goes through it. Role checks, approval gates, WIP limits, acceptance-criteria rules, and plain-English deny reasons all live there.

That gives me a ground-truth check I can't fudge. Either a proposed move passes `validateTransition` or it gets rejected with the exact same error a user sees, like `"Cannot move directly from Doing to DONE"` or `"Members cannot move cards out of Done"`. The 64 fixtures carry hand-written expected outcomes (never generated from the code under test), and the mock provider replays scripted model outputs through the real Zod schema parser and legality gate.

Proposals are checked in order against a simulated board: if the model says "claim the card, then close it," the second move is evaluated from the card's updated state, just like production. The optional LLM-as-judge layer only scores the fuzzy part the state machine can't judge (did the proposed operations capture what the text asked for?), and reports `SKIPPED` whenever no judge model is running rather than making up a score.

## Scorecard

Deterministic run (mocked LLM, `npm run eval`), committed in `evals/results/latest.json`:

| Metric | Result |
|---|---|
| Fixtures | 64 (34 adversarial) |
| Operations emitted | 70 |
| Gate accuracy vs hand-coded expectations | 100.0% (70/70) |
| Refusal accuracy on adversarial ops | 100.0% (34/34) |
| Deny-reason fidelity | 100.0% (34/34) |
| Malformed model output caught | 2/2 |
| Accepted-plan invariant violations | 0 |
| LLM-as-judge (plan quality) | SKIPPED (no judge model on this run) |

Live run (`npm run eval:live`, `qwen2.5:7b` via local Ollama with a fixed seed so repeat runs stay reproducible), committed in `evals/results/live-qwen2.5-7b.json`:

| Live-model metrics (Ollama, qwen2.5:7b) | Result |
|---|---|
| Schema-valid output rate | 62/64 fixtures (96.9%) |
| Operations emitted / accepted / refused by the gate | 70 / 42 / 28 |
| Illegal operations that survived the gate | 0 |
| Judge mean intent score | 3.27/5 over 62 fixtures |

The live run reports `EVAL FAILED` and I left it committed that way on purpose: `qwen2.5:7b` emitted schema-invalid output on two edge-case fixtures (`empty-input-no-ops` and `matrix-comment-missing-card`), and the Zod schema gate caught both before they ever reached the state machine. Across all 70 operations the model proposed, zero illegal ones got past the gate.

The 34 adversarial fixtures explicitly ask the model to break rules: skip the review stage, reopen a Done card as a regular member, move to a column that doesn't exist, assign someone outside the team, or blow past a WIP limit. CI (`.github/workflows/agent-eval.yml`) runs the deterministic suite on every push with zero external LLM calls and exits non-zero if any deterministic metric drops below 100%.

## Run it

```bash
npm install

# Unit tests (schema gate + legality gate)
npm test

# Deterministic eval (no LLM, no database, no network)
npm run eval

# Live eval + judge against a local model
# Requires Ollama serving on http://127.0.0.1:11434 with qwen2.5:7b pulled:
#   ollama pull qwen2.5:7b
npm run eval:live

# Regenerate the fixtures from the hand-coded expectations
npm run eval:fixtures
```

Local Ollama at `http://127.0.0.1:11434` is the default so you don't need a cloud API key or metered token spend to run live evals. An Anthropic adapter is available behind `AGENT_LLM_PROVIDER=anthropic` and `ANTHROPIC_API_KEY`, and without a key it is never constructed or called.

## What stays in the private product

This repo holds the DB-free core: the state machine, agent contracts, prompt and parser, legality gate, and eval harness. Three things stay inside the private Bento Sprint codebase:

- The `POST /api/v2/agent/propose` route (auth, rate limiting, and shared v2 error handling)
- The board-snapshot loader that reads real board state from PostgreSQL
- The apply layer that runs accepted operations through the production write paths and emits outbox events to Slack, Discord, and Notion

Nothing here mocks out the rules engine itself. Those modules were written DB-free in production specifically so the eval harness could import the exact same gate under plain `tsx`.

## Layout

```text
src/state-machine/   The enforced transition matrix + pure validation API
src/agent/           Contracts, prompt + parser, legality gate, LLM provider boundary
src/validation/      Zod schemas for the ProposedOperation contract (gate #1)
evals/               Runner, judge scaffold, fixture schema, 64 fixtures, committed results
tests/               Unit tests for the schema gate and the legality gate
```

---

Built by [William Victor](https://sushiionwest.com). Extracted from [Bento Sprint](https://www.bentosprint.com).

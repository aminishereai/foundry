# Foundry

An executive reasoning layer for autonomous agents, built as a plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent). Hermes owns the models, credentials and tools. Foundry decides **what** should happen: it plans several candidate approaches, picks the best one under a budget, refuses to run irreversible tools without human confirmation, executes through Hermes, and has a separate Critic judge the real result.

![Python](https://img.shields.io/badge/python-3.11+-blue) ![Status](https://img.shields.io/badge/status-experimental-orange)

## Why

Most agent loops are "LLM picks a tool, run it, repeat". That breaks in three predictable ways: no cost control, no stop before destructive actions, and no honest check of whether the work actually succeeded. Foundry adds those as separate, testable components instead of hoping the prompt covers them.

## How a run works

```
objective
   │
   ▼
Budget.try_reserve() ── over budget? ──► status: budget_exceeded
   │
   ▼
Planner (LLM via Hermes) ── proposes 1-3 candidate plans
   │
   ▼
Economics.select_best() ── scores candidates by confidence per step
   │
   ▼
Safety gate ── plan uses terminal / write_file / execute_code / ... ?
   │              └─ no confirm_destructive ──► status: confirmation_required (full plan returned)
   ▼
Execute steps through Hermes tools
   │   transient failure → 1 retry with backoff
   │   logical failure ("file not found") → stop, no retry
   ▼
Critic (LLM via Hermes) ── reviews the real outputs, only if budget allows
   │
   ▼
Scorecard ── records per-tool outcomes; a tool earns auto-approval only from its real track record
```

## Components

| Module | Role |
|---|---|
| `executive/executive.py` | Orchestrates the run: budget, plan, select, gate, dispatch, retry, critique |
| `executive/planner.py` | Asks the LLM for 1-3 candidate plans as structured JSON. Never executes |
| `executive/economics.py` | Budget tracking. Uses real cost when the host reports it, otherwise estimates from real token counts and published prices, and keeps the two numbers separate |
| `executive/critic.py` | Judges completed work only. Never retries or re-plans |
| `executive/model_policy.py` | Ordered model fallback per role: each tier is tried and only a real failure moves to the next |
| `executive/scorecard.py` | Evidence-based per-tool success record that gates autonomy |
| `executive/opportunity_analyst.py`, `opportunity_backlog.py`, `graveyard.py` | Research workflow: study failed products, form a grounded hypothesis with a cheapest validation experiment and kill conditions, track confidence |
| `executive/capital_ledger.py` | Human-reported cost and revenue ledger (Foundry never invents a figure) |
| `adapters/` | Thin pass-throughs to Hermes' `ctx.llm` and tool dispatch. Foundry never talks to a provider SDK directly |

## Tools exposed to Hermes

| Tool | What it does |
|---|---|
| `foundry_execute` | Run an objective through the full plan → gate → execute → critique loop |
| `foundry_discover_opportunity` | Research a market question with real web tools, then synthesise a grounded opportunity hypothesis |
| `foundry_list_opportunities` | Filter the backlog by status, confidence or failure category |
| `foundry_validate_opportunity` | Run the cheapest validation experiment for a backlog item |
| `foundry_capital` | Record or summarise real costs and revenue |
| `foundry_scorecard` | Show the per-tool track record |

Every handler returns a JSON string and never raises, per the Hermes plugin contract.

## Install

```bash
# inside your Hermes Agent plugins directory
git clone https://github.com/aminishereai/foundry.git
```

Hermes calls `foundry.register(ctx)` once at startup. Registration does no I/O, so a failure there can't slow Hermes down.

Optional environment variables pin models per role (`FOUNDRY_PLANNER_MODEL`, `FOUNDRY_PLANNER_PROVIDER`, `FOUNDRY_CRITIC_MODEL`, `FOUNDRY_CRITIC_PROVIDER`). Pinned models become the first tier, with the default fallback chain behind them.

## Example

```text
> foundry_execute {"objective": "Delete the old build/ folder"}
{
  "status": "confirmation_required",
  "objective": "Delete the old build/ folder",
  "reason": "Plan includes destructive tool(s) ['terminal']. Nothing was executed. Re-call foundry_execute with confirm_destructive=true after human review to proceed.",
  "proposed_steps": [{"tool_name": "terminal", "tool_args": {"command": "rm -rf build/"}, "reasoning": "..."}],
  "selected_candidate": {"approach_summary": "...", "confidence": 0.9},
  "considered_candidates": [...],
  "budget": {...}
}
```

(Illustrative: the `reason` text and response keys are what the gate returns; the plan itself comes from the LLM.)

## Design rules

- **Foundry owns no infrastructure.** All model calls and tool calls go through Hermes adapters.
- **Never fake a number.** Unknown model prices stay unknown, real and estimated cost are tracked separately, and capital entries must be human-reported.
- **Gate before dispatch.** Because Hermes expects one synchronous answer, the safety gate returns the full plan for review instead of pausing mid-run.
- **Retry only what a retry can fix.** Exceptions get one retry; a tool that ran and reported an error does not.

## Status

Experimental, built phase by phase (planner → economics → critic → retry and safety gate → opportunity research → scorecard). Next: automated tests with a fake Hermes context, and persisting budget across restarts.

## Author

Built by [Amin Giri](https://github.com/aminishereai).

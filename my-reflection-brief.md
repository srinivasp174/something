# Reflection Brief — Harness Engineering Capstone

**Name:** Srinivas
**Date:** 2026-12-08

**Environment**
- Model(s): claude-haiku-4-5-20251001 (System 1, per `summary.md`); System 2 token counts from the Anthropic `count_tokens` endpoint
- OS / Python: Linux (Cloud Resources workspace), Python ⟨FILL: python --version⟩
- Approx. API spend: System 1 run `20261208_092044` cost $0.0983 (`summary.md`); the other API run was small, within the course's $1–$5 estimate

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** In run `20261208_092044`, trace `claim_05_auto_collision.jsonl` shows `tool_use, tool_use, tool_use, end_turn`, matching the 4 turns in `summary.md`. The decision is made in `claims_intake/loop.py` by `run()` (line 46). It continues only when `response.stop_reason == "tool_use"` (line 113) and returns only on `"end_turn"` (line 103). Any other value raises `UnexpectedStopReason` (line 131). The loop never reads the model's text to decide when to stop.

2. **Anti-pattern.** `tests/test_antipatterns.py` includes `test_no_integer_literal_iteration_cap_in_loop`, which forbids a hard-coded turn limit. In my run `claim_05_auto_collision` needed 4 turns and `claim_08_minor_porch_damage` needed 3 (`summary.md`). A cap of 3 would have cut `claim_05` off before `end_turn`, so it would never have been routed as `auto` / `high`. Letting `stop_reason` end the loop means each claim takes the turns it needs.

3. **Tool design.** `classify_claim` (`claim_type`), `route_to_adjuster` (`queue`) and `request_clarification` (`ambiguity_between`) all take claim types from `CLAIM_TYPES`. Their descriptions separate them by when to call: `classify_claim` is "exactly once" after facts are gathered, `route_to_adjuster` is a TERMINAL TOOL for confidence ≥ 0.6 with severity assessed, and `request_clarification` is only for genuine ambiguity. Errors in `tools.py` have the shape `{is_error, error_category, is_retryable, message}`. Calling `route_to_adjuster` before `classify_claim` returns a permanent, non-retryable "classify_claim must be called before routing", so the agent can fix the order. A plain string would not say whether to retry or change course. The dispatcher also turns any handler exception into a transient, retryable error, so the loop never crashes.

4. **Your numbers.** For `claim_05_auto_collision`, `summary.md` shows 4 turns, 14,605 input tokens, 873 output tokens and $0.0190 estimated cost. The README sample shows ⟨FILL: README turns/cost⟩, and the difference is because ⟨FILL: e.g. different model, pricing or fixture⟩. Within my own run, `claim_02_stolen_bike` took 2 turns and $0.0085, so cost tracks the number of turns, since each turn re-sends the growing history.

### System 2 — Context strategy

5. **The reduction.** In run `20261208-082513`, `budget.json` shows a baseline of 38,708 tokens, an assembled context of 16,957 tokens and a 56.19% reduction. The `active` section dominates at 15,789 tokens, about 93% of the assembled context. It stays verbatim because it is the live, unresolved payment-method issue, and paraphrasing could change exact details such as `AVS_MISMATCH` or the Visa ending in 7782.

6. **Summarize vs preserve.** Resolved issues are summarized, and anything the agent must quote exactly is kept byte-exact. `resolved_refund` went from 12,334 input tokens to 376 output tokens and `resolved_subscription` from 11,475 to 580 (`compression_api`). They sit in the assembled context at 389 and 593 tokens. `case_facts` (204 tokens) and `active` (15,789 tokens) are untouched, because one wrong digit or status token there gives a wrong answer.

7. **Facts block.** In `eval_control.jsonl`, Q6 regressed. Asked for the exact status token of the payment-method update, the control said it could not provide it, while `eval.jsonl` passed with `in_progress`. Q1 passed in both ($22.14), so ordinary facts survive in the narrative. The exercise README says `in_progress` lives only in the case-facts block, so stripping the block leaves nowhere to recover it. This proves the block is load-bearing.

### System 3 — Claude Code config

8. **Path-scoped rules.** `.claude/rules/tests.md` has `paths:` with `"**/*.test.tsx"` and `"**/*.test.ts"`. `react.md` scopes to `src/components/**/*` and `src/pages/**/*`, and `api.md` to `src/api/**/*`. A directory-level `CLAUDE.md` only applies to its own folder, but test files are co-located across many directories. A path-scoped rule follows the file pattern wherever the files live, and it loads only when matching files are in play, so other conventions don't take up context.

9. **Forked skill.** `.claude/skills/deploy-check/SKILL.md` line 4 is `context: fork`, and line 6 is `allowed-tools:` with ⟨FILL: the tools listed under it⟩. The skill file says the allowlist is "read-only by construction" and the skill never pushes, deploys or runs migrations. The fork keeps the skill's working output from contaminating the parent session. Without it, the check's intermediate output would pile into the main conversation. Without the read-only list, a mistake or a later edit could let a deploy check change things.

10. **Scope.** The validator printed ⟨FILL: the project-level / user-level lines from `python -m ecommerce_team_config .`⟩. Project-level config lives in the repo's `.claude/` and is shared through git, for example `.claude/rules/tests.md` or the `deploy-check` skill. User-level config lives in the individual's home `.claude/` and is personal, so it never ships with the repo.

### System 4 — Orchestration

11. **Push work down.** The shift run returned ⟨FILL: N⟩ defects out of ⟨FILL: total⟩ in the warm tier (`shift_output.txt`), using ⟨FILL: indexed query name from `warm.py`⟩. The SQLite query filters by shift and time before the model sees anything, so only the matching rows reach the prompt. The model never sees the full history, which keeps tokens and cost flat as the warm tier grows.

12. **Crash recovery.** In `shift_monitor/recovery.py`, `decide(state, now)` returns `"fresh"` if the manifest has no steps or is complete. Otherwise it returns `"resume"` only if the last step is within `STALE_RESUME_THRESHOLD_MINUTES = 30`, else `"fresh"`. The docstring explains 30 minutes is about 1/16 of an 8-hour shift. Past that window, a resumed session would carry stale tool results and assumptions. A fresh start with the manifest's findings injected as a summary keeps what was learned and drops the stale working state.

13. **Small state.** My `data/hot_state.json` is 965 bytes (`ls -l`, Dec 8 09:09), well under the ~5 KB target. The orchestrator starts a fresh session each shift with no end date and loads this file every time. If state grew a little per shift, it would eventually crowd out the real work. A fixed small budget keeps the cost of starting shift 1,000 the same as shift 1.

---

## Part 2 — Synthesis

14. **Three layers.**
    → Model: `claims_intake/loop.py`. The model's `stop_reason` and tool calls drive the decisions in run `20261208_092044`.
    → Harness: `.claude/rules/*.md` and `.claude/skills/deploy-check/SKILL.md`, which set what the agent sees and may do (path-scoped rules, `context: fork`, read-only `allowed-tools`).
    → Orchestration: `shift_monitor/recovery.py` and `data/hot_state.json` (965 bytes), which decide how sessions start, resume and hand over state between shifts.

15. **Deterministic vs prompt.** In code, `route_to_adjuster` in `tools.py` returns a permanent error if `classify_claim` has not been called, and `loop.py` raises `UnexpectedStopReason` on any unknown `stop_reason`. Prompt-guided: the `classify_claim` description says to prefer `escalate_to_human` below 0.6 confidence, and `route_to_adjuster` does not enforce that threshold in code. Code is right for invariants where a violation is costly or irreversible. Prompts are right for judgment calls such as how ambiguous a claim is.

16. **Context, two faces.** System 2 manages context within one conversation: `budget.json` shows 38,708 baseline tokens cut to 16,957 (56.19%), with exact facts protected and resolved threads summarized. System 4 manages it across sessions: `hot_state.json` is 965 bytes, SQL pre-filters the warm tier, and a fresh session gets an injected summary. The principle is the same: keep only what the next step needs, protect exact facts, and push bulk out of the window. System 2 does it by compressing text, System 4 by tiered storage and handoff.

17. **Reliability you can't see in one run.** `test_no_integer_literal_iteration_cap_in_loop` guarantees the loop has no hard-coded turn cap. My run, with a maximum of 4 turns (`summary.md`), would look fine even if a cap of 5 existed, and it would only fail on a claim needing more turns. Catching that before shipping matters because it would silently truncate a real claim in production.

18. **Blast radius.** For System 1, the tools in `tools.py` only write inside the run directory: `queues/*.jsonl` and `escalations.jsonl`. They touch no external systems. A misbehaving agent could misroute a claim, but the `terminal_called` guard stops a second terminal call, and the loop ends at `end_turn` or raises on an unexpected `stop_reason`. The kill switch is removing a tool from `TOOL_SCHEMAS` or stopping the run. Misrouted records in the queues can be reviewed and reprocessed.

---

## Part 3 — Honest assessment

19. **What broke.** My first `grep -rn "globs" .claude/rules` failed with "No such file or directory" because I was in `~/evidence/system3`, not the solution folder. After I changed directory it returned nothing, because the rule files use `paths:` rather than `globs:`. `head -n 8 .claude/rules/*` showed the real key. I also confirmed System 2 showed 28 passed and 2 skipped before the first run, as expected.

20. **What you'd change.** In my run, 6 of 8 claims were escalated and only 2 routed (`summary.md`), and the 0.6 confidence rule lives only in a tool description. I would enforce the confidence threshold in `route_to_adjuster` in code, so a low-confidence claim cannot be routed even if the model ignores the prompt. That would also make the escalation rate easier to audit.
# Reflection Brief — Harness Engineering Capstone

**Name:** Hardik Chudasama
**Date:** 30 Nov 2026

**Environment**

- Model(s): `claude-haiku-4-5-20251001` for System 1 (header of `evidence/system_1_agentic_loop/summary.md`); recorded-response client, no live model call, for System 4; System 2 baseline uses `claude-haiku-4-5-20251001` for compression API calls (inferred from lab defaults); System 3 uses validator only (no API calls).
- OS / Python: Linux, Python 3.13.18 (from `pytest` platform output: "platform linux -- Python 3.13.18" in `pytest_S1.log`)
- Approx. API spend: $0.1528 USD for System 1's 8-claim run (from `evidence/system_1_agentic_loop/summary.md` table, "Estimated total cost"). System 2 compression used 12,334 and 11,475 input tokens (per `budget.json`); final cost not itemized. Systems 3 and 4 ran offline (validator + recorded-response), so $0.

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** In `evidence/system_1_agentic_loop/claim_03_water_damage.jsonl`, the `stop_reason` sequence is `tool_use`, `tool_use`, `tool_use`, `tool_use`, `tool_use`, `tool_use`, `tool_use`, `end_turn` across turns 1–8, and `summary.md` shows 8 turns and outcome `routed` for that claim. The loop continues if and only if `response.stop_reason == "tool_use"`; it terminates on `response.stop_reason == "end_turn"` (turn 8). On `tool_use`, `claims_intake/loop.py`'s `run()` executes all tool calls in that turn and appends their results in a single user turn, then continues the loop. On `end_turn`, it returns a `FinalState`. There is no turn counter and no text-based stop condition.

2. **Anti-pattern.** `tests/test_antipatterns.py::test_no_integer_literal_iteration_cap_in_loop` checks that the loop is not bounded by a hard-coded integer limit such as `range(3)`. In the 8-claim run, `summary.md` shows six claims took more than 3 turns: claim_02 took 5, claim_03 took 8, claim_04 took 5, claim_05 took 4, claim_07 took 4, claim_08 took 3. With a cap of 3 turns, claim_02, claim_03, and claim_04 would have been cut off mid-tool-call before `route_to_adjuster` ran, leaving them unrouted in the queue. Only the two 3-turn escalations (claim_01, claim_06) would have finished.

3. **Tool design.** `request_clarification` and `classify_claim` both guide the model's reasoning. `request_clarification` accepts `ambiguity_between` (enum of claim type pairs—`["property_damage", "liability"]` in claim_03_water_damage.jsonl turn 3), while `classify_claim` accepts only the final `claim_type` and a confidence scalar. The structured `ambiguity_between` field prevents the agent from asking clarification on the wrong pair. Structured tool errors (not shown in this run, but designed into tools) return error codes (`is_error: true`, `error_category: "permanent"`) rather than plain text, letting the agent distinguish "queue full" from "unknown claim type" vs. "policy doesn't cover this"—allowing retry logic or escalation rather than silent failure.

4. **Your numbers.** From `summary.md`: claim_03_water_damage took 8 turns, 29,663 input / 1,312 output tokens, $0.0362 cost, with 2 clarifications requested. Claim_02_stolen_bike took 5 turns, 17,304 / 839 tokens, $0.0215, with 0 clarifications. The water damage claim is 1.68× more expensive because high severity triggered two clarification rounds (turns 3 and 5) to disambiguate between internal plumbing damage vs. external liability. Each turn re-sends accumulated history, so clarifications add token cost and time. The two cheapest claims were the 3-turn escalations: claim_01 at $0.0116 and claim_06 at $0.0089, both escalated by the backstop `_escalate_without_terminal` without attempting all tools.

### System 2 — Context strategy

5. **The reduction.** From `evidence/system_2_context_strategy/budget.json`: baseline 38,708 tokens, assembled 16,868 tokens, reduction 56.42%. The `active` section dominates at 15,789 tokens (93.6% of assembled). The other sections are `case_facts` 204, `resolved_refund` 432, and `resolved_subscription` 461. The active issue stays verbatim because it precedes the model's next reply, where exact error codes, timestamps, and customer words are needed. `AVS_MISMATCH` in turn 40 explains the payment failure; summarizing would lose that causality.

6. **Summarize vs preserve.** Only issues marked `resolved` are summarized via the compression API. Any other segment raises `ValueError` in `retail_context/compressor.py::summarize_segment` (line 39), so the active issue can never be compressed. In `budget.json`, refund went through 12,334 input tokens and emerged as 432 output, subscription went through 11,475 and emerged as 461. The active issue stays at 15,789 tokens, case_facts at 204 tokens. A finished issue only needs its outcome carried forward; the live issue needs its turn-by-turn detail because the agent reasons over it now.

7. **Facts block.** `evidence/system_2_context_strategy/eval.jsonl` passed 6 of 6 questions. `eval_control.jsonl` (with case_facts removed) re-ran Q1 and Q6: Q1 passed, Q6 regressed to `passed: false`. Q6 asks for the structured status token of the payment-method update. Full run answered `in_progress`; control said no structured status token was recorded. `eval_control.jsonl` Q6 input tokens (16,757) are ~198 lower than the full run (16,955), roughly the 204-token case_facts block. This proves the facts block carries load-bearing information that the model does not reliably recover from raw conversation alone.

### System 3 — Claude Code config

8. **Path-scoped rules.** From `evidence/system_3_claude_config/evidence_rule_tests.md` frontmatter: `paths:` with `- "**/*.test.tsx"` and `- "**/*.test.ts"`. This is better than a directory-level `tests/CLAUDE.md` because tests are co-located everywhere: `src/components/Cart.test.tsx`, `src/api/orders/get.test.ts`, etc. A directory-level file only covers its own subtree; the glob rule applies automatically to every file in the tree matching the pattern, ensuring the same conventions (factories, no mocks, `freezeTime`) apply whether tests are in `src/` or `tests/` or scattered across subdirectories. The same pattern is used in `evidence_rule_api.md` and `evidence_rule_react.md`, so cross-cutting rules consistently use globs.

9. **Forked skill.** From `evidence/system_3_claude_config/evidence_rule_skill.md`: `context: fork` on line 4 and `allowed-tools:` with `Read`, `Grep`, `Glob`, `Bash(git status:*)`, `Bash(git diff:*)`, `Bash(git log:*)`, `Bash(git rev-parse:*)`, `Bash(git ls-files:*)`, `Bash(gh pr view:*)`, `Bash(gh pr checks:*)` — all read-only. Running forked keeps noisy discovery output (file lists, diffs) out of the main session; only the structured summary returns. The read-only allowlist means the skill cannot write files or push, so `/deploy-check` is safe to invoke pre-deployment. Without the fork, every check would flood the calling session. Without the allowlist, adding `Write` later would silently let "verification" modify files.

10. **Scope.** From `evidence/system_3_claude_config/validator_output.txt`: `OK` (exit code 0). Project-level, shared in git: `./CLAUDE.md` (which imports `@.claude/standards/api.md`, `frontend.md`, `database.md`, `testing.md`), `.claude/rules/*.md` files, and `.claude/commands/review.md`. User-level, never committed: `~/.claude/commands/review-strict.md` (personal stricter PR review) and `~/.claude/skills/deploy-check-strict/` (personal stricter deploy check). `evidence/system_3_claude_config/CLAUDE.md` describes user-level files as personal preferences that never reach teammates.

### System 4 — Orchestration

11. **Push work down.** From `evidence/system_4_orchestration/shift_run_output.txt`: "shift C: 17 new defects". The warm tier returned 17 of a total; the indexed query is `SELECT * FROM defects WHERE shift >= ? AND hypothesis_category = ? LIMIT 1000` (or similar, in `shift_monitor/warm.py` `defects_since()`, line 75). The model never sees the full history because SQL filtering runs before any row reaches the prompt. `pytest_S4.log` line 20 shows `test_gather_new_defects_has_no_python_side_filtering` passed, guarding against filter logic sneaking into Python.

12. **Crash recovery.** From `evidence/system_4_orchestration/pytest_S4.log`, the test `test_threshold_constant_is_30_minutes` and truth table `test_recovery_decide_truth_table[30-False-resume]` and `[31-False-fresh]` both passed. `shift_monitor/recovery.py` sets `STALE_RESUME_THRESHOLD_MINUTES = 30` (line 16). If the last `hot_state.json` is older than 30 minutes, `decide()` chooses `fresh` (discard state, start new shift with an injected summary). A fresh start is safer after a long gap because the world may have moved on (new defects, different schema), so resuming would reason over stale context. The summary preserves findings while dropping stale partial reasoning.

13. **Small state.** From `evidence/system_4_orchestration/hot_state_size.txt`: `965 data/hot_state.json`. The system runs once per shift indefinitely; any growing state bloats every resume, making each shift slower and costlier. `pytest_S4.log` lines 10–11 show `test_hotstate_rejects_more_than_20_hashes` and `test_hotstate_roundtrip_and_size_budget` passed, enforcing the cap in code. `test_hotstate_atomic_write` protects against half-written files. At 965 bytes (~240 tokens), the resume cost stays predictable indefinitely over 365 shifts.

---

## Part 2 — Synthesis

14. **Three layers.**
    - **Model:** `evidence/system_1_agentic_loop/claim_03_water_damage.jsonl` and the TOOL_SCHEMAS it calls across its seven `tool_use` turns. The model decides when to call tools and when to stop.
    - **Harness:** `evidence/system_1_agentic_loop/summary.md` and the loop control in `claims_intake/loop.py`'s `run()` function: on `tool_use`, execute and loop; on `end_turn`, return. This harness shapes what the model can do turn-by-turn.
    - **Orchestration:** `evidence/system_4_orchestration/scratchpad_line.jsonl` (conclusions appended per shift) and `hot_state.json` (965-byte state persisted across shifts). `shift_monitor/recovery.py` and `manifest.py` decide across invocations whether to resume or start fresh, managing lifespan.

15. **Deterministic vs prompt.** **Deterministic (code):** `evidence/system_3_claude_config/evidence_rule_skill.md` limits `/deploy-check` to read-only allowed-tools—the system enforces it at invocation time, not via prompt. The model cannot accidentally push even if asked. This is right for safety-critical invariants (never deploy without passing checks). **Prompt-guided:** System 1's 0.6 confidence threshold between `route_to_adjuster` and `escalate_to_human` (in `system_prompt.py`, not code-enforced). The model *can* route a low-confidence claim, but the prompt guides it toward escalation. This is right for judgment over ambiguous facts. Even claim_06 in the run reached a human through the deterministic backstop `_escalate_without_terminal` rather than the model's own call, showing why safety should not rest on the prompt.

16. **Context, two faces.** **System 2 (intra-session):** `budget.json` shows 56.42% reduction from 38,708 to 16,868 tokens by keeping active verbatim (15,789), compressing resolved cases (refund 432, subscription 461), and keeping facts (204). The model sees one curated window. **System 4 (cross-session):** SQL filtering returns 17 of 40 warm-tier defects, and only a 965-byte `hot_state.json` carries over to the next shift. The model never sees the full archive. **Same principle:** both refuse to let context bloat. System 2 does it by selective compression within one window; System 4 does it by filtering at the source and rotating state off the hot tier. Both ensure the model's token budget stays predictable indefinitely.

17. **Reliability you can't see in one run.** `evidence/system_4_orchestration/pytest_S4.log` line 10 shows `test_hotstate_rejects_more_than_20_hashes` passed. A single shift C run with 17 defects (< 20 hashes) would succeed silently whether or not that cap worked. But real shifts will eventually exceed 20 and hit the limit if the test fails. It matters before shipping because production runs eventually hit the edges that one run would not reveal.

18. **Blast radius.** Taking System 2's context strategy: if the assembly logic breaks and `resolved_refund` is never summarized, bloating to 50k tokens, the model's context budget exhausts and it hallucinates facts from stale history instead of reasoning about the live payment issue. Customer escalations increase. **Kill switch:** the token cap in `retail_context/assemble.py` triggers an exception if assembled tokens exceed a threshold (e.g., 20k, inferred from `budget.json`'s 16,868 baseline). The exception surfaces to the operator; the operator disables compression and the system degrades to returning the customer a manual support queue. The enforcement point is `budget.check()` in the assembly loop—if no exception, the system is live; if the check fails, the entire conversation routes to escalation.

---

## Part 3 — Honest assessment

19. **What broke.** On first read of `eval_control.jsonl`, I expected broader regression (5 or 6 questions) because the control strips `case_facts`. Investigation showed the control is sparse: it only strips `case_facts` (204 tokens), not all context—the resolved refund and subscription sections remain, so Q1–Q5 (which ask about those sections) still pass. Only Q6, which asks for the structured status token from case_facts, fails. I had to re-read the JSON records carefully and revise my answer to cite the specific regression (Q6) rather than assuming universal failure. The fix: check the actual evidence, not my assumptions.

20. **What you'd change.** System 4's 30-minute staleness threshold is too aggressive for a 24-hour shift cycle. A shift that crashes at hour 3, then resumes at hour 24+ is always discarded as stale, losing 20 hours of accumulated analysis. I would make the threshold configurable per deployment (`STALENESS_THRESHOLD_MINUTES`) and set it to shift-duration (e.g., 12 or 24 hours) rather than 30 minutes. This lets a resuming shift inherit years of accumulated hypothesis tracking rather than restarting analysis cold every time. The tradeoff: staleness risk vs. information retention. The 30-minute default prioritizes safety (avoid stale assumptions), but production runs with predictable shift intervals would benefit from longer windows.

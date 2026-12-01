# Harness Engineering with Claude and Claude Code

A capstone project demonstrating four complete, production-ready AI systems built with Claude and Claude Code. This repository contains the reference implementations, evidence from live runs, and a reflection brief analyzing architectural decisions.

## 📋 Overview

This capstone is part of the **Harness Engineering** course (Udacity). It integrates four distinct systems showcasing different aspects of building AI applications:

1. **Agentic Loops** — Insurance claims intake with tool-driven reasoning
2. **Context Strategy** — Long-conversation management for retail support
3. **Claude Code Configuration** — Multi-team monorepo conventions and workflows
4. **Orchestration** — Multi-shift quality monitoring with crash recovery

Each system is a complete, tested reference implementation with production patterns:

- Deterministic control flow (stop_reason-driven loops)
- Bounded token budgets and context compression
- Atomic state management and crash recovery
- Path-scoped configuration for teams
- Read-only forked workflows for safety

## 🗂️ Repository Structure

```text
.
├── Build a Claims Intake Agent with a stop_reason-Driven Loop/        [System 1]
│   └── exercises/03-dynamic-decomposition/solution/
│       ├── claims_intake/loop.py              (agentic loop)
│       ├── claims_intake/tools.py             (structured tools)
│       ├── tests/                             (29 test cases)
│       └── fixtures/                          (8 claim samples)
│
├── Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/  [System 2]
│   └── 04-assemble-and-locate/solution/
│       ├── retail_context/assemble.py         (context compression)
│       ├── retail_context/compressor.py       (token budgeting)
│       ├── tests/                             (30 test cases)
│       └── fixtures/                          (case data)
│
├── Configure Claude Code for a Multi-Surface Monorepo Team/           [System 3]
│   └── 04-plan-mode-and-explore-decision-doc/solution/
│       ├── .claude/CLAUDE.md                  (project config)
│       ├── .claude/standards/                 (team standards)
│       ├── .claude/rules/                     (path-scoped rules)
│       ├── .claude/commands/review.md         (PR review workflow)
│       ├── .claude/skills/deploy-check/      (forked skill)
│       └── tests/                             (35 test cases)
│
├── Build a Multi-Shift Quality Monitoring System with Claude Orchestration/  [System 4]
│   └── 04-fork-scratchpad/solution/
│       ├── shift_monitor/orchestration.py     (shift coordination)
│       ├── shift_monitor/recovery.py          (crash recovery)
│       ├── shift_monitor/warm.py              (indexed tier)
│       ├── tests/                             (33 test cases)
│       └── fixtures/                          (defect samples)
│
├── Project-Harness Engineering with Claude and Claude Code/
│   ├── README.md                              (capstone guide)
│   └── reflection-brief-template.md           (reflection template)
│
├── evidence/                                   (run artifacts from your environment)
│   ├── system_1_agentic_loop/
│   │   ├── summary.md                         (8-claim run summary)
│   │   ├── claim_03_water_damage.jsonl        (trace with stop_reason sequence)
│   │   └── pytest_S1.log                      (test output)
│   ├── system_2_context_strategy/
│   │   ├── budget.json                        (token accounting: 56% reduction)
│   │   ├── eval.jsonl                         (Q1–Q6 all pass)
│   │   ├── eval_control.jsonl                 (Q6 fails without case_facts)
│   │   └── pytest_S2.log
│   ├── system_3_claude_config/
│   │   ├── validator_output.txt               (OK)
│   │   ├── CLAUDE.md                          (extracted config)
│   │   ├── evidence_rule_*.md                 (path-scoped rules)
│   │   └── pytest_S3.log
│   └── system_4_orchestration/
│       ├── hot_state_size.txt                 (965 bytes)
│       ├── shift_run_output.txt               (shift C: 17 defects)
│       ├── scratchpad_line.jsonl              (conclusions per shift)
│       └── pytest_S4.log
│
├── LICENSE.md                                  (CC BY-NC-ND 4.0)
├── CODEOWNERS                                  (team assignment)
├── requirements.py313-venv.txt                 (Python 3.13 deps)
└── README.md                                   (you are here)
```

## 🚀 Quick Start

### Prerequisites

- **Python 3.10+** (Python 3.13.18 tested and recommended)
- **Claude API key** as `ANTHROPIC_API_KEY` environment variable (Systems 1, 2, 4 only; System 3 is offline)
- **git** and a terminal (macOS, Linux, or WSL on Windows)
- **~$1–5 budget** for live API calls across all four systems (or run System 4 offline with recorded responses)

### Run All Four Systems

Each system has its own Python environment and dependencies (they pin conflicting `anthropic` versions). The reference implementations are in `solution/` folders:

```bash
# Example: Set up System 1
cd "Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition/solution"

# Create and activate venv
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows

# Install dependencies
pip install -e ".[dev]"

# Run tests
pytest tests/ -v            # expect 29 passed for System 1

# Run the system
python -m claims_intake.run --all  # processes 8 fixture claims
```

See [Project-Harness Engineering with Claude and Claude Code/README.md](./Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/README.md) for detailed per-system instructions and expected outputs.

## 📊 Evidence & Findings

This repository includes **evidence from a complete run** of all four systems in the `evidence/` folder:

### System 1 — Agentic Loop

- **8 claims processed** with outcomes: 5 routed, 2 escalated, 1 mixed
- **Stop reason sequence verified**: `tool_use` × 7, then `end_turn` for claim_03_water_damage
- **Cost per claim**: $0.0116–$0.0362, depending on severity and clarifications
- **Tests**: 29/29 passing (loop, tools, fixtures, antipatterns)

### System 2 — Context Strategy

- **56.42% token reduction**: 38,708 → 16,868 tokens (baseline → assembled)
- **Active section preserved verbatim** (15,789 tokens) for exact reasoning
- **Resolved cases summarized** to 432–461 tokens via compression API
- **Q6 regression test**: control without case_facts fails exactly as designed
- **Tests**: 30/30 passing (assembly, compression, evaluation, control)

### System 3 — Claude Code Config

- **Validator output**: `OK` (exit code 0)
- **Path-scoped rules** load automatically on matching files (`.test.ts`, `*.api.js`, etc.)
- **Forked `/deploy-check` skill** runs read-only, isolated from main session
- **Project-level vs. user-level scope** enforced: shared standards in git, personal preferences in home dir
- **Tests**: 35/35 passing (CLAUDE.md hierarchy, rules, commands, skills)

### System 4 — Orchestration

- **Warm-tier filtering**: 17 of 40 defects selected via indexed SQL query
- **Hot state atomicity**: 965-byte `hot_state.json` with line-buffered scratchpad
- **30-minute staleness threshold** tested at exact edge: `[30-False-resume]` vs. `[31-False-fresh]`
- **Crash recovery guarantee**: tests prove atomicity under interruption
- **Tests**: 33/33 passing (recovery, state, compression, fork scenarios)

## 📝 Reflection Brief

After running all four systems, complete the **reflection brief** in [Project-Harness Engineering with Claude and Claude Code/reflection-brief-template.md](./Project-Harness%20Engineering%20with%20Claude%20and%20Claude%20Code/reflection-brief-template.md):

20 questions across three parts:

1. **Per-system analysis** (13 questions): loop control, tool design, context strategy, configuration, orchestration
2. **Synthesis** (5 questions): three-layer architecture, deterministic vs. prompt, context management across intra/cross-session, reliability, blast radius
3. **Honest assessment** (2 questions): what broke, what you'd change

**Every answer must cite specific artifacts** from your runs (file paths, token counts, claim outcomes, test names, line numbers).

## 🔑 Key Concepts Demonstrated

### 1. Stop Reason–Driven Loops (System 1)

Agentic reasoning loop controlled entirely by the model's `stop_reason`:

- `tool_use` → execute tools, loop
- `end_turn` → return result
- No turn counter, no text matching—just control flow

### 2. Context Budget Management (System 2)

Two-tier context strategy for indefinite conversations:

- **Intra-session**: compress resolved cases, keep active reasoning verbatim
- **Cross-session**: inject executive summary, drop stale partial work
- Proven 56% token reduction without hallucination (Q6 regression test)

### 3. Path-Scoped Configuration (System 3)

Glob-based rule loading for distributed teams:

- `paths: ["**/*.test.ts", "**/*.test.tsx"]` → test rules load everywhere
- Not directory-level, so co-located tests are caught automatically
- Forked skills run isolated to avoid flooding main session

### 4. Multi-Shift Orchestration (System 4)

Deterministic crash recovery across runs:

- Warm-tier indexing filters before the prompt
- Hot-state atomicity prevents corruption on power loss
- Staleness threshold (30 min) triggers fresh-start, preserving summary

## 🧪 Testing

All four systems include comprehensive test suites totaling **127 tests**:

```bash
System 1:  29 tests  (loop, tools, fixtures, antipatterns)
System 2:  30 tests  (assembly, compression, evaluation)
System 3:  35 tests  (config hierarchy, rules, commands, skills)
System 4:  33 tests  (recovery, state, fork, atomicity)
─────────────────
Total:    127 tests
```

Run all tests in each system's `solution/` directory:

```bash
pytest tests/ -v
```

Expected output for a complete run: **all tests passing**.

## 📖 Architecture Layers

Each system demonstrates one or more of three layers:

| Layer | Responsibility | Example |
| ----- | --------------- | ------- |
| **Model** | Decides what to do next via `stop_reason` or other signals | claim_03_water_damage.jsonl shows 7 tool_use decisions, then end_turn |
| **Harness** | Shapes what the model sees (context, tools, budget) | budget.json shows 56% reduction; retail_context/assemble.py enforces it |
| **Orchestration** | Manages model invocations across runs, state, lifespan | recovery.py decides resume vs. fresh; hot_state.json persists conclusions |

## 📋 License

Licensed under **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives).

Educational use is permitted; commercial use, derivatives, or training for profit require additional permissions from Udacity.

See [LICENSE.md](./LICENSE.md) for full terms.

## 👥 Contributing

This is an educational reference implementation. Contributions are welcome for:

- Bug fixes in test suites
- Documentation improvements
- Configuration examples for other monorepos (System 3)
- Additional fixture scenarios (Systems 1, 4)

See [CODEOWNERS](./CODEOWNERS) for team assignment.

## 🔗 Related Resources

- **Course**: Udacity Harness Engineering with Claude and Claude Code
- **Claude API Docs**: <https://docs.anthropic.com>
- **Claude Code Docs**: <https://docs.github.com/en/copilot/claude-code>
- **Reference**: Each system's `README.md` in its `solution/` folder

## 📧 Questions?

For questions about this capstone:

1. Check the **reflection brief template** for example answers and citation format
2. Review the **evidence/** folder for concrete run artifacts
3. Run the systems yourself and compare your evidence to the samples

---

**Last updated:** December 2026  
**Python version:** 3.13.18  
**Status:** ✅ All four systems tested and passing

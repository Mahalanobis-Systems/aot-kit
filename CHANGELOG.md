# Changelog

All notable changes to aot-kit. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning](https://semver.org/) as described in
[CONTRIBUTING.md](CONTRIBUTING.md#versioning). A release lists the optimizations it adds or
changes, and credits whoever contributed them.

## Unreleased

## 0.7.0 — 2026-12-11

- 27 cards are revised from the Dec 2-11 refinements, with 121 new sources (each dated, quoted and
  located in its entry; 71 of them contradict or are mixed on the entry): fail-soft tools (2.b.i, 3
  new sources), bound tool output (2.c.i, 7), few-shot examples (3.a.i, 5), restructure the system
  prompt (3.a.iv, 4), mask tools instead of removing them (3.b.ii, 5), self-discover reasoning
  (3.c.i, 4), filesystem checkpoints (4.b.i, 4), initializer and maintainer agents (4.b.ii, 4),
  episodic memory (4.c.i, 5), skill library (4.c.ii, 4), discrete phase separation (5.c.i, 5),
  oracle-worker escalation (6.a.i, 6), parallel read-only tools (6.b.i, 3), LLM map-reduce (6.b.ii,
  5), code-then-execute (6.c.i, 4), plan-then-execute (6.c.ii, 5), size run budgets (7.b.iii, 3),
  reflection loop (7.c.i, 4), self-critique evaluator (7.c.ii, 4), graph of thought (7.c.iv, 3),
  language agent tree search (7.c.v, 4), multi-agent debate (7.c.vi, 5), tree of thought (7.c.vii,
  4), continuous task loop (7.d.i, 5), inversion of control (7.d.ii, 6), tune the search tool
  (8.b.i, 4) and make the final answer extractable (9.b.i, 6). Contributed by the Mahalanobis
  Systems maintainers.

## 0.6.0 — 2026-12-01

- 33 cards are revised from the Nov 20 - Dec 1 refinements and the Nov 24 and Dec 1 reviews, with
  141 new sources (each dated, quoted and located in its entry; 68 of them contradict or are mixed
  on the entry): model and effort per call site (1.b.i, 4 new sources), reduce the tool surface
  (2.a.i, 4), rewrite the tool surface (2.a.ii, 3), choose the action interface (2.a.iii, 4), tool-use
  guidance (2.b.ii, 4), avoid few-shot ruts (3.a.ii, 4), dynamic context injection (3.a.iii, 3),
  cache-stable prefix (3.b.i, 4), multi-window task state (4.b.iii, 5), staged compaction (5.a.i, 4),
  ground queries in the schema (5.b.i, 4), isolated sub-agent context (5.c.ii, 4), multi-agent for
  breadth (6.b.iii, 4), semantic-layer routing (7.a.i, 3), prompt chaining with gates (7.a.ii, 4),
  detect loops and stalls (7.b.i, 4), keep errors in context (7.b.ii, 5), track task progress
  (7.b.iv, 4), evaluator-optimizer loop (7.c.iii, 8), ReAct loop (7.d.iii, 4), choose the retriever
  (8.a.i, 5), surface unreadable information (8.a.ii, 5), external verifier feedback (9.a.i, 4),
  verify citations (9.a.ii, 4), false-success detector (9.b.ii, 4), verify completion (9.b.iii, 4),
  no self-written tests (9.c.i, 6), samples before verification (9.c.ii, 4), audit a verifier
  cascade (9.c.iii, 4), test-first fail-to-pass (9.c.iv, 6), constrain agent reach (10.a.i, 4),
  risky-action policy (10.b.i, 4) and contain untrusted input (10.c.i, 4). Contributed by the
  Mahalanobis Systems maintainers.
- Correction that narrows numbers to what the sources measured: restructure the system prompt
  (3.a.iv) names the model behind the expert-profile result (Gemini 3.8 Flash at low thinking), says
  the 46.7% against 56.7% tool-using result is for one profile, gives cost per successful API call
  rather than per answer, attributes the whole 89.4% to 100% test-pass gain to Codex CLI, scopes the
  credential-misuse rates to the non-paired gates and the models they were measured under, and says
  the one-line prompt's 27.9% API failures were on SuperGPQA's first, unretried pass. Contributed by
  the Mahalanobis Systems maintainers.

## 0.5.0 — 2026-11-20

- 27 cards are revised from the Nov 11-19 refinements and the Nov 17 review, with 111 new
  sources (each dated, quoted and located in its entry; 66 of them contradict or are mixed on the
  entry): bound tool output (2.c.i, 4 new sources), fail-soft tools (2.b.i, 4), few-shot examples
  (3.a.i, 4), restructure the system prompt (3.a.iv, 4), self-discover reasoning (3.c.i, 4),
  filesystem checkpoints (4.b.i, 4), initializer and maintainer agents (4.b.ii, 4), episodic
  memory (4.c.i, 4), skill library (4.c.ii, 4), discrete phase separation (5.c.i, 4),
  oracle-worker escalation (6.a.i, 7), parallel read-only tools (6.b.i, 4), LLM map-reduce
  (6.b.ii, 5), code-then-execute (6.c.i, 4), plan-then-execute (6.c.ii, 4), size run budgets
  (7.b.iii, 4), reflection loop (7.c.i, 4), self-critique evaluator (7.c.ii, 4), graph of thought
  (7.c.iv, 3), language agent tree search (7.c.v, 4), multi-agent debate (7.c.vi, 4), tree of
  thought (7.c.vii, 4), continuous task loop (7.d.i, 4), inversion of control (7.d.ii, 4), tune
  the search tool (8.b.i, 4), link large schemas (8.b.ii, 4) and make the final answer
  extractable (9.b.i, 4). Contributed by the Mahalanobis Systems maintainers.
- Corrections that narrow numbers to the models the sources measured: keep errors in context
  (7.b.ii) names the DeepSeek V4 and Qwen 3.7 models behind its recovery results and adds the
  DeepSeek-only control; avoid few-shot ruts (3.a.ii) says its 11-22% batch effect is for 4-9B
  open-weight models (6-15% for 14-32B); mask tools instead of removing them (3.b.ii) says
  tool_addition and tool_removal are a beta on listed recent models only, and that the pruning
  study's cost difference was inconclusive. Contributed by the Mahalanobis Systems maintainers.

## 0.4.0 — 2026-11-10

- New technique: write a fail-to-pass test before the fix, and harden it against wrong fixes
  (9.c.iv, Tier 3, proposed), with 7 sources. A coding agent writes its reproduction test before
  any source edit; the test is kept only if it fails on the current code, then test and fix are
  hardened against wrong candidate fixes. Contributed by the Mahalanobis Systems maintainers.
- 28 cards are revised from the Nov 10 review, with 134 new sources (each dated, quoted and
  located in its entry): model and effort per call site (1.b.i, 7 new sources), reduce the tool
  surface (2.a.i, 4), rewrite the tool surface (2.a.ii, 4), choose the action interface (2.a.iii,
  5), tool-use guidance (2.b.ii, 4), avoid few-shot ruts (3.a.ii, 4), dynamic context injection
  (3.a.iii, 4), cache-stable prefix (3.b.i, 5), mask tools instead of removing them (3.b.ii, 4),
  multi-window task state (4.b.iii, 5), staged compaction (5.a.i, 7), ground queries in the schema
  (5.b.i, 4), isolated sub-agent contexts (5.c.ii, 4), multi-agent only for breadth (6.b.iii, 6),
  prompt chaining with gates (7.a.ii, 4), detect loops and stalls (7.b.i, 7), keep errors in
  context (7.b.ii, 4), track task progress (7.b.iv, 4), evaluator-optimizer loop (7.c.iii, 6),
  ReAct loop (7.d.iii, 5), choose the retriever (8.a.i, 5), external verifier feedback (9.a.i, 5),
  verify completion (9.b.iii, 6), samples before verification (9.c.ii, 5), audit a verifier-gated
  cascade (9.c.iii, 4), constrain agent reach (10.a.i, 4), gate risky actions (10.b.i, 4) and
  contain untrusted input (10.c.i, 4). Contributed by the Mahalanobis Systems maintainers.

## 0.3.0 — 2026-11-03

- 11 cards are rewritten, with a sharper summary and how-to and 53 new sources (each dated, quoted
  and located in its entry): size run budgets (7.b.iii, 5 new sources; set caps from successful
  runs and show the agent the budget left), make the final answer extractable (9.b.i, 4), restructure
  the system prompt (3.a.iv, 4), link large schemas by exploration (8.b.ii, 5; first check the
  schema really is too large to load whole), tune the search tool (8.b.i, 4; a reader that keeps the
  pages it opens), bound tool output (2.c.i, 5; cut by whole lines or records, never by character
  position), route metric questions through a semantic layer (7.a.i, 12), verify citations claim by
  claim (9.a.ii, 4), triage false success with a trained detector (9.b.ii, 4; never show the judge
  the agent's own success claim), and surface information the source holds but the agent cannot read
  (8.a.ii, 4). Contributed by the Mahalanobis Systems maintainers.
- 9.c.i is narrowed and renamed "Drop ad-hoc test-writing prompts; tell test-heavy models not to
  write tests" (was "Don't prompt agents to write their own tests"), with 2 new sources; a test
  written before the fix and shown to fail is a different change. Contributed by the Mahalanobis
  Systems maintainers.

## 0.2.0 — 2026-10-26

- 20 optimizations go from outline to full card, with a summary, a how-to and the signals that say
  each applies, backed by 122 new sources (each dated, quoted and located in its entry): few-shot
  examples (3.a.i), self-discover reasoning (3.c.i), filesystem checkpoints (4.b.i),
  initializer and maintainer agents (4.b.ii), episodic memory (4.c.i), skill library (4.c.ii),
  discrete phase separation (5.c.i), oracle-worker escalation (6.a.i), parallel read-only tools
  (6.b.i), LLM map-reduce (6.b.ii), code-then-execute (6.c.i), plan-then-execute (6.c.ii),
  reflection loop (7.c.i), self-critique evaluator (7.c.ii), graph of thought (7.c.iv),
  language agent tree search (7.c.v), multi-agent debate (7.c.vi), tree of thought (7.c.vii),
  continuous task loop (7.d.i) and inversion of control (7.d.ii). Contributed by the
  Mahalanobis Systems maintainers.
- 5 cards gain new sources: model and effort per call site (1.b.i, 3 sources), fail-soft tools
  (2.b.i, 4), multi-window task state (4.b.iii, 1: Knowledge Graph of Thoughts on GAIA, a mixed
  result), evaluator-optimizer loop (7.c.iii, 4), and samples before verification (9.c.ii, 1: Ghosal
  et al. 2025, "Mirage of Test-Time Scaling"), whose how-to now says that at a fixed thinking budget,
  parallel traces with a majority vote beat forcing one trace to think longer. Contributed by the
  Mahalanobis Systems maintainers.

## 0.1.0 — 2026-10-23

The first public release.

- 60 agent optimizations, one Claude Code skill each, listed by evidence tier: 3 Hygiene,
  14 Reliability, 22 Tuning and 21 Restructuring. Each skill says what the change is, the signals
  in an agent's code, traces and eval results that say it applies, how to measure it at its tier's
  evidence gate (with [aot-evals](https://github.com/Mahalanobis-Systems/aot-evals)), its expected
  impact, and its evidence. All are placeholders for now: each ends with a **To build** checklist
  for detecting, applying and measuring the change.
- `library/` holds the record behind them: one entry per optimization with every source of
  evidence, dated and quoted in its own numbers. The skills and the public library at
  [mahalsystems.ai/aot/optimizations](https://mahalsystems.ai/aot/optimizations/) are generated
  from it, and each release attaches its data as `library.json`.
- Contributions are welcome: new evidence, corrections and results from real agents. See
  [CONTRIBUTING.md](CONTRIBUTING.md).

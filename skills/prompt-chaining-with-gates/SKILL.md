---
name: prompt-chaining-with-gates
description: "AOT optimization 7.a.ii (Tier 4, Restructuring): Prompt chaining with gate checks. Placeholder. Use when an agent shows: Stage outputs; gate failures by category (format-only, such as valid JSON inside a markdown fence, against schema or value violations); retries per stage; the whole chain rerun when one step fails; intermediates validated only at the end of the chain; blocks a reviewer judged unnecessary, per gate; schema-valid outputs that a later task check or reviewer rejected."
---

<!-- Generated from library/entries/prompt-chaining-with-gates.yaml by tools/render_skills.py. Edit the entry, not this part. -->

# Prompt chaining with gate checks

> **Placeholder.** Generated from `library/entries/prompt-chaining-with-gates.yaml` (entry 7.a.ii). It
> describes the optimization; it does not yet walk an agent through applying it. The tier is proposed. See **To build** below.

| | |
|---|---|
| Id | 7.a.ii |
| Earlier id | P13 (Workflow Patterns, from the master cookbook) |
| Tier (proposed) | 4 (Restructuring): it decomposes one call into a gated chain |
| Categories | Orchestration: Routing |
| Change | workflow / orchestration |

## What it is

Split a cleanly decomposable task into a fixed chain of model calls with a code check between steps, and rerun only the step that fails. Give each call one goal; gate with a schema check, an assertion or a run against the real system, and use an LLM check only for criteria code cannot check. It pays only on tasks beyond what one call or one agent does reliably: on coding tasks a current strong model mostly solved alone, a three-call chain cost 3.2 times as much and took 3.2 times as long for no gain, while on one vendor's deployed workflow of more than 200 steps, per-step gates with bounded rework and a state machine raised an agent's unattended completion from 50% to 75% (60% for a longer prompt with more retries at matched compute), and on recurring tasks a fixed program was far cheaper and more consistent than an agent loop. Gates misfire: 37% of halts in one study and 64% of rule blocks and 68% of rule-plus-checker blocks in another (pooled over six models) were unnecessary, schema-valid outputs often still failed the task check, and where a chain beat one call the gain came mostly from the split rather than from the gate (one study, small models).

## When it applies

- **In the code:** A fixed sequence of model calls with checks between them rather than one prompt.
- **In traces:** Stage outputs; gate failures by category (format-only, such as valid JSON inside a markdown fence, against schema or value violations); retries per stage; the whole chain rerun when one step fails; intermediates validated only at the end of the chain; blocks a reviewer judged unnecessary, per gate; schema-valid outputs that a later task check or reviewer rejected.
- **In eval results:** Per-stage and end-to-end quality.
- **Judge:** Rate each stage's output.
- **Probes:** Inputs that should fail at each gate.

## How (outline)

1. Start from a single call tuned with the same effort on the same model, and for a recurring or long task also from the agent loop given the same budget as a longer prompt with more retries; chain only if the task splits cleanly into fixed steps and the baseline fails on it. On coding tasks a current strong model mostly solved alone, a planner, coder and reviewer chain cost 3.2 times as much, took 3.2 times as long and solved no more; a cheap model in the planner and reviewer roles left it dearer, slower and 8.1 points less accurate than the single call, so to save cost choose the model per task first (1.b.i). Against an agent loop on recurring analytics tasks, a fixed program with model calls only at judgment points used about 70 times fewer input tokens and a third of the runtime, and was correct on every run. On a deployed requirements-to-design workflow of more than 200 steps, replacing one long-prompt agent with a state machine and per-activity gates with bounded rework raised unattended completion from 50% to 75% and cut latency from 440 to 250 minutes, while a longer prompt and more retries at matched compute reached 60% (the vendor's own system, model not named).
2. Give each step one goal and a typed handoff the next step can validate against a schema, and validate it right after the call that produced it, before the next call: in one study an unvalidated intermediate failed only at final assembly, after the next call had already run; in the 200-step workflow, removing the per-activity gates and bounded rework lowered completion from 88.3% to 65.8% and raised latency from 159 to 388 minutes.
3. Gate in code first: schema validation or assertions, and where you can, run the output against the real system (execute the query, compile and test the change) instead of asking the model whether it is valid. A schema pass is not a task pass: across six Python framework setups on one model, 642 of 1,194 schema-valid extraction outputs and 370 of 609 compliance answers still fell below the task scorer's threshold, so put value checks or an execution check behind the schema. Keep validation in code as models improve: in Bloomberg's migration pipelines, validation was never delegated to the model, and moving from Claude Sonnet 4.5 to Opus 4.6 the team relaxed preprocessing the newer model handled but only ever added validations; 34.2% of build-file PRs that had compiled and passed tests in the pipeline were merged, against 10.5% of packaging PRs that had passed only packaging and smoke checks (the campaigns also differed in other ways). Use an LLM check with hard thresholds only for criteria code cannot check, and expect it to over-block: across six current agent models on clinical documentation, an LLM checker on top of deterministic rules cut episodes with a high-severity error by a further 3.5 points, but 404 of the 595 blocks in that configuration were unnecessary, and a larger checker (Claude Sonnet 5.5, tried on two agents) reduced errors no further. Strip format wrappers before validating and record what remains: in one study 48.0% of failures on markdown-fenced JSON validated once the fence was removed.
4. On a failure, rerun only the failed step with its previous output and the specific violation, not a generic parse error: in that study all 24 of Claude Haiku 4.5's steps that exhausted their retries ended on a length cap, and the parse error returned for their fenced attempts never named it. Re-check the whole revised output, not only the part that failed: in the clinical study, 24% of episodes with a justified block still ended with a high-severity error, for example when the agent removed only the blocked claim and resubmitted the misleading content. Cap retries (up to three further attempts completed 948 of 973 runs in the schema study; Bloomberg re-invokes the model with the errors up to three times), and never rerun the whole chain on a deterministic validation error (six calls per injected fault, then a silently dropped item, in another study).
5. When retries run out, stop or continue with a warning, keep outputs that already passed, and record the failure.
6. Run new gates in warn-only mode first and review each halt or block for false alarms; do not reject by default what no check covers: in the clinical study, a rule rejecting status claims without a defined check caused 63 of the rules' 125 unnecessary blocks.
7. Log each step's output, gate result and attempts; compare the chain with the single call (and with the agent loop where it is the alternative) on success, tokens, cost per solved task and latency, per model, and track each gate's block precision on reviewed samples. After each model upgrade, re-test the deterministic and split steps and keep one only if it still raises success or makes the pipeline more reproducible or easier to debug (Bloomberg's practice).

## How to measure

- **experiment** (Tier 4): paired eval of the chain against a single call tuned with the same effort, and against the agent loop given the same token budget as a longer prompt with more retries, per model and reasoning effort, several runs per arm: success, tokens, cost per solved task, latency; repeat after each model upgrade
- **monitor**: per step: first-attempt gate pass rate, attempts per completed step, retry and halt rate, and failure category (format-only, schema, value range); block precision and false-alarm rate on reviewed halts and blocks; schema-valid outputs that fail a later task check or review; each error traced to the step that caused it

## Expected impact

- **Quality:** improves, medium: tasks beyond what one call or one agent does reliably: well-formatted JSON 37.6% to 98.8% with assertions and retry (DSPy Assertions, 2023); per-activity gates with bounded rework and a state machine raised a long-prompt agent's unattended completion from 50% to 75%, against 60% for a longer prompt with more retries at matched compute (Wang, Nov 2026); a fixed program 1.00 accuracy against 0.97 for a skill-guided agent loop (Sabouri, Oct 2026); rules plus an LLM checker before each write cut episodes with a high-severity error from 19.4% to 13.2% across six agent models (Eminovic, Nov 2026); none where a strong reasoning model already succeeds: -0.5 points pass@1 for a three-call chain (Zettl, Oct 2026); over a tuned single call, orchestration gained at most 4.6 points (Leins, Aug 2026); the split gave up to +0.075 F1 and the typed gate -0.003 to +0.013 (Zuppardo, Oct 2026); gates misfire: 37% of halts (Elina, Sep 2026) and 68% of blocks (Eminovic, Nov 2026) were false alarms, and schema-valid outputs often failed the task scorer (642 of 1,194 extraction rows; Shapiro, Nov 2026)
- **Cost:** mixed, medium: against one call, more calls: a three-call chain 3.20 times the cost (Zettl, Oct 2026), orchestration about 2 to 4 times the tokens (Leins, Aug 2026); a fixed chain that reran downstream steps cost 1,632 tokens per retry against 904 for one prompt, and 436 when only the failed step reran (Asthana, May 2026); against an agent loop on recurring tasks, 321 input tokens per run against 23,138 (Sabouri, Oct 2026); retry budgets raised calls to 1.6 to 2.2 per item for weak structured-output setups without raising validity (Shapiro, Nov 2026, pilot); in production code migration, model inference cost was negligible next to building and operating the pipeline and owners' review effort (Corchero, Nov 2026)
- **Performance:** mixed, medium: against one call, serial calls: 3.20 times the wall time for a three-call chain (Zettl, Oct 2026); with gates, one model got faster and the other markedly slower (Dhage, Aug 2026); an LLM checker before each write raised agent time per episode, e.g. 348 to 481 s for Qwen3.8-27B, checker time excluded (Eminovic, Nov 2026); against an agent on long or recurring work, faster: 440 to 250 minutes on a 200-step workflow with per-step gates, and 159 against 388 minutes with and without them in the full system (Wang, Nov 2026); 1.5 s against 4.4 s per run (Sabouri, Oct 2026)
- **Security:** improves, small (unmeasured): Gates can check policy; the one number is an LLM write checker that stopped 24 of 25 scripted injected-instruction attacks on development scenarios, at an agent's writes rather than between chain steps (Eminovic, Nov 2026); no source measures attacks stopped by gates between chain steps.
- **Governance:** improves, medium (unmeasured): Checkpoints are auditable: Bloomberg keeps everything that must be reproducible or auditable across its fleet deterministic and never moves validation into the model (Corchero, Nov 2026), and one vendor's harness logs every state transition (Wang, Nov 2026); no source measures an audit outcome.
- **Brand:** improves, small (unmeasured)

## Evidence (summary)

- paper Table 6 (2026-02): Names the practice as a known agent optimization; reports no measured effect for it.
- Anthropic (Erik Schluntz, Barry Zhang), "Building effective agents", https://www.anthropic.com/engineering/building-effective-agents (2024-12-19): "You can add programmatic checks (see "gate" in the diagram below) on any intermediate steps to ensure that the process is still on track." Use it when "the task can be easily and cleanly decomposed into fixed subtasks"; "The main goal is…
- Tongshuang Wu, Michael Terry, Carrie J. Cai, "AI Chains: Transparent and Controllable Human-AI Interaction by Chaining Large Language Model… (2021-10-04): "In a 20-person user study, we found that Chaining not only improved the quality of task outcomes, but also significantly enhanced system transparency, controllability, and sense of collaboration."
- Singhvi et al., "DSPy Assertions: Computational Constraints for Self-Refining Language Model Pipelines", https://arxiv.org/abs/2312.13382 (2023-12-20): Well-formatted JSON quizzes 37.6% to 98.8% with assertions and backtracking; valid quiz questions 30.5% to 87.2% with all assertion-driven optimizations. Across four case studies, constraints passed "up to 164% more often" and responses…
- Sun et al., "Prompt Chaining or Stepwise Prompt? Refinement in Text Summarization", https://arxiv.org/abs/2406.00507 (2024-06-01): Chained refinement with GPT-4 won 77 of 100 comparisons against a one-step GPT-4 summary; the stepwise prompt won 53. The authors suggest the stepwise prompt "might produce a simulated refinement process".
- …and 14 more sources in `library/entries/prompt-chaining-with-gates.yaml`.

## Caveats

Chains cost latency and tokens: on tasks a current strong model already solved, a three-call chain cost 3.2 times as much and took 3.2 times as long for no gain, a chain that reruns downstream steps on a failure can cost more per retry than one prompt, and the only result where gates cut latency against a monolithic agent comes from one vendor's own deployment with an unnamed model. Gates misfire and can mislead: 37% of halts in one study and 68% of blocks in another were false alarms, a justified block still left a severe error in 24% of those episodes, schema-valid outputs often failed the task scorer, and a markdown fence hid the real violation from a retry message. The benefit depends on the model and shrinks as models improve: Anthropic dropped a step-by-step breakdown when a stronger model arrived, Bloomberg relaxed deterministic preprocessing at a model upgrade while keeping validation in code, tuned single calls came within a few points of orchestration, and where a chain did win, the typed gate added at most 0.013 F1 over the split alone (7-8B models, one dataset). Several studies are small or single-configuration (one app, one run, one model, one benchmark category), and the agent-loop comparisons are one preliminary study and one vendor's deployment.

## Related

- `aot-kit:external-verifier-feedback` (9.a.i, Feed back a sound external verifier's verdict; never the model's own critique)
- `aot-kit:evaluator-optimizer-loop` (7.c.iii, Evaluator-optimizer loop)
- `aot-kit:discrete-phase-separation` (5.c.i, Discrete phase separation)
- `aot-kit:model-and-effort-per-call-site` (1.b.i, Match the model and its effort to each call site and query class)
- `aot-kit:react-loop` (7.d.iii, ReAct loop)
- `aot-kit:inversion-of-control` (7.d.ii, Inversion of control)
- `aot-kit:plan-then-execute` (6.c.ii, Plan-then-execute)
- `aot-kit:risky-action-policy` (10.b.i, Gate irreversible actions: allow, ask or deny by side effect)
- `aot-kit:initializer-maintainer-agents` (4.b.ii, Initializer-maintainer dual agent)
- `aot-kit:skill-library` (4.c.ii, Skill library evolution)

<!-- End of the generated part. Everything below is written by hand. -->

## To build

This skill is a placeholder. To make it usable on a client's agent:
- [ ] **Detect:** a check that finds where this applies, from the agent's code, its traces and
      its eval results (the signals above), and says how strongly.
- [ ] **Apply:** a step-by-step procedure for making the change in the client's repository,
      with the decisions the owner must make.
- [ ] **Measure:** the before/after recipe at this tier's evidence gate, run through
      aot-evals (`aot-evals:run` for a paired comparison).
- [ ] **Evidence:** a short, dated summary of what the change has done elsewhere, with the
      conditions under which it helped or hurt.

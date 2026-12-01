---
name: no-self-written-tests
description: "AOT optimization 9.c.i (Tier 3, Tuning): Drop ad-hoc test-writing prompts; tell test-heavy models not to write tests. Placeholder. Use when an agent shows: test files written with print statements and no assertions; test writing and running over about 20% of tokens; a long tail of re-reading, diff inspection and test runs after the first edit (about two-thirds of tokens in one study of Claude Code); passing checks that also pass when replayed on the unpatched code; runs that submit right after their own new test passes."
---

<!-- Generated from library/entries/no-self-written-tests.yaml by tools/render_skills.py. Edit the entry, not this part. -->

# Drop ad-hoc test-writing prompts; tell test-heavy models not to write tests

> **Placeholder.** Generated from `library/entries/no-self-written-tests.yaml` (entry 9.c.i). It
> describes the optimization; it does not yet walk an agent through applying it. See **To build** below.

| | |
|---|---|
| Id | 9.c.i |
| Earlier id | T51 |
| Tier | 3 (Tuning): it changes what the agent does, so quality must be checked |
| Categories | Verification: Sizing verification |
| Change | prompt / instructions (remove) |

## What it is

Drop prompts that ask a coding agent to write its own tests, and tell test-heavy models not to: on bug fixing it buys cost, not fixes. In one prompt study on SWE-bench Verified, asking GPT-5.2 for tests added 19.8% output tokens and resolved the same 359 of 500 tasks, and telling two test-heavy models not to write tests cut input tokens 33 to 49% for a non-significant 1.8 to 2.6 points; with test and script runs forbidden, Claude Code and Codex resolved 1.25 points fewer on average (not significant), Claude Code at 56 to 62% fewer tokens, and an independent rerun on SWE-bench Pro, SWE-bench Verified and a C/C++ benchmark found no significant change at 0.56 to 0.81x the tokens. The checks agents run for themselves are weak (46.0% of one agent's passing checks also passed on the unpatched code), but outside bug fixing they carry weight: on terminal tasks, ten agents' accuracy rose 25.4 points on average between their first complete solution and the end of the run, as they checked and repaired it. Keep a test the patch must ship with; a test written first, shown to fail and hardened against wrong fixes is a different change (9.c.iv).

## When it applies

- **In the code:** a prompt or scaffold default (such as a reproduce-the-issue step, an edge-case testing cue or a final verification step) that tells the agent to write tests or scripts, or to re-verify its work, as a self-check
- **In traces:** test files written with print statements and no assertions; test writing and running over about 20% of tokens; a long tail of re-reading, diff inspection and test runs after the first edit (about two-thirds of tokens in one study of Claude Code); passing checks that also pass when replayed on the unpatched code; runs that submit right after their own new test passes
- **In eval results:** resolve rate unchanged between runs with and without agent tests

## How (outline)

1. Start from the current agent's traces as the baseline: measure the share of API calls and tokens spent writing tests and, separately, running them (in one study, about two-thirds of vanilla Claude Code's tokens with Haiku 4.5 on SWE-bench Pro and Verified came after the first substantive edit, spent re-reading, inspecting the diff and testing); whether new test files hold assertions or only print values; and, for each check that passed after the agent's first edit, whether it also passes when replayed on the unpatched code. In one study of GPT-5.6-sol on 110 tasks, 46.0% of replayable passing checks also passed on the unpatched code, and 23.8% of runs submitted with no other kind of passing evidence; in another, of the tasks Claude Code and Codex failed with and without test runs, 81.2% and 100% of those with a check had passed the agent's own check at least once.
2. Remove instructions that ask for tests, reproduction scripts or a final verification step, including testing cues in the scaffold's default prompt (mini-SWE-agent's says "Test edge cases to ensure your fix is robust."). Anthropic advises removing explicit verification instructions and harness verification steps for Claude Opus 5, which it says verifies its own work unprompted; it reports that they cause over-verification and that removing them saves tokens with no loss in quality (no numbers published).
3. For models that write test files in most tasks (four of six models in one study did so in 83.6% to 98.6% of tasks), add an instruction not to write new test files or scripts: on SWE-bench Verified this cut input tokens 49.0% and 32.9% and API calls 35.4% and 24.5% for Kimi K2 Thinking and DeepSeek v3.2 Reasoner, for a non-significant loss of 2.6 and 1.8 points (the 95% intervals reach -6.4 and -5.8 points, so equivalence is not shown). Don't add a test request to a model that rarely writes tests: GPT-5.2 then wrote test files on 466 of 500 tasks, used 19.8% more output tokens and resolved the same 359.
4. For bug fixing graded by tests the agent does not see, where cost or latency matters, also try forbidding the agent's own test and script runs, enforced by tool policy (deny test commands, for example with Claude Code's --disallowedTools, and leave project dependencies uninstalled) rather than by prompt alone. In one study this cost Claude Code (Sonnet 4.5) and Codex (GPT-5.2 at xhigh effort) 1.25 points on average on 200 SWE-bench tasks, none significant (with test commands denied, Claude Code resolved 63 against 67 of 100), while Claude Code used 56 to 62% fewer tokens and 48 to 54% less wall-clock and Codex saved only 0.9 to 13.5% of tokens; an independent rerun with Claude Haiku 4.5 and Sonnet 5 in Claude Code used 0.56 to 0.81x the tokens on SWE-bench Pro, SWE-bench Verified and a C/C++ vulnerability-repair benchmark, with no significant change in resolve rate. A budget of one or three test runs was often worse than none for the commercial agents (Codex resolved 68 and 69 against 74 of 100 on SWE-bench Lite), though a 32B open model did best with one run. This removes only the agent's own checks, not a check the harness runs before accepting the result (9.b.iii).
5. Don't carry the ban or the no-test instruction, without measuring, to tasks where the agent's own checks are how it finishes the work, such as terminal tasks: on TerminalBench 2.1, ten agents checked after 99.53% of first complete solutions and accuracy rose from 31.93% at that point to 57.34% at the end (GPT-5.5 from 49.24% to 78.65%), although their checks flagged only 61.43% of wrong candidates.
6. Keep a test where it is part of the deliverable rather than a self-check: if reviewers expect a fix to ship with a fail-to-pass test, ask for it in the patch. Code owners reviewing Google's AI-generated fixes strongly preferred that, and asking Gemini 2.5 Pro for a fix plus a reproduction test gave plausible fixes for a similar number of bugs as asking for the fix alone.
7. Measure with paired runs on the same tasks, with and without the instruction or the run ban, and several runs per arm, because single runs move many tasks both ways (in one study 1,147 of 1,363 task-model pairs whose test writing changed as asked kept their outcome while net changes were at most 13 of 500; in another, 24 of 600 agent-task pairs resolved only without test runs and 29 only with them): resolve rate with an exact McNemar test and an equivalence margin fixed in advance (one study used 5 points), input, output and cache-read tokens, API calls and wall-clock per task.

## How to measure

- **experiment** (Tier 3): paired runs on the same tasks with and without the test instruction (and, for bug fixing, with the agent's test runs denied by tool policy), several runs per arm: resolve rate with an exact McNemar test and an equivalence margin fixed in advance, input, output and cache-read tokens, API calls and wall-clock per task
- **monitor**: in production traces: the share of tokens and API calls spent writing and running tests, logged separately, and the tokens spent after the first edit; new test files with prints and no assertions; the share of passing checks that also pass when replayed on the unpatched code; runs that submit right after their own new test passes

## Expected impact

- **Quality:** none, small: prompting for or against agent tests changed resolve rate by 0 to 2.6 points on SWE-bench Verified, none significant (Chen, Feb 2026); forbidding test and script runs moved it -3.0 to +1.0 points for Claude Code and Codex (Lin, Jun 2026) and -3.7 to +5.1 points on SWE-bench Pro, Verified and a C/C++ benchmark (Sepidband, Nov 2026), none significant; on terminal tasks, accuracy rose 25.4 points on average while agents checked and repaired their first complete solution (Luo, Sep 2026), so it may not hold outside bug fixing
- **Cost:** improves, medium: told not to write tests, two test-heavy models used 32.9% and 49.0% fewer input tokens and 14.0% and 43.1% fewer output tokens; asked to, GPT-5.2 used 9.0% more input and 19.8% more output tokens (Chen, Feb 2026); with test runs forbidden Claude Code used 56 to 62% fewer tokens but Codex only 0.9 to 13.5% fewer (Lin, Jun 2026), and Claude Code with Haiku 4.5 or Sonnet 5 used 0.56 to 0.81x the tokens (Sepidband, Nov 2026)
- **Performance:** improves, medium: with test runs forbidden Claude Code took 48 to 54% less wall-clock per task, while Codex took 7.8% less to 0.1% more (Lin, Jun 2026); API calls fell 24.5% and 35.4% when test-heavy models were told not to write tests and rose 5.5% when GPT-5.2 was asked to (Chen, Feb 2026)
- **Governance:** degrades, small: if suppression also drops the test a fix should ship with: code owners reviewing Google's AI-generated fixes strongly preferred fixes with a fail-to-pass reproduction test, and 39% of human-written null-pointer fixes there changed a test (Cheng, Jan 2026); keep such tests in the patch

## Evidence (summary)

- Chen et al., "Rethinking the Value of Agent-Generated Tests for LLM-Based Software Engineering Agents", https://arxiv.org/abs/2602.07900 (2026-02-08): Encourage prompt: GPT-5.2 moves from No test to Has test on 466/500 tasks (93.2%) with net 0 change in resolved (359 -> 359; 27 tasks flip each way; exact McNemar, Holm-adjusted p=1.000; 95% CI of the difference -2.8 to 2.8 points) while…
- Chen et al., "Rethinking the Value of Agent-Generated Tests for LLM-Based Software Engineering Agents", https://arxiv.org/abs/2602.07900 (2026-02-08): Discourage prompt, SWE-bench Verified: Kimi K2 Thinking moves from Has test to No test on 340/500 tasks (68.0%); resolved 317 -> 304 (-2.6 points; exact McNemar, Holm-adjusted p=0.911; 95% CI -6.4 to 1.2), API calls -35.4%, input tokens…
- Chen et al., "Rethinking the Value of Agent-Generated Tests for LLM-Based Software Engineering Agents", https://arxiv.org/abs/2602.07900 (2026-02-08): Descriptive (v3 drops v2's untested advice to convert prints into assertions): value-revealing prints outnumber assertions for all five models analyzed, on resolved and unresolved tasks (e.g. Claude Opus 4.5 19.96 prints vs 5.12 assertions…
- Chen et al., "Rethinking the Value of Agent-Generated Tests for LLM-Based Software Engineering Agents", https://arxiv.org/abs/2602.07900v2 (2026-02-08): Recommendation, untested: "the goal should not be to simply make agents write more tests, but to make testing more targeted and budget-aware ... generating one minimal regression test, strengthening a weak oracle ..., or running only the…
- Chen et al., "Rethinking the Value of Agent-Generated Tests for LLM-Based Software Engineering Agents", https://arxiv.org/abs/2602.07900 (2026-02-08): Recommendation, untested: "Evaluations should therefore report testing instructions, assertion and print content, test execution, task-level outcomes, and resource use alongside resolution rates." Motivated by unresolved tasks running…
- …and 7 more sources in `library/entries/no-self-written-tests.yaml`.

## Caveats

The case for dropping tests rests on bug-fixing benchmarks with one run per arm: a prompt study on SWE-bench Verified (two models per direction; its intervals still allow losses of up to 6.4 points, and baseline and revised runs used different scaffold releases) and an execution study on 200 SWE-bench tasks that shares two authors with it and showed equivalence within 5 points formally in only one of six agent-benchmark cells; an independent rerun added SWE-bench Pro and C/C++ vulnerability repair, but only with Claude models at low effort, and no study measured the change in production. Savings depend on the agent: barring test runs saved Claude Code 56 to 62% of tokens but Codex 0.9 to 13.5%. Outside bug fixing graded by hidden tests the agent's own checks carry weight: on TerminalBench 2.1 accuracy rose 25.4 points on average after the first complete solution, though with no arm that skipped checking the rise cannot be credited to the checks alone. It covers ad-hoc self-checks only: tests made into real checks (written before the fix, shown to fail on the unpatched code, then hardened against wrong fixes or written by a separate strong model and frozen) raised resolve rate in 2026 studies, at a higher cost per issue (9.c.iv).

## Related

- `aot-kit:test-first-fail-to-pass` (9.c.iv, Write a fail-to-pass test before the fix, and harden it against wrong fixes)
- `aot-kit:verify-completion` (9.b.iii, Verify completion against the environment before the agent stops)
- `aot-kit:external-verifier-feedback` (9.a.i, Feed back a sound external verifier's verdict; never the model's own critique)
- `aot-kit:samples-before-verification` (9.c.ii, Spend extra samples before extra verification: parallel attempts with a vote or judge; verify only where it pays)
- `aot-kit:evaluator-optimizer-loop` (7.c.iii, Evaluator-optimizer loop)
- `aot-kit:isolated-subagent-context` (5.c.ii, Sub-agent architectures with clean contexts)
- `aot-kit:reflection-loop` (7.c.i, Reflection loop)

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

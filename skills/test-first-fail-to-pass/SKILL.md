---
name: test-first-fail-to-pass
description: "AOT optimization 9.c.iv (Tier 3, Tuning): Write a fail-to-pass test before the fix, and harden it against wrong fixes. Placeholder. Use when an agent shows: the agent's own test passing on a fix that the reference tests reject; tests that also pass on the unpatched code or with the fix reverted; a single test for an issue that states several required behaviors; runs that submit right after their own new test passes."
---

<!-- Generated from library/entries/test-first-fail-to-pass.yaml by tools/render_skills.py. Edit the entry, not this part. -->

# Write a fail-to-pass test before the fix, and harden it against wrong fixes

> **Placeholder.** Generated from `library/entries/test-first-fail-to-pass.yaml` (entry 9.c.iv). It
> describes the optimization; it does not yet walk an agent through applying it. The tier is proposed. See **To build** below.

| | |
|---|---|
| Id | 9.c.iv |
| Earlier id | none (added after 2026-10-19) |
| Tier (proposed) | 3 (Tuning): it changes what the agent does and what it spends, so quality and cost must be checked |
| Categories | Verification: Sizing verification |
| Change | workflow / validation (add) |

## What it is

A coding agent's test only counts as a check if it fails before the fix, covers each behavior the issue asks for and rejects plausible wrong fixes. Write it before any source edit and harden it, or have a separate strong model write it and hold it fixed while the agent repairs. Done this way it pays: written first and hardened, a test took GPT-5-mini from 58.9% to 69.4% resolved (at $0.84 against $0.39 per issue); one test per behavior the issue states, with failing runs turned into diagnoses, gained 8.0 to 8.9 points over two baseline agents on SWE-bench Pro bug fixes (averaged over five current models); and a search steered by whether the agent's reproduction fails with its fix reverted beat eight independent samples (52.8% against 46.8% on SWE-bench Verified) at 48.1% of their agent steps, falling to 47.4% without that check. Done loosely it does not: a test written together with the fix added 2.5 points, a single reproduction test handed to the agent as its target did not help, tests from a weak writer lowered a repair agent from 61.2% to 57.3%, frozen tests from GPT-5.6-sol added 4.2 points on SWE-bench Verified but 0.7 on SWE-bench Pro, and even the best current test writers reproduced hard multi-language issues on 59% to 68% of tasks and accepted only half to two thirds of correct alternative fixes, so check the writer before trusting its tests.

## When it applies

- **In the code:** a test step that runs after or alongside the fix, with no check that the test fails on the unpatched code; agent-written tests with no assertions
- **In traces:** the agent's own test passing on a fix that the reference tests reject; tests that also pass on the unpatched code or with the fix reverted; a single test for an issue that states several required behaviors; runs that submit right after their own new test passes
- **In eval results:** resolve rate with and without the test step at matched spend, and against more independent samples at the same agent steps; for a separate test writer, per language, the share of past issues where its test fails on the unpatched code and passes on the known fix, and how often it rejects known-correct alternative fixes

## How (outline)

1. Start from the current agent as the baseline: resolve rate, cost and steps per issue with no test step, whether its scaffold already writes a reproduction script first (mini-SWE-agent's default workflow does), and, for each check that passed after the agent's first edit, whether it also passes when replayed on the unpatched code (46.0% did for GPT-5.6-sol in one study).
2. Have the agent write the test before any source edit, one test per behavior the issue asks for, run it on the unpatched code and reject it unless it fails there. Make it assert the expected behavior rather than print values: a test with no assertions cannot reject a wrong fix, and in one study the median reproduction test of an untrained open model had none. In one study with GPT-5-mini, a test written together with the fix gave 61.4% resolved against 58.9% without, at $0.56 against $0.39 per issue; joint test and fix failures ran at 1.87 times the rate expected if they were independent, and 48.2% of unresolved runs had their own test passing on a wrong fix. Dropping the test-first phase cost 7.0 points. A single reproduction test used as the target can stop the agent at a partial fix: with GPT-5.4, replacing the agent's own reproduction step with tests from three published generators resolved 71 to 73 of 100 issues against 74, while one test per stated behavior, with failing runs turned into debugger-grounded diagnoses and a completeness check before submission, raised the average over five current models on SWE-bench Pro Python bug fixes from 50.5% and 51.4% (two baseline agents) to 59.4%, at $0.64 against $0.52 and $0.40 per issue.
3. Harden the test against plausible wrong fixes: run it against a few mutated versions of the fix (symptom suppressed, incomplete fix, input-specific shortcut) and strengthen it until they fail. Injected reproduction tests that also passed wrong fixes added nothing to the fix rate (+0.0 points) while strict ones added 8.5; the full loop took GPT-5-mini from 58.9% to 69.4%, at $0.84 against $0.39 per issue; training a test writer to reject mutants and wrong sibling repairs raised its rejection of wrong repairs from 73.0% to 87.4% and an open model's resolve rate from 35.2% to 43.0%. Do not harden into implementation details the issue does not require: on 619 hard tasks in ten languages, suites from three leading current writers (GPT-5.6-sol in Codex, Claude Fable 5.1 and Claude Opus 5 in Claude Code) rejected 83.74% to 88.57% of wrong patches but accepted only 50.20% to 66.76% of correct alternative ones.
4. Alternatively, separate and freeze: a separate run writes the test from the issue, the harness admits it only if it fails on the unpatched code, and the repair agent then edits source only, with the test held fixed. First check the test writer on past issues in each language you serve: its tests should fail on the unpatched code, pass on the known fix and accept other correct fixes. 87.8% of SWE-bench Verified issues met the first two for GPT-5.6-sol, 61.0% for Codex-5.3 and 22.2% for an untrained Qwen3.5-35B-A3B; across eight languages the best agent, Claude Code with Claude Opus 5, wrote a valid reproduction test for 82.5% of Python issues but 52.5% of C++ issues. Frozen tests from GPT-5.6-sol raised a Qwen repair agent from 61.2% to 65.3%, while tests from the untrained Qwen model lowered it to 57.3%.
5. Spend extra attempts by this check rather than by more samples: re-run the agent's reproduction with its patch reverted, give no credit when it passes both ways, stop when it confirms the fix, and drop the location when the reproduction passes both ways. In one study with an open 30B model this search resolved 52.8% of SWE-bench Verified against 46.8% for eight independent samples, using 48.1% of their agent steps, and 47.4% without the reverted run. A cheaper step on its own: have the harness tell the agent when a passing check also passes on the unpatched code (a median 11.0 s per run); it cut runs closing on such checks from 23.8% to 13.6% but did not change the resolve rate.
6. Measure with paired runs against the no-test baseline and against more samples at the same agent steps, several runs per arm and per language you serve: resolve rate, cost and steps per issue, and the share of kept tests that fail on the unpatched code, reject mutated or known-wrong fixes and accept known-correct alternative fixes.

## How to measure

- **experiment** (Tier 3): paired runs against the no-test baseline and against spending the same agent steps on more independent samples, several runs per arm and per language you serve: resolve rate, cost and steps per issue, and, for kept tests, the share that fail on the unpatched code, pass on the known fix, reject mutated or known-wrong fixes and accept known-correct alternative fixes
- **monitor**: in production traces: the share of the agent's own passing tests that also pass on the unpatched code or with the fix reverted, tests with no assertions, issues that state several behaviors but get a single test, and fixes whose own test passes but whose review or reference tests fail

## Expected impact

- **Quality:** improves, medium: written first and hardened, GPT-5-mini 58.9% to 69.4% resolved (Tan, Jul 2026); one test per behavior in the issue plus runtime diagnosis 50.5% and 51.4% to 59.4% on SWE-bench Pro bug fixes averaged over five current models, while a single reproduction test used as the target resolved 71 to 73 of 100 against 74 (Guo, Jul 2026); a search steered by the fail-with-the-fix-reverted check 52.8% on SWE-bench Verified against 46.8% for eight independent samples, 47.4% without the check (Mohsin, Oct 2026); frozen tests from GPT-5.6-sol 81.5% to 85.7% on SWE-bench Verified but +0.7 on SWE-bench Pro, and tests from a weak writer cut a repair agent from 61.2% to 57.3% (Tao, Sep 2026); the best current test writers accepted 50.20% to 66.76% of correct alternative fixes (Lu, Oct 2026)
- **Cost:** degrades, medium: $0.39 per issue with no test, $0.56 with a test written alongside the fix, $0.84 written first and hardened (GPT-5-mini; Tan, Jul 2026); one test per behavior plus diagnosis $0.64 against $0.40 to $0.52 per issue on SWE-bench Pro and $0.43 against $0.22 to $0.23 on SWE-bench Verified (Guo, Jul 2026); spent instead of more samples, the reverted-tree search used 48.1% of the agent steps of eight independent samples, though 3.2 times those of a single attempt (Mohsin, Oct 2026); writing a reproduction test cost $0.44 (GPT-6 Astra in Codex) to $1.15 (Claude Opus 5 in Claude Code) per issue (Kusama, Sep 2026); the frozen-test gains are not compute-matched (Tao, Sep 2026)
- **Performance:** degrades, small: the agent took more steps when told to write the test first (Cheng, Jan 2026); replaying passing checks on the unpatched code added a median 11.0 s per run (Xu, Jul 2026)
- **Governance:** improves, small: code owners reviewing Google's AI-generated fixes strongly preferred fixes with a fail-to-pass reproduction test (Cheng, Jan 2026)

## Evidence (summary)

- Yuhao Tan, Zhibang Yang, Fangkai Yang, et al. (Nanjing University, Peking University, Microsoft), "Beyond Fail-to-Pass: Iterative Hardening… (2026-07-22): Table 2 (OpenHands with GPT-5-mini, 433 issues): fix only 58.9% resolved at $0.39 per issue; fix plus test in one run 61.4% at $0.56, its test failing on the buggy code and passing on the reference fix in 72.7%; CoHarden 69.4% at $0.84…
- Leitian Tao, Baolin Peng, Haorui Wang, et al. (University of Wisconsin-Madison, Microsoft Research), "ExecCritic: Learn to Test, Test to… (2026-09-08): §5.2.1: with the untrained Qwen3.5-35B-A3B repair agent fixed, no test 61.2% resolved; tests from the same untrained model 57.3% (-3.9); tests from GPT-5.6-sol 65.3% (+4.1); oracle fail-to-pass tests 69.4%. GPT-5.6-sol with generated…
- Runxiang Cheng, Michele Tufano, José Cambronero, et al. (Google), "Dynamic Cogeneration of Bug Reproduction Test in Agentic Program… (2026-01-27): §5.1: all three cogeneration prompts "produce at least one plausible fix for a similar number of bugs compared to Fix-only" (pass@k plotted in Figure 2, not tabulated); the agent took more steps when told to prioritize the test. Table 2…
- Xiaonan Xu, Wenjing Wu (Georgia Tech, University of Colorado Boulder), "Validation Evidence in LLM Repair Agents: How Much of What Passes… (2026-07-30): Table 3: of 2,548 passing checks with evaluable replays (3,730 events in 643 runs), 1,141 were regression-only and 30 misleading, so 46.0% also passed on the unpatched code; 26.9% of the checks that failed on the unpatched code and passed…
- Chen et al., "Rethinking the Value of Agent-Generated Tests for LLM-Based Software Engineering Agents", https://arxiv.org/abs/2602.07900v2 (2026-02-08): Exploratory only: 8 SWE-bench Verified issues appear both in encourage-prompt Fail->Success-with-new-tests and discourage-prompt Success->Fail-with-tests-removed (e.g. astropy-13236, django-11790, sympy-21612); themes summarized with…
- …and 6 more sources in `library/entries/test-first-fail-to-pass.yaml`.

## Caveats

Each measured gain comes from its authors' own method and none is compute-matched against a single run: CoHarden on 433 Python issues with one run per issue and no significance tests, ExecCritic, whose gain nearly vanished on SWE-bench Pro, SWE-Doctor on 107 Python and 50 Go bug-fix issues with one run per model and a debugger diagnosis stage bundled in, and the reverted-tree search on one open 30B model, in one reported run on the benchmark its authors used to design it, against an eight-sample control whose patch choice is not described. The test writer is the weak link: tests from a weak writer made results worse; on 619 hard tasks in ten languages the best current writers accepted only half to two thirds of correct alternative fixes, so a frozen test can block a correct fix; and reproduction-test writing succeeded less outside Python for every agent and model tested (52.5% of C++ issues against 82.5% of Python issues for the best). The quality gain costs about 1.2 to 2.2 times as much per issue as a single run, and apart from 120 internal bugs at Google, 50 Go issues and the transfer results of trained models on multi-language suites, the resolve-rate evidence comes from Python issue-resolution benchmarks.

## Related

- `aot-kit:no-self-written-tests` (9.c.i, Drop ad-hoc test-writing prompts; tell test-heavy models not to write tests)
- `aot-kit:external-verifier-feedback` (9.a.i, Feed back a sound external verifier's verdict; never the model's own critique)
- `aot-kit:verify-completion` (9.b.iii, Verify completion against the environment before the agent stops)
- `aot-kit:samples-before-verification` (9.c.ii, Spend extra samples before extra verification: parallel attempts with a vote or judge; verify only where it pays)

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

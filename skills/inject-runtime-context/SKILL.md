---
name: inject-runtime-context
description: "AOT optimization 3.a.iii (Tier 3, Tuning): Dynamic context injection. Placeholder. Use when an agent shows: Model guesses the date or year, asks the user for information the system already has, builds queries with stale dates, takes a retrieved past date as today, gives a fact as it was before a known change (or names the old value first), never calls an offered clock or date tool, notes in its reasoning that a date has passed yet advises as if it were upcoming, answers a request that breaks a time rule set earlier in the conversation without flagging it."
---

<!-- Generated from library/entries/inject-runtime-context.yaml by tools/render_skills.py. Edit the entry, not this part. -->

# Dynamic context injection

> **Placeholder.** Generated from `library/entries/inject-runtime-context.yaml` (entry 3.a.iii). It
> describes the optimization; it does not yet walk an agent through applying it. The tier is proposed. See **To build** below.

| | |
|---|---|
| Id | 3.a.iii |
| Earlier id | P02 (Context Engineering, from the master cookbook) |
| Tier (proposed) | 3 (Tuning): it changes what the model sees |
| Categories | Prompts: Structuring |
| Change | prompt / context |

## What it is

Tell the model the runtime facts it cannot know: today's date and timezone, when each message was sent, the working directory, OS and git state, the tools available, the user and locale. Inject them after the cached prefix (the date to the day, send times on the messages themselves), refresh them when they change, and where an answer depends on the date, state it in the question and compute in code how dated records stand against it ("the May 6 appointment has passed"). The measured gains are on time-sensitive work: injecting vetted package versions cut code tasks with a known vulnerability from 36.70-55.70% to 10.90-27.60% across ten models, an injected date relation cut advice treating a passed appointment as upcoming from 73 to 0 of 123 matched cases, and per-message timestamps doubled how often 13 models caught a broken time rule (18.6% to 36.1%). The limits: knowing the time is not applying it (stating the elapsed time recovered only 20.1% of missed violations, and with reasoning off a date in the system prompt left most answers about a changed fact outdated), a stated past date does not hide what a model knows, and on tasks that do not depend on time the date only adds variance (a one-day change flipped 4.3% of benchmark items on six open models).

## When it applies

- **In the code:** Prompt templates contain runtime placeholders (date, time, user, locale, tool availability). Absence where tasks are time- or user-sensitive is the signal, as are messages with no send time where elapsed time matters and eval runs whose chat template renders an unpinned date.
- **In traces:** Model guesses the date or year, asks the user for information the system already has, builds queries with stale dates, takes a retrieved past date as today, gives a fact as it was before a known change (or names the old value first), never calls an offered clock or date tool, notes in its reasoning that a date has passed yet advises as if it were upcoming, answers a request that breaks a time rule set earlier in the conversation without flagging it.
- **In eval results:** Failures concentrated on time-sensitive or user-specific items.
- **Judge:** Flag outputs that assume stale state.
- **Probes:** Tasks whose answer depends on today's date, relative dates, locale or the current user.

## How (outline)

1. Start from the baseline: with the date fixed, run a slice of time-, environment- and user-sensitive tasks with no injected block, including facts that changed after the model's cutoff, conversations resumed after a scheduled date has passed, and time rules stated early in a conversation that a later request breaks; record outdated answers, advice that treats a passed date as upcoming, missed time-rule violations and false alarms, stale dates in queries, questions asking the user for facts the system holds, tool calls spent discovering the environment or the time, and cache-read tokens per call.
2. List the runtime facts your tasks depend on: date and IANA timezone, the send time of each message, working directory, OS and shell, git status, the tools or skills available, the user and locale, and for code that names dependencies the versions to use. In one study, injecting a vetted version for each library cut tasks with a known vulnerability from 36.70-55.70% to 10.90-27.60% across ten models, where an instruction to avoid vulnerable versions moved it by -2.2 to +4.3 points.
3. Inject them after the cached prefix, in a trailing block or a message in the conversation, never under a cache breakpoint; keep the date in the block to the day, and serve time of day through a clock tool or the shell, with an instruction to call it. Where elapsed time within a conversation matters, attach each message's send time to the message itself (a [YYYY-MM-DD HH:MM] prefix): in one study across 13 models, with the current time already in the system prompt, removing per-message timestamps halved how often models caught a broken time rule (36.1% to 18.6%). Where the answer depends on the date, also state it in the request itself ("as of <date>"): in one study, with reasoning off, today's date in the system prompt left 68-100% outdated answers about a changed fact for 10 of 12 models, five of six models never called an offered date tool, and the date in an earlier turn or a tool result left 69-99% outdated, while "as of" in the question left none for seven of eight models with reasoning on; in another, the timestamp in the user request cut advice treating a passed appointment as upcoming from 71 to 28 of 118 matched cases against a clock tool alone, and saved the clock call (four reasoning models called it in 93.5% of turns without the date in the request, 17.9% with it).
4. Where the task turns on dated records (a booking, a deadline, a waiting period), compute in code how each stands against the current time and inject the result ("today is June 5; the May 6 check-up has passed") rather than leaving the model to derive it: in one study across five models this cut advice treating a passed appointment as upcoming from 73 to 0 of 123 matched cases, where an injected clock result still left 32 of 124, and reasoning traces that stated the date had passed still ended in advice to prepare for it in 116 of 346. Stating the elapsed time helps less when the model must also notice that a rule applies: across 13 models, the current and elapsed time in the system prompt raised catches of broken time rules from 33.6% to 41.6% with false alarms flat (2.03% to 2.23%), but recovered only 20.1% of the misses.
5. State dates as absolute values, and resolve relative dates ("last quarter") to absolute ones before the model sees them; tell a search agent to resolve relative dates against the injected date before calling tools and to keep dates it retrieves apart from the current one (one agent went from 16.0% to 30.6% as these instructions were added).
6. Refresh on change: resend the block when a value changes and after compaction, resume or a long gap (in one study, with the clock result injected, a 120-day gap left more advice treating a passed event as upcoming than a 30-day gap, 30 against 18 of 93); if the run has a deadline, inject the time remaining each turn.
7. Pin the date in evals: set the date the chat template renders (through its date hook or an override of the rendered system prompt), log it with every result, and check the template and the provider for a date you did not add: across six open models, a one-day change flipped a median 4.3% of benchmark items, about as many as changing the batch size, and none of eleven evaluation stacks pinned the date by default. Do not rely on a stated past date to hide later knowledge in backtests: GPT-5 kept 0.75 accuracy against 0.76 with the date declared, while its claims of prior knowledge fell from 39% to 1%. Measure by running the baseline slice with and without the injection, with the date in the system prompt against in the request and against an injected date relation, and with and without per-message timestamps; count outdated answers, stale-date advice, missed time-rule violations and false alarms, and watch cache-read tokens.

## How to measure

- **before-after** (Tier 3): with the date fixed, run a time-sensitive slice (facts that changed after the model's cutoff, conversations resumed after a scheduled date, time rules stated early and broken by a later request) with and without the injected block, with the date in the system prompt against in the request and against an injected date relation, and with and without per-message timestamps; count outdated answers (including answers that name the old value first), advice that treats a passed date as upcoming, missed time-rule violations and false alarms, and compare cache-read tokens per call before and after
- **monitor**: questions asking the user for facts the system holds, date errors and outdated answers in outputs, advice about passed dates framed as upcoming, stale dates in search queries, calls to any clock or date tool, cache-hit rate, and the rendered date logged with every eval run

## Expected impact

- **Quality:** mixed, medium: time-sensitive work: deal closure 0.04 to 0.32 with the time remaining stated each turn (Sehgal, Jan 2026); answers 24-35% worse with relative than with absolute dates (Wallat, 2024); a search agent 16.0% to 30.6% with instructions to resolve dates against the injected one (Zhou, Mar 2026); advice treating a passed appointment as upcoming 73 to 0 of 123 with an injected date relation and 71 to 28 of 118 with the date in the request (Su, Nov 2026); catches of broken time rules 18.6% to 36.1% with per-message timestamps, and 33.6% to 41.6% with the elapsed time stated, which recovered 20.1% of misses (Dong, Nov 2026). Today's date in the system prompt left 68-100% outdated answers for 10 of 12 models with reasoning off, where "as of" in the question left none for seven of eight with reasoning (Phan, Nov 2026). On tasks that do not depend on time, the date moved scores by up to 14% (Sanz-Guerrero, Sep 2026) and a one-day change flipped a median 4.3% of items (Zahran, Oct 2026)
- **Cost:** none: if the block sits after the cached prefix; a date in the system prompt cost Claude Code cache hits until it was moved out (Feb 2026)
- **Performance:** improves, small: a date in the request saves a clock call: four reasoning models called an offered clock tool in 93.5% of turns without it and 17.9% with it (Su, Nov 2026); the block itself is a few tokens after the cached prefix; no source times latency
- **Security:** improves, medium: for code that pins dependencies: injected vetted versions cut tasks with a known vulnerability from 36.70-55.70% to 10.90-27.60% across ten models (Wang, May 2026). The rendered date also changes red-team results: another plausible date undid up to 32% of 786 stored jailbreak successes on Llama-3.2-3B (Zahran, Oct 2026), so pin it in security evals. Injected state is also a small injection surface (not measured)
- **Governance:** improves, small: pinned and logged, the date makes eval runs reproducible: reruns matched byte-for-byte with it fixed, while none of eleven evaluation stacks records the rendered date and none of 16 papers states it (Zahran, Oct 2026). User data in the prompt still needs retention rules (not measured)
- **Brand:** improves, small (unmeasured): Fewer obviously wrong dates.

## Evidence (summary)

- paper Table 6 (2026-02): Names the practice as a known agent optimization; reports no measured effect for it.
- Anthropic, "System Prompts" (release notes), https://docs.claude.com/en/release-notes/system-prompts: Claude's web and mobile apps "use a system prompt to provide up-to-date information, such as the current date, to Claude at the start of every conversation."
- Zhao, Brumbaugh, Wang, Hajishirzi, Smith, "Set the Clock: Temporal Alignment of Pretrained Language Models"… (2024-02-26): F1 on questions about 2022 rose from 17.2 to 24.4 with the year in a 5-shot prompt. The authors also note that "prompting LMs to be aligned to a more recent year could lead to more QA errors."
- Wallat, Jatowt, Anand, "Temporal Blind Spots in Large Language Models", https://arxiv.org/abs/2401.12078 (2024-01-22): Performance dropped 24-35% for text-davinci-003 and 23-30% for alpaca-7B with relative references; both models answered 2021 when asked what year it is.
- Sehgal, Guntuku, Ungar, "Real-Time Deadlines Reveal Fragile Temporal Adaptation in LLM Strategic Dialogues"… (2026-01-19): Deal closure rose from 0.04 (12/300) to 0.32 (97/300) for GPT-5.1; offers were over six times more likely to be accepted (OR = 6.38). GPT-4.1 went from 44.7% to 72.0%. "only 5 of 10 comparisons reach Bonferroni-corrected significance."
- …and 11 more sources in `library/entries/inject-runtime-context.yaml`.

## Caveats

Few studies isolate the date on agent tasks, and the newest are small or synthetic: the placement results are post hoc on 80 Vietnamese addresses in single runs, the date-relation result is synthetic Chinese episodes on five non-frontier models with one response per cell, the search-agent gain is one model on 320 questions, and the date-variance results are on open models of 3B to 24B. Knowing the time is not applying it: models that computed the elapsed time correctly still missed the rule in 62.1% of those cases, stating the timing recovered 20.1% of misses on the main set (45.8% on a probe set), reasoning traces that noted a date had passed still ended in stale advice in 116 of 346, and with reasoning off a date in the system prompt, an earlier turn or a date tool left most answers about a changed fact outdated; a declared past date changed what GPT-5 claimed to know (39% to 1%) but not its accuracy (0.76 to 0.75). On tasks that do not depend on time the date only adds variance (a one-day change flipped a median 4.3% of items, and chain-of-thought amplifies it), so pin and log it in evals; some chat templates and providers already add a date, so check the model is not seeing two. Any per-request value placed before the cached prefix turns every call into a cache write (3.b.i).

## Related

- `aot-kit:cache-stable-prefix` (3.b.i, Keep the prompt prefix cache-stable)
- `aot-kit:restructure-system-prompt` (3.a.iv, Restructure the system prompt: every requirement once, up front, in named sections; nothing the model doesn't need)
- `aot-kit:size-execution-budgets` (7.b.iii, Size run budgets so productive runs aren't cut off: turn caps, deadlines, command timeouts)
- `aot-kit:track-task-progress` (7.b.iv, Track explicit progress: a task list with a status per item, re-injected each turn)
- `aot-kit:contain-untrusted-input` (10.c.i, Contain sensitive data and untrusted input)
- `aot-kit:episodic-memory` (4.c.i, Episodic memory retrieval)
- `aot-kit:staged-compaction` (5.a.i, Compact conversation history in stages: elide stale tool outputs, then keep an anchored summary)
- `aot-kit:tool-use-guidance` (2.b.ii, Tell the agent when to use each tool, in context it always sees)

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

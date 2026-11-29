# Contribution: analyze and rank: use the score kind declared by plugin metrics

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Rachel
**GitHub Username:** kelp-Shake
**Issue:** https://github.com/lakshaychhaba0001-sys/openbench-ai/issues/107
**Pull Request:** https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/188

One repository, built across units 5 to 8, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

Every story section below, from Why I Chose This Issue through Pull
Request, ends with a Toolkit block: which tool did that phase's work
and how you used it, what it produced, what difficulties or
shortcomings it presented, and what you changed or would change
because of them. Together the blocks are the thread the rubric's
Toolkit points read, and they are the raw material for your unit-9
portfolio, so keep them current as you work rather than
reconstructing them later.

A Toolkit block looks like this (copy it into each story section and
fill it there):

```text
**Toolkit**

- Tool: [which tool did this phase's work, and how you used it]
- What it produced: [described in a sentence or a short excerpt]
- Difficulties: [what fought you or fell short, or "none met"]
- What changed: [the patch, revision, or workaround, what you would
  update, or "nothing"]
```

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 5: Built my scout around a company filter, reset it, and learned its accepts go stale within days**

I installed the scout and first aimed it at startups, hand-verifying 29 company-backed repos. It overwhelmed me: there was too much to sift through, verifying that each repo was really company-backed took too long, and the good issues were rare or already taken. The ones I did find did not excite me and felt like work I would leave to the last minute and do poorly, so on Nov 11 I reset it and looked for open source products I would enjoy. The scout still fell short: its accepts went stale (openslop #1221 closed within a day), its `unclaimed` check ignored a merged PR (cursor-boston #553), and nothing checked that the problem still exists (devtrack #1479 passed 6 of 6 with nothing left to fix). I checked the code by hand before claiming openbench-ai issue #107, which my PR #188 later fixed and the owner merged,. Only afterward, on Nov 23, did I fix each failure: a merged-PR rule in `unclaimed` (cursor-boston #553), a `still-exists` check (devtrack #1479), and a tie-break on the opener's association and then oldest creation date, because every top-12 result had 0 comments and "fewest comments first" decided nothing. On Nov 24 I re-graded #553 and #1479 and both are now rejected (#1479 also failed on a new assignee, so only `still-exists` shows that fix working). A full re-scan ran the tie-break as written, but every tied result was an owner-filed bug opened in the last few days, so it separated nothing and the fix did not change the top of the list.

**Unit 6: Installed the voice guard and patched my scout's scope check, but my claim was already posted and I have no repo memory file**

I installed the voice guard on Nov 24, after my claim on #107 was already posted, so the guard never saw it. I wrote four upstream rules (two for claims, one for questions, one for pings), and the wiring test passed: the guard stopped `gh issue comment --help` with "no body the guard can read". The first time I ran the checker by hand, on my own rules file, it stopped it by quoting my own "name a detail from the issue" rule, which showed it works. I also replaced my rubric's `bounded-work` check with `scope-feasible` and added a difficulty note; re-grading three of my accepts gave two straightforward notes, and the third had been closed by a merged PR within a day. I wrote the repo memory file, `CLAUDE.local.md`, for openbench-ai on Nov 28, after my PR was merged, so it did not help with #107 and I have not yet used it in a session. The repo ships no `CLAUDE.md` or `AGENTS.md`, so the file holds my own distilled notes in 34 lines (the CONTRIBUTING.md rules, the plugin and score-kind files and their tests, the test commands, and "no AI policy stated"), and I kept it out of PRs with `.git/info/exclude`, which I checked with a clean `git status`.

**Unit 7: Did not build ship-gate before my PR; I ran its checks by hand**

I opened PR #188 on Nov 22 without a `ship-gate` hook or a gate manifest, so there is no gate output from my real branch. The checks it would run, I ran by hand: the full `pytest -W error::SyntaxWarning` (724 passed, 19 skipped), `ruff check`, and a look at the diff, which touched four files (+181, -23) and nothing outside the issue. What fell short is that nothing checked the PR package before it went up, and the PR happened to need no changes. What I would change is to build the gate before opening a PR, not after.

**Unit 8: Did not build the PR-monitor; the owner merged my PR before there was anything to monitor**

I did not build the PR-monitor or a playbook, so it read nothing and drafted nothing. I read the PR thread myself, and the owner merged PR #188 about eleven hours after I opened it, with one comment and no requested changes. A monitor would have had no feedback to draft a reply to, so I cannot say whether it would have helped. I suggest building it before the next PR, where review feedback is more likely.

---

## Why I Chose This Issue

I found openbench-ai #107 with my own scout on Nov 15. After my first company-filter search overwhelmed me, I wrote a new strategy from my fit profile: three `gh search issues` queries for `good first issue` bugs and features in Python and TypeScript, with at most two results per repository. The scan returned 274 unique issues, and the scout graded the top five. All five were accepted. #107 was rank 4, surfaced by the Python query. Before that I had graded openslop #1221 and devtrack #1479 directly (both accepted), and by hand I had checked cursor-boston #553, flisk #4190 and a few others. #1221 was taken within a day, #1479 turned out to be already done, #553's work had already merged, and flisk #4190's port half looked already fixed, so I dropped them. The scout's verdict on #107 was accept on all six checks I had then. It gave no difficulty note, because I did not patch my rubric with `scope-feasible` and its difficulty note until Nov 24. By that note's definition, I would have called it straightforward: the issue names `metric_score_kind` in `src/openbench/itemscores.py` and lists four tasks.

It fits what I asked for in my profile: Python, tooling for AI evaluation, and a small, well-specified bug I could finish quickly, opened by the repo's owner. The repo is run by one owner, not a company with paid maintainers, so it does not match the company-backed part of my profile; I took it for the language, the size, the clear task list, and because the repo seemed active. I hoped to learn how a real fix gets from a claim comment to a merged pull request in someone else's repo. Before claiming I checked by hand that the bug was still there and that nobody was on it. My claim comment, posted Nov 15 as kelp-Shake with a plan and a one-week promise: https://github.com/lakshaychhaba0001-sys/openbench-ai/issues/107#issuecomment-6902364521. The claim went up before I installed my voice guard (Nov 24), so the guard did not check it.

An honest read of the scout: its accept on #107 held up, since the owner confirmed my plan an hour after I claimed it and merged my PR eight days later. But it failed in four other places. Its accepts went stale (openslop #1221 within a day), its `unclaimed` check ignored a merged PR (cursor-boston #553), nothing checked that the problem still exists (devtrack #1479), and "fewest comments first" decided nothing because every top result had 0 comments. I only applied the fixes to my rubric and strategy on Nov 23, after the contribution, so none of them affected this choice. On Nov 24 I re-graded #553 and #1479 and both are now rejected, and the next day a re-grade rejected another accept, pi-mcp-extension #338, which a merged PR had closed in a day. The tie-break did not change the top of the list.

**Toolkit**

- Tool: issue-scout, my scout (my search strategy, my rubric). I ran a scan with my own three queries on Nov 15, graded the top five, then graded and checked other candidates by hand.
- What it produced: a ranked scan of 274 unique issues, five graded and all accepted, with #107 at rank 4 (accept on all six checks). On Nov 24 and 25 it produced re-grades and a difficulty note for three newer accepts.
- Difficulties: its accepts go stale within days; `unclaimed` ignored a merged PR; no check asked whether the problem still exists; the tie-break separated nothing; and I forgot to apply my own fixes until after the contribution. I confirmed #107 by hand because the scout could not.
- What changed: on Nov 23 I added a merged-PR rule to `unclaimed`, a seventh required check `still-exists`, a quote of `author_association` in `direction-settled`, and a tie-break by opener association then oldest creation date. On Nov 24 I replaced `bounded-work` with the staff's `scope-feasible` row and added the difficulty note (straightforward, moderate, ambitious). It never changed a verdict, as intended.

---

## Understanding the Issue

**Problem Description**

openbench's `analyze` and `rank` commands choose a statistical test from each metric's declared `score_kind` (for example `binary`). For a metric that comes from an installed plugin, that declaration is never seen, because the code reads saved scores without loading plugins first. The metric is treated as `unknown`, and the report gets the weaker interval-only analysis.

**Expected Behavior**

A plugin metric that declares `score_kind` as `binary` should be analyzed as `binary` in a fresh `openbench analyze` or `openbench rank` run, so it gets the exact McNemar test. A plugin that fails to load should not crash the command or be retried over and over.

**Current Behavior**

Before the fix, a plain `analyze` or `rank` on a plugin metric reported `score_kind: unknown`. The only workaround was a small launcher script in the custom metric tutorial that loaded plugins first and then called the CLI.

**Affected Components**

- `metric_score_kind` in `src/openbench/itemscores.py`, which looks the metric up in `METRIC_REGISTRY` without loading plugins
- `load_plugins` in `src/openbench/plugins.py`, the existing loader that `create_metric` already uses
- `docs/tutorial_custom_metric.md` and `tests/test_custom_metric_tutorial.py`, which documented and tested the launcher workaround

**Toolkit**

- Tool: Claude Code, used to read the issue, its thread, and the code it names (`metric_score_kind`, `load_plugins`, `create_metric`) and to check my reading of them. None of my course tools was run on this step.
- What it produced: the root cause traced to `src/openbench/itemscores.py` (around lines 32-38), and the finding that `load_plugins` loads each group once per process but does not cache a group that failed to load.
- Difficulties: I saw that a failed group is not cached, but my first plan did not account for the cost of retrying it on every lookup until the owner pointed it out.
- What changed: the plan gained the `_plugin_load_failed` flag (see Solution Approach).

---

## Reproduction Process

**Environment Setup**

macOS (Darwin 25.6.0), Python 3.12.13 in a virtual environment, openbench 0.5.0 from a clone of the upstream repo at commit 95809bb, pytest 8.4.2, and ruff 0.17.5. I set the project up with `python -m pip install -e ".[dev]"`. For the reproduction I extracted the custom metric tutorial's files into a scratch folder outside the repo (`repro107/`) and installed its plugin into the same virtual environment with `pip install .`. One challenge: that plugin stayed installed in the virtual environment after the reproduction and could have affected the test runs, so I removed it before running the repo's tests.

**Steps to Reproduce**

1. In `repro107/`, run `pip install .` to install the tutorial's plugin metric, `tutorial_normalized_match`, then `python make_inputs.py` to create the inputs.
2. Run `openbench evaluate` twice (a baseline and a challenger) with that metric.
3. Run `openbench analyze --results baseline.json challenger.json --metrics tutorial_normalized_match --format json --output comparison.json`, then `openbench rank` on the same results.
4. Observed: `comparison.json` and `ranking.json` both report `"score_kind": "unknown"`.
5. Run the same comparison through the tutorial's launcher, `python openbench_with_plugins.py analyze ...`, which calls `load_plugins("metrics")` first. Observed: `comparison-binary.json` reports `"score_kind": "binary"`.

**Reproduction Evidence**

- **Commit showing reproduction:** none for the reproduction itself, because I ran it in a scratch folder outside the repo. The fix commit, which holds the new tests that fail without the fix, is https://github.com/kelp-Shake/openbench-ai/commit/9b456464aaeda7df807aa04f2d2924170eb52cc1
- **Screenshots/logs:** `repro107/comparison.json` and `ranking.json` (`unknown`) against `comparison-binary.json` (`binary`). I also ran a larger comparison in `run-107/` with two local models on 120 cleaned answers each; `before-v3.json` reports `unknown` and `before-launcher-v3.json` reports `binary`.
- **My findings:** the bug is real and matches the issue exactly: the same results, the same metric, and only whether plugins were loaded decides `unknown` or `binary`. I reproduced it by hand and did not use `repro-check` on it.

**Toolkit**

- Tool: the custom metric tutorial's own commands, run with Claude Code's help. I did not run `repro-check` on this reproduction.
- What it produced: `comparison.json` and `ranking.json` reporting `score_kind: unknown`, and `comparison-binary.json` reporting `binary` through the launcher.
- Difficulties: the tutorial plugin stayed installed in my virtual environment, and my larger real-model comparison in `run-107/` took three runs (the `v1` to `v3` files).
- What changed: I removed the leftover plugin before running the repo's tests. Next time I would run `repro-check` on the report before building.

---

## Solution Approach

**Analysis**

`metric_score_kind` in `src/openbench/itemscores.py` (around lines 32-38) looks the metric name up in `METRIC_REGISTRY`. In a fresh process, plugin metrics are not in that registry yet, because plugins are only loaded on demand by `create_metric` through `load_plugins("metrics")`. `analyze` and `rank` never go through `create_metric`, so the lookup misses and the kind falls back to `unknown`. I confirmed in `src/openbench/plugins.py` that `load_plugins` loads each group at most once per process, returns early when `OPENBENCH_DISABLE_PLUGINS` is set, and raises `PluginError` for a plugin that fails to import without recording the group as loaded.

**Proposed Solution**

In `metric_score_kind`, when the name is not registered, call `load_plugins("metrics")` once and look again, the same pattern `create_metric` uses. Catch `PluginError` and keep returning `unknown`. Remember a failed load so it is attempted once, not on every lookup. I am deliberately not changing `plugins.py`: the failure flag lives in `itemscores.py` to stay inside this issue.

**Implementation Plan**

1. In `metric_score_kind`, load metric plugins when the name is missing, catch `PluginError`, and return `unknown` on failure.
2. Add a module-level `_plugin_load_failed` flag so a broken plugin is not retried on every lookup.
3. Add `tests/test_metric_score_kind_plugins.py`, using a throwaway plugin on `PYTHONPATH` and fresh interpreters.
4. Remove the launcher workaround from `docs/tutorial_custom_metric.md` and update `tests/test_custom_metric_tutorial.py`.

Deviation: step 2 was not in my first plan, which I posted in my claim comment. The owner replied with it on Nov 15 ("make sure a broken plugin doesn't trigger a fresh load attempt for every metric lookup"), because `load_plugins` does not cache a failed group, and I added it.

**Toolkit**

- Tool: Claude Code, for tracing the code and drafting the plan. I did not run `plan-check` on it. The plan went out in my claim comment, and the owner reviewed it there.
- What it produced: a four-step plan that the owner approved ("The plan looks right").
- Difficulties: the plan missed that a broken plugin would be retried on every lookup, which the owner raised.
- What changed: I added the `_plugin_load_failed` flag and recorded it as a deviation.

---

## Testing Strategy

The new tests re-run the reproduction in fresh interpreters, because the bug only shows in a new process. Five tests in `tests/test_metric_score_kind_plugins.py`:

- a full `evaluate` followed by `analyze` reports `binary` (this failed before the fix with `unknown`)
- with plugins disabled the kind stays `unknown`, and with them enabled it is `binary`
- a plugin that fails to load gives `unknown` with no crash, and a built-in metric still reports its own kind
- a broken plugin is attempted once across several lookups
- a metric that is already registered never calls `load_plugins`

The tutorial test, which now asserts `score_kind` is `binary` on the plain `comparison.json` and `ranking.json`, also failed without the fix and passes with it. Against the repo's own checks: `pytest -W error::SyntaxWarning` gave 724 passed and 19 skipped, and `ruff check src tests examples scripts` passed. I did not rerun the real-model comparison from `run-107/` after the fix; the before and after evidence is the tests above.

**Toolkit**

- Tool: pytest and ruff, run through Claude Code.
- What it produced: five new tests in `tests/test_metric_score_kind_plugins.py`, a changed tutorial test, and a full run of 724 passed, 19 skipped, with ruff clean.
- Difficulties: the bug only shows in a fresh process, so ordinary in-process tests would not catch it. I used fresh interpreters and a throwaway plugin on `PYTHONPATH`.
- What changed: nothing after the first full run.

---

## Implementation Notes

**Nov 15**

Dropped flisk #4190 because half of it looked already fixed, and picked openbench-ai #107 from my scan (rank 4). I checked by hand that `metric_score_kind` still does not load plugins, and that nobody was on the issue: no assignee, no comments, no open PRs. I read `load_plugins` and found that a failed group is not cached. I reproduced the bug with the tutorial (`unknown` on plain `analyze`, `binary` through the launcher), and posted my claim at 22:24 UTC with a plan and a one-week promise. The owner replied an hour later with the broken-plugin requirement.

**Nov 20**

Wrote the fix in `itemscores.py` with the `_plugin_load_failed` flag, the five new tests, the tutorial test change, and the tutorial edit, on branch `fix/107-plugin-score-kind`. I removed the leftover tutorial plugin from my virtual environment so the tests ran without it, and did not commit until the fix was done.

**Nov 22**

Committed (9b45646) and opened PR #188 from my fork: 724 passed, 19 skipped, ruff clean. I put the flag in `itemscores.py` rather than `plugins.py` to stay inside the issue, and said in the PR that I would move it if the owner preferred.

**Nov 23**

The owner merged the PR (merge commit 2e7cb55) and closed #107. I then applied the three scout fixes I had logged but not applied: the merged-PR rule, the `still-exists` check, and the tie-break.

**Toolkit**

- Tool: Claude Code for editing, and git for the branch and commit.
- What it produced: branch `fix/107-plugin-score-kind` and one commit, 9b45646, changing four files (+181, -23).
- Difficulties: none met during the build. I held the commit until the fix was finished.
- What changed: nothing.

---

## Pull Request

**PR Link:** https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/188

**PR Description:** The description starts with "Fixes #107". It explains what was wrong (`metric_score_kind` looked a metric up in `METRIC_REGISTRY` without loading plugins, so a fresh `analyze` or `rank` reported `unknown`), then what changed: plugins are loaded once when the name is missing, a failed load leaves the kind `unknown`, a `_plugin_load_failed` flag stops a broken plugin from being retried on every lookup, and the launcher workaround is removed from the tutorial and its test. It then lists the five new tests and the results (`pytest -W error::SyntaxWarning`: 724 passed, 19 skipped; `ruff check`: passed), and offers to move the failure flag next to `_LOADED` in `plugins.py` if the owner prefers.

**Maintainer Feedback:**

- Nov 15: on the issue thread, the owner answered my claim ("It's yours, thanks! The plan looks right") and added one requirement: a broken plugin must not trigger a fresh load attempt on every metric lookup.
- Nov 20 to 22: I addressed it with the `_plugin_load_failed` flag and a test that a broken plugin is attempted once, and I described it in the PR.
- Nov 23: the owner merged the PR and commented that it "fixes a real statistical bug: plugin metrics now get the exact McNemar test they declare," praised the broken-plugin handling and the fresh-interpreter tests, and suggested #180 as another issue. No changes were requested.

**Status:** Merged on Nov 23 (merge commit 2e7cb55). Issue #107 is closed.

**Toolkit**

- Tool: git and GitHub (I opened the PR myself). I did not run `pr-precheck` on it, because my notes show no run.
- What it produced: PR #188, opened Nov 22 and merged about eleven hours later, with no changes requested.
- Difficulties: none met. The review had nothing to fix.
- What changed: nothing in the PR. The gap is that no tool checked the PR package before I opened it; I would run `pr-precheck` first next time.

---

## Learnings and Reflections

**Technical Skills Gained**

How openbench loads plugins on demand: `load_plugins` loads each group once per process (`_LOADED`), returns early when `OPENBENCH_DISABLE_PLUGINS` is set, and raises `PluginError` for a plugin that fails, without caching the failure. Why a metric's declared `score_kind` matters: `binary` selects the exact McNemar test, while `unknown` falls back to interval-only analysis. How to test a bug that only shows in a new process, using fresh interpreters and a throwaway plugin on `PYTHONPATH` so nothing is installed. And how to remember a failed load safely with a module-level flag that is checked before the retry.

**Challenges Overcome**

My first search, over 29 company-backed repos, overwhelmed me, so I reset it on Nov 11 around products I would enjoy. My scout's accepts kept going stale (openslop #1221, then pi-mcp-extension #338 on Nov 25), so I learned to check the assignee, the state, and any merged PR right before claiming, and I added checks for it. The owner's broken-plugin requirement on #107 was a case my plan had missed, and I solved it with a flag that makes a failed load happen once. Last, I submitted Assignment 5 early by mistake on Nov 23, with most sections still blank, and scored 10 of 250. I am filling them in for a resubmission.

**What I'd Do Differently Next Time**

I would write the story as I work, not at the end, because the blank sections cost me almost all of my first score. I would apply the fixes I find in my scout as soon as I find them: I logged three problems on Nov 11 and Nov 15 and applied them on Nov 23, after the contribution, so they did not help me choose. I would run `repro-check`, `plan-check`, and `pr-precheck` before posting the reproduction, the plan, and the PR, and install the voice guard before claiming, not after. And I would check the deadline against the extension in writing before submitting.

---

## Resources Used

- Issue #107, the task list and the files it named: https://github.com/lakshaychhaba0001-sys/openbench-ai/issues/107
- The owner's reply to my claim, which approved my plan and added the broken-plugin requirement: https://github.com/lakshaychhaba0001-sys/openbench-ai/issues/107#issuecomment-6903124789
- `docs/tutorial_custom_metric.md` in openbench-ai, whose commands I used to reproduce the bug
- `src/openbench/plugins.py` and `create_metric` in `src/openbench/metrics/__init__.py`, which showed the plugin-loading pattern to copy
- The owner's merge comment on PR #188, which confirmed the fix: https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/188
- The `gh search issues` manual, for the queries behind my scan: https://cli.github.com/manual/gh_search_issues

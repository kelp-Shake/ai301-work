# Fixing how openbench-ai analyzes plugin metrics

## Overview

In this project I worked on a tool that compares AI models in Python by providing questions and answers to be scored. My contribution was fixing the plugin loading. Plugins are additional metrics that go beyond the ones in openbench-ai. The issue was that the commands analyze and rank gave metrics added by plugins an unknown score type, which led to a weaker comparison. I fixed it by making the commands load plugins for unknown metrics and remember if a metric previously failed to load. The owner merged my pull request on Nov 23 and closed the issue: https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/188. I found the issue with a scout whose rubric and search strategy I wrote. I also wrote my own voice guide for my comments to the owner.



## What happened

### The contribution: openbench-ai #107

On Nov 15 my scout helped me find the openbench-ai #107 issue. Before claiming it I checked that `metric_score_kind` still didn't load plugins and that nobody was assigned or had opened a pull request. I reproduced the bug with the project's custom metric tutorial. The same results gave a different answer depending on whether plugins were loaded first. A plain `analyze` reported the plugin metric as `unknown`:

```json
"score_kind": "unknown"
"message": "Metric 'tutorial_normalized_match' has score_kind 'unknown'; only a confidence interval is reported."
```

and the tutorial's launcher script, which loads plugins first, reported `binary`:

```json
"score_kind": "binary"
```

I posted my claim that evening with a plan and said I could finish it in a week. The owner replied, "It's yours, thanks! The plan looks right," and added one requirement my plan had missed: a broken plugin must not trigger a fresh load attempt on every metric lookup. `load_plugins` doesn't record a failed group as loaded, so my first version would have retried it every time. I changed the plan and added a module-level flag:

```python
_plugin_load_failed = False
...
    if key not in METRIC_REGISTRY and not _plugin_load_failed:
        from openbench.plugins import load_plugins
        try:
            load_plugins("metrics")
        except PluginError:
            _plugin_load_failed = True
```

On Nov 20 I wrote the fix and five tests in `tests/test_metric_score_kind_plugins.py`. The bug only shows in a new process, so the tests run fresh interpreters with a throwaway plugin on `PYTHONPATH` and install nothing. One of them runs `evaluate` and then `analyze` and failed before the fix with `unknown`; another checks that a broken plugin is attempted only once. The repo's own checks passed: 724 tests passed, 19 skipped, and `ruff` was clean. I opened PR #188 on Nov 22. The owner merged it on Nov 23 with no changes requested, closed #107, and commented that it "fixes a real statistical bug: plugin metrics now get the exact McNemar test they declare."

### Tool 1: issue-scout

The scout is a skill that searches GitHub for first-contribution issues and grades each one against a rubric and a search strategy that I wrote. My first version filtered for company-backed startups. I hand-checked 29 repos and found too much to sift through and few good issues, so on Nov 11 I reset it. On Nov 15 I wrote a new strategy from my fit profile: three `gh search issues` queries for `good first issue` bugs and features in Python and TypeScript, at most two results per repository. The scan returned 274 unique issues, I graded the top five, and all five were accepted. #107 was rank 4.

The scout missed things, and the misses are why I changed it. cursor-boston #553 passed the `unclaimed` check even though a merged pull request had already done the work. devtrack #1479 passed all six checks, but when I searched the code by hand there was nothing left to fix. openslop #1221 was assigned to someone else within days of my accepting it. I found those on Nov 15, but I only changed the rubric on Nov 23, after my pull request was merged, so the fixes did not help me choose #107. I checked #107 by hand, and the owner confirming my plan an hour after I claimed it is what showed the accept held up. The Nov 23 changes were a merged-pull-request rule in `unclaimed`, a seventh required check called `still-exists`, and a tie-break on the opener's association. On Nov 24 I also replaced `bounded-work` with `scope-feasible` and added a difficulty note. Before and after:

```text
Before: bounded-work: "...Fails when the body is mostly a list of other issue numbers ... or when it asks for a CATEGORY of change..."
After:  scope-feasible: "...fails only when there is no single piece of work in it... An open design edge, an 'etc.', or several files involved never fails this check; that raises the difficulty note instead."
```

The new checks caught a stale accept on Nov 25. pi-mcp-extension #338 was an accept on Nov 24 and was closed the next day by a merged pull request. The re-grade rejected it:

```json
{"name": "unclaimed", "grade": "fail", "evidence": "merged PR #377 by nightlab-agent (honor callbackPort with a portless callbackUrl) closed the issue on 2026-11-25"},
{"name": "still-exists", "grade": "fail", "evidence": "src/config-compat.ts now has combineCallbackAliases(callbackUrl, callbackPort), which fills in the missing port"}
```

The tie-break did not work as I hoped. On Nov 24 a full rescan of 283 issues put an owner-filed bug with no comments at the top of every result, so the tie-break separated nothing.

### Tool 2: voice guide

I wrote my voice guide in October, inside `repro-check` and `plan-check`: three rules (say what I think and mark it unconfirmed, state my next step, name a detail from the issue) and a list of things I never post. By Nov 24 it still said nothing about claims, questions or follow-up pings to a maintainer. I asked Claude to draft four upstream rules, which I kept: a claim carries a plan and a date I can keep, I say what I checked before I claim, one question a maintainer can answer in one reply, and one ping with something new. I also installed the voice guard, a hook that holds `gh issue comment`, `gh pr comment` and the matching `create` commands against the guide before they go out.

```text
Before (Oct): "Rule: Name a detail from the issue. Every comment names something particular to this issue, so it couldn't fit any other one."
After  (Nov 24), added: "Rule: A claim carries a plan and a date I can keep ... I don't promise 'soon.'"
```

The guard stopped my own rules draft on Nov 24 and quoted my rule back to me:

```text
2026-11-24 16:52 [manual] stop: rule broken: "Every comment names something particular to this issue, so it couldn't fit any other one."
```

That is the only evidence it works. I installed the guard after my claim and PR for #107, so it never checked a real comment of mine, and both entries in its log are tests.

## Limitations and what's next

The scout only gives a snapshot. Its accepts went stale within a day (#1221, then #338), and I applied my own fixes after I had picked #107, so none of them helped me choose it. Next I would re-check the assignee, the state and any merged pull request automatically right before I claim.

The voice guard only covers `gh` comment and create commands, so a comment posted on the website or through a raw `gh api` call walks around it, and it did not exist when I claimed #107. Next I would install it before claiming and run it on a real comment.

For the contribution, I did not rerun the real-model comparison after the fix, and I did not run `repro-check`, `plan-check` or `pr-precheck` on the reproduction, plan or pull request. I also did not build a ship-gate or a PR monitor, because the owner merged the pull request before I needed them. Next I would run those checks before posting, not after.

# UI Monorepo CI: Speaker Guide (slide by slide)

Companion to the deck **"Cutting MR pipelines from 40 to under 10 minutes"** (25 slides, ~60 minutes, then 15 minutes for your questions).

## How to use this guide

Every slide has the same four parts:

| Part | What it is | When to use it |
| --- | --- | --- |
| **Understand** | What the slide really means, the technology behind it, and why it matters. Longer than what you say. | Read it now, to know the context. |
| **Say** | The optimal spoken text: 45–120 seconds, plain sentences. Not to read word for word; learn the flow. | Rehearse it aloud. |
| **If they push back** | Likely questions and short answers. | Keep in your head for the probing. |
| **Numbers** | The few numbers on this slide you must say right. | Quick check before the interview. |

**Three rules for the whole talk**

1. **Headline first.** Say the slide's point in your own words, then point at the evidence, then one sentence on the trade-off, then move on. Never read the slide.
2. **Numbers are estimates.** Say "about" and once, on slide 4, "these are my working estimates; in reality week one is measuring."
3. **Defend in six steps** when pushed: acknowledge → decision → reason → risk → guardrail → what would change my mind.

**Time checkpoints:** slide 7 at ~15 min · slide 13 at ~35 min · slide 19 at ~50 min · slide 24 at ~60–65 min.

**Words used in this guide**

| Word | Meaning |
| --- | --- |
| MR | Merge request (GitLab's name for a pull request) |
| Pipeline | The automatic chain of CI jobs GitLab runs for one commit |
| Job | One step of the pipeline, run on one runner (machine) |
| Runner | A machine (VM or container) that executes jobs; here self-hosted |
| Critical path | The longest chain of jobs that must wait for each other; it alone decides how long the pipeline takes |
| p50 / p90 | Median / 90th percentile: half of MRs finish faster than p50; 90% faster than p90 |
| Affected | The packages a change can influence: the changed ones plus everything that depends on them |
| Artifact | Files a job saves for later jobs in the same pipeline (e.g. `dist/`) |
| Cache | Files kept between pipelines to save work (e.g. the pnpm store) |
| Shard | One slice of a test suite, run on its own machine in parallel with the others |
| Flaky test | A test that passes or fails on the same code by chance |

---

## Slide 1 · Cover: "Cutting merge-request pipelines from 40 to under 10 minutes"

**Understand**
The title states the outcome, not the topic. The interviewers gave you a brief: a 50-package UI monorepo (pnpm workspaces, Vite, Vitest, Playwright, TypeScript), GitLab CI on self-hosted runners, 12 teams, hundreds of MRs a week, a 40-minute MR pipeline that is flaky and hard to read. They want 10 minutes at p50, queue time included. The subtitle "using the stack you already have" is your main design principle: no new tools on the main path; new tools only as measured upgrades. That principle is also your personal story (you learned to justify tools with data).

**Say** (~30 s)
> "Hi, I'm Petr. Over the next hour I'll walk you through a design that takes a typical merge request from about 40 minutes to under 10, using pnpm, Vite, Vitest, Playwright and TypeScript as they are, and how I'd prove it with real measurements. I'll give you the answer first, then show how I get there, and I'll stop a few times for pushback. The last 15 minutes I'd like to use for my questions to you."

**Numbers:** 40 → under 10 minutes · 50 packages · 12 teams.

---

## Slide 2 · TL;DR: "A typical MR drops from ~42 to ~9 minutes with the stack you already have"

**Understand**
Bottom line up front: senior audiences relax when they know where you are going. The four cards are the whole talk in four lines:
- **Do less:** run only the packages a change can affect (a typical MR changes 1–3 packages, which with their dependents is a handful of the 50), using pnpm's own dependency graph.
- **Never do work twice:** each tool keeps its own cache (pnpm store, TypeScript incremental info, ESLint cache, a CI image with browsers built in). GitLab only carries the caches.
- **Fix the slow end:** the preview deploy and Playwright E2E form the end of the chain. E2E tests the built app inside its own job (no waiting for the deploy) and runs on 5 machines.
- **Make it trustworthy:** flaky tests get an owner and a deadline; failures show in ~3 minutes; so people stop rerunning pipelines.
"~42" (not 40) is because you added 2 minutes of queue and clone to the brief's 40: queue time counts in their target. "~8.5–9.5" is the honest p50 range after the core plan. Nx is the optional upgrade: you will only adopt it after a benchmark.

**Say** (~30–45 s)
> "Here's the short version. A typical MR goes from about 42 minutes, counting the queue, to about 9, and I only use the tools you already have. Four ideas. Do less: check only what a change can affect. Never do work twice: each tool reuses its own work. Fix the slow end: the deploy and the browser tests. And make it trustworthy, so people stop rerunning pipelines. Nx is an optional upgrade that has to earn its place in a benchmark. All numbers are my working estimates; in reality, week one is measuring."

**If they push back**
- *"Why not just add Nx from day one?"* → "It's a new tool for 12 teams to learn and own. The given stack already gets under 10. Nx mainly speeds up repeats, so I'd prove that with data first. Slide 21 has the benchmark."

**Numbers:** ~42 today · ~8.5–9.5 after core · a handful of 50 packages.

---

## Slide 3 · Agenda: "We'll go from the problem to a rollout plan in seven steps"

**Understand**
Signposting. It shows you manage time and that their probing will have a place. Minutes per step: problem ~10, lever 1 ~6, lever 2 ~6, lever 3 ~12, trust and local vs CI ~8, branches and Renovate ~6, beyond the core ~6, close ~5; then their 15 minutes for your questions.

**Say** (~20 s)
> "Here's the route: first the problem, and why parallel jobs alone don't get us there. Then the three levers, how we keep it trustworthy and what runs on laptops, how branches and Renovate behave, and what lies beyond the core plan, including rollout. Please interrupt me any time."

---

## Slide 4 · Target: "I'm optimizing the median MR, queue time included, without letting more bugs through"

**Understand**
This slide defines "done" before any solution, which is what seniors look for.
- **p50 of a typical MR**: the median. A "typical MR" touches 1–3 packages and one app. Main target p50 ≤ 10; secondary target p90 ≤ 15. Changes to a shared foundation (design tokens, root config, the lockfile) run everything and will mostly sit in that slower tail, so we track those full runs separately.
- **Queue time counts**: a job waiting for a free runner is waiting the engineer feels. So runner capacity is part of the design (appendix: ~40 concurrent job slots at peak).
- **Quality guardrails**: speed must not come from skipping checks blindly. Escaped bugs (bugs found after merge) must not rise; flaky and rerun rates must fall.
- **First red ≤ 3 min for cheap checks** (lint, format, types): a browser-test failure can only show when that test runs (~6–9 min).
The footer says the minutes are estimates: the brief gives only the 40-minute total, so the split per stage is your assumption.

**Say** (~60 s)
> "Before solutions, what does done mean? The target is the median merge request, with queue time counted, because that's what engineers feel. My secondary target is p90 under 15; changes to a shared foundation run everything and mostly land in that tail. Speed can't come from letting bugs through, so escaped bugs must not go up, and flaky reruns should go down. And a lint or type error should turn red within about three minutes. One honest point: the brief gives only the 40-minute total. The split you'll see next is my assumption, and in week one I'd measure it from the GitLab API."

**If they push back**
- *"How do you measure p50 with queue time?"* → "From the GitLab API: finished minus created for each MR pipeline that wasn't cancelled by a newer push, plus each job's queued duration. I'd also track time to first failure, retry-adjusted time to green, and runner-minutes. A small dashboard from that data is phase zero."
- *"How do you measure escaped bugs?"* → "Failures that the full nightly or main pipeline finds but the MR pipeline passed, integration failures on the train or main, and production regressions over a rolling window. If they rise, we widen what the MR runs."

**Numbers:** p50 ≤ 10 · p90 ≤ 15 · first red ≤ 3.

---

## Slide 5 · Today: "Today eight stages run in a line, so a one-file change waits ~42 minutes"

**Understand**
The Gantt chart (bars on a minutes axis) shows today's assumed pipeline: each stage starts only when the previous one ends (GitLab `stages:` run in order), and each stage runs for all 50 packages.
"Eight stages" are the eight jobs in the brief; queue + clone is waiting, not a stage, which is why the chart has nine bars.
Assumed split: queue + clone 2 · install 4 · lint + format 3 · type check 5 · Vitest 7 · Vite build 6 · contract checks 2 · deploy preview 4 · Playwright E2E 9 = ~42.
Why each is slow: cold runners and full clones; a cold pnpm store (downloads every package); lint and type check over the whole repo with no cache; all unit tests in one job; every package built; a deploy on the critical path; the whole E2E suite over the network against a real environment.
Longest stage today: **Playwright E2E (~9 min)**. The brief asks which stage is longest now and in the 10-minute version: E2E in both (~3–4 per shard after).

**Say** (~60 s)
> "Here's my assumed split of today's pipeline. Every stage waits for the one before it, and everything runs workspace-wide. So a one-line change in one button waits exactly as long as a change to everything: about 42 minutes. The longest stage is Playwright, about 9 minutes, then Vitest and the build. The obvious first idea is to run these in parallel. Let's see what that gives."

**Numbers:** 2 · 4 · 3 · 5 · 7 · 6 · 2 · 4 · 9 = ~42. Longest: E2E 9.

---

## Slide 6 · Parallel: "Parallel jobs alone stop at ~25 minutes, because build, deploy and E2E form a chain"

**Understand**
The key insight of the talk. With GitLab's `needs:` keyword, jobs form a DAG (a graph of dependencies) instead of stages in a line, so independent jobs start as soon as their inputs are ready.
- Lint, type check and Vitest need only the install, so they start at minute 6 and finish by minute 13; contract checks by 14. They are "hidden": they run beside the chain.
- But build → deploy → E2E really depend on each other: you can't deploy before building, or test the preview before it exists. Install 4 + build 6 + deploy 4 + E2E 9 = 23, plus 2 for queue and clone = **~25**.
- 42 → 25 is only about a 40% cut; reaching ~10 needs about 75%. The missing ~15 minutes are all inside the chain. Making the hidden jobs faster changes nothing. Only shortening the chain helps.
The **critical path** is the longest chain of dependent jobs. Its length is the pipeline's minimum time, even with unlimited runners.

**Say** (~90 s, slow down here)
> "This is the most important slide, so I'll slow down. If I only make jobs parallel, lint, type check and unit tests start right after install, and they're all done by minute 14. But build, deploy and E2E really do depend on each other: you can't deploy before you build, or test a preview that doesn't exist yet. That chain is 23 minutes, plus 2 for the queue: about 25. That's about a 40% cut, and we need about 75%. All the missing 15 minutes sit inside the chain. So the plan has to shorten the chain itself, and that's what the three levers do. Any pushback before I move on?"

**Detail to know:** in GitLab every job starts in a fresh container, so `needs:` only orders jobs and passes artifacts; it does not share installed files. Every job runs its own `pnpm install --frozen-lockfile --prefer-offline` from the warm store (~0.7 min, already counted inside each job's time in the estimates). The setup job only works out what is affected.

**If they push back**
- *"More runners?"* → "More runner slots cut waiting for a machine; they don't shorten a chain of jobs that depend on each other. Faster machines or splitting the work on the chain do. With unlimited runners the floor is still ~25."
- *"Why is contract checks hidden?"* → "It needs the build, but takes 2 minutes while deploy + E2E take 13, so it finishes long before."

**Numbers:** 4 + 6 + 4 + 9 = 23 (+2) = ~25. Cut ~40%, needed ~75%.

---

## Slide 7 · Levers: "Three levers shorten the chain; making it trustworthy keeps it short"

**Understand**
Overview of the plan, mapped to the chain:
- **Lever 1, do less** → build 6 → ~2.5 (only affected apps; libraries compiled from source), E2E 9 → ~5 (only affected test areas + smoke).
- **Lever 2, never twice** → install 4 → ~1 (warm pnpm store, browsers already in the CI image), queue + clone 2 → 0.5 (warm runners, shallow fetch).
- **Lever 3, fix the slow end** → deploy 4 → 0 on the chain (moves beside it), E2E 5 → ~4 (5 shards, app served inside the job).
- **Trust** doesn't shorten the chain; it prevents reruns (each rerun is another full wait) and keeps red meaningful.
Colour code used everywhere: **amber = today**, **teal = after (Core)**, **violet = improvement / upgrade**. Core = given stack, needed to reach ≤ 10. Improvement = adds margin, some need a new tool.
This matches the four sources of CI waste that Nx's own monorepo guide lists: running what a change can't affect, recomputing what's computed, running in series what can run in parallel, rerunning because of flakiness.

**Say** (~60 s)
> "So there are three levers, all aimed at that chain. Do less: only the packages a change can affect; that shrinks the build and the browser tests. Never do work twice: each tool keeps its own results, which takes install from four minutes to about one. Fix the slow end: the preview deploy leaves the chain, and E2E splits across five machines. The fourth card keeps it fast over time: trust. If people don't trust red, they rerun, and every rerun is another full wait. In the deck, teal means core, built from the given stack and needed for 10; violet means an optional improvement."

---

## Slide 8 · Affected: "Run only what a change can affect: 2 packages instead of 50"

**Understand**
**What "affected" means:** the changed packages plus every package that depends on them, directly or indirectly. Example: you change A (design tokens). B (button) imports A, so B must be linted, type-checked and tested again. C (charts) doesn't use A, so it's skipped.
**How pnpm knows:** each `package.json` lists workspace dependencies (`"@ui/tokens": "workspace:*"`). pnpm builds the graph from them.
**The command:** `pnpm --filter "...[$BASE]" run test`
- `[$BASE]` = packages with files changed since the base commit (the merge-base with main).
- The leading `...` = plus everything that depends on them.
**Where it runs:** a small `ci/affected.sh` script runs once in the setup job, writes the list into a GitLab `dotenv` artifact, and later jobs read it as a variable.
**What pnpm can and can't see:** only declared dependencies. pnpm's strict `node_modules` already makes an undeclared import of another workspace package fail, and a lint rule (`import/no-extraneous-dependencies`) catches the rest, so the graph stays true.
**Jobs are fixed, the work inside them varies:** GitLab decides which jobs exist before the setup job runs, so a dotenv variable can't add or remove jobs. Each job reads the affected list and exits early with "nothing to do" when its part is empty.
**Safety defaults:**
- Root config files (`pnpm-workspace.yaml`, root `package.json`, `tsconfig.base.json`, ESLint/Vitest/Playwright configs, `.gitlab-ci.yml`, `ci/`) → full run, because they can change every package.
- **Any lockfile change → full run**, because a version bump can move shared transitive versions.
- Safer still, the rule is inverted: any changed file outside a known package folder (for example `.npmrc`, `patches/`, Dockerfiles, shared CI templates) triggers a full run unless it is on a short "harmless" list (docs, README).
- An unexpected empty result, or a base commit that can't be found, means a full run, never a green pipeline that checked nothing.
- A nightly full run catches anything the rules miss.
**Common bug:** comparing against the wrong base. Use GitLab's `CI_MERGE_REQUEST_DIFF_BASE_SHA` (the merge-base), not the tip of main. pnpm accepts a commit SHA inside `[...]`. With GitLab's default shallow clone the base commit may be missing, so the setup job clones with full history (`GIT_DEPTH: 0`) or fetches the base first; if the base still can't be resolved, it runs everything. Merged-results and merge-train pipelines (`CI_MERGE_REQUEST_EVENT_TYPE`) compare against the target branch state instead.
**Handing the list to other jobs:** the script writes one line per variable into a file, and GitLab turns it into variables for later jobs:
```bash
echo "AFFECTED_FILTER=...[$BASE]" >> affected.env   # or FILTER=./** on a full run
```
```yaml
setup:
  artifacts:
    reports:
      dotenv: affected.env      # later jobs with needs: [setup] get $AFFECTED_FILTER
```

**Say** (~90 s)
> "Lever one is doing less. Say I change package A, the design tokens. The button, B, imports A, so B must be checked too. Charts, C, doesn't use A, so it's skipped. pnpm already knows this graph from the workspace dependencies. This filter, with the three dots and the base commit, means 'what changed, plus everything that depends on it'. A small script runs this once in a setup job and hands the list to the other jobs. Two safety defaults: if the lockfile or anything outside the packages changes, we run everything, and a nightly full run catches whatever a rule missed."

**If they push back**
- *"How do you know skipping is safe?"* → "Shadow mode: for two weeks the affected pipeline runs next to the full pipeline without blocking anyone. Any reproducible failure that the full run finds and the affected run misses is a missed rule, and we fix it before switching the gate (slide 22). Flaky and infrastructure failures are filtered out first."
- *"What about a change to a test helper or a shared config inside a package?"* → "It's inside a package, so that package and its dependents run. Shared config at the root triggers a full run."
- *"A lockfile bump always runs everything? Isn't that slow for Renovate?"* → "Yes, deliberately safe. That's why a Renovate MR is ~11–13 minutes, the full-run p90 case, not ~9. Renovate is grouped and moved off-peak to its own runners (slide 20); Nx could narrow it to the users of the bumped library later."

**Numbers:** ~3 of 50 packages for a typical MR.

---

## Slide 9 · pnpm graph: "pnpm already knows the graph, so we don't need a new tool for this"

**Understand**
Three ways to decide what runs:
| | GitLab `rules:changes` (default) | pnpm `--filter` (your main path) | Nx affected (upgrade) |
| --- | --- | --- | --- |
| Knows B uses A? | No: matches changed file paths but doesn't infer dependencies, so dependents need hand-written rules in every job | Yes, from workspace dependencies | Yes, from dependencies and imports |
| Reuses past results? | No | No (each tool caches separately) | Yes: task cache, skips tasks whose inputs are unchanged |
| Lockfile change | Hand-written | Full run (safe) | All projects by default; only the users of the bumped library with `projectsAffectedByDependencyUpdates: "auto"` |
| New tool? | No | No | Yes |
| Setup | Rules in every job, drift over time | One ~30-line script | `nx.json` inputs + 2-day spike |
Decision: pnpm filter now; Nx only if it wins a benchmark (slide 21). Skippable if you are behind; then say it in one sentence on slide 8.

**Say** (~45–60 s)
> "Three ways to pick what to run. GitLab path rules match changed files, but they don't know that B depends on A unless someone writes that by hand in every job, and those rules drift. The pnpm filter knows the dependency graph and needs one small script, no new tool. Nx also knows imports and can skip work it has done before, but it's a new tool for twelve teams to own. So: pnpm filter now, and Nx only if a benchmark shows it pays."

---

## Slide 10 · Caching: "Each tool reuses its own work; GitLab only carries the cache"

**Understand**
Caching = keep the result of work between pipelines so the next one doesn't repeat it. The key point (and the mistake to avoid): **each tool has its own cache, in its own bucket**:
1. **pnpm store** (`.pnpm-store`): the downloaded package files. GitLab `cache:` keyed on the hash of `pnpm-lock.yaml` (`key: files:`), with `fallback_keys` to main's cache, saved in shared runner cache storage (S3/MinIO). Install: 4 → ~0.7 min. `node_modules` is never cached: pnpm recreates it from the store by linking files (usually well under a minute; to be benchmarked), and a cached `node_modules` goes stale.
2. **TypeScript incremental**: `incremental: true` / project references (`tsc -b`) write `.tsbuildinfo` files with hashes of each file; the next run re-checks only what changed. Cached by GitLab too.
3. **ESLint**: `--cache --cache-strategy content` keeps results per file content hash; unchanged files are skipped. Caveat: rules that use type information can depend on other files, which the cache doesn't track, so the cache key includes the ESLint config and plugin versions, and the nightly run lints with no cache.
4. **CI image**: a Docker image built from the official Playwright image plus pnpm, so browsers and system libraries are already inside; no download in every job. The image tag is pinned to the same Playwright version as `@playwright/test` in the lockfile, and Renovate bumps both together (a mismatch means Playwright can't find its browsers).
5. **GitLab**: carries caches (between pipelines) and artifacts (between jobs of one pipeline), and lets you retry a single failed job instead of the pipeline.
**Protected-branch caches:** GitLab keeps caches from protected branches (main) separate from MR branches by default, so MRs can't read main's cache out of the box. For the pnpm store we turn off "Use separate caches for protected branches", which is safe enough because pnpm checks every package against the integrity hash in the lockfile, and release builds don't use tool caches at all. MR and release jobs also run on separate runners, so MR code never touches release credentials.
**A new MR branch with no cache of its own** reads main's cache through `fallback_keys`; if even that misses, the job simply installs from the network and saves nothing, so main's cache is never polluted.
**Honesty rules** (cache poisoning = a wrong result saved and reused):
- only main pipelines write caches; MRs only read (`policy: pull`);
- keys come from the lockfile and tool versions;
- release builds run with tool caches off;
- caches expire and have a size cap (set as lifecycle rules on the S3/MinIO bucket; artifacts use `expire_in`).
**Cache vs artifact:** cache = speed-up between pipelines, may be missing, never required for correctness; artifact = a job's output that later jobs of the same pipeline need (e.g. `dist/`).

**Say** (~75 s)
> "Lever two: never do the same work twice. The important point is that each tool has its own cache, in its own bucket. pnpm keeps a store of downloaded packages, keyed by the lockfile, so install drops from about four minutes to under one. TypeScript keeps its incremental build info, so it re-checks only what changed. ESLint keeps a content cache. Our CI image already has the browsers and pnpm inside. And GitLab doesn't compute anything; it just carries these caches between pipelines. To keep the cache honest: node_modules is never cached, only main writes caches, and release builds don't trust tool caches at all."

**If they push back**
- *"Cache vs artifacts?"* → "A cache is a speed-up that may be missing; an artifact is an output the next job needs. `dist/` is an artifact; the pnpm store is a cache."
- *"What if a cache is corrupted?"* → "MRs can't write it, keys change with the lockfile, release ignores it, and a full nightly run with empty caches would expose it."

**Numbers:** install 4 → ~0.7.

---

## Slide 11 · Source libraries: "Libraries compile from source, so ~45 builds disappear"

**Understand**
Today every library builds its own `dist/` folder before apps can use it. Instead, an internal library's `package.json` points its entry to TypeScript source: `"exports": { ".": "./src/index.ts" }`. Vite compiles that source as part of the app build (Vite handles TypeScript natively). Result: only the ~5 apps build; about 45 library builds disappear. Build drops from 6 to ~2 minutes for a typical MR (affected apps only).
How the tools resolve source: Vite follows the workspace symlink in `node_modules/@ui/button` to `src/index.ts` and compiles it. TypeScript with `"moduleResolution": "bundler"` reads the same `exports` field and type-checks the source directly, so no `.d.ts` build is needed; `tsc -b` with `composite: true` project references keeps the type check incremental.
Same five scripts in every library, created by a generator script, so nobody hand-writes 50 files.
What disappears is the JavaScript bundling of each library. `tsc -b` with project references may still emit declaration files for type checking; that is a type check, not a bundle.
Trade-off: a package published to an external registry, or consumed by non-Vite tooling (Node scripts, SSR), still needs a real `dist/` build. Type checking still happens separately (`tsc -b`), so type errors aren't hidden. "~45 libraries + ~5 apps" is my assumption; week one confirms the real split.
Skippable if behind.

**Say** (~45–60 s)
> "Today every library builds its own dist folder before an app can use it. Instead, each internal library points its entry at its TypeScript source, and Vite compiles it as part of the app build. That removes about 45 separate builds; only the apps build. For 50 packages it's the same few lines, created by a generator. The trade-off: anything we publish to an external registry still keeps a real build."

**If they push back**
- *"Doesn't the app build get slower?"* → "A bit, because it compiles more code, but Vite is fast at this, and we drop 45 separate builds with their own startup cost. Net it's much faster."

**Numbers:** ~45 builds removed · build 6 → ~2.

---

## Slide 12 · E2E in its own job: "E2E tests the build in its own job; the preview deploys beside it"

**Understand**
Today: build → deploy preview (4 min) → Playwright E2E against the deployed preview over the network.
After: the build job saves `dist/` as a GitLab artifact. The E2E job downloads it and starts `vite preview` (a small static server for a built Vite app) inside the same job. Playwright's `webServer` config starts that server, waits until the URL answers, runs the tests and stops it.
```ts
webServer: {
  command: 'pnpm --filter @ui/web preview',   // serves apps/web/dist on port 4173
  url: 'http://localhost:4173',               // Playwright waits until this answers
  reuseExistingServer: !process.env.CI,       // locally, reuse a running dev server
},
```
The preview deploy still runs on every MR, for reviewers and designers, in parallel and non-blocking (`allow_failure: true`, one environment per MR with `auto_stop_in` and an `on_stop` cleanup job).
Careful: `allow_failure` means a failed preview doesn't turn the pipeline red; GitLab still waits for it to finish. It stays off the critical path because it starts with E2E and takes ~3–4 minutes, less than E2E plus the report (~4.5). If a deploy ever got slower, it would move to a separate downstream pipeline.
Effect: ~4 minutes off the chain, and fewer failures caused by network, DNS or a shared environment.

**Say** (~60–75 s)
> "Lever three starts with the deploy. Today E2E waits for a preview deploy, about four minutes, and then tests over the network. Instead, the build job saves the dist folder as an artifact, and the E2E job starts vite preview on it, right inside the job. Playwright's webServer setting starts the server and waits until it answers. The preview deploy still happens on every MR, for humans to click through, but beside the chain, not on it. That's about four minutes gone, plus fewer failures caused by the network."

**If they push back**
- *"Then you're not testing the real deployment."* → "Right, and that's on purpose for the MR gate. `vite preview` checks the built bundle, not the hosting setup (routing, CSP, CDN, auth redirects). Those are tested against the deployed environment on the merge train and on main (slides 13 and 19)."

**Numbers:** deploy 4 → 0 on the chain.

---

## Slide 13 · Mock vs real: "Mocked on MRs, real backend on main: integration is moved, not dropped"

**Understand**
With the app served inside the job, the backend question remains:
- **Option A, real backend on every MR**: most realistic, but a shared environment is slow, flaky (other people's data, deploys, outages) and hard to keep under 10 minutes.
- **Option B, mocked on the MR gate**: Playwright's `page.route()` returns fixed answers for API calls; `page.routeFromHAR()` replays recorded traffic from a HAR file. Fast and deterministic. Risk: missing an integration bug.
**Guardrails for B:** contract checks on every MR: Vitest validates every mock fixture and HAR file against the versioned OpenAPI schema of the backend, so a mock can't drift from the agreed API; the real backend is checked against the same schema on main; the same tests run against the real backend on the merge train and on main; full suite against a release-candidate environment for releases.
**One switch:** `E2E_BACKEND: mock` on MRs, `real` on train/main/release. Same test files: a shared Playwright fixture reads `process.env.E2E_BACKEND`; in mock mode it installs the routes or HAR before each test; in real mode it signs in with dedicated test accounts and creates its own data through the API, so tests don't collide.
Expect pushback: "E2E should never be mocked." Use the six-step defense.

**Say** (~75 s)
> "Here's a deliberate trade-off. On the merge-request gate I'd run the browser tests with a mocked backend, because that keeps the gate fast and deterministic. The risk is missing an integration bug, so integration isn't dropped, it's moved: contract checks run on every MR, and the same tests run against the real backend on the merge train and on main. One variable switches between them. If we saw integration bugs escaping, I'd add a small deployed smoke set to the train."

**If they push back**
- *"E2E should never be mocked."* → "Agreed that mocked browser tests aren't full end-to-end tests, so I call them browser tests with a mocked backend. Real end-to-end runs stay, on the train and main."
- *"Mocks drift from the real API."* → "Fixtures are validated against the API schema on every MR, and the real-backend run on main catches the rest within one merge. HAR files are re-recorded on a schedule with personal data removed, and unmatched requests fail the test."
- *"When do you switch the MR gate to mocks?"* → "Only after the real-backend run on the train or main is in place and stable. The rollout keeps today's real-backend coverage until then (slide 22)."

---

## Slide 14 · Shards: "Affected tests plus five shards turn ~9 minutes of E2E into ~4"

**Understand**
**Sharding** = splitting the test suite across machines. GitLab `parallel: 5` starts five copies of the job and sets `CI_NODE_INDEX` (1–5) and `CI_NODE_TOTAL` (5). Playwright's `--shard=$CI_NODE_INDEX/$CI_NODE_TOTAL` runs one fifth of the tests in each.
The headline gives both causes on purpose: running only affected areas takes E2E from ~9 to ~5, and five shards take it from ~5 to ~4.
**Fewer tests too:** an area map (in the repo) links packages to test tags; an unmapped package, or a change to shared pieces like auth, navigation or the app shell, runs the full suite. Tests carry tags (`{ tag: ['@checkout'] }`) for product areas, plus `@smoke` for a small critical set. An MR runs only the affected areas + smoke, chosen with `--grep`.
**One report:** each shard writes a blob report (`--reporter=blob`); a report job runs `playwright merge-reports` to produce one HTML report and JUnit XML for GitLab.
**Timing:** each shard has ~1 minute of fixed cost (start container, download artifact, start the server) + its share of tests + imbalance. Slowest shard ≈ 4 minutes, so ~3–4.
Trade-off: 5 machines instead of 1, so runner-minutes for E2E rise (cost, not wait). Skippable: can fold into slide 12.

**Say** (~60 s)
> "Two things shrink the browser tests. First, an MR runs only the test areas it can affect, plus a small smoke set, picked by tags: that takes about nine minutes to five. Then GitLab's parallel keyword starts five copies of the job, and each runs its share of the tests with Playwright's shard flag. Each shard saves a blob report, and one report job merges them, so engineers still see one report. The slowest shard is about four minutes, including about a minute to start."

**If they push back**
- *"Why five, not ten?"* → "Five is my starting point. Each shard has about a minute of fixed cost, so more shards cost more machine time for less gain. I'd benchmark three to six shards on wall-clock time, queue time and runner-minutes."
- *"How does the E2E job get the affected list?"* → "It needs both jobs: `needs: [setup, build]`, setup for the dotenv variables, build for `dist/`."
- *"Doesn't sharding cost more machine time?"* → "Yes: five shards each pay the ~1 minute start-up, so E2E runner-minutes go up while the wait goes down. We pay that back through fewer reruns and grouped Renovate (slide 21)."
- *"What if one shard gets all the slow tests?"* → "With `fullyParallel: true` Playwright splits by individual test, not by file, so shards come out even; we also split very large spec files and watch the slowest-shard time on the dashboard."

**Numbers:** 9 → ~3–4 per shard · 5 shards · ~1 min fixed per shard.

---

## Slide 15 · New pipeline: "The new pipeline puts ~8.5 minutes on the critical path"

**Understand**
The target pipeline: one setup job (clone, install from the warm store, run `affected.sh`, ~1.5 min), then three lanes in parallel:
- A. Static checks: lint, format, type check (2–3 min), hidden.
- B. Unit tests: Vitest in 4 shards (3–4 min), hidden.
- C. Build affected apps (~2) → E2E × 5 shards (~4) and contract checks (≤ 1); the preview deploy hangs off the build, non-blocking.
- Report job: merges reports, posts MR widgets and a summary comment (~0.5).
Critical path: queue 0.5 + setup 1.5 + build 2 + slowest E2E shard 4 + report 0.5 = **~8.5** (p50 range 8.5–9.5 with variance).
The bars show the running total: today 42 → parallel 25 → do less ~17.5 → caching ~12.5 → deploy off the chain ~9 → shards ~8.5. **No single lever reaches 10 alone.** Margin is thin (0.5–1.5 min), which is why improvements and Nx exist.

**Say** (~75–90 s)
> "Here's the whole new pipeline. A short setup job, then three lanes in parallel. Only one lane decides the wait: build, then E2E, then the report. Lint, types, unit tests and contracts all finish beside it. The bars show how it adds up: parallel gets us to 25, doing less to about 17 and a half, caching to about 12 and a half, moving the deploy off the chain to about 9, and sharding to about 8 and a half. No single lever gets under 10 on its own. The margin is thin, about half a minute to a minute and a half, which is why the improvements and the Nx benchmark exist. Any pushback before I move on?"

**Machine time:** about 40 runner-minutes per pipeline, about the same as today (4 unit shards and 5 E2E shards cost machine time), but finished 4–5x faster. Five E2E shards also need five free runners at once, which is part of the capacity plan.
**If real numbers come in above 10:** first cut per-job start-up and install time, then improve test distribution and runner capacity, then benchmark a task cache. Never weaken checks to hit the number.

**Numbers:** 0.5 + 1.5 + 2 + 4 + 0.5 = ~8.5 · 42 → 25 → 17.5 → 12.5 → 9 → 8.5.

---

## Slide 16 · Flaky tests: "Flaky tests get an owner and a deadline instead of silent retries"

**Understand**
A **flaky test** passes or fails on the same code by chance (e.g. it clicks "Pay" before the page finished loading). Cost: each rerun is another full wait, which destroys the p50, and people learn to ignore red. Merge trains make it worse: one flaky failure restarts every MR queued behind it.
The four steps (given stack only):
1. **Detect:** `retries: process.env.CI ? 1 : 0` in `playwright.config.ts`. A test that fails then passes on retry is reported as **flaky**; `trace: 'retain-on-failure'` keeps a trace of every failed attempt. (Today's `retries: 2` hides flakiness.)
2. **Quarantine:** tag it `@quarantine`; the gating E2E job uses `--grep-invert @quarantine`, and a separate non-blocking job runs quarantined tests.
3. **Fix:** the report job lists flaky tests and opens or updates one GitLab issue per test (no duplicates) via the API, assigned to the owning team from CODEOWNERS. The bot never quarantines anything itself: the owner reproduces the failure and adds `@quarantine`, so a real regression can't be hidden. Deadline 2 weeks: fix it, replace it with reliable coverage, or retire it with approval. Typical fixes: web-first assertions (`await expect(...).toBeVisible()`), per-test data, mocked network and clock, fixed timezone.
4. **Retry machines only:** GitLab `retry: { max: 1, when: [runner_system_failure, api_failure] }` retries infrastructure failures, never `script_failure` (a failing test). Timeouts are left out on purpose: a timeout can be a hung test or a real bug.
The same policy covers Vitest flakes (shared state, timers, test order).
Measure: flaky rate, quarantine size, issues past deadline (target zero).

**Say** (~75 s)
> "The brief says the pipeline is flaky, and flakiness quietly costs a lot: every rerun is another full wait, and people stop trusting red. So, four steps. One retry in CI, to detect flakiness, not to hide it: a test that fails and then passes is marked flaky, with a trace. A bot opens an issue for the owning team, and the owner moves the test to quarantine, with two weeks to fix it, replace it, or retire it. The quarantine job doesn't block merges, and the bot never quarantines on its own, so a real regression can't be hidden. And GitLab retries only machine failures, never failing tests. This also keeps merge trains usable."

**If they push back**
- *"Does a flaky test fail the pipeline?"* → "No, it passes on retry and is reported. If we want stricter, Playwright's `--fail-on-flaky-tests` makes it fail."
- *"Quarantine means less coverage."* → "For at most two weeks, visible on a dashboard, with an owner. A flaky test gives no real coverage anyway: nobody trusts its red."

**Numbers:** retries 1 · 2-week deadline.

---

## Slide 17 · See the failure: "A failure shows up in ~3 minutes and is one click from its trace"

**Understand**
Two parts: **speed** and **readability**.
Speed:
- cheap checks start first and in parallel (`needs: [setup]`), so lint and type errors show at ~2–3 min;
- fail fast on MRs: `workflow:rules` with `auto_cancel: on_job_failure: all` cancels the rest of the MR pipeline at the first red job, and `on_new_commit: interruptible` cancels old pipelines when you push again. Main is never cancelled, to show the whole picture. Every MR job is marked `interruptible: true`. The job that failed still uploads its own JUnit report and trace (it failed, it wasn't cancelled), so the MR still shows what broke; what gets cancelled is work that no longer matters.
Time to red: lint/format seconds locally (pre-commit hook) and ~2 min in CI; type error ~2–3; unit test ~3–4; contract ~3; user journey ~6–9.
Readability:
- **JUnit reports** (`artifacts: reports: junit`) feed GitLab's test summary widget on the MR: which tests failed, with the error;
- ESLint output converted (with a Code Quality formatter) to GitLab's **Code Quality** report, shown in the MR (inline on the diff on higher GitLab tiers);
- `expose_as` puts the Playwright HTML report one click from the MR;
- a **summary comment** from the report job: what failed, which shard, owner, and a link to each trace.
The image on the slide shows the kind of MR test widget engineers see (an illustration, not your real GitLab).

**Say** (~60–75 s)
> "How fast do engineers see what broke? Cheap checks start first and in parallel, so a lint or type error turns the pipeline red in about two to three minutes. On an MR, the first failed job cancels the rest, so nobody waits for E2E on a pipeline that's already red; on main we let everything finish. And the failure is readable: GitLab's test widget, ESLint findings shown on the diff, and one bot comment listing what failed, with a link to each Playwright trace. Any pushback before I move on?"

**Numbers:** first red ~2–3 min · E2E failures ~6–9.

---

## Slide 18 · Local vs CI: "Laptops run the same scripts with the same versions; CI stays the authority"

**Understand**
The brief explicitly probes "what moves to local machines". The principle: laptops get fast feedback, CI keeps the authority.
- **Same toolchain everywhere:** Node pinned in `.nvmrc`, pnpm pinned in the root `package.json` `packageManager` field (Corepack), the same `@playwright/test` version, and the same package scripts locally and in CI. So "works on my machine" means the same thing.
- **Light hooks (plain git hooks, no new tool):** `pnpm install` runs a `prepare` script that sets `git config core.hooksPath .githooks`. Pre-commit formats (Prettier) and lints (ESLint `--fix --cache`) only the staged files and must stay under ~5 seconds. Pre-push runs `pnpm --filter "...[origin/main]" run test` (affected unit tests). Anyone can skip hooks with `--no-verify`, which is why CI still runs everything.
- **Fast local commands:** `pnpm check:affected` (lint, types, unit tests for what changed vs main); `pnpm e2e --grep @checkout` for one area with the CI config. Local affected checks also include uncommitted files; CI works on a committed SHA. Same dependency logic.
- **Reproduce a CI failure:** the MR summary comment prints the commit, the exact command and the shard (`--shard=3/5`); the trace downloads and opens with `pnpm exec playwright show-trace trace.zip`. Type errors show in the editor (much faster with TypeScript 7).
- **Never moves out of CI:** merge-train checks, release builds, security scans, anything that needs secrets.
Trade-off: local checks cost every engineer time on every commit, while CI cost is shared. Keep only fast, high-failure-rate checks local (formatting, lint fixes).

**Say** (~60 s)
> "You asked what moves to the engineer's machine. My rule: laptops get fast feedback, CI keeps the authority. Same Node, pnpm and Playwright versions everywhere, and the same package scripts. A pre-commit hook formats and lints only the staged files, in a few seconds; pre-push runs the affected unit tests. Anyone can skip hooks, so CI still runs everything. When CI fails, the MR comment prints the exact command and shard to reproduce it, and the trace opens locally. What never leaves CI: merge-train checks, release builds, security scans and anything with secrets."

**If they push back**
- *"Won't pre-push tests annoy people?"* → "If it takes more than a minute or two, yes. That's why it runs only affected tests, and it's skippable; the mandatory part is the few-second pre-commit."
- *"How do you stop drift between laptops and CI?"* → "Versions are pinned in the repo, Corepack enforces the pnpm version, and the CI image is built from the same versions; Renovate bumps them together."

---

## Slide 19 · Branches: "Each branch answers a different question, so each pipeline behaves differently"

**Understand**
One `.gitlab-ci.yml`; `workflow:rules` at the top sets a `KIND` variable (mr / main / release / nightly) and jobs adapt.
| | MR | Main, after merge | Release branch / tag |
| --- | --- | --- | --- |
| Question | Is this change correct? | Is main healthy and deployable? | Is this exact build tested and traceable? |
| Scope | Affected vs merge-base | Affected vs last green | Everything, tool caches off |
| Cancel | New push, first failure | Never | Never |
| E2E | Mocked, affected + smoke, Chromium | Real backend vs staging | Full suite, all browsers |
| Deploy | Preview, non-blocking | Auto to staging | Same build promoted; prod after manual approval |
Plus nightly: everything, empty caches, all browsers, to catch drift and escapes.
**Merge trains** (GitLab Premium/Ultimate): each MR is tested on top of main plus the MRs ahead of it in the queue, then merged; this keeps main green. Without Premium: revert first, fix later.
**Build once, promote:** the release pipeline builds one immutable bundle from a protected commit, tests it, and promotes that same bundle to production. Two details make it work: settings that differ per environment (API URL, keys) come from a small runtime config file loaded at startup, not from `VITE_*` variables baked in at build time; and release bundles are kept in a versioned bucket or registry, not only as CI artifacts that expire. Staging deploys are serialized with a GitLab `resource_group` so an older deploy never overwrites a newer one. **Rollback** = re-deploy the previous artifact (GitLab environments keep history). Feature flags can turn off a feature without a deploy.

**Say** (~75 s)
> "One pipeline file, with a different behaviour per branch, because each branch asks a different question. An MR asks 'is my change correct?', so it's fast, scoped and cancellable. Main asks 'is the shared code still healthy?', so it always finishes, uses the real backend and deploys to staging. A release asks 'is this exact build safe and traceable?', so it runs everything, trusts no tool cache, and promotes the same build that was tested. Per-environment settings load at runtime, so the bundle doesn't change between staging and production. Rollback is re-deploying the previous bundle. If you have GitLab Premium, merge trains keep main green; if not, the MR must pass on an up-to-date branch, and revert-first is the recovery."

**If they push back**
- *"What if main goes red?"* → "Revert first, then fix; the owner is paged. Merge trains prevent most of it, but they only catch what the tests cover."
- *"No Premium, no merge trains?"* → "Require the MR pipeline to pass on an up-to-date branch before merge; revert-first is the recovery, not the gate."
- *"Is rollback always just redeploying?"* → "For the frontend bundle, mostly yes, if the backend API is still compatible. That's why API changes are backward compatible and risky features sit behind flags; we rehearse rollback."

---

## Slide 20 · Renovate: "Renovate goes from dozens of peak-hour runs to a handful on Monday morning"

**Understand**
**Renovate** is a bot that opens MRs to update dependencies. Defaults: one MR per library, any time of day, rebased whenever main moves. Each changes the lockfile → full 50-package run → competes with developers for runners at peak (queue time is in the p50), and real security updates get lost in the noise.
The fix (`renovate.json`):
- **group** related updates (`config:recommended` already groups known monorepos; extra `groupName` rules for all ESLint packages, all `@types/*`, the core toolchain): 1 MR instead of ~10;
- **schedule** `["* 0-5 * * 1"]` (cron for "Monday before 6 am"; the older text form `before 6am on monday` also works) with `timezone` set in `renovate.json` (toolchain monthly), and `updateNotScheduled: false` so existing Renovate branches are also only rebased in that window;
- **rate-limit** `prConcurrentLimit: 5`, `prHourlyLimit: 2`;
- **automerge** only approved low-risk groups (for example `@types/*`, lint plugins) when the full pipeline is green, never the compiler, bundler, test framework or CI image;
- **`minimumReleaseAge: "3 days"`**: don't take a release in its first days (most broken releases are pulled quickly);
- **a separate, capacity-capped runner pool** for Renovate pipelines (selected by CI rules and runner tags), so they never take slots developers need;
- **majors to the owning team** (labels + CODEOWNERS).
Security updates bypass the schedule (configured and tested for self-hosted GitLab). Note: `prConcurrentLimit` limits how many MRs Renovate opens, not how many CI runs they cause; the runner pool caps that.

**Say** (~60 s)
> "Renovate by default opens one MR per library, at any time of day. Each one changes the lockfile, so on our main path it runs all 50 packages, at peak hours, against real people in the queue, and queue time is in our p50. So we group related updates into one MR, schedule them for early Monday, cap how many are open, auto-merge a few low-risk groups when green, wait three days before taking a brand-new release, and give Renovate its own capacity-capped runner pool. Compiler, bundler and test-framework updates always get a human review, majors go to the owning team, and security fixes skip the schedule."

---

## Slide 21 · Improvements and Nx: "Improvements add margin; Nx has to earn its place in a benchmark"

**Understand**
The core plan lands at ~8.5–9.5 (thin margin). **Improvements** (violet) that make the pipeline faster: upgrading two tools we already have: TypeScript 7 (the native Go compiler, released July 2026, about 10x faster type checks) and Vite 8 (Rolldown bundler, released March 2026, much faster builds); plus tuned caches and faster runners. Together ~8–9. Merge trains and git hooks are improvements too, but for reliability and earlier feedback, not for pipeline speed (merge trains can even add CI work).
**Nx** adds a **task cache**: it hashes each task's inputs (source files, config, dependency versions) and, if the hash was seen before, restores the output instead of running. A remote cache shares that across machines and pipelines.
It barely helps the **first** pipeline of an MR: the changed packages have new inputs, so their tasks can't be reused, and unchanged packages are already skipped by affected detection. It helps **repeats**: second push with a test-only change ~3–5, rerun ~2–3, post-merge main ~2–4, Renovate MR ~4–6 (only users of the bumped library).
**Benchmark:** 2-day spike (Nx at the root, `nx.json` inputs, a test cache bucket), then 1–2 weeks in **shadow mode** (an Nx pipeline runs next to the main path on the same MRs, non-blocking), replaying ~50 recent MRs including ~10 Renovate ones. **Adopt if** p50 drops ≥ 1.5 min, **or** runner-minutes for reruns + post-merge + Renovate drop ≥ 30%, **and** no confirmed wrong cache hit (a cached green where a clean run fails), without a worse p95 or an unowned maintenance burden. The replay is a proof of concept; the decision uses live MRs over the shadow weeks. Nx also needs a remote-cache backend with access control (MRs read, main writes).
Honest cost note: after core, runner-minutes per pipeline stay about the same as today (~40) (5 E2E shards cost machine time), but total cost falls through fewer reruns, grouped Renovate and fewer full runs. Nx is what cuts cost per pipeline.

**Say** (~75 s)
> "The core plan lands at about 8 and a half to 9 and a half, so the margin is thin. Improvements add a bit, mainly the new TypeScript and Vite versions. Nx is different. It barely speeds up the first pipeline of an MR, because the changed code has nothing to reuse. It shines on repeats: a second push, a rerun, the post-merge pipeline and Renovate. So I wouldn't adopt it on opinion. Two days to set it up, one to two weeks running beside the main path, and we adopt it only if it clears a bar we agree up front: p50 down by a minute and a half, or repeat runner-minutes down by 30%, with no wrong cache hits."

**Numbers:** typical ~8–9 with Nx too · rerun ~2–3 · post-merge ~2–4 · Renovate ~4–6 · adopt if −1.5 min or −30%.

---

## Slide 22 · Rollout: "Four measured phases, with shadow mode before skipping goes live"

**Understand**
| Phase | Weeks | What | p50 |
| --- | --- | --- | --- |
| 0 Measure | 1 | Dashboard from the GitLab API; flaky and queue baseline | ~40 |
| 1 Plumbing | 2 | `needs:` DAG, auto-cancel, CI image, pnpm store cache, warm runners, JUnit widgets | ~20–25 |
| 2 Do less | 3–5 | `affected.sh` in shadow mode first (2 weeks), then source packages, project references, tool caches, unit shards, one change at a time | ~12–15 |
| 3 Slow end | 6–8 | In order: E2E on the built app in its own job, preview non-blocking, shards, affected areas + smoke, quarantine; mocks on the MR gate only after the real-backend run on main (or the train) is in place | ~8.5–9.5 |
| 4 Protect | 9+ | Merge trains, Renovate policy, git hooks, TS 7 / Vite 8, nightly full run, SLOs | holds ≤ 10 |
| Then | after data | Decide on Nx after the benchmark | ~6.5–8.5 blended |
"Four phases" = the four change phases after measuring (week 1).
**Shadow mode** is the best answer to "how do you know skipping is safe?" Shadow pipelines use extra runner capacity (or a sample of MRs) so they don't slow developers down.
**Undo:** each change sits behind a CI variable (for example `USE_AFFECTED`, `USE_TOOL_CACHE`, `E2E_BACKEND`), and the old full pipeline stays available until the new one has proven itself.
**12 teams:** publish the baseline and dashboard; conventions through generator scripts, not documents; pilot with willing teams; a `ci::full` label as escape hatch; platform owns the pipeline, teams own their tests.
**Done means:** p50 ≤ 10 and p90 ≤ 15 including queue; first red ≤ 3; escapes not above baseline; flaky and rerun rates falling.

**Say** (~60–75 s)
> "The rollout is measured at every step. Week one is only measuring. Then the plumbing, which is low risk and easy to undo: the job graph, cancelling, the CI image and caches. Then doing less, and here's the safety net: for two weeks the affected pipeline runs next to the old full pipeline without blocking anyone. Any reproducible failure the full run finds and the affected run misses is a missed rule, and we fix it before switching the gate. Then the slow end, where mocks replace the real backend on MRs only once the real-backend run on main or the train is in place. Then protecting the result. Each change sits behind a CI variable, so it can be switched off. Nx is decided only after that, with data. For twelve teams: conventions come through generators, a pilot team goes first, and there's always a label to force a full run."

---

## Slide 23 · Risks: "The risks I'm accepting, and a call I once got wrong"

**Understand**
Seniors trust a design more when you name its risks yourself.
| Risk | Guardrail |
| --- | --- |
| Skipping misses a dependency | 2 weeks shadow mode; root or lockfile change = full run; nightly full run |
| Mocks drift from the real API | Contract checks on every MR; real-backend E2E on train and main |
| A stale or poisoned cache | Keys from the lockfile; only main writes; release runs with tool caches off |
**The wrong-call story** (they explicitly evaluate "a call that turned out wrong"). Two candidates from your knowledge file:
- a rushed Friday release that broke production, fixed over the weekend → led to release gating and rollback-first (ties to slide 19);
- early career: pushed a technology without clear business value → now you justify tools with data (ties to Nx as a measured upgrade).
Format, under 2 minutes: situation (1 sentence) → decision + trade-off → what happened (measurable) → what you changed. **Fill in your real details before the interview** and replace the bracketed line on the slide.

**Say** (~2–3 min including the story)
> "Three risks I'm knowingly taking, each with a guardrail. Skipping could miss a dependency: shadow mode, full runs on root or lockfile changes, and a nightly full run. Mocks could drift from the real API: contract checks and real-backend runs on the train and main. A cache could go stale: lockfile keys, main-only writes, no tool caches on releases.
> And a call I got wrong: [situation in one sentence]. I decided [decision], because [reason]; the trade-off I underestimated was [x]. The result was [what broke, how long]. Since then I [rule you introduced], which is exactly why this plan has rollback-first and measured upgrades."

---

## Slide 24 · Recap: "~42 → ~9 minutes, faster reruns, and a pipeline people trust"

**Understand**
Repeat the TL;DR in one breath, then a concrete first step. "My first two weeks: measure, then ship the low-risk, reversible plumbing" shows you'd act on day one without betting on assumptions. Say "my model" for the 9 minutes: it is an estimate until measured.

**Say** (~30–45 s)
> "To sum up: my model takes a typical MR from about 42 to about 9 minutes with the stack you have, reruns get faster, and people can trust red again. Three levers and a trust program; Nx only if the benchmark says so. If I joined, my first two weeks would be: measure, then ship the low-risk, reversible plumbing."

---

## Slide 25 · Questions: "Thank you. My questions for you"

**Understand**
"Questions for you" means you ask the interviewers questions. The brief reserves the last 15 minutes for this. Their probing happens in the ~75 minutes before. Good questions do two jobs:
- they show you already think like the owner of this pipeline;
- they tell you whether you want the job.

The slide names five topics. Here is what each one means and why it matters:

| Topic on the slide | What to ask | Why it matters |
|---|---|---|
| Pipeline data today | "Do you have job-level timings for the 40-minute pipeline, and how much of it is queue time? Or would measuring be my first step?" | Every number in the talk is an estimate. This shows you know week one is measuring. |
| Runners and GitLab tier | "How many self-hosted runners do you have, autoscaled VMs or Kubernetes, and who owns them? Are you on GitLab Premium?" | Runner capacity limits how far E2E can be sharded. Merge trains need Premium. |
| Flakiness | "How flaky are the Playwright tests today, and who fixes them? Is the cause mostly tests, environments or infrastructure?" | This shows whether the "owner plus 2-week deadline" process fits. |
| Teams and conventions | "How much do the 12 teams share conventions, like the same scripts, folder layout, test tags or CODEOWNERS?" | Shared conventions make the affected-packages filter easy. If every team differs, much of the work is about people. |
| Success after six months | "What would make you say this role was a success after six months?" | It shows what they really value: speed, reliability or developer happiness. |

How to use them:
- Pick 2–3 that fit the time left. Lead with "pipeline data" or "success after six months".
- Listen to each answer and connect it to your plan in one line, for example: "That fits the week-one measurement phase" or "Then I'd start the shadow mode with your two most active teams."
- Don't ask what the talk already answered, and don't ask about salary here.

Backup questions:
- "What's one CI decision you'd make differently if you started again?"
- "Who owns broken main today, the author's team or the platform?"

**Say** (~10 s)
> "Thank you. That's my plan. I'd love to use the rest of the time for a few questions about how things look today."

---

## Appendix: quick answers to the hardest probes

| Probe | Short answer |
| --- | --- |
| "Which stage is longest, now and after?" | Playwright E2E: ~9 min today; ~3–4 per shard after. It's closest to real user behaviour, so it's right that it's the longest. |
| "What runs vs skips per MR?" | Affected packages (changed + dependents) for lint, types, unit tests, build; affected E2E areas + `@smoke`. Root config or lockfile change → everything. |
| "What moves to local machines?" | Formatting and lint on pre-commit, affected unit tests on pre-push, types in the editor. CI still runs them; local is for speed of feedback. |
| "Why not Turborepo?" | Same category as Nx (task cache + affected). Same rule: benchmark before adopting. |
| "How many runners?" | At peak ~40 concurrent job slots (estimate). Queue target < 30 s at p50; autoscaling; Renovate on its own low-priority pool. |
| "Micro-frontends / Module Federation?" | Each remote builds and deploys independently; contract tests on the shared interfaces; the host's E2E runs against pinned remote versions. Backup slide. |

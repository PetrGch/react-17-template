# UI Monorepo CI: Study Narration

The full text of the study video (*UI Monorepo CI - Study Narrated Deck.mp4*), slide by slide. It explains the technology and the reasoning behind each slide.

## Slide 1 · Cover: "Cutting merge-request pipelines from 40 to under 10 minutes"

This is the study version of the deck. It explains the technology behind each slide, step by step, so you understand the whole design, not just the words you will say.

First, the problem. The company has one big repository, a monorepo, with about fifty front-end packages: shared libraries such as design tokens, buttons and charts, plus about five applications that use them. Twelve teams work in it, and there are hundreds of merge requests a week. Every merge request runs a GitLab CI pipeline, and today that pipeline takes about forty minutes, fails randomly now and then, and is hard to read when it fails. The goal is ten minutes for the median merge request, and the time spent waiting for a free machine counts.

Now the tools, because every later slide builds on them. P-N-P-M is the package manager. Its workspaces feature lets fifty packages live in one repository and depend on each other. It also knows the dependency graph between them, which becomes very important later. TypeScript adds types to JavaScript; its compiler checks types. Vite, pronounced veet, is the build tool: it bundles an application into static files in a folder called dist. Vitest is the unit test runner built on Vite. Playwright runs real browsers and clicks through the application, which is called end-to-end testing. GitLab CI runs the pipeline, and runners are the machines that execute its jobs. Here they are self-hosted, so the company owns and pays for them.

The key principle of the whole design is in the subtitle: use the stack you already have. The core plan reaches the target without a new tool. New tools, like Nx, are optional upgrades that must win a measured benchmark first.

## Slide 2 · TL;DR: "A typical MR drops from ~42 to ~9 minutes with the stack you already have"

This slide is the whole talk in four ideas. Senior interviewers like the answer first, then the proof.

Idea one, do less. A typical merge request changes one to three packages. Together with the packages that depend on them, that is a handful, not all fifty. P-N-P-M can compute that handful from its dependency graph, so the pipeline checks only those.

Idea two, never do the same work twice. Each tool keeps its own cache. P-N-P-M keeps downloaded packages in a store. TypeScript remembers which files it already checked. ES Lint remembers results per file. The browsers live inside the CI image instead of being downloaded every time. GitLab does not compute anything here; it just carries these caches between pipelines.

Idea three, fix the slow end. The end of today's pipeline is a chain: build, then deploy a preview environment, then run Playwright against it. The new design tests the built application inside the test job itself, without waiting for a deploy, and splits the browser tests across five machines.

Idea four, make it trustworthy. Flaky tests get an owner and a deadline, and failures show up within about three minutes. That matters because every rerun is another full wait.

About the numbers. Today is about forty-two, not forty, because about two minutes of queue and clone are added on top of the forty, and queue time counts in the target. After the core plan, the estimate is eight and a half to nine and a half minutes. All of these are working estimates. In reality, week one is measuring.

## Slide 3 · Agenda: "We'll go from the problem to a rollout plan in seven steps"

The agenda shows the logical route through the design. It always goes from problem to solution to proof.

First, the problem and the target: what done means, what the pipeline looks like today, and why simply running jobs in parallel is not enough. Then the three levers, in order: doing less, never doing work twice, and fixing the slow end. Then trust: flaky tests, fast and readable failures, and what runs on the engineer's laptop versus in CI. Then how the pipeline behaves on different branches, and how to tame Renovate, the dependency update bot. Then what lies beyond the core plan: optional improvements, the Nx benchmark, and the rollout plan. Finally, risks, one honest story about a wrong decision, and a recap.

In the interview, the first seventy-five minutes are the talk plus their probing questions. The last fifteen minutes belong to you, for your questions to them. When you study, follow the same order. Each step only makes sense once you understand the step before it.

## Slide 4 · Target: "I'm optimizing the median MR, queue time included, without letting more bugs through"

Before any solution, you define what success means. Senior engineers look for exactly this.

The main target is the p-fifty, the median, of a typical merge request. Median means half of all merge requests finish faster than that number. A typical merge request touches one to three packages and one application. The goal is a median of ten minutes or less. There is also a secondary target: the p-ninety, the time that ninety percent of merge requests beat, should be fifteen minutes or less. Why a separate target? Some changes touch shared foundations, such as the lockfile, the root configuration or the design tokens. Those must run everything, so they are slower by nature. They land in the slow tail, and you track them separately instead of hiding them.

Queue time counts. If a job waits two minutes for a free runner, the engineer waits two minutes too. So runner capacity is part of the design, not somebody else's problem.

Speed must not come from letting bugs through. So there are quality guardrails. Escaped bugs, meaning bugs found after merge that the merge request pipeline should have caught, must not rise. The flaky rate and the rerun rate must fall.

There is also a feedback target: a cheap error, like a lint or type error, should turn the pipeline red within about three minutes. A failing browser test can only show up once the browser tests run, which is around six to nine minutes.

How do you measure all this? The GitLab API gives each pipeline's creation and finish time, and each job's queued time. Week one builds a small dashboard from that data. The split of today's forty minutes is an assumption until it is measured.

## Slide 5 · Today: "Today eight stages run in a line, so a one-file change waits ~42 minutes"

This chart shows today's pipeline as a timeline. Each bar is a stage, and each stage starts only when the previous one has finished. That is how GitLab stages work by default: all jobs in one stage must finish before the next stage begins. And every stage runs over all fifty packages.

Here is the assumed split. Queue and clone, two minutes: the job waits for a machine, then downloads the repository. Install, four minutes, because the package cache is cold and every package is downloaded again. Lint and format, three minutes, and type check, five minutes, both over the whole repository with no cache. Vitest unit tests, seven minutes, all in one job. Vite build, six minutes, building every package. Contract checks, two minutes. Deploy preview, four minutes, which publishes the built app to a temporary environment. And Playwright end-to-end tests, nine minutes, running the whole suite over the network against that deployed preview.

The sum is about forty-two minutes. The important consequence: a one-line change in one button waits exactly as long as a change to everything, because nothing in this pipeline knows what changed.

The longest stage is Playwright, at nine minutes. The brief asks which stage is longest today and in the ten-minute version. The answer is Playwright both times. It drops to three or four minutes per shard, but it stays the longest piece.

## Slide 6 · Parallel: "Parallel jobs alone stop at ~25 minutes, because build, deploy and E2E form a chain"

This is the most important idea in the whole design: the critical path.

GitLab has a keyword called needs. With needs, a job does not wait for a whole stage. It starts as soon as the specific jobs it depends on have finished. The jobs then form a graph of dependencies, called a directed acyclic graph, or DAG, instead of a straight line.

So what happens if you simply make everything parallel? Lint, type check and unit tests only need the install. They start at minute six and are all done by about minute fourteen. They now run beside the main chain, so they no longer decide the total time.

But some jobs really depend on each other. You cannot deploy before you build, and you cannot test a preview that does not exist yet. So install, then build, then deploy, then the browser tests, form a chain. Four plus six plus four plus nine is twenty-three minutes, plus two for queue and clone: about twenty-five.

That chain is the critical path: the longest sequence of jobs that must wait for each other. Its length is the minimum time of the pipeline, even with unlimited runners. Going from forty-two to twenty-five is about a forty percent cut. Reaching ten needs about seventy-five percent. All the missing fifteen minutes sit inside the chain. Making the side jobs faster changes nothing. Only shortening the chain helps.

One technical detail. In GitLab, every job starts in a fresh container. Needs only orders the jobs and passes their artifacts. It does not share installed files. So every job runs its own install from the warm package store, which takes well under a minute.

## Slide 7 · Levers: "Three levers shorten the chain; making it trustworthy keeps it short"

This slide maps the plan onto the chain. There are three levers, and each one removes minutes from a specific link.

Lever one, do less. Building only the affected applications, and compiling libraries from source, takes the build from six minutes to about two and a half. Running only the affected test areas plus a small smoke set takes the browser tests from nine minutes to about five.

Lever two, never do work twice. A warm package store and browsers built into the CI image take install from four minutes to about one. Warm runners and a shallow fetch take queue and clone from two minutes to about half a minute.

Lever three, fix the slow end. The preview deploy moves off the chain completely, so its four minutes disappear from the wait. Splitting the browser tests across five machines, with the app served inside the job, takes them from about five minutes to about four.

The fourth card, trust, does not shorten the chain. It keeps it short over time. If people do not trust a red pipeline, they rerun it, and every rerun is another full wait.

These levers match the four sources of CI waste that the Nx monorepo guide lists: running what a change cannot affect, recomputing what was already computed, running in series what could run in parallel, and rerunning because of flakiness.

The colour code in the deck: amber is today, teal is the core plan built from the given stack, and violet is an optional improvement.

## Slide 8 · Affected: "Run only what a change can affect: 2 packages instead of 50"

Lever one: run only what a change can affect.

What does affected mean? It is the changed packages plus every package that depends on them, directly or indirectly. Example: you change package A, the design tokens. Package B, the button, imports A, so B must be linted, type checked and tested again. Package C, the charts, does not use A, so it is skipped.

How does P-N-P-M know who depends on whom? Every package dot json file lists its workspace dependencies, for example the button declares a dependency on the tokens package with the workspace protocol. P-N-P-M builds the dependency graph from these declarations.

The command is P-N-P-M with the filter flag. The filter value is three dots, followed by the base commit in square brackets. The square brackets mean: packages with files changed since that commit. The three dots in front mean: plus everything that depends on them. So the filter says, what changed, plus all its dependents.

The base commit matters. It must be the merge base, the point where the branch left main, not the latest tip of main. GitLab provides it as a variable, the merge request diff base commit. GitLab clones shallowly by default, so the base commit may be missing. The setup job therefore fetches full history or fetches the base first. And if the base still cannot be found, it runs everything.

Where does this run? A small script runs once in a setup job. It writes the result into a dot-env artifact, a file of variable assignments. GitLab turns that file into variables for every later job that needs the setup job. One limitation: GitLab decides which jobs exist before any job runs, so a variable cannot add or remove jobs. Instead, each job reads the list and exits early with nothing to do when its part is empty.

Safety defaults. Any change to the lockfile runs everything, because one version bump can shift shared transitive versions. Any change outside a known package folder runs everything, unless it is on a short harmless list, like documentation. An empty or unexpected result runs everything, never a green pipeline that checked nothing. And a nightly full run catches whatever a rule missed.

Finally, the graph must be honest. P-N-P-M only sees declared dependencies. Its strict node modules layout already makes an undeclared import fail, and a lint rule catches the rest.

## Slide 9 · pnpm graph: "pnpm already knows the graph, so we don't need a new tool for this"

There are three ways to decide what runs, and this slide compares them.

Option one: GitLab's rules with changes. You list file paths per job, and the job runs when those paths change. It is built in, but it does not understand dependencies. It does not know that B uses A, unless someone writes that by hand in every job. With fifty packages, those hand-written rules drift and break over time.

Option two: the P-N-P-M filter. It knows the real dependency graph from the workspace declarations, it needs only one small script of about thirty lines, and it is not a new tool. It does not reuse past results by itself; each tool keeps its own cache for that. A lockfile change runs everything, which is safe but slower.

Option three: Nx affected. Nx knows dependencies and also reads imports. Its big extra feature is a task cache: it hashes the inputs of each task, and if it has seen exactly those inputs before, it restores the result instead of running. With a setting for dependency updates, it can even narrow a lockfile change to only the packages that use the bumped library. The cost: it is a new tool, with configuration of task inputs, that twelve teams must learn and own.

The decision: the P-N-P-M filter now, because it reaches the target with the existing stack. Nx only if it wins a benchmark, which is slide twenty-one.

## Slide 10 · Caching: "Each tool reuses its own work; GitLab only carries the cache"

Lever two: never do the same work twice. Caching means keeping the result of work between pipelines, so the next pipeline does not repeat it. The key point is that each tool has its own cache, in its own bucket.

One, the P-N-P-M store. P-N-P-M keeps every downloaded package once, in a content-addressed store, and links files from there into node modules. In CI, GitLab's cache keeps that store, keyed on a hash of the lockfile. When the lockfile is unchanged, the same cache is reused. Fallback keys let a new branch read main's cache. Install drops from four minutes to under one. Node modules itself is never cached. P-N-P-M recreates it quickly from the store, and a cached node modules folder easily goes stale.

Two, TypeScript incremental builds. With incremental mode and project references, the compiler writes build info files containing hashes of each file. The next run re-checks only what changed.

Three, the ES Lint cache. With the cache flag and the content strategy, ES Lint remembers results per file content and skips unchanged files. One caveat: rules that use type information can depend on other files, which the cache does not track. So the cache key includes the lint config and plugin versions, and the nightly run lints with no cache.

Four, the CI image. A Docker image built from the official Playwright image, with P-N-P-M added, already contains the browsers and their system libraries. Its version is pinned to the same Playwright version as the lockfile. A mismatch would mean Playwright cannot find its browsers.

Five, GitLab carries everything. Caches move between pipelines. Artifacts move between jobs of the same pipeline. The difference matters: a cache is only a speed-up and may be missing; an artifact, such as the built dist folder, is an output that later jobs need.

Cache honesty, to avoid cache poisoning, where a wrong result is saved and reused: only main pipelines write caches, merge requests only read them; keys come from the lockfile and tool versions; release builds run with tool caches off; and caches expire. One GitLab detail: by default, protected branches like main keep separate caches from merge request branches. For the package store, that separation is turned off. That is safe enough, because P-N-P-M verifies every package against the integrity hash in the lockfile.

## Slide 11 · Source libraries: "Libraries compile from source, so ~45 builds disappear"

This slide removes about forty-five builds from the pipeline.

Today, every library builds its own dist folder before an application can use it. With fifty packages, that is about forty-five library builds plus five application builds.

The change: each internal library points its entry in package dot json, the exports field, directly at its TypeScript source file instead of a built file. Vite understands TypeScript natively, so when it builds an application, it follows the workspace link to the library's source and compiles it as part of the application bundle. Only the applications build. The library builds disappear, and the build step drops from about six minutes to about two for a typical merge request.

How does type checking still work? TypeScript, with module resolution set to bundler, reads the same exports field and type checks the library source directly. Project references, with composite mode and the build flag, keep the type check incremental. Type errors are not hidden; they are checked in their own job.

Fifty packages need the same few lines each, so a generator script creates them. Nobody edits fifty files by hand.

The trade-off: a package that is published to an external registry, or used by tools outside Vite, such as Node scripts or server-side rendering, still needs a real build. And the forty-five and five split is an assumption that week one confirms.

## Slide 12 · E2E in its own job: "E2E tests the build in its own job; the preview deploys beside it"

Lever three starts here: take the deploy off the critical path.

Today, the browser tests wait for a preview deploy, about four minutes, and then test the deployed app over the network.

In the new design, the build job saves the dist folder as a GitLab artifact. The end-to-end job downloads that artifact and starts Vite preview inside the same job. Vite preview is a small static server for a built Vite application. Playwright has a setting called web server: you give it the command that starts the server and the local address. Playwright starts the server, waits until the address answers, runs the tests, and stops the server at the end. So the tests run against the exact built bundle, locally inside the job, with no network and no shared environment.

The preview deploy does not disappear. Reviewers and designers still get a preview on every merge request. But it runs beside the chain, and it is non-blocking, with allow failure set to true. Each merge request gets its own environment that stops automatically after some time, with a cleanup job.

One subtle detail. Allow failure means a failed preview does not turn the pipeline red, but GitLab still waits for that job to finish before the pipeline ends. The preview stays off the critical path because it starts at the same time as the browser tests and takes three to four minutes, which is less than the tests plus the report.

The effect: about four minutes off the chain, and fewer failures caused by the network, DNS or other people's deploys.

What you give up: Vite preview tests the bundle, not the hosting setup, such as routing, security headers or authentication redirects. Those are tested against the real deployed environment on the merge train and on main.

## Slide 13 · Mock vs real: "Mocked on MRs, real backend on main: integration is moved, not dropped"

With the app served inside the job, one question remains: which backend do the browser tests talk to?

Option A is the real backend on every merge request. It is the most realistic, but a shared environment is slow and flaky: other people's data, other deploys, outages. It is very hard to stay under ten minutes that way.

Option B is a mocked backend on the merge request gate. Playwright can intercept network calls. Page dot route answers an API call with fixed data. Page dot route from HAR replays traffic that was recorded earlier into a HAR file. This is fast and deterministic. The risk is missing an integration bug.

So option B comes with guardrails, and integration is moved, not dropped. Contract checks run on every merge request: Vitest validates every mock fixture and HAR file against the backend's versioned Open API schema, so a mock cannot drift away from the agreed API. The real backend is checked against the same schema on main. The same browser tests run against the real backend on the merge train and on main. And releases run the full suite against a release candidate environment.

One variable switches the mode: E2E backend, set to mock on merge requests, and real on the train, main and releases. The test files stay the same. A shared Playwright fixture reads the variable. In mock mode, it installs the routes or the HAR before each test. In real mode, it signs in with dedicated test accounts and creates its own data through the API, so tests do not collide.

In the rollout, mocks replace the real backend on the merge request gate only after the real-backend run on main or the train is in place and stable.

## Slide 14 · Shards: "Affected tests plus five shards turn ~9 minutes of E2E into ~4"

Two things shrink the browser tests from about nine minutes to about four.

First, fewer tests. Every test carries tags for its product area, for example checkout, plus a smoke tag for a small critical set. An area map in the repository links packages to tags. A merge request runs only the affected areas plus smoke, selected with Playwright's grep option. An unmapped package, or a change to shared parts such as authentication, navigation or the app shell, runs the full suite. That takes the tests from about nine minutes to about five.

Second, sharding, which means splitting the suite across machines. GitLab's parallel keyword, set to five, starts five copies of the job. Each copy gets two variables: its index, from one to five, and the total, five. Playwright's shard flag takes them, written as index slash total, and runs only that slice. With fully parallel mode on, Playwright splits by individual test, not by file, so the shards come out balanced.

One report: each shard writes a blob report, a raw result file. A report job then runs Playwright's merge reports command, which produces one HTML report and one J Unit file for GitLab. Engineers still see one report.

Timing: each shard pays about one minute of fixed cost, for starting the container, downloading the artifact and starting the server. Plus its share of tests. The slowest shard is about four minutes.

The trade-off is cost, not wait. Five machines each pay that start-up minute, so runner minutes for browser tests go up while the wait goes down. Five is a starting point; three to six shards would be benchmarked.

The end-to-end job needs both setup and build: setup for the affected list, build for the dist folder.

## Slide 15 · New pipeline: "The new pipeline puts ~8.5 minutes on the critical path"

This slide puts everything together into the new pipeline.

It starts with one short setup job, about one and a half minutes: clone, install from the warm store, and run the affected script. Then three lanes run in parallel. Lane A, static checks: lint, format and type check, two to three minutes. Lane B, unit tests: Vitest in four shards, three to four minutes. Lane C, the critical one: build the affected applications, about two minutes, then the browser tests in five shards, about four minutes, with contract checks beside them, under a minute. The preview deploy hangs off the build, non-blocking. At the end, a report job merges the reports and posts the summary, about half a minute.

The critical path: half a minute of queue, one and a half for setup, two for the build, four for the slowest browser shard, and half a minute for the report. That is about eight and a half minutes, with a realistic median range of eight and a half to nine and a half.

The bars show how the levers add up: forty-two today, twenty-five with parallel jobs, about seventeen and a half after doing less, about twelve and a half with caching, about nine with the deploy off the chain, and about eight and a half with shards. No single lever reaches ten alone. And the margin is thin, half a minute to a minute and a half. That is why the improvements and the Nx benchmark exist.

Machine time stays about forty runner minutes per pipeline, roughly like today, because shards cost machine time. But the result arrives four to five times faster. If real numbers come in above ten, first cut start-up and install time, then balance the tests and add runner capacity, then benchmark a task cache. Never weaken checks to hit the number.

## Slide 16 · Flaky tests: "Flaky tests get an owner and a deadline instead of silent retries"

Now trust, starting with flaky tests. A flaky test passes or fails on the same code by chance. For example, it clicks the pay button before the page has finished loading. The cost is large: every rerun is another full wait, which ruins the median, and people learn to ignore red. On a merge train it is worse: one flaky failure restarts every merge request queued behind it.

The process has four steps.

One, detect. Playwright's retries setting is one in CI and zero locally. A test that fails and then passes on retry is reported as flaky, not hidden. The trace setting, retain on failure, keeps a full trace of every failed attempt. Today's two retries hide flakiness instead.

Two, quarantine. The owner tags the test with a quarantine tag. The blocking job excludes that tag with grep invert, and a separate non-blocking job keeps running quarantined tests.

Three, fix. The report job lists flaky tests and opens or updates one GitLab issue per test, through the API, assigned to the owning team from the code owners file. The bot never quarantines anything on its own. The owner reproduces the failure and adds the tag, so a real regression cannot be hidden. The deadline is two weeks: fix the test, replace it with reliable coverage, or retire it with approval. Typical fixes: web-first assertions that wait, such as expect to be visible; separate data per test; mocked network and clock; a fixed time zone.

Four, retry machines only. GitLab's job retry is set to one attempt, and only when the reason is a runner system failure or an API failure. Never for a script failure, which is a failing test. Timeouts are left out on purpose, because a timeout can be a hung test or a real bug.

The same policy covers flaky unit tests in Vitest. Measure the flaky rate, the quarantine size, and issues past their deadline, with a target of zero.

## Slide 17 · See the failure: "A failure shows up in ~3 minutes and is one click from its trace"

Trust also means seeing a failure quickly and understanding it immediately. So this slide has two parts: speed and readability.

Speed. The cheap checks need only the setup job, so they start first and in parallel. A lint or type error turns the pipeline red in about two to three minutes. On merge requests, GitLab's workflow rules use auto cancel on job failure: the first red job cancels the rest of the pipeline, so nobody waits for browser tests on a pipeline that is already red. Auto cancel on new commit stops old pipelines when you push again. For that, every merge request job is marked interruptible. Main is never cancelled, so you always see the full picture there. The failed job still uploads its own report and trace, because it failed rather than being cancelled.

Typical time to red: lint and format in seconds locally and about two minutes in CI; a type error in two to three minutes; a unit test in three to four; a contract check in about three; a broken user journey in six to nine.

Readability. Each test job publishes a J Unit report, which feeds GitLab's test summary widget on the merge request: which tests failed, with the error. ES Lint output is converted to GitLab's code quality format and shown in the merge request. The Playwright HTML report is exposed one click from the merge request. And the report job posts one summary comment: what failed, in which shard, who owns it, and a link to each trace. A Playwright trace is a recording of the test: every action, network call and DOM snapshot, step by step.

## Slide 18 · Local vs CI: "Laptops run the same scripts with the same versions; CI stays the authority"

The brief asks what moves to the engineer's machine. The rule is: laptops get fast feedback, CI keeps the authority.

Same toolchain everywhere. The Node version is pinned in an nvm r c file. The P-N-P-M version is pinned in the package manager field of the root package dot json, and Corepack enforces it. The Playwright version is the same, and the package scripts are the same locally and in CI. So works on my machine means the same thing as works in CI.

Light git hooks, with no new tool. The install runs a prepare script that points git's hooks path to a folder in the repository. The pre-commit hook formats with Prettier and lints with ES Lint, fixing and caching, only on the staged files. It must stay under about five seconds. The pre-push hook runs the affected unit tests against origin main. Anyone can skip hooks with no verify, which is exactly why CI still runs everything.

Fast local commands: a check affected script runs lint, types and unit tests for what changed. Running Playwright with grep and a tag runs one product area with the CI configuration. Local checks also include uncommitted files, while CI works on one committed version, but the dependency logic is the same.

Reproducing a CI failure: the summary comment prints the commit, the exact command and the shard. The trace file opens locally with Playwright's show trace command.

What never leaves CI: merge train checks, release builds, security scans, and anything that needs secrets.

The trade-off: local checks cost every engineer time on every commit, while CI cost is shared. So only fast checks with a high failure rate, like formatting and lint fixes, stay local.

## Slide 19 · Branches: "Each branch answers a different question, so each pipeline behaves differently"

One pipeline file behaves differently per branch, because each branch answers a different question. Workflow rules at the top of the file set a kind variable, such as merge request, main, release or nightly, and the jobs adapt.

A merge request asks: is this change correct? So it is fast, scoped to affected packages against the merge base, cancellable on a new push or the first failure. It uses mocked browser tests on Chromium, and a non-blocking preview.

Main, after merge, asks: is the shared code healthy and deployable? It checks affected packages against the last green commit, is never cancelled, runs the browser tests against the real backend on staging, and deploys automatically to staging.

A release asks: is this exact build tested and traceable? It runs everything, with tool caches off, the full suite on all browsers, and promotes the same build to production after manual approval.

A nightly run does everything with empty caches, to catch drift and escaped bugs.

Merge trains, a GitLab Premium feature: each merge request is tested on top of main plus the merge requests ahead of it in the queue, and only then merged. That keeps main green. Without Premium, the merge request must pass on an up-to-date branch, and revert first is the recovery.

Build once, promote. The release pipeline builds one immutable bundle from a protected commit, tests it, and promotes that same bundle to production. For that to work, settings that differ per environment, like the API address, come from a small runtime config file loaded at startup, not from Vite environment variables baked in at build time. Release bundles are kept in a versioned bucket or registry. Staging deploys use a GitLab resource group, so an older deploy never overwrites a newer one. Rollback means redeploying the previous bundle. Feature flags can switch off a feature without any deploy.

## Slide 20 · Renovate: "Renovate goes from dozens of peak-hour runs to a handful on Monday morning"

Renovate is a bot that opens merge requests to update dependencies. By default it opens one merge request per library, at any time of day, and rebases them whenever main moves. Each one changes the lockfile, so on our main path it runs all fifty packages. It does this at peak hours, competing with developers for runners. Queue time counts in the median, so Renovate directly hurts the target. And real security updates get lost in the noise.

The fix lives in the renovate dot json file.

Group related updates. The recommended preset already groups known monorepos. Extra group rules bundle all ES Lint packages, all type definition packages, and the core toolchain. One merge request instead of about ten.

Schedule. A cron schedule of Monday before six in the morning, with a time zone, and the toolchain monthly. Update not scheduled set to false means existing Renovate branches are also only rebased inside that window.

Rate limits: at most five open merge requests, at most two new ones per hour.

Automerge only approved low-risk groups, such as type definitions and lint plugins, and only when the full pipeline is green. Never the compiler, the bundler, the test framework or the CI image.

Minimum release age of three days: do not take a release in its first days, because most broken releases are pulled quickly.

A separate runner pool with a capacity cap, selected by CI rules and runner tags, so Renovate never takes slots developers need. Note that the open merge request limit does not limit CI runs; the runner pool does.

Major updates go to the owning team through labels and code owners. Security updates bypass the schedule.

## Slide 21 · Improvements and Nx: "Improvements add margin; Nx has to earn its place in a benchmark"

The core plan lands at about eight and a half to nine and a half minutes. The margin is thin, so this slide covers what adds more.

Improvements, in violet, are upgrades of tools we already have. TypeScript seven is the new native compiler written in Go, released in July 2026, with type checks around ten times faster. Vite eight uses the Rolldown bundler, released in March 2026, with much faster builds. Plus tuned caches and faster runners. Together they bring the median to about eight to nine. Merge trains and git hooks are improvements too, but for reliability and earlier feedback, not for pipeline speed.

Nx is different, because it adds a task cache. For each task, it hashes the inputs: source files, configuration and dependency versions. If it has seen that hash before, locally or in a shared remote cache, it restores the output instead of running the task.

Here is the important insight. Nx barely helps the first pipeline of a merge request. The changed packages have new inputs, so there is nothing to reuse, and the unchanged packages are already skipped by affected detection. Nx shines on repeats: a second push with a test-only change, about three to five minutes; a rerun, about two to three; the post-merge main pipeline, about two to four; a Renovate merge request, about four to six, because only users of the bumped library run.

So Nx must earn its place. The benchmark: a two-day spike to set it up, then one to two weeks in shadow mode, running beside the main path on the same merge requests without blocking, plus a replay of about fifty recent merge requests including about ten from Renovate. Adopt it if the median drops by at least one and a half minutes, or runner minutes for reruns, post-merge and Renovate drop by at least thirty percent. And only with no confirmed wrong cache hit, meaning a cached green where a clean run fails, and no worse p-ninety-five. A remote cache also needs access control: merge requests read, main writes.

## Slide 22 · Rollout: "Four measured phases, with shadow mode before skipping goes live"

The rollout is measured at every step, in four change phases after one week of measuring.

Phase zero, week one: measure. A dashboard from the GitLab API, plus a baseline for flakiness and queue time. The median is still about forty.

Phase one, week two: plumbing. The needs graph, auto cancel, the CI image, the package store cache, warm runners and the J Unit widgets. Low risk and easy to undo. The median drops to about twenty to twenty-five.

Phase two, weeks three to five: do less. The affected script first runs in shadow mode for two weeks. That means the affected pipeline runs next to the old full pipeline without blocking anyone. Any reproducible failure that the full run finds and the affected run misses is a missed rule, and it is fixed before the gate switches. Flaky and infrastructure failures are filtered out first. Then source packages, project references, tool caches and unit test shards, one change at a time. The median drops to about twelve to fifteen.

Phase three, weeks six to eight: the slow end. Browser tests on the built app in their own job, the preview non-blocking, shards, affected areas plus smoke, quarantine. Mocks on the merge request gate come last, only after the real-backend run on main or the train is in place. The median reaches about eight and a half to nine and a half.

Phase four, week nine and later: protect. Merge trains, the Renovate policy, git hooks, TypeScript seven and Vite eight, the nightly full run, and service level objectives. Then the Nx decision, based on benchmark data.

Every change sits behind a CI variable, so it can be switched off, and the old full pipeline stays available until the new one has proven itself.

For twelve teams: publish the baseline and the dashboard, deliver conventions through generator scripts instead of documents, start with a willing pilot team, and offer a label that forces a full run as an escape hatch. The platform team owns the pipeline; the product teams own their tests.

## Slide 23 · Risks: "The risks I'm accepting, and a call I once got wrong"

Senior interviewers trust a design more when you name its risks yourself, together with the guardrail for each.

Risk one: skipping misses a dependency, so a broken package is not tested. Guardrails: two weeks of shadow mode before skipping goes live, a full run on any root or lockfile change, and a nightly full run.

Risk two: mocks drift away from the real API. Guardrails: contract checks against the API schema on every merge request, and real-backend browser tests on the train and on main.

Risk three: a stale or poisoned cache. Guardrails: cache keys from the lockfile and tool versions, only main writes caches, and releases run with tool caches off.

The second half of this slide is a story about a call you once got wrong. The interviewers explicitly evaluate this. Structure it in four parts and keep it under two minutes. First, the situation, in one sentence. Second, your decision and the trade-off you accepted. Third, what actually happened, with something measurable, such as how long it was broken or who was affected. Fourth, the rule you introduced afterwards. Then connect it back to this design. For example: a rushed release that broke production leads to release gating and rollback first, which is exactly slide nineteen. Or: pushing a tool without clear value leads to justifying tools with data, which is exactly the Nx benchmark.

## Slide 24 · Recap: "~42 → ~9 minutes, faster reruns, and a pipeline people trust"

The recap is the whole design as one chain of reasoning. Learn it in this order.

Today's pipeline runs eight stages in a line over all fifty packages, so every change waits about forty-two minutes. Running jobs in parallel stops at about twenty-five, because build, deploy and browser tests form a chain, the critical path. So the plan shortens the chain with three levers. Do less: P-N-P-M's dependency graph picks only affected packages, libraries compile from source, and only affected test areas run. Never do work twice: each tool keeps its own cache, and GitLab only carries them. Fix the slow end: the browser tests run on the built app inside their own job, the deploy moves beside the chain, and the tests split across five shards. Together, about eight and a half to nine and a half minutes.

Trust keeps it there: flaky tests get an owner and a deadline, failures show in about three minutes and are readable, and laptops run the same tools while CI stays the authority. Branches behave differently because they answer different questions. Renovate is grouped, scheduled and isolated. Nx is optional and must win a benchmark. And everything rolls out in measured, reversible phases, starting with one week of measuring.

The practical first step, if you joined: in the first two weeks, measure, then ship the low-risk, reversible plumbing.

## Slide 25 · Questions: "Thank you. My questions for you"

The last slide starts your turn. Questions for you means you ask the interviewers questions. The brief reserves the last fifteen minutes for this. Good questions show you already think like the owner of this pipeline, and they help you decide whether you want the job.

The slide names five topics.

Pipeline data today. Ask whether they have job-level timings for the forty minutes, and how much of it is queue time. Every number in the talk is an estimate, so this shows you know week one is measuring.

Runners and GitLab tier. Ask how many self-hosted runners they have, whether they are virtual machines or Kubernetes, who owns them, and whether they are on GitLab Premium. Runner capacity limits how far the browser tests can be sharded, and merge trains need Premium.

Flakiness. Ask how flaky the Playwright tests are today, who fixes them, and whether the cause is mostly tests, environments or infrastructure. That shows whether the owner and deadline process fits.

Teams and conventions. Ask how much the twelve teams share scripts, folder layout, test tags and code owners. Shared conventions make affected runs easy. If every team differs, much of the work is about people.

Success after six months. Ask what would make this role a success after six months. The answer shows what they really value: speed, reliability or developer happiness.

Pick two or three, listen, and connect each answer back to your plan in one sentence.

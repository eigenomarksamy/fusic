# fusic plan

**Archived on 2026-12-23,** at fusic's planning cutover ([MIG7](https://github.com/eigenomarksamy/fusic/issues/8)):
this file is read-only, the archive `project.yaml`'s `planning.archives`
names, and fusic's tickets are its GitHub issues, each holding its ticket.
Each open ticket moved into its issue, and its section here keeps its anchors
and points there. The parked idea became [LC4](https://github.com/eigenomarksamy/fusic/issues/9). Done tickets, the
log and the rest stay as they were.

fusic is a factory of music. Its development started from scratch, and none
of the product is built yet. This plan holds the bootstrap (B2), the first
code, done, which set up the Python project, its tests and CI. It also
holds this repository's ecosystem onboarding (EO1–EO4, EO6 and EO13), all
done, and its adoption of the ecosystem's standards (DOC7,
SCM7), with its backlog's move into GitHub issues (MIG7). Live coding
(LC1–LC3) is the first of the product: a REPL in the browser that makes
sounds from code, with visuals synced to the waves. Whether it is the first
release is an open question of its lane. The first release's tickets go
here, in a lane of their own, once they are planned.

## How this plan works

- **Tickets.** Every ticket has an id, a lane prefix and a number, which is
  never reused or renumbered. A split ticket keeps its number and adds a
  letter (EO4a, EO4b). Each ticket has a stable anchor, its id in lowercase
  (`#eo1`), above its heading, which doesn't change when the heading does.
- **Lanes.**

  | Prefix | Lane |
  | --- | --- |
  | B | The bootstrap: the stack, the project skeleton, its tests and CI |
  | EO | Ecosystem onboarding |
  | DOC | The product's documents: vision, architecture, design, testing strategy, and verification and validation |
  | SCM | Source control and delivery: CI, branching, protection, releases and versioning |
  | MIG | The backlog moves into GitHub issues: the cutover to GitHub as its home |
  | LC | Live coding: a REPL in the browser that makes sounds from code, and its visuals |

  The session that plans the first release adds its lane to this table, with
  a prefix other than EO. The ecosystem's shared rules, which `CLAUDE.md`
  imports, say what to check before adding a lane.
- **Each ticket** says what to do, what it needs, and when it is done. Its
  "done when" is its acceptance criteria. Its size is on the ecosystem's
  scale, the same value as its issue's `Size` in the ecosystem's GitHub
  Project: xxs takes minutes, xs under an hour, s an hour or two, m about a
  session, l two or three, xl four to six and xxl more. tbd means an open
  decision or work not yet planned decides it. A change to one is made to the
  other in the same session.
- **Issues.** Every open ticket gets one GitHub issue in this repository. The
  issue's title starts with the ticket's id, and its body links the ticket's
  anchor here without copying it. The ticket holds the scope and history, and
  the issue holds status, priority and blockers ([EO6](#eo6)).
- **Adding work.** New work goes here as a ticket in a lane, or as a row under
  [Parked](#parked) until it is ready to plan. This repository is public, so
  confidential work never goes in this file. The ecosystem's shared rules say
  where it goes.
- **When work ships,** update the ticket's status in the index, add a result
  with the commit to the ticket, and add a line to the [log](#log).

## Index

| Ticket | Title | Size | Needs | Status |
| --- | --- | --- | --- | --- |
| [B2](#b2) | The walking skeleton: Python with uv, a test and CI on Linux | s | none | done |
| [LC1](https://github.com/eigenomarksamy/fusic/issues/5) | Timing spike: Python patterns in a worker, TypeScript on Web Audio | m | none | moved to its issue on 2026-12-23 |
| [LC2](https://github.com/eigenomarksamy/fusic/issues/6) | The REPL: live-coded patterns, sounds from scratch | tbd | [LC1](#lc1), one decision | moved to its issue on 2026-12-23 |
| [LC3](https://github.com/eigenomarksamy/fusic/issues/7) | Visuals synced to the waves | tbd | [LC2](#lc2), one decision | moved to its issue on 2026-12-23 |
| [EO1](#eo1) | `project.yaml` | s | none | done |
| [EO2](#eo2) | `CLAUDE.md` with the shared rules | s | none | done |
| [EO3](#eo3) | Confidential work stays out | s | none | done |
| [EO4](#eo4) | `.gitattributes` with LF line endings | s | none | done |
| [EO13](#eo13) | Linux and the lowercase drive letter | xs | [B2](#b2) | done |
| [EO6](#eo6) | An issue for every open ticket | s | the owner's approval | done |
| [DOC7](https://github.com/eigenomarksamy/fusic/issues/2) | The product's documents | tbd | `meta-eigenomar` ST1 | moved to its issue on 2026-12-23 |
| [SCM7](https://github.com/eigenomarksamy/fusic/issues/3) | The ecosystem's SCM strategy | tbd | `meta-eigenomar` ST2 | moved to its issue on 2026-12-23 |
| [MIG7](https://github.com/eigenomarksamy/fusic/issues/8) | The backlog moves into GitHub issues | xs | `meta-eigenomar` ST3 | moved to its issue on 2026-12-23 |

## Parked

Ideas, not tickets: a row has no id and no issue until it is promoted to a
ticket.

| Idea | Why it waits | Becomes a ticket when |
| --- | --- | --- |
| The ecosystem's tab icon: every app under eigenomar.com shows eigenomar.com's lambda with its two colors swapped (shared decision SD5) | fusic has no page and no deployment yet | promoted at the cutover on 2026-12-23 to [LC4](https://github.com/eigenomarksamy/fusic/issues/9), which waits on [LC3's decision 2](https://github.com/eigenomarksamy/fusic/issues/7) and the page's deployment |

## Bootstrap

The first code: the stack, chosen by the owner on 2026-11-24, and a project
every later ticket builds on, with its tests and a CI job, set up once. It
holds none of the product yet: what fusic makes, and how, is the first
release's to plan.

<a id="b2"></a>

### B2 · The walking skeleton: Python with uv, a test and CI on Linux · done

- **Do:** add the repository's first code, a Python project managed with
  `uv`, which does nothing yet but run, and the checks every later ticket
  runs.
  - **Project:** `pyproject.toml` at the root, with the package in
    `src/fusic/`, a `fusic` command, and `python -m fusic` running the same
    entry point. The command prints its version with `--version`, and its
    help without arguments. `uv.lock` and `.python-version` are committed.
  - **Checks:** pytest, with a test of the command, and ruff for linting and
    formatting, both as `uv` dev dependencies, so `uv run pytest` and
    `uv run ruff check` work from a fresh clone after `uv sync`.
  - **CI:** a GitHub Actions workflow on `ubuntu-latest`, on every push and
    pull request, runs ruff and pytest through `uv`, and ends with a summary
    of what it ran and every failure, as the ecosystem's conventions on
    workflows ask. It's the job [EO13](#eo13) records as covering Linux, and
    [SCM7](#scm7) later fits it to the ecosystem's SCM strategy.
  - **Portability:** paths through `pathlib`, no absolute paths, and no
    script that exists only as `.bat`, `.ps1` or `.sh`.
- **Needs:** nothing. DOC7 and SCM7 may land before or after it: SCM7 adapts
  the CI job, and DOC7's documents describe what B2 leaves.
- **Done when:**
  - [x] after `uv sync`, `uv run fusic --version` and
        `uv run python -m fusic --version` print the version on Windows.
  - [x] `uv run ruff check`, `uv run ruff format --check` and `uv run pytest`
        pass on Windows, started from `c:\` as well as from `C:\`.
  - [x] the workflow passes on `ubuntu-latest`, and its run's summary lists
        the checks it ran.
  - [x] the README says what to install on each platform, `uv` alone, and
        how to set up and run the tests. `CLAUDE.md`'s commands section lists
        the setup, test, lint and run commands, each working on Windows and
        Linux, and what to run before pushing, and its delivery section says
        what CI runs.
  - [x] in the same change as the workflow, `project.yaml`'s `delivery` says
        `ci: github-actions`, and the ecosystem's validator passes.
  - [x] no build step or test needs anything but `uv` and the dependencies
        it installs.
- **Result:** done 2026-11-27. `fusic` is a Python 3.14 package in
  `src/fusic/`, built with uv's own backend, whose command, the same as
  `python -m fusic`, prints its version and its help. pytest tests the command
  three ways, and ruff lints and formats, including the code blocks in
  Markdown. `.github/workflows/ci.yml` runs `uv sync --locked`, ruff and
  pytest on `ubuntu-latest` for every push and pull request, with a summary of
  each step, and its first run passed on Python 3.14.4, the runner's own,
  where Windows used 3.14.9. `ae3fc1e`.

## Live coding

A REPL in the browser that makes sounds from code, with visuals synced to
the waves. Its direction and design are in LC1's issue,
[#5](https://github.com/eigenomarksamy/fusic/issues/5), which the lane's tickets follow.

### Questions for the owner

1. **Where Python runs:** answered by the owner on 2026-11-29: in the
   browser, as LC1's design, in [#5](https://github.com/eigenomarksamy/fusic/issues/5), says.
2. **Is live coding the first release?** Now LC2's decision, in [#6](https://github.com/eigenomarksamy/fusic/issues/6).
3. **Where the visuals live:** now LC3's decision 1, in [#7](https://github.com/eigenomarksamy/fusic/issues/7).
4. **Where it runs:** now LC3's decision 2, in [#7](https://github.com/eigenomarksamy/fusic/issues/7).

<a id="lc1"></a>

### LC1 · Timing spike: Python patterns in a worker, TypeScript on Web Audio · m

Moved to its issue, [#5](https://github.com/eigenomarksamy/fusic/issues/5), at the planning cutover on
2026-12-23, and the issue holds it now. This section as it was is
[at `d3212c4`](https://github.com/eigenomarksamy/fusic/blob/d3212c402b618ed1ced53a4e06a0cc7058b1188b/docs/plan.md#lc1).

<a id="lc1-design"></a>

<a id="lc2"></a>

### LC2 · The REPL: live-coded patterns, sounds from scratch · tbd

Moved to its issue, [#6](https://github.com/eigenomarksamy/fusic/issues/6), at the planning cutover on
2026-12-23, and the issue holds it now. This section as it was is
[at `d3212c4`](https://github.com/eigenomarksamy/fusic/blob/d3212c402b618ed1ced53a4e06a0cc7058b1188b/docs/plan.md#lc2).

<a id="lc2-needs"></a>

<a id="lc3"></a>

### LC3 · Visuals synced to the waves · tbd

Moved to its issue, [#7](https://github.com/eigenomarksamy/fusic/issues/7), at the planning cutover on
2026-12-23, and the issue holds it now. This section as it was is
[at `d3212c4`](https://github.com/eigenomarksamy/fusic/blob/d3212c402b618ed1ced53a4e06a0cc7058b1188b/docs/plan.md#lc3).

<a id="lc3-needs"></a>

## Ecosystem onboarding

fusic is one of the eigenomar ecosystem's repositories, which share a
contract: a `project.yaml` manifest, shared Claude rules that `CLAUDE.md`
imports, and one issue per open ticket on the ecosystem's GitHub Project.

**Goal.** Make fusic discoverable and coordinated in the ecosystem without
changing how it is built or delivered.

**Stays as it is.**

- **Build, tests, CI, releases and deployment:** [B2](#b2) chose the build,
  tests and CI, and there are no releases or deployment yet. How fusic
  builds, tests, releases and deploys stays this repository's own choice.
- **Branching:** work lands on `main`.
- **Documents:** `README.md`, this plan and `CLAUDE.md`, where they are.

### Steps

Each step is small and independent, and can be done between feature work.

<a id="eo1"></a>

#### EO1 · `project.yaml` · done

- **Done when:** a manifest at the root points at the documents that exist,
  and the ecosystem's validator passes it.
- **Result:** done 2026-11-14. It points at this plan, with status `active`
  and no CI, releases or deployment, and `links.deployment` stays `null`
  until fusic is deployed. Update it in the same change that adds a document,
  CI or a deployment. `a743c2f`.

<a id="eo2"></a>

#### EO2 · `CLAUDE.md` with the shared rules · done

- **Done when:** the first line of `CLAUDE.md` imports the ecosystem's shared
  rules, and the rest says what the repository is and where the plan is. Once
  there is code, it also says how to build and test without the import.
- **Result:** done 2026-11-14, from the ecosystem's template. Sessions here
  haven't committed, so it grants no standing approval for commits.
  `a743c2f`.

<a id="eo3"></a>

#### EO3 · Confidential work stays out · done

- **Done when:** [How this plan works](#how-this-plan-works) says that
  confidential work never goes in this file.
- **Result:** done 2026-11-14. Nothing in this repository is confidential, so
  nothing moved. `a743c2f`.

<a id="eo4"></a>

#### EO4 · `.gitattributes` with LF line endings · done

- **Do:** add `.gitattributes` with `* text=auto eol=lf`, then run
  `git add --renormalize .`. `README.md` is already LF in the index, so this
  should stage nothing. If it stages anything, commit that on its own.
- **Needs:** nothing.
- **Done when:** `.gitattributes` is committed, and `git ls-files --eol` shows
  every tracked text file as `i/lf`.
- **Result:** done 2026-11-14. `.gitattributes` holds `* text=auto eol=lf`,
  and `git ls-files --eol` shows all four tracked files as `i/lf`, so
  `git add --renormalize .` has nothing to stage.

<a id="eo13"></a>

#### EO13 · Linux and the lowercase drive letter · done

- **Do:** once [B2](#b2) adds code and tests, record here what covers Linux:
  B2's CI job on `ubuntu-latest`. Also check that the tests pass when
  started from a lowercase drive letter (`c:\`), as VS Code opens folders,
  since some tools break on the difference. The ecosystem's conventions give
  the known fixes. The session that finishes B2 can do this too.
- **Needs:** [B2](#b2), the first ticket that adds code, planned on
  2026-11-24. Until then this ticket's issue was in the backlog with no
  blocked-by link.
- **Done when:** this section says what runs the tests on Linux, and the
  tests pass when started from `c:\` as well as from `C:\`.
- **Result:** done 2026-11-27. Linux is covered by B2's CI job,
  `.github/workflows/ci.yml` on `ubuntu-latest`, which runs ruff and pytest
  through `uv` on every push and pull request, and Windows by local
  development. `uv run pytest`, `uv run ruff check` and
  `uv run ruff format --check` pass when started from the repository's root
  with a lowercase drive letter (`c:`) and with an uppercase one (`C:`), each
  through `cmd /c "cd /d …"`, with no fix needed: nothing in the tests
  compares paths as strings.

<a id="eo6"></a>

#### EO6 · An issue for every open ticket · done

- **Do:** open one issue in this repository for every open ticket (EO4 and
  EO5 on 2026-11-14, and the first release's tickets once they are planned)
  and add each to the ecosystem's GitHub Project. The title is
  `<id>: <title>`, as in `EO4: .gitattributes with LF line endings`. The
  body's first line links the ticket's anchor on `main` and copies nothing.
  Each need becomes a blocked-by link, EO5's to the first ticket that adds
  code.
- **Needs:** the owner's approval. This repository is public, so the owner
  sees each issue's text before it is written.
- **Done when:** every open ticket has exactly one issue in the Project, with
  its status, priority and work type set, and its needs are blocked-by links.
- **Result:** done 2026-11-14, with the owner's approval of the text. EO5 is
  #1, in the Project as `backlog` at P2, `infra`. EO4 was done first, so it
  needed none. EO5's need isn't a ticket yet, so #1 has no blocked-by link:
  the session that plans the first code ticket adds it. Tickets added later
  get their issues as they are added ([How this plan works](#how-this-plan-works)).

### Open questions

Answered by the owner on 2026-11-14:

1. **When to run EO6:** now. EO4 was done first, so only EO5 got an issue,
   #1, which gets its blocked-by link once the first code ticket exists.
2. **Fields for EO6:** EO5 at P2, as `infra`, in the backlog.

## Ecosystem standards

The ecosystem's contract, in `meta-eigenomar`, is adding two standards that
every repository adopts: the documents each one keeps, and how each one
manages its source and delivers it. DOC7 and SCM7 adopt them here, each once
its standard is designed. Until then, their issues stay in the backlog. With
no code yet, both can land before the first release is planned, so its first
code starts with them.

A third standard, `meta-eigenomar` ST3, makes GitHub's issues the home of
every repository's backlog, and its decisions were made on 2026-11-27. MIG7
moves this plan's tickets there, once ST3 is built.

<a id="doc7"></a>

### DOC7 · The product's documents · tbd

Moved to its issue, [#2](https://github.com/eigenomarksamy/fusic/issues/2), at the planning cutover on
2026-12-23, and the issue holds it now. This section as it was is
[at `d3212c4`](https://github.com/eigenomarksamy/fusic/blob/d3212c402b618ed1ced53a4e06a0cc7058b1188b/docs/plan.md#doc7).

<a id="scm7"></a>

### SCM7 · The ecosystem's SCM strategy · tbd

Moved to its issue, [#3](https://github.com/eigenomarksamy/fusic/issues/3), at the planning cutover on
2026-12-23, and the issue holds it now. This section as it was is
[at `d3212c4`](https://github.com/eigenomarksamy/fusic/blob/d3212c402b618ed1ced53a4e06a0cc7058b1188b/docs/plan.md#scm7).

<a id="mig7"></a>

### MIG7 · The backlog moves into GitHub issues · xs

Moved to its issue, [#8](https://github.com/eigenomarksamy/fusic/issues/8), at the planning cutover on
2026-12-23, and the issue holds it now. This section as it was is
[at `d3212c4`](https://github.com/eigenomarksamy/fusic/blob/d3212c402b618ed1ced53a4e06a0cc7058b1188b/docs/plan.md#mig7).

## Log

- 2026-12-23 · MIG7 · The planning cutover: LC1–LC3, DOC7, SCM7 and MIG7
  moved into their issues, #5–#7, #2, #3 and #8, which hold them now, and
  this file became a read-only archive. The parked tab icon became LC4, #9.
  `project.yaml`'s `planning.source` is `github`, and `documents.plan` is
  `null`.
- 2026-12-23 · plan · Before the cutover (MIG7), the live-coding lane's
  direction and design moved into LC1, as its design, which LC2 and LC3
  follow, and open question 4 became LC3's decision 2, in the shape the
  ecosystem's conventions give decisions, so it is listed with the other open
  decisions. The question keeps its number and points at it.
- 2026-12-17 · plan · Open questions 2 and 3 became LC2's and LC3's
  decisions, each under its ticket in the shape the ecosystem's conventions
  give decisions, so they are listed with the other open decisions. The
  questions keep their numbers and point at them.
- 2026-12-06 · plan · MIG7's heading takes its size from the Project, xs,
  which the index already had.
- 2026-11-29 · plan · Added the live-coding lane, LC1–LC3, from the owner's
  idea: "adding something like Strudel REPL in the workspace of fusic, python
  based preferably and works on browser to create sounds from scratch, visual
  syncing with different waves (might be a shared lane with
  creative_coding)". The owner chose the browser, with Python for the
  patterns and TypeScript on Web Audio for the timing, and LC1 proves the
  timing first. LC1 is #5, `ready`. LC2, #6, is blocked by #5, and LC3, #7,
  by #6. Questions 2–4 stay open.
- 2026-11-27 · EO13 · EO13 is done: B2's CI job covers Linux, and the tests
  pass when started from `c:\` as well as from `C:\`. The ecosystem
  onboarding is complete.
- 2026-11-27 · B2 · B2 is done: the walking skeleton, a Python project with
  `uv`, ruff and pytest, and CI on `ubuntu-latest`, whose first run passed.
  EO13 waits only on its own check now. `ae3fc1e`.
- 2026-11-27 · plan · Added MIG7, in a new lane, at the owner's request: this
  repository's cutover to GitHub as the home of its backlog, the ecosystem's
  standard `meta-eigenomar` ST3, whose decisions were made that day. It needs
  ST3, so its issue waits as `blocked`.
- 2026-11-26 · plan · Renamed, since the ecosystem's lanes are numbered across its
  repositories: B2 from `B1`, DOC7 from `DOC1`, EO13 from `EO5` and SCM7 from
  `SCM1`. Their anchors, headings, index rows and issues changed with them, and
  the log keeps the ids it was written with.
- 2026-11-24 · plan · Added the bootstrap lane and B1, the walking skeleton,
  at the owner's request: Python with `uv`, pytest and ruff, and a CI job on
  `ubuntu-latest`, with none of the product yet. EO5's need is now B1, and
  its size is xs, since B1 sets what it records.
- 2026-11-20 · plan · Parked the ecosystem's tab icon (shared decision SD5),
  at the owner's request, until fusic plans a page served under eigenomar.com.
- 2026-11-18 · plan · Added DOC1 and SCM1, in two new lanes, at the owner's
  request: this repository's adoption of the ecosystem's document standard and
  SCM strategy, which are designed in `meta-eigenomar`. Each needs its
  standard, so its issue waits in the backlog.
- 2026-11-14 · EO4, EO6 · EO4 is done: `.gitattributes` with LF line endings,
  which staged nothing. EO6 is done: EO5, the one open ticket, is issue #1 in
  the ecosystem's Project, in the backlog until the first code ticket exists.
  EO1–EO3's results name `a743c2f`. Only EO5 is left of the onboarding.
- 2026-11-14 · plan · Created by the ecosystem onboarding run. It holds
  EO1–EO6. EO1–EO3 are done: `project.yaml`, which validates, `CLAUDE.md`,
  which imports the shared rules, and the confidential-work line above.
  Nothing else in the repository changed.

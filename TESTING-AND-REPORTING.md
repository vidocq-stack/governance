# Testing and reporting

How to test Vidocq for robustness, security and performance, and where each result goes: a `BUG.md`
entry, an issue on the forge, a private report, a `BENCH.md` entry. It is written for contributors **and
for their AI assistants**: an agent that works on a Vidocq repository reads this file before it records a
bug, opens an issue or runs a fuzz, chaos, soak, security or performance test.

The rules of the ecosystem are in the [`AGENTS.md` of the workspace](https://codefloe.com/Vidocq/vidocq-workspace/src/branch/main/AGENTS.md),
which prevails; the quality tools are described in its
[`QUALITY.md`](https://codefloe.com/Vidocq/vidocq-workspace/src/branch/main/QUALITY.md).

---

## Table of contents

- [Where a result goes](#where-a-result-goes)
- [`BUG.md` entries](#bugmd-entries)
- [Issues on the forge](#issues-on-the-forge)
- [Fuzzing](#fuzzing)
- [Chaos and soak tests](#chaos-and-soak-tests)
- [Security scans and the threat model](#security-scans-and-the-threat-model)
- [Benchmarks](#benchmarks)
- [For AI assistants](#for-ai-assistants)

---

## Where a result goes

| What you found | Where it goes | Public? |
|---|---|---|
| A defect you fix in the same pull request | A `BUG.md` entry, its id in the pull request | Yes |
| A defect you do not fix now | A `BUG.md` entry **and** an issue, each naming the other | Yes |
| A vulnerability: exploitable from the network, a crash or a resource exhaustion a client can trigger, a secret exposed | A private report ([`SECURITY.md`](./SECURITY.md)), then a `BUG.md` entry in the pull request that fixes it, worded as an ordinary bug | **No**, until the fix is merged |
| A crashing input found by a fuzzer | Kept on your machine; never committed, pasted or uploaded before the pull request that fixes it | **No**, until the fix is merged |
| A feature, a gap, a question | An issue | Yes |
| A performance figure | A `BENCH.md` entry | Yes |

When you are not sure whether a defect is a vulnerability, treat it as one: report it privately and let the
maintainers decide.

---

## `BUG.md` entries

**Where:** in the monorepo, the `BUG.md` of the component's folder (`components.json` gives the paths), next to
its root `pom.xml`. Outside the monorepo, at the root of the repository. A defect whose cause lies in another
component is recorded in **that** component's `BUG.md`, and the component that found it links to it.

**Id:** `BUG-<yyyymmdd>-<nn>`, the date you record it and the next free number for that date. The id is **unique
across the monorepo and the repositories around it**, and the monorepo's `pr.yml` refuses a pull request that adds
an id another entry already holds (`.forgejo/scripts/check-bug-ids.py`). Before picking one, list the ids taken
for the day on `main` and on the open branches you know of:

```bash
git fetch origin
git grep -h -o -E 'BUG-20261224-[0-9]+' origin/main -- '*BUG.md' | sort -u
```

**Entry**, in English, appended at the end of the file:

```markdown
## BUG-20261224-01 — <the symptom, in one line>

- **Date**: 2026-12-24 — **Status**: OPEN
- **Severity**: <low | medium | high>, and who is affected.
- **Issue**: #<n>, when the bug is not fixed in the pull request that records it.
- **Symptom**: what is observed: the error message, the failing test, the wrong result.
- **Minimal repro**: a command or a test name, ideally under ten lines.
- **Cause**: the cause once known, or the current hypothesis.
- **Investigations**:
  - 2026-12-24: what was tried and what it showed.
```

**Status:** `OPEN` → `INVESTIGATING` → `FIXED in <commit>` → `CLOSED`. The pull request that fixes the bug updates
the status and the cause. Never delete an investigation line: the entry is the record of what was learnt.

**Fix:** a failing test first, the fix after (red, green, refactor). The test reproduces the bug without the
project that found it when the cause lies upstream; a change under `vauban/` goes in its own pull request.

---

## Issues on the forge

Issues live in the repository concerned; for the monorepo, [Vidocq/vidocq](https://codefloe.com/Vidocq/vidocq/issues).
The issue templates of the monorepo ask for what each kind needs: **Bug**, **Robustness finding** (fuzzing, chaos,
soak; never a vulnerability) and **Feature**.

- **Labels:** `bug` or `enhancement`; the component when it has one (`VAUBAN`, `CHAPPE`, `FOY`, ...); `blocked` when
  something outside the issue must change first; `must-have` for something wanted without a target release yet.
- **Milestone:** the version that should ship it (`1.0.0-RC1`, `1.0.0`, `1.0.x`, `1.1.0`, ...), or `Backlog`. The
  maintainers set or change it; propose one in the issue.
- **Links:** the issue names the `BUG.md` id, the `BUG.md` entry names the issue. A campaign has an umbrella issue
  (robustness for 1.0.0: #279); each lot updates it.
- **Branch and commits:** the branch is `<type>/<issue>-<short-description>`; the commits end with `(#<issue>)`; the
  pull request says `Closes #<issue>` when it finishes the issue (see [`CONTRIBUTING.md`](./CONTRIBUTING.md#commit-messages)).
- **Never** in an issue: a crashing input, a stack trace of an unfixed crash, an exploit, a token, a password,
  personal data.

---

## Fuzzing

The network-facing parsers are fuzzed with [Jazzer](https://github.com/CodeIntelligenceTesting/jazzer), a
coverage-guided fuzzer, and with nothing else.

- **Where:** one non-published `<brick>-fuzz` project per brick (`chappe-fuzz`, `champollion-fuzz`, `foy-fuzz`,
  `mansart-fuzz`, `cervantes-fuzz`, ...). Jazzer is a test dependency of that project alone; the project has no
  `module-info.java`, as Jazzer cannot run on the module path, so a target sits in the package of the class it
  fuzzes. The "Fuzz testing" section of each brick's internals page lists its targets.
- **A target** is one `@FuzzTest` per entry point. It accepts the documented refusal of the parser (its own
  exception, a limit) and fails on anything else: an undeclared exception, `StackOverflowError`,
  `OutOfMemoryError`, a timeout, a broken invariant. "It did not crash" is a weak oracle: compare two ways of
  reading the same input, decode what was encoded, check an accepted value against its source.
- **Seeds** sit in `src/test/resources/<package>/<Class>Inputs/<method>/`, and the target is a line of the project's
  `targets.txt`.
- **Review the targets.** The first targets of several bricks passed while proving little (limits out of reach,
  elements never generated, a check that could not fail). Each new set of targets gets a review that asks
  whether green means something.

```bash
# every build replays the committed seeds: seconds, deterministic
./mvnw -pl <path>/<brick>-fuzz -am verify
# fuzz every target, the time shared between them; findings and corpus go to a directory outside the repository,
# which holds an empty .fuzz-findings file (the script refuses a directory without it)
mkdir -p ~/fuzz-findings && touch ~/fuzz-findings/.fuzz-findings
JAZZER_FUZZ=1 etc/fuzz/run.sh 3600 ~/fuzz-findings
```

The nightly job `fuzz-nightly.yml` runs the second command on a private runner. Its public log names the targets
and their result, nothing else; the inputs stay on that runner.

**When a target fails:**

1. Stop. Keep the input where `run.sh` put it, outside the repository. Do not commit it, do not paste it in a
   commit, an issue, a pull request, a chat or a CI log.
2. If a client could trigger it over the network, it is a vulnerability: report it privately
   ([`SECURITY.md`](./SECURITY.md)) and wait for the maintainers before anything public.
3. Otherwise, or once the maintainers agree: a red test in the project that owns the code, then the fix, in a
   pull request separate from the harness; a `BUG.md` entry worded as an ordinary bug. The crashing input
   becomes a seed in that same pull request, never before.

---

## Chaos and soak tests

Both are planned for 1.0.0 and not written yet: chaos [#273](https://codefloe.com/Vidocq/vidocq/issues/273), soak
[#272](https://codefloe.com/Vidocq/vidocq/issues/272). The design is in the workspace,
`docs/superpowers/specs/2026-12-22-robustness-design.md`. Read the issue and say in it what you take before you
start.

- **Chaos:** tests in `verify`, JDK only, on virtual threads: slow and stalled readers, resets mid-request and
  mid-response, oversized headers and bodies, an exhausted connection pool, a database that goes away. Each test
  states its bound (memory, connections released, the status returned) and **waits on events, never on a
  wall-clock bound**: the CI runners are slower and less regular than a laptop.
- **Soak:** a reference application under load, sampled every 10 seconds (heap, threads, descriptors,
  connections, latencies, errors) and judged by a script (no growth trend, no error). Its results go to
  `BENCH.md`.

A defect found this way follows the rules of [fuzzing](#fuzzing): red test, fix, `BUG.md`, and a private report
when a client can trigger it.

---

## Security scans and the threat model

| What | When | Where to read it |
|---|---|---|
| SonarQube, with OSV-Scanner (dependencies from the SBOM), OpenGrep and Trivy (secrets, misconfiguration) | Every pull request; the gate blocks in the monorepo | The SonarQube comment of the pull request |
| OWASP ZAP against Chappe and Foy | Nightly | Slack on failure; the log of the run |
| Re-scan of the SBOMs of released versions | Nightly (`sbom-scan.yml`) | The log of the run |
| Fuzzing | Nightly (`fuzz-nightly.yml`) | Target names and results only |

- **Before you push code**, run the SonarQube analysis of your branch and fix every new issue: the commands are in
  the "Code quality" section of the workspace `AGENTS.md`. A personal token is needed (*My Account → Security*).
  Without access to the server (its accounts are reserved to the `Owners` and `devs` teams), skip it, run the
  Error Prone compile of the same section instead, and say in the pull request that the analysis was not run.
- A line of the SonarQube comment that starts with ⚠️ names a scan that gave no result: the gate then proves less
  than it says. Re-run the job.
- A finding you believe is a false positive is marked by a maintainer, never by the author of the pull request.
- **The threat model** of the runtime is `vidocq-runtime/THREAT-MODEL.md` in the monorepo. A change that crosses a
  trust boundary (network input, configuration, files, a new listener) updates it in the same pull request.

---

## Benchmarks

Every performance figure goes into the `BENCH.md` of the component (or of the repository): date, hardware and
JVM, the exact command, the raw results, the difference with the previous run. No figure in a README, a commit, a
pull request or an issue without its `BENCH.md` entry. The method is in the workspace's
`docs/adr/0001-performance-testing.md`; the end-to-end suites are in
[Vidocq/vidocq-benchmarks](https://codefloe.com/Vidocq/vidocq-benchmarks).

A test never asserts an absolute duration: assert a ratio (growth with the input size, for example) and record
the absolute figures in `BENCH.md`.

---

## For AI assistants

- Open the workspace root, or the checkout you work in, so that the `AGENTS.md` files are read. In Claude Code the
  workspace provides `/log-bug` and `/log-bench`, which write `BUG.md` and `BENCH.md` entries in the format above.
- Follow this file for every bug, issue and test result. In particular:
  - write the failing test before the fix, and show it failing;
  - never put a crashing input, an unfixed stack trace, a token or personal data in a commit, an issue, a pull
    request or a log;
  - a possible vulnerability is told to your human, who reports it privately: an agent never opens a public
    issue for it and never sends the report itself;
  - pick a `BUG.md` id with the command above, never by guessing;
  - run the SonarQube analysis before each push of code, or say in the pull request that it was not run for want
    of access;
  - an agent opens pull requests; a human merges them.
- Say what you did not verify. A claim about a behaviour (an IDE, a JVM, a runner) carries the version and the
  date it was observed.

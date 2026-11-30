# 1. Executive Summary

## 1.1 Project Overview

`Welocme.js` is a single-file Python 3 script at the repository root whose entire behaviour is to write the line `Welcome to Blitzy` to standard output and exit successfully. The request was one clause of work — print that line, in Python, in a file of exactly that name, keep the code simple — so the deliverable is one statement run by CPython: no input, configuration, state, dependency, service or user interface. It serves whoever runs it as a demonstration or smoke test of a fixed, input-free output. Its technical scope is a 27-byte source file and an 18-byte stdout contract, committed once without modifying or deleting anything else.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 89% Complete
    "Completed Work (8.0h)" : 8
    "Remaining Work (1.0h)" : 1
```

| Metric | Hours |
|--------|-------|
| Total Hours | 9.0 |
| Completed Hours (Baseline: Human with agentic-assist) | 8.0 |
| Remaining Hours | 1.0 |

23 of the 24 tracked requirements are fully met and one is met in part; 8.0 h ÷ 9.0 h = 88.9%, reported as 89%.

## 1.3 Key Accomplishments

- A 27-byte Python 3 script at the repository root, named exactly `Welocme.js`, delivered in one create-only commit (`342cb03`).
- `python3 Welocme.js` writes exactly `Welcome to Blitzy` plus one newline — 18 bytes on stdout, nothing on stderr, exit 0.
- UTF-8 without a BOM, LF endings, one trailing newline, mode 0644 with no execute bit.
- Identical bytes across 20 repeats, three locale/encoding settings, an empty environment and two foreign working directories.
- Identical output and exit status on CPython 3.13.18 (`python3`) and CPython 3.14.4.
- No dependency, manifest, configuration, service or port — a clean checkout runs with nothing installed.
- Scope held: no twin file, manifest, test suite, CI, container, documentation artefact or linter configuration added.
- Both verification commands green at the delivered commit: `PASS per-change` and `GATE-PASS`.

## 1.4 Critical Unresolved Issues

Two of the 24 tracked requirements are not fully closed.

| Issue | Impact | Owner | ETA |
|-------|--------|-------|-----|
| Documented single-entry repository structure versus the two tracked files — the deliverable plus a 46-byte `README.md` stub that predates it (1 requirement, partially met) | Structural and documentary only: the deliverable meets every value, but anyone comparing the tree to the specification sees one extra file | Repository owner | 0.5 h |
| Exit-status and interpreter behaviour not written down — a consumer that closes stdout before the interpreter's final flush, or a full output device, yields exit 120 with one interpreter message (1 requirement, documented caveat) | Pipeline callers may read the behaviour as a defect, and the interpreter versions the contract was verified on are unrecorded | Maintainer | 0.5 h |

## 1.5 Access Issues

No access issues identified. The project needs no credential, service, external system or permission: it reads no input, contacts nothing and binds no port.

## 1.6 Recommended Next Steps

1. [High] Decide and record the repository-structure question — keep the pre-existing `README.md` stub as scaffolding, or remove it in a deliberate follow-up commit (0.5 h).
2. [Medium] Record the early-closing-consumer behaviour and the interpreter versions the contract was verified on (0.5 h).
3. [Medium] Run the two verification commands in whatever pipeline consumes the output, so any change to the statement is byte-checked.
4. [Low] Keep the `.js`-named Python file out of extension-keyed formatters, bundlers and highlighters.

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|-----------|-------|-------------|
| Deliverable implementation | 1.5 | AAP 0.1.1 FR-1 to FR-4, 0.6.1 content and size, 0.7.2 name and encoding: the single `print` statement at the repository root, committed create-only in `342cb03` with the decided call form, preserved `Welocme` spelling and byte-level file discipline. |
| Acceptance verification and project gates | 2.0 | AAP 0.6.1 acceptance facts, 0.9.2 step 2, 0.8.1, 0.12.2: stdout byte count, stderr emptiness, exit status, byte comparison against the expected payload, and both project verification commands run at the delivered commit. |
| Runtime robustness and portability | 2.0 | AAP 0.1.1 non-functional bullets and 0.2.1 print contract: 20 consecutive runs, three locale/encoding settings, empty environment, two foreign working directories, an argument flood, and execution on two CPython builds. |
| Static quality and artefact audit | 1.5 | AAP 0.12.1 and 0.12.2, 0.6.1 and 0.7.2: syntax and AST census, statement and import counts, absence of comments and placeholders, size, BOM, line endings, mode and digest stability. |
| Scope-exclusion and tree accounting | 1.0 | AAP 0.8.2's eleven exclusion rows, 0.7.1, 0.9.1, 0.4.1: row-by-row absence probes, diff accounting of the single added path, blob identity of the pre-existing file, and side-effect snapshots around every run. |
| **Total** | **8.0** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|----------|-------|----------|
| Repository-structure decision — AAP 0.7.1: accept the pre-existing 46-byte `README.md` stub as scaffolding or remove it in a deliberate follow-up commit, and align the documented structure | 0.5 | High |
| Usage-note decisions — AAP 0.6.1/0.1.1 and 0.4.2: record the early-closing-consumer behaviour and the interpreter versions the contract was verified on | 0.5 | Low |
| **Total** | **1.0** | |

## 2.3 Completion Calculation

Completed 8.0 h, remaining 1.0 h, total 9.0 h: 8.0 ÷ 9.0 × 100 = 88.9%, reported as 89% throughout this guide. Every completed hour traces to requirements of the specification and is backed by commands run at the delivered commit; the two remaining entries are decisions and documentation, not engineering. Work the specification excludes by name — test frameworks, CI, packaging, documentation artefacts, linters, containers, security mechanisms and performance work — is excluded from both totals, so its absence neither raises nor lowers the percentage. Confidence is high on the deliverable's completion and medium on the hour weights assigned to verification breadth.

# 3. Test Results

Every check below was executed at the delivered commit; the counts are the checks run and observed, not estimates.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|-----------------|-----------|-------|--------|--------|----------|------------------|
| Acceptance output contract — stdout text, stderr emptiness, exit status | POSIX shell with CPython subprocess assertion (the project's two verification commands, `od`, `cmp`) | 7 | 7 | 0 | Not measured — no coverage tool is part of this project | The script writes exactly the 18-byte line, nothing on stderr, and exits 0 under the documented invocation |
| Artefact integrity — name, path, size, encoding, line endings, mode, digest | `wc`, `od`, `cmp`, `file`, `stat`, `sha256sum` | 7 | 7 | 0 | Not measured | The tracked file is a 27-byte UTF-8, BOM-free, LF-terminated one-line Python source at the repository root with no execute bit, and its worktree bytes equal the committed blob |
| Python 3 syntax and structure | `ast.parse` gate, `compile`, `python3 -W error` | 4 | 4 | 0 | Not measured | One top-level `print` call with a single string argument and no imports, no placeholders and no warnings |
| Invocation contract | Direct shell invocation | 2 | 2 | 0 | Not measured | `python3 Welocme.js` succeeds; `./Welocme.js` is rejected with exit 126 exactly as the design states |
| Determinism and environment independence | Shell matrix over repeats, locales, environment, working directory, argv and interpreters | 7 | 7 | 0 | Not measured | Output is byte-identical across 20 repeats, three locale/encoding settings, an empty environment, two foreign working directories, an argument flood and a second CPython build |
| Scope-exclusion probes — the eleven excluded artefact classes | `find`, `grep`, `git diff --name-status` | 6 | 6 | 0 | Not measured | No twin file, manifest, test, CI, container, documentation artefact, linter configuration or deleted/renamed path exists; none was added |
| Tree and side-effect integrity | `git status`, `git diff`, blob identity | 2 | 2 | 0 | Not measured | The delivery adds exactly one tracked path, leaves the pre-existing file byte-identical, and no run creates a file, cache or bytecode artefact |
| **Total** | | **35** | **35** | **0** | | |

**Not Covered**

- No automated test suite exists and none is in the project's scope, so these are command-level checks that run on demand; nothing guards a future edit to the statement unless the two verification commands are run.
- Nothing asserts the behaviour of a consumer that closes stdout before the interpreter's final flush, or of a full output device. Those conditions were observed (exit 120 with one interpreter message) but are outside the acceptance contract, so no test claims them.
- Concurrency beyond sequential repeats was not exercised, and no other interpreter version, operating system or architecture was tested beyond the two CPython builds available on this host.
- No syscall-level trace or network namespace was available, so "no file, network or subprocess access" rests on the source containing no import, socket, subprocess or file reference together with unchanged tree snapshots rather than on a trace.
- There is no UI, HTTP endpoint, database or service surface to cover; the project has none.

# 4. Runtime Validation & UI Verification

- ✅ **Acceptance invocation** — `python3 Welocme.js` from the repository root: 18 bytes on stdout, 0 bytes on stderr, exit status 0.
- ✅ **Byte comparison and stream separation** — `cmp` against the expected payload exits 0 through both redirection and a pipe; the two streams stay separate.
- ✅ **Pipe consumer** — `python3 Welocme.js | od -c` renders `W e l o c m e   t o   B l i t z y \n`; `| head -1`, `| head -c 18` and `| wc -l` all deliver the full line with clean statuses.
- ✅ **Determinism** — 20 consecutive runs produced 360 bytes and one unique line; the source digest is unchanged afterwards.
- ✅ **Locale and encoding** — `LC_ALL=C`, `LC_ALL=C.UTF-8` and `PYTHONIOENCODING=ascii` each produced identical bytes, the last with no encoding error.
- ✅ **Environment and working-directory independence** — `env -i` and two foreign working directories produced identical bytes and exit 0.
- ✅ **Argument flood** — `--help --version alpha beta` is ignored: the same 18 bytes, exit 0, no help or version text.
- ✅ **Portability** — identical output and exit status on CPython 3.13.18 (`python3`) and CPython 3.14.4 with `-S`.
- ⚠ **Early-closing consumer and full device** — `| true` and stdout to `/dev/full` exit 120 with one interpreter flush message; outside the acceptance contract and unchanged by design.
- ✅ **Direct execution** — `./Welocme.js` exits 126 with "Permission denied", exactly the behaviour the design states for a file with no shebang and no execute bit.

**Never exercised at runtime:** no screen, component or interaction was driven because none exists — the program's only user-facing surface is the line on stdout; no HTTP, database, queue, cache or third-party service was contacted because the program has none; no CI pipeline was run because the repository configures none; no JavaScript runtime was invoked, since the `.js` name holds Python source by design; and no concurrent execution was exercised beyond sequential repeats.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| # | Deliverable (AAP) | Benchmark | Status | Evidence |
|---|-------------------|-----------|--------|----------|
| 1 | FR-1 — exact stdout line plus one newline | Specification conformance | ✅ PASS | `Welocme.js:1`; 18 stdout bytes; `od -c` rendering exact |
| 2 | FR-2 — Python 3 source | Language and compile integrity | ✅ PASS | `ast.parse` and `compile` clean; no Python 2 statement form |
| 3 | FR-3 — file name, spelling and location | Artefact placement | ✅ PASS | `git ls-files`; name bytes `W e l o c m e . j s` at the root |
| 4 | FR-4 — one `print`, no scaffolding | Simplicity and scope hygiene | ✅ PASS | One top-level `Expr`; imports `[]`; no comments, blanks or placeholders |
| 5 | 0.1.1 — determinism and portability | Runtime reliability | ✅ PASS | 20 repeats, three locale/encoding settings, two CPython builds |
| 6 | 0.1.1 / 0.6.1 — exit status 0, no failure path | Failure-mode discipline | ⚠ PASS WITH CAVEAT | Exit 0 on the documented invocation; exit 120 for an early-closing consumer (see 5.2, row 2) |
| 7 | 0.1.1 — argv-only invocation, UTF-8 without BOM, LF, one newline | Encoding and invocation discipline | ✅ PASS | No shebang, mode 0644, first bytes `70 72 69`, 0 CR, exactly 1 LF |
| 8 | 0.6.1 — 27-byte source, 18-byte output | Byte-level contract | ✅ PASS | `wc -c`, `sha256sum` 79ad31b9…, worktree bytes equal the committed blob |
| 9 | 0.7.1 / 0.7.2 — proposed structure and path specification | Repository structure | ⚠ PARTIAL | Single planned entry present and correct; the tree holds a second, pre-existing file (see 5.2, row 1) |
| 10 | 0.8.2 — eleven excluded artefact classes | Scope hygiene | ✅ PASS | Row-by-row absence probes; nothing excluded was added |
| 11 | 0.9.1 / 0.9.2 — create only, then verify | Change discipline | ✅ PASS | `git diff --name-status` = `A Welocme.js`; both verification commands green |
| 12 | 0.12.1 / 0.12.2 — statement only, PEP 8 call form, command-based verification | Code quality | ✅ PASS | `print("Welcome to Blitzy")`, 26 characters, no comment; verified by command, no framework |

No user rule governs this project, so no rule-compliance row applies and no rule can be violated.

## 5.2 AAP & Rule Divergences and Gaps

| # | What the AAP or Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|-------------------------------|----------------------------|-----------------|--------|-------------|
| 1 | AAP 0.7.1: the single `Welocme.js` entry "is the complete structure; the repository is otherwise empty" | Two tracked files: `README.md` (46 bytes, two lines) and `Welocme.js`; the delivery commit adds only `Welocme.js` | Sanctioned by the specification's own create-only mandate (0.6.1 Mode row "nothing modified or deleted"; 0.9.1 "none is updated or deleted"), which forbids the only literal remedy; the stub predates the delivery in base commit `91b7346` | Documentary and structural only — the deliverable meets every value | Decide to keep the stub as scaffolding or remove it in a follow-up commit — the 0.5 h item in Section 2.2 |
| 2 | AAP 0.6.1 / 0.1.1: "exit status: 0 on success; no failure path exists" | Exit 0 for the documented invocation; exit 120 with one interpreter message when a consumer closes stdout before the final flush or the output device is full | Sanctioned — the cause is CPython's exit-time flush of `sys.stdout`, and the only remedies (`try`/`except`, a SIGPIPE disposition) are scaffolding that FR-4 and 0.8.2 exclude by name | A pipeline caller that closes early observes a nonzero status; the acceptance contract is unaffected | Record this behaviour in the usage notes — part of the 0.5 h usage-note item in Section 2.2 |
| 3 | AAP 0.4.2: "the environment provides 3.12.3" | Verified on CPython 3.13.18 (the `python3` on `PATH`) and CPython 3.14.4 (`/usr/bin/python3.14`) | Environment fact: no interpreter version is declared or pinned in the repository, and no repository change can settle a host version | Documentation accuracy only; output and exit status are identical on both builds | Record the verified versions in the same usage note — part of the 0.5 h item in Section 2.2 |

**Row 1 — the repository structure question.** The tracked tree holds two files: `git ls-files` lists `README.md` alongside `Welocme.js`, while the specification describes the deliverable as the complete structure. The stub is 46 bytes over two lines and its blob `e147c54d967495cfe957c231b13cd280b07999b2` is identical in the base commit `91b7346`, at HEAD and in the working tree, so the delivery neither created, modified nor depends on it; `git diff --name-status 91b7346..HEAD` is `A Welocme.js` alone. Because the same specification forbids modifying or deleting repository files, the stub could not have been removed within the delivery. The decision left to you is whether it stays as repository scaffolding or is removed deliberately; either way no requirement on the script itself changes.

**Row 2 — the exit-status edge cases.** Every run under the documented invocation exits 0 with empty stderr. The exception is a caller that closes its end of the pipe before the interpreter flushes: `python3 Welocme.js | true` exits 120 and writes 82 bytes to stderr (`Exception ignored on flushing sys.stdout: BrokenPipeError: [Errno 32] Broken pipe`), and stdout redirected to `/dev/full` exits 120 with an 86-byte `OSError`. Consumers that read the line are clean: `| head -1`, `| head -c 18` and file redirection all compare byte-equal with exit 0. The behaviour comes from CPython's shutdown flush after the single `print` at `Welocme.js:1`, and fixing it would mean adding error handling the specification excludes, so it is documented rather than coded away.

**Row 3 — the interpreter annotation.** The specification annotates the environment as providing Python 3.12.3; this host resolves `python3` to CPython 3.13.18 and also carries CPython 3.14.4 at `/usr/bin/python3.14`. No version is declared in the repository and the 27-byte source uses no version-gated construct, so both builds produce the identical 18 bytes and exit 0. The second build writes 297 bytes to stderr during site initialisation from a host package file before any user code runs; `python3.14 -S Welocme.js` is silent, and the same 297 bytes appear for `python3.14 -c pass`, so they are not output of this program. Recording the versions you verify on keeps the documentation honest.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|------|----------|----------|-------------|------------|--------|
| Extension-keyed tooling misreads the `.js` path as JavaScript and reformats, bundles or highlights it destructively | Technical | Medium | Medium | No formatter, bundler or linter is configured in the repository; keep the name as requested and keep such tools away from it | Open — accepted, the name is a requirement |
| No automated regression gate: a future edit to the statement is unguarded because the project ships no test suite or CI | Technical | Medium | Low | Run the two verification commands on any change; both are copy-pasteable from the Development Guide | Accepted — automated testing is excluded from scope |
| A consumer that closes stdout before the interpreter's final flush makes the process exit 120 with a `BrokenPipeError` message | Operational | Low | Medium | Documented edge case; reading the line with `head -1` or `head -c 18`, and redirecting to a file, are all verified clean | Open — accepted, the code remedy is out of scope |
| A full output device (`/dev/full`) makes the process exit 120 with an `OSError` message | Operational | Low | Low | None available inside the contract; monitor on the caller side | Open — accepted |
| Automation assumes an executable file and calls `./Welocme.js`, which exits 126 | Operational | Low | Medium | Always invoke the interpreter explicitly as `python3 Welocme.js`; the contract documents this | Accepted by design |
| Running under CPython 3.14.4 adds 297 bytes of host site-initialisation stderr before any user code | Integration | Low | Low | Run the `PATH` `python3` (3.13.18) or pass `-S`; the noise is not produced by this program | Open — host environment, outside the repository |
| A gate that compares the committed tree to a single-entry structure reports the pre-existing `README.md` as surplus | Integration | Low | Low | Record the structure decision (Section 5.2, row 1) so the expectation is explicit | Open |
| Credential, injection or supply-chain exposure | Security | None | None | No dependency, import, input, file, network, subprocess, credential or interpolation path exists; the absence is the control | Not applicable |

The forward-looking picture is narrow by construction: a single statement with no input, no dependency and no state has almost no failure surface, and everything above is either a documentation gap or a caller-side limit.

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (8.0h)" : 8
    "Remaining Work (1.0h)" : 1
```

| Remaining Work by Priority | Hours | Share of Remaining |
|----------------------------|-------|--------------------|
| High — repository-structure decision (AAP 0.7.1) | 0.5 | 50% |
| Low — usage-note decisions (AAP 0.6.1/0.1.1, 0.4.2) | 0.5 | 50% |
| **Total** | **1.0** | **100%** |

Requirement status: 23 of 24 tracked requirements met in full, 1 met in part, 0 not started. Nothing in the remaining work touches the delivered file — 8.0 of the project's 9.0 hours are complete and the program's contract is fully met at the delivered commit.

# 8. Summary & Recommendations

The project is **89% complete against its 9.0-hour scope — 8.0 hours delivered, 1.0 hour open** — and the delivered capability is whole: `Welocme.js` is a 27-byte Python 3 script at the repository root that prints `Welcome to Blitzy` and one newline to stdout, writes nothing to stderr and exits 0 when run as `python3 Welocme.js`. That contract was not assumed; it was executed against the file, byte-compared, and reproduced across 20 consecutive runs, three locale and encoding settings, an empty environment, two foreign working directories, an argument flood and two CPython builds, with the file's size, encoding, line endings, mode and digest unchanged afterwards.

The verification record behind that statement is 35 command-level checks, all passing: seven for the acceptance output contract, seven for artefact integrity, four for syntax and structure, two for the invocation contract, seven for determinism and environment independence, six for the eleven excluded artefact classes, and two for tree and side-effect integrity. Both project verification commands reproduce green at the delivered commit. What no check claims is equally clear: the project has no automated suite, so nothing guards a future edit automatically, and the early-closing-consumer and full-device behaviour was observed rather than asserted.

Two of the 24 tracked requirements remain open and neither concerns the program's behaviour. The tracked tree carries a 46-byte `README.md` stub that predates the delivery, so the documented single-entry structure is satisfied by the deliverable but not literally by the tree; and two facts belong in the usage notes rather than the code — that an early-closing consumer sees exit 120 from the interpreter's final flush, and which interpreter versions the contract was verified on. Closing both is a 1.0-hour exercise for a repository owner: a decision on the stub (0.5 h, High) and the usage note (0.5 h, Low).

The critical path to production is therefore one decision and one paragraph of documentation; there is no build step, dependency install, migration, service to provision, credential to supply or port to open, and a fresh clone runs correctly with nothing installed. Success metrics for the release are met: exact byte output, empty stderr, exit 0, deterministic behaviour across environments, and no scope creep against a specification that excludes manifests, tests, CI, containers, documentation artefacts, linters and security mechanisms. Production readiness is **READY** against the specification's own classification — a single-file proof-of-concept CLI whose entire contract is one line and an exit status — with the two documentation items above as the only follow-up.

# 9. Development Guide

## 9.1 System Prerequisites

- A Python 3 interpreter on `PATH`, invocable as `python3`. The contract was verified on CPython 3.13.18 (`/usr/local/bin/python3`) and CPython 3.14.4 (`/usr/bin/python3.14`); any Python 3 release works because the source uses no version-gated construct.
- `git`, to obtain the code. `bash` is needed only for the verification commands that use process substitution.
- Nothing else: no package manager, virtual environment, container runtime, database, message broker, service, port, environment variable or secret.

```bash
python3 --version        # observed: Python 3.13.18
```

## 9.2 Environment Setup and Dependency Installation

There is no setup step and nothing to install. The program imports nothing, so it has no third-party or standard-library dependency beyond the interpreter itself; creating a virtual environment, a `requirements.txt` or a lockfile would add artefacts the project deliberately does not have.

```bash
git clone <repository-url> welocme && cd welocme
ls -A                    # observed: .git  README.md  Welocme.js
```

## 9.3 Run Sequence

Run from the repository root, handing the file to the interpreter explicitly — the file has no shebang and no execute bit by design, so it cannot be run as `./Welocme.js`.

```bash
python3 Welocme.js
```

Expected output, character for character, with exit status 0:

```text
Welcome to Blitzy
```

## 9.4 Verification Steps

```bash
# Byte-level rendering: 18 bytes, one trailing newline
python3 Welocme.js | od -c
# 0000000   W   e   l   o   c   m   e       t   o       B   l   i   t   z
# 0000020   y  \n
# 0000022

# Stream separation and byte comparison
python3 Welocme.js > out.txt 2> err.txt
wc -c out.txt err.txt                 # observed: 18 and 0
cmp out.txt <(printf 'Welcome to Blitzy\n') && echo "bytes exact"

# Per-change check: exit status, exact stdout, empty stderr
python3 -c 'import subprocess,sys; p=subprocess.run([sys.executable,"Welocme.js"],capture_output=True); assert p.returncode==0 and p.stdout==b"Welcome to Blitzy\n" and p.stderr==b"", (p.returncode,p.stdout,p.stderr); print("PASS per-change")'

# Whole-package gate: syntax plus exact output
python3 -c 'import ast,sys; [ast.parse(open(p, encoding="utf-8").read(), p) for p in sys.argv[1:]]' Welocme.js && python3 Welocme.js | cmp <(printf 'Welcome to Blitzy\n') - && echo GATE-PASS

rm -f out.txt err.txt                 # leave the tree clean
```

Warnings treated as errors, and execution without site packages, both stay clean:

```bash
python3 -W error Welocme.js; echo "exit=$?"   # exit=0, empty stderr
python3 -S Welocme.js;        echo "exit=$?"   # exit=0, empty stderr
```

## 9.5 Example Usage

```bash
# Capture the line in a shell variable (no trailing newline)
greeting=$(python3 Welocme.js); echo "[$greeting]"     # [Welcome to Blitzy]

# Use it in a pipeline that reads the whole line
python3 Welocme.js | head -1
python3 Welocme.js | grep -cFx 'Welcome to Blitzy'     # 1

# Write it to a file
python3 Welocme.js > welcome.txt && cat -A welcome.txt # Welcome to Blitzy$
```

## 9.6 Troubleshooting

- **`bash: ./Welocme.js: Permission denied` (exit 126)** — expected. The file has no shebang and mode 0644; invoke `python3 Welocme.js` instead of the path itself.
- **Exit 120 with `Exception ignored on flushing sys.stdout: BrokenPipeError`** — the downstream consumer closed the pipe before the interpreter's final flush, e.g. `python3 Welocme.js | true`. Read the line (`| head -1`, `| head -c 18`, `| cat`) or redirect to a file instead; both were verified byte-exact with exit 0.
- **Exit 120 with `OSError: [Errno 28] No space left on device`** — stdout was redirected to a full device such as `/dev/full`. Point stdout at a writable target.
- **297 bytes of `distutils-precedence.pth … No module named '_distutils_hack'` on stderr** — host package noise from an interpreter's site initialisation before any user code, seen on CPython 3.14.4 and reproducible with `python3.14 -c pass`. Use the `PATH` `python3`, or pass `-S` to suppress site processing; stdout and the exit status are unaffected either way.
- **An editor, formatter or syntax highlighter treats the file as JavaScript** — the `.js` name is part of the requirement while the body is Python, so extension-keyed tools misread it. Do not rename the file or add a twin; exclude it from such tools.
- **`python3: command not found`** — install any Python 3 build and ensure it is on `PATH`; nothing else is needed.
- **Unexpected extra output line** — check that nothing was added to the file: it must remain exactly `print("Welcome to Blitzy")` followed by one newline, 27 bytes, and the two verification commands above are the quickest way to confirm it.

# 10. Appendices

## A. Command Reference

| Purpose | Command |
|---------|---------|
| Run the program | `python3 Welocme.js` |
| Inspect output bytes | `python3 Welocme.js \| od -c` |
| Compare output byte for byte | `python3 Welocme.js \| cmp <(printf 'Welcome to Blitzy\n') -` |
| Capture streams separately | `python3 Welocme.js > out.txt 2> err.txt` |
| Per-change check (exit, stdout, stderr) | `python3 -c 'import subprocess,sys; p=subprocess.run([sys.executable,"Welocme.js"],capture_output=True); assert p.returncode==0 and p.stdout==b"Welcome to Blitzy\n" and p.stderr==b"", (p.returncode,p.stdout,p.stderr); print("PASS per-change")'` |
| Whole-package gate (syntax plus output) | `python3 -c 'import ast,sys; [ast.parse(open(p, encoding="utf-8").read(), p) for p in sys.argv[1:]]' Welocme.js && python3 Welocme.js \| cmp <(printf 'Welcome to Blitzy\n') - && echo GATE-PASS` |
| Syntax check only | `python3 -c 'import ast; ast.parse(open("Welocme.js", encoding="utf-8").read(), "Welocme.js"); print("syntax OK")'` |
| Warnings as errors | `python3 -W error Welocme.js` |
| Skip site packages | `python3 -S Welocme.js` |
| Inspect the file | `wc -c -l Welocme.js; file Welocme.js; stat -c '%A %a %s' Welocme.js; sha256sum Welocme.js` |
| Confirm repository state | `git ls-files; git status --porcelain -uall; git diff --name-status 91b7346..HEAD` |

## B. Port Reference

No port is bound, listened on or contacted. The program's only channel is standard output, consumed by whichever terminal, file or pipeline runs the command.

## C. Key File Locations

| Path | Role |
|------|------|
| `Welocme.js` | The entire deliverable: 27-byte Python 3 source, one `print` call, at the repository root |
| `README.md` | 46-byte, two-line repository stub that predates the deliverable; untouched, not part of the program |

## D. Technology Versions

| Component | Version observed | Note |
|-----------|------------------|------|
| CPython (`python3` on `PATH`) | 3.13.18 | `/usr/local/bin/python3`; the interpreter the contract was verified on |
| CPython (second build) | 3.14.4 | `/usr/bin/python3.14`; byte-identical output and exit 0, `-S` recommended to suppress host site-init noise |
| Python language level | Python 3, unpinned | No version-gated construct in the source; nothing declared in the repository |
| Git | Any recent release | Used only to obtain the code and inspect the tree |

## E. Environment Variable Reference

The program reads no environment variable and requires none. The following were varied only to prove independence, and each produced identical bytes:

| Variable | Value exercised | Effect on this program |
|----------|-----------------|------------------------|
| `LC_ALL` | `C`, `C.UTF-8` | None — output byte-identical |
| `PYTHONIOENCODING` | `ascii` | None — no encoding error, confirming pure-ASCII output |
| `PYTHONUTF8` | `0`, `1` | None |
| `PYTHONPATH` | `/nonexistent` | None — no import is resolvable or needed |

`env -i python3 Welocme.js` also produces the exact output; note that with `PATH` unset the shell may resolve a different interpreter build.

## F. Developer Tools Guide

There is no build tool, test framework, linter, formatter, type checker or hook, and none should be added: the project's verification is the two commands in Appendix A, run from the repository root. A shell with process substitution (`bash`) supports the `cmp <(...)` form; on a shell without it, write the expected line to a file and compare with `cmp` against that file. Read-only checks (`ast.parse`, `compile`) write no bytecode, so they leave the tree clean.

## G. Glossary

- **stdout / stderr** — the two output streams; this program writes 18 bytes to stdout and nothing to stderr.
- **Exit status** — the integer a process returns; 0 for success, 126 for a non-executable file, 120 when the interpreter fails to flush stdout at shutdown.
- **BOM** — byte-order mark; the source must not start with one (`ef bb bf`).
- **LF** — line feed (0x0a), the only line ending the source uses.
- **Byte comparison** — comparing output exactly against the expected payload with `cmp`, rather than by eye.
- **PEP 8 call form** — `print(...)` with no space before the parenthesis and no padding inside it.
- **Shebang** — a `#!` first line that lets a file run directly; deliberately absent here.
- **Execute bit** — the filesystem permission that allows direct execution; deliberately absent (mode 0644).
- **Interpreter flush** — CPython writing buffered stdout at shutdown; the source of the exit-120 behaviour described in Section 5.2.

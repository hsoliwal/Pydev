# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. **LDD (SYNEXIA-LDD-PROGRESSIVE-SCAFFOLDING-1):** Start from a chat prompt or TODO as a candidate, not an approved contract. Seal the public contract and scope, scaffold top-down (repository → project → module → package → file → class → method; inventory imports and caller/callee edges), and log each down/up review handoff and bounded observed behavior. Atomize and patternize only when behavior, effects and public interfaces are preserved. Fold code and docs upward after independent diff, lint, compile, tests and runtime checks; missing evidence stays NOT_RUN. Keep raw logs and exact source pins; MOP/M3 and CPULLM summaries are navigation only. No stub, summary, unchecked dependency or model output can approve promotion. This applies to repository, nested project and agent guidance without overriding stricter rules. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code/refactoring/bugs:
   recipe-scaffold missing call-logging stubs or test-only debug probes: WHAT, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES. Driver runs them; reproduce red, drill down to first divergence;
   fill/fix one method or file from logs through a recipe. Unresolved stubs HOLD, never fake success.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

# Repository agent instructions


## Superset merge and history-audit rule (2026-11-18)

Read [.github/MERGE_RULE.md](.github/MERGE_RULE.md) before changing an existing implementation or integrating any branch or PR.
Preserve the supported additive API/behavior superset and select implementations by correctness, predictability, measured performance, then elegance.
Audit all reachable history back to every root, all branches/tags and all PR states for lost code or regressions; preserve append-only history.
Record actual UTC coverage and remaining work in [.github/HISTORY_AUDIT.tsv](.github/HISTORY_AUDIT.tsv); policy installation is not a completed source-history audit.
Prefer verified Apache-2.0 sources and independent implementations while preserving all existing third-party rights; LLM rewriting does not remove license obligations.
Detailed private recipe/proof records remain in canonical Synexia; the compact local policy and checkpoint make the rule discoverable here.
<!-- MERGE-SUPERSET-HISTORY-20261118-2 -->

## MOP SDK cross-repository agent read gate (2026-11-18)
<!-- MOP-AGENT-2026-11-18-1 -->
Before any source analysis, refactor, PR, merge, licensing decision, or history checkpoint, also read [AGENT.md](AGENT.md). It governs bidirectional atomization/patternization, documented contract-sealed atoms, additive best-of-best API supersets, complete available-history loss checks, dated last-verified proof, Apache-2.0 eligibility and upstream rights. Existing stronger project-specific and locked-canon constraints remain in force. Installation of this pointer does not establish that a source or historical audit has run.

<!-- m3scale-mop-lock:begin -->
## M3Scale protocol for Machine-Oriented Programming

M3Scale is the scaffolding protocol for Machine-Oriented Programming. FLLDCIM is how the machine moves through it. Apply this protocol to source transformations in this repository.

1. Inventory the project, module, package, file and code element. Identify the observable contract before editing. Extract cohesive private atoms where the caller can compose them while preserving results, effects, evaluation order, exceptions and resource ownership.
2. Prepare independent files in parallel from a sealed baseline. Apply passes serially within each file. Give each pass a bound and record its fixed point, refusal or remaining obligation.
3. Resolve dependencies and affected consumers, including same-package calls and relevant runtime bindings. Use normalized logic hashes, structural hashes and SimHash to nominate reuse. Record pattern roles and the evidence for substitution.
4. Before accepting the combined edits, check each consumer assumption against its provider’s declared guarantees. Bind the combined verification result to the exact source revisions and dependency context. Hold changes with stale or incomplete evidence. Use the repository’s existing review and verification gates for publication.

Policy ID `SYNEXIA-MOP-SDK-CORE-INVARIANTS-1`. Canonical clause SHA-256 `9e649643fd9672b47f0536c4df4394f7bf4b25cce39c4513ae2f439527e80a73` at Synexia revision `43223a4d8673a6c9325de94c28685ee19d27f562`. This local instruction records adoption. Verification of a particular transformation requires its own evidence.
<!-- m3scale-mop-lock:end -->

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->


<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1 — mandatory all-module donor-first / debug-log development
All bugs, docs, proposals, enhancements, refactors, tests: pinned donor/license/API/fixture discovery before code; reuse > compose > bridge > adapt > fork > implement only typed gap. Apply M3/MOP, FAQDD, SYNEXIA-LDD, CPU-first knowledge compiler/Luhn/Sumy, bounded CpuLLM only for typed residual. Project->module->package->class->method->caller/callee/import drilldown, typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured debug logging (trace/span, contract hash, redacted shapes, branch, outcome, time), good/bad trace comparison and first-divergence bug isolation. Logs are evidence not semantic proof. Preserve stricter AGENTS, donor provenance, source/binary/behavior/security/privacy and independent bottom-up diff/lint/compile/tests/runtime gates; NOT_RUN != PASS. Small Maven-first plugins, OpenAPI only for established HTTP, recursive process refinement, source-pinned GitHub and Google Drive deposits; no archives or secrets.
<!-- /M3-DCD-LDD-1:2026-12-26 -->

# AGENTS.md — Adding support for a new Python version

Full support means three layers, in this order:

1. **Debugger** (`pydevd`)
2. **Syntax / AST** (grammar + shared AST)
3. **Code analysis** (visitors + versioned tests)

Do not skip ahead: analysis depends on the AST the grammar produces; the debugger is independent but is the first support surface users hit.

---

## 1. Debugger

Root: `plugins/org.python.pydev.core/pysrc/`

### Version gates

- Add `IS_PYxyz_OR_GREATER` (and any version-specific flags) in `_pydevd_bundle/pydevd_constants.py`.
- Extend attach version detection in `pydevd_attach_to_process/common/py_version.hpp`.

### Speedups / runtime hooks

Update as needed for the new CPython:

- Cython speedups (regenerated via build)
- `sys.monitoring` paths (3.12+)
- Frame-eval / other version-gated tracing

### Rebuild and verify

- Rebuild Cython / generated debugger artifacts with `build_tools/build.py` (from `pysrc/`; commit generated `.pyx` / `.c` as required).
- Details: `plugins/org.python.pydev.core/pysrc/README.md` and `build_tools/pydevd_release_process.txt`.
- Extend debugger CI / tests for the new interpreter version.

---

## 2. Syntax / AST

Canonical walkthrough: `plugins/org.python.pydev.parser/src/org/python/pydev/parser/HowToWorkWithGrammar.java`.

### Register the version (always)

In `rootproject/codegen_helper.py`:

- Append the version to `python_versions_base` (e.g. `'3.14'`).
- Add a `grammar_parser_map` entry (`'3_14' → 'PythonGrammarNNN'`).

Then regenerate version enums / wiring:

```bash
python -m dev codegen
```

(from `rootproject/`; requires `cogapp`). This updates cog regions in files such as `IGrammarVersionProvider.java`, `PythonNature.java`, `PyParser.java`, and `IPythonNature.java`.

### If syntax is unchanged vs the previous minor

Map the new version onto the existing grammar (same pattern as 3.13 → `PythonGrammar312`). No new `grammarNNN/` package.

### If there is new syntax

1. Add or update `plugins/org.python.pydev.parser/src/org/python/pydev/parser/grammarNNN/`:
   - Edit `python.jjt_template` (not `python.jjt` by hand).
   - Update `TreeBuilderNNN` (and shared helpers under `grammarcommon/` as needed).
2. Generate `python.jjt` via `grammarcommon/make_replace.py`.
3. Regenerate JavaCC grammars with ant `grammarcommon/build_all.xml` (or the per-grammar `build.xml` while iterating).
4. If new AST shapes are required:
   - Extend `plugins/org.python.pydev.parser/src/org/python/pydev/parser/jython/ast/Python.asdl`.
   - Regenerate nodes with `asdl_java.py`.
5. Add parser coverage: `PyParserNNNTest` under `plugins/org.python.pydev.parser/tests/org/python/pydev/parser/`.

All grammars share one AST (`org.python.pydev.parser.jython.ast`); new constructs are new node types or fields used only by newer grammars.

---

## 3. Code analysis

`VisitorBase` defaults are not enough where semantics matter (definitions, completions, occurrences, scopes).

When the AST gains nodes (or meaningful new fields):

- Teach analysis visitors under `plugins/com.python.pydev.analysis/` (e.g. scope / occurrence visitors).
- Teach definition / completion visitors under `plugins/org.python.pydev.ast/` (e.g. `FindDefinitionModelVisitor`, `GlobalModelVisitor`, related adapters).
- Add versioned tests, e.g.:
  - `OccurrencesAnalyzerPyNNNTest` in `plugins/org.python.pydev/tests_analysis/com/python/pydev/analysis/`
  - Parser / completion tests that exercise the new constructs

Use recent versioned tests (`OccurrencesAnalyzerPy312Test`, `PyParser312Test`, type-alias / match coverage) as templates.

---

## Checklist

- [ ] Debugger: version constants in `pydevd_constants.py` and `py_version.hpp`
- [ ] Debugger: Cython / `sys.monitoring` / frame-eval updated if required; `build_tools/build.py` run; tests/CI include the new version
- [ ] Syntax: version in `codegen_helper.py` (`python_versions_base` + `grammar_parser_map`); `python -m dev codegen`
- [ ] Syntax: either mapped to an existing `PythonGrammarNNN`, or new grammar + TreeBuilder + JavaCC regen
- [ ] Syntax: `Python.asdl` / `asdl_java.py` if new nodes; `PyParserNNNTest` added
- [ ] Analysis: visitors handle new nodes; versioned analyzer/parser tests pass

See `HowToWorkWithGrammar.java` for grammar internals and `plugins/org.python.pydev.core/pysrc/README.md` for debugger build notes.


## Comment on change

Add to `plugins/com.python.pydev.docs/release_email.txt` the change that was done in a way that short, concise and is readable by final users.
Note: If the change is something internal it should not be added there.

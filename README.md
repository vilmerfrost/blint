# blint v2.8.0

## Quick start for agents

Start with `blint check --repo . --pack all --format json`. Use `blint --version` to check the installed build and `blint check --help` for syntax. In managed repositories follow the local runner and approval rules. In other repositories, run the CLI directly. A missing command exits 2.

Use `blint review --base HEAD --format json` for working changes. Exit 0 means clean, 1 means active findings or failed checks, and 2 means invalid input or options.

Shell checks borrow each line and move words into the rule scanner. Quoted text, tabs and line numbering retain their original meaning.

Shell lint distinguishes pathname expansion from conditional regexes, case labels, loop lists, arithmetic, quoted scripts and parameter patterns. UNQUOTED_GLOB follows quotes and heredocs across lines. If a script ends inside one, each line is judged alone so no glob is hidden. Review reports removed tests when replacements fall short. Text groups findings by severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`), showing `[RULE] file:line (symbol) — explanation. Fix: ...` followed by `Explore deeper:` follow-up commands (`follow_ups[]` in JSON and `--handle`). Cache keys use v14 to invalidate results from before the tests pack. Recheck link targets and compiler advice outside the file cache. Use `# blint-ok: GNU host required` on eligible lines. CRITICAL findings always remain visible.

Review a Git change before running CI, or lint a checkout with eleven polyglot
rule packs (`vue`, `ts`, `python`, `blood`, `docs`, `contracts`, `tests`, `subprocess`, `secrets`, `shell-portable`, `fail-open`). The implementation and tests use Blood 0.0.28 throughout, with
0% Python. Source under review is treated as data.

## Local telemetry

The CLI uses [btelemetry 0.4.0](https://github.com/vilmerfrost/btelemetry/tree/550f76d80d85b262344aac10eccbf5ebeb0be5d8).
Source builds need a C11 compiler for its peak RSS shim. The dependency has
`.Clock`, `.Env`, `.Fs` and FFI access. Each invocation logs a timestamp,
the tool and a known command name, the project basename, elapsed time, peak RSS,
stdout bytes, estimated tokens and exit code. It omits arguments, full paths and
output content.

Run `bloodtools stats --tool blint` to read the local log. It defaults to
`$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or `~/.cache/bloodtools/telemetry.jsonl`.
Set `BLOODTOOLS_TELEMETRY_FILE` to a dedicated file in a trusted directory.
Project names can be sensitive. Set `BLOODTOOLS_TELEMETRY=0` or
`BLOODTOOLS_NO_TELEMETRY=1` to skip recording.

## Build

Install Blood 0.0.28 and a C11 compiler. `package.lock` pins [`bsafe`](https://github.com/vilmerfrost/bsafe) and Blood supplies the `regex` and `toml` packages:

```sh
blood check
blood build --release -o ./blint
```

Git supplies working-tree diffs. The secrets pack reads regular Git indexes
(versions 2–4) in process with [bgit 2.8.0](https://github.com/vilmerfrost/bgit/tree/5bd05a81d94407029a793f73423efec0121b298a).
It falls back to Git for conflicts, missing or unsupported indexes, linked
worktrees and Git directory, worktree or index overrides. The torture suite
uses stock Git at `/usr/bin/git` and the POSIX `mkfifo` utility.

## Run

```sh
./blint review --repo . --base main --format json
./blint review --repo . --diff changes.patch --format sarif
./blint check --repo . --config blint.toml --pack all --format text
./blint check --pack subprocess
```

Check, review and fix default to the current directory and text output. Relative
patch and configuration paths resolve under `--repo`. Absolute operands
select an explicit input directory. Use either `--diff` or `--base`.
Use `-h` or `--help` anywhere after a command. Invalid options name the
flag and the expected input on stderr. Patch files and `--diff -` both
replace invalid UTF-8 bytes with the replacement character.

With no patch or explicit base, review uses HEAD for staged or unstaged
edits under `--repo` and on the default branch. Edits outside that directory
do not affect the choice. On a feature branch with a clean directory, review takes the
first available merge base with a different upstream, `origin/HEAD`,
`main` or `master`, falling back to HEAD. Use `--base HEAD` to check only
working changes. New untracked files need `check`. A subdirectory
`--repo` scopes Git review to that directory. Paths are relative to it.
Text and JSON report the resolved commit (`base`, or `patch` for detached
input) and the number of diff entries (`files_reviewed`), including skips.
Git review reads `blint.toml` and relative `--config` paths from the same
resolved base commit. If the default file is absent there, or you supply a
detached `--diff`, the built-in defaults apply. An explicit absolute config
or an explicit config for a detached patch comes from disk. Use a trusted
file for those overrides. Review always checks added lines and fenced paths
for credentials, even when path filters exclude them.

Exit 0 means no active findings. Exit 1 means findings or a failed torture
check. Exit 2 means invalid arguments, configuration, diff or an input error.
During check, files over 8 MiB produce a warning and are skipped. Warnings
appear in text, JSON `warnings` and SARIF run properties. They do not change
the exit code. Other refused source reads produce UNSAFE_INPUT findings.

### Read a large report

Text and JSON show up to 25 details. A longer report includes exact totals by
rule and the five files with the most active findings. The exit code always
covers every active finding, including results hidden by a filter or page.

```sh
blint check --repo . --compact
blint rules --pack blood
blint check --pack blood --rule BLOOD_FN_LINES --limit 10 --cursor 0 --json
blint review --base HEAD --all --json
```

Use `--compact` for totals alone. Use `--limit N` with the zero-based
`--cursor` offset from `next_cursor`. Keep the same filters and inputs.
Pages include edit ranges first, then findings, suppressions and warnings.
`--all` returns the full report. SARIF defaults to the full report.
`--json` is shorthand for `--format json`. Read `total` for matching active
findings, `active_total` for all active findings, and `truncated` before
assuming the arrays are complete. `by_rule`, `top_files`, `warning_count`,
`edit_count` and `counts` describe the whole selection.

`coverage` uses bsafe ScopeCoverage. It counts scanned files, excluded
entries (a pruned directory counts once) and omitted inputs such as binary
or oversized files. Review counts diff entries. `partial_reason` explains
skips. Pagination only changes the display. `elapsed_ms` measures the scan,
and `rule_coverage` lists the rules used. Without a baseline, findings count
as `new`. For pack reviews, a matching prior fingerprint on an edited line
is `pre_existing`, and a retained one is `unchanged`. Compiler findings use
diff locations. Added lines count as new, other lines of changed files as
pre-existing, and files outside the diff as unchanged. These are location
estimates. All active findings still fail the run. `suppressed` counts
waived findings separately.

Use `--handle` with check or review for a single bsafe Check envelope.
Decode the trimmed line with `bsafe.handle.decode_envelope`, then decode
`env.payload_json` with `std.json.decode<HandleReport>`. The envelope and
payload share the full `ok` verdict, even when filters hide all findings.
Home paths are scrubbed. The repository ID hashes the resolved directory.
The tree ID hashes the selected inputs for check or the base and patch
for review. It is specific to the scan. Use `--limit` or `--compact` for
a smaller receipt. The envelope limit is 8 MiB.

Plain `--json` uses a `by_rule` object. Handles use `rule_counts`, sorted
by rule name. Each entry holds the active count after rule filtering and
before pagination. Putting names such as `SECRET_IN_DIFF` in values keeps
the counts numeric under bsafe redaction.

```blood
@derive(std.Json)
struct RuleCount { rule: str, count: u64 }

@derive(std.Json)
struct HandleReport {
    ok: bool, findings: Vec<Finding>, suppressed: Vec<Finding>, warnings: Vec<str>,
    base: str, files_reviewed: u64, coverage: bsafe.coverage.ScopeCoverage,
    elapsed_ms: u64, rule_coverage: Vec<str>, edits: Vec<Edit>,
    active_total: u64, total: u64, warning_count: u64, edit_count: u64, counts: Split,
    rule_counts: Vec<RuleCount>, top_files: Vec<FileCount>,
    @std.Json(omit_empty) follow_ups: Vec<str> = [],
    truncated: bool, next_cursor: Option<str>,
}
```

[Finding, Edit, Split and FileCount](src/report.blood) use the same fields
as the plain JSON page (including exact `symbol` on findings and `follow_ups[]` for progressive drill-down). See [the handle encoder](src/shared.blood).

```sh
blint review --base main --pack vue,ts,python --json
blint review --base main --pack blood --json
blint review --base main --pack docs --json
blint review --base main --pack blood,docs --pack contracts --handle
blint check --repo . --pack contracts --handle
blint check --repo . --pack tests --json
blint explain tests/zero-assertion
```

### Review before a merge

Check `findings[].rule` in JSON to block on SIGNATURE_BREAK. The text format
gives one line per displayed issue. SARIF 2.1.0 uses the same IDs in `ruleId`, paths
as percent-encoded artifact URIs, and stable `partialFingerprints`.
A newline becomes `%0A` in SARIF. A literal `%0A` becomes `%250A`.
JSON retains redacted paths with standard JSON escaping.

| Rule | Signal |
| --- | --- |
| SIGNATURE_BREAK | A public definition disappears or accepts fewer call shapes (private Vue `<script setup>` helpers are ignored unless exposed via `defineExpose`) |
| PR_API_ROUTE_DRIFT | A backend API route was removed or renamed while frontend/client code in the repo still calls it |
| PR_VUE_PROP_CONTRACT | A Vue parent template passes a removed prop/emit or omits a newly required prop from a changed child component |
| PR_DANGLING_EXPORT_REF | A removed or renamed exported symbol is still imported from that module elsewhere in the repo |
| PR_DOC_FLAG_DRIFT | A CLI `--flag` removed in code is still documented in Markdown docs |
| GUTTED_TEST | A test disappears without adequate replacement, loses its checks or becomes empty |
| REMOVED_ASSERTION | A function or file has fewer assertions |
| SILENT_EXCEPTION | A new silent handler or ignored critical shell check |
| PARSE_ERROR | The changed Python source cannot be parsed or the JS/TS scanner rejects it |
| SECRET_IN_DIFF | A credential in an added line or a fenced file in a change |

Review accepts a rename or split within a file when there are at least as
many new tests as removed tests and each new test has a real assertion.
The new tests together must retain at least as many assertions as the
removed tests. The file total must also hold. Extra checks in an existing
test cannot make up the difference. Review still checks matched tests
individually. These counts cannot prove that the same behavior is covered.

For JS/TS, review recognizes direct `it` and `test` calls with literal labels
and inline arrow or function callbacks, including TypeScript return types.
It hashes labels in findings. The scanner distinguishes JSX closing tags,
regular expressions inside template substitutions and nested object
literals in Vue bindings.
Empty callbacks, `assert(true)` and `expect(true).toBe(true)` do not supply
replacement checks.

The shared Python 3.12 lexer and AST handle scopes, annotations, defaults,
positional and keyword-only arguments, and asynchronous definitions.
Python review strips a leading UTF-8 BOM and normalizes CRLF after hunk
matching. Long `elif` and conditional expression chains parse iteratively.
The operator budget covers unary operators, power, `not` and `lambda`.
Dictionary separators do not consume it. Review pairs repeated definitions
by scope and decorator kind, matching identical signatures first and then
pairing the rest in order. It reads common top-level and exported JavaScript
and TypeScript functions and arrows, assertions and empty catches. The JS/TS
scanner checks delimiters and literals but does not validate the full grammar.
For Vue single-file components, review scans script blocks and directive
expressions separately. Static attributes and bindings can wrap across lines.
Findings use the original file's line numbers for both LF and CRLF.
It compares declarations without resolving every caller. It reverses
matching hunks against a pinned working file when possible.
A detached patch falls back to hunk context. Short
fragments can miss changes outside the hunk or produce PARSE_ERROR if
the changed fragment cannot stand alone. Binary bodies are skipped.
Truncated hunks fail with exit 2. These checks are heuristics. Keep the
project's own tests in the merge process.

### Configure check

The optional root `blint.toml` defaults to all packs and all paths.
`--pack` overrides the pack list for one invocation. Check, review and fix accept repeated flags and comma-separated lists of the packs below.
An explicit list scopes review to those packs and the mandatory change credential scan.
Omit the flag or include `all` for signature, lost-test and silent-handler comparisons.
Review compares matching checkout text with reconstructed base text. Detached
patches use the supplied hunks when checkout context differs. The path and severity
settings also apply to review, except for credential exclusions. Unknown keys, packs and severities fail.

```toml
packs = ["subprocess", "secrets", "shell-portable", "fail-open", "blood", "docs", "contracts", "tests"]
max_fn_lines = 450
include = ["**/*.py", "**/*.sh", "tools/**"]
exclude = ["vendor/**", "**/generated/**"]

[severity]
MISSING_TIMEOUT = "HIGH"
UNQUOTED_GLOB = "LOW"
```

Globs match whole repo-relative paths. A single star or question mark
stays within a segment. A double star crosses directories. Exclusion wins.
Recursive exclusions such as `vendor/**` prune whole directories during check.
The walker skips Git metadata, Blood build files, virtual environments,
node_modules, bytecode directories, .blint-cache and symbolic links to
directories proven to be inside the repository.

| Pack | Checks |
| --- | --- |
| vue | VUE_ICON_BUTTON_A11Y (icon-only buttons/links missing accessible labels), VUE_V_FOR_KEY, VUE_V_IF_WITH_V_FOR, VUE_PROP_MUTATION |
| ts | TS_UNJUSTIFIED_ANY (`: any`, `as any`, `@ts-ignore` without reason), TS_DEBUG_LEFTOVER (`console.log`/`debugger`), TS_UNUSED_IMPORT (Vue template-aware), TS_BROKEN_LINK (preserves `/src/...` preview paths) |
| python | PY_MUTABLE_DEFAULT, PY_BARE_EXCEPT, PY_GENERIC_ERROR, PY_DIRECT_CLOCK, which follows import aliases such as `from time import time as now` (plus silent-exception and vacuous-test checks when run standalone) |
| blood | BLOOD_FN_LINES, BLOOD_HOST, BLOOD_STAT, BLOOD_SILENT_CATCH, TRAILING_WHITESPACE, CRLF, FINAL_NEWLINE and BLOOD_COMPILER |
| contracts | ROUTE_FRESHNESS_CONTRACT and VACUOUS_PRECONDITION_ASSERT |
| tests | `tests/zero-assertion`, `tests/tautological-assert` and `tests/mock-mirror` for weak tests in Python, JS/TS and Blood |
| docs | DOC_LINK for missing targets, DOC_COUNT for conflicting totals and DOC_FLAG for undeclared flags |
| subprocess | SHELL_TRUE, FORMATTED_COMMAND and MISSING_TIMEOUT on recognized Python calls, including imports with aliases |
| secrets | HARDCODED_SECRET for credential literals and token shapes, SECRET_FILE for fenced Git index paths and SECRET_REFERENCE for named file references |
| shell-portable | SED_IN_PLACE, READLINK_F, UNQUOTED_GLOB and ERREXIT for set -e without pipefail on that line |
| fail-open | SILENT_EXCEPTION for discarded exceptions and IGNORED_EXIT for discarded subprocess status or critical checks followed by `\|\| true` |

Run `blint explain <RULE>` (or `blint explain <RULE> --json`) for why any rule matters, bad/good examples, false-positive guardrails, and fix guidance.

### Mechanical auto-fix (`check --fix`, `review --fix`, `fix`)

`blint check --fix`, `blint fix`, and `blint review --fix` (each supporting `--dry-run`) apply unambiguous, byte-verified atomic fixes:
- **Blood (`blood`):** trailing whitespace, CRLF, and missing final newline outside string literals.
- **TypeScript/JS/Vue (`ts`):** standalone `debugger;` statements (never class fields, including after bare-CR comments, and never when deletion would promote a `"use strict";` or other directive-prologue string literal to the start of a script or block) and literal-only `console.log`/`console.debug` calls (strings, template literals without `${...}`, numbers, `true`/`false`/`null`, literal-only arrays/objects, and zero-arg calls; never auto-deleting identifiers, getters, member accesses, or calls; guarding local, imported, re-exported, `eval`, and `globalThis` `console` mutations plus shadowed `console`, including reopened `namespace` exports, within resolved project modules, and keeping every `console` call when the file or a resolved module imports `node:console`, a package `#subpath`, or an external package that could patch the global console; other Node built-ins except `vm`, `module` and `inspector`, known UI frameworks such as `vue` and `react`, asset files and `import type` do not block the fix), plus safe single-line import cleanup: binding-aware unused import detection (excluding `.prop`/`?.prop` accesses, non-shorthand `{ key: value }` literal keys, and parameter-shadowed function/arrow/catch bodies while honoring `@jsx`/`@jsxFrag` factory pragmas and preserving all value imports in modules with direct `eval(...)`), partial named-import pruning (preserving Unicode and `\uXXXX`/`\u{...}` identifiers intact), removing unused top-level `import type ...` statements (replacing the last top-level module marker in a `.ts`/`.tsx`/`.mts`/`.cts` file with `export {};` rather than converting a module into a script), rewriting whole-statement unused JS value imports to bare side-effect imports, and leaving all-inline-type (`import { type T }`), phase-modified (`import defer`/`import source`), and whole-statement unused TypeScript value imports untouched as diagnostics so both `--verbatimModuleSyntax` modes preserve exact runtime behavior.
- **Markdown (`docs`):** trailing whitespace, CRLF, and missing final newline outside fenced code blocks.

### Route and test contracts

`ROUTE_FRESHNESS_CONTRACT` looks for GET handlers on `app` or `router`
in Python decorators and inline JS/TS callbacks. It follows stacked
Python decorators and the final inline Express handler after middleware.
A response that reads mutable state directly or through a local variable
needs a freshness policy. This includes annotated assignments such as
`orders: list = db.query()` and `const orders: Order[] = await db.query()`.
Set `Cache-Control: no-store`, supply an ETag or declare the
freshness in code. The scanner accepts response models and no-cache
dependencies. It skips health, version, metrics and static routes.
Comments and unrelated string literals cannot supply the policy.

`VACUOUS_PRECONDITION_ASSERT` checks Python test functions, JS/TS
`it` and `test` callbacks, and Blood test blocks. It flags unconditional
early exits, trivial self-comparisons and tests whose only checks can
be skipped by an empty loop or a false condition. Assert that the input
is nonempty before iterating, or check each branch. A setup-only
`if/else` cannot guard a later loop or early return. An empty branch
or `else: pass` leaves a path unchecked. Nonempty literal tuples, lists,
sets, dicts, positive `range(...)` / Blood ranges, wrapper calls (`enumerate`,
`sorted`, etc.), and variables guarded by `assert` or `if not x: raise/fail`
are statically recognized as non-empty and stay clean.
Both rules use lexical evidence. They cannot infer an external middleware
policy or prove arbitrary control flow.

### Weak tests

The `tests` pack reads `test_*.py`, `*_test.py`, `*.test.*`, `*.spec.*` and
Blood `test "..."` blocks. It looks for tests that pass even when the code
under test is wrong. Run `blint check --repo . --pack tests --json`.

| Rule | Severity | Reports |
| --- | --- | --- |
| `tests/zero-assertion` | MEDIUM | A test that runs code and has no assertion, expected exception, snapshot or helper that checks |
| `tests/tautological-assert` | HIGH | An assertion that is always true, such as `assert True`, `expect(1).toBe(1)` or `assert x == x` |
| `tests/mock-mirror` | MEDIUM | A Python or JS/TS test that only checks the canned value or the single call of its own mock |

The pack prefers silence to a false report:

- A call to an imported test helper or an inherited `self` method counts as a
  check, because it can assert in another file. So does a call whose name contains
  `assert` or starts with a word such as `expect`, `check` or `verify`.
- Skipped, todo and expected-failure tests are clean. Titles and comments that say
  the test only checks for no crash are clean.
- `x == x` is clean in a test about equality, hashing or NaN, and when the
  test also compares `x` with something else.
- A mock whose origin is unclear, a check on call arguments, a check that a
  mock was not called and a callback mock are clean when real code runs.
- Blood has no mock library, so `tests/mock-mirror` does not apply to it.
- When `VACUOUS_PRECONDITION_ASSERT` already reports a line, the pack does not
  report the same line again.

Review reports only weak tests that the change adds. To keep a deliberate smoke
test, put `# blint-ok: <reason>` (`// blint-ok: <reason>` in JS/TS) on the
reported line.

### Credential and exception checks

Credential checks inspect one line at a time. They use bsafe key and token
recognition after screening for possible matches. They check quoted
values of JS/TS object keys on their own lines, including values before
`||` or `&&`. They skip TypeScript literal types in properties, unions and
intersections. Bare YAML, INI and shell keys can start with digits,
as in `2fa_secret` and `1password`. Checks include environment defaults (`or`, `||`,
`??`, `:-` and a second `getenv` argument) and ignore ordinary references,
calls, annotations and common placeholders. The heuristic can still flag
test credentials or opaque data. Broad `contextlib.suppress` and `suppress`
contexts for Exception or BaseException count as silent handlers, as does
an exception handler with only an ellipsis.

Shell rules inspect one line at a time. Dynamic command checks identify
interpolation and concatenation in command-launching calls. An argv list
or tuple joined with `+`, stdin for `communicate` and exception messages
do not count as formatted commands. Timeout checks still cover `communicate`.
PARSE_ERROR
signals unsupported or malformed Python during check. Source files are
limited to 8 MiB, explicit patches to 32 MiB and config to 256 KiB.
Pinned reads reject escaping links, nonregular files, multiple hard links
and fenced names. Untracked fenced files are skipped without reading them.
Keep the checkout and its Git configuration trusted when invoking Git.

### Check documentation

Run `blint check --repo . --pack docs` for Markdown, including README,
AGENTS and CLAUDE. Review checks added Markdown lines by default. Each
finding gives the file, line and a suggested fix. Link checks resolve
inline relative links from the document directory, including parent
directories inside the checkout. For a linked badge, the checker verifies
the image path and the outer link independently. It skips external URLs,
absolute paths, fragments, fenced examples and single-line code spans.
A code span closes on a run of exactly as many backticks as opened it.
Reference definitions, multiline links and other advanced Markdown syntax
are outside this check.

To check counts and commands, declare facts in a root `blint-docs.json`,
`manifest.json` or `package.json`. The first file with usable facts wins.
For example, this declaration checks claims like `120 tests` and
`45/45 torture`, and long flags after `demo` or `./demo`.

```json
{"command":"demo","flags":["--repo","--json"],"test_count":120,"torture_count":45}
```

Numeric `tests` and `torture` are also accepted, as is `name` for the
command. Only supply a nonempty flag array if it is exhaustive. The checker
accepts `--help` and `--version` automatically. Missing metadata disables
the corresponding comparison. No documented command runs.

### Check and fix Blood files

```sh
blint check --pack blood --check
blint check --pack blood --fix --dry-run
blint check --pack blood --fix
```

The default `all` includes `blood`. The scanner counts physical lines
from the top-level `fn` token through the matching closing brace, inclusive.
Blank lines, comments, multiline signatures and effect rows count. Braces
in comments and strings do not. Annotations above the declaration, test
blocks and nested definitions do not count as separate functions.
Bare, public and private functions follow the same limits. At 450 lines
there is no finding. Lines 451–500 produce MEDIUM (warning), and 501 or
more produce HIGH (error). A positive TOML `max_fn_lines` changes the
warning threshold. The 500-line ceiling remains. Both levels exit 1.

Only `main.blood` and test blocks may provide `std.sys.Host`.
`BLOOD_HOST` checks the outer level of the entire `provide { ... }` list,
including entries after a nested initializer. It ignores references inside
nested braces and stops at the closing brace before the body.

The static scanner also flags plain `std.sys.Fs.stat` on apparent binary
or shim paths (use `stat_follow_os`) and simple wildcard catches with
empty bodies or discarded failures. These token checks cannot infer types.

When a package manifest exists, check with Blood enabled and review with
explicit `--pack blood` or `--pack all` run `blood lint` once under
`--repo`. The compiler sees the local package, including files outside
a diff. Advice such as `unused_needs`, `unused_fails`, `moved_read_param`
and `silent_catch` produces BLOOD_COMPILER and exit 1 even if Blood exits 0.
Run `blood lint` to see the full diagnostic. An unavailable compiler gives
a warning. Use `--no-compiler-lint` for static checks only. The compiler
can sync its package store even during a preview.

`blint fix --repo .` is an alias for `blint check --repo . --fix`.
Plain `check` and `--check` report findings without edit receipts.
Use `check --fix --dry-run` or `fix --dry-run` to preview edits without
changing sources. Preview exits 1 if findings remain. Both preview and
publication show contiguous changed line ranges and
removed and added byte counts without printing source. JSON `edits`
includes the path, first and last lines and a preview flag.
`--fix` trims trailing spaces and tabs, converts CRLF to LF and adds a
missing final newline outside literals. It leaves structural findings in
the report. It skips fenced paths and refuses linked or non-text inputs.
Each replacement uses a temporary file in the pinned parent, checks the
original bytes and identity again, renames atomically and verifies the
result. A later error does not roll back earlier files. The replacement
keeps ordinary permission bits. Extended attributes and ACLs may change.

Checks include untracked files. One compiled bsafe 0.4.0 fence covers
path selection and reference checks. Up to 16 files run concurrently in
the Blood task pool. Index findings come first, then file reports in
sorted path order. When available, the shared snapshot under
`.git/blood-index/v1` and its worktree overlay supply file sizes for
batching. Missing, stale or corrupt metadata cannot remove a path or
replace the live file read. Shell glob hits advance once in line order.

### Audit a suppression

Use a real trailing comment with at least eight trimmed characters of
reason on an eligible call, exception handler, shell command or file
reference. For example, `readlink -f tool # blint-ok: GNU host required`.
In sources with slash comments, use `// # blint-ok: reason here` for file
references and silent catches. Review tracks unchanged handler headers
across line shifts so a later suppression cannot hide a new handler.
Keep the reason in source for reviewers. Reports include
the rule, path, line and a reason hash under `suppressed` or SARIF run
properties. CRITICAL findings cannot be suppressed or downgraded.
Other severities are HIGH, MEDIUM and LOW.

Evidence uses redacted diagnostic text and omits source literals. A
fingerprint uses the path, rule and normalized anchor. Moving the same
finding vertically preserves its fingerprint. Repeated identical anchors
can share an ID.

### Optional cache

`check --cache-dir DIR` uses an existing trusted, private directory outside
the checkout. Leave it off when reading untrusted cache data. The cache
stores reports keyed by source, relative path and policy. A checksum catches
accidental corruption. Missing or truncated records rebuild atomically.
A checksum does not authenticate a cache writer. Review is stateless.

## Verify

Run `blood guide` first before editing. See AGENTS.md for the full gate.

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test
blood build --release -o ./blint
./blint torture-check --all
./blint check --repo . --pack blood --json
./blint check --repo . --pack docs --json
./blint check --repo . --pack contracts --json
./blint check --repo . --pack tests --json
bsynth scan --repo . --json
```

Expect 160 unit tests and 58/58 torture passes. Case 58 plants eight weak tests in Python, TypeScript and Blood, requires the exact rule, path and line for each, and requires real tests to stay clean. Cases 46–57 check Vue `<script setup>` visibility and exact symbol reporting, non-empty collection loops (including Blood typed range bounds `0u64..2`, Blood non-empty array `.len()` ranges `0..xs.len()`, TS `as const`/`satisfies`, same-file and imported-module constants, `a or b`, conditional `except` skips, non-spread unpacks, and `+` literal concats) and guards (with direct, chained, unpacked, parenthesized, simultaneous tuple/swap, module-aliased, and rebind-unlinked mutation invalidation) for `VACUOUS_PRECONDITION_ASSERT`, lockfile SRI digest, benign UI/storage key, prose/URL/placeholder/echo/timestamp/cursor secrets precision (while still flagging leaked credentials), polyglot Vue/TS/Python packs (with line-shift diff noise isolation, ECMAScript `\uXXXX` / surrogate-pair / `\u{HEX+}` Unicode identifier escape normalization preserving original bytes while matching equivalent spellings, escaped direct `eval`, and escaped `console` shadowing without mistaking escaped reserved words for keywords, bare-CR comment and `#!` shebang termination, exact token-limit EOF handling without spurious `PARSE_ERROR`, literal-only `console.log` autofix purity guarded against `console`/`console.<method>` reassignment, parenthesized/cast/aliased/destructured/computed/template-interpolated `console` mutation, direct/indirect `eval` & `Function` bailout, bare side-effect imports/`require` & query/hash-stripped 16-hop cycle-safe relative-import console mutation bailout (conservatively guarding depth-capped chains, `node:console`, package `#subpath` aliases and external packages that could patch the global console), unbounded directive-prologue `"use strict"` guard on `debugger`/`console.log` deletion, explicit `token_limit_exceeded` truncation reporting with `coverage.omitted` and prefix scanning, consistent `UNSAFE_INPUT` + `coverage.omitted` handling on invalid UTF-8 source files across `check` and `check --fix`, binding-aware unused imports excluding `.prop`, `{ key: val }`, and value-parameter-shadowed scopes (terminating concise arrow scopes at ternary `:`, never shadowing TypeScript type imports or generic/union/tuple/alias/optional/template-literal type positions, handling bracketed type assertions inside template interpolations without bounds panics, and requiring genuine type-position uses for `import type` / inline `type` imports so value-parameter shadowing never masks unused type imports) while scanning full untruncated JSDoc comments, scoped JSX factory exemptions (honoring explicit `@jsx`/`@jsxFrag`/`@jsxRuntime` pragmas, `tsconfig.json` `extends` chains with cache invalidation and unresolved-extends JSX fix protection for `jsx`/`jsxFactory`/`jsxFragmentFactory`, exact classic `React.Fragment` vs automatic `react-jsx`/`react-jsxdev` and shadowed-parameter runtime parity with `tsc`, known `h`-factory packages, and `<>...</>` fragment shorthand gating across arbitrarily large header comments), and preserving value imports under direct `eval(...)` / `(eval)(...)` and TypeScript-wrapped direct eval (`eval!(...)`, `(eval as ...)(...)`, `(eval satisfies ...)(...)`, `(<any>eval)(...)`) across arbitrarily many template interpolations, safe unused-import rewrites that delete top-level `import type` while emitting `export {};` rather than converting a TS module into a script, leave all-inline-`type`, phase-modified (`import defer`/`import source`), and whole-statement unused TS value imports untouched as diagnostics across both `--verbatimModuleSyntax` modes while still pruning partial unused specifiers, handle ES2022 quoted/punctuation export names, `from`/`type`/`type as as` bindings, and mixed default + inline-type imports, protect JS/TS class-field `debugger;` declarations including generic headers `class Generic<T extends {}>`, `class<T>`, UTF-8 BOM / ECMAScript Unicode whitespace around `class`, and Unicode/`\uXXXX`/`\u{...}` class names plus shadowed `console` across keyword/quoted object & class methods, TS `namespace`/`module` including reopened namespace exports, and lexical/function scopes, honor `// # blint-ok:` and `// blint-ok:` suppressions on Blood wildcard catches while preventing trailing `// # blint-ok:` and `<!-- # blint-ok: -->` suppressions from leaking to subsequent lines, `.key` property-access precision, and Python comprehension and nested-tuple mutable defaults plus exact clock-param/clock-helper/stopwatch/error precision), cross-file PR contract intelligence (`PR_API_ROUTE_DRIFT`, `PR_VUE_PROP_CONTRACT`, `PR_DANGLING_EXPORT_REF` including directory-index `index.*` / `__init__.py` imports, named re-exports `export [type] { ... } from`, cycle-safe wildcard barrel `export [type] * from` propagation, and lexically scope-aware namespace member accesses `import * as ns` + `ns.sym`, `PR_DOC_FLAG_DRIFT` across both Git reviews and detached `--diff` reviews, including deletion-only hunks, deleted modules with `+++ /dev/null`, and explicit `warnings`/`partial_reason` disclosure on hunk-only fallbacks), `blint explain <RULE>`, `Explore deeper:` / `follow_ups[]` (with shell quoting and disk checks), home traversal redaction, contradictory `--check`/`--fix` exit-2 refusal, and safe hunk-scoped polyglot mechanical `--fix` (including comma-separated and repeated `--pack` lists on `fix`). Cases 43–45 check review packs, receipts,
freshness and vacuous test patterns. Case 45 reports cold self-check time
against a one-second target. Run the suite from the package root with the
binary named `./blint`. Cases 38–42 check at least 99% less stdout on 4,001 findings, exit-zero compiler advice, docs, coverage and edit receipts. Keep blood on PATH. Cases 34–37 cover glob parity, Blood rules,
parallel ordering, Git index parity and safe edits. The suite covers 50,000-branch chains, source
encoding, handler attribution, credential shapes, multiline properties,
typed callbacks, frontend delimiters, argv handling, automatic bases,
subdirectory review, CLI diagnostics, stdin, exclusions, test renames and splits,
Vue attribute and script locations, parser parity, 10,000
deterministic fuzz inputs, hostile regex matching, cache recovery, patch
boundaries, pinned reads, redaction, gutted tests, 24 clean change pairs,
line shifts, overloads, credential references and defaults, base policy,
parse failures, large dictionaries, silent handlers, filesystem skips and
repeatable SARIF output. The built-in SARIF check verifies
the fields the driver writes. The full schema is available at
[SchemaStore](https://json.schemastore.org/sarif-2.1.0.json).

MIT licensed. See LICENSE.

## Release measurements

Run `check --pack shell-portable --format json` on 12,000 simple `printf` lines in one shell file. Both builds used Blood 0.0.26. Each cell gives the median of seven runs from 2.0.0 to 2.5.0. Wall time includes process launch and the timing utility. Peak RSS comes from `/usr/bin/time -l` on macOS and GNU time on Linux.

| Host | Wall time (ms) | Peak RSS (KiB) |
| --- | ---: | ---: |
| macOS arm64 | 6.642 → 4.325 | 4816 → 4064 |
| Linux x86_64 | 6.690 → 2.938 | 5248 → 4608 |

Blood allocation profiling reported 108.1K allocations before and 108 after. This workload exercises the skip path. Timings depend on host load.

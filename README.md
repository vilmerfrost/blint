# blint v2.6.0

## Quick start for agents

Start with `blint check --repo . --pack all --format json`. Use `blint --version` to check the installed build and `blint check --help` for syntax. In managed repositories follow the local runner and approval rules. In other repositories, run the CLI directly. A missing command exits 2.

Use `blint review --base HEAD --format json` for working changes. Exit 0 means clean, 1 means active findings or failed checks, and 2 means invalid input or options.

Shell checks borrow each line and move words into the rule scanner. Quoted text, tabs and line numbering retain their original meaning.

Shell lint distinguishes pathname expansion from conditional regexes, case labels, loop lists, arithmetic, quoted scripts and parameter patterns. UNQUOTED_GLOB follows quotes and heredocs across lines. If a script ends inside one, each line is judged alone so no glob is hidden. Review reports removed tests when replacements fall short. Text groups findings by rule. Each evidence message includes a fix hint. Cache keys use v8 to refresh older Blood Host findings. Use `# blint-ok: GNU host required` on eligible lines. CRITICAL findings always remain visible.

Review a Git change before running CI, or lint a checkout with five portable
rule packs. The implementation and tests use Blood 0.0.28 throughout, with
0% Python. Source under review is treated as data.

## Local telemetry

The CLI uses [btelemetry 0.2.0](https://github.com/vilmerfrost/btelemetry/tree/ad4e056526c23d89d77528fbc64b3ecd3861dc85).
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
(versions 2–4) in process with [bgit 2.6.0](https://github.com/vilmerfrost/bgit/tree/e165916aecd2bc7e023e61f48f5f597961b68db8).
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

Both commands default to the current directory and text output. Relative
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

### Review before a merge

Check `findings[].rule` in JSON to block on SIGNATURE_BREAK. The text format
gives one line per issue. SARIF 2.1.0 uses the same IDs in `ruleId`, paths
as percent-encoded artifact URIs, and stable `partialFingerprints`.
A newline becomes `%0A` in SARIF. A literal `%0A` becomes `%250A`.
JSON retains redacted paths with standard JSON escaping.

| Rule | Signal |
| --- | --- |
| SIGNATURE_BREAK | A public definition disappears or accepts fewer call shapes, such as a new required keyword |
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
`--pack` overrides the pack list for one check. The path and severity
settings also apply to review, except for credential exclusions. Unknown keys, packs and severities fail.

```toml
packs = ["subprocess", "secrets", "shell-portable", "fail-open", "blood"]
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
| blood | BLOOD_FN_LINES, BLOOD_HOST, TRAILING_WHITESPACE, CRLF and FINAL_NEWLINE on .blood files |
| subprocess | SHELL_TRUE, FORMATTED_COMMAND and MISSING_TIMEOUT on recognized Python calls, including imports with aliases |
| secrets | HARDCODED_SECRET for credential literals and token shapes, SECRET_FILE for fenced Git index paths and SECRET_REFERENCE for named file references |
| shell-portable | SED_IN_PLACE, READLINK_F, UNQUOTED_GLOB and ERREXIT for set -e without pipefail on that line |
| fail-open | SILENT_EXCEPTION for discarded exceptions and IGNORED_EXIT for discarded subprocess status or critical checks followed by `\|\| true` |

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

### Check and fix Blood files

```sh
blint check --pack blood --check
blint check --pack blood --fix --dry-run
blint check --pack blood --fix
```

The default `all` includes `blood`. Set `max_fn_lines` to a positive integer
at the top of the TOML file. The scanner counts from a top-level function's
declaration through its closing brace, including blank lines. It ignores
braces in comments and strings. In Blood 0.0.28 bare and `pub` functions
export by default. Both must leave Host provisioning to the entry point.
The Host rule allows `main.blood`, tests and private functions.
`BLOOD_HOST` checks the outer level of the entire `provide { ... }` list,
including entries after a nested initializer. It ignores references inside
nested braces and stops at the closing brace before the body.

Preview reports findings and exits 1 if any remain. It writes no files.
`--fix` trims trailing spaces and tabs, converts CRLF to LF and adds a
missing final newline outside literals. It leaves structural findings in
the report. It skips fenced paths and refuses linked or non-text inputs.
Each replacement uses a temporary file in the pinned parent, checks the
original bytes and identity again, renames atomically and verifies the
result. A later error does not roll back earlier files. The replacement
keeps ordinary permission bits. Extended attributes and ACLs may change.

Checks include untracked files. One compiled bsafe 0.2.0 fence covers
path selection and reference checks. Up to 16 files run concurrently in
the Blood task pool. Index findings come first, then file reports in
sorted path order. Shell glob hits advance once in line order.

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
bsynth scan --repo . --json
```

Expect 37/37 torture passes. Cases 34–37 cover glob parity, Blood rules,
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

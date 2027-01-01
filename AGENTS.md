# blint v2.8.0

Torture case 58 covers the tests pack: `tests/zero-assertion`,
`tests/tautological-assert` and `tests/mock-mirror` in Python, JS/TS and Blood.
Each rule needs positive proof. Keep a test clean when an imported test helper, a
decorator, a hook or a mock origin is unknown. Add a clean control for every new positive case. Keep
`VACUOUS_PRECONDITION_ASSERT` as the only finding when both packs match one line.
Review reports only weak tests that the change adds. The scanner is in
`src/weeding.blood` and `src/mock_mirror.blood`. Import aliases for
PY_DIRECT_CLOCK are in `src/python_clock.blood`.

Torture cases 46–57 cover Vue `<script setup>` private-helper visibility (only
`defineExpose(...)` or exported symbols are public API), exact `symbol` + `file:line`
reporting in text and JSON, non-empty collection/range/guard negative cases for
`VACUOUS_PRECONDITION_ASSERT`, polyglot `--pack vue`, `--pack ts`, and `--pack python`
packs (with diff new-only noise isolation during `review`), cross-file PR contract
intelligence (`PR_API_ROUTE_DRIFT`, `PR_VUE_PROP_CONTRACT`, `PR_DANGLING_EXPORT_REF`,
`PR_DOC_FLAG_DRIFT`), `blint explain <RULE>`, severity-grouped output with
`Explore deeper:` / `follow_ups[]`, and safe mechanical `--fix` across Blood, TS/JS/Vue,
and Markdown (including `review --fix` on Git checkouts, refusing `--diff --fix`).
For literal-only `console.log`/`console.debug` autofix, `blint fix` guards local,
imported, re-exported, `eval`, and `globalThis` `console` mutations within resolved
project modules. It keeps every call when a module imports `node:console`, a package
`#subpath` or an external package that could patch the global console. The list of
packages that cannot is in `src/console_guard.blood`. Keep that list short.

Torture cases 43–45 cover review pack selection, handle decoding, route
freshness and vacuous tests. Check and review accept repeated or comma-separated
--pack names. Review always checks added credentials. Match retained lines
before pairing edited findings, including duplicate anchors and missing
final newlines. Keep --handle a single scrubbed bsafe Check envelope.
Decode its payload as HandleReport. Keep rule names in rule_counts entries
so secret redaction preserves numeric counts. Keep by_rule in plain JSON.
Follow typed locals, stacked decorators and middleware in GET handlers.
Count an if/else as checked only when every possible arm asserts.
Use the contracts pack for ROUTE_FRESHNESS_CONTRACT and
VACUOUS_PRECONDITION_ASSERT. Keep comments, examples, health checks and
nonempty literal loops clean. Read the shared bsafe index only for batch
sizes. Always use live sources for lint and cache keys. Report cold timing
in case 45. Verify the Blood, docs, contracts and tests packs on this checkout.

Torture cases 38–42 require at least 99% less text and JSON, compiler advice, docs,
ScopeCoverage and edit receipts. Run them with blood on PATH. The default
page has 25 details. Keep --compact, --limit, --cursor, --rule and --all
independent of the exit status. Keep edit ranges ahead of findings in pages.
Use --json for coverage, elapsed_ms, rule_coverage and state counts.

Check docs links against the checkout and counts and flags against declared
metadata. Review includes changed docs. Explicit review --pack blood and
check with Blood enabled run blood lint in --repo unless --no-compiler-lint
is set. Exit-zero advice is a finding. Keep compiler snippets out of output.
Count physical lines from the top-level fn to its closing brace inclusive.
Warn above 450 and error above 500. Check private functions too. Only
main.blood and tests may provide std.sys.Host. Keep the executable stat
and wildcard catch checks lexical. Use blint rules to see rule IDs.
The fix command aliases check --fix. Keep receipt paths redacted and show
line ranges and byte deltas in preview and after publication.

Torture cases 34–37 compare the shell glob cursor with membership checks,
exercise Blood scopes, compare bgit with stock Git and verify atomic fixes.
Keep the compiled fence in Config. Keep par_map batches bounded and merge
reports in path order. The checkout walk includes untracked files.
The blood pack uses max_fn_lines (default 450). Keep whitespace inside
literals unchanged. Use check or --check to report findings without edit
receipts. Use --fix --dry-run or fix --dry-run to preview the line ranges
and byte counts in JSON `edits`. Publish fixes only through the pinned
parent after checking identity and content.
Keep the bgit dependency's .Scheduler grant alongside .Fs.

Torture cases 22–33 cover iterative Python chains, CRLF and BOM review,
handler line matching, credential filters and multiline fields, typed
callbacks, JSX and Vue delimiters, command arguments and CLI behavior.
Check token and filename filters against the pinned bsafe tables on upgrades.
Keep literal credentials active under exclusions. Match silent handlers
through unchanged diff lines and read suppression reasons on their own lines.

Git review scopes paths, working edits and base policy to the requested
directory. A clean directory on a feature branch uses a merge base.
Keep explicit --base HEAD for working changes. Report base and files_reviewed
in JSON and text. Accept help anywhere and decode patch stdin like patch
files. Only prune recursive excludes.

Torture case 21 checks Python and JS/TS test replacements. Count only
unmatched tests in each comparison. Each new test must have a real check.
Keep the test count and both assertion totals (replacement and file) at
least as high as before. Always flag losses in matched tests independently.
Hash JS/TS callback labels before they reach evidence.

For Vue review, keep HTML quoting in `src/vue.blood`. Scan each binding and
script separately. Count LF once in both LF and CRLF files. Keep ordinary
JavaScript strings strict. Torture case 20 checks the exact finding lines.

Build with Blood 0.0.28. Check `blint --version`, `blint check --help` and `blint check --repo . --pack all --format json` when changing the CLI. Keep usage hints on stderr and machine output on stdout.

Shell checks borrow each line and move words into the rule scanner. Quoted text, tabs and line numbering retain their original meaning.

Shell lint distinguishes pathname expansion from conditional regexes, case labels, loop lists, arithmetic, quoted scripts and parameter patterns. UNQUOTED_GLOB follows quotes and heredocs across lines. If a script ends inside one, each line is judged alone so no glob is hidden. Review reports removed tests when replacements fall short. Text groups findings by severity with exact symbols and `Explore deeper:` follow-ups. Each evidence message includes a fix hint. Cache keys use v14 to invalidate results from before the tests pack. Recheck link targets and compiler advice outside the file cache. Use `# blint-ok: GNU host required` on eligible lines. CRITICAL findings always remain visible.

## Rule 1

Run `blood guide` first. Also run the std, packages, ffi and list guides,
`blood show <symbol>` and `blood map --hotspots` before editing Blood code.

Use Blood 0.0.28 throughout, including tests and the CLI. Keep 0% Python
implementation, scripts, wrappers or files. Represent source examples in
Blood strings. Keep functions at 450 lines or less. Minimize effect rows.
Provide std.sys.Host only in main.blood or test blocks. Use a watchdog of at
least 5000 ms if one is needed. Never assert a latency target in tests.

Keep the shared parser and portable rules independent of any one repository.
Never put private names, local home paths or real credentials in fixtures.
Use pinned reads and redact evidence before formatting. Keep the local bsafe
revision and lockfile in sync. See README.md for the alias and usage.

Update the documentation with every change. Search for stale guidance and
check the function sizes. Run the following in this checkout before committing.

    blood check
    blood lint
    BLOOD_NO_VERDICT_CACHE=1 blood test
    blood build --release -o ./blint
    ./blint torture-check --all
    ./blint check --repo . --pack blood --json
    ./blint check --repo . --pack docs --json
    ./blint check --repo . --pack contracts --json
    ./blint check --repo . --pack tests --json
    bsynth scan --repo . --json

Require zero lint findings, 160 unit tests, 58/58 torture passes and zero hazards. Review must
read policy from the base and always scan changed lines for credentials,
including excluded paths.

# blint v2.6.0

Torture cases 34–37 compare the shell glob cursor with membership checks,
exercise Blood scopes, compare bgit with stock Git and verify atomic fixes.
Keep the compiled fence in Config. Keep par_map batches bounded and merge
reports in path order. The checkout walk includes untracked files.
The blood pack uses max_fn_lines (default 450). Keep whitespace inside
literals unchanged. Preview with --check or --fix --dry-run. Publish fixes
only through the pinned parent after checking identity and content.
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

Shell lint distinguishes pathname expansion from conditional regexes, case labels, loop lists, arithmetic, quoted scripts and parameter patterns. UNQUOTED_GLOB follows quotes and heredocs across lines. If a script ends inside one, each line is judged alone so no glob is hidden. Review reports removed tests when replacements fall short. Text groups findings by rule. Each evidence message includes a fix hint. Cache keys use v8 to refresh older Blood Host findings. Use `# blint-ok: GNU host required` on eligible lines. CRITICAL findings always remain visible.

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
    bsynth scan --repo . --json

Require zero lint findings, 37/37 torture passes and zero hazards. Review must
read policy from the base and always scan changed lines for credentials,
including excluded paths.

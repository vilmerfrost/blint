# blint v2

## Rule 1

Run `blood guide` first. Also run the std, packages, ffi and list guides,
`blood show <symbol>` and `blood map --hotspots` before editing Blood code.

Use Blood 0.0.25 throughout, including tests and the CLI. Keep 0% Python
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
    blood test
    blood build --release -o ./blint
    ./blint torture-check --all
    bsynth scan --repo . --json

Require zero lint findings, 19/19 torture passes and zero hazards. Review must
read policy from the base and always scan changed lines for credentials,
including excluded paths.

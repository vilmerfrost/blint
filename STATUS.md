# blint 2.8.0

Build with Blood 0.0.28. The lockfile pins bsafe and btelemetry 0.4.0
and bgit 2.8.0.

- Check and review share pack list syntax. Review preserves mandatory
  credential checks and separates new, pre-existing and unchanged findings.
- Both commands emit a scrubbed Check envelope with `--handle`.
  Its typed payload keeps numeric counts for credential rules in `rule_counts`.
- The contracts pack checks GET freshness and vacuous tests.
- The shared index supplies file sizes for scheduling. Live inputs decide
  findings, including dirty and untracked files during check.
- Mechanical `--fix` / `fix` guards local, imported, re-exported, `eval`, and
  `globalThis` `console` mutations within resolved project modules when removing
  literal-only `console.log`/`console.debug` calls; unresolved external packages,
  `node:console`, and package `#subpath` aliases remain outside static local resolution.

Run the [verification commands](README.md#verify) on macOS arm64 and
Linux x86_64. Expect 149 unit tests, 57 torture cases, no compiler lint
findings and no scan hazards. Case 38 requires at least 99% less output.
Case 39 keeps compiler advice at exit 1. Case 45 prints the cold Blood
self-check time. Aim for under one second cold and 100 ms warm for
check and review. Timings are observations, independent of the verdict.

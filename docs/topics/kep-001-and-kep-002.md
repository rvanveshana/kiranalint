# KEP-001 and KEP-002 Design Rationale

Design rationale behind KiranaLint's twelve KEP-001 and KEP-002 rules, severity tiers for CI, always-on `D002`, and non-KDoc `W004` line counting.

KiranaLint is the reference checker for two KiranaLang Enhancement Proposals:

- **KEP-001 (Style, Naming, and Runtime Safety)** — covers `E001`–`E005` and `W001`–`W005`.
- **KEP-002 (`##` KDoc Documentation Standard)** — covers `D001` and `D002`.

Rather than shipping hundreds of subjective formatting rules, KiranaLint focuses on a tight set of twelve high-signal checks where every rule prevents a real failure mode or keeps multi-script codebases consistent.

## Severity Tiers and CI Philosophy

Each rule is assigned one of three severities that map directly to how teams gate pull requests:

| Severity | Rules | Default Exit Code | Strict Mode (`--strict`) | Intent |
| :--- | :--- | :---: | :---: | :--- |
| **`error`** | `E000`, `E003`, `E004`, `W002`, `D002` | `1` (fail) | `1` (fail) | Objective defects that break runtime behavior, indentation parsing, or API docs. |
| **`warning`** | `E001`, `E002`, `E005`, `W001`, `W004`, `W005` | `0` (pass) | `1` (fail) | Maintainability and safety hazards that should fail CI in strict projects. |
| **`info`** | `W003`, `D001` | `0` (pass) | `0` (pass) | Guidance for line wrapping and opt-in public API documentation coverage. |

This three-tier split lets teams adopt KiranaLint incrementally:

1. **Day 1 (`kiranalint src/`)**: Catches hard errors (`E003`, `E004`, `W002`, `D002`) immediately without blocking on legacy warnings.
2. **Hardened CI (`kiranalint --strict src/`)**: Enforces all KEP-001 style and safety rules.
3. **Public Libraries (`kiranalint --kdoc --strict src/`)**: Adds `D001` coverage checks so KiranaDoc builds complete API reference pages.

## Why Each KEP-001 Rule Exists

### Runtime Safety (`E001`–`E005`)

- **`E001` (Raw `__kirana_*` intrinsics)**: Internal VM/AOT intrinsics are an unstable boundary reserved for `lib/kirana/`. User code calling `__kirana_read_text` directly can break on compiler upgrades or fail when switching between VM and AOT builds.
- **`E002` (Silent `except: pass`)**: Empty exception handlers hide I/O errors, missing files, and JSON decode bugs during both development and production runs.
- **`E003` (Built-in shadowing)**: Rebinding `int`, `str`, `list` (or `sankhye`, `ಸಂಖ್ಯೆ`) in local scope silently breaks later calls to those built-ins in the same function, producing confusing type errors far from the root cause.
- **`E004` (Loop-variable lambda capture)**: Closures in `for` loops capture the loop binding by reference. In GUI toolbars, callbacks, and event handlers, every button ends up invoking the final iteration's value unless bound via a factory helper.
- **`E005` (Unused imports)**: Stale `from ... import ...` lines obscure a module's real dependencies and accumulate rapidly during refactoring.

### Uniform Style Across Scripts (`W001`–`W005`)

- **`W001` (Line-1 language directive)**: KiranaLang compiles English (`en`), Kanglish (`kn`), and Kannada Unicode (`knu`) files in the same toolchain. Requiring `# kirana: language=...` on line 1 makes every file's script explicit to humans, compilers, editors, and linters.
- **`W002` (No tabs)**: Mixing tabs and spaces causes invisible indentation bugs in indentation-delimited syntax. Because a stray tab can change control flow, `W002` is an `error`.
- **`W003` (120-character line limit)**: Keeps diffs readable in side-by-side pull request reviews without forcing awkward wraps at 79 characters. Emitted as `info` so rare long literals do not break builds.
- **`W004` (450 non-KDoc line budget)**: Encourages small, cohesive modules that are easy to test and navigate.
- **`W005` (Naming conventions)**: `PascalCase` classes and `snake_case` functions make call sites self-documenting in `en` and `kn` code, while automatically exempting non-Latin `knu` identifiers where casing does not exist.

## Why KEP-002 Splits `D001` and `D002`

KEP-002 uses `##` line comments directly above classes, methods, and functions (or directly above their `@decorator` stacks) so KiranaDoc can extract structured API references (`@param`, `@returns`, `@raises`, `@note`, `@warning`, `@see`, `@example`).

KiranaLint splits KDoc checking into two deliberately asymmetric rules:

1. **`D001` (Missing `##` KDoc — opt-in, `info`)**: Not every internal script or prototype needs full API documentation. Enabling `--kdoc` or `"requireKdoc": true` activates `D001` on public declarations (skipping `_`-prefixed private helpers).
2. **`D002` (Stale `@param` tag — always on, `error`)**: Wrong documentation is worse than missing documentation. If a function *does* have a `## @param foo:` tag and `foo` is renamed or removed from the signature, `D002` fails immediately—even when `--kdoc` is not passed—so KDoc never silently drifts out of sync with code.

## Why `W004` Counts Non-KDoc Lines Only

Historically, a strict total-line limit (`maxFileLines: 450`) created a perverse incentive: adding thorough KEP-002 docstrings with multi-scenario `@example` blocks could push a clean 200-line module past 450 total lines and trigger `W004`.

To align KEP-001 and KEP-002, `W004` counts only **non-KDoc lines**—lines whose trimmed text does not start with `##`. Well-documented modules with rich examples are never penalized, while genuine code bloat (more than 450 lines of executable code, imports, and inline comments) still triggers `W004` as intended.

## Related Documentation

- How these rules are implemented without an AST: [Architecture and lexical masking](../topics/architecture-and-masking.md).
- Step-by-step KDoc and CI setup: [Tutorial 2: Enforcing KDoc and CI](../tutorials/02-enforcing-kdoc-and-ci.md).
- Complete rule catalogs: [Correctness rules reference](../reference/rules-correctness.md) and [Style and KDoc rules reference](../reference/rules-style-and-kdoc.md).

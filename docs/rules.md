# KiranaLint Rule Reference (KEP-001 & KEP-002)

Complete reference for all 12 static analysis rules in KiranaLint (`E001`–`E005`, `W001`–`W005`, `D001`–`D002`), including severities, bad vs. good Kirana code, and `kiranalint.json` suppression options.

**KiranaLint** enforces **KEP-001 (KiranaLang Style & Correctness Guide)** and **KEP-002 (`##` KDoc Documentation Standard)** across three structured rule families using linear-time `kirana.regex` matching (`rules_correctness.krn` and `rules_style.krn`):

- **`E001`–`E005` — Correctness & Safety (`rules_correctness.krn`)**: Internal intrinsic leaks, silent exception swallowing, built-in shadowing, loop-variable lambda capture traps, and unused imports.
- **`W001`–`W005` — KEP-001 Style & Maintainability (`rules_style.krn`)**: Language directives, 4-space indentation, line length, modularity file-length budgets, and naming conventions.
- **`D001`–`D002` — KEP-002 KDoc Verification (`rules_style.krn`)**: Missing public API `##` KDoc headers and stale `@param` signature mismatches.

---

## Complete Implemented Rule Summary

| Code | Source Module | Severity | Trigger Condition | Default Status |
| :--- | :--- | :---: | :--- | :---: |
| `E001` | `rules_correctness.krn` | **Warning** | Direct call to internal `__kirana_*(` intrinsic outside stdlib (`lib/kirana`) | Enabled |
| `E002` | `rules_correctness.krn` | **Warning** | `except:` / `except <err>:` immediately followed by `pass` | Enabled |
| `E003` | `rules_correctness.krn` | **Error** | Assignment shadowing a built-in (`int`, `str`, `float`, `bool`, `list`, `dict`, `set`, `len`, `type`, `range`, `print`, `input`) | Enabled |
| `E004` | `rules_correctness.krn` | **Error** | `lambda` inside a `for <var> in ...` loop referencing `<var>` by reference | Enabled |
| `E005` | `rules_correctness.krn` | **Warning** | Imported symbol in `from ... import ...` never referenced elsewhere in the file | Enabled |
| `W001` | `rules_style.krn` | **Warning** | Line 1 does not contain `kirana: language=` | Enabled |
| `W002` | `rules_style.krn` | **Error** | Tab character (`\t`) found anywhere in the file | Enabled |
| `W003` | `rules_style.krn` | **Info** | Line length exceeds `maxLineLength` (default: `140`) | Enabled |
| `W004` | `rules_style.krn` | **Warning** | Total line count exceeds `maxFileLines` (default: `450`) | Enabled |
| `W005` | `rules_style.krn` | **Warning** | `class` not in `PascalCase` or `def` (non-dunder) not in `snake_case` | Enabled |
| `D001` | `rules_style.krn` | **Info** | Public `class` or `def` (not starting with `_`) missing a `##` KDoc line directly above | Opt-in (`--kdoc` or `requireKdoc: true`) |
| `D002` | `rules_style.krn` | **Error** | KDoc `@param <name>:` does not match any parameter in the `def` signature | **Always Enabled** |

> [!NOTE]
> In addition to the 12 static rules above, `engine.krn` emits an engine-level **`E000`** (`error`) diagnostic if a discovered `.krn` file cannot be read from disk. Exit behavior in `main.krn`: any `error` fails the CLI with a non-zero exit; passing `--strict` also fails on any `warning`.

---

## Global Configuration & Suppression (`kiranalint.json`)

KiranaLint automatically loads `kiranalint.json` from the linted directory (or current working directory, or via `--config <path>`). All keys from `config.krn`:

```json
{
  "maxLineLength": 140,
  "maxFileLines": 450,
  "requireKdoc": false,
  "disabledRules": [],
  "ignorePaths": [".git", ".kirana", "dist", "zig-out", ".zig-cache", "node_modules"]
}
```

- **Disable individual rules project-wide**: Add rule codes (e.g., `["W003", "E001"]`) to `"disabledRules"`.
- **Exclude folders**: Add directory names to `"ignorePaths"`.
- **Enforce KDoc coverage in CI**: Pass `--kdoc` on the CLI or set `"requireKdoc": true` in `kiranalint.json`.
- **Fail CI on warnings**: Pass `--strict` on the CLI (`kiranalint src/ --strict --kdoc`).

---

## Correctness & Safety Rules (`E001`–`E005`)

### `E001` — Raw Internal `__kirana_*` Intrinsic Call

- **Severity**: `warning`
- **Detection**: Matches `\b(__kirana_[a-zA-Z0-9_]+)\s*\(` on non-comment lines. Automatically exempted for standard library sources whose path contains `lib/kirana` or `lib\kirana`.

#### Why It Matters
Internal `__kirana_*` host intrinsics are private compiler/runtime primitives whose argument signatures, error conventions, and platform behavior can change across KiranaLang releases. Public standard library modules (`kirana.path`, `kirana.files`, `kirana.ffi`, `kirana.time`) wrap these intrinsics with stable, portable, typed APIs that work identically across VM and Native AOT targets.

#### Bad Kirana Code

```kirana
# kirana: language=en
def load_settings(path: str) -> str:
    if __kirana_file_exists(path):        # E001: raw internal intrinsic
        return __kirana_read_text(path)   # E001: raw internal intrinsic
    return "{}"
```

#### Good Kirana Code

```kirana
# kirana: language=en
from kirana.path import exists, read_text

def load_settings(path: str) -> str:
    if exists(path):
        return read_text(path)
    return "{}"
```

#### Configuration / Suppression
Suppress only if you are authoring a low-level runtime bridge outside `lib/kirana`:

```json
{
  "disabledRules": ["E001"]
}
```

---

### `E002` — Silent `except: pass` Block

- **Severity**: `warning`
- **Detection**: Triggers when a line equals `except:` or starts with `except ` and the immediately following stripped line is `pass`.

#### Why It Matters
Swallowing exceptions silently hides corrupted config files, missing permissions, network timeouts, and logic bugs. When a user reports a broken feature, a silent `except: pass` leaves zero diagnostic trace in logs or UI error banners.

#### Bad Kirana Code

```kirana
# kirana: language=en
from kirana.path import read_text

def load_optional_theme(path: str) -> str:
    css = ""
    try:
        css = read_text(path)
    except:      # E002: Silent 'except: pass' hides runtime failures
        pass
    return css
```

#### Good Kirana Code

```kirana
# kirana: language=en
from kirana.path import read_text

def load_optional_theme(path: str) -> str:
    css = ""
    try:
        css = read_text(path)
    except err:
        print("Theme load warning (" + path + "): " + str(err))
    return css
```

#### Configuration / Suppression
Prefer logging or returning an explicit fallback value inside the `except` block. To disable project-wide:

```json
{
  "disabledRules": ["E002"]
}
```

---

### `E003` — Shadowing Built-In Functions or Types

- **Severity**: `error`
- **Detection**: Matches top-level or indented assignments (`=`, excluding `==`) whose target is one of the 12 core KiranaLang built-ins: `int`, `str`, `float`, `bool`, `list`, `dict`, `set`, `len`, `type`, `range`, `print`, `input`.

#### Why It Matters
Assigning to a built-in identifier overwrites that symbol in the active scope. Later calls such as `str(code)` or `int(count)` suddenly fail with confusing `TypeError` or invocation errors far from the original assignment. Because `E003` has severity `error`, it always fails CI even without `--strict`.

#### Bad Kirana Code

```kirana
# kirana: language=en
def summarize(raw: str) -> str:
    int = 5              # E003: shadows built-in 'int'
    str = "items: "      # E003: shadows built-in 'str'
    list = [1, 2, 3]     # E003: shadows built-in 'list'
    return str + raw
```

#### Good Kirana Code

```kirana
# kirana: language=en
def summarize(raw: str) -> str:
    count = 5
    prefix = "items: "
    values = [1, 2, 3]
    return prefix + str(count) + " (" + str(values.length()) + ") " + raw
```

#### Configuration / Suppression
Always rename the local variable instead of suppressing. If legacy migration code requires temporary deferral:

```json
{
  "disabledRules": ["E003"]
}
```

---

### `E004` — Loop-Variable Lambda Capture Trap

- **Severity**: `error`
- **Detection**: Tracks active `for <var> in ...` blocks by indentation level. If any line inside the loop body contains `lambda` and references `<var>` (matched as `\b<var>\b` after the `lambda` keyword), `E004` fires as an `error`.

#### Why It Matters
Closures created inside a `for` loop capture the loop variable **by reference**, not by its value on that iteration. When callbacks (such as `KiranaUI` button `on_click` handlers or deferred jobs) execute later, **every single lambda sees the final value of the loop variable**—causing notorious "every button triggers the last item" bugs.

#### Bad Kirana Code

```kirana
# kirana: language=en
def attach_column_buttons(toolbar, set_cols):
    for col in [2, 3, 4]:
        # E004: All 3 buttons capture 'col' by reference and call set_cols(4)!
        toolbar.add_button(str(col) + " Cols", lambda: set_cols(col))
```

#### Good Kirana Code

Extract a small factory helper function so each iteration binds `col` to a fresh function parameter by value:

```kirana
# kirana: language=en
def _make_col_handler(set_cols, col_count: int):
    return lambda: set_cols(col_count)

def attach_column_buttons(toolbar, set_cols):
    for col in [2, 3, 4]:
        toolbar.add_button(str(col) + " Cols", _make_col_handler(set_cols, col))
```

#### Configuration / Suppression
Never ignore `E004` for deferred UI callbacks or event listeners. Only if a lambda executes strictly synchronously inside the loop body (e.g., an immediate map/filter) and you explicitly accept it:

```json
{
  "disabledRules": ["E004"]
}
```

---

### `E005` — Unused Imported Symbol

- **Severity**: `warning`
- **Detection**: Parses every `from <module> import ...` line (handling parenthesized lists and `as <alias>`). Skips wildcard `*` and underscore-prefixed `_private` aliases. Counts word-boundary occurrences `\b<sym>\b` across the file; if the symbol appears `<= 1` time (only in the import line itself), `E005` triggers.

#### Why It Matters
Unused imports obscure a module's true dependency graph, pull unneeded symbols into AOT compilation units, and create noise during code reviews and refactors.

#### Bad Kirana Code

```kirana
# kirana: language=en
from kirana.math import sqrt, sin, cos  # E005: 'sin' and 'cos' are unused

def hypotenuse(a: float, b: float) -> float:
    return sqrt(a * a + b * b)
```

#### Good Kirana Code

```kirana
# kirana: language=en
from kirana.math import sqrt

def hypotenuse(a: float, b: float) -> float:
    return sqrt(a * a + b * b)
```

#### Configuration / Suppression
For intentional re-export facades or side-effect imports, either alias with a leading underscore (`import helper as _helper`, which `E005` intentionally skips) or disable the rule:

```json
{
  "disabledRules": ["E005"]
}
```

---

## KEP-001 Style & Maintainability Rules (`W001`–`W005`)

### `W001` — Missing `# kirana: language=` Directive on Line 1

- **Severity**: `warning`
- **Detection**: Checks whether line 1 (`lines[0]`) contains the substring `kirana: language=`.

#### Why It Matters
KiranaLang supports multilingual keyword sets (`en` for English, `kn` for Kannada Unicode, `knu` for transliterated Kannada). KEP-001 requires declaring the file's source language explicitly on line 1 so tooling, lexers, editors, and contributors immediately know which keyword table applies.

#### Bad Kirana Code

```kirana
# W001: Line 1 is missing '# kirana: language=en'
from kirana.math import sqrt

def norm2(x: float, y: float) -> float:
    return sqrt(x * x + y * y)
```

#### Good Kirana Code

```kirana
# kirana: language=en
from kirana.math import sqrt

def norm2(x: float, y: float) -> float:
    return sqrt(x * x + y * y)
```

#### Configuration / Suppression

```json
{
  "disabledRules": ["W001"]
}
```

---

### `W002` — Tab Indentation Found

- **Severity**: `error`
- **Detection**: Scans every line for any literal tab character (`\t`).

#### Why It Matters
KiranaLang is indentation-delimited. Mixing tabs and spaces causes subtle block-structure bugs and inconsistent visual alignment across editors, diff viewers, and terminals. KEP-001 mandates **4 spaces per indentation level** and treats tabs as a hard `error`.

#### Bad Kirana Code

```kirana
# kirana: language=en
def greet(name: str) -> str:
	return "Hello, " + name   # W002: tab character used for indentation
```

#### Good Kirana Code

```kirana
# kirana: language=en
def greet(name: str) -> str:
    return "Hello, " + name   # 4 spaces
```

#### Configuration / Suppression
Configure your editor to insert 4 spaces on Tab (`"editor.insertSpaces": true, "editor.tabSize": 4`). Suppression is strongly discouraged, though supported via `"disabledRules": ["W002"]`.

---

### `W003` — Line Exceeds `maxLineLength`

- **Severity**: `info`
- **Detection**: Flags any line whose character length exceeds `cfg["maxLineLength"]` (default **`140`** characters in `config.krn`).

#### Why It Matters
Overly long lines force horizontal scrolling in code reviews, side-by-side diffs, split editor panes, and documentation snippets. Wrapping long argument lists or extracting intermediate variables improves clarity immediately.

#### Bad Kirana Code

```kirana
# kirana: language=en
# W003: Single line > 140 characters
result = generate_reports(raw_report, "dist/reports/nightly_dashboard.html", "dist/reports/nightly_metrics.json", "dist/reports/nightly_junit.xml", "Nightly Verification Suite")
```

#### Good Kirana Code

```kirana
# kirana: language=en
result = generate_reports(
    raw_report,
    "dist/reports/nightly_dashboard.html",
    "dist/reports/nightly_metrics.json",
    "dist/reports/nightly_junit.xml",
    "Nightly Verification Suite"
)
```

#### Configuration / Suppression
Raise or tighten the threshold via `maxLineLength` in `kiranalint.json`, or disable `W003` entirely:

```json
{
  "maxLineLength": 120
}
```

```json
{
  "disabledRules": ["W003"]
}
```

---

### `W004` — File Exceeds `maxFileLines` Modularity Budget

- **Severity**: `warning`
- **Detection**: Flags any `.krn` file whose total line count exceeds `cfg["maxFileLines"]` (default **`450`** lines in `config.krn`).

#### Why It Matters
Large monolithic files tangle unrelated concerns, slow down code navigation, increase merge conflicts, and are harder to test in isolation. KEP-001 encourages cohesive, single-responsibility modules (for example, separating `schema.krn`, `html_theme.krn`, and `html_reporter.krn`).

#### Bad Kirana Code

```kirana
# kirana: language=en
# app.krn — 620 lines mixing DB models, HTTP parsing, business logic, and UI views
# W004: File has 620 lines (KEP-001 limit: 450)
```

#### Good Kirana Code

```text
src/
├── models.krn      # 110 lines — data schemas
├── service.krn     # 185 lines — business logic
└── views.krn       # 210 lines — UI rendering
```

#### Configuration / Suppression
Tune `maxFileLines` in `kiranalint.json` (or disable `W004` for generated code tables):

```json
{
  "maxFileLines": 500
}
```

```json
{
  "disabledRules": ["W004"]
}
```

---

### `W005` — KEP-001 Naming Conventions (`PascalCase` Classes, `snake_case` Functions)

- **Severity**: `warning`
- **Detection**:
  - Every `class <Name>` must match `^_?[A-Z][a-zA-Z0-9]*$` (`PascalCase`, with an optional single leading `_` for private classes).
  - Every `def <name>(...)` (excluding dunder methods starting with `__`, such as `__init__`, `__enter__`, `__exit__`) must match `^_?_?[a-z][a-z0-9_]*_?_?$` (`snake_case`, allowing leading/trailing `_` for private helpers).

#### Why It Matters
Consistent casing makes types immediately distinguishable from functions and methods at a glance—both in source files and in auto-generated `KiranaDoc` API references.

#### Bad Kirana Code

```kirana
# kirana: language=en
class image_loader:              # W005: Class should use PascalCase
    def LoadFile(path: str):     # W005: Function should use snake_case
        return path
```

#### Good Kirana Code

```kirana
# kirana: language=en
class ImageLoader:
    def __init__(root_dir: str):
        self.root_dir = root_dir

    def load_file(path: str) -> str:
        return self._resolve(path)

    def _resolve(path: str) -> str:
        return self.root_dir + "/" + path
```

#### Configuration / Suppression
If wrapping an external C/COM API whose names must mirror upstream camelCase symbols:

```json
{
  "disabledRules": ["W005"]
}
```

---

## KEP-002 KDoc Documentation Rules (`D001`–`D002`)

### `D001` — Missing `##` KDoc Comment on Public Class or Function

- **Severity**: `info`
- **Detection**: Active only when `requireKdoc` is `true` (via `--kdoc` CLI flag or `"requireKdoc": true` in `kiranalint.json`). Flags any public `class` or `def` (whose name does **not** start with `_`) that does not have a `##` KDoc line immediately above its declaration (`lines[i - 1]`).

#### Why It Matters
**KiranaDoc** extracts `##` KEP-002 comments directly from `.krn` source files to build searchable API reference pages. Enforcing `D001` on reusable libraries guarantees that every public class, method, and function ships with clear, structured documentation—at **0 bytes** of runtime memory cost (KiranaLang strips `##` comments at lex time).

#### Bad Kirana Code

```kirana
# kirana: language=en
# D001 (with --kdoc): Public function 'clamp_score' is missing a '##' KDoc comment
def clamp_score(value: float, lo: float, hi: float) -> float:
    if value < lo:
        return lo
    if value > hi:
        return hi
    return value
```

#### Good Kirana Code

```kirana
# kirana: language=en
## Clamps a numeric score into the inclusive `[lo, hi]` interval.
## @param value: Input score.
## @param lo: Lower bound.
## @param hi: Upper bound.
## @returns Clamped float score.
def clamp_score(value: float, lo: float, hi: float) -> float:
    if value < lo:
        return lo
    if value > hi:
        return hi
    return value
```

#### Configuration / Suppression
- **Opt-in by default**: `requireKdoc` defaults to `false`.
- **Enable in CI / libraries**: Run `kiranalint src/ --kdoc` or set `"requireKdoc": true` in `kiranalint.json`.
- **Mark internal helpers private**: Prefix internal helpers with `_` (e.g., `def _normalize()`), which `D001` automatically skips.
- **Suppress explicitly**: Add `"D001"` to `"disabledRules"`.

---

### `D002` — Stale or Mismatched KDoc `@param` Tag

- **Severity**: `error`
- **Detection**: **Always active** (even when `requireKdoc` is `false`, unless `D002` is explicitly disabled). Walks upward through contiguous `##` lines directly above every `def`, extracts each `## @param <name>:` tag, parses the function's parameter names (stripping `*`, type annotations `: T`, and default values `= val`), and emits an **`error`** on the exact `@param` line if `<name>` does not exist in the function signature.

#### Why It Matters
Out-of-date parameter documentation is worse than missing documentation—it actively misleads API consumers and breaks generated `KiranaDoc` parameter tables after refactors. Making `D002` an always-on `error` catches renamed or removed parameters the instant a PR is opened.

#### Bad Kirana Code

```kirana
# kirana: language=en
## Computes the square root of a positive float.
## @param wrong_name: Input number.   # D002 ERROR: 'wrong_name' is not a parameter of 'compute_root'
## @returns Square root as float.
def compute_root(x: float) -> float:
    return x
```

#### Good Kirana Code

```kirana
# kirana: language=en
## Computes the square root of a positive float.
## @param x: Input number.
## @returns Square root as float.
def compute_root(x: float) -> float:
    return x
```

#### Configuration / Suppression
Always fix the `@param` name to match the real signature. To suppress only in exceptional cases:

```json
{
  "disabledRules": ["D002"]
}
```

---

## Recommended CI Profiles

### Application Repository (Fast Safety + Style Gate)

```bash
kiranalint src/ --strict
```

Checks `E001`–`E005`, `W001`–`W005`, and always-on `D002`, failing on any error or warning.

### Reusable Library / SDK (Full KEP-001 + KEP-002 API Docs Gate)

```bash
kiranalint src/ --strict --kdoc
```

Enforces all correctness and style rules plus `D001` public `##` KDoc coverage for `KiranaDoc` publishing.

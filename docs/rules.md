# KiranaLint Rule Reference (KEP-001 & KEP-002)

Complete reference for all 12 static analysis rules in KiranaLint (`E001`–`E005`, `W001`–`W005`, `D001`–`D002`), including severities, false-positive protections, bad vs. good KiranaLang examples, and suppression options.

KiranaLint enforces **KEP-001 (Style & Correctness)** and **KEP-002 (`##` KDoc Documentation)** across three rule families:

- **`E001`–`E005` — Correctness & Safety (`rules_correctness.krn`)**: Internal intrinsic leaks, silent exception swallowing, built-in shadowing, loop-variable lambda capture traps, and unused imports.
- **`W001`–`W005` — Style & Maintainability (`rules_style.krn`)**: Language headers, 4-space indentation, line length, file length budgets, and naming conventions.
- **`D001`–`D002` — KDoc Verification (`rules_style.krn`)**: Public API `##` KDoc coverage and `@param` signature validation.

> [!NOTE]
> Before rule analysis runs, KiranaLint masks string literals (single, double, and triple-quoted) and `#` comments while keeping f-string `{expr}` interiors visible. As a result, comments and literal text never trigger false positives. If a discovered `.krn` file cannot be read from disk, `engine.krn` emits an engine-level **`E000`** (`error`) diagnostic.

---

## Rule Summary

| Code | Severity | Trigger Condition | Default |
| :--- | :---: | :--- | :---: |
| `E001` | **Warning** | Direct call to internal `__kirana_*(` intrinsic outside `lib/kirana/` | Enabled |
| `E002` | **Warning** | `except:` / `tappu:` / `ತಪ್ಪು:` followed by `pass` / `bidu` / `ಬಿಡು` | Enabled |
| `E003` | **Error** | Assignment shadowing a language built-in (`int`, `str`, `list`, `sankhye`, `ಸಂಖ್ಯೆ`, ...) | Enabled |
| `E004` | **Error** | `lambda` inside a `for`/`prati`/`ಪ್ರತಿ` loop capturing a loop variable by reference | Enabled |
| `E005` | **Warning** | Imported symbol in `from ... import ...` (including multi-line) never used in file | Enabled |
| `W001` | **Warning** | Line 1 missing `# kirana: language=en`, `kn`, or `knu` | Enabled |
| `W002` | **Error** | Literal tab character (`\t`) in code or indentation | Enabled |
| `W003` | **Info** | Line length exceeds `maxLineLength` (default: `120`) | Enabled |
| `W004` | **Warning** | Line count exceeds `maxFileLines` (default: `450`) | Enabled |
| `W005` | **Warning** | Latin `class` not in `PascalCase` or non-dunder `def` not in `snake_case` | Enabled |
| `D001` | **Info** | Public `class` or `def` (not starting with `_`) missing `##` KDoc above it/decorators | Opt-in (`--kdoc`) |
| `D002` | **Error** | KDoc `@param <name>:` does not match any parameter in the function signature | **Always On** |

---

## Suppressing or Tuning Rules (`kiranalint.json`)

```json
{
  "maxLineLength": 120,
  "maxFileLines": 450,
  "requireKdoc": false,
  "strict": false,
  "disabledRules": [],
  "ignorePaths": [".git", ".kirana", "dist", "zig-out", ".zig-cache", "node_modules"]
}
```

- Disable specific rules globally by adding their codes to `"disabledRules"`.
- Exclude directories by adding folder names to `"ignorePaths"`.
- Require `##` KDoc on public APIs via `--kdoc` or `"requireKdoc": true`.
- Fail builds on warnings via `--strict` or `"strict": true`.

---

## Correctness & Safety Rules (`E001`–`E005`)

### `E001` — Raw Internal `__kirana_*` Intrinsic Call

- **Severity**: `warning`
- **Detection**: Finds every `__kirana_<name>(` call on masked lines (including multiple calls on the same line). Exempted only when the normalized path starts with `lib/kirana/` or contains `/lib/kirana/`.

#### Why It Matters
Internal `__kirana_*` intrinsics are private compiler and runtime hooks whose signatures can change between releases. Standard library wrappers (`kirana.path`, `kirana.files`, `kirana.ffi`, `kirana.sys`) provide stable, typed, VM- and AOT-compatible APIs.

#### Bad

```kirana
# kirana: language=en
def load_settings(path: str) -> str:
    if __kirana_file_exists(path):        # E001
        return __kirana_read_text(path)   # E001
    return "{}"
```

#### Good

```kirana
# kirana: language=en
from kirana.path import exists, read_text

def load_settings(path: str) -> str:
    if exists(path):
        return read_text(path)
    return "{}"
```

#### Suppression

```json
{ "disabledRules": ["E001"] }
```

---

### `E002` — Silent `except: pass` Block

- **Severity**: `warning`
- **Detection**: Triggers when an exception handler (`except:` / `tappu:` / `ತಪ್ಪು:`) is followed by an indented `pass` / `bidu` / `ಬಿಡು` (ignoring intervening blank or comment-only lines).

#### Why It Matters
Silently discarding exceptions hides I/O failures, malformed inputs, and bugs without leaving any trace in logs or UI notifications.

#### Bad

```kirana
# kirana: language=en
from kirana.path import read_text

def load_theme(path: str) -> str:
    css = ""
    try:
        css = read_text(path)
    except:      # E002
        pass
    return css
```

#### Good

```kirana
# kirana: language=en
from kirana.path import read_text

def load_theme(path: str) -> str:
    css = ""
    try:
        css = read_text(path)
    except err:
        print("Theme load warning (" + path + "): " + str(err))
    return css
```

#### Suppression

```json
{ "disabledRules": ["E002"] }
```

---

### `E003` — Shadowing Built-In Functions or Types

- **Severity**: `error`
- **Detection**: Flags assignments (`=`, excluding `==`) whose left-hand identifier is a core built-in in the active language profile:
  - `en`: `int`, `str`, `float`, `bool`, `list`, `dict`, `set`, `len`, `type`, `range`, `print`, `input`
  - `kn`: `sankhye`, `padya`, `dashamsha`, `tarka`, `patti`, `kosha`, `gumpu`, `vidha`, `shreni`, `mudrisu`, `malagu`
  - `knu`: `ಸಂಖ್ಯೆ`, `ಪಠ್ಯ`, `ದಶಾಂಶ`, `ತರ್ಕ`, `ಪಟ್ಟಿ`, `ಕೋಶ`, `ಗುಂಪು`, `ವಿಧ`, `ಶ್ರೇಣಿ`, `ಮುದ್ರಿಸು`, `ಮಲಗು`

#### Why It Matters
Rebinding a built-in name breaks subsequent calls to that type or function in the same scope with confusing runtime errors.

#### Bad

```kirana
# kirana: language=en
def summarize(raw: str) -> str:
    int = 5              # E003
    str = "items: "      # E003
    return str + raw
```

#### Good

```kirana
# kirana: language=en
def summarize(raw: str) -> str:
    count = 5
    prefix = "items: "
    return prefix + str(count) + " " + raw
```

#### Suppression

```json
{ "disabledRules": ["E003"] }
```

---

### `E004` — Loop-Variable Lambda Capture Trap

- **Severity**: `error`
- **Detection**: Maintains a stack of active loop scopes (`for`/`prati`/`ಪ್ರತಿ`) by indentation level, supporting nested loops and tuple targets (`for k, v in pairs:`). Flags any `lambda` whose body references an active loop variable without rebinding it as a lambda parameter.

#### Why It Matters
Lambdas inside a loop capture the loop variable by reference. When deferred callbacks (UI click handlers, timers, event listeners) execute after the loop completes, every callback observes the final iteration's value.

#### Bad

```kirana
# kirana: language=en
def attach_column_buttons(toolbar, set_cols):
    for col in [2, 3, 4]:
        # E004: all callbacks capture 'col' by reference and call set_cols(4)
        toolbar.add_button(str(col) + " Cols", lambda: set_cols(col))
```

#### Good

Bind each iteration's value through a helper function (or rebind it as a lambda parameter for synchronous operations like `map`):

```kirana
# kirana: language=en
def _make_col_handler(set_cols, col_count: int):
    return lambda: set_cols(col_count)

def attach_column_buttons(toolbar, set_cols):
    for col in [2, 3, 4]:
        toolbar.add_button(str(col) + " Cols", _make_col_handler(set_cols, col))
```

#### Suppression

```json
{ "disabledRules": ["E004"] }
```

---

### `E005` — Unused Imported Symbol

- **Severity**: `warning`
- **Detection**: Parses single-line and multi-line parenthesized `from ... import ...` statements (and `inda ... tago ...` / `ಇಂದ ... ತಗೋ ...`), resolves `as` aliases (`aagi` / `ಆಗಿ`), skips `*` and `_`-prefixed private aliases, and checks a single-pass identifier frequency map built over all non-import code lines (including f-string `{expr}` blocks).

#### Why It Matters
Unused imports clutter module interfaces, add unnecessary compile work, and mislead readers about actual dependencies.

#### Bad

```kirana
# kirana: language=en
from kirana.math import (
    sqrt,
    sin,   # E005: unused
)

def hypotenuse(a: float, b: float) -> float:
    return sqrt(a * a + b * b)
```

#### Good

```kirana
# kirana: language=en
from kirana.math import sqrt

def hypotenuse(a: float, b: float) -> float:
    return sqrt(a * a + b * b)
```

#### Suppression
Prefix intentional re-exports with `_` (`from mod import helper as _helper`), or disable globally:

```json
{ "disabledRules": ["E005"] }
```

---

## Style & Maintainability Rules (`W001`–`W005`)

### `W001` — Missing `# kirana: language=` Directive on Line 1

- **Severity**: `warning`
- **Detection**: Strips UTF-8 BOM and `\r` from line 1 and verifies an exact `# kirana: language=en`, `# kirana: language=kn`, or `# kirana: language=knu` directive.

#### Bad

```kirana
from kirana.math import sqrt   # W001: missing language header on line 1

def norm2(x: float, y: float) -> float:
    return sqrt(x * x + y * y)
```

#### Good

```kirana
# kirana: language=en
from kirana.math import sqrt

def norm2(x: float, y: float) -> float:
    return sqrt(x * x + y * y)
```

---

### `W002` — Tab Character in Code or Indentation

- **Severity**: `error`
- **Detection**: Checks masked lines for literal `\t` characters. Tabs inside string literals or `#` comments do not trigger `W002`.

#### Bad

```kirana
# kirana: language=en
def greet(name: str) -> str:
	return "Hello, " + name   # W002: tab character
```

#### Good

```kirana
# kirana: language=en
def greet(name: str) -> str:
    return "Hello, " + name   # 4 spaces
```

---

### `W003` — Line Exceeds `maxLineLength`

- **Severity**: `info`
- **Detection**: Flags lines longer than `maxLineLength` (default **`120`** characters per KEP-001; overridable via `kiranalint.json` or `--max-line-length <N>`).

#### Bad

```kirana
# kirana: language=en
result = generate_reports(raw_report, "dist/reports/nightly_dashboard.html", "dist/reports/nightly_metrics.json", "Nightly Suite")
```

#### Good

```kirana
# kirana: language=en
result = generate_reports(
    raw_report,
    "dist/reports/nightly_dashboard.html",
    "dist/reports/nightly_metrics.json",
    "Nightly Suite"
)
```

---

### `W004` — File Exceeds `maxFileLines` Budget

- **Severity**: `warning`
- **Detection**: Flags any `.krn` file whose line count exceeds `maxFileLines` (default **`450`** lines).

Keep modules cohesive and single-purpose by splitting large files into focused modules (e.g., `models.krn`, `service.krn`, `views.krn`). Adjust `maxFileLines` in `kiranalint.json` if needed.

---

### `W005` — KEP-001 Naming Conventions

- **Severity**: `warning`
- **Detection**: Applies to Latin identifiers only (non-Latin Kannada Unicode identifiers in `knu` files are never flagged):
  - Classes (`class` / `roopa`) must match `^_?[A-Z][a-zA-Z0-9]*$` (`PascalCase`).
  - Non-dunder functions (`def` / `kriya`, excluding `__init__`, `__enter__`, etc.) must match `^_?_?[a-z][a-z0-9_]*_?_?$` (`snake_case`).

#### Bad

```kirana
# kirana: language=en
class image_loader:            # W005
    def LoadFile(path: str):   # W005
        return path
```

#### Good

```kirana
# kirana: language=en
class ImageLoader:
    def __init__(root_dir: str):
        self.root_dir = root_dir

    def load_file(path: str) -> str:
        return self._resolve(path)
```

---

## KEP-002 KDoc Documentation Rules (`D001`–`D002`)

### `D001` — Missing `##` KDoc Comment on Public Declaration

- **Severity**: `info`
- **Detection**: Active when `--kdoc` is passed or `"requireKdoc": true` is set. Checks every public `class`/`roopa`/`ರೂಪ` and `def`/`kriya`/`ಕ್ರಿಯೆ` (names not starting with `_`). Walks past any `@decorator` lines directly above the declaration to look for `##` KDoc lines.

#### Bad

```kirana
# kirana: language=en
def clamp_score(value: float, lo: float, hi: float) -> float:   # D001 with --kdoc
    if value < lo:
        return lo
    return hi if value > hi else value
```

#### Good

```kirana
# kirana: language=en
## Clamps a numeric score into the inclusive `[lo, hi]` interval.
## @param value: Input score.
## @param lo: Lower bound.
## @param hi: Upper bound.
## @returns Clamped float score.
@pure
def clamp_score(value: float, lo: float, hi: float) -> float:
    if value < lo:
        return lo
    return hi if value > hi else value
```

---

### `D002` — Stale or Mismatched KDoc `@param` Tag

- **Severity**: `error`
- **Detection**: **Always active** (unless `"D002"` is in `disabledRules`). Skips `@decorator` lines above a function, reads all contiguous `## @param <name>:` lines, accumulates single-line or multi-line `def(...)` signatures across balanced parentheses (handling nested type generics and default tuples), and emits an `error` if `<name>` is not in the parameter list.

#### Bad

```kirana
# kirana: language=en
## Computes the square root of a positive float.
## @param wrong_name: Input number.   # D002 ERROR
def compute_root(x: float) -> float:
    return x
```

#### Good

```kirana
# kirana: language=en
## Computes the square root of a positive float.
## @param x: Input number.
def compute_root(x: float) -> float:
    return x
```

---

## Recommended CI Gates

```bash
# Application repositories: correctness + style + always-on D002
kiranalint --strict src/

# Reusable libraries & SDKs: full KEP-001 + KEP-002 API doc enforcement
kiranalint --strict --kdoc src/
```

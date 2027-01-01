# Style & KDoc Rules Reference (`W001`–`W005`, `D001`–`D002`)

Complete reference for KiranaLint's KEP-001 style rules (`W001`–`W005`) and KEP-002 KDoc rules (`D001`–`D002`), with exact triggers and examples.

All seven rules are implemented in `src/rules_style.krn` (`check_style_and_kdoc`).

## Summary

| Code | Severity | Default | Summary |
| :--- | :---: | :---: | :--- |
| [`W001`](#w001-missing-language-directive) | `warning` | On | Line 1 missing `# kirana: language=en`, `kn`, or `knu`. |
| [`W002`](#w002-tab-character-in-code) | `error` | On | Literal tab (`\t`) in code or indentation. |
| [`W003`](#w003-line-length-limit) | `info` | On | Raw line exceeds `maxLineLength` (default `120`). |
| [`W004`](#w004-file-length-budget) | `warning` | On | Non-KDoc line count exceeds `maxFileLines` (default `450`). |
| [`W005`](#w005-naming-conventions) | `warning` | On | Latin class not `PascalCase` or non-dunder Latin function not `snake_case`. |
| [`D001`](#d001-missing-kdoc-on-public-declaration) | `info` | Opt-in (`--kdoc`) | Public class or function missing `##` KDoc directly above it/decorators. |
| [`D002`](#d002-mismatched-kdoc-param-tag) | `error` | **Always On** | KDoc `## @param <name>:` does not match any parameter in the function signature. |

---

## Style & Maintainability Rules (`W001`–`W005`)

### `W001`: Missing Language Directive

- **Severity**: `warning`
- **Default**: Enabled

#### Exact Trigger Condition

`lang.parse_language_header(lines)` strips any leading UTF-8 BOM (`U+FEFF`), removes `\r`, trims whitespace on line 1, and checks for `# kirana: language=` followed by `en`, `kn`, or `knu`. If line 1 is missing this directive or uses any other value, `W001` is reported at `line=1, col=1`.

#### Non-Compliant

```kirana
# Regular comment on line 1
# kirana: language=en
x = 1
```

#### Compliant

```kirana
# kirana: language=en
# Regular comment on line 2
x = 1
```

---

### `W002`: Tab Character in Code

- **Severity**: `error`
- **Default**: Enabled

#### Exact Trigger Condition

Searches every **masked** line for a literal `\t` character (`mln.find("\t") >= 0`) and reports `W002` at the 1-based column of the first tab on that line. Because masking blanks out string literals and `#` comments, `\t` inside `"a\tb"` or `# tab	comment` never triggers `W002`.

#### Non-Compliant

```kirana
# kirana: language=en
def square(x: int) -> int:
	return x * x   # W002: leading tab
```

#### Compliant

```kirana
# kirana: language=en
def square(x: int) -> int:
    msg = "col1\tcol2"   # OK: tab inside string literal
    return x * x
```

---

### `W003`: Line Length Limit

- **Severity**: `info`
- **Default**: Enabled (`maxLineLength = 120`)

#### Exact Trigger Condition

Measures the raw line's codepoint length (`ln.length()`, including comments, KDoc lines, and string literals). If `ln.length() > maxLineLength`, `W003` is reported at `col = maxLineLength + 1`.

A line of exact length `120` passes under the default limit; `121` triggers `W003`. Override via `kiranalint.json` (`"maxLineLength"`) or `--max-line-length <N>`.

#### Non-Compliant

```kirana
# kirana: language=en
msg = "This string literal plus variable assignment intentionally exceeds one hundred and twenty characters on a single line."
```

#### Compliant

```kirana
# kirana: language=en
msg = (
    "Split long strings or argument lists across lines "
    + "so every line stays within maxLineLength."
)
```

---

### `W004`: File Length Budget

- **Severity**: `warning`
- **Default**: Enabled (`maxFileLines = 450`)

#### Exact Trigger Condition

Counts all lines in `lines` whose trimmed text does **not** start with `##` (`_count_non_kdoc_lines`). If that non-KDoc line count exceeds `cfg["maxFileLines"]`, `W004` is reported at the last line of the file (`line = lines.length(), col = 1`).

#### Key Properties

- **Trailing newline accuracy**: `engine.lint_source` strips one trailing `\n` before splitting, so a 3-line file ending in `\n` has 3 lines, not 4.
- **KDoc blocks are excluded**: Writing thorough `##` KDoc descriptions and multi-scenario `@example` blocks does not count against `maxFileLines`.
- **Executable code, blank lines, and `#` inline comments** count toward `maxFileLines`.

#### Non-Compliant vs. Compliant

A module with 500 lines of code and `maxFileLines: 450` triggers `W004`—split cohesive responsibilities into smaller files. A module with 200 lines of code and 300 lines of `##` KDoc comments has 200 non-KDoc lines and passes cleanly.

---

### `W005`: Naming Conventions

- **Severity**: `warning`
- **Default**: Enabled

#### Exact Trigger Condition

Applies only to **Latin identifiers** (`diag.is_latin_ident(name)` returns `true`, meaning every codepoint is `< 128`). Non-Latin Kannada Unicode (`knu`) identifiers are never flagged.

- **Classes (`class` / `roopa` / `ರೂಪ`)**: Must match `^_?[A-Z][a-zA-Z0-9]*$` (`PascalCase`, with an optional single leading `_` for private classes).
- **Functions (`def` / `kriya` / `ಕ್ರಿಯೆ`)**: Dunder names starting with `__` (such as `__init__`, `__enter__`) are exempt. All other Latin function names must match `^_?_?[a-z][a-z0-9_]*_?_?$` (`snake_case`, allowing up to two leading/trailing underscores).

#### Non-Compliant

```kirana
# kirana: language=en
class user_profile:             # W005: not PascalCase
    def FetchAccount(id: int):  # W005: not snake_case
        return id
```

#### Compliant

```kirana
# kirana: language=en
class UserProfile:
    def __init__(user_id: int):
        self.user_id = user_id

    def fetch_account(user_id: int) -> int:
        return user_id
```

---

## KEP-002 KDoc Rules (`D001`–`D002`)

### `D001`: Missing KDoc on Public Declaration

- **Severity**: `info`
- **Default**: Opt-in (active when `--kdoc` is passed or `"requireKdoc": true`)

#### Exact Trigger Condition

Checks every class (`class` / `roopa` / `ರೂಪ`) and function (`def` / `kriya` / `ಕ್ರಿಯೆ`) whose name does **not** start with `_`.

To find the KDoc block, `_kdoc_anchor_index` walks upward from the line above the declaration, skipping:

- Single-line `@decorator` lines, and
- Multi-line parenthesized decorator calls ending in `)` whose opening line starts with `@`.

If the line immediately above the declaration (or above its decorator stack) does not start with `##` after stripping leading whitespace, `D001` is reported at `col = 1` on the declaration line.

#### Non-Compliant (with `--kdoc`)

```kirana
# kirana: language=en
@cached
class TokenStore:                # D001
    def get_token(key: str):     # D001
        return key
```

#### Compliant (with `--kdoc`)

```kirana
# kirana: language=en
## Stores short-lived access tokens by key.
@cached
class TokenStore:
    ## Retrieves the cached token for `key`.
    ## @param key: Lookup identifier.
    def get_token(key: str):
        return key

    def _internal_evict():       # Private: exempt from D001
        return none
```

> [!WARNING]
> Do not insert a blank line between `##` KDoc lines and the `def`/`class` (or `@decorator`) below them. A blank line breaks `_has_kdoc_above` and triggers `D001`.

---

### `D002`: Mismatched KDoc `@param` Tag

- **Severity**: `error`
- **Default**: **Always On** (even when `requireKdoc` is `false`, unless `"D002"` is in `disabledRules`)

#### Exact Trigger Condition

For every function declaration (`def` / `kriya` / `ಕ್ರಿಯೆ`) with a valid opening `(`:

1. Walks above any `@decorator` stack via `_kdoc_anchor_index` and collects every contiguous `##` line directly above.
2. Extracts parameter names from lines matching `## @param <ident>:` (requiring whitespace after `@param`, a valid identifier via `is_ident_start`/`is_ident_char`, and a trailing `:`).
3. Collects the function's full parameter list across single-line or multi-line balanced parentheses (`_collect_def_sig`), splitting top-level commas while respecting nested `(...)`, `[...]`, and `{...}` in type annotations and default values, then stripping leading `*`, type annotations (`:...`), and default expressions (`=...`).
4. For every extracted `@param <name>:` not present in the signature parameter set, emits `D002` (`error`) on the exact line of the stale `## @param` tag at `col = 1`.

#### Multi-Line Signature & Decorator Example (Compliant)

```kirana
# kirana: language=en
## Formats pairs with a custom separator.
## @param items: List of integer pairs.
## @param sep: Output delimiter string.
@route("/format")
def format_pairs(
    items: list[tuple[int, int]] = (1, 2),
    sep: str = ",",
) -> str:
    return sep
```

#### Non-Compliant

```kirana
# kirana: language=en
## Runs a background job.
## @param ghost: Renamed parameter that no longer exists.   # D002 ERROR on this line
@logged
def run_job(task_id: int):
    return task_id
```

#### Important Caveat About `@example` Blocks

Because `_extract_kdoc_params` inspects every contiguous `##` line above a function for `## @param <name>:`, avoid writing raw `## @param fake_name:` lines inside an `@example` block of another function's KDoc—they would be checked against the outer function's signature.

## Related Documentation

- Correctness rules: [Correctness and safety rules reference](../reference/rules-correctness.md).
- Configuration options and inline suppressions: [Configuration reference](../reference/configuration.md).
- Why `W004` excludes KDoc lines and why `D002` is always active: [KEP-001 and KEP-002 design](../topics/kep-001-and-kep-002.md).

# How to Fix Common KiranaLint Errors

Before-and-after recipes for resolving every KiranaLint diagnostic across correctness (`E001`–`E005`), style (`W001`–`W005`), and KDoc (`D001`–`D002`).

Use this guide as a quick lookup when KiranaLint flags a line in your editor or CI output. For exact trigger logic and edge cases, see the rule reference pages linked at the bottom.

## Correctness & Safety (`E001`–`E005`)

### `E001`: Replace Raw `__kirana_*` Intrinsics with Stdlib Wrappers

**Before:**

```kirana
# kirana: language=en
def read_cfg(path: str) -> str:
    if __kirana_file_exists(path):
        return __kirana_read_text(path)
    return "{}"
```

**After:**

```kirana
# kirana: language=en
from kirana.path import exists, read_text

def read_cfg(path: str) -> str:
    if exists(path):
        return read_text(path)
    return "{}"
```

Only files whose path starts with `lib/kirana/` or contains `/lib/kirana/` are exempt from `E001`.

### `E002`: Handle or Log Exceptions Instead of `except: pass`

**Before:**

```kirana
# kirana: language=en
from kirana.path import read_text

def load_optional(path: str) -> str:
    try:
        return read_text(path)
    except:
        pass
    return ""
```

**After:**

```kirana
# kirana: language=en
from kirana.path import exists, read_text

def load_optional(path: str) -> str:
    if not exists(path):
        return ""
    try:
        return read_text(path)
    except err:
        print("Read warning (" + path + "): " + str(err))
        return ""
```

### `E003`: Rename Variables That Shadow Built-ins

**Before:**

```kirana
# kirana: language=en
def format_items(raw: list) -> str:
    str = ", "
    list = raw.length()
    return str + str(list)
```

**After:**

```kirana
# kirana: language=en
def format_items(raw: list) -> str:
    sep = ", "
    count = raw.length()
    return sep + str(count)
```

In Kannada files, the same rule catches `sankhye = ...` (`kn`) and `ಸಂಖ್ಯೆ = ...` (`knu`).

### `E004`: Bind Loop Variables by Value Instead of Capturing in a `lambda`

**Before:**

```kirana
# kirana: language=en
def build_handlers(buttons: list, on_click):
    handlers = []
    for idx in [0, 1, 2]:
        handlers.append(lambda: on_click(idx))
    return handlers
```

**After (factory helper for deferred callbacks):**

```kirana
# kirana: language=en
def _make_handler(on_click, index: int):
    return lambda: on_click(index)

def build_handlers(buttons: list, on_click):
    handlers = []
    for idx in [0, 1, 2]:
        handlers.append(_make_handler(on_click, idx))
    return handlers
```

**After (rebound lambda parameter for synchronous `map`/`filter`):**

```kirana
# kirana: language=en
for x in rows:
    doubled = items.map(lambda x: x * 2)
```

Rebinding `x` as a parameter of the `lambda` itself satisfies `E004` because the outer loop variable is no longer captured.

### `E005`: Remove Unused Imports (or Prefix Intentional Re-exports)

**Before:**

```kirana
# kirana: language=en
from kirana.math import (
    sqrt,
    sin,
    cos,
)

def hypot(a: float, b: float) -> float:
    return sqrt(a * a + b * b)
```

**After:**

```kirana
# kirana: language=en
from kirana.math import sqrt

def hypot(a: float, b: float) -> float:
    return sqrt(a * a + b * b)
```

If a module intentionally imports a symbol solely for re-export or side effects, alias it with a leading underscore (`from mod import helper as _helper`) or add `# kiranalint: ignore E005` on the import line.

## Style & Maintainability (`W001`–`W005`)

### `W001`: Add the Language Directive on Line 1

**Before:**

```kirana
from kirana.path import exists
```

**After:**

```kirana
# kirana: language=en
from kirana.path import exists
```

Use `en`, `kn`, or `knu`. Blank lines or comments before the directive still trigger `W001`; it must be line 1.

### `W002`: Replace Tabs with Four Spaces

**Before:**

```kirana
# kirana: language=en
def add(a: int, b: int) -> int:
	return a + b
```

**After:**

```kirana
# kirana: language=en
def add(a: int, b: int) -> int:
    return a + b
```

Tabs inside string literals (`"col1\tcol2"`) and `#` comments are masked and never trigger `W002`.

### `W003`: Wrap Lines Longer Than `maxLineLength`

**Before:**

```kirana
# kirana: language=en
summary = build_report(source_path, target_directory, include_kdoc_checks, strict_mode_enabled, output_json_format)
```

**After:**

```kirana
# kirana: language=en
summary = build_report(
    source_path,
    target_directory,
    include_kdoc_checks,
    strict_mode_enabled,
    output_json_format
)
```

### `W004`: Split Large Modules by Responsibility

When a file's non-KDoc line count exceeds `maxFileLines` (default `450`), split cohesive groups of helpers into separate modules (for example, separating argument parsing, config loading, and rule execution as KiranaLint itself does in `src/`).

Because `W004` ignores lines starting with `##`, you never need to trim KDoc documentation to satisfy `W004`.

### `W005`: Follow `PascalCase` for Classes and `snake_case` for Functions

**Before:**

```kirana
# kirana: language=en
class report_builder:
    def RenderHTML(data: dict) -> str:
        return str(data)
```

**After:**

```kirana
# kirana: language=en
class ReportBuilder:
    def render_html(data: dict) -> str:
        return str(data)
```

Dunder methods (`__init__`, `__enter__`) and non-Latin Unicode identifiers (`knu`) are exempt from `W005`.

## KDoc Validation (`D001`–`D002`)

### `D001`: Add `##` KDoc Directly Above Public Declarations

**Before:**

```kirana
# kirana: language=en
@cached
def parse_port(raw: str) -> int:
    return int(raw)
```

**After:**

```kirana
# kirana: language=en
## Parses a TCP port string into an integer.
## @param raw: Decimal port string (e.g. `"8080"`).
## @returns Parsed integer port number.
@cached
def parse_port(raw: str) -> int:
    return int(raw)
```

Place `##` lines directly above the declaration or directly above its `@decorator` stack with no blank line in between. Private helpers prefixed with `_` are exempt from `D001`.

### `D002`: Sync `@param` Names with the Function Signature

**Before:**

```kirana
# kirana: language=en
## Joins a prefix and suffix with a slash.
## @param base: Leading segment.
## @param leaf: Trailing segment.
def join_slug(prefix: str, suffix: str) -> str:
    return prefix + "/" + suffix
```

**After:**

```kirana
# kirana: language=en
## Joins a prefix and suffix with a slash.
## @param prefix: Leading segment.
## @param suffix: Trailing segment.
def join_slug(prefix: str, suffix: str) -> str:
    return prefix + "/" + suffix
```

Note that KiranaLint strips leading `*` / `**`, type annotations (`: type`), and defaults (`= val`) when extracting signature parameters, so `## @param args:` matches `*args: str` cleanly.

## Related Documentation

- Exact specification of `E001`–`E005`: [Correctness rules reference](../reference/rules-correctness.md).
- Exact specification of `W001`–`W005` and `D001`–`D002`: [Style and KDoc rules reference](../reference/rules-style-and-kdoc.md).
- Suppressing rules per project or per line: [How to configure KiranaLint per project](../how-to/configure-per-project.md).

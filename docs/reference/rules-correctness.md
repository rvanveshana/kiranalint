# Correctness & Safety Rules Reference (`E001`–`E005`)

Complete reference for KiranaLint's KEP-001 correctness rules (`E001`–`E005`), covering exact trigger logic, exemptions, edge cases, and examples.

All five rules are implemented in `src/rules_correctness.krn` (`check_correctness`) and operate on string- and comment-masked lines from `lang.mask_lines`, so comments and string literal text never trigger false positives. F-string `{expr}` interpolation bodies remain unmasked.

## Summary

| Code | Severity | Default | Summary |
| :--- | :---: | :---: | :--- |
| [`E001`](#e001-raw-internal-kirana-intrinsic-call) | `warning` | On | Direct call to internal `__kirana_*(` runtime intrinsic outside `lib/kirana/`. |
| [`E002`](#e002-silent-except-pass) | `warning` | On | Empty exception handler (`except: pass` / `tappu: bidu` / `ತಪ್ಪು: ಬಿಡು`). |
| [`E003`](#e003-built-in-shadowing) | `error` | On | Assignment shadowing a language built-in function or type. |
| [`E004`](#e004-loop-variable-lambda-capture) | `error` | On | `lambda` inside a loop capturing an active loop variable by reference. |
| [`E005`](#e005-unused-import) | `warning` | On | Unused symbol in `from ... import ...` (single-line or multi-line). |

---

## `E001`: Raw Internal `__kirana_*` Intrinsic Call

- **Severity**: `warning`
- **Default**: Enabled (exempt for `lib/kirana/` stdlib paths)

### Exact Trigger Condition

Scans every masked line for occurrences of `__kirana_` that:

1. Start at column 0 or immediately after a non-identifier character (`not is_ident_char(prev)`),
2. Have at least one identifier character after `__kirana_`, and
3. Are followed (after optional spaces or tabs) by `(`.

Multiple intrinsic calls on the same line emit one diagnostic per call at its exact 1-based column.

### Stdlib Exemption

`E001` is automatically disabled only when the normalized file path (`\` converted to `/`) either:

- Starts with `lib/kirana/`, or
- Contains `/lib/kirana/`.

Paths that merely contain a similar substring (such as `my_lib/kirana_extra/io.krn`) are **not** exempt.

### Non-Compliant

```kirana
# kirana: language=en
def read_data(p: str) -> str:
    return __kirana_read_text(p) + __kirana_basename(p)   # 2 E001 warnings
```

### Compliant

```kirana
# kirana: language=en
from kirana.path import basename, read_text

def read_data(p: str) -> str:
    return read_text(p) + basename(p)
```

---

## `E002`: Silent `except: pass`

- **Severity**: `warning`
- **Default**: Enabled

### Exact Trigger Condition

Matches any masked line whose trimmed text is `<kw_except>:` or starts with `<kw_except> ` and ends with `:`, where `<kw_except>` is:

- `en`: `except`
- `kn`: `tappu`
- `knu`: `ತಪ್ಪು`

It then skips any blank or comment-only lines (`mlines[j].strip() == ""`) and checks the first non-empty line `j`. If `mlines[j].strip() == <kw_pass>` (`pass` / `bidu` / `ಬಿಡು`) and `indent_len(mlines[j]) > indent_len(except_line)`, `E002` is emitted on the `except` header line at column `ind + 1`.

### Non-Compliant

```kirana
# kirana: language=en
try:
    load_cache()
except:            # E002 (even with a comment above pass)
    # ignore for now
    pass
```

### Compliant

```kirana
# kirana: language=en
try:
    load_cache()
except err:
    print("Cache warning: " + str(err))
```

---

## `E003`: Built-in Shadowing

- **Severity**: `error`
- **Default**: Enabled

### Exact Trigger Condition

Inspects the leading identifier of each masked trimmed line. If that identifier belongs to the active language profile's `builtins` set and is followed (after optional spaces/tabs) by a single `=` (not `==`), `E003` is emitted on that line at column `ind + 1`.

#### Checked Built-in Names by Language Profile

- **`en`**: `int`, `str`, `float`, `bool`, `list`, `dict`, `set`, `len`, `type`, `range`, `print`, `input`
- **`kn`**: `sankhye`, `padya`, `dashamsha`, `tarka`, `patti`, `kosha`, `gumpu`, `vidha`, `shreni`, `mudrisu`, `malagu`
- **`knu`**: `ಸಂಖ್ಯೆ`, `ಪಠ್ಯ`, `ದಶಾಂಶ`, `ತರ್ಕ`, `ಪಟ್ಟಿ`, `ಕೋಶ`, `ಗುಂಪು`, `ವಿಧ`, `ಶ್ರೇಣಿ`, `ಮುದ್ರಿಸು`, `ಮಲಗು`

### Edge Cases

- Equality comparisons (`if int == str:`) do **not** trigger `E003`.
- Assignments inside strings (`"int = 5"`) or comments (`# int = 5`) are masked and do **not** trigger `E003`.

### Non-Compliant

```kirana
# kirana: language=en
int = 5        # E003
str = "hello"  # E003
```

### Compliant

```kirana
# kirana: language=en
count = 5
label = "hello"
if int == str:
    print(label)
```

---

## `E004`: Loop-Variable Lambda Capture

- **Severity**: `error`
- **Default**: Enabled

### Exact Trigger Condition

Maintains a stack of active loop scopes keyed by leading space indentation (`indent_len`):

1. Whenever a line's indentation is `<=` the top loop's indentation, that loop scope is popped.
2. Any line starting with `<kw_for> ` (`for` / `prati` / `ಪ್ರತಿ`) containing `<kw_in>` (`in` / `alli` / `ಅಲ್ಲಿ`) pushes all identifier targets before `<kw_in>` (excluding `_`) onto the loop stack. Tuple unpacking targets (such as `for r, c in grid:`) push every non-`_` variable.
3. While at least one loop scope is active, every whole-word `lambda` on a masked line is scanned:
   - Parameters between `lambda` and its top-level `:` are extracted (stripping `*`, defaults `=...`, and annotations `:...`) into a `rebound` set.
   - The lambda body extends from `:` until an unbalanced `)`, `]`, `}`, or a top-level `,` (or end of line).
   - For every active loop variable across the entire nested loop stack (deduplicated from innermost to outermost), if the variable appears as an identifier in the lambda body and is **not** in `rebound`, `E004` is emitted at the `lambda`'s 1-based column.

### Non-Compliant

```kirana
# kirana: language=en
for r in rows:
    for c in cols:
        cbs.append(lambda: click(r, c))   # 2 E004 errors (captures r and c)
    cbs.append(lambda: row_only(r))       # 1 E004 error (captures r)
```

### Compliant

```kirana
# kirana: language=en
def _make_cell_cb(r, c):
    return lambda: click(r, c)

for r in rows:
    for c in cols:
        cbs.append(_make_cell_cb(r, c))
    # Rebinding r as a lambda parameter is safe
    doubled = items.map(lambda r: r * 2)
```

---

## `E005`: Unused Import

- **Severity**: `warning`
- **Default**: Enabled

### Exact Trigger Condition

Parses all `from ... import ...` statements (and `kn` `inda ... tago ...` / `knu` `ಇಂದ ... ತಗೋ ...`) on masked lines, including multi-line parenthesized imports (`from mod import (\n    a,\n    b,\n)`):

1. Records every line belonging to a `from ... import` statement in `import_lines`.
2. Splits imported entries by `,`, strips parentheses, resolves `<orig> as <alias>` (`aagi` / `ಆಗಿ`) to `<alias>`, and skips `*` and any symbol starting with `_`.
3. Builds a single-pass identifier frequency table (`count_file_idents`) across all masked lines **not** in `import_lines` (which includes identifiers inside f-string `{expr}` interpolations).
4. Emits `E005` at column `1` on the import line of every imported symbol absent from the frequency table.

### Edge Cases

- **Wildcard imports (`*`)** are skipped.
- **Private aliases (`from mod import tan as _unused_private`)** starting with `_` are intentionally exempt.
- **Same-name module/symbol imports (`from foo import foo`)** are correctly caught as unused because the entire import line is excluded from the usage count.
- **F-string usage (`f"root={sqrt(v)}"`)** counts as used because f-string interpolation bodies remain unmasked.

### Non-Compliant

```kirana
# kirana: language=en
from kirana.math import (
    sqrt,
    sin as sine,
    cos,    # E005: unused
)

def run(x: float) -> str:
    return f"val={sqrt(sine(x))}"
```

### Compliant

```kirana
# kirana: language=en
from kirana.math import (
    sqrt,
    sin as sine,
)

def run(x: float) -> str:
    return f"val={sqrt(sine(x))}"
```

## Related Documentation

- Style and KDoc rules: [Style and KDoc rules reference](../reference/rules-style-and-kdoc.md).
- Quick fix recipes: [How to fix common KiranaLint errors](../how-to/fix-common-errors.md).
- Masking and AST-free mechanics: [Architecture and lexical masking](../topics/architecture-and-masking.md).

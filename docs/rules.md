# KiranaLint Rule Reference (KEP-001 & KEP-002)

KiranaLint enforces **three structured rule families**:
- **`E0xx` — Correctness & Safety**: Bugs, runtime traps, builtin shadowing, and silent failures.
- **`W0xx` — KEP-001 Style & Maintainability**: Naming conventions, file size budgets, formatting, and readability.
- **`D0xx` — KEP-002 KDoc Standards**: Public API documentation quality for `KiranaDoc`.

---

## Complete Rule Summary

| Code | Category | Default Severity | Summary |
| :--- | :--- | :---: | :--- |
| `E001` | Correctness | Error | Shadowing a KiranaLang builtin (`list`, `str`, `dict`, `len`, `print`, `range`, etc.) |
| `E002` | Correctness | Warning | Bare or silent `except:` block swallowing errors without handling or logging |
| `E003` | Correctness | Error | Legacy deprecated syntax (`fn`, `function`, `spawn`, `wait`) |
| `E004` | Correctness | Error | Mutable module-level global read across imported modules (AOT/VM isolation hazard) |
| `E005` | Correctness | Warning | Unused imported symbol |
| `E006` | Correctness | Warning | Direct internal `__kirana_*` host call outside stdlib (prefer `kirana.path`, `kirana.ffi`, etc.) |
| `W001` | Style | Warning | Function or variable name not in `snake_case` (KEP-001) |
| `W002` | Style | Warning | Class name not in `PascalCase` (KEP-001) |
| `W003` | Style | Info | Line exceeds configured `max_line_length` (default `120`) |
| `W004` | Style | Warning | Module exceeds `max_file_lines` modularity budget (default `450`) |
| `W005` | Style | Info | Trailing whitespace or tab indentation (KEP-001 requires 4 spaces) |
| `D001` | KDoc | Info (`--kdoc`) | Public class or function missing a `##` KDoc block (KEP-002) |
| `D002` | KDoc | Info (`--kdoc`) | Missing `@param` tag for documented function parameters |

---

## Correctness Rules (`E001`–`E006`)

### `E001` — Builtin Shadowing
Assigning to a KiranaLang builtin identifier breaks later calls in the same scope and creates confusing `TypeError` bugs.

```kirana
# Bad (E001)
list = [1, 2, 3]
str = "hello"

# Good
items = [1, 2, 3]
label = "hello"
```

### `E002` — Silent Exception Swallowing
Empty `except: pass` blocks hide real failures during debugging and production desktop crashes.

```kirana
# Bad (E002)
try:
    cfg = load_config("app.json")
except:
    pass

# Good
try:
    cfg = load_config("app.json")
except err:
    log_warn("Using default config: " + str(err))
    cfg = default_config()
```

### `E003` — Deprecated Legacy Keywords
KiranaLang standardizes on one canonical English keyword per construct (`def`, `async`, `await`). Legacy aliases (`fn`, `function`, `spawn`, `wait`) are rejected.

```kirana
# Bad (E003)
fn compute(x: int) -> int:
    return x * 2

# Good
def compute(x: int) -> int:
    return x * 2
```

### `E005` — Unused Imports
Unused imports slow compilation and clutter module dependencies.

```kirana
# Bad (E005)
from kirana.path import exists, is_dir, basename

def has_config(p: str) -> bool:
    return exists(p)

# Good
from kirana.path import exists

def has_config(p: str) -> bool:
    return exists(p)
```

---

## Style Rules (`W001`–`W005`, KEP-001)

### `W001` & `W002` — Naming Conventions
- Functions, methods, modules, and variables use **`snake_case`** (`load_user_profile`).
- Classes use **`PascalCase`** (`ImageContext`, `TestSuite`).
- Private helpers begin with a single underscore (`_parse_header`).

```kirana
# Bad (W001, W002)
class image_loader:
    def LoadFile(FilePath: str):
        return FilePath

# Good
class ImageLoader:
    def load_file(file_path: str):
        return file_path
```

### `W003` & `W004` — Line Length & Modularity Budget
- Keep lines readable (`<= 120` chars default, configurable in `kiranalint.json`).
- Keep source modules focused and modular (`<= 450` lines default) by separating data models, services, and UI views per KEP-003.

---

## KDoc Documentation Rules (`D001`–`D002`, KEP-002)

### `D001` — Public Symbol Documentation
Every public class and function in a reusable package should carry a `##` KDoc block directly above its declaration so `KiranaDoc` generates rich API pages automatically.

```kirana
## Computes cosine similarity between two equal-length float vectors.
## @param a: First feature vector.
## @param b: Second feature vector.
## @returns Similarity score in `[-1.0, 1.0]`.
def cosine_similarity(a: list[float], b: list[float]) -> float:
    return _dot(a, b) / (_norm(a) * _norm(b))
```

> [!NOTE]
> `##` KDoc comments are stripped at lex time by KiranaLang, guaranteeing **0 bytes** of runtime memory overhead in both VM and Native AOT builds.

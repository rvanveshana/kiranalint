# KiranaLint

Fast, configurable static analyzer and KEP-001 / KEP-002 style & docstring linter for **KiranaLang** (inspired by Ruff & Pylint). Compiles to a standalone native binary (`kiranalint.exe`).

## Rules Enforced
| Code | Severity | Description |
|---|---|---|
| `E001` | Warning | Direct call to internal `__kirana_*` runtime intrinsic (use `kirana.path` / `kirana.ffi`) |
| `E002` | Warning | Silent bare `except: pass` swallowing runtime errors |
| `E003` | Error | Variable shadows a built-in type or function (`int`, `str`, `list`, `len`, ...) |
| `E004` | Error | Loop-variable lambda capture trap (`for x in ...: fn(lambda: x)`) |
| `E005` | Warning | Unused imported symbol |
| `W001` | Warning | Missing `# kirana: language=en` header on line 1 |
| `W002` | Error | Tab character indentation (KEP-001 requires 4 spaces) |
| `W003` | Info | Line exceeds `maxLineLength` |
| `W004` | Warning | File exceeds `maxFileLines` (default `450`) |
| `W005` | Warning | Naming convention violation (`PascalCase` classes, `snake_case` functions) |
| `D001` | Info | Public class or function missing `##` KDoc doc-comment (when `requireKdoc: true`) |
| `D002` | Error | KDoc `@param` name does not match any parameter in the function signature |

## Quick Start
```bash
# Run via Kirana VM
kirana run src/main.krn -- path/to/project

# Build standalone native binary
kirana build -o dist/kiranalint.exe

# Run with JSON output for VS Code / CI
./dist/kiranalint.exe src/ --json --strict --kdoc
```

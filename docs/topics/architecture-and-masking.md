# Architecture and Lexical Masking

How KiranaLint achieves linear-time static analysis in pure KiranaLang using single-pass string/comment masking, language profiles, and AST-free checks.

KiranaLint is intentionally built without an external parser dependency or heavy AST construction. Every module under `src/` is pure KiranaLang compiled to a single native binary. Understanding the pipeline explains both its speed and the exact boundaries of its static checks.

## Pipeline Overview

```mermaid
flowchart LR
    CLI["cli.krn + main.krn"] --> CFG["config.krn (kiranalint.json)"]
    CFG --> ENG["engine.krn (Sorted Discovery)"]
    ENG --> NORM["BOM Strip + CRLF Normalize"]
    NORM --> LANG["lang.krn (Header + Profile + Masker)"]
    LANG --> CORR["rules_correctness.krn (E001-E005)"]
    LANG --> STYLE["rules_style.krn (W001-W005, D001-D002)"]
    CORR --> SUPP["Inline Suppression Filter"]
    STYLE --> SUPP
    SUPP --> OUT["Terminal Report or --json"]
```

### Module Responsibilities

| Module | Responsibility |
| :--- | :--- |
| `src/main.krn` | Reads `argv()`, merges CLI overrides over config, renders terminal or JSON output, exits `0`/`1`/`2`. |
| `src/cli.krn` | Parses positional targets and flags (`--json`, `--strict`, `--kdoc`, `--config`, `--max-line-length`, `--help`). |
| `src/config.krn` | Provides `default_config()` and resolves `kiranalint.json` (explicit path, target dir, CWD). |
| `src/diag.krn` | Shared diagnostic schema (`make_diag`), Unicode identifier scanner, single-pass identifier frequency counter, deterministic merge sort. |
| `src/lang.krn` | Parses line-1 `# kirana: language=`, builds `en`/`kn`/`knu` profiles, masks strings and comments. |
| `src/rules_correctness.krn` | Runs `E001`–`E005` over masked lines. |
| `src/rules_style.krn` | Precompiles PikeVM naming regexes and runs `W001`–`W005` and `D001`–`D002`. |
| `src/engine.krn` | Recursive sorted `.krn` discovery, target deduplication, `E000` read error handling, `# kiranalint: ignore` filtering. |

## Preprocessing Before Rules Run

Before any rule inspects a file, `engine.lint_source` normalizes the source text:

1. Strips a single leading UTF-8 BOM (`U+FEFF`, codepoint `65279`).
2. Normalizes `\r\n` and bare `\r` to `\n`.
3. Drops one trailing `\n` so a standard POSIX-terminated 3-line file splits into 3 lines rather than 4 (preventing an off-by-one error in `W004`).
4. Splits the source into raw `lines`.
5. Calls `parse_language_header(lines)` and `lang_profile(hdr)` once.
6. Calls `mask_lines(lines)` once and shares the masked list across both rule modules.

## Single-Pass String and Comment Masking (`src/lang.krn`)

Many naive line-based linters suffer from false positives whenever a comment or string literal mentions a keyword or identifier (such as `"int = 5"` or `# lambda: x`). KiranaLint prevents this with `mask_lines(lines)`:

### Column-Preserving Replacement

For every line, `_mask_single_line` scans Unicode codepoints left to right:

- **Unquoted code** is copied verbatim to the output.
- **`#` comments** outside strings truncate the rest of the line, so trailing comments disappear completely from masked lines.
- **Single- and double-quoted strings** (`'...'`, `"..."`) handle backslash escapes (`\"`, `\'`, `\\`) and replace the entire literal—including its opening and closing quotes—with the exact same number of ASCII spaces.
- **Triple-quoted strings** (`'''...'''`, `"""..."""`) persist state across lines via `state["triple"]` (`0` = none, `1` = single triple, `2` = double triple), so multi-line docstrings or SQL blocks are blanked out until their closing triple quote.

Because every masked string is replaced with spaces of identical codepoint width, **1-based column numbers (`col`) computed on masked lines match the original source file exactly**.

### F-String Interpolation Preservation

Masking an entire f-string would hide legitimate variable references and cause false `E005` (unused import) or miss `E004` (loop capture) inside `f"{sqrt(x)}"`.

When `_mask_single_line` encounters a quote preceded by `f` or `F` (not immediately preceded by an identifier character, so `def"..."` or `ref"..."` is not treated as an f-string), it activates f-string mode (for both single-line and triple-quoted f-strings):

- Escaped `{{` braces are skipped as literal text.
- When an unescaped `{` begins an interpolation, `_scan_fexpr` emits a space for `{`, tracks nested `{...}` brace depth, copies code expressions inside the braces verbatim, masks any nested `'...'` or `"..."` strings inside the expression, and emits a space for the matching `}`.

As a result, `msg = f"root={sqrt(v)}"` masks to `msg =         sqrt(v)  `—literal text is gone, `sqrt` and `v` remain visible at their exact columns, and `E005` counts `sqrt` as used.

## Raw Lines vs. Masked Lines

Each rule explicitly chooses whether to read raw `lines` or `masked` lines:

| Source Input | Rules That Read It | Reason |
| :--- | :--- | :--- |
| **Raw `lines`** | `W001`, `W003`, `W004`, `D001`, `D002` (KDoc tags), inline `# kiranalint: ignore` | Comments and full literal line widths are stripped or altered in masked lines. |
| **Masked `mlines`** | `E001`–`E005`, `W002`, `W005`, `D002` (`def(...)` signature) | Prevents false positives from strings and comments (for example, tabs inside strings or `# def Bad():`). |

## Why AST-Free Linear-Time Analysis?

KiranaLint makes three deliberate engineering trade-offs:

1. **Zero external dependencies and fast startup**: Compiling pure KiranaLang with `kirana build` produces a self-contained native executable with no runtime parser framework or VM bootstrap overhead.
2. **Guaranteed `O(n)` worst-case runtime**:
   - `W005` compiles only two regexes (`pascal` and `snake`) once per `lint_paths` run via `create_style_matchers()`, executing on `kirana.regex`'s Thompson NFA / PikeVM engine (immune to catastrophic backtracking / ReDoS).
   - `E005` builds a file-wide identifier frequency map in one linear pass (`count_file_idents`), then checks every imported symbol in `O(1)` rather than rescanning the file per import.
3. **Deterministic cross-platform output**: Filesystem `list_dir` order differs across ext4, APFS, and NTFS. `engine._collect_krn_files` runs `diag.sort_strings` (an `O(n log n)` codepoint merge sort) on every directory listing so terminal output and `--json` snapshots are byte-for-byte reproducible across operating systems.

### Known Trade-Offs of AST-Free Checks

Because KiranaLint does not perform full semantic type resolution or scope-graph construction:

- `E005` checks identifier presence anywhere in non-import lines of the file; a local variable with the same name as an unused import will satisfy the identifier count.
- `E004` relies on indentation levels (`indent_len`) to track nested `for` loop scopes and stops each `lambda` body at an unbalanced `)`, `]`, `}`, or top-level `,`.
- `E003` detects top-of-statement assignments (`ident = ...`) on the left margin of a line rather than destructured targets (`a, int = 1, 2`).

In practice, these constraints keep KiranaLint simple, predictable, and free of false positives on valid KiranaLang code across all three scripts (`en`, `kn`, `knu`).

## Related Documentation

- Why these 12 specific rules were chosen: [KEP-001 and KEP-002 design](../topics/kep-001-and-kep-002.md).
- Exact mechanics of each rule: [Correctness rules reference](../reference/rules-correctness.md) and [Style and KDoc rules reference](../reference/rules-style-and-kdoc.md).

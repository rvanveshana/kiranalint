# Configuration & Architecture

KiranaLint loads `kiranalint.json` automatically so project teams can share line budgets, strictness settings, disabled rules, and ignored directories without repeating CLI flags.

## Config Discovery Order

1. If `--config <file>` is passed, KiranaLint reads that exact file.
2. Otherwise, KiranaLint looks for `kiranalint.json` inside the target directory (or the parent directory when linting a single `.krn` file).
3. If not found there, it checks `kiranalint.json` in the current working directory.
4. Any omitted keys fall back to KEP-001 / KEP-002 defaults. CLI flags (`--kdoc`, `--strict`, `--max-line-length`) always override file settings for that run.

## `kiranalint.json` Schema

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

### Configuration Fields

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `maxLineLength` | `int` | `120` | Maximum characters per line before emitting `W003` (`info`) |
| `maxFileLines` | `int` | `450` | Maximum lines per `.krn` file before emitting `W004` (`warning`) |
| `requireKdoc` | `bool` | `false` | Require `##` KDoc comments on public classes and functions (`D001`) |
| `strict` | `bool` | `false` | Exit with code `1` when any `warning` is reported (same as `--strict`) |
| `disabledRules` | `list[str]` | `[]` | Rule codes suppressed project-wide (e.g., `["W003", "E001"]`) |
| `ignorePaths` | `list[str]` | `[".git", ".kirana", "dist", "zig-out", ".zig-cache", "node_modules"]` | Directory names skipped during recursive traversal |

> [!NOTE]
> Rule `D002` (stale or mismatched KDoc `@param` tags) is always active even when `requireKdoc` is `false`, unless you explicitly add `"D002"` to `disabledRules`.

## JSON Output Contract (`--json`)

When invoked with `--json` (used by `kirana-vscode`, dashboards, and CI parsers), KiranaLint writes a single deterministic JSON object to stdout and suppresses non-JSON warning text:

```json
{
  "files": 1,
  "findings": [
    {
      "file": "src/service.krn",
      "line": 14,
      "col": 5,
      "code": "E003",
      "severity": "error",
      "msg": "Variable 'list' shadows a built-in function or type",
      "hint": "Rename the variable to avoid breaking built-in calls in this scope."
    }
  ],
  "errors": 1,
  "warnings": 0,
  "infos": 0
}
```

### Top-Level Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `files` | `int` | Total number of `.krn` files analyzed |
| `findings` | `list[object]` | Ordered list of diagnostics across all linted files |
| `errors` | `int` | Count of findings with `"severity": "error"` |
| `warnings` | `int` | Count of findings with `"severity": "warning"` |
| `infos` | `int` | Count of findings with `"severity": "info"` |

### Diagnostic Object Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `file` | `str` | Path to the analyzed file |
| `line` | `int` | 1-based line number |
| `col` | `int` | 1-based column number |
| `code` | `str` | Rule ID (`E000` read error, `E001`–`E005`, `W001`–`W005`, or `D001`–`D002`) |
| `severity` | `str` | `"error"`, `"warning"`, or `"info"` |
| `msg` | `str` | Human-readable summary of the issue |
| `hint` | `str` | Suggested fix (may be `""` for I/O errors) |

## Architecture & Performance

KiranaLint is organized into focused modules under `src/`:

- `src/cli.krn` & `src/main.krn` — Argument parsing, validation, terminal/JSON reporting, and clean exit codes (`0`, `1`, `2`).
- `src/config.krn` — Config discovery and `kiranalint.json` merging.
- `src/diag.krn` — Shared diagnostic builders, Unicode identifier scanner, single-pass identifier frequency counter, and deterministic merge sort for directory traversal.
- `src/lang.krn` — Line-1 language profile parser (`en`, `kn`, `knu`) and single-pass string/f-string/comment masker.
- `src/rules_correctness.krn` — `E001`–`E005` checks using masked lines, nested loop stack tracking, multi-line import accumulation, and one-pass symbol frequency lookup.
- `src/rules_style.krn` — `W001`–`W005` and `D001`–`D002` checks with per-run precompiled `kirana.regex` PikeVM matchers, multi-line `def` signature accumulation, and `@decorator` handling.
- `src/engine.krn` — Recursive `.krn` file discovery (sorted deterministically across OSes) and lint orchestration.

### Linear-Time Design

- **No ReDoS risk**: All regexes run on `kirana.regex`'s Thompson NFA / PikeVM engine (`O(n)` worst-case time) and are compiled once per run.
- **Single-pass `E005` analysis**: Identifier counts are computed once per file rather than rescanning the source for each imported symbol.
- **Deterministic output**: Directory entries are lexicographically sorted so CI diffs and JSON snapshots remain stable across Windows and Linux filesystems.

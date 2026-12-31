# Configuration & Architecture

KiranaLint reads `kiranalint.json` from your project root (or via `--config <path>`), allowing teams to tune thresholds, toggle rules, and exclude generated folders without hardcoding CLI arguments.

## `kiranalint.json` Schema

```json
{
  "max_line_length": 120,
  "max_file_lines": 450,
  "check_kdoc": true,
  "strict": false,
  "exclude": ["dist", ".kirana", "zig-out", "site"],
  "ignore_rules": ["W003"]
}
```

### Configuration Fields

| Key | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `max_line_length` | `int` | `120` | Maximum characters per line before emitting `W003` |
| `max_file_lines` | `int` | `450` | Maximum lines per `.krn` file before emitting `W004` |
| `check_kdoc` | `bool` | `false` | Require `##` KDoc on public classes/functions (`D001`, `D002`) |
| `strict` | `bool` | `false` | Exit non-zero if any warnings are reported |
| `exclude` | `list[str]` | `["dist", ".kirana"]` | Directory names skipped during recursive traversal |
| `ignore_rules` | `list[str]` | `[]` | Rule IDs (e.g., `"W003"`, `"D001"`) suppressed project-wide |

## JSON Output Contract (`--json`)

When invoked with `--json` (used by `kirana-vscode` and CI pipelines), KiranaLint outputs a deterministic JSON array:

```json
[
  {
    "file": "src/service.krn",
    "line": 14,
    "col": 1,
    "code": "E001",
    "severity": "error",
    "message": "Variable 'list' shadows KiranaLang builtin",
    "hint": "Rename the variable (e.g., 'items' or 'entries')."
  }
]
```

## Architecture & Performance

KiranaLint is written in **100% KiranaLang** using `kirana.regex` (a Thompson NFA / PikeVM linear-time regex engine) and `kirana.path`. Because every regex match executes in guaranteed `O(n)` time, pathological source files can never trigger catastrophic backtracking (ReDoS). Compiled with `kirana build`, the standalone binary starts in under 5 ms and checks hundreds of files per second.

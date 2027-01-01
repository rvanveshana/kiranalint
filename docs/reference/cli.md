# CLI Reference

Complete specification of `kiranalint` command-line syntax, supported flags, exit codes, terminal output format, and `--json` output schema.

## Synopsis

```text
kiranalint [path ...] [--json] [--strict] [--kdoc] [--config <file>] [--max-line-length <N>] [--help]
```

When invoked via the Kirana VM instead of the compiled binary, separate VM arguments from KiranaLint arguments with `--`:

```bash
kirana run src/main.krn -- [path ...] [options]
```

Flags and positional paths can appear in any order. Duplicate or overlapping target paths (for example `src src/main.krn`) are deduplicated before linting.

## Positional Arguments

| Argument | Default | Description |
| :--- | :---: | :--- |
| `[path ...]` | `.` | One or more `.krn` file paths or directories to scan recursively. Non-existent paths and non-`.krn` files are silently skipped. |

## Options

| Flag | Argument | Equivalent Config Key | Description |
| :--- | :--- | :--- | :--- |
| `--json` | None | *(CLI only)* | Print a single JSON report object to stdout and suppress non-JSON warning text (`configWarning`, strict-mode summary banner). |
| `--strict` | None | `strict` | Exit with code `1` when `warnings > 0` in addition to `errors > 0`. |
| `--kdoc` | None | `requireKdoc` | Enable `D001`, reporting `info` findings for public classes and functions missing `##` KDoc comments. |
| `--config <file>` | File path | *(CLI only)* | Load configuration from `<file>` instead of auto-discovering `kiranalint.json`. Also accepts `--config=<file>`. |
| `--max-line-length <N>` | Positive integer (`> 0`) | `maxLineLength` | Override the per-line character limit (`W003`) for this run. Also accepts `--max-line-length=<N>`. |
| `--help`, `-h` | None | *(CLI only)* | Print the single-line usage string to stdout and exit `0`. |

### Flag Precedence

CLI flags always override values loaded from `kiranalint.json` for that invocation:

- `--kdoc` sets `cfg["requireKdoc"] = true` (cannot disable `"requireKdoc": true` from config).
- `--strict` combines via logical OR with `cfg["strict"]`.
- `--max-line-length <N>` overrides `cfg["maxLineLength"]` whenever `<N> > 0`.

### Argument Validation Errors

Any of the following prints `KiranaLint error: <reason>` followed by the usage string and exits with code `2`:

- Unknown flag starting with `-` (for example `--unknown-flag`).
- `--config` with no following argument, or `--config=` with an empty value.
- `--max-line-length` with no following argument, or a value that is empty, non-ASCII-digit, zero, or negative (such as `0`, `-10`, or `abc`).

## Exit Codes

| Exit Code | Meaning |
| :---: | :--- |
| `0` | `--help` / `-h` printed, or lint completed with `errors == 0` (and `warnings == 0` when `--strict` or `"strict": true` is active). `infos` never cause a non-zero exit code. |
| `1` | Lint reported `errors > 0`, or strict mode is active and `warnings > 0`. |
| `2` | Invalid CLI flag or malformed option value. |

## Terminal Output Format (Default)

When `--json` is not passed, `main._print_terminal_report` writes each finding followed by a blank line and a summary line:

```text
<file>:<line>:<col>  [<code> <SEVERITY>]  <msg>
    hint: <hint>

KiranaLint: checked <files> file(s) | <errors> error(s), <warnings> warning(s), <infos> info(s)
```

Details:

- `<SEVERITY>` is uppercase: `ERROR`, `WARNING`, or `INFO`.
- The `    hint: ...` line is omitted if `hint` is `""` (for example, on `E000` read errors).
- If `configWarning` is non-empty, it is printed before the findings.
- If `errors == 0`, strict mode is active, and `warnings > 0`, KiranaLint prints an additional line before exiting `1`:

```text
KiranaLint failed (--strict): <warnings> warning(s) treated as errors
```

## JSON Output Format (`--json`)

When `--json` is passed, stdout receives one serialized JSON object representing the report returned by `engine.lint_paths`:

```json
{
  "files": 2,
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

### Top-Level Report Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `files` | `int` | Total number of unique `.krn` files discovered and processed. |
| `findings` | `list[object]` | Ordered array of diagnostic objects across all linted files. |
| `errors` | `int` | Count of findings with `"severity": "error"`. |
| `warnings` | `int` | Count of findings with `"severity": "warning"`. |
| `infos` | `int` | Count of findings with `"severity": "info"`. |

### Finding Object Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `file` | `str` | Path to the analyzed file. |
| `line` | `int` | 1-based line number of the finding. |
| `col` | `int` | 1-based column number of the finding. |
| `code` | `str` | Rule identifier (`E000`, `E001`–`E005`, `W001`–`W005`, or `D001`–`D002`). |
| `severity` | `str` | Lowercase severity: `"error"`, `"warning"`, or `"info"`. |
| `msg` | `str` | Human-readable diagnostic summary. |
| `hint` | `str` | Remediation guidance, or `""` when none applies. |

### Engine-Level Diagnostic (`E000`)

If a discovered `.krn` file raises an I/O error when read by `engine.lint_paths`, KiranaLint emits:

- `code`: `"E000"`
- `severity`: `"error"`
- `line`: `1`, `col`: `1`
- `msg`: `"Read failed: <error>"`
- `hint`: `""`

## Related Documentation

- Project-level JSON configuration: [Configuration reference](../reference/configuration.md).
- Automating `--json` and exit codes in CI: [How to integrate KiranaLint with CI and VS Code](../how-to/integrate-ci-and-vscode.md).
- Rule definitions: [Correctness rules](../reference/rules-correctness.md) and [Style and KDoc rules](../reference/rules-style-and-kdoc.md).

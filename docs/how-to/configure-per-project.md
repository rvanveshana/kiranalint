# How to Configure KiranaLint Per Project

Customize line budgets, strictness, disabled rules, and ignored directories using `kiranalint.json`, explicit `--config` files, and inline suppressions.

KiranaLint works out of the box with KEP-001 defaults, but most repositories need project-specific limits or exclusions for generated directories.

## Place `kiranalint.json` in the Right Directory

KiranaLint resolves configuration in a fixed three-step order (implemented in `src/config.krn`):

1. If you pass `--config <file>` (or `--config=<file>`), KiranaLint loads that exact file.
2. Otherwise, it checks `<target_dir>/kiranalint.json`, where `<target_dir>` is the first positional target if it is a directory, or `dirname(target)` if the target is a single `.krn` file.
3. If no config exists there, it checks `kiranalint.json` in the current working directory.

If none of these exist, built-in defaults apply silently. Any key omitted from your JSON file inherits its default value.

> [!NOTE]
> When linting multiple targets such as `kiranalint src/ tests/`, auto-discovery checks only the **first** target (`src/kiranalint.json`) before falling back to `./kiranalint.json`. Keep your shared `kiranalint.json` at the repository root or pass `--config` explicitly.

## Tune Line and File Limits

Create a `kiranalint.json` at the repository root to adjust line width (`W003`) or non-KDoc file size (`W004`):

```json
{
  "maxLineLength": 100,
  "maxFileLines": 600
}
```

- `maxLineLength` defaults to `120`. You can override it for a single command with `--max-line-length 100` (or `--max-line-length=100`).
- `maxFileLines` defaults to `450` and counts only **non-KDoc lines** (lines whose trimmed text does not start with `##`).
- If your CI still runs an older released `kiranalint` binary that counts all lines for `W004`, raise `maxFileLines` (for example to `800`) in `kiranalint.json` until you upgrade the binary.

## Disable Specific Rules Project-Wide

Add rule codes to `disabledRules` to turn off checks across the whole project:

```json
{
  "disabledRules": ["W003", "E001"]
}
```

Common cases:

- `"W003"` — Silence long-line `info` diagnostics in repositories with long URLs or SQL strings.
- `"E001"` — Allow direct `__kirana_*` intrinsic calls in low-level runtime wrappers located outside `lib/kirana/`.
- `"D002"` — Only disable temporarily during a large migration; `D002` is on by default even when `requireKdoc` is `false`.

## Exclude Generated or Vendor Directories

`ignorePaths` matches exact directory or file **basenames** during recursive traversal.

> [!WARNING]
> Setting `ignorePaths` in `kiranalint.json` **replaces** the built-in ignore list rather than appending to it. Always keep the standard directories you want skipped alongside your custom entries.

```json
{
  "ignorePaths": [
    ".git",
    ".kirana",
    "dist",
    "zig-out",
    ".zig-cache",
    "node_modules",
    "generated",
    "fixtures"
  ]
}
```

Because matching is by exact directory/file name (not glob patterns), adding `"generated"` skips `generated/` at any depth (`generated/`, `src/generated/`, `tests/generated/`).

## Maintain Separate Configs for App Code vs. Tests

Tests often have looser rules than library source (for example, no `requireKdoc` requirement and relaxed `maxFileLines`). Keep two configs and select with `--config`:

`kiranalint.json` (default for `src/`):

```json
{
  "requireKdoc": true,
  "strict": true
}
```

`kiranalint.tests.json` (for `tests/`):

```json
{
  "maxFileLines": 800,
  "requireKdoc": false,
  "strict": true,
  "disabledRules": ["W003"]
}
```

Run both in CI:

```bash
kiranalint src/
kiranalint --config kiranalint.tests.json tests/
```

## Suppress a Single Line with `# kiranalint: ignore`

When a rule is right 99% of the time but one specific line needs an exception, add an inline suppression comment on that exact line:

```kirana
# kirana: language=en
from kirana.path import exists  # kiranalint: ignore E005

def Button():  # kiranalint: ignore W005
    return 1

# Suppress multiple codes (comma or space separated)
x = __kirana_read_text(p)  # kiranalint: ignore E001, W003

# Suppress every diagnostic on this line
legacy_line()  # kiranalint: ignore
```

Supported inline formats:

- `# kiranalint: ignore E005` — Suppresses `E005` on that line.
- `# kiranalint: ignore E001, W003` or `# kiranalint: ignore E001 W003` — Suppresses all listed codes on that line.
- `# kiranalint: ignore *` or bare `# kiranalint: ignore` — Suppresses all rules on that line.

Note that inline suppression matches the **reported line number** of the diagnostic. For `D002`, the diagnostic is reported on the `## @param ...` line; for `W004`, it is reported on the last line of the file.

## Handle Missing or Malformed Config Warnings

If you pass an explicit `--config missing.json` that does not exist, or if `kiranalint.json` contains invalid JSON, KiranaLint does not crash:

- It falls back to `default_config()` and records the message in `configWarning`.
- In terminal mode, it prints `KiranaLint config warning: ...` before the findings.
- In `--json` mode, the warning is suppressed so stdout stays valid JSON.

## Related Documentation

- Full schema and defaults: [Configuration reference](../reference/configuration.md).
- CLI flag override rules: [CLI reference](../reference/cli.md).
- Per-rule suppression notes: [Correctness rules](../reference/rules-correctness.md) and [Style and KDoc rules](../reference/rules-style-and-kdoc.md).

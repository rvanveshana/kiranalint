# Configuration Reference (`kiranalint.json`)

Complete schema, default values, discovery order, type conversions, and inline suppression syntax for KiranaLint configuration.

## Discovery Order

Implemented in `src/config.krn` (`_resolve_config_path`):

1. **Explicit `--config <file>`**: If provided on the CLI, KiranaLint reads that exact path. If the file does not exist, `configWarning` is set to `"KiranaLint config warning: file not found: <path>"` and defaults are used.
2. **Target directory**: Otherwise, KiranaLint checks `<base_dir>/kiranalint.json`, where `<base_dir>` is `targets[0]` when it is a directory or `dirname(targets[0])` when it is a file.
3. **Working directory**: If not found in `<base_dir>`, KiranaLint checks `./kiranalint.json`.
4. **Built-in defaults**: If no config file is found, `default_config()` is returned with an empty `configWarning`.

Before decoding JSON, `load_config` strips a leading UTF-8 BOM (`U+FEFF`) and discards any leading characters before the first `{`. If reading or decoding fails, `load_config` catches the exception, stores `"KiranaLint config warning: <err>"` in `configWarning`, and returns the default values for any unread keys.

## Complete Schema

```json
{
  "maxLineLength": 120,
  "maxFileLines": 450,
  "requireKdoc": false,
  "strict": false,
  "disabledRules": [],
  "ignorePaths": [
    ".git",
    ".kirana",
    "dist",
    "zig-out",
    ".zig-cache",
    "node_modules"
  ]
}
```

## Field Reference

### `maxLineLength`

- **Type**: `int`
- **Default**: `120`
- **Rule**: `W003` (`info`)
- **CLI override**: `--max-line-length <N>` / `--max-line-length=<N>`

Maximum allowed codepoint length of any raw source line (including comments and string literals). Lines with `line.length() > maxLineLength` emit `W003` at column `maxLineLength + 1`.

### `maxFileLines`

- **Type**: `int`
- **Default**: `450`
- **Rule**: `W004` (`warning`)
- **CLI override**: None

Maximum allowed **non-KDoc** line count per `.krn` file. KiranaLint counts lines whose trimmed text does not start with `##`, so detailed KEP-002 docstrings and `@example` blocks do not consume the file-size budget. A single trailing `\n` at end of file is stripped before splitting and does not add an extra line.

### `requireKdoc`

- **Type**: `bool`
- **Default**: `false`
- **Rule**: `D001` (`info`)
- **CLI override**: `--kdoc` (sets to `true`)

When `true`, every public class (`class`/`roopa`/`ರೂಪ`) and function (`def`/`kriya`/`ಕ್ರಿಯೆ`) whose name does not start with `_` must have a `##` KDoc comment directly above it (or directly above its `@decorator` stack).

> [!NOTE]
> `requireKdoc: false` only disables `D001`. Rule `D002` (mismatched `@param` tags in existing KDoc blocks) remains enabled unless `"D002"` is added to `disabledRules`.

### `strict`

- **Type**: `bool`
- **Default**: `false`
- **CLI override**: `--strict` (logical OR with config)

When `true`, any `warning` finding (`E001`, `E002`, `E005`, `W001`, `W004`, `W005`) causes the CLI to exit with code `1`. `info` findings (`W003`, `D001`) remain exit code `0`.

### `disabledRules`

- **Type**: `list[str]` in JSON (converted internally to a lookup `dict[str, bool]`)
- **Default**: `[]`

List of rule codes to disable globally across all linted files. Valid rule codes:

- Correctness: `"E001"`, `"E002"`, `"E003"`, `"E004"`, `"E005"`
- Style: `"W001"`, `"W002"`, `"W003"`, `"W004"`, `"W005"`
- KDoc: `"D001"`, `"D002"`

Engine-level read errors (`E000`) cannot be disabled via `disabledRules`.

### `ignorePaths`

- **Type**: `list[str]`
- **Default**: `[".git", ".kirana", "dist", "zig-out", ".zig-cache", "node_modules"]`

Exact directory or filename basenames skipped during recursive traversal in `engine._collect_krn_files`.

- Matching uses exact equality (`name == ig`) on each directory entry returned by `list_dir`, not glob syntax or path prefixes.
- Specifying `ignorePaths` in `kiranalint.json` **replaces** the entire default list rather than extending it.
- Explicit file targets passed directly on the command line are not filtered through `ignorePaths`.

## Inline Suppression Syntax

In addition to `kiranalint.json`, any diagnostic can be suppressed on the exact line where it is reported using a `# kiranalint: ignore` comment on that line (evaluated on raw source lines in `engine._is_suppressed`):

| Comment | Effect |
| :--- | :--- |
| `# kiranalint: ignore` | Suppresses all diagnostics reported on this line. |
| `# kiranalint: ignore *` | Suppresses all diagnostics reported on this line. |
| `# kiranalint: ignore E005` | Suppresses `E005` on this line. |
| `# kiranalint: ignore E005, W003` | Suppresses both `E005` and `W003` on this line (commas or spaces act as separators). |

## Related Documentation

- Task-oriented configuration recipes: [How to configure KiranaLint per project](../how-to/configure-per-project.md).
- Command-line flags and override behavior: [CLI reference](../reference/cli.md).
- Programmatic configuration API: `config.default_config` and `config.load_config` in the API Reference.

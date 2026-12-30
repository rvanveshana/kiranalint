# KiranaLint Rules & Configuration Reference

Configure KiranaLint via `kiranalint.json` in your project root:

```json
{
  "maxLineLength": 120,
  "maxFileLines": 450,
  "requireKdoc": true,
  "disabledRules": ["W003"],
  "ignorePaths": [".git", ".kirana", "dist", "zig-out"]
}
```

## CLI Flags
- `--json`: Emit machine-readable JSON diagnostics for editors and CI pipelines.
- `--strict`: Treat warnings as non-zero exit failures (`exit 1`).
- `--kdoc`: Enforce `D001` KDoc presence checks on all public classes and functions.
- `--config <path>`: Load a custom configuration file.

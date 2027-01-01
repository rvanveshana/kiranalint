# How to Integrate KiranaLint with CI and VS Code

Automate KiranaLint in GitHub Actions, parse `--json` output in scripts, enforce custom severity gates, and enable live diagnostics in VS Code.

KiranaLint is a standalone binary with explicit exit codes (`0`, `1`, `2`) and a machine-readable `--json` report mode, making it straightforward to connect to CI pipelines and editors.

## Understand Exit Codes in CI

Every `kiranalint` invocation terminates with one of three exit codes:

| Exit Code | Condition |
| :---: | :--- |
| `0` | Zero `error` findings (and zero `warning` findings when `--strict` or `"strict": true` is active). `info` findings (`W003`, `D001`) do not fail the exit code. |
| `1` | One or more `error` findings, or one or more `warning` findings under strict mode. |
| `2` | Invalid CLI flag, missing option argument, or non-positive `--max-line-length` value. |

## GitHub Actions: Fast Prebuilt Binary Check

For application and library repositories, download the latest release archive directly into `/usr/local/bin` and lint your source directories:

```yaml
name: KiranaLint

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install KiranaLint
        run: |
          curl -fsSL https://github.com/rvanveshana/kiranalint/releases/latest/download/kiranalint-linux-x86_64.tar.gz \
            | tar -xz -C /usr/local/bin

      - name: Run KiranaLint
        run: kiranalint --kdoc --strict src/
```

On Windows runners (`windows-latest`), download `kiranalint-windows-x86_64.zip` and extract with `Expand-Archive`:

```yaml
      - name: Install KiranaLint (Windows)
        shell: pwsh
        run: |
          Invoke-WebRequest -Uri "https://github.com/rvanveshana/kiranalint/releases/latest/download/kiranalint-windows-x86_64.zip" -OutFile kiranalint.zip
          Expand-Archive -Path kiranalint.zip -DestinationPath _lint -Force

      - name: Run KiranaLint (Windows)
        shell: pwsh
        run: .\_lint\kiranalint.exe --kdoc --strict src/
```

## Parse `--json` Output in Scripts and Dashboards

Pass `--json` to emit one JSON object to stdout with all non-JSON warning text suppressed:

```bash
kiranalint --json --kdoc src/ > lint-report.json
```

Sample output:

```json
{
  "files": 3,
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

### Failing CI on `info` Findings Too (`D001` and `W003`)

Because `--strict` elevates `warning` findings to exit code `1` but leaves `info` findings (`W003`, `D001`) non-blocking, libraries that want 100% KDoc coverage can check `infos` from `--json` using `jq` or Python:

```bash
set -euo pipefail
kiranalint --json --kdoc --strict src/ > lint.json
INFOS=$(jq '.infos' lint.json)
if [ "$INFOS" -gt 0 ]; then
  jq -r '.findings[] | "\(.file):\(.line):\(.col) [\(.code) \(.severity)] \(.msg)"' lint.json
  exit 1
fi
```

### Emitting GitHub Actions PR Annotations from `--json`

Convert `findings` into workflow commands so violations appear inline on pull request diffs:

```bash
kiranalint --json --kdoc src/ > lint.json || true
jq -r '.findings[] |
  (if .severity == "error" then "error"
   elif .severity == "warning" then "warning"
   else "notice" end) as $lvl |
  "::\($lvl) file=\(.file),line=\(.line),col=\(.col),title=KiranaLint \(.code)::\(.msg)"' lint.json
```

Check `.errors` (and `.warnings` in strict mode) afterward to decide whether to fail the step.

## VS Code Live Diagnostics

Install the **[KiranaLang VS Code Extension](https://github.com/rvanveshana/kirana-vscode)** (`v0.6.0+`). The extension invokes `kiranalint --json` on open and save and maps each finding's `file`, `line`, `col`, `code`, `severity`, and `msg` into the VS Code Problems panel.

Add these settings to `.vscode/settings.json` (workspace) or your user settings:

```json
{
  "kirana.lint.enable": true,
  "kirana.lint.executablePath": "kiranalint",
  "kirana.lint.checkKdoc": true
}
```

If `kiranalint` is not on your system `PATH`, set `"kirana.lint.executablePath"` to the full path of the binary (for example `"D:/tools/kiranalint.exe"` on Windows or `"/usr/local/bin/kiranalint"` on Linux).

## Pre-Commit Hook

To catch issues before pushing, add a lightweight `.git/hooks/pre-commit` script:

```bash
#!/usr/bin/env sh
set -eu
kiranalint --kdoc --strict src/
```

Because KiranaLint runs in linear time with no VM startup when compiled to a native binary, linting dozens of `.krn` files finishes in milliseconds.

## Related Documentation

- Exact CLI flags and JSON schema: [CLI reference](../reference/cli.md).
- Project-level `kiranalint.json` options: [Configuration reference](../reference/configuration.md).
- Step-by-step CI setup walkthrough: [Tutorial 2: Enforcing KDoc and CI](../tutorials/02-enforcing-kdoc-and-ci.md).

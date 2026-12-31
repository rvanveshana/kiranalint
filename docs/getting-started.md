# Getting Started with KiranaLint

**KiranaLint** is the official static analyzer and style linter for **KiranaLang** enforcing **KEP-001 (Style Guide)** and **KEP-002 (`##` KDoc Documentation Standard)**. Written in pure KiranaLang and compiled to a standalone native binary, it analyzes entire workspaces in milliseconds with zero runtime dependencies.

```mermaid
flowchart LR
    Src["KiranaLang Files (.krn)"] --> Cfg["kiranalint.json Config"]
    Cfg --> Engine["KiranaLint Engine (Linear-Time Regex)"]
    Engine --> Correct["Correctness Rules (E001-E006)"]
    Engine --> Style["Style & KDoc Rules (W001-W005, D001-D003)"]
    Correct --> Out["Human CLI / JSON (VS Code & CI)"]
    Style --> Out
```

## Installation

### Option 1: Download Prebuilt Binary
Download `kiranalint-windows-x86_64.zip` or `kiranalint-linux-x86_64.tar.gz` from [GitHub Releases](https://github.com/rvanveshana/kiranalint/releases) and place `kiranalint` on your `PATH`.

### Option 2: Build from Source with KiranaLang
```bash
git clone https://github.com/rvanveshana/kiranalint.git
cd kiranalint
kirana test
kirana build src/main.krn -o dist/kiranalint
```

## Quickstart

Run KiranaLint against any file or directory:

```bash
# Lint the entire src/ directory using kiranalint.json
kiranalint src/

# Enforce KEP-002 ## KDoc comments on all public APIs
kiranalint src/ --kdoc

# Fail CI on warnings as well as errors
kiranalint src/ --strict --kdoc

# Emit machine-readable JSON for VS Code or CI dashboards
kiranalint src/ --json
```

## CLI Reference

| Flag | Description |
| :--- | :--- |
| `<path>` | File or directory to analyze recursively (defaults to `.`) |
| `--config <file>` | Path to `kiranalint.json` (default: `kiranalint.json`) |
| `--kdoc` | Enable KEP-002 docstring rules (`D001`, `D002`) for public symbols |
| `--strict` | Treat warnings as non-zero exit failures in CI pipelines |
| `--json` | Output structured JSON diagnostics (`file`, `line`, `col`, `code`, `severity`, `message`, `hint`) |
| `--max-line-length <N>` | Override `max_line_length` from config |

## VS Code Live Diagnostics

Install the official **[KiranaLang VS Code Extension](https://github.com/rvanveshana/kirana-vscode)** (`v0.6.0+`). Live diagnostics run automatically on file open and save:

```json
{
  "kirana.lint.enable": true,
  "kirana.lint.executablePath": "kiranalint",
  "kirana.lint.checkKdoc": true
}
```

> [!TIP]
> Use the Command Palette commands **Kirana: Lint Current File** and **Kirana: Lint Workspace** to audit an entire repository inside the VS Code Problems panel.

## GitHub Actions CI Integration

```yaml
name: KiranaLint
on: [push, pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install KiranaLint
        run: |
          curl -fsSL https://github.com/rvanveshana/kiranalint/releases/latest/download/kiranalint-linux-x86_64.tar.gz | tar -xz -C /usr/local/bin
      - name: Run Static Analysis
        run: kiranalint src/ --strict --kdoc
```

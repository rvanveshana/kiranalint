# Getting Started with KiranaLint

**KiranaLint** is the official static analyzer and style linter for **KiranaLang**. It enforces **KEP-001** (style, naming, and runtime correctness) and **KEP-002** (`##` KDoc documentation) across English (`en`), Kanglish (`kn`), and Kannada Unicode (`knu`) source files.

Because KiranaLint is written in pure KiranaLang and compiled to a standalone native executable, you can drop a single binary into your local `PATH` or CI pipeline with zero runtime dependencies.

```mermaid
flowchart LR
    Src["KiranaLang Files (.krn)"] --> Cfg["kiranalint.json + CLI Flags"]
    Cfg --> Mask["Language Profile & Masking (en / kn / knu)"]
    Mask --> Correct["Correctness Rules (E001-E005)"]
    Mask --> Style["Style & KDoc Rules (W001-W005, D001-D002)"]
    Correct --> Out["Terminal Report / JSON Output"]
    Style --> Out
```

## Installation

### Option 1: Download a Prebuilt Binary

Download the archive for your platform from [GitHub Releases](https://github.com/rvanveshana/kiranalint/releases):

- **Windows (`x86_64`)**: `kiranalint-windows-x86_64.zip`
- **Linux (`x86_64`)**: `kiranalint-linux-x86_64.tar.gz`

Extract `kiranalint.exe` (Windows) or `kiranalint` (Linux) into a directory on your `PATH`.

### Option 2: Build from Source

Requires the `kirana` toolchain (`v0.6+`):

```bash
git clone https://github.com/rvanveshana/kiranalint.git
cd kiranalint
kirana test
kirana build src/main.krn -o dist/kiranalint
```

On Windows, output `dist/kiranalint.exe`.

## Running Your First Lint Check

```bash
# Lint the current directory using kiranalint.json (auto-discovered)
kiranalint

# Lint a specific directory or single file
kiranalint src/
kiranalint src/service.krn

# Enforce KEP-002 ## KDoc comments on every public class and function
kiranalint --kdoc src/

# Fail CI on warnings as well as errors
kiranalint --strict --kdoc src/

# Emit deterministic JSON for VS Code or CI dashboards
kiranalint --json src/

# Override the 120-character line limit on the command line
kiranalint --max-line-length 100 src/
```

Flags can appear before or after the target path.

## CLI Reference

| Argument / Flag | Description |
| :--- | :--- |
| `[path]` | File or directory to analyze recursively (defaults to `.`) |
| `--config <file>` | Explicit path to a JSON config file (also accepts `--config=<file>`) |
| `--kdoc` | Enable `D001` checks requiring `##` KDoc comments on public classes and functions |
| `--strict` | Treat `warning` findings as non-zero exit failures (exit code `1`) |
| `--json` | Emit a single JSON report object to stdout (suppresses non-JSON warnings) |
| `--max-line-length <N>` | Override `maxLineLength` for this run (also accepts `--max-line-length=<N>`) |
| `--help`, `-h` | Print usage syntax and exit `0` |

### Exit Codes

| Code | Meaning |
| :---: | :--- |
| `0` | Lint succeeded with 0 errors (and 0 warnings in strict mode) |
| `1` | One or more `error` findings, or `warning` findings with `--strict` / `"strict": true` |
| `2` | Invalid CLI flag or invalid option value (e.g., non-numeric `--max-line-length`) |

## Multilingual Source Support (`en`, `kn`, `knu`)

KiranaLint reads the KEP-001 language header on line 1 (automatically stripping UTF-8 BOM and `\r\n`) and switches keyword matching accordingly:

```kirana
# kirana: language=knu
ಇಂದ kirana.math ತಗೋ sqrt ಆಗಿ ವರ್ಗಮೂಲ

## ಸಂಖ್ಯೆಯ ವರ್ಗಮೂಲವನ್ನು ಲೆಕ್ಕಿಸುತ್ತದೆ.
## @param ಅ: ಒಳಬರುವ ಸಂಖ್ಯೆ.
ಕ್ರಿಯೆ ಲೆಕ್ಕ(ಅ):
    ಕೊಡು ವರ್ಗಮೂಲ(ಅ)
```

ASCII `PascalCase`/`snake_case` naming checks (`W005`) apply only to Latin identifiers, so Kannada Unicode names never produce false warnings.

## VS Code Integration

Install the **[KiranaLang VS Code Extension](https://github.com/rvanveshana/kirana-vscode)** (`v0.6.0+`) to surface KiranaLint diagnostics directly in the Problems panel on open and save:

```json
{
  "kirana.lint.enable": true,
  "kirana.lint.executablePath": "kiranalint",
  "kirana.lint.checkKdoc": true
}
```

## GitHub Actions CI

Add a fast lint step to `.github/workflows/lint.yml`:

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
          curl -fsSL https://github.com/rvanveshana/kiranalint/releases/latest/download/kiranalint-linux-x86_64.tar.gz \
            | tar -xz -C /usr/local/bin
      - name: Run Static Analysis
        run: kiranalint --strict --kdoc src/
```

Next, read **[Configuration & Architecture](configuration.md)** to customize `kiranalint.json` or browse the complete **[Rule Reference](rules.md)**.

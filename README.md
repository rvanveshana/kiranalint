# KiranaLint

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-14b8a6.svg)](https://rvanveshana.github.io/kiranalint/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com)

**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com) · **[Documentation & API Reference](https://rvanveshana.github.io/kiranalint/)**

KiranaLint is the static analyzer and style linter for **KiranaLang**, enforcing **KEP-001** (style, naming, and runtime safety) and **KEP-002** (`##` KDoc documentation). Written in pure KiranaLang and compiled to a standalone native binary (`kiranalint` / `kiranalint.exe`), it checks English (`en`), Kanglish (`kn`), and Kannada Unicode (`knu`) source files with zero runtime dependencies.

## What KiranaLint Checks

| Code | Severity | Rule Summary |
| :--- | :---: | :--- |
| `E001` | Warning | Direct call to internal `__kirana_*(` runtime intrinsic outside `lib/kirana/` |
| `E002` | Warning | Silent `except: pass` (or `tappu: bidu` / `ತಪ್ಪು: ಬಿಡು`) swallowing failures |
| `E003` | Error | Assignment shadowing a language built-in (`int`, `str`, `list`, `sankhye`, `ಸಂಖ್ಯೆ`, ...) |
| `E004` | Error | Loop-variable capture inside a `lambda` (tracks nested loops, respects rebound lambda params) |
| `E005` | Warning | Unused symbol in single-line or multi-line `from ... import ...` |
| `W001` | Warning | Missing `# kirana: language=en|kn|knu` directive on line 1 |
| `W002` | Error | Tab character used in code/indentation (KEP-001 requires 4 spaces) |
| `W003` | Info | Line exceeds `maxLineLength` (default `120`) |
| `W004` | Warning | File exceeds `maxFileLines` (default `450`) |
| `W005` | Warning | Naming convention violation on Latin identifiers (`PascalCase` classes, `snake_case` functions) |
| `D001` | Info | Public class or function missing `##` KDoc above it (opt-in via `--kdoc` or `requireKdoc: true`) |
| `D002` | Error | KDoc `@param <name>:` does not match any parameter in the function signature |

String literals, f-string literal text, and `#` comments are masked before analysis, so comments and strings never trigger false positives. Multi-line `def(...)` signatures, multi-line `from ... import (...)` clauses, and `@decorator` stacks above declarations are handled natively.

## Quick Start

```bash
# Run directly with the Kirana VM
kirana run src/main.krn -- src/

# Run tests and build the standalone native binary
kirana test
kirana build src/main.krn -o dist/kiranalint.exe

# Enforce KEP-001 + KEP-002 strictly (CI gate)
./dist/kiranalint.exe --kdoc --strict src/

# Emit machine-readable JSON diagnostics (VS Code / CI)
./dist/kiranalint.exe --json --kdoc src/

# Override line length limit for a single run
./dist/kiranalint.exe --max-line-length 100 src/
```

## Configuration (`kiranalint.json`)

Place `kiranalint.json` in your project root (or pass `--config <file>`):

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

## Exit Codes

- `0` — No errors (and no warnings when `--strict` or `"strict": true` is active).
- `1` — One or more `error` findings, or one or more `warning` findings under strict mode.
- `2` — Invalid CLI flag or malformed option argument.

## Documentation

- **[Getting Started](docs/getting-started.md)** — Installation, CLI flags, VS Code diagnostics, and GitHub Actions setup.
- **[Configuration & Architecture](docs/configuration.md)** — Complete `kiranalint.json` schema, `--json` output contract, and performance design.
- **[Rule Reference](docs/rules.md)** — Detailed bad/good examples and suppression guides for all 12 rules (`E001`–`E005`, `W001`–`W005`, `D001`–`D002`).
- **Online Docs & API Reference**: [https://rvanveshana.github.io/kiranalint/](https://rvanveshana.github.io/kiranalint/)

---

## Sponsors & Support

**KiranaLint** is free, open-source software maintained independently by **Ravikirana Byadarahalli** under the MIT License. Sponsors receive visible logo, name, and link credit across our documentation sites, repository READMEs, and releases.

| Tier | Sponsors | How to Sponsor |
| :--- | :--- | :--- |
| **Founding & Platinum** | **[RV Anveshana](https://rvanveshana.com)** — *Open-Source Systems & AI Research* | [Contact RV Anveshana](https://rvanveshana.com/contact/) *(corporate sponsorship, invoices & priority support)* |
| **Gold & Community Backers** | *Your name or company logo here!* | [Support via Razorpay (UPI / Card)](https://razorpay.me/@ravikiranabyadarahalli) |

## Contributing

Bug reports, test cases, rule refinements, and documentation improvements are welcome. Read **[CONTRIBUTING.md](CONTRIBUTING.md)** to get started.

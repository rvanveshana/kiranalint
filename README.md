# KiranaLint

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-14b8a6.svg)](https://rvanveshana.github.io/kiranalint/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com)

**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com) · **[Online Documentation & API Reference](https://rvanveshana.github.io/kiranalint/)**

KiranaLint is the static analyzer and style linter for **KiranaLang**, checking **KEP-001** (style, naming, and runtime safety) and **KEP-002** (`##` KDoc documentation). Written in pure KiranaLang and compiled to a standalone native binary (`kiranalint` / `kiranalint.exe`), it checks English (`en`), romanized Kannada (`kn`), and Kannada Unicode (`knu`) source files with zero runtime dependencies.

## First steps

New to KiranaLint? Start here to get running in minutes:

- **Install & lint a sample project**: [Tutorial 1: Your First Lint Run](docs/tutorials/01-first-lint-run.md)
- **Add KDoc validation & GitHub Actions**: [Tutorial 2: Enforcing KDoc and CI](docs/tutorials/02-enforcing-kdoc-and-ci.md)
- **Quick command-line smoke test**:

```bash
# Run directly with the Kirana VM
kirana run src/main.krn -- src/

# Run tests and build the standalone native binary
kirana test
kirana build src/main.krn -o dist/kiranalint

# Enforce KEP-001 + KEP-002 strictly (CI gate)
kiranalint --kdoc --strict src/

# Emit deterministic JSON diagnostics (VS Code / CI)
kiranalint --json --kdoc src/
```

## Documentation

KiranaLint's documentation is organized into four pathways depending on what you need right now.

### Tutorials

Hands-on walkthroughs that take you from installation to a working CI gate:

- [Tutorial 1: Your First Lint Run](docs/tutorials/01-first-lint-run.md) — Install `kiranalint`, run it on a sample module, read diagnostics, and fix findings step by step.
- [Tutorial 2: Enforcing KDoc and CI](docs/tutorials/02-enforcing-kdoc-and-ci.md) — Enable `--kdoc --strict`, catch stale `@param` tags with `D002`, and wire KiranaLint into GitHub Actions.

### How-to guides

Practical recipes for real-world setups and day-to-day fixes:

- [How to Configure KiranaLint Per Project](docs/how-to/configure-per-project.md) — Tune `kiranalint.json`, disable rules, set `ignorePaths`, split app vs. test configs, and use `# kiranalint: ignore`.
- [How to Lint Trilingual KiranaLang Code](docs/how-to/lint-trilingual-code.md) — Mix English (`en`), Kanglish (`kn`), and Kannada Unicode (`knu`) files in one repository without false warnings.
- [How to Integrate KiranaLint with CI and VS Code](docs/how-to/integrate-ci-and-vscode.md) — Parse `--json` output, gate on exit codes (`0`/`1`/`2`), emit PR annotations, and configure `kirana-vscode`.
- [How to Fix Common KiranaLint Errors](docs/how-to/fix-common-errors.md) — Before-and-after fixes for every rule (`E001`–`E005`, `W001`–`W005`, `D001`–`D002`).

### Topic guides

Architecture and design background:

- [Architecture and Lexical Masking](docs/topics/architecture-and-masking.md) — How single-pass string/comment masking, f-string `{expr}` preservation, language profiles, and AST-free linear-time checks work.
- [KEP-001 and KEP-002 Design Rationale](docs/topics/kep-001-and-kep-002.md) — Why these 12 rules exist, how severity tiers map to CI, why `D002` is always on, and why `W004` excludes `##` KDoc lines.

### Reference

Exact specifications for flags, config fields, and rules:

- [CLI Reference](docs/reference/cli.md) — All flags (`--json`, `--strict`, `--kdoc`, `--config`, `--max-line-length`, `--help`), exit codes, terminal output, and JSON report schema.
- [Configuration Reference (`kiranalint.json`)](docs/reference/configuration.md) — Discovery order, schema fields, types, defaults, and inline suppression syntax.
- [Correctness & Safety Rules (`E001`–`E005`)](docs/reference/rules-correctness.md) — Exact trigger conditions, exemptions, and edge cases for `E001`–`E005`.
- [Style & KDoc Rules (`W001`–`W005`, `D001`–`D002`)](docs/reference/rules-style-and-kdoc.md) — Exact trigger conditions, regexes, decorator/multi-line handling, and examples for `W001`–`W005` and `D001`–`D002`.

### API reference

Full module-by-module API documentation is generated directly from KEP-002 `##` KDocs in `src/` and published on the **[KiranaLint Docs Site](https://rvanveshana.github.io/kiranalint/)**:

- `main` — CLI entry point (`main`)
- `cli` — Argument parser and usage text (`parse_cli_args`, `usage_text`)
- `config` — Default settings and `kiranalint.json` loader (`default_config`, `load_config`)
- `engine` — Deterministic file discovery and lint execution (`lint_source`, `lint_paths`, `lint_path`)
- `lang` — Line-1 language parser, trilingual profiles, and lexical masker (`parse_language_header`, `lang_profile`, `mask_lines`)
- `rules_correctness` — KEP-001 correctness analyzer (`check_correctness`)
- `rules_style` — KEP-001 style & KEP-002 KDoc analyzer (`create_style_matchers`, `check_style_and_kdoc`)
- `diag` — Shared diagnostic builders, Unicode identifier scanning, and deterministic sorting (`make_diag`, `rule_enabled`, `extract_idents`, `count_file_idents`, `sort_strings`, and helpers)

## Rule Overview

| Code | Severity | Default | Rule Summary |
| :--- | :---: | :---: | :--- |
| `E001` | Warning | On | Direct call to internal `__kirana_*(` runtime intrinsic outside `lib/kirana/` |
| `E002` | Warning | On | Silent `except: pass` (or `tappu: bidu` / `ತಪ್ಪು: ಬಿಡು`) swallowing failures |
| `E003` | Error | On | Assignment shadowing a language built-in (`int`, `str`, `list`, `sankhye`, `ಸಂಖ್ಯೆ`, ...) |
| `E004` | Error | On | Loop-variable capture inside a `lambda` (tracks nested loops, respects rebound params) |
| `E005` | Warning | On | Unused symbol in single-line or multi-line `from ... import ...` |
| `W001` | Warning | On | Missing `# kirana: language=en|kn|knu` directive on line 1 |
| `W002` | Error | On | Tab character used in code/indentation (KEP-001 requires 4 spaces) |
| `W003` | Info | On | Line exceeds `maxLineLength` (default `120`) |
| `W004` | Warning | On | Non-KDoc line count exceeds `maxFileLines` (default `450`) |
| `W005` | Warning | On | Naming convention violation on Latin identifiers (`PascalCase` classes, `snake_case` functions) |
| `D001` | Info | Opt-in (`--kdoc`) | Public class or function missing `##` KDoc above it |
| `D002` | Error | **Always On** | KDoc `@param <name>:` does not match any parameter in the function signature |

---

## Sponsors & Support

**KiranaLint** is free, open-source software maintained independently by **Ravikirana Byadarahalli** under the MIT License. Sponsors receive visible logo, name, and link credit across our documentation sites, repository READMEs, and releases.

| Tier | Sponsors | How to Sponsor |
| :--- | :--- | :--- |
| **Founding & Platinum** | **[RV Anveshana](https://rvanveshana.com)** — *Open-Source Systems & AI Research* | [Contact RV Anveshana](https://rvanveshana.com/contact/) *(corporate sponsorship, invoices & priority support)* |
| **Gold & Community Backers** | *Your name or company logo here!* | [Support via Razorpay (UPI / Card)](https://razorpay.me/@ravikiranabyadarahalli) |

## Contributing

Bug reports, test cases, rule refinements, and documentation improvements are welcome. Read **[CONTRIBUTING.md](CONTRIBUTING.md)** to get started.

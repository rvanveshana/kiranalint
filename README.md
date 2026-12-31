# KiranaLint

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-14b8a6.svg)](https://rvanveshana.github.io/kiranalint/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com)

**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com) · **[Documentation & API Reference](https://rvanveshana.github.io/kiranalint/)**

Fast, configurable static analyzer and KEP-001 / KEP-002 style & docstring linter for **KiranaLang** (inspired by Ruff & Pylint). Compiles to a standalone native binary (`kiranalint.exe`).

## Rules Enforced
| Code | Severity | Description |
|---|---|---|
| `E001` | Warning | Direct call to internal `__kirana_*` runtime intrinsic (use `kirana.path` / `kirana.ffi`) |
| `E002` | Warning | Silent bare `except: pass` swallowing runtime errors |
| `E003` | Error | Variable shadows a built-in type or function (`int`, `str`, `list`, `len`, ...) |
| `E004` | Error | Loop-variable lambda capture trap (`for x in ...: fn(lambda: x)`) |
| `E005` | Warning | Unused imported symbol |
| `W001` | Warning | Missing `# kirana: language=en` header on line 1 |
| `W002` | Error | Tab character indentation (KEP-001 requires 4 spaces) |
| `W003` | Info | Line exceeds `maxLineLength` |
| `W004` | Warning | File exceeds `maxFileLines` (default `450`) |
| `W005` | Warning | Naming convention violation (`PascalCase` classes, `snake_case` functions) |
| `D001` | Info | Public class or function missing `##` KDoc doc-comment (when `requireKdoc: true`) |
| `D002` | Error | KDoc `@param` name does not match any parameter in the function signature |

## Quick Start
```bash
# Run via Kirana VM
kirana run src/main.krn -- path/to/project

# Build standalone native binary
kirana build -o dist/kiranalint.exe

# Run with JSON output for VS Code / CI
./dist/kiranalint.exe src/ --json --strict --kdoc
```

---

## Documentation, Author & Sponsor

- **Documentation & API Reference**: [https://rvanveshana.github.io/kiranalint/](https://rvanveshana.github.io/kiranalint/)
- **Author**: Ravikirana Byadarahalli
- **Sponsored by**: **[RV Anveshana](https://rvanveshana.com)** ([https://rvanveshana.com](https://rvanveshana.com))
- **License**: MIT
---

## Sponsors & Support

**KiranaLint** is free, open-source software maintained independently by **Ravikirana Byadarahalli**. Sponsors receive visible logo, name, and link credit across our documentation sites, repository READMEs, and releases.

| Tier | Sponsors | How to Sponsor |
| :--- | :--- | :--- |
| **Founding & Platinum** | **[RV Anveshana](https://rvanveshana.com)** — *Open-Source Systems & AI Research* | [Contact RV Anveshana](https://rvanveshana.com/contact/) *(corporate sponsorship, invoices & priority support)* |
| **Gold & Community Backers** | *Your name or company logo here!* | [Support via Razorpay (UPI / Card)](https://razorpay.me/@ravikiranabyadarahalli) |

## Contributing

Contributions of every kind — bug fixes, new features, tests, benchmarks, documentation improvements, and examples — are warmly welcomed! See **[CONTRIBUTING.md](CONTRIBUTING.md)** to get started, or support the project for free by starring the repository and sharing your feedback.
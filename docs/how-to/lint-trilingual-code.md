# How to Lint Trilingual KiranaLang Code

Configure language headers and lint English (`en`), romanized Kannada (`kn`), and Kannada Unicode (`knu`) files in one repository without false warnings.

KiranaLang supports three keyword scripts in the same project. KiranaLint selects the active language profile per file from line 1, so you can mix `en`, `kn`, and `knu` modules in one directory tree.

## Declare the Language Directive on Line 1

Every `.krn` file must start with one of the three KEP-001 directives on line 1 (UTF-8 BOM `U+FEFF` and `\r\n` line endings are stripped automatically):

```kirana
# kirana: language=en
```

```kirana
# kirana: language=kn
```

```kirana
# kirana: language=knu
```

If line 1 is missing or uses an unrecognized value (such as `# kirana: language=fr`), KiranaLint emits `W001` (`warning`) and falls back to the English (`en`) profile for all remaining checks on that file.

## Linting Romanized Kannada (`kn`) Files

With `# kirana: language=kn`, KiranaLint maps all keyword and built-in checks to Kanglish spellings:

```kirana
# kirana: language=kn
inda kirana.math tago sqrt

## Sankhyeya vargamoolavannu lekka maduttade.
## @param x: Olabaruva dashamsha sankhye.
## @returns Vargamoola moulya.
kriya root_val(x: float) -> float:
    kodu sqrt(x)
```

What KiranaLint checks in `kn` mode:

- **Imports (`E005`)**: Parses `inda ... tago ...` and `aagi` aliases (single-line and multi-line parenthesized forms).
- **Silent except (`E002`)**: Flags `tappu:` followed by `bidu`.
- **Built-in shadowing (`E003`)**: Flags assignments to `sankhye`, `padya`, `dashamsha`, `tarka`, `patti`, `kosha`, `gumpu`, `vidha`, `shreni`, `mudrisu`, and `malagu`.
- **Loop lambda capture (`E004`)**: Tracks `prati <var> alli <iterable>:` scopes and flags `lambda` closures capturing active loop variables.
- **Naming (`W005`)**: Checks `roopa` declarations for `PascalCase` and `kriya` declarations for `snake_case`, because `kn` identifiers use ASCII Latin characters.
- **KDoc (`D001` / `D002`)**: Checks `##` docstrings and `@param` tags on `roopa` and `kriya` declarations.

## Linting Kannada Unicode (`knu`) Files

With `# kirana: language=knu`, KiranaLint switches to Kannada script keywords and Unicode identifier scanning:

```kirana
# kirana: language=knu
ಇಂದ kirana.math ತಗೋ sqrt ಆಗಿ ವರ್ಗಮೂಲ

## ಸಂಖ್ಯೆಯ ವರ್ಗಮೂಲವನ್ನು ಲೆಕ್ಕಿಸುವ ವರ್ಗ.
ರೂಪ ಗಣಕ:
    ## ಒಳಬರುವ ಸಂಖ್ಯೆಯ ವರ್ಗಮೂಲವನ್ನು ಮರಳಿಸುತ್ತದೆ.
    ## @param ಅ: ಧನಾತ್ಮಕ ಸಂಖ್ಯೆ.
    ## @returns ವರ್ಗಮೂಲ ಫಲಿತಾಂಶ.
    ಕ್ರಿಯೆ ಲೆಕ್ಕ(ಅ):
        ಕೊಡು ವರ್ಗಮೂಲ(ಅ)
```

How `knu` differs from `en` and `kn`:

- **No false `W005` warnings**: Kannada script has no uppercase/lowercase distinction. `W005` calls `is_latin_ident(name)` and skips any identifier containing codepoints `>= 128`. If a `knu` file declares an ASCII Latin helper (for example `ಕ್ರಿಯೆ BadName():`), `W005` still applies to that Latin name.
- **Unicode `@param` matching (`D002`)**: Both `_parse_kdoc_param_line` and signature parameter parsing accept non-ASCII Unicode identifier characters (`>= 128`), so `## @param ಅ:` is validated against `ಕ್ರಿಯೆ ಲೆಕ್ಕ(ಅ):` just like ASCII parameters.
- **Built-in shadowing (`E003`)**: Flags assignments to `ಸಂಖ್ಯೆ`, `ಪಠ್ಯ`, `ದಶಾಂಶ`, `ತರ್ಕ`, `ಪಟ್ಟಿ`, `ಕೋಶ`, `ಗುಂಪು`, `ವಿಧ`, `ಶ್ರೇಣಿ`, `ಮುದ್ರಿಸು`, and `ಮಲಗು`.
- **Loop lambda capture (`E004`)**: Tracks `ಪ್ರತಿ <var> ಅಲ್ಲಿ <iterable>:` loops and flags `lambda` closures capturing Kannada loop variables such as `ಅಂಕಿ`.
- **Silent except (`E002`)**: Flags `ತಪ್ಪು:` followed by `ಬಿಡು`.
- **Unused imports (`E005`)**: Parses `ಇಂದ ... ತಗೋ ...` and `ಆಗಿ` aliases, and counts Unicode identifier occurrences across the file (including inside f-string `{...}` expressions).

## Keyword Comparison Table

| Construct | `en` | `kn` | `knu` |
| :--- | :--- | :--- | :--- |
| Function | `def` | `kriya` | `ಕ್ರಿಯೆ` |
| Class | `class` | `roopa` | `ರೂಪ` |
| For loop | `for` / `in` | `prati` / `alli` | `ಪ್ರತಿ` / `ಅಲ್ಲಿ` |
| Exception | `except` / `pass` | `tappu` / `bidu` | `ತಪ್ಪು` / `ಬಿಡು` |
| Import | `from` / `import` / `as` | `inda` / `tago` / `aagi` | `ಇಂದ` / `ತಗೋ` / `ಆಗಿ` |
| Lambda | `lambda` | `lambda` | `lambda` |

## Mixed-Language Repositories

You do not need separate `kiranalint.json` files for `en`, `kn`, and `knu` directories. A single command lints all three cleanly:

```bash
kiranalint --kdoc --strict src/
```

Each file is analyzed independently with the profile declared on its own line 1.

## Related Documentation

- How language profiles and Unicode masking work internally: [Architecture and lexical masking](../topics/architecture-and-masking.md).
- Complete list of shadowable built-ins per language: [Correctness rules reference](../reference/rules-correctness.md).
- Naming rules and Latin-only `W005` guards: [Style and KDoc rules reference](../reference/rules-style-and-kdoc.md).

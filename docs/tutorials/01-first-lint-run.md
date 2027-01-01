# Tutorial 1: Your First Lint Run

Install KiranaLint, create a small KiranaLang module with deliberate defects, run the analyzer, and fix each reported finding step by step.

This walkthrough takes about ten minutes. By the end, you will have a working `kiranalint` binary on your machine and a clear picture of how terminal diagnostics map back to your source code.

## Prerequisites

You need either:

- A prebuilt `kiranalint` archive from [GitHub Releases](https://github.com/rvanveshana/kiranalint/releases), or
- The `kirana` toolchain (`v0.6+`) installed locally if you prefer to compile KiranaLint from source.

## Step 1: Install KiranaLint

### Option A: Prebuilt binary (recommended)

Download the release archive for your platform:

- **Linux (`x86_64`)**: `kiranalint-linux-x86_64.tar.gz`
- **Windows (`x86_64`)**: `kiranalint-windows-x86_64.zip`

Extract the binary into a directory on your `PATH`, then verify it responds to `--help`:

```bash
kiranalint --help
```

Expected output:

```text
Usage: kiranalint [path ...] [--json] [--strict] [--kdoc] [--config <file>] [--max-line-length <N>] [--help]
```

### Option B: Build from source

Clone the repository, run the unit test suite, and compile a standalone native executable:

```bash
git clone https://github.com/rvanveshana/kiranalint.git
cd kiranalint
kirana test
kirana build src/main.krn -o dist/kiranalint
```

On Windows, write `dist/kiranalint.exe` as the output path. You can also run KiranaLint without compiling a binary via the Kirana VM:

```bash
kirana run src/main.krn -- --help
```

## Step 2: Create a Sample Project

Create a fresh directory with one KiranaLang file containing several common KEP-001 mistakes:

```bash
mkdir lint-demo
cd lint-demo
mkdir src
```

Save the following code as `src/inventory.krn`:

```kirana
from kirana.math import sqrt, sin

class item_record:
    def LoadTotal(prices: list) -> int:
        list = 0
        try:
            for p in prices:
                list = list + p
        except:
            pass
        return list
```

Notice there are five problems packed into eleven lines:

1. Line 1 is missing the `# kirana: language=en` header.
2. Both `sqrt` and `sin` are imported on line 1 and never used.
3. `item_record` is not `PascalCase` and `LoadTotal` is not `snake_case`.
4. `list = 0` shadows the built-in `list` type.
5. `except: pass` swallows any runtime failure silently.

## Step 3: Run KiranaLint

Point `kiranalint` at `src/`:

```bash
kiranalint src/
```

Expected output:

```text
src/inventory.krn:1:1  [E005 WARNING]  Unused import 'sqrt'
    hint: Remove unused imports to keep modules fast and clean.
src/inventory.krn:1:1  [E005 WARNING]  Unused import 'sin'
    hint: Remove unused imports to keep modules fast and clean.
src/inventory.krn:5:9  [E003 ERROR]  Variable 'list' shadows a built-in function or type
    hint: Rename the variable to avoid breaking built-in calls in this scope.
src/inventory.krn:9:9  [E002 WARNING]  Silent 'except: pass' hides runtime failures
    hint: Log, report via error handler, or handle the specific exception cleanly.
src/inventory.krn:1:1  [W001 WARNING]  Missing '# kirana: language=en' directive on line 1
    hint: Add '# kirana: language=en' (or kn/knu) as the first line per KEP-001.
src/inventory.krn:3:7  [W005 WARNING]  Class 'item_record' should use PascalCase
    hint: Rename class to PascalCase per KEP-001.
src/inventory.krn:4:9  [W005 WARNING]  Function 'LoadTotal' should use snake_case
    hint: Rename function to snake_case per KEP-001.

KiranaLint: checked 1 file(s) | 1 error(s), 6 warning(s), 0 info(s)
```

Because there is at least one `ERROR` (`E003`), the command exits with status code `1`.

### Reading a diagnostic line

Every finding follows the same format:

```text
<file>:<line>:<col>  [<code> <SEVERITY>]  <message>
    hint: <remediation>
```

- `E*` rules come from correctness and safety checks (`rules_correctness.krn`).
- `W*` rules come from KEP-001 style and maintainability checks (`rules_style.krn`).
- `D*` rules come from KEP-002 KDoc checks (`rules_style.krn`).

Correctness findings are printed first, followed by style and KDoc findings for the same file.

## Step 4: Fix the Findings One by One

Update `src/inventory.krn` to resolve every reported issue:

1. Add `# kirana: language=en` on line 1 (`W001`).
2. Remove the unused `kirana.math` imports (`E005`).
3. Rename `item_record` to `ItemRecord` and `LoadTotal` to `load_total` (`W005`).
4. Rename `list` to `total` (`E003`).
5. Bind the exception (`except err:`) and report it instead of `pass` (`E002`).

Replace `src/inventory.krn` with:

```kirana
# kirana: language=en

class ItemRecord:
    def load_total(prices: list) -> int:
        total = 0
        try:
            for p in prices:
                total = total + p
        except err:
            print("Failed to sum prices: " + str(err))
        return total
```

## Step 5: Re-run and Verify Exit Code 0

Run KiranaLint again:

```bash
kiranalint src/
```

Expected output:

```text

KiranaLint: checked 1 file(s) | 0 error(s), 0 warning(s), 0 info(s)
```

Check the exit status (`echo $?` on POSIX shells or `$LASTEXITCODE` in PowerShell): it is now `0`.

## Step 6: Try Strict Mode and Multiple Targets

By default, warnings alone do not fail the exit code—only `error` findings exit with `1`. Pass `--strict` to treat any `warning` as a failure as well, and pass multiple directories or files in a single run:

```bash
kiranalint --strict src/
```

If you also want to check a second directory (for example `tests/`), list both paths on the same command line:

```bash
kiranalint --strict src/ tests/
```

Flags may appear before, between, or after target paths.

## Next Steps

- Continue to [Tutorial 2: Enforcing KDoc and CI](../tutorials/02-enforcing-kdoc-and-ci.md) to add KEP-002 `##` documentation checks and automate linting in GitHub Actions.
- Browse the [CLI reference](../reference/cli.md) for every flag and exit code.
- See [How to fix common errors](../how-to/fix-common-errors.md) for quick before-and-after recipes across all 12 rules.

# Tutorial 2: Enforcing KDoc and CI

Add KEP-002 `##` KDoc coverage to a KiranaLang module, catch stale `@param` tags with `D002`, and wire `kiranalint --kdoc --strict` into GitHub Actions.

In [Tutorial 1](../tutorials/01-first-lint-run.md), you fixed KEP-001 correctness and style findings. This tutorial turns on KEP-002 API documentation enforcement and sets up a repeatable CI gate so regressions never reach `main`.

## Step 1: Turn On `--kdoc` on an Undocumented Module

Starting from `src/inventory.krn` at the end of Tutorial 1, run KiranaLint with `--kdoc`:

```bash
kiranalint --kdoc src/
```

Expected output:

```text
src/inventory.krn:3:1  [D001 INFO]  Public class 'ItemRecord' is missing a '##' KDoc comment
    hint: Add a '##' summary directly above the class per KEP-002.
src/inventory.krn:4:1  [D001 INFO]  Public function 'load_total' is missing a '##' KDoc comment
    hint: Document parameters and return value using '##' per KEP-002.

KiranaLint: checked 1 file(s) | 0 error(s), 0 warning(s), 2 info(s)
```

Notice two things about `D001`:

- It only checks **public** classes and functions (names that do not start with `_`).
- Its severity is `info`, so it guides documentation completeness without blocking runs unless you inspect `infos` or adopt it in review.

## Step 2: Write KEP-002 `##` KDoc Comments

Add `##` comments directly above `ItemRecord` and `load_total` with no blank line between the `##` block and the declaration (or between `##` and any `@decorator` lines).

Update `src/inventory.krn`:

```kirana
# kirana: language=en

## Aggregates pricing totals for a single inventory batch.
class ItemRecord:
    ## Sums numeric prices and logs any runtime addition error.
    ## @param prices: List of integer line-item prices.
    ## @returns Accumulated integer total (partial sum if an item raises).
    def load_total(prices: list) -> int:
        total = 0
        try:
            for p in prices:
                total = total + p
        except err:
            print("Failed to sum prices: " + str(err))
        return total

    def _format_debug(val: int) -> str:
        return "total=" + str(val)
```

Re-run with `--kdoc`:

```bash
kiranalint --kdoc src/
```

Expected output:

```text

KiranaLint: checked 1 file(s) | 0 error(s), 0 warning(s), 0 info(s)
```

Notice `_format_debug` did not require a `##` comment because its leading underscore marks it private.

## Step 3: See `D002` Catch a Stale `@param` Tag

Suppose you later refactor `load_total(prices: list)` to `load_total(line_items: list)` and forget to update `## @param prices:`.

Run KiranaLint **even without `--kdoc`**:

```bash
kiranalint src/
```

Expected output:

```text
src/inventory.krn:6:1  [D002 ERROR]  KDoc '@param prices' does not match any parameter of 'load_total'
    hint: Update or remove the stale @param tag to match the function signature.

KiranaLint: checked 1 file(s) | 1 error(s), 0 warning(s), 0 info(s)
```

`D002` is always enabled (unless explicitly listed in `disabledRules`) and has severity `error`, so stale documentation breaks the build immediately with exit code `1`. Update the tag to `## @param line_items:` to make the run pass again.

## Step 4: Save Defaults in `kiranalint.json`

Instead of repeating `--kdoc --strict` on every invocation, create `kiranalint.json` in your repository root:

```json
{
  "maxLineLength": 120,
  "maxFileLines": 450,
  "requireKdoc": true,
  "strict": true,
  "disabledRules": [],
  "ignorePaths": [".git", ".kirana", "dist", "zig-out", ".zig-cache", "node_modules"]
}
```

Now running `kiranalint src/` auto-discovers `kiranalint.json` and enforces both `requireKdoc` and `strict` automatically.

Remember that `W004` (`maxFileLines`) counts only non-KDoc lines (lines whose trimmed text does not start with `##`), so writing detailed multi-example KDoc comments will not push a module over its file-length budget.

## Step 5: Add a GitHub Actions Workflow

Create `.github/workflows/lint.yml` to run KiranaLint on every push and pull request:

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

      - name: Lint source tree
        run: kiranalint --kdoc --strict src/
```

On pull requests:

- Any `error` (`E003`, `E004`, `W002`, `D002`, or `E000`) fails the job with exit code `1`.
- Any `warning` (`E001`, `E002`, `E005`, `W001`, `W004`, `W005`) also fails the job because `--strict` is active.
- If you also want to fail CI on `info` findings (`W003`, `D001`), parse the `--json` output as shown in [How to integrate with CI and VS Code](../how-to/integrate-ci-and-vscode.md).

## Next Steps

- Learn every option in `kiranalint.json` in [How to configure KiranaLint per project](../how-to/configure-per-project.md).
- Read the design rationale behind KDoc checking in [KEP-001 and KEP-002 design](../topics/kep-001-and-kep-002.md).
- Inspect the full KDoc rule specification in [Style and KDoc rules reference](../reference/rules-style-and-kdoc.md).

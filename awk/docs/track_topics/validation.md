# Validation

Run these commands from the repository root.

## Example solutions

After changing an exercise's tests, template, or reference solution, run:

```bash
bin/validate_one_exercise exercises/practice/two-fer
```

Concept exercises work the same way:

```bash
bin/validate_one_exercise exercises/concept/basics
```

The script needs:

- `gawk`, `bats`, and `jq`.
- Bash 4.4 or newer first on your `PATH` (macOS's `/bin/bash` is too old).
- GNU awk as `awk` for `alphametics`, whose tests run `awk` instead of `gawk`.
- A UTF-8 locale for `mazy-mice`, such as `LC_ALL=en_US.UTF-8`.

It checks the skip lines, copies the tests, `bats-extra.bash`, and editor files into a temporary directory, copies the reference solution there under the stub's name, and runs all the tests.
It validates the **reference solution**, not the stub.
The exercise directory is never modified, so uncommitted changes to it are safe.
Give it the exercise's path rather than `.`, because it takes the exercise name from the argument.

For broad changes, validate all exercises, including deprecated ones:

```bash
bin/validate_exercises
```

It continues after a failure, lists the failed exercises at the end, and exits with a non-zero status.
It also warns about exercises that are missing from `config.json` or from the repository.

## Generated tests

After changing a template, an additional test case, or the generator, [regenerate](exercise-maintenance.md#regenerating-tests) each affected exercise, check that the diff contains only the intended changes, and validate it:

```bash
bin/generate_tests hamming
git diff
bin/validate_one_exercise exercises/practice/hamming
```

To check that every generated test file is current without changing any:

```bash
bin/generate_tests --check
```

See [Regenerating tests](exercise-maintenance.md#regenerating-tests) for the prerequisites, including an extra option needed on macOS.

## Configuration and metadata

For configuration, metadata, or documentation changes, run:

```bash
bin/configlet lint
```

To check the formatting of the exercise `.meta/config.json` files (add `--update` to rewrite them):

```bash
bin/configlet fmt
```

After changing a concept introduction or an `introduction.md.tpl`, check that the generated introductions are current:

```bash
bin/configlet generate
```

After changing the practice exercise list, check that it is ordered by difficulty, then name (prints `true`):

```bash
jq '.exercises.practice | . == sort_by(.difficulty, (.name | ascii_downcase))' config.json
```

Use `bin/fetch-configlet` only when `configlet` is needed and fetching it is acceptable.
It downloads the latest release into `bin/`, replacing any copy there.
Do not install global dependencies without approval.

## Shell scripts

Lint the track's shell scripts with ShellCheck:

```bash
shellcheck bin/ci bin/fetch-configlet bin/pr bin/validate_exercises bin/validate_one_exercise
```

## CI

[`.github/required-checks.yml`](../../.github/required-checks.yml) lists the checks a pull request must pass.

- `configlet / configlet`: runs Exercism's shared `configlet` workflow.
- `i18n / completeness`: fails when English text changed by the PR has no translation.
- `Check / Check exercises`: checks the order of exercises by difficulty and name.
- `Run shellcheck on scripts`: runs ShellCheck, ignoring `bats-extra.bash`.
- `ci`: validates each exercise that has an added, modified, or renamed `.awk`, `.bats`, `.bash`, or `.md` file.
- `Validate required checks`: when a PR changes a workflow or the list itself, confirms that the listed checks ran.

The `ci` check does not test changes limited to other files, so verify those locally.
These include templates, JSON files, `basics.sh` and its exemplar, and input files such as `passwd` and `input.csv`.
No pull request check runs the test generator.

All exercises are validated after a push to `main` by [`ci.yml`](../../.github/workflows/ci.yml).

Scheduled workflows [regenerate the tests](../../.github/workflows/generated-tests-up-to-date.yml), [run `configlet sync`](../../.github/workflows/run-configlet-sync.yml), and [check links](../../.github/workflows/links.yml).

When a maintainer adds the `ready-to-translate` label to a pull request, [`i18n-queue.yml`](../../.github/workflows/i18n-queue.yml) requests a translation of its English text.

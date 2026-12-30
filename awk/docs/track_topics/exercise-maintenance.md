# Maintaining exercises

- Keep instructions, tests, example solutions, stubs, and metadata consistent.
- When tests change, ensure the reference solution (`.meta/example.awk`, or the exemplar for a concept exercise) demonstrates the intended behavior and passes the complete test suite.
- Preserve the stub's intended level of guidance; do not turn it into another example solution.
- Use canonical data from `problem-specifications` and `.meta/tests.toml`.
  Do not invent canonical UUIDs or silently omit canonical cases.
  Mark a case the track does not implement with `include = false`.
- Do not modify `bats-extra.bash` unless updating the bundled library is part of the task, and then keep every exercise's copy identical.

## Student-facing documentation

`configlet sync` manages the `.docs/instructions.md` and `.docs/introduction.md` files of practice exercises that come from `problem-specifications`, so do not edit them by hand.
Put AWK-specific text in `.docs/instructions.append.md`.
The existing append files start with a level-1 heading, often just a placeholder, followed by level-2 headings.

A concept exercise's `.docs/introduction.md` is generated from `.docs/introduction.md.tpl`.
Edit the concept's `introduction.md` or the template, then regenerate from the repository root:

```bash
bin/configlet generate --update
```

The command asks for confirmation before writing.

## Test conventions

- A test file starts by running `load bats-extra`; `mazy-mice` is the only one that does not.
- Tests refer to files by relative path, so run them from the directory that contains them.
- Tests that create files remove them again, usually in a `teardown` function.
- In a practice exercise other than `hello-world`, tests start with this line, and only the first test's copy is commented out:

  ```bash
  [[ $BATS_RUN_SKIPPED == "true" ]] || skip
  ```

  `bin/validate_one_exercise` requires exactly one commented copy.
- Concept exercise tests have no skip lines.
  They name the instructions task they check with a `## task N` comment.

## Test generator

If a practice exercise has `.meta/template.j2`, treat its test file as generated.
Change the template, then regenerate rather than making edits that would be overwritten.
Without a template, edit the test file directly.

Templates use Jinja2 and are rendered by [`bin/generate_tests`](../../bin/generate_tests), which gives them:

- `header`: the shebang, the `load bats-extra` line, and a timestamp comment.
- `solution`: the exercise's solution filename.
- `cases`: the canonical cases listed in `.meta/tests.toml`, without those marked `include = false` or replaced by an included case that reimplements them, followed by any from `.meta/additional-test-cases.json`.
- Each case also has `descriptions` (group names plus the case description) and `expect_error`.
  Error cases have `expect_error_msg`, and cases with a single input have `given`.
- Filters: `quote`, `repr`, `format_list`, `tojson`, `camel_to_kebab`, `camel_to_screaming`, and `camel_to_snake`.
  `quote` currently works only for booleans, and lists of them; it raises an error for a string.

A template must write the skip line itself, commented out when `loop.first` is true.
Copy the pattern from a similar exercise, such as `gigasecond` for plain output, `hamming` for errors, or `forth` for additional cases and a hand-written test.

### Track-specific test cases

To add a case that is not in the canonical data, put it in `.meta/additional-test-cases.json`, not in `.meta/tests.toml`.
The file holds a JSON array of cases in the canonical format, without a `uuid`.

## Regenerating tests

```bash
bin/generate_tests hamming
```

Run it from the repository root, because it uses relative paths.
It needs:

- Python 3.11 or newer.
- The Jinja2 package.
- A copy of the `problem-specifications` repository.

By default, the script looks for `problem-specifications` in `exercism/configlet/problem-specifications` under `$XDG_CACHE_HOME`, or under `~/.cache` when that variable is unset.
On macOS, `configlet` keeps its copy under `~/Library/Caches` instead, so pass the location:

```bash
bin/generate_tests --problem-specifications ~/Library/Caches/exercism/configlet/problem-specifications hamming
```

The script accepts any number of slugs, and with none it processes every practice exercise that has a template.
Naming an exercise without a template is an error.
It rewrites a test file only when something besides the timestamp line changes.

- `--check` writes no test files; it lists the exercises whose tests are out of date and exits with status 1 if there are any.
- `--pull` first runs `git pull` in the `problem-specifications` copy, which needs network access.

Python also writes `bin/__pycache__/`, which git does not ignore.
Set `PYTHONDONTWRITEBYTECODE=1` to prevent that, or do not commit the directory.

Report missing prerequisites rather than claiming generation succeeded.
Review the diff, then see [validation.md](validation.md) for checking the result.

A [scheduled workflow](../../.github/workflows/generated-tests-up-to-date.yml) runs the generator twice a month against the latest `problem-specifications` and opens a pull request with any changes.

## Syncing with problem-specifications

Check one exercise for upstream changes (omit `--exercise` to check them all):

```bash
bin/configlet sync --exercise hamming --docs --metadata --tests
```

Add `--update` to apply the changes.
Without `--offline`, `configlet` also updates its cached copy of `problem-specifications`, which needs network access.
After `.meta/tests.toml` changes, regenerate the tests, update the example solution if needed, and validate.

Another [scheduled workflow](../../.github/workflows/run-configlet-sync.yml) runs `configlet sync` each month.

## Adding a practice exercise

First check that the exercise is not listed as foregone in `config.json`.
Then follow [HOWTO-port-an-exercise.md](../../HOWTO-port-an-exercise.md), which starts from the Bash track's version of the exercise.
Its steps need a checkout of the Bash track in `../bash`, `jq`, and network access.

The guide predates the test generator, so it does not mention `.meta/template.j2`.
A template copied from the Bash track generates Bash tests: adapt it for AWK and regenerate, or delete it.

Keep the practice exercises in `config.json` ordered by difficulty, then name.

## Changes that re-run student solutions

Changing an exercise's tests or other important files can make the website re-run students' solutions.
A [workflow](../../.github/workflows/no-important-files-changed.yml) runs a check when a pull request that touches exercise files outside the `.docs/`, `.meta/`, `.approaches/`, and `.articles/` directories is opened.

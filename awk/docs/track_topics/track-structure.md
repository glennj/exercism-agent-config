# Track structure

How the AWK track repository is organized.
Read this before adding, moving, or editing track content.

## Repository hierarchy

- `exercises/practice/<slug>/`: practice exercises.
- `exercises/concept/<slug>/`: concept exercises.
- `exercises/shared/.docs/`: student-facing documentation shared by the exercises (`help.md`, `tests.md`).
- `concepts/<slug>/`: concept documentation (`about.md`, `introduction.md`, `links.json`, `.meta/config.json`).
- [`concepts/TODO.md`](../../concepts/TODO.md): ideas for future concepts.
- [`config.json`](../../config.json): track-level configuration, including the exercise lists, the default exercise filenames under `files`, and the slugs of foregone exercises.
- `docs/`: track-level documentation, indexed by [`docs/config.json`](../config.json), plus the code snippets `SNIPPET.txt` and `SIGN_UP_SNIPPET.txt`.
- `bin/`: track tooling (see below).
- `.github/`: CI workflows, `CODEOWNERS`, `labels.yml`, and `required-checks.yml`.
- `.appends/`: repository-specific additions to Exercism's org-wide files.
- [`README.md`](../../README.md): the language variant and testing framework.
- [`HOWTO-port-an-exercise.md`](../../HOWTO-port-an-exercise.md): how to port a practice exercise from the Bash track.
- [`.editorconfig`](../../.editorconfig): formatting rules for each file type.
- `.lycheeignore`: URL patterns excluded from the link check.

## Tooling

| Script | Purpose |
| --- | --- |
| `bin/generate_tests` | generate practice exercise test files from templates (Python) |
| `bin/generator_lib.py` | library used by `bin/generate_tests`; not run directly |
| `bin/validate_one_exercise` | test one exercise's reference solution |
| `bin/validate_exercises` | test every exercise's reference solution |
| `bin/ci` | CI helper: runs `bin/validate_exercises` |
| `bin/pr` | CI helper: validate the exercises that own the files given as arguments |
| `bin/fetch-configlet`, `bin/fetch-configlet.ps1` | download `configlet` into `bin/` |

`bin/configlet` is a downloaded binary that git ignores.
Changes to the `fetch-configlet` scripts belong in the `exercism/configlet` repository.

## Practice exercise layout

Practice exercises live in `exercises/practice/<slug>/`.
Read each exercise's `.meta/config.json` to confirm its configured filenames.
The filenames keep the hyphens of the slug.

- `<slug>.awk`: student-facing stub; normally remains incomplete.
- `test-<slug>.bats`: Bats tests delivered to students.
- `bats-extra.bash`: bundled copy of the Bats support and assertion functions, identical in every exercise.
- `.meta/example.awk`: reference solution; must pass all tests.
- `.meta/template.j2`: test-generation template, when present.
- `.meta/additional-test-cases.json`: track-specific test cases for the generator, when present.
- `.meta/tests.toml`: canonical test selection and metadata, when present.
- `.meta/config.json`: exercise metadata and file mappings.
- `.docs/instructions.md`: student-facing instructions.
- `.docs/introduction.md`, `.docs/instructions.append.md`, `.docs/hints.md`: optional student-facing documentation.

Exceptions:

- The files of `eliuds-eggs` are named `pop-count.awk` and `test-pop-count.bats`.
- `automated-readability-index` and `mazy-mice` do not come from `problem-specifications`, so they have no `.meta/tests.toml`.
- `list-ops` and `mazy-mice` give students an extra AWK file, listed under `files.editor` in `.meta/config.json`.

Deprecated exercises stay in the repository and are marked with `"status": "deprecated"` in `config.json`.

## Concept exercise layout

Concept exercises live in `exercises/concept/<slug>/`.

- `<slug>.awk`: student-facing stub.
- `test-<slug>.bats`: Bats tests delivered to students.
- `bats-extra.bash`: as in practice exercises.
- `.meta/exemplar.awk`: reference solution; must pass all tests.
- `.meta/design.md`: learning objectives, scope, and prerequisites; `vehicle-purchase` has none.
- `.meta/config.json`: exercise metadata and file mappings.
- `.docs/instructions.md`, `.docs/hints.md`: student-facing instructions and hints.
- `.docs/introduction.md.tpl`: source of `.docs/introduction.md`, which pulls in a concept's introduction with `%{concept:<slug>}`.

The `basics` exercise is solved with a shell script that contains AWK commands, so its files are `basics.sh` and `.meta/exemplar.sh`.

An exercise may list input files under `files.editor` in `.meta/config.json`, such as `passwd` in `basics` and `input.csv` in `simple-report`.

---
name: review-concept-exercise
description: >-
  Perform a code review of an Exercism Bash track concept exercise
  (exercises/concept/<slug>/) across four areas: instructions and hints
  documentation, stub interface, test completeness, and exemplar idiomaticity.
  Strictly read-only: runs read-only validation checks and reports findings
  with concrete suggested edits without modifying files. Use when asked for a
  code review, or to review, audit, or critique a concept exercise (given
  either an exercise slug or a concept slug).
---

# Review Concept Exercise

Review a Bash track concept exercise (`exercises/concept/<slug>/`) for documentation quality, stub interface accuracy, test completeness, and idiomatic Bash exemplar code.

**This is a strictly read-only skill.**
Do not create, edit, or delete any repository files.
Only read files, run read-only validation commands (`bin/validate_one_exercise`, `shellcheck`, `bin/configlet lint`), and report your findings.

## Learner Persona

Adopt this persona when reviewing student-facing files:

- You are a junior developer who is comfortable with basic programming concepts in another language, but new to Bash.
- You only know the Bash syntax, commands, and idioms taught in this exercise's concept and its prerequisites (and their transitive prerequisites).
- You do not yet know concepts that appear later in the syllabus or in unrelated branches.

## Workflow

### 1. Identify the Exercise and Its Concept Context

1. Determine the target `<exercise-slug>` from the user's input:
   - If the user provides a path or slug that matches `exercises/concept/<slug>/`, use `<slug>` as `<exercise-slug>`.
   - If the user provides a concept slug instead, look up the exercise in `config.json` under `.exercises.concept` whose `concepts` array includes it (if several match, ask which one to review).
   - If the user says something contextual such as "review this", infer the exercise from the conversation.
   - Only ask the user to clarify if no exercise or concept can be identified.
2. Read `config.json` under `.exercises.concept` to find the exercise's `concepts` and `prerequisites`.
3. Read <https://exercism.org/tracks/bash/concepts> to see where the concept fits in the syllabus.
4. Read `concepts/<concept-slug>/introduction.md` (and those of prerequisites when needed) to establish what the learner knows before starting.
5. Read [bash-conventions.md](../../../docs/track_topics/bash-conventions.md), [validation.md](../../../docs/track_topics/validation.md), [POLICIES.md](../../../POLICIES.md), [AGENTS.md](../../../AGENTS.md), and [add-concept-exercise](../add-concept-exercise/SKILL.md), which describes the expected exercise files.

### 2. Read All Exercise Files

Filenames use the snake_case form of the exercise slug (`<snake_slug>`).
Read the following files under `exercises/concept/<exercise-slug>/`:

1. `.docs/instructions.md`
2. `.docs/hints.md`
3. `.docs/introduction.md` and `.docs/introduction.md.tpl`
4. `.meta/config.json` and `.meta/design.md`
5. `<snake_slug>.sh` (the student stub)
6. `<snake_slug>.bats` (the test suite)
7. `.meta/exemplar.sh` (the reference solution)
8. Confirm `bats-extra.bash` exists and matches the copy in a practice exercise.

### 3. Run Read-Only Validation Checks

Run these from the repository root and record their results:

1. `bin/validate_one_exercise exercises/concept/<exercise-slug>`
2. `shellcheck exercises/concept/<exercise-slug>/<snake_slug>.sh exercises/concept/<exercise-slug>/.meta/exemplar.sh`
   (`bin/lint` skips `wip` exercises, so run `shellcheck` directly.)
3. `bin/configlet lint`, if `bin/configlet` is present.

If there are bash versions in `~/bash`, also run the tests and the examples in `.docs/` with each of them, as described in [validation.md](../../../docs/track_topics/validation.md#other-bash-versions).

Do not fetch or install anything.
Report any check that could not run.

### 4. Evaluate Across the Four Review Areas

#### A. Document Review (`.docs/`, `.meta/`)

Check `.docs/instructions.md`, as the learner persona:

- **Readability**: Flag abrupt transitions, unclear or dense sentences, jargon without context, or cognitive overload.
- **Task completeness and clarity**: Opens with a story followed by numbered tasks (`## 1. ...`, `## 2. ...`).
  Every task states the inputs, the exact output, the exit status where it matters, and edge cases, with example invocations where helpful.
- **Prerequisite alignment**: Assumes nothing the learner has not been taught.
- **Markdown style**: Ventilated prose, a blank line before and after every heading and list, and heading levels that increase by at most 1.

Check `.docs/hints.md` and metadata:

- `.docs/hints.md` has a `## General` section and task sections mirroring the instruction headings.
- Hints nudge learners toward commands, options, and syntax patterns without giving away solution lines or copy-pasteable expressions.
- Links point to reference docs, such as the GNU Bash manual.
- Hints do not link to or mention the track's concept pages: the exercise's introduction should contain everything that is needed.
- `.meta/config.json` defines `authors`, `files.solution`, `files.test`, `files.exemplar`, `files.invalidator`, and a one-sentence `blurb`.
- `.docs/introduction.md.tpl` contains only `# Introduction` and `%{concept:<concept-slug>}`, and `.docs/introduction.md` is in sync with the concept's introduction.
- Every learning objective in `.meta/design.md` is taught and, where practical, exercised.

#### B. Stub Review (`<snake_slug>.sh`)

- **Interface match**: The arguments, input, and output described in the comments agree with the instructions and tests.
- **Guiding comments only**: Starts with `#!/usr/bin/env bash` and never contains a working solution.

#### C. Test Suite Review (`<snake_slug>.bats`)

- **Structure**:
  - Starts with `#!/usr/bin/env bats` and `load bats-extra`.
  - Contains **no `skip` directives**.
  - Declares every test function in the comment style, `test_snake_case_name() { # @test`.
    Flag any `@test "description" {` declaration.
  - Test order matches the numbered tasks.
  - Uses `run bash <snake_slug>.sh ...` with the `assert_*` helpers.
  - Does not require a particular function unless the task demands it.
- **Completeness**:
  - Every task has test coverage.
  - Every example in the instructions is consistent with (and ideally covered by) the tests.
  - Edge cases are tested: empty arguments, whitespace, glob characters, zero or negative values.
  - Documented error cases assert both the failure status and the output.

#### D. Exemplar Review (`.meta/exemplar.sh`)

- **Idiomatic Bash**:
  - Follows the Google Shell Style Guide and the track's Bash conventions.
  - Quotes expansions unless splitting or globbing is intended.
  - Uses `local` in functions and prefers builtins where appropriate.
  - Clear variable names, minimal complexity, no dead code or diagnostic output.
- **Pedagogical alignment**:
  - Models clean style using the target concept and its prerequisites.
  - Avoids features from later concepts.

### 5. Present the Review

Organize the report into these sections:

1. **Summary**: Overall readiness and a count of findings by severity.
2. **Validation Checks**: Exact commands run and their results.
3. **Instructions, Hints, and Metadata**
4. **Stub Interface**
5. **Test Completeness**
6. **Exemplar Idiomaticity**

Tag every finding with a severity level:

- **Must Fix**: Correctness bugs, failing tests, interface mismatches, missing task or edge-case coverage, working code in the stub, or untaught concepts that block learners.
- **Suggestion**: Clarity improvements, more idiomatic patterns, better hints, or stronger tests.
- **Nit**: Minor style, formatting, or ventilated-prose issues.

For every finding, include the file path and line numbers, explain the issue, and give a concrete suggested edit.
If a section has no issues, state `No issues found.`

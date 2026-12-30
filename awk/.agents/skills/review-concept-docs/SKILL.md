---
name: review-concept-docs
description: >-
  Review Exercism AWK track concept documents (introduction.md and about.md)
  from the perspective of a junior developer who only knows AWK from the
  prerequisite concept docs. Strictly read-only: reports untaught ideas,
  confusing sections, hard-to-read sentences, and AWK-track style issues
  without editing files. Use when asked to review, critique, or audit concept
  docs for readability and prerequisite alignment.
---

# Review Concept Docs (AWK track)

Review a concept's documentation (`concepts/<slug>/introduction.md` and `concepts/<slug>/about.md`) from the perspective of a junior developer learning AWK through the Exercism track.

**This is a strictly read-only skill.**
Do not create, edit, or delete any files, and do not run any commands that modify the repository.
Only read files and report your findings.

## Learner Persona

Adopt this persona while reading:

- You are a junior developer who only knows AWK from reading the prerequisite concept docs in this repository (and their transitive prerequisites).
- You do **not** know AWK features that appear later in `concepts/README.md` (such as `getline` or coprocesses) or in unrelated branches of the concept graph (for example, `arrays` when reviewing a concept that only depends on `variables` / `string-formatting`).
- You want clear, concrete explanations, runnable examples with visible output, and minimal unexplained jargon.

## Workflow

### 1. Identify the Concept and Its Prerequisites

1. Determine the target `<slug>` from the user's input.
   - If the user provides a concept slug, use it directly.
   - If the user says something contextual such as "review this", infer `<slug>` from the concept most recently created or discussed in the conversation.
   - Only ask the user to clarify `<slug>` if none was provided and none can be inferred from context.
2. Read `concepts/README.md` and `config.json` to trace `<slug>`'s prerequisites in the Mermaid concept graph and concept exercise entries.
3. Check existing `concepts/<prereq>/about.md` files (or search with `git grep`) whenever you are unsure whether a syntax form, builtin, or option has already been taught.

### 2. Read the Concept Documents

1. Run `diff -u concepts/<slug>/introduction.md concepts/<slug>/about.md` (read-only).
   In the AWK track, `about.md` may cover more than `introduction.md`.
   Report content that is only in `introduction.md`, and places where the two files contradict each other.
2. Read `concepts/<slug>/about.md` from start to finish carefully as a first-time learner.
3. Optionally check `concepts/<slug>/links.json` and `concepts/<slug>/.meta/config.json` for obvious issues such as a missing blurb.

### 3. Evaluate and Collect Findings

Look for issues in these categories:

1. **Untaught ideas and prerequisite gaps**:
   - AWK syntax, builtin functions, builtin variables, or `gawk` options used without explanation that have not been taught in `<slug>`'s prerequisite concepts (for example, `getline` or arrays on an unrelated branch).
   - Features from earlier concepts that are uncommon enough to deserve a brief inline comment (for example, `$1 = $1` or `!seen[$0]++`).
   - Forward references to terms or tools not yet introduced in the document.
2. **Hard-to-understand sections**:
   - Opening paragraphs that do not say, in the first sentence or two, both what the feature is and what problem it solves.
   - Examples whose output or runtime behavior is not shown (especially for functions).
   - Abrupt transitions, unexplained escapes (such as `"\\."` in a dynamic regex), or formulas (such as `substr($0, RSTART, RLENGTH)`) that would benefit from a quick concrete example.
3. **Hard-to-read sentences**:
   - Long, dense, or multi-clause sentences that pack too many new terms into one line.
   - Unexplained jargon (for example, `POSIX` without context) or awkward phrasing.
   - Prose that does not match the tone described under "Student-facing prose" in [awk-conventions.md](../../../docs/track_topics/awk-conventions.md#student-facing-prose).
4. **AWK-track conventions and markdown style**:
   - Names other than AWK for the language, and `awk` or `gawk` for the interpreter.
   - Features that are not in POSIX awk but are not pointed out as `gawk` features.
   - Inline markdown links instead of reference-style links (`[label][id]`).
   - Reference link target definitions placed **outside** a `~~~~` fenced admonition block when the link is used inside that block.
   - Non-ventilated prose (multiple sentences on one line) or missing blank lines before/after headers and lists ([AGENTS.md][agents]).
   - Contradictions between `introduction.md` and `about.md`.
5. **Scope and cognitive load**:
   - Sections or examples that introduce unrelated syntax noise or belong in an optional `~~~~exercism/advanced` callout.

### 4. Present the Review

Organize your report clearly:

- **Summary**: Overall impression from the junior developer's perspective.
- **Findings by category** (omit empty categories or state explicitly that there are no issues):
  - Reference exact line numbers and quote the relevant line or snippet.
  - Explain why a junior developer would stumble or which convention is violated.
  - Give a concrete suggested rewrite (without editing any files).
- **What already reads well**: Briefly note the parts that are clear and well-paced.

[agents]: ../../../AGENTS.md

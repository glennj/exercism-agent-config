---
name: create-concept-docs
description: >-
  Create Exercism concept documentation (concepts/<slug>/about.md,
  introduction.md, links.json, .meta/config.json), register the concept in
  config.json, and update concepts/README.md for the Exercism AWK track.
  Use when asked to create, draft, plan, or scaffold concept docs for a topic
  in the AWK track.
---

# Create Concept Docs (AWK track)

Create the Exercism concept documentation, `concepts/README.md` update, and `config.json` registration for a concept in the AWK track.

## Guiding Principles

- **`about.md` may go further than `introduction.md`**: `concepts/<slug>/introduction.md` holds what a student needs for the concept exercise, and `concepts/<slug>/about.md` holds the same content plus any extra detail.
  Whenever you edit something that appears in both files, apply the same change to the other.
- **Naming**: call the language AWK and the interpreter `awk` or `gawk`.
- **Tone**: match the Tcl and MoonScript tracks, as described under "Student-facing prose" in [awk-conventions.md](../../../docs/track_topics/awk-conventions.md#student-facing-prose).
- **Open with what and why together**: in the first sentence or two, say what the feature is and what problem it solves.
  Do not open with a long description of the problem, or with syntax that has no stated purpose.
- **Only assume prerequisite concepts**: check `concepts/README.md` and `config.json` to see which concepts precede `<slug>`.
  Do not casually rely on untaught features (for example, `getline`, or concepts on a separate branch like `arrays`).
  When a snippet uses a helpful feature learners have not seen recently, add a brief inline comment explaining it.
- **Right-sized concepts**: the concept exercise will practice what the concept documents cover, and should be easy for an AWK expert and challenging, but not too difficult, for someone learning AWK.
  Keep each concept focused on one cohesive slice, so that it does not force the exercise to become too large.
- **Suggest splitting when too large**: in step 1 (or while drafting), if the concept's **Teaches** list in `concepts/README.md` covers too many distinct features, idioms, or mental models for one exercise, **stop and suggest splitting it into multiple smaller concepts** before writing the files.
- **Avoid premature forward references and unexplained jargon**: introduce a concept or term before referencing it, and prefer plain phrasing over unexplained technical labels.
- **AWK style in examples**:
  - Use 4-space indentation (matching `config.json` `online_editor.indent_size: 4`).
  - Write for GNU awk, and point out which features are not in POSIX awk.
    See [awk-conventions.md](../../../docs/track_topics/awk-conventions.md).
  - Prefer pattern-action pairs over an `if` around a whole action.
  - Show sample calls and expected output for function examples so learners immediately see how they behave.
- **Markdown style**:
  - Follow ventilated prose ([AGENTS.md][agents-md]): one sentence per line.
  - Put a blank line before and after every heading and every list.
  - Use reference-style markdown links (`[label][id]`) rather than inline links.
  - When a reference link appears inside a `~~~~` fenced admonition block (such as `~~~~exercism/advanced` or `~~~~exercism/caution`), put its `[id]: <url>` target definition **inside** that same `~~~~` block.

## Workflow

### 0. Check the current branch

Before starting, check the current git branch (`git branch --show-current`).
If you are on `main`, suggest creating a new branch named `concept-<slug>` before making any changes.

### 1. Check `concepts/README.md` and `config.json`

1. Read `concepts/README.md` to check the design principles, the Mermaid concept tree, the implemented concepts, and the proposed ones.
2. Confirm the concept's slug, display name, and prerequisites with the user if anything is ambiguous.
3. Check whether `concepts/<slug>/` already exists so you do not overwrite existing work unintentionally.
4. Check that the concept is small enough for one exercise (see "Suggest splitting when too large" above).

### 2. Gather metadata

1. Determine the author handle for `.meta/config.json` (check existing `.meta/config.json` files or `git config user.name`).
2. Generate a lowercase UUID v4 for `config.json`:
   - Run `bin/configlet uuid` or `uuidgen | tr '[:upper:]' '[:lower:]'`.

### 3. Write `concepts/<slug>/about.md` and `concepts/<slug>/introduction.md`

1. Write `concepts/<slug>/about.md` starting with `# About`.
2. Open with a short paragraph that says what the feature is and what problem it solves, before introducing its syntax.
3. Build from basic syntax to common idioms and edge cases, keeping the scope focused on what one concept exercise can reasonably practice.
4. Put optional deep dives or external tools (such as the `gawk` debugger) in a `~~~~exercism/advanced` block, with any reference link definitions placed inside that block.
5. Copy `about.md` to `introduction.md`, change line 1 to `# Introduction`, and remove any detail that belongs only in `about.md`.

### 4. Curate `concepts/<slug>/links.json`

Create `concepts/<slug>/links.json` as a JSON array of objects with `url` and `description` keys:

```json
[
  {
    "url": "https://www.gnu.org/software/gawk/manual/html_node/...",
    "description": "Concise description of the linked AWK documentation."
  }
]
```

Prefer the official GNU awk manual, _GAWK: Effective AWK Programming_.
Verify that every URL is real and accurate; never invent URLs or anchors.

### 5. Write `concepts/<slug>/.meta/config.json`

```json
{
  "authors": [
    "<github-handle>"
  ],
  "contributors": [],
  "blurb": "<Concise one-sentence summary.>"
}
```

### 6. Register the concept in `config.json` and `concepts/README.md`

1. Add an entry to the top-level `"concepts"` array in `config.json`:

   ```json
   {
     "uuid": "<generated-uuid>",
     "slug": "<slug>",
     "name": "<Human Readable Title>"
   }
   ```

2. In the Mermaid diagram in `concepts/README.md`, check that the concept has an edge from each prerequisite (for example, `variables --> field-manipulation`), and add any that are missing.
3. Check that the concept's section in `concepts/README.md` (prerequisites, what it teaches, exercise idea) matches the documents you wrote, and add the section if there is none.
   Leave the concept among the proposed ones until it has a concept exercise.

### 7. Validate

1. Compare `introduction.md` and `about.md`, and confirm that every difference beyond line 1 is intended:

   ```bash
   diff -u concepts/<slug>/introduction.md concepts/<slug>/about.md
   ```

2. Validate JSON files (`jq empty config.json concepts/<slug>/links.json concepts/<slug>/.meta/config.json`).
3. Run `bin/configlet lint` if available.
   Note that `configlet` may report that the new concept does not yet have an accompanying concept exercise.
4. Inspect `git status` and `git diff` to confirm only the intended files were changed.

### 8. Offer to review

After validating the files, ask the user if they want to run the `review-concept-docs` skill on the new concept (rather than performing the review automatically).

[agents-md]: ../../../AGENTS.md

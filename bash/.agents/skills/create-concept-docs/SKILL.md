---
name: create-concept-docs
description: >-
  Create Exercism concept documentation (concepts/<slug>/about.md,
  introduction.md, links.json, .meta/config.json), register the concept in
  config.json, and update concepts/README.md for the Exercism bash track.
  Use when asked to create, draft, plan, or scaffold concept docs for a topic
  in the bash track.
---

# Create Concept Docs (bash track)

Create the Exercism concept documentation, `concepts/README.md` update, and `config.json` registration for a concept in the bash track.

## Guiding Principles

- **Identical `introduction.md` and `about.md`**: in the bash track, `concepts/<slug>/introduction.md` and `concepts/<slug>/about.md` must have identical content, differing only on line 1 (`# Introduction to <Name>` vs `# About <Name>`).
  Whenever you edit one file, apply the exact same change to the other.
- **Lowercase `bash`**: write `bash` in lowercase unless it starts a sentence (or appears in a proper title or URL, such as `Bash Reference Manual` or `BashFAQ/035`).
- **Lead with "why"**: open by describing the frustration or problem the feature solves, then introduce the feature and how it helps.
- **Only assume prerequisite concepts**: check `concepts/README.md` and `config.json` to see which concepts precede `<slug>`.
  Do not casually rely on untaught features (for example, `set -u`, or concepts on a separate branch like `arrays`).
  When a snippet uses a helpful feature learners have not seen recently, add a brief inline comment explaining it.
- **Avoid premature forward references and unexplained jargon**: introduce a concept or term before referencing it, and prefer plain phrasing over unexplained technical labels.
- **Bash style in examples**:
  - Use 4-space indentation (matching `config.json` `online_editor.indent_size: 4`).
  - Prefer arithmetic conditionals (`if (( ... )); then`) over `[[ ... -ne ... ]]` for numeric comparisons.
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

1. Read `concepts/README.md` to check the Mermaid concept flow diagram, numbered concept list, and `## More Concepts to Add`.
2. Confirm the concept's slug, display name, and prerequisites with the user if anything is ambiguous.
3. Check whether `concepts/<slug>/` already exists so you do not overwrite existing work unintentionally.

### 2. Gather metadata

1. Determine the author handle for `.meta/config.json` (check existing `.meta/config.json` files or `git config user.name`).
2. Generate a lowercase UUID v4 for `config.json`:
   - Run `bin/configlet uuid` or `uuidgen | tr '[:upper:]' '[:lower:]'`.

### 3. Write `concepts/<slug>/about.md` and `concepts/<slug>/introduction.md`

1. Write `concepts/<slug>/about.md` starting with `# About <Name>`.
2. Open with a paragraph explaining *why* the feature exists before introducing its syntax.
3. Build from basic syntax to common idioms and edge cases, keeping the scope focused on what one concept exercise can reasonably practice.
4. Put optional deep dives or external tools (such as GNU `getopt`) in a `~~~~exercism/advanced` block, with any reference link definitions placed inside that block.
5. Copy `about.md` to `introduction.md` and change only line 1 to `# Introduction to <Name>`.

### 4. Curate `concepts/<slug>/links.json`

Create `concepts/<slug>/links.json` as a JSON array of objects with `url` and `description` keys:

```json
[
  {
    "url": "https://www.gnu.org/software/bash/manual/bash.html#...",
    "description": "Concise description of the linked bash documentation."
  }
]
```

Prefer the official GNU Bash Reference Manual, Wooledge BashFAQ/BashGuide, and relevant ShellCheck wiki pages.
Verify that every URL is real and accurate; never invent URLs or anchors.

### 5. Write `concepts/<slug>/.meta/config.json`

```json
{
  "authors": [
    "<github-handle>"
  ],
  "contributors": [],
  "blurb": "<Concise one-sentence summary using lowercase 'bash' mid-sentence.>"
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

2. Update the Mermaid diagram in `concepts/README.md` with the prerequisite edge (for example, `"Here Documents" ||--|| "Option Parsing with getopts" : ""`).
3. Move the topic from `## More Concepts to Add` into the numbered concept list with a short bullet outline.

### 7. Validate

1. Verify `introduction.md` and `about.md` differ only on line 1:

   ```bash
   diff -u concepts/<slug>/introduction.md concepts/<slug>/about.md
   ```

2. Validate JSON files (`jq empty config.json concepts/<slug>/links.json concepts/<slug>/.meta/config.json`).
3. Run `bin/configlet lint` (or `configlet lint --offline`) if available.
   Note that `configlet` may report that the new concept does not yet have an accompanying concept exercise.
4. Run the examples and compare their output with what the document shows.
   If there are bash versions in `~/bash`, run them with each one, as described in [validation.md](../../../docs/track_topics/validation.md#other-bash-versions).
5. Inspect `git status` and `git diff` to confirm only the intended files were changed.

### 8. Offer to review

After validating the files, ask the user if they want to run the `review-concept-docs` skill on the new concept (rather than performing the review automatically).

[agents-md]: ../../../AGENTS.md

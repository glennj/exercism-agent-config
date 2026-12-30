# AWK conventions

- Write for GNU awk (`gawk`), not POSIX `awk`; see the [track README](../../README.md#language-variant).
  Namespaces, arrays of arrays, and other `gawk` features are allowed.
- In tests, run solutions with `gawk`, because plain `awk` is a different program on some systems, including macOS.
- In prose, call the language AWK and the interpreter `awk` or `gawk`.
- The track has no separate style guide.
  Follow [`.editorconfig`](../../.editorconfig), which sets four-space indentation for `.awk` and `.bats` files.
- Match the surrounding file's established style.
- Avoid unnecessary dependencies and unrelated rewrites.
- Preserve LF line endings.

## Student-facing prose

Match the tone of the Tcl and MoonScript tracks in concept documents, instructions, hints, and stub comments: clear, direct, and practical, without fluff.

- Write for someone who can already program but is new to AWK.
  Explain what is particular to AWK, not basic programming ideas.
- State facts plainly in the present tense, and give advice as an instruction: "Use `split` to ...", "Always close ...".
- Say why a rule matters, or what goes wrong without it.
- Address the student as "you", not "we" or "let's".
- Follow an explanation with a short example that shows its result, then point out anything surprising in it.
- Avoid contractions, exclamation marks, jokes, and praise.
  Any playfulness belongs in an exercise's story, which sets the scene in a few sentences and then gets to the tasks.
- Prefer short sentences, and split a dense one.
- Use ` -- ` rather than an em dash.

To hear the tone, read the [Tcl `loops`][tcl-loops] and [MoonScript `coroutines`][moonscript-coroutines] introductions, and the [MoonScript `pipeline-filter`][moonscript-pipeline-filter] instructions.
AWK's three original concepts (`fundamentals`, `nums-strs`, and `patterns`) are more conversational, so do not take their tone as the model.

## Solution shapes

Read the exercise's test file to learn how a solution is run.

- Most practice exercises are a program run with `gawk -f <slug>.awk`, reading standard input or files named on the command line.
- Some tests also set variables with `-v`, as in `grep` and `robot-simulator`.
- `armstrong-numbers` and `grains` have tests that use `gawk -M` for arbitrary-precision arithmetic, which needs a `gawk` built with GNU MPFR.
- `list-ops` and `matrix` are libraries: the solution declares a `@namespace`, and the tests load it with `@include` and call its functions.
  Function names and parameters must match what the tests call.

The validation script copies only the reference solution, the tests, `bats-extra.bash`, and the configured editor files.
A solution can use the libraries and extensions that ship with `gawk`, such as `@include "join"` and `@load "ordchr"`, but no other file in the repository.

Declare a function's local variables as extra parameters, separated from the real ones by additional spaces:

```awk
function row(mtx, rownum,    len, r, i) {
```

## Errors

When a test expects a failure, write the message to stderr and exit with a non-zero status:

```awk
print "strands must be of equal length" > "/dev/stderr"
exit 1
```

Bats `run` collects both stdout and stderr in `$output`, so the tests can check the message with `assert_output`.

## Stubs

Most practice stubs are this program, as in `hamming`:

```awk
BEGIN {
    print "Implement this solution" > "/dev/stderr"
    exit 1
}
```

- When the tests set variables with `-v`, start the stub with comments that list the variable names, as `grep` does.
- Library stubs give each function a body that prints a message to stderr and exits.
- `hello-world` is a deliberate exception: it prints the wrong greeting.

## Diagnostic output

In AWK code, write diagnostics to file descriptor 3, which Bats shows without adding them to `$output`:

```awk
print "debug: value=" value > "/dev/fd/3"
```

Do not use stdout or stderr to debug code under test, because both end up in `$output` and can break assertions.

In a `.bats` file, use the same file descriptor:

```bash
echo "# value: $value" >&3
```

In track scripts under `bin/`, write diagnostics to stderr.

For student-facing debugging advice, see the [shared test documentation](../../exercises/shared/.docs/tests.md#debugging-output).
Remove temporary diagnostic output before finishing unless the user explicitly asks to retain it.

[tcl-loops]: https://github.com/exercism/tcl/blob/main/concepts/loops/introduction.md
[moonscript-coroutines]: https://github.com/exercism/moonscript/blob/main/concepts/coroutines/introduction.md
[moonscript-pipeline-filter]: https://github.com/exercism/moonscript/blob/main/exercises/concept/pipeline-filter/.docs/instructions.md

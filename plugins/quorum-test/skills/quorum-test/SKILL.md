---
name: quorum-test
description: How Quorum tests are always written, in quorum-test or in any other Quorum project (script tests with .expected files, run in sequence by a runner); how the quorum-test repository is laid out, how to add tests and testers to it, which back ends (bytecode, JavaScript on Node.js, Python) a test runs on, and how to run it. Use when asked to write, add, move or run Quorum tests anywhere, including failing tests for known bugs, or to plan tests for Quorum's language or standard library.
---

# quorum-test

**Every Quorum test is written the same way,** whether it lives in
quorum-test or in another project: a script test (a program that prints one
line per case, and an `.expected` file with the correct lines), run by a
runner that compiles each script, runs it, and compares line by line. Don't
write tests that count their own passes and failures, shell scripts that
grep output, or one-off check programs. A test written this way can move
into quorum-test later unchanged. "Tests outside quorum-test" below says how
to run them in another project.

quorum-test (github.com/qorf/quorum-test) holds the tests for the Quorum
language and its standard library. The project is the `QuorumTest` folder
of the checkout; paths below are relative to it. New tests go here, not in
quorum-language.

## Layout

| Path | What |
|---|---|
| `SourceCode/Main.quorum` | the runner. With no flags it opens a window; `-console` runs everything in one process; `-prepare`, `-shard N` with `-run`, `-testers a,b`, `-backends`, `-java`, `-node` and `-snapshot` are for parallel runs |
| `SourceCode/QuorumTest.quorum` | the suite: each tester runs inside `if StartTester("Key") ... FinishTester(...) end` |
| `SourceCode/Support/TesterCatalog.quorum` | every tester's key, label, group and weight, for the window |
| `SourceCode/Support/ScriptCheck.quorum` | runs a script and compares its output with its `.expected` file |
| `SourceCode/Tests/<Name>Tester.quorum` | one tester per area, in package `Libraries.Language.Compile.Test` |
| `Scripts/<Area>/Pass/<Name>.quorum` and `<Name>.expected` | script tests |
| `SourceCode/Tests/<Area>/...Test.quorum` | in-process tests (such as physics): classes with `Run` and checks like `CheckNumber`, compiled into the runner |
| `Data/` | shared data files |
| `Results/`, `Output/`, `Tools/` | made by runs, and git-ignored: results (`Result.txt`, `Fail.txt`, one folder per process), work folders, and the pinned JDK and Node.js |

## Two kinds of test

1. **Script tests** (most of them): a small program that prints one
   self-describing line per case, and an `.expected` file with the correct
   lines. The runner compiles it for each chosen back end, runs it and
   compares line by line. A difference is written to `Fail.txt` as
   `Line N: got '...', expected '...'`. Some older testers expect a single
   `pass` line instead.
2. **In-process tests:** classes compiled into the runner itself, run on
   bytecode only. Used when a test needs many library internals.

## Writing a script test

- **Expected output is the correct, documented behavior,** not what the
  library does today. A test may fail where the library is wrong; that
  failure is the point. Don't change the library to make a test pass unless
  the user asks.
- **Every line names the call, its input and its result,** such as
  `Replace(hello, l, z) = [hezzo]`. Brackets show leading and trailing
  spaces.
- **One `check`/`detect` per case,** so one error doesn't stop the rest. An
  unexpected error prints `<call> unexpected error: <message>`; where an
  error is the right answer, `<call> fails, as it should`, or
  `<call> should fail but returned <value>`.
- **Nothing that changes between runs** in compared output: no timings,
  dates, paths or machine names. Speed tests print a verdict instead, and
  show times only when a limit is broken.
- Enough is printed to diagnose a failure without guessing.

## Adding a tester

1. Write `SourceCode/Tests/<Name>Tester.quorum`, shaped like an existing
   tester such as `FileTester`: `Test`, `GetName`, and
   `Get/SetCompilerTestSuite`. For each script, call
   `scripts:Check(path + "<Script>", onJavaScript, onPython)`, or
   `scripts:CheckEverywhere(path + "<Script>")`. Comment which back ends it
   runs and why.
2. Register it in `QuorumTest.quorum` (`StartTester("<Key>")`) and in
   `TesterCatalog.quorum` (`Add("<Key>", "<Label>", <group>, <weight>)`,
   with one of the groups the catalog defines, such as `LANGUAGE`,
   `LIBRARY` or `SPEED`).
3. Add the scripts and their `.expected` files.

## Back ends

- **Bytecode:** always.
- **JavaScript:** compiled to JavaScript and run on Node.js (the pinned
  version in `Tools/`), not in a browser. Its `File` support treats paths
  as web addresses, so there are no local folders, listing, creating,
  deleting or moving. A test meant for JavaScript should carry its data in
  the program instead of reading files.
- **Python:** no `File`, readers or writers, and never graphics. Pure
  computation runs there.

## Running

- The runner is a Quorum program: build the `QuorumTest` project in Quorum
  Studio first, which makes `Run/Default.jar`. **Ask the user to build it**
  and wait for them to say it's done.
- Then `run.sh` (Mac and Linux) or `run.bat` (Windows) opens the runner
  window. `run.sh -console` runs the whole suite and prints to the console.
  Results are in `Results/`.
- **Checking one script while writing it:** before adding a script, run it
  on bytecode by itself. Make a folder `Output/<name>`, copy the script
  there, compile and run it with the quorum-compile skill (or, to test
  against a quorum-language checkout, the quorum-language-development
  skill), and compare its output with the `.expected` file. JavaScript and
  Python results come from a full run in the runner.
- Scripts that use the Interface or Game libraries, or
  `Libraries.Compute.Matrix`, can be checked this way too with Quorum 14.51
  or later. Older versions can fail on them; check those through the runner
  instead.

## Tests outside quorum-test

A project that isn't ready to move its tests into quorum-test (a library
being written, for example) keeps them in the same shape and runs them with
its own Quorum runner:

| Path (in the project) | What |
|---|---|
| `Tests/Scripts/<Area>/Pass/<Name>.quorum` and `<Name>.expected` | script tests, written exactly as for quorum-test |
| `Tests/Scripts/<Area>/<Other>/...` | scripts the runner doesn't run, such as ones that need a browser |
| `Tests/Fixtures/...` | data files the scripts read, made for the tests |
| `SourceCode/Runners/RunTests.quorum` | the runner, under `SourceCode` because Quorum Studio builds only files there: [RunTests.quorum](RunTests.quorum), beside this skill, is a template |
| `Tests/Output/` | made by runs, and git-ignored: the build, `Run/`, `Result.txt`, `Fail.txt`, and files the scripts write |

- **The runner is a Quorum program**, not a shell script. For each
  `Pass` script in turn, it:
  - compiles the script with the project's library sources into
    `Tests/Output` as `Run/<Name>.jar`, using `-name <Name> -compile`, so
    the library is copied into `Run/` once;
  - runs it in `Tests/Output/Run` with a time limit;
  - compares the output with `.expected` the way quorum-test's
    `ScriptCheck` does (carriage returns and a final line ending are
    ignored).

  It prints `PASS` or `FAIL` for each script and a summary, and writes
  `Result.txt` and `Fail.txt` with `Line N: got '...', expected '...'`.
  Run it in Quorum Studio by making it the project's main file, or with
  `quorum -run SourceCode/Runners/RunTests.quorum` from anywhere in the
  project. A runner outside `SourceCode` can't run from Studio: Studio
  doesn't build it, and says the starting file "does not have an action
  named Main".
- **Name each runner's class after its file** (`class RunTests`), never
  `Main`. Studio builds the runner with all the project's sources, and a
  second `Main` (such as a class-less `SourceCode/Main.quorum`) hides it:
  Studio then says the starting file "does not have an action named Main",
  and the command-line compiler stops with "The object being referenced is
  undefined." Scripts can stay `class Main`, since each is built alone.
- **Paths in scripts are relative to the run folder,** as in quorum-test
  (`../../Data/...` there). Read fixtures from `../../Fixtures/...` and write
  to `../<Area>/`, never to absolute paths.
- **Game and Interface scripts** open a window, so they need the display
  awake. They print their lines and call `Exit()`. The runner passes
  `-XstartOnFirstThread`, which macOS needs.
- **Failing tests for known bugs** are written the same way. The
  `.expected` file holds the correct behavior, so the test fails until the
  bug is fixed. Never change the fixtures or the `.expected` file to make a
  test pass. Say this in a comment at the top of each script and in a
  README beside the fixtures. Make fixtures from made-up data with a script
  kept beside them, never from real documents.
- **Browser-only checks** (the JavaScript back end in a real browser, not
  Node) can't run in the runner. Keep the script and its `.expected` in a
  folder other than `Pass`, and give it a small Quorum program that builds
  it with `-javascript` and serves the folder. A page's output goes to the
  browser console.
- **Moving tests into quorum-test later:** copy each `Pass` script and its
  `.expected` into `Scripts/<Area>/Pass/`, the data into `Data/<Area>/`,
  change `../../Fixtures/` to `../../Data/<Area>/`, and add a tester.


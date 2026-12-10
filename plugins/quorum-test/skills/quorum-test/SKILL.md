---
name: quorum-test
description: How the quorum-test repository is laid out, how to add tests and testers to it, which back ends (bytecode, JavaScript on Node.js, Python) a test runs on, and how to run it. Use when asked to write, add, move or run Quorum tests, or to plan tests for Quorum's language or standard library.
---

# quorum-test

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
- The command-line compiler can't compile some programs that use the
  Interface or Game libraries, or `Libraries.Compute.Matrix`. Check those
  through the runner instead, and tell the user when a script can't be
  checked on its own.

---
name: quorum-language-development
description: Test changes to Quorum itself, in a checkout of the quorum-language repository - the standard library, its Java plugins or the compiler - by compiling test programs against the repository's library instead of the installed one. Use when working in quorum-language and asked to check, test or try a change to the library or compiler.
---

# Testing changes to quorum-language

The installed `quorum` command (see the quorum-compile skill in the
`quorum` plugin for its basics) compiles against the **installed** release.
A change in a quorum-language checkout is only tested by pointing the
compiler at the checkout's library.

## Names used below

- `QUORUM`: where Quorum is installed: `/Library/Quorum` on a Mac,
  `C:\Program Files\Quorum` on Windows.
- `JAVA`: the Java that comes with it, in `$QUORUM/Java/jdk`. On a Mac,
  that's `$QUORUM/Java/jdk/Contents/Home/bin/java`.
- `REPO`: the checkout's `Quorum` folder, the one holding `Library/`. Inside
  the checkout, `git rev-parse --show-toplevel` gives the checkout, and
  `REPO` is its `Quorum` folder.

## Compiling against the repository's library

The `quorum` launcher always passes the installed library, and the
compiler accepts `-library` only once, so run the compiler directly:

```
mkdir -p "$TEST" && cd "$TEST"        # a new, empty folder
"$JAVA" -jar "$QUORUM/Quorum.jar" -library "$REPO/Library" Test.quorum
"$JAVA" -jar Run/Default.jar          # on a Mac add -XstartOnFirstThread before -jar
```

Use a **new, empty folder** for every test, and delete it afterward. The
first compile copies the library's compiled files (about 290 MB) into
`Run/`, and later compiles never replace files already there, so an old
folder keeps testing the old library. Give the test file's name relative to
that folder; the compiler doesn't accept an absolute path.

## What such a test sees

| Change | Seen by the test? |
|---|---|
| The test program | Yes |
| Standard library source (`Library/Standard/...`) | Type checking reads the source, so new and changed actions are checked. But the program runs the **compiled** library, so new behavior only runs after the library is rebuilt |
| Java plugins (`Plugins/...`) | Only after the library is rebuilt |
| The compiler itself | No: `$QUORUM/Quorum.jar` is the installed compiler. Build the compiler from the checkout first (in Quorum Studio, with its `Main.quorum` as the start), then run the checkout's `Run/Default.jar` in place of `$QUORUM/Quorum.jar` |

## Rebuilding the library

The library is rebuilt into `Library/Compiled` by running the quorum-language
project in Quorum Studio with `RunLibrary.quorum` as its start. **Ask the
user to do this**, and wait for them to say it's done.

The compiler's `-setup` flag does similar work from the command line, but
it doesn't rebuild the JavaScript library, and it rewrites
`Library/Compiled` and runs a gradle build. Don't run it unless the user
asks for it.

## Games and windows

A game keeps running until its window is closed. Run it in the background
with a time limit and read the output for errors; ask the user to look at
the window.

## Keeping the library compilable from the command line

The command-line compiler finds library files from their class names, so:

- Each file must declare the package of its folder, and its class must have
  the file's name.
- A class from the same package needs a `use` line when it appears only in
  an `on create` block, as a return type or as a generic argument. The
  command line doesn't look there for the files it needs, so it reports
  "I could not locate a type named X" even though Studio builds it. Add
  `use <package>.X`.

Library errors like these show up in every program the command line
compiles, so test a change with a small program before asking the user to
rebuild.

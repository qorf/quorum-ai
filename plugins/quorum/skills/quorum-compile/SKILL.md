---
name: quorum-compile
description: Compile and run Quorum programs from a terminal or an agent's shell with the quorum command that Quorum's installer adds. Use when asked to compile, build, run or check a Quorum program (.quorum files), to read its compile errors, or to make a JavaScript or Python version of it.
---

# Compiling and running Quorum programs

Quorum's installer adds a `quorum` command. It compiles `.quorum` files
into a Java program in `Run/` and can run it. Every flag is listed by
`quorum -help`.

## Finding the command

The installer puts Quorum in:

| | Mac | Windows |
|---|---|---|
| Folder | `/Library/Quorum` | `C:\Program Files\Quorum` |
| Command | `/Library/Quorum/bin/quorum` | `C:\Program Files\Quorum\bin\quorum.cmd` |

- On a Mac, the folder is added to the PATH only for **login** shells (new
  Terminal windows). An agent's shell usually isn't one, so `quorum` may be
  "not found". Use the full path, or `zsh -lc 'quorum ...'`.
- On Windows, the installer adds it to the system PATH; consoles opened
  before the install don't see it.
- If neither works, ask the user where Quorum is installed. Don't install
  or reinstall Quorum yourself.

## Commands

```
quorum Hello.quorum                                     # compile only: Run/Default.jar
quorum -run Hello.quorum                                # compile, then run if it built
quorum -run -name Greeter -compile Main.quorum Other.quorum   # Run/Greeter.jar
quorum -javascript Hello.quorum                         # Run/Default.js
quorum -python Hello.quorum                             # Run/Default.py
quorum -help                                            # every flag
```

- The first file is the one where the program starts. Compiling is the
  default, so `-compile` is only needed after another flag.
- **A flag's values run until the next flag.** `quorum -name Greeter
  Hello.quorum` gives `-name` two values and fails. Write
  `quorum -name Greeter -compile Hello.quorum`.
- Give file names relative to the current folder. An absolute path, such as
  `quorum /full/path/Hello.quorum`, fails: the compiler puts the current
  folder in front of it. Change into the folder first.
- `-run` can't be combined with `-javascript`, `-python` or `-errors`.
- `-errors` prints the errors as JSON, which is easier to read in a script.

## Reading the result

- **Built:** it prints "Build Successful" and exits with 0.
- **Compile errors:** it prints one error per line, as
  `<file>, Line N, Column M: <message>`, and exits with 1. With `-run`,
  nothing runs.
- **The compiler crashed:** it prints a stack trace but can still exit
  with 0. Always read the output, not only the exit code.
- With `-run`, the exit code is the program's own. A program that asks for
  input can have it piped in from an agent's shell.

## Where files are written

Compiling writes `Build/` and `Run/` into the **current folder**.

- The first compile in a folder copies the compiled standard library, about
  290 MB, into `Run/`. Later compiles only copy files that are missing, so
  they are quick, but they **never update** files already there.
- After Quorum is updated, compile in a new, empty folder (or delete
  `Run/`), or the program keeps running with the old library.
- For quick checks, use a new temporary folder, put the `.quorum` files in
  it, compile there, and delete the folder afterward.

## Games and programs with windows

- `-run` starts games correctly on a Mac (it adds the Java option games
  need there).
- A game or window keeps running until it is closed. From an agent's shell,
  run it in the background with a time limit, read the output for errors,
  and tell the user to look at the window: the agent can't see it.

## Older versions of Quorum

Before Quorum 14.51, the command-line compiler could fail on correct
programs that use the Interface or Game libraries, or
`Libraries.Compute.Matrix`: a crash in `Compiler:ResolveFields`, or "could
not locate the package/type". From 14.51 on, these compile and run from
the command line. The first line `quorum` prints is its version. If an
older version shows these errors, suggest updating Quorum, or build the
program in Quorum Studio.

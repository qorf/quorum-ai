---
name: quorum-language-development
description: Write and test changes to Quorum itself, in a checkout of the quorum-language repository - the standard library, its Java plugins or the compiler. Covers how library code must be written (named constants instead of magic numbers; parsers and tree walks built on double dispatch, as the compiler, JSON and XML libraries do) and how to test a change by compiling against the repository's library instead of the installed one. Use when writing, reviewing or testing library or compiler code, and whenever writing a parser, file reader or writer, or code that walks a tree of objects in Quorum.
---

# Writing and testing changes to quorum-language

## Writing library code

### No magic numbers

Give every number a name, except 0, 1, -1 and loop bounds: character codes,
format field numbers, offsets, flags, units, sizes and limits. A comment can
explain a name, but never replaces one. Put the names in a constants class,
as the library does (`Libraries/Interface/Forms/FormConstants.quorum`,
`Libraries/Web/Styles/StyleSheetConstants.quorum`):

```quorum
shared class FormConstants
    public constant integer SMALL_FONT_SIZE = 14
end
```

Constants are reached through an instance (`FormConstants constants`, then
`constants:SMALL_FONT_SIZE`). Make shared values `public` and declare them
once; a private constant copied into a second class is a magic number in
disguise. Style choices that a program might want to change (sizes,
spacing) belong in a settings object with defaults, not in constants.

### Parsing and tree walks use double dispatch

Any parsing, and any code that walks a tree of objects (a parse tree, a
document, markup), uses double dispatch: each node calls back a listener
with itself, and the listener has one action per kind of node. Never write
a chain like `if node is Heading ... elseif node is Paragraph ...` with
casts, or `if kind = HEADING ... elseif ...`. Follow the library's own
examples:

- **The compiler:** each context class calls the listener with itself, for
  example `listener:EnterAccessModifier(me)` in
  `Libraries/Language/Compile/Context/AccessModifierContext.quorum`.
  `Libraries/Language/Compile/QuorumSourceListener.quorum` has an Enter and
  an Exit action for every kind of node, doing nothing by default, and
  `QuorumBytecodeListener` overrides the ones it needs.
- **JSON:** `Libraries/Data/Formats/JavaScriptObjectNotationListener.quorum`
  and `JavaScriptObjectNotationDefaultListener.quorum` (`EnterObject`,
  `EnterArray`, ...).
- **XML:** `MarkupListener`, used by
  `Libraries/Data/Formats/ExtensibleMarkupReader.quorum`.

The shape:

```quorum
class DocumentListener
    action EnterHeading(Heading heading) returns boolean
        return true      // true: walk into the node's children
    end
    action ExitHeading(Heading heading)
    end
end

class Heading is DocumentNode
    action Walk(DocumentListener listener)
        if listener:EnterHeading(me)
            WalkChildren(listener)
        end
        listener:ExitHeading(me)
    end
end
```

Use named actions (`EnterHeading`, `EnterParagraph`) rather than one
overloaded `Visit`, as the compiler does. Each writer, checker or converter
is then a listener that overrides only what it needs, and rules about the
nodes (limits, defaults, numbering) live once in the node classes instead
of in every walker.

## Testing a change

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

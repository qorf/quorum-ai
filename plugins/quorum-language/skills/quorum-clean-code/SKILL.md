---
name: quorum-clean-code
description: The clean-code rules Quorum's standard library is held to - names that say what the code does, no magic numbers, magic text or magic data, and plain-English comments with examples for the people using each class and action. Use when writing, changing or reviewing any code for the Quorum standard library, its plugins or the compiler, before calling library code finished, and when asked to clean up, refactor or review Quorum code. Read it together with quorum-language-development, which covers constants classes, double dispatch and testing.
---

# Clean code in Quorum's standard library

Library code is judged by how easily the next person can read and change
it, not by whether its tests pass. Code that works but hides its meaning
behind vague names or bare numbers is not finished. Check every action you
add against the rules below before you call it done, and review the whole
change once more at the end: these problems are easy to write and easy to
miss.

## Say what you do

Every class, action, constant and variable name says, in plain words, what
it does or what it holds. A reader should be able to guess the body from
the name, and the name should still be true after reading the body.

### Actions

- **Name the action for everything it does.** An action named for half its
  work misleads. `PatternName` that also writes the pattern into the file
  is `FindOrWritePattern`. `PatternFill` that also records a definition is
  `AddPatternFill`. `ShapeRuns` that also splits the text is
  `SplitAndShapeRuns`.
- **Use a verb, and the right one.** `AddGlyphWidths` that stores widths
  (`widths:Set(...)`) adds nothing: it is `StoreGlyphWidths`. `DrawWordByRuns`
  that only places drawables and returns a position draws nothing:
  `PlaceWordGlyphs`. `ReverseWords` that also mirrors positions is
  `MirrorRightToLeftWords`.
- **No vague verbs or nouns.** `Read`, `Process`, `Handle`, `Do`, `Run`,
  `Data`, `Info`, `Helper`, `Manager`, `Stuff` say nothing on their own.
  `Read(text ranges, ...)` that fills three range arrays is
  `LoadRangeTable`.
- **No boolean switches that change what an action does.**
  `PaintText(item, true)` hides that `true` means "draw only the outline".
  Make two actions: `PaintText(item)` and `PaintTextOutline(item)`.
- **Don't name an action after a side effect of an earlier call.**
  `GetChosenBackgroundColor` that returns whatever the last `SetVertexData`
  left behind is a hidden state contract. Compute the value from its inputs.

### Classes

- Name a class for what it does or is, not for how its data is stored.
  `ScriptRanges` describes the storage; `WritingSystemFinder` says what it
  is for.
- Don't name classes after people or methods (Gauss-Legendre, Tukey). Keep
  the academic names and citations in comments.
- When several arrays must stay in step (`runStarts`, `runEnds`,
  `runShapes`; `firsts`, `lasts`, `scripts`), they are one missing class.
  Make the class (`TextRun`, `CharacterRange`) and keep one array of it.

### Constants

- A constant's name says what the value means, never what the value is.
  `PATTERN_QUARTER = 0.25` and `PATTERN_HALF = 0.5` only restate the
  numbers; `MARK_RADIUS_SHARE` and `TILE_MIDDLE_SHARE` say why they exist.
- Say what is measured, and in what unit where it matters:
  `LABEL_CLEAR_AREA` is vaguer than `LABEL_CLEAR_AREA_WIDTH`.
- A name must not mean something else than the word says. `PLAIN` for
  "needs no shaping" and `SHARED` for "joins the run of whatever script
  it is in" make readers guess.

### Abbreviations

Write words out: `Identifier`, not `ID`; `Hexadecimal`, not `Hex`;
`Position`, not `Pos`. The library writes even format names out:
`PortableDocumentWriter`, `ScalableVectorGraphics`.

## No magic nonsense

Magic nonsense is any value whose meaning the reader has to work out:
bare numbers, text in a private format, data the code decodes, and rules
that hold only because of an order nobody wrote down.

### Magic numbers

Every number other than 0, 1, -1 and a plain loop bound gets a named,
commented constant. This one is a complete example of what not to write:

```quorum
private action ReadHexadecimal(text digits) returns integer
    integer value = 0
    integer index = 0
    repeat while index < digits:GetSize()
        integer digit = digits:GetUnicodeInteger(index)
        if digit >= 65
            // A to F
            digit = digit - 55
        else
            // 0 to 9
            digit = digit - 48
        end
        value = value * 16 + digit
        index = index + 1
    end
    return value
end
```

- `65`, `55`, `48` and `16` are a character code, an offset worked out in
  someone's head, another character code and a number base. Comments that
  translate them don't fix this: a comment explains a name, it never
  replaces one.
- It has no doc comment, so nothing says what it accepts (upper case only)
  or returns.
- It is the third copy of a hexadecimal parser in the library. Before
  writing a helper, search the library for one; make it shared and public
  if it isn't.
- It shouldn't exist at all, because of the magic data it decodes (below).

Numbers to name include: character codes, number bases, offsets, sizes,
counts, limits, thresholds, ratios and shares (`0.5` of a tile, `2` sides
of a stroke), flags, modes and operator codes from file formats, colors,
and values that must match another component (a shader's `spread = 32.0`
that has to equal the FreeType setting in the natives). A value shared by
two classes is declared once, public, in a constants class; a private copy
in a second class is a magic number in disguise.

### Magic data

Don't pack data into a string in a private format and decode it at run
time:

```quorum
constant text SHAPED_RANGES = "591-5C9=5,5D0-5EA=5,5EF-5F4=5,600-604=1,..."
```

Nothing tells the reader that `5` is Hebrew, the format needs its own
parser, a typo fails only at run time, and every start-up pays for the
parsing. Quorum has no array literals, but it has actions: write (or
generate) ordinary code with named values.

```quorum
public constant integer HEBREW = 5

private action AddHebrewRanges
    AddShapedRange(1425, 1481, HEBREW)    // U+0591 to U+05C9
    AddShapedRange(1488, 1514, HEBREW)    // U+05D0 to U+05EA
end
```

If a table is generated from a standard (such as the Unicode Character
Database), the generator writes code like this, not an encoded string.
Leave out fields that mean nothing: a `=0` on every entry that is parsed
and thrown away is noise.

### Magic text

Text that is really structure gets a name or a helper:

- format syntax built from pieces: `"url(#" + id + ")"`,
  `"[" + a + " " + b + "]"`, `"<< >>"`;
- style strings: `"paint-order: stroke; stroke-linejoin: round"`;
- operator strings passed around as text (`strokeSettings`), with `""`
  meaning "none". Pass the values, and let the one action that writes the
  format write the operators;
- the same literal path or markup written several times.

### Ordering contracts

A rule that holds only because things were listed in a certain order is
hidden. "Scripts 1 to 5 run right to left" is true only while the right to
left scripts stay first. Say the property outright, for example by adding
each script with its direction, and test it by name rather than by range.

## Say it once

- The same block in two actions, two branches, two writers or two back ends
  (Vulkan and OpenGL) becomes one shared action. Copies drift: one copy gets
  a fix and the other doesn't, and the back ends quietly behave
  differently.
- Work out a value once and pass it on, rather than calling the same
  action twice to get it again.
- Prefer letting an object answer for itself over asking its type:
  `if item is VectorText` followed by a cast is double dispatch waiting to
  happen (see quorum-language-development).

## Document for the person using it

Comments are written for someone using the class, not for whoever wrote
it. Write in plain English, at an 8th grade reading level where the
subject allows. Short sentences and everyday words; explain a technical
term the first time it appears, or leave it out.

Never put the history of the work in a comment: no plan or step names
(such as "C7" or "step 2"), no "added for", "renamed from", "moved from"
or "fixed in", no session or reviewer notes. They mean nothing to a reader
of the library. The same goes for how a file was produced: if a class is
generated, say so in one line at the end of its comment, never first.

### Every class

Every class has a multi-line `/* */` comment above it that says:

- what the class is for and how to use it as a whole, in plain words;
- at least one `Attribute: Example` showing a complete, typical use, with
  its `use` lines, that compiles as written.

```quorum
/*
    WebLocations checks and joins the locations of files on a website,
    such as "tutorials/start.html". A location always stays inside the
    site: it never starts with a slash and never climbs out of its folder
    with "..". Use it whenever a page links to another file, so every link
    is written the same way.

    Attribute: Example
    use Libraries.Web.WebLocations
    WebLocations locations
    locations:Check("tutorials/start.html")
    output locations:Join("html", "tutorials/start.html")
*/
```

### Every action

Every action, private ones included, has a multi-line `/* */` comment
with:

- a description of what it does (not how it does it, or why it was
  written);
- an `Attribute: Parameter` line for each parameter;
- an `Attribute: Returns` line if it returns a value;
- an `Attribute: Example` showing it in use. Simple getters and setters
  may leave the example out, and so may private actions: a program can't
  call them, so an example of one couldn't compile. They still need their
  description and Attribute lines.

```quorum
/*
    Splits the text at every place the delimiter appears and returns the
    pieces, without the delimiter.

    Attribute: Parameter delimiter The text to split at, such as ",".
    Attribute: Returns The pieces, in order.

    Attribute: Example
    use Libraries.Containers.Array
    text fruits = "apple,pear,plum"
    Array<text> pieces = fruits:Split(",")
    output pieces:Get(1)
*/
```

When you move or reuse a comment, check the action it came from still has
one.

## Checking a change

Before calling library work finished, read your whole diff once for each
heading above:

1. Does every new or renamed name say everything its code does?
2. Is there any number other than 0, 1, -1 or a loop bound without a name?
   Any encoded string, format text or private copy of a constant?
3. Is any block written twice, or any value worked out twice?
4. Does every class have a plain-English comment on how to use it, with
   an `Attribute: Example`? Does every action have its description,
   Parameter and Returns lines, and an example unless it is a simple
   getter or setter or private? Is every comment free of plan names, history and
   generation details up front?

Fix what you find before handing the work over, not after the review.

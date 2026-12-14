# The Mosaic compiler

The compiler turns a skin written in Mosaic into the flat XML enigma2 loads: one `skin.xml` with nothing left in it that enigma2 doesn't know. On the way it checks what enigma2 would only notice on the box, or never: unknown colors and variables, missing parameters, text that does not fit its widget.

The language itself (elements, variables, formulas, includes, parameters, frames, default widgets, loops, tables, lists) is described on [Authoring in Mosaic](Authoring-in-Mosaic). This page is about how the compiler works through a skin and what it reports.

## How a skin is compiled

`ymlcompile` (see [Getting started](Getting-Started)) compiles every skin variant of a plugin in these steps:

1. **`skin.yml` is converted** to the `skin.xml` next to it, on every build. This expands the [loops](Authoring-in-Mosaic#loops-for), [lists](Authoring-in-Mosaic#lists-list), [tables](Authoring-in-Mosaic#tables-table), [stacks](Authoring-in-Mosaic#stacks-vbox-and-hbox) and [pagers](Authoring-in-Mosaic#page-indicator-pager), again and again until none is left.
2. **The compiler works through `skin.xml` from the top.** When it reaches an `include`, it finds the part (see [Where an include is found](#where-an-include-is-found)), converts its `.yml` the same way and works through it, then goes on after the include. The converted parts are kept in a temporary directory; nothing is written next to the sources.
3. **Each element is resolved:**
   - its variables are replaced and its formulas evaluated;
   - its position is moved by the includes and the frame it is in;
   - the default widgets fill in what it doesn't set itself;
   - it is checked.
4. **The result is written** to the `skin.xml` of the destination tree. `%PLUGIN%` is replaced by the name of the plugin, and `xmlpretty` formats the file.

The order matters in one place:
- **Variables and defaults** are known from the point where they are declared. A global, a color or a default can only be used after the file that declares it has been included, which is why `skin.yml` includes the globals, colors, fonts and defaults first.

## Where an include is found

`file: "screenpart_Pager"` is looked for in this order:

1. the directory of the skin (`<plugin>/src/skin/default`);
2. the directory above it;
3. the `Common` directory of the skin variant (`Common/src/skin/default`);
4. the directory above that one.

In the one-directory mode (the destination dir and the common dir are not given, see [A skin in one directory](Getting-Started#a-skin-in-one-directory)) the directory of the skin is also the common directory: only the first two places are searched, and every part has to be there.

The first one found wins, so a plugin replaces a shared part of `Common` with a file of the same name in its own directory. In each directory a `.xml` (verbatim XML, e.g. made by a tool) wins over a `.yml`. A file named `applet_*` is the XML of an applet: it is inserted as it is, with its `$variables` and the parameters of the include replaced (see [Applets in a file of their own](Authoring-in-Mosaic#applets-in-a-file-of-their-own)).

A part that is not found is reported: `ERROR: inc file: ... not found.`

## Positions

All positions in the output are relative to the screen, as enigma2 expects them:

- The `position` of an include is added to every position in the included content, at every depth. A position enigma2 resolves itself with an anchor, `e-58` or `c+10`, keeps its anchor and takes the offset (`e-58` moved by 30 is `e-28`).
- `center` in an element's position cannot be moved. In a part that is included with an offset, it is reported (`cannot add non-numeric position values`). Write `$screen_center-<half the size>` there: it is a number, and is moved like any other.
- The position of a screen is resolved against the size of the output, not against the screen's own size.
- In a screen that places a [frame](Authoring-in-Mosaic#frames), everything else is moved by the frame's position, except the elements with `origin: "screen"`.
- `fill`, `top`, `bottom`, `left` and `right` are left as they are.

`$width`/`$height` of a screen are taken from the screen being compiled: its `size`, its `resolution`, or the size of the output. A `resolution` that the default widgets give a screen counts as if the screen said it, so a screen can leave `resolution` out.

## Default widgets

For every element outside a `defaults` block, the compiler fills in the attributes that the element doesn't set itself, from the [default widgets](Authoring-in-Mosaic#default-widgets) declared so far:

- **The conditions are tested against what the element sets in its source**, not against what other defaults fill in. So the result doesn't depend on the order in which the defaults are applied.
- **Several defaults can fill in the same attribute.** The one with more conditions wins; between equally specific ones, the one declared last wins.
- **The screens of the display** (files with `Summary` in their name) get no defaults of the main skin. A display skin has its own: from `display_defaults.yml` on, its defaults apply to them.
- **The compile log ends with a report** of what the defaults filled in, rule by rule, e.g. `==> defaults: widget[itemCornerRadius] valign: 329`. A value in the output that isn't in the source can be traced to the rule that put it there.

## What is checked

| Check | Message |
|---|---|
| a variable that is not declared | `ERROR: global $x not found.` |
| a formula that can't be evaluated | `ERROR: cannot evaluate ... in <file>: <reason>` |
| a required parameter that an include doesn't give | `ERROR: include screenpart_Pager: parameter connection is required` |
| a key of an include that is no parameter of the part (a typo) | `WARNING: include ...: x is not a parameter of it (parameters: ...)` |
| attributes of the `screen` of a part that have no effect where it is included | `WARNING: include ...: the <screen> root attribute(s) ... have no effect ...` |
| a `...Color` attribute with a color the skin doesn't declare | `ERROR: color x not defined` |
| a widget lower than one line of its font | `WARNING: screen=... widget=... size: 30 < font: 34` |
| a loop, table or list that can't be expanded, a default condition that can't be read | reported when the source is converted; the construct is left in the output, so it fails further down instead of disappearing |

**How the font check measures a line:** `size × scale/100 × (ascender − descender + line gap) / unitsPerEm`.
- `scale` is the one the skin declares for the family in its `fonts`.
- The metrics are read from the font file. It is looked for in the skin directories and their `fonts` folders, in `$SKINMOSAIC_FONTS`, in enigma2's `data/fonts` and in `/usr/share/fonts`.
- If the file isn't found, a built-in table of the common fonts is used. A family the skin doesn't declare uses fixed values per family.
- A widget with a height of 0 (sized by its code) is not checked.

## Usage

The compiler is run per skin by `ymlcompile`. `xmlcompilescreen` compiles a single screen into the skin of the last full compile (see [Getting started](Getting-Started)).

When run directly (`xmlinc <source file> <destination file> [<destination dir> [<common dir>]]`), the compiler takes the destination and the common directory from the arguments; without them both are the directory of the source file, which is all a self-contained skin needs (see [A skin in one directory](Getting-Started#a-skin-in-one-directory)). It has two options for maintaining the sources:

- `--marks` makes every element of a converted `.yml` carry an `_src="path:line"` that points back to its line in the source.
- `--redundant <file>` (with `--marks`) writes a report of the attributes the sources set that are exactly what the default widgets would fill in anyway.
  - The report has one line per source element and attribute: `path:line`, the attribute, how often it was compiled, and how often it was redundant.
  - An attribute that is redundant in every compile can be deleted from the source without changing the compiled skin.
  - Run it for every skin that includes the part, because a part of `Common` is compiled into all of them.
  - Attributes that a default depends on (the ones in an `if`) are never reported.
  - The text has to be the same as the text of the default, because a `$variable` can mean something else in another skin.

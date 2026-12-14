# Authoring in Mosaic

Mosaic is the language a SkinMosaic skin is written in. It describes the elements of an enigma2 skin (screens, widgets, labels, pixmaps, ...) as nested keys and values. It adds what a plain enigma2 skin does not have:
- variables and formulas;
- includes with parameters, and relative positions;
- frames and default widgets;
- list templates written as fields;
- loops, tables, stacks, and lists whose rows are tables.

The compiler turns a skin written in Mosaic into the flat XML enigma2 loads (see [The Mosaic compiler](Mosaic-Compiler)).

This page goes from the simplest constructs to the most complex ones. Where it helps, it shows the XML a construct becomes.

- [Files](#files)
- [Syntax](#syntax)
- [Elements](#elements)
- [Variables](#variables)
- [Formulas](#formulas)
- [Declarations](#declarations)
- [Includes](#includes)
- [Parameters](#parameters)
- [Frames](#frames)
- [Default widgets](#default-widgets)
- [Loops: `for`](#loops-for)
- [Tables: `table`](#tables-table)
- [Stacks: `vbox` and `hbox`](#stacks-vbox-and-hbox)
- [List templates: the `convert` cell](#list-templates-the-convert-cell)
- [Lists: `list`](#lists-list)
- [Page indicator: `pager`](#page-indicator-pager)
- [Tools](#tools)

## Files

| File | Content |
|---|---|
| `skin.yml` | a whole skin: the list of what it includes (its globals, its screens) |
| `screenpart_*.yml` | a part of a skin: a screen, the body of a screen, a shared building block, a set of globals |

The usual names are:
- `screen_<Name>` for a screen;
- `screenpart_<Name>` for a part of a screen;
- `applet_<Name>` for an `applet` that is written as XML and inserted as it is (see [Includes](#includes)); by convention it is named after the file whose applet it is (`applet_screenpart_Menu.xml` for `screenpart_Menu.yml`).

## Syntax

The syntax of Mosaic is small:

| Syntax | Example |
|---|---|
| a mapping: `key: value`, one per line, the values of a key indented below it | `name: "title"` |
| a list: `- item`, one per line | `- widget: ...` |
| a short list | `columns: [85, "*", 60]` |
| a short mapping | `{name: "title", position: "0,0"}` |
| a quoted text, with `\"`, `\\`, `\n`, `\t` | `"#00121212"` |
| a bare text | `RT_HALIGN_LEFT\|RT_VALIGN_CENTER` |
| `true`/`false`, numbers, `0x...` | `selectionEnabled: true` |
| a block of text: `\|`, the lines below it indented | the Python of an `applet` |
| a comment: a line of its own that starts with `#` | `# the title` |

- Indentation is spaces. A tab is an error, except inside a `|` block.
- A comment is a line of its own: a `#` after a value is part of the value.
- Nothing else is understood: no anchors, no `>` folded text, no several documents in one file.
- Quote positions, sizes, and texts that contain a `:`, a `#` or a `,`: `position: "0,0"`.

### Short and long form

A short mapping `{...}` or a short list `[...]` is the same thing as the long form, written on one line. These are the same color:

```yaml
- color: {name: "md_surface", value: "#00121212"}
```

```yaml
- color:
    name: "md_surface"
    value: "#00121212"
```

and these the same columns:

```yaml
columns: [85, "*", 60]
```

```yaml
columns:
  - 85
  - "*"
  - 60
```

The forms can be mixed, e.g. a widget in the long form whose children are elements in the short form. Only the `range` and `values` of a [`for`](#loops-for) have to be short lists. The short form suits an element with a few attributes. The long form suits one with many attributes or nested children, and it is needed for comments, which are lines of their own.

## Elements

An element is a mapping: its name, its attributes as keys, and the elements inside it as a `children` list. (The positions in these first examples show the syntax of an element. In a skin the elements are placed by a [table](#tables-table), which has no need of them.)

```yaml
screen:
  name: "About"
  position: "fill"
  children:
    # the title
    - widget:
        name: "title"
        font: "$md_title_large"
        position: "0,0"
        size: "$width,45"
    - eLabel: {backgroundColor: "md_outline", position: "0,45", size: "$width,1"}
```

becomes

```xml
<screen name="About" position="fill">
	<!-- the title -->
	<widget name="title" font="..." position="0,0" size="...,45"/>
	<eLabel backgroundColor="md_outline" position="0,45" size="...,1"/>
</screen>
```

- **One element at the top of a file** (a screen) is written as above: `screen:` and what is in it.
- **Several elements at the top of a file** (the elements of a part, the usual case) are a list, the same shape a `children` list has:

  ```yaml
  - eLabel: {backgroundColor: "separator", position: "0,e-56", size: "e,2"}
  - eLabel: {backgroundColor: "barBG", position: "0,e-55", size: "e,55"}
  ```

- **A comment before an item of a list** is kept as an XML comment before that element. Comments between the keys of a mapping are not kept.
- **`text`** is the text inside the element only for `applet` and `convert`. For every other element it is the attribute `text` (`eLabel: {text: "NOW"}` is `<eLabel text="NOW"/>`):

  ```yaml
  - widget:
      source: "global.CurrentTime"
      render: "Label"
      children:
        - convert: {type: "ClockToText", text: "Format:%H:%M"}
  - applet:
      type: "onLayoutFinish"
      text: |
        self["list"].hide()
  ```

- **An empty file** (or one with only comments) is a part with nothing in it. It adds nothing where it is included.

## Variables

`$name` in any value is replaced by the value of the variable `name`:

```yaml
- widget: {name: "title", font: "$md_title_large", size: "$width,$title_height"}
```

- A variable can be part of a longer text: `picon$index`, `$imagepath/icon.png`.
- A name is looked up in this order:
  1. the [`local`](#declarations) variables of the file;
  2. the [colors](#declarations): `$md_surface` is the value of the color `md_surface`;
  3. the [globals](#declarations), which include the parameters of an include.
- An unknown variable is reported (`ERROR: global $x not found.`) and left as it is.

The compiler sets these variables itself:

| Variable | Value |
|---|---|
| `$width`, `$height` | the size of what is being compiled. In a screen: its `size`, its `resolution`, or the size of the output for a screen with `position: "fill"`. In a part: the size its include gives it (`size`, or `width` and `height`). A screen passes `width: "$width"` and `height: "$height"` on to the parts it includes, and a part to the parts it includes. |
| `$screen_center` | the centre of the screen along the axis it is written on: half the width in the first value of an `x,y` pair, half the height in the second. Used in the `position` of a screen. |
| `$output_width`, `$output_height` | the size of the output: 1920 and 1080 until a [`resolution`](#declarations) is read |

## Formulas

A value that holds variables and arithmetic is a formula. The compiler works it out:

```yaml
- widget: {name: "list", size: "$width-2*$list_indent,7*$list_item_height"}
```

The sizes of the columns and rows of a [table](#tables-table) are formulas, too: `columns: [25, "$width-590", "*"]`, `rows: ["7*$list_item_height", 25]`.

- Each value of an `x,y` pair is a formula of its own.
- Variables are replaced first, then the formula is evaluated. It is Python arithmetic: `+ - * / % ( )` and `min`, `max`, `abs`, `int`, `round`.
- `/` is whole-number division, because pixels are whole numbers. A result that is still a fraction (from a scaling factor) is rounded to the nearest pixel.
- In `position`, `size` and `offset`, arithmetic on plain numbers is a formula too (`"55+7*10,0"`).
- **Not formulas** (no arithmetic):
  - a path to a picture: `"$imagepath/icon.png"`;
  - a variable inside a text: `"picon$index"`;
  - a percentage: `"50%"`.
- Python that enigma2 evaluates itself (a template written as text, the `template` of a `ServiceList`) is no formula: its arithmetic is left to Python, where `/` gives a fraction, so divide with `//` there.
- A formula that can't be evaluated (usually because of an unknown variable) is reported and left as it is.

## Declarations

These elements are for the compiler only, and do not appear in the output:

```yaml
- global: {name: "list_item_height", value: "45"}
- local: {name: "row", value: "$window_medium_list_height/10"}
- param: {name: "connection"}
```

| Element | Meaning |
|---|---|
| `global` | `$name` from here on, for the rest of the compile |
| `local` | `$name` for the rest of this file only: not for the files it includes, and not for the file that included it. It hides a global of the same name. |
| `param` | a parameter of this file, see [Parameters](#parameters) |

The colors, fonts and resolution of a skin are elements of enigma2 that also tell the compiler something:

```yaml
- colors:
    children:
      - color: {name: "md_surface", value: "#00121212"}
- fonts:
    children:
      - font: {name: "Regular", filename: "OpenSans-Regular.ttf", scale: "89"}
      - alias: {name: "md_title_large", font: "Regular", size: "30"}
- resolution: {xres: "1920", yres: "1080"}
```

- Every `...Color` attribute is checked against the colors, and `$md_surface` is the value of the color `md_surface`.
- The fonts are used to check that a text fits the height of its widget.
- `resolution` is the size of the output (`$output_width`, `$output_height`).

## Includes

```yaml
- include: {file: "screenpart_Pager", position: "0,0", size: "e,25", connection: "list"}
```

An `include` is replaced by the content of the file it names:

- **`file`** is the name of the part, without an extension.
  - The compiler looks for it next to the source, then in the directory above, then in the `Common` directory of the skin and the directory above that one.
  - The first one found wins, so a plugin can replace a shared part with a file of the same name.
- **`position`** is added to every position in the included content, at every depth, so a part is designed at `0,0` and placed by its include.
  - `center`, `center,N` or `N,center` centres the included content (the right and bottom edge of its elements, in its own coordinates) on the screen. Where the size of the part is known, pass it in (`size`) and place the part by a table cell instead.
- **`size`** is the size the part gets: `$width` and `$height` inside it. They are put back when the include is done. See [`size`, `width` and `height`](#size-width-and-height).
  - A part (`screenpart_*`) is always given its size. An include without `size`, or `width` and `height`, is an error, so a part never takes the size of whatever includes it by accident. A part that is to fill what it is in says so: `size: "$width,$height"`, or `e` in a table cell.
  - A part is self-contained: it uses its own parameters, the loop variables of its `for`s and the global constants of the skin (colors, fonts, radii, list and window metrics), and nothing that its includer happens to have set. So a part declares its parameters (`width` and `height` at least), and an include that gives it an attribute it doesn't declare is an error.
  - A part that declares `width` and `height` as parameters declares them without a default (`- param: {name: "width"}`), which makes the compiler report a missing one a second time, by name.
- **Any other key** is a variable inside the included file: `connection: "list"` is `$connection` there.
- **The size is passed in, not measured.** An include is given its `position` and `size` (a table cell can give the size with `e`), so nothing needs the size of what the file contained. The variables `$child_width` and `$child_height`, which used to hold it after an include, no longer exist.

### `size`, `width` and `height`

`size: "w,h"` is short for `width: "w"` and `height: "h"`. It works wherever the two are keys of the compiler: an
`include`, a `table`, a `vbox` or `hbox`, an item or `- cell:` of a box, and the `item` of a [list](#lists-list).
The part that is included still sees `$width` and `$height`, and declares them as its parameters.

```yaml
- include: {file: "screenpart_Window", size: "1182,600"}
- table:
    size: "$width,$height"
```

- Write `width` or `height` alone where only one of them is given, as for the item of a stack.
- Giving `size` together with `width` or `height` is an error. In a box, an element that says its size in the direction of the stack and has a `size` besides keeps that `size` as its own.
- The service list template items (`- item: {type: ..., width: ..., height: ...}`) are read by enigma2 and have no `size`.

What the included file can be:

- **A list of elements**, the usual case for a part.
- **A single `screen`.** Included inside another element, the screen element itself is dropped and its content is inserted.
  - Its `size` or `resolution` still gives `$width`/`$height` while the file is compiled, and its `frame` makes it a [frame](#frames).
  - Its other attributes (`position`, `title`, ...) have no effect there, and a part that has any is warned about.
- **A file named `applet_*`**: the XML of an [`applet`](#syntax), inserted as it is, with its [`$variables`](#variables) replaced. See [Applets in a file of their own](#applets-in-a-file-of-their-own).

### Applets in a file of their own

An applet is Python code, and a long one is easier to read and to edit as code than as a block of text in a `.yml`. It can be written as XML in a file named `applet_<Name>.xml` and included:

`applet_screenpart_CxMenuApplet.xml`:

```xml
<param name="iconSize"/>
<param name="insideLength" default="80"/>
<applet type="onContentChanged">from Components.config import config
iconSize = $iconSize
insideLength = $insideLength
if len(name) &gt; insideLength:
    name = name[:insideLength] + "…"</applet>
```

```yaml
- include: {file: "applet_screenpart_CxMenuApplet", iconSize: "96", insideLength: "120"}
```

- **The file is the whole `<applet>` element**, and the compiler inserts it where the include is: next to the other elements of a screen, or inside the `children` of another element. It is not read as Mosaic: there are no tables or loops in it, and none of the checks.
- **The Python is escaped as XML:** `&lt;` for `<`, `&gt;` for `>` and `&amp;` for `&`. Write the code from the first column, not indented under the tag: enigma2 strips the text of an applet as a whole, so only the indentation of its first line goes, and the other lines keep theirs. Comments of the Python (`#`) are part of the code. An XML comment in the file is inserted too, and ends up in the skin.
- **`$variables` are replaced** as they are in an `applet` of a `.yml`: the ones the skin defines (the colors, the globals such as `$radius_window`, the `local`s of the including file) and the parameters of the include. A name that nothing defines is left as it is and is not an error, because Python code may contain a `$`.
- **Parameters** are declared at the top of the file, before the `<applet>`, with `<param name="x"/>` (required) or `<param name="x" default="y"/>`, and the include gives them as keys, like those of a part:
  - A required parameter that the include does not give is an error: `ERROR: include applet_screenpart_CxMenuApplet: parameter iconSize is required`. Without a declaration a missing one is not noticed, and the applet stays with a literal `$iconSize` in its code.
  - A key that is not a parameter (usually a typo) is a warning.
  - The `<param>` lines are not part of the text that is inserted.
  - The keys of an applet include are put back after it, declared or not, so they do not stay behind for the includes that follow.
- **A value that differs between the screens that include the applet** is a parameter of it; a value that is the same for all of them is a global of the skin.
- Written in the `.yml` itself, an `applet` is processed the same way, except that it cannot declare parameters: it sees the variables of the file it is in.

## Parameters

A file declares the parameters it takes at its top, with a default for the optional ones:

```yaml
# screenpart_Pager.yml
- param: {name: "connection"}
- param: {name: "pager_max_pages", default: "10"}
- widget: {addon: "Pager", connection: "$connection", maxPages: "$pager_max_pages"}
```

```yaml
- include: {file: "screenpart_Pager", connection: "list"}
- include: {file: "screenpart_Pager", connection: "list", pager_max_pages: "15"}
```

- A parameter without a default is required. If an include does not give it, that is an error: `ERROR: include screenpart_Pager: parameter connection is required`.
- A key of the include that is not a parameter (usually a typo) is a warning.
- **The parameters are put back** when the include is done, so a value given to one include does not stay behind for the next one.
- The keys of an include of a file that declares **no** parameters are globals from then on. A screen can hand a value to its frame and use it for the rest of the screen, but a `local` is the cleaner way to do that.

## Frames

A file whose `screen` says `frame: "true"` is a frame: a window that a screen draws and places its content in.

```yaml
screen:
  name: "CronTimers"
  children:
    # the frame, centred
    - include: {file: "screenpart_Window", position: "center", size: "1182,600"}
    # the body, relative to the frame: its rectangle is the one the frame says
    - include: {file: "screenpart_CronTimersBody", position: "26,137", size: "1130,405"}
```

- In a screen that places a frame, everything else is positioned relative to the frame's top left corner. The screen's own coordinates don't repeat the frame's offset.
- An element that belongs to the screen rather than to the frame says `origin: "screen"`. Its position is then taken as written, and `origin` is not written to the output.
- A frame can also be placed at a fixed position (`position: "252,111"`); the content follows it. The content is the include of the body, which is laid out by a table at `0,0`.
- A screen that includes another screen that places a frame gets the same origin.

## Default widgets

A `defaults` block holds a default for each kind of element, written like the element it is for. The compiler fills in every attribute that an element does not set itself. Conditional defaults are `if` blocks inside it:

```yaml
- defaults:
    children:
      - widget:
          zPosition: "1"
          transparent: "1"
          if render=Listbox:
            selectionFrame: "none"
            if scrollbarMode=showOnDemand:
              scrollbarWidth: "5"
            else:
              scrollbarWidth: "0"
          if not satPosLeft and valign!=top:
            iconMargin: "30"
      - screen:
          if name:
            flags: "wfNoBorder"
```

This gives every widget `zPosition` and `transparent`. A widget with `render: "Listbox"` also gets `selectionFrame`, and a `scrollbarWidth` of 5 or 0 depending on its `scrollbarMode`.

The conditions are about the attributes the element sets in its own source:

| Condition | True when the element |
|---|---|
| `if attr` | has the attribute, whatever its value |
| `if not attr` | does not have it |
| `if attr=value` | has it, with this value |
| `if attr!=value` (or `if not attr=value`) | has another value, or none |
| `if a and b` | meets both conditions |
| an `if` inside an `if` | meets both |
| `else` | does not meet the `if` just before it |

- `else` only works after an `if` with a single condition. The opposite of `a and b` would need an "or", so write `if not ...` blocks instead. A block can hold one `else`, because the keys of a mapping are unique.
- When several defaults apply to an element, the one with more conditions wins. Between equally specific ones, the one declared last wins.
- A condition that can't be read, or an `else` without a usable `if`, is reported and the block is left out, so it can never turn into a default for every element.
- A default applies to the elements after the file that declares it has been included, in every screen; it is matched by the element's name (`widget`, `screen`, ...) and its conditions only.
- Files with `Summary` in their name (the screens of the display) get no defaults of the main skin. A display skin declares its own in `display_defaults.yml`. So a `Summary` screen of a plugin says `position: "fill"` itself.
- In the skins of the Cockpit plugins a screen that has a name gets `position: "fill"` from `defaults.yml` (`if name`): a screen that fills the output does not write it. A screen that places itself writes its `position` and its `size`.

[The Mosaic compiler](Mosaic-Compiler#default-widgets) describes how the defaults are applied and reported.

## Loops: `for`

A loop repeats a block, once per number or per value:

```yaml
- table:
    size: "$width,$height"
    columns: ["$width/6", "$width/6", "$width/6", "$width/6", "$width/6", "$width/6"]
    rows: ["*"]
    body:
      - row:
          - for:
              var: "$i"
              range: [0, 5]
              body:
                - cell:
                    children:
                      - include:
                          file: "screenpart_PrimeCell"
                          position: "0,0"
                          width: "$width/6"
                          height: "e"
                          index: "$i"
```

The loop makes the six cells of a row; the table puts them side by side. A loop can also make the elements of a cell, or the rows of a table.

- **`var`** names the variable as it is used in `body`, `$` included (`var: i` works too).
- **`range: [start, end]`** runs over the whole numbers from `start` to `end`, both included: `[0, 5]` runs six times. The bounds are plain numbers.
- **`values: [a, b, c]`** runs over the values in their order; duplicates are allowed. A value can be quoted or bare, and the quotes are removed.
- A loop has exactly one of `range` and `values`.
- **`body`** is a list. For each value, a copy of it is put in place of the `for`, in order, with every `$i` in it replaced by the value, also inside a longer text (`list$i`, `$i*$width/6`).
- A `for` can be in the `body` of another `for`.
- Each key of a `for` is on a line of its own, with `range` or `values` as a short list.

```yaml
- for:
    var: "$key"
    values: [red, green, yellow, blue]
    body:
      - widget: {name: "key_$key", source: "key_$key", size: "..."}
```

A `for` without `var`, `range`/`values` or `body` is reported and left as it is, so it fails further down instead of disappearing.

## Tables: `table`

A table lays out elements in rows and columns, like the tables of other markup languages:
- the `<table>`/`<tr>`/`<td>` of HTML (`colspan`, `rowspan`, cell spacing);
- the column specification of LaTeX's `tabular`;
- the `*` widths of XAML's `Grid`.

It works out where every cell is, and its cells hold elements that are placed relative to the cell.

```yaml
- table:
    position: "$x,$y"
    size: "$width,$height"
    columns: [85, "*", 60]
    rows: [45, 45, "*"]
    spacing: "8,4"
    body:
      - row:
          - cell:
              children:
                - widget: {name: "title", font: "$md_title_large"}
          - cell:
              colspan: 2
              children:
                - widget: {name: "info", position: "center,4", size: "200,e-8"}
      - row:
          - cell: {}
```

| Key | Meaning |
|---|---|
| `position` | the top left corner of the table (default `0,0`) |
| `size` | the size of the table: needed only for a `*` column or row. `width` or `height` alone where only one is needed |
| `columns` | the column widths: a number, a formula, or `*` for the rest. `"2*"` takes twice as much of the rest as `"*"`. |
| `rows` | the row heights, the same way. Rows beyond the list have the height of its last entry. |
| `spacing` | the space between the columns and between the rows: `"8,4"`, or `"8"` for both |
| `padding` | the space around the cells, inside `width` x `height`: `"all"`, `"left,right"` or `"left,right,top,bottom"` |
| `body` | the rows: `- row:`, each a list of `- cell:` |

**Rows and cells**
- Cells are filled in the order of HTML: from left to right, and a cell skips the columns that a `rowspan` of a row above holds.
- `colspan: n` and `rowspan: n` make a cell span several columns or rows, including the spacing between them.
- `halign: "left" | "center" | "right"` and `valign: "top" | "center" | "bottom"` say where the elements of the cell are that have no `position`, like `align` / `valign` of an HTML cell. See [Aligning in a cell](#aligning-in-a-cell).
- A row with fewer cells than columns leaves the rest empty. More cells than columns is an error.
- `- cell: {}` is an empty cell.

| Key of a cell | Meaning |
|---|---|
| `colspan`, `rowspan` | the number of columns / rows the cell spans (default 1) |
| `halign` | `left` (default), `center` or `right`: where the elements without a `position` are, horizontally |
| `valign` | `top` (default), `center` or `bottom`: where they are, vertically |
| `children` | the elements of the cell |

### Aligning in a cell

Without a `position`, an element is in the top left corner of its cell. `halign` and `valign` of the cell move it by its own size, so it is at the left, centre or right and at the top, middle or bottom of the cell. A value other than the ones above is an error.

```yaml
- table:
    width: "$width"
    columns: [220, "*", 54]
    rows: [60]
    body:
      - row:
          - cell:                      # an icon smaller than the cell, centred in it
              halign: "center"
              valign: "center"
              children:
                - widget: {name: "icon", size: "32,32"}
          - cell: {}
          - cell:                      # at the right end, at the bottom
              halign: "right"
              valign: "bottom"
              children:
                - widget: {name: "clock", size: "50,22"}
```

becomes, for a `$width` of 1000 (the cells are at x = 0, 220 and 946):

```xml
<widget name="icon" position="94,14" size="32,32"/>
<widget name="clock" position="950,38" size="50,22"/>
```

What to know:
- **Only the size of the element matters.** An element without a `size` fills the cell (`e,e`), so there is nothing to align. The alignment is for an element that is smaller than the cell: an icon, a spinner, a label of a fixed height in a taller row, a nested `table` or an `include` with its own `width` / `height`.
- **An element with a `position` of its own is not moved.** Its position is relative to the cell as it is written, even with `halign` / `valign` set (`center`, `e-8` and `c+4` in a position still work, see below). Mixing both in one cell is fine: the elements with a position stay, the ones without are aligned.
- **The cell and the widget are two different things.** `halign` / `valign` of a *cell* place the element in the cell. The `halign` / `valign` of a *widget* (a `Label`) align the text inside the widget. A text in a row is usually a widget with `size: "e,e"` (or no size) and `valign: "center"` of its own, and the cell needs no alignment:
  ```yaml
  - cell:
      children:
        - widget: {render: "Label", font: "$md_body_large", halign: "left", valign: "center"}
  ```
  Use the cell's alignment when the widget has a fixed size (an icon, a progress bar, a label of a fixed width) and has to sit in the middle, at the end or at the bottom of a larger cell.
- **It replaces a nudge.** A `position: "0,7"` that centres a 32 px icon in a 46 px row is a `valign: "center"` of the cell instead, and stays right when the row is resized.
- The alignment of a cell holds for all of its `children`. For elements that are aligned differently, use a nested table with one cell for each.

**What a cell holds**

Each element in a cell's `children` is placed in the cell (what that element itself holds is not):

| In a cell | Meaning |
|---|---|
| `position: "a,b"` | relative to the top left corner of the cell. Without a position an element is in that corner, or where the `halign` / `valign` of the cell put it. A value can also be `center` (centred in the cell, by the size of the element), `e` or `e-8` (from the end of the cell: its width or height, minus 8), or `c` or `c+4` (from its middle). `center` alone centres in both directions. |
| `size: "w,h"` | a value can be `e` or `e-8` (the width or height of the cell, minus 8) or `50%` of it. Without a size an element fills the cell. |
| an `include` | gets no size it doesn't have itself. Its `width` and `height` are written like a size: `e` (the size of the cell), `e-8`, `50%`. |
| a `table`, `vbox`, `hbox` | is placed the same way, and without `width`/`height` it gets the size of the cell |
| a list (a [`list`](#lists-list), or a widget with an `itemHeight`) | without a size it fills the width of the cell, and its height is rounded down to a whole number of rows, so there is no half row at the bottom. `size: "e,e"` gives it the whole height; `size: "e-175,fit"` a narrower list with fitted rows. |

Elements that are not drawn (`global`, `local`, `param`, `convert`, ...) are left as they are. Comments inside a table are not kept.

**Loops and tables**
- A `for` can make the rows or the cells of a table, and a cell can hold loops and other tables.
- The loops are expanded first.

**What it becomes**

The table is replaced by its elements, with their positions and sizes worked out. This table:

```yaml
- table:
    width: "$width"
    columns: [85, "*", 60]
    rows: [45]
    spacing: "8"
    body:
      - row:
          - cell: {children: [{widget: {name: "number", font: "$md_title_large"}}]}
          - cell: {children: [{widget: {name: "title", font: "$md_title_large"}}]}
          - cell: {halign: "center", valign: "center", children: [{widget: {name: "icon", size: "32,32"}}]}
```

becomes, for a `$width` of 1000:

```xml
<widget font="..." name="number" position="0,0" size="85,45"/>
<widget font="..." name="title" position="93,0" size="839,45"/>
<widget name="icon" position="954,6" size="32,32"/>
```

A table that can't be laid out (no columns, a `*` without a `width`, too many cells in a row) is reported and left as it is.

### Drawing the tables: `yml2tablesvg`

```
yml2tablesvg <.yml file> [dst .svg file] [--size WxH] [-c commondir] [--srcdir dir]
```

This draws the tables of a source as an SVG: every table with its rows, columns and cells. Each cell is labelled with its place (`r2c3`: row 2, column 3) and the line it is written on in the source. A table in a cell of another one is drawn in another colour.

- Only the tables are drawn, not what is in their cells: `yml2svg` draws that, see [Checking a layout](Skin-Design-Guide#checking-a-layout). The tables in the rows of a `list` aren't drawn.
- `--size` is the canvas, and the `$width`/`$height` of a part (default: the size of its screen, else 1920x1080).
- Without a destination the SVG is written next to the source, as `<name>.tables.svg`.

## Stacks: `vbox` and `hbox`

Many tables have only one column or one row. A `vbox` stacks its items one below the other, an `hbox` side by side, without rows and cells:

```yaml
- vbox:
    size: "$width,$height"
    padding: "8"
    spacing: 2
    body:
      - widget: {name: "title", font: "$md_title_large", height: 45}
      - space: 12
      - widget: {name: "text", font: "$md_body_medium", height: "*"}
      - include: {file: "screenpart_Pager", height: 25, connection: "list"}
```

| Key | Meaning |
|---|---|
| `position`, `size`, `padding` | as for a [table](#tables-table) |
| `spacing` | the space between neighbouring items (default 0) |
| `body` | the items |

**The items**
- Every item says its size in the direction of the stack: `height` in a `vbox`, `width` in an `hbox`. It is a number, a formula, `*` or `2*`, like a row of a table.
- In the other direction an item fills the box. An element can be narrower: `width: "e-20"` in a `vbox`.
- `position` and `size` are relative to the item's place, as in a table cell, and lists fit their rows the same way.
- `- space: 12` is a gap of its own. It replaces the `spacing` at that place; it does not add to it.
- Several elements in one place are a `- cell:` with `children`, e.g. `- cell: {height: "*", children: [...]}`.
- An `include` is given the size of its place, so the part needs no sizes written. A part that declares parameters has to declare `width` and `height`.
- Boxes, tables and lists can be items.

## List templates: the `convert` cell

A `Listbox` widget draws its rows with a `TemplatedMultiContent(Ex)` template. In enigma2 that template is a block of Python: `MultiContentEntry*` calls, `RT_*`/`BT_*` flags, fonts by their number. In Mosaic it is the `cell` of the `convert`, a list of the fields of a row. This is the low-level form, with the position of every field written out; the row of a list is better written as a table, with a [`list`](#lists-list) (see below):

```yaml
- convert:
    type: "TemplatedMultiContent"
    cell:
      itemHeight: 150
      fonts: ["Regular;32", "Regular;20"]
      fields:
        - text:
            position: "5,5"
            size: "55,25"
            font: "Regular;20"
            flags: RT_HALIGN_LEFT|RT_VALIGN_CENTER
            value: 0
        - icon:
            position: "0,5"
            size: "35,35"
            flags: BT_SCALE
            value: 23
        - progress:
            position: "90,5"
            size: "90,14"
            value: -22
            foreColor: "#bababa"
```

**The keys of a cell** are those of the template:
- `itemHeight`, `fonts`, `selectionEnabled`, `scrollbarMode`, `itemWidth` and `orientation`.
- `border`, e.g. `{width: 1, color: 0x595959, font: "Regular;20", flags: RT_VALIGN_CENTER}`.
- `vars`, the local variables of `TemplatedMultiContentEx`.

**The fields:**

| Field | Template entry | Needed | Optional |
|---|---|---|---|
| `text` | `MultiContentEntryText` | `value` (its `text=`), `flags` | `font` (the font itself, not its number), `color`, `color_sel` |
| `icon` | `MultiContentEntryPixmapAlphaBlend`, or `MultiContentEntryPixmapAlphaTest` with `variant: "AlphaTest"` | `value` (its `png=`) | `flags`, `backcolor` |
| `rect` | `MultiContentEntryRectangle`: a filled, framed or rounded rectangle | | `backgroundColor`, `backgroundColorSelected`, `borderWidth`, `borderColor`, `borderColorSelected`, `cornerRadius`, `cornerEdges` |
| `progress` | `MultiContentEntryProgress` | `value` (its `percent=`) | `borderWidth`, `foreColor`, `foreColorSelected`, `backColor`, `backColorSelected`, `cornerRadius`, `cornerEdges` |
| `raw` | any call: `{call: Name, args: [...], kwargs: {...}}` | `call` | `args`, `kwargs`: what the call takes, e.g. for a `MultiContentEntryLinearGradient` |

Every field except `raw` has a `position` and a `size`.

- **`fonts`** is the template's list of fonts, in its order.
  - A field's `font` becomes its number in that list.
  - No entry is renumbered or dropped, even one no field uses.
  - A font is written `"Family;Size"`; anything else, e.g. `parseFont(...)`, is written as `{call, args}`.
- **`value`** is the index into the list's entries, as in the template (`text=0`, `png=23`).
- **`position` and `size`** are `"x,y"` texts, like every other position. In a `TemplatedMultiContentEx` they can use its `e` and `c` and the names of `vars`: `position: "e-350,15"`.
- **`vars`** is a list of bindings, in their order: `["ih = 70", "x1 = hspace//2+thumb_w+hspace"]`. A binding can be written with `=` or `:=`.
- **A color from the list's entries** nests inside a color key: `color: {call: MultiContentTemplateColor, args: [24]}`.
- **Values are Python strings**, except for `flags`, `call` and `direction`, which are code (constants, a function name).
- **Several styles** (the `templates` of `TemplatedMultiContent`) are `cells`: a mapping from style names to cells that share one `fonts` list. A [`list`](#lists-list) writes them with `items`.

A `convert` without `cell` or `cells` is an ordinary element, with its `text` inside it.

## Lists: `list`

A list is a `Listbox` widget whose rows are tables. Instead of a template with a position and a size worked out for every field, the row is a [table](#tables-table) whose cells hold the [fields](#list-templates-the-convert-cell):

```yaml
# in a cell of a table, which gives it its place
- list:
    source: "streams"
    size: "e,7*$list_item_height"
    item:
      height: "$list_item_height"
      padding: "$list_indent,0"
      columns: [65, "*", 32]
      spacing: "10"
      body:
        - row:
            - cell:
                children:
                  - text: {font: "md_body_medium", flags: RT_HALIGN_RIGHT|RT_VALIGN_CENTER, value: 2}
            - cell:
                children:
                  - text: {font: "md_body_medium", flags: RT_HALIGN_LEFT|RT_VALIGN_CENTER, value: 3}
            - cell:
                children:
                  - icon: {position: "0,center", size: "32,32", flags: BT_SCALE, value: 6}
```

**The list**

| Key | Meaning |
|---|---|
| `converter` | the type of the convert: `TemplatedMultiContent` (the default), `COCTemplatedMultiContentEx`, ... |
| `fonts` | the fonts of the template (default: the fonts the fields name, in their order). With a single `item` they can also be given to the item, but not to both. |
| `item` or `items` | the row: one style, or [several](#several-styles-items) |
| any other key | an attribute of the widget: `source`, `position`, `size`, `itemCornerRadius`, ... (`render` is `Listbox` unless given) |

**The item**

| Key | Meaning |
|---|---|
| `height` | the height of a row (the `itemHeight` of the template): needed |
| `width` | the width of a row (default: the width of the list's `size`). `size` gives it and the height together |
| `padding` | the space around the table: `"all"`, `"left,right"` or `"left,right,top,bottom"` |
| `selectionEnabled`, `scrollbarMode`, `orientation`, `itemWidth`, `border`, `vars` | the keys of the [template](#list-templates-the-convert-cell) |
| `columns`, `rows`, `spacing`, `body` | the table of the row, as in a [table](#tables-table). `rows` is by default one row of the whole height. |

The fields in the cells are placed like the elements in a table, with two differences:
- `e` and `c` in a field are the cell's (from its end or its middle), not the ones of `TemplatedMultiContentEx`.
- A formula that isn't plain numbers is evaluated by Python when the list is drawn, where `/` gives a fraction, which a template position must not be. The table divides with `//`, and a formula of your own in a list should too.

A `raw` field is left as it is.

The example becomes:

```xml
<widget render="Listbox" source="streams" position="..." size="...">
	<convert type="TemplatedMultiContent">
	{
		"template": [
			MultiContentEntryText(pos=(...,0), size=(65,...), font=0, flags=RT_HALIGN_RIGHT|RT_VALIGN_CENTER, text=2),
			MultiContentEntryText(pos=(...,0), size=(...,...), font=0, flags=RT_HALIGN_LEFT|RT_VALIGN_CENTER, text=3),
			MultiContentEntryPixmapAlphaBlend(pos=(...,...), size=(32,32), png=6, flags=BT_SCALE),
		],
		"fonts": [parseFont("md_body_medium")],
		"itemHeight": ...
	}
	</convert>
</widget>
```

A `for` can make the rows or cells of a list like those of any table, and a cell can hold another table (e.g. a row of two lines, each line a table of its own).

### Several styles: `items`

A list with several styles (the `templates` of `TemplatedMultiContent`: the source of the list says which style a row is drawn in, `default` otherwise) has `items` instead of `item`. `items` maps the style names to items like the one above, each with its own `height`, table, `selectionEnabled`, `scrollbarMode` and `itemWidth`:

```yaml
- list:
    source: "streams"
    size: "$width,7*$list_item_height"
    fonts: ["md_body_medium", "md_body_small"]
    items:
      default: {height: "$list_item_height", selectionEnabled: true, columns: [60, "*"], body: [...]}
      notselected: {base: "default", selectionEnabled: false}
```

- There must be a `default` style.
- `base: name` takes everything from another style that this one doesn't set itself.
- The styles share one list of fonts: the list's `fonts`, by default the ones their fields name. A style with fonts of its own is an error.

A list without `item` or `items`, with both, or with `items` but without a `default` style, is reported and left as it is.

## Page indicator: `pager`

A list with `pager: true` gets the page indicator of the skin below it: the part `screenpart_Pager`, connected to the list.

```yaml
- vbox:
    width: "$width"
    height: "$height"
    body:
      - list:
          source: "list"
          height: "*"
          pager: true
          item: {height: 45, columns: ["*"], body: [...]}
```

The space of the list (its cell or place, or, outside of a table or box, its own `size`) is shared: the list is a whole number of rows high, and the indicator is below it. For a space 790 high with rows of 45, the list is 16 rows (720) and the indicator is in the middle of the 70 pixels that are left.

`pager` can also be a mapping:

| Key | Meaning |
|---|---|
| `align` | `center` (default): in the middle of what is left below the rows; `bottom`: at the bottom edge of the space; `list`: right under the last row |
| `height` | the height of the indicator (default 25) |
| `gap` | the least space between the rows and the indicator (default 2) |
| `maxPages` | the number of pages up to which there is a dot for each page |

- It works on a [`list`](#lists-list) and on a widget enigma2 fills (`config`, `menu`, ...). The list needs a `name` or a `source`.
- The row height has to be in the source: the `height` of the list's item, or an `itemHeight` on the widget. A row height that only the default widgets give is not known when the list is laid out.
- The list is placed by numbers, not by `center`, `e`, `c` or `%`.
- Where something else is between the list and its indicator (a description, a status line), use a `vbox` and include `screenpart_Pager` as an item of its own.

## Tools

| Tool | Usage | Purpose |
|---|---|---|
| `ymlcompile` | `ymlcompile <domain> [srcbase] [dstbase] [cmnbase]` | compile the skins of a plugin (see [Getting started](Getting-Started)) |
| `xmlcompilescreen` | `xmlcompilescreen <domain> <screen_file or screen name> [srcbase] [dstbase] [cmnbase]` | compile one screen into the skin of the last full compile |
| `xmlinc` | `xmlinc <source file> <destination file> [<destination dir> [<common dir>]]` | compile one `skin.xml` with its includes; without the directories, the skin is all in the directory of the source (see [A skin in one directory](Getting-Started#a-skin-in-one-directory)) |
| `yml2xml` | `yml2xml <.yml file> [dst .xml]` | convert one file to XML, e.g. to see what a table or a list becomes. Its variables and includes are left for the compiler. |
| `yml2svg` | `yml2svg <file> [dst .svg] [--size WxH] ...` | draw the layout of a source (see [Checking a layout](Skin-Design-Guide#checking-a-layout)) |
| `yml2tablesvg` | `yml2tablesvg <.yml file> [dst .svg] [--size WxH] ...` | draw the tables of a source ([above](#drawing-the-tables-yml2tablesvg)) |

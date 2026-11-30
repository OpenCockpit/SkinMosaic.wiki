# Authoring in ZAML

ZAML (Zenith Advanced Markup Language) is the language a SkinForge skin is written in. It describes the elements of an enigma2 skin (screens, widgets, labels, pixmaps, ...) in YAML, and adds what a flat XML skin does not have: includes with parameters, variables, relative positioning, formulas, default widgets (see [The ZAML compiler](ZAML-Compiler)), and three constructs for repeated and arranged content:

| Construct | What it does |
|---|---|
| [`for`](#loops-for) | repeats a block, once per index or per value |
| [`table`](#tables-table) | lays out elements in rows and columns, and works out their positions and sizes |
| [`list`](#lists-list) | a `Listbox` widget whose rows are drawn by a `TemplatedMultiContent` template, the row being a table |

The compiler expands the loops, tables and lists first; what is left are the elements of the skin, compiled to the flat XML enigma2 loads.

## Files

| File | Content |
|---|---|
| `skin.zml` | a whole skin: the list of what it includes (its globals, its screens) |
| `*.zmlinc` | a part of a skin: a screen, the body of a screen, a shared building block, a set of globals |

An include names a part without extension (`file: "screenpart_Pager"`); the compiler takes the `.zmlinc` of that name, see [The ZAML compiler](ZAML-Compiler).

## Elements

An enigma2 skin element is written as a YAML mapping:

- An element `<tag attr="val">...children...</tag>` is `tag: {attr: "val", ..., children: [...]}`.
- A `# comment` before an item of a `children` list stays in the output, as an XML comment before that element.
- A part with more than one element at the top (a list of widgets, the usual case for a body) is a top-level dash list, the same shape a `children:` list has:
  ```yaml
  - eLabel: {backgroundColor: "separator", position: "0,e-56", size: "e,2"}
  - eLabel: {backgroundColor: "barBG", position: "0,e-55", size: "e,55"}
  ```
  A part with a single element at the top (a screen) is the plain `tag: {...}` form.

## Loops: `for`

```yaml
- for:
    var: "$i"
    range: [0, 5]
    body:
      - xmlinc:
          file: "screenpart_PrimeCell"
          index: "$i"
          position: "$i*$screen_width/6,0"
```

`var` names the token exactly as it appears in `body` — `"$i"`, dollar sign included — rather than a separate bare name you'd have to mentally re-prefix each time; what you declare is what you'll see used below it (a bare `var: i` without the `$`/quotes works too).

A loop runs over exactly one of:

- `range: [start, end]`: the numbers from `start` to `end`, inclusive, so `[0, 5]` runs six times.
- `values: [a, b, c]`: a list of literal values, in their order (duplicates allowed). A value may be quoted (`"text1"`) or bare (`text1`); the quotes are removed.

```yaml
- for:
    var: "$key"
    values: [red, green, yellow, blue]
    body:
      - widget:
          name: "key_$key"
          source: "key_$key"
```

`body` is a list, expanded once per iteration and spliced in place of the single `for` item, in order. Inside each copy, every occurrence of the variable in a string value is replaced by that iteration's value (the number of the range, or the text of the value) — the same "a `$var` can be embedded inside a literal" rule the compiler uses for its `$vars` (e.g. `list$i`, `$i*$screen_width/6,0`). A `for` can be nested inside another `for`'s `body`.

A `for` item missing `var`, `range`/`values`, or `body` is left as it is rather than silently dropped, so a malformed loop is reported by the compiler instead of quietly disappearing.

## Tables: `table`

A table lays out elements in rows and columns, the way the tables of other markup languages do: the `<table>`/`<tr>`/`<td>` of HTML (`colspan`, `rowspan`, cell spacing), the column specification of LaTeX's `tabular`, the `*` widths of XAML's `Grid`. The table works out where every cell is; what is in a cell is placed relative to it.

```yaml
- table:
    position: "$x,$y"          # the top left corner of the table (default "0,0")
    width: "$width"            # the width of the table: only needed with a "*" column
    height: "$height"          # the height of the table: only needed with a "*" row
    columns: [85, "*", 60]     # the column widths: a number or a formula, "*" the rest ("2*" twice as much of it)
    rows: [45, 45, "*"]        # the row heights, the same way; rows beyond the list have the height of its last entry
    spacing: "8,4"             # the space between the columns and between the rows ("8": both)
    body:
      - row:
          - cell:
              children:
                - widget:
                    name: "title"
                    font: "md_title_large"
          - cell:
              colspan: 2         # over two columns (and the space between them)
              children:
                - widget:
                    name: "info"
                    position: "center,4"
                    size: "200,e-8"
      - row:
          - cell: {}             # an empty cell
```

### Rows and cells

- Cells are filled in the order of HTML: from left to right, and a cell skips the columns that a `rowspan` of a row above holds.
- A row with fewer cells than columns leaves the rest empty; more cells than columns is an error.
- `colspan: n` and `rowspan: n` make a cell span columns or rows, including the spacing between them.

### What a cell holds

The elements in a cell's `children` (each of them, not what they hold) are placed in the cell:

| In a cell | Meaning |
|---|---|
| `position: "a,b"` | relative to the top left corner of the cell; without a position an element is in that corner. A coordinate can also be `center` (centered in the cell by the size of the element), `e` or `e-8` (from the end of the cell: its width or height, minus 8), `c` or `c+4` (from its middle): enigma2's own position keywords, resolved against the cell. `center` alone centers in both directions. |
| `size: "w,h"` | a coordinate can be `e`/`e-8` (the width or height of the cell, minus 8) or `50%` of it; without a size an element fills the cell. |
| an `xmlinc` | gets no size it doesn't have itself (a part has its own params for that); its `width` and `height` params are written like a size: `e` (the size of the cell), `e-8`, `50%`. |
| a `table` | is placed the same way, and without `width`/`height` it gets the size of the cell. |

Elements that are not drawn (`global`, `param`, `convert`, ...) are left as they are.

### What it becomes

The positions and sizes are written out as formulas (which the compiler evaluates) and folded where they are plain numbers. This table:

```yaml
- table:
    width: "$width"
    columns: [85, "*", 60]
    rows: [45]
    spacing: "8"
    body:
      - row:
          - cell: {children: [{widget: {name: "number", font: "md_title_large"}}]}
          - cell: {children: [{widget: {name: "title", font: "md_title_large"}}]}
          - cell: {children: [{widget: {name: "icon", position: "center", size: "32,32"}}]}
```

becomes these elements:

```yaml
- widget:
    name: "number"
    font: "md_title_large"
    position: "0,0"
    size: "85,45"
- widget:
    name: "title"
    font: "md_title_large"
    position: "93,0"
    size: "$width-85-60-2*8,45"
- widget:
    name: "icon"
    position: "85+$width-85-60-2*8+2*8+(60-32)//2,6"
    size: "32,32"
```

A table that can't be laid out (no columns, a `*` without a `width`, too many cells in a row) is reported and left in the output as it is, so it fails further down instead of vanishing, like a malformed `for`. Tables are expanded after the loops, so a `for` can make the rows or the cells of a table, and a table can hold loops. Comments inside a table are not kept.

### Tables in a template

A table can also lay out the fields of a `TemplatedMultiContent(Ex)` template (the `fields` of a convert's `cell`, see [the `<convert>` template notation](#the-convert-template-notation)): its cells then hold `text`/`icon`/`rect`/`progress` fields, which get their position and size like an element (a `raw` field is left as it is). Two things differ from a table of elements:

- `e` and `c` in such a field are the table's (from the end or the middle of the table cell), not the ones of `TemplatedMultiContentEx`.
- A formula that isn't plain numbers is evaluated by Python when the list is drawn, where `/` gives a float, which a position or size of a template must not be. The table divides with `//`, and a formula of your own in a template should too.

The easiest way to get such a template is a [`list`](#lists-list).

### Drawing the tables: `zml2tablesvg`

```
zml2tablesvg <.zml/.zmlinc file> [dst .svg file] [--size WxH] [-c commondir] [--srcdir dir]
```

Draws the tables of a ZAML source as an SVG: every table, its rows and columns, and its cells as boxes, each labelled with its place (`r2c3`: row 2, column 3) and the line it is written on in the source, to find a cell in the file and the cell of a line in the file. A table in a cell of another one is drawn in another colour.

- Only the tables are drawn, not what is in their cells (`zml2svg` draws that, see [Checking a layout](Skin-Design-Guide#checking-a-layout)); the tables in the template of a `list` aren't drawn.
- The layout is the compiler's own: `--size` is the canvas and the `$width`/`$height` of a part (default: the size of its screen, else 1920x1080).
- Without a destination the SVG is written next to the source, as `<name>.tables.svg`.

## Lists: `list`

A list is a `Listbox` widget whose rows are drawn by a `TemplatedMultiContent` template, the row being a table. Instead of a template with a position and a size worked out for every field, the row is written as a table and its cells hold the fields:

```yaml
- list:
    source: "streams"                      # every key but item(s), converter and fonts is an attribute of the widget
    position: "0,261"
    size: "$width,7*$list_item_height"
    itemCornerRadius: "$radius_item"
    converter: "TemplatedMultiContent"     # the default; or COCTemplatedMultiContentEx, ...
    item:
      height: "$list_item_height"          # the height of a row (the itemHeight of the template): needed
      width: "$width"                      # the width of a row: by default the width of the list's size
      padding: "$list_indent,0"            # around the table: "all", "left,right" or "left,right,top,bottom"
      fonts: ["md_body_medium"]            # by default the fonts that the fields name, in their order
      scrollbarMode: "showNever"           # the keys of the template: selectionEnabled, scrollbarMode, orientation,
                                           # itemWidth, border, vars
      columns: [65, "*", 32]               # the table of the row: columns, rows (by default one row of the whole
      spacing: "10"                        # height), spacing and body, as in a table; its cells hold the fields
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

It becomes a `<widget render="Listbox">` (`render` can be given) with a `<convert>` whose template holds the fields of the table. Without `width`, `fonts` and `scrollbarMode`, the example above becomes (the `$variables` are then resolved by the compiler):

```xml
<widget render="Listbox" source="streams" position="0,261" size="$width,eval(7*$list_item_height)">
	<convert type="TemplatedMultiContent">
	{
		"template": [
			MultiContentEntryText(pos=($list_indent,0), size=(65,$list_item_height), font=0, flags=RT_HALIGN_RIGHT|RT_VALIGN_CENTER, text=2),
			MultiContentEntryText(pos=($list_indent+75,0), size=(($width-$list_indent)-65-32-2*10,$list_item_height), font=0, flags=RT_HALIGN_LEFT|RT_VALIGN_CENTER, text=3),
			MultiContentEntryPixmapAlphaBlend(pos=($list_indent+65+($width-$list_indent)-65-32-2*10+2*10,($list_item_height-32)//2), size=(32,32), png=6, flags=BT_SCALE),
		],
		"fonts": [parseFont("md_body_medium")],
		"itemHeight": $list_item_height
	}
	</convert>
</widget>
```

A list item is expanded before the tables, so a `for` can make its rows or cells like in any other table, and a cell can hold another table (e.g. a row of two lines, each line a table of its own).

### Several styles: `items`

A list with several styles (the `templates` of `TemplatedMultiContent`: the source of the list says which one is drawn, `default` otherwise) has `items` instead of `item`: a mapping of the style names to items like the one above, each with its own `height`, table, `selectionEnabled`, `scrollbarMode` and `itemWidth`.

- There must be a `default` style.
- `base: name` takes everything from an item above that the item doesn't give itself, e.g. a style that differs only in `selectionEnabled`.
- The styles share one list of fonts: `fonts` of the list, by default the ones their fields name. A style with fonts of its own is an error.

It becomes a convert with `cells`, one template per style:

```yaml
- list:
    source: "streams"
    size: "$width,7*$list_item_height"
    fonts: ["md_body_medium", "md_body_small"]
    items:
      default: {height: "$list_item_height", selectionEnabled: true, columns: [60, "*"], body: [...]}
      notselected: {base: "default", selectionEnabled: false}
```

A list without `item` or `items`, with both, or with `items` without a `default` style is reported and left in the output as it is.

## The `<convert>` template notation

A `<convert type="...">` block holding a `TemplatedMultiContent`/`TemplatedMultiContentEx` template is a Python dict literal, not markup — `RT_*`/`BT_*` flag algebra, `MultiContentEntry*` call names, and numeric font indices. In ZAML it is written as a `cell:` that describes what is shown in each row:

```yaml
cell:
  itemHeight: 150
  fonts:
    - "Regular;32"
    - "Regular;20"
  border: {width: 1, color: 0x595959, font: "Regular;20", flags: RT_VALIGN_CENTER}
  fields:
    - text:
        position: "5,5"              # pos=/size= written as the same "x,y" strings every other widget's position=/size= use
        size: "55,25"
        font: "Regular;20"          # the font itself (not its index in fonts), same font="..." syntax every other widget uses
        flags: RT_HALIGN_LEFT | RT_VALIGN_CENTER
        value: 0                    # text= of the template: the raw tuple index, see note below
    - icon:
        position: "0,5"
        size: "35,35"
        flags: BT_SCALE
        value: 23                   # png= of the template
    - progress:
        position: "90,5"
        size: "90,14"
        value: -22                  # percent= of the template
        foreColor: "#bababa"
```

- **Four field kinds cover the common entries**: `text` (a `MultiContentEntryText`), `icon` (a `MultiContentEntryPixmapAlphaBlend`, or `MultiContentEntryPixmapAlphaTest` with a `variant: "AlphaTest"` key), `rect` (a `MultiContentEntryRectangle`: a filled, framed or rounded rectangle, e.g. the track behind a progress bar, with `backgroundColor`, `backgroundColorSelected`, `borderWidth`, `borderColor`, `borderColorSelected`, `cornerRadius`, `cornerEdges`) and `progress` (a `MultiContentEntryProgress`, with `borderWidth`, `foreColor`, `foreColorSelected`, `backColor`, `backColorSelected`, `cornerRadius`, `cornerEdges`). Anything else (`LinearGradient*`, `ProgressPixmap`, or a call with other arguments) is a `raw` field, the call as `{call, args?, kwargs?}` described below — any call can be written that way. A `text` field's `font:` is itself optional — some plugins omit `font=` and let enigma2 default it, and then it is simply left out.
- **`cell.fonts` is the template's `"fonts"` list, in its order**: the `font=N` of the template is a position in it, so an entry is never renumbered or dropped, even one no field uses (something outside this `<convert>` block may rely on it). A plain two-arg `gFont(family, size)` entry is written as the same `"Family;Size"` string every `font:` reference elsewhere uses (as above); anything else (e.g. `parseFont(...)`) is written in the verbose `{call, args}` form, inside `fonts:`.
- **`cell.vars` is `TemplatedMultiContentEx`'s local-variable feature** — some plugins declare a `"var": (name := expr, ...)` tuple of walrus-bound values ahead of `"template"` and reference them throughout its `pos=`/`size=` expressions (grid math shared across several rows/columns, computed once). Written as an ordered list of the exact binding text, since order matters (a later binding can reference an earlier one by name) and the right-hand side is an arbitrary Python expression, not typed data. Each entry accepts either `name := expr` or the more natural-looking `name = expr` — always written as `:=` in the template, the only valid syntax inside the `"var": (...)` tuple literal itself:

  ```yaml
  cell:
    vars:
      - "ih = 70"
      - "hspace = 10"
      - "x1 = hspace//2+thumb_w+hspace"
    fields:
      - icon:
          position: "hspace//2,(ih-thumb_h)//2"   # position:/size: freely mix var names, literals, and grid math
          size: "thumb_w,thumb_h"
          ...
  ```

- **`MultiContentTemplateColor(n)` nests inside a color-ish key**: `color: {call: MultiContentTemplateColor, args: [24]}`.
- **Not in scope**: resolving `value: 0` to a semantic name (`value: startHM`) — that needs a per-plugin tuple-index mapping (e.g. a screen's own `Index.py`) the compiler has no generic way to discover, so `value:` stays the raw index/literal, the same information `text=`/`png=`/`percent=` hold.

- **Every entry factory is covered the same generic way** — `Text`, `Pixmap`, `PixmapAlphaTest`, `PixmapAlphaBlend`, `Progress`, `ProgressPixmap`, `Rectangle`, `LinearGradient`, `LinearGradientAlphaBlend` (the complete list in `Components/MultiContent.py`) — the `call` name is just emitted as-is.
- **`TemplatedMultiContentEx`'s `e`/`c` grid variables work in `pos=`/`size=` arithmetic** (and inside a domain field's `position:`/`size:`): `position: "e-350,15"`.
- **Kwarg values are quoted strings by default** (real Python string literals) — *except* `flags`, `call`, and `direction`, the three keys that hold code (`RT_*`/`BT_*`/`GRADIENT_*` constants, a callable name) rather than data. This is decided by key name, not by how the value was written: YAML does not tell a quoted string from a bare one.

## Formatting conventions

The compiler and `xmlpretty` write a `<convert>` block's Python-source body the same way:

- `pos=(x,y)`/`size=(w,h)` tuples, `gFont(family,size)` calls, and `flags` OR-chains (`A|B`) stay **tight** — no space after the comma or around `|` — even though every other comma (between kwargs, between list items) does get a space. This matches how these are overwhelmingly hand-written across the real plugins in this codebase.
- Strings always use `"`, never `'`.
- `"key": value` object pairs (`itemHeight`, `fonts`, ...) always have a space after the colon.
- A convert body written as text (e.g. of a plugin-specific type with extra top-level keys) gets its outer indentation normalized — the opening `{`/closing `}` line up with the `<convert>` tag itself, one level deeper for its own keys — without touching a single character of content it doesn't understand.

## Tools

| Tool | Usage | Purpose |
|---|---|---|
| `zmlcompile` | `zmlcompile <domain> [srcbase] [dstbase] [cmnbase]` | compile the skins of a plugin (see [Getting started](Getting-Started)) |
| `xmlcompilescreen` | `xmlcompilescreen <domain> <screen_file or screen name> [srcbase] [dstbase] [cmnbase]` | compile one screen into the skin of the last full compile |
| `zml2xml` | `zml2xml <.zml/.zmlinc file> [dst .xml/.xmlinc]` | convert one file to XML (`.zml` → `.xml`, `.zmlinc` → `.xmlinc`, next to the source without a dst), e.g. to see what a table or a list becomes; its `$variables` and includes are left for the compiler |
| `zml2svg` | `zml2svg <file> [dst .svg] [--size WxH] ...` | draw the layout of a source (see [Checking a layout](Skin-Design-Guide#checking-a-layout)) |
| `zml2tablesvg` | `zml2tablesvg <.zml/.zmlinc file> [dst .svg] [--size WxH] ...` | draw the tables of a source ([above](#drawing-the-tables-zml2tablesvg)) |

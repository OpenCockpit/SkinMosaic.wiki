# Authoring in ZAML (Zenith Advanced Markup Language): loops, tables and lists on top of YAML

The [YAML dialect](Authoring-in-YAML) has no way to say "repeat this six times" — the `screenpart_PrimeCell`/`screenpart_EventCell` blocks in the [YAML skin example](Skin-Example) are unrolled by hand, one list item per index. It has no way to say "these elements are in rows and columns" either, and the `<convert>` template of a list is written field by field, with every position and size worked out by hand. ZAML adds three constructs on top of YAML for exactly that:

| Construct | What it does |
|---|---|
| [`for`](#loops-for) | repeats a block, once per index or per value |
| [`table`](#tables-table) | lays out elements in rows and columns, and works out their positions and sizes |
| [`list`](#lists-list) | a `Listbox` widget whose rows are drawn by a `TemplatedMultiContent` template, the row being a table |

Nothing else changes: a `.zml`/`.zmlinc` file is ordinary SkinForge YAML with these items in it, and `zml2yml` expands every one of them into plain YAML before `yml2xml`/`xmlinc` ever see the file. The result knows nothing of loops, tables or lists.

## Loops: `for`

```yaml
- for:
    var: "$i"
    range: [0, 5]
    body:
      - xmlinc:
          file: "screenpart_PrimeCell.ymlinc"
          index: "$i"
          position: "$i*$screen_width/6,0"
```

`var` names the token exactly as it appears in `body` — `"$i"`, dollar sign included — rather than a separate bare name you'd have to mentally re-prefix each time; what you declare is what you'll see used below it (a bare `var: i` without the `$`/quotes still works too, for anything written before this convention).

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

`body` is a list, expanded once per iteration and spliced in place of the single `for` item, in order. Inside each copy, every occurrence of the variable in a string value is replaced by that iteration's value (the number of the range, or the text of the value) — the same "a `$var` can be embedded inside a literal" rule `xmlinc` itself uses for `$vars` (e.g. `list$i`, `$i*$screen_width/6,0`), not a new substitution mechanism. Nesting a `for` inside another `for`'s `body` works: the outer loop's copies still contain an unexpanded inner `for`, which `zml2yml` expands on its next pass over the file.

A `for` item missing `var`, `range`/`values`, or `body` is left untouched in the output rather than silently dropped — `yml2xml`/`xmlinc` don't understand a `for:` key, so a malformed loop fails loudly downstream instead of quietly disappearing.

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

expands to:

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

A table can also lay out the fields of a `TemplatedMultiContent(Ex)` template (the `fields` of a convert's `cell`, see [the `<convert>` template notation](Authoring-in-YAML)): its cells then hold `text`/`icon`/`progress` fields, which get their position and size like an element (a `raw` field is left as it is). Two things differ from a table of elements:

- `e` and `c` in such a field are the table's (from the end or the middle of the table cell), not the ones of `TemplatedMultiContentEx`.
- A formula that isn't plain numbers is evaluated by Python when the list is drawn, where `/` gives a float, which a position or size of a template must not be. The table divides with `//`, and a formula of your own in a template should too.

The easiest way to get such a template is a [`list`](#lists-list).

### Drawing the tables: `zml2tablesvg`

```
zml2tablesvg <.zml/.zmlinc file> [dst .svg file] [--size WxH] [-c commondir] [--srcdir dir]
```

Draws the tables of a ZAML source as an SVG: every table, its rows and columns, and its cells as boxes, each labelled with its place (`r2c3`: row 2, column 3) and the line it is written on in the source, to find a cell in the file and the cell of a line in the file. A table in a cell of another one is drawn in another colour.

- Only the tables are drawn, not what is in their cells (`zml2svg` draws that, see [Checking a layout](Skin-Design-Guide#checking-a-layout)); the tables in the template of a `list` aren't drawn.
- The layout is `zml2yml`'s own, compiled like `yml2svg` does it: `--size` is the canvas and the `$width`/`$height` of a part (default: the size of its screen, else 1920x1080).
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

It becomes a `<widget render="Listbox">` (`render` can be given) with a `<convert>` whose `cell` holds the fields of the table. Without `width`, `fonts` and `scrollbarMode`, the example above compiles to:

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

## Usage

```
zmlcompile <domain> [srcbase] [dstbase] [cmnbase]
```
Same signature as `ymlcompile` (see [Quick start](Getting-Started#quick-start)). It expands any changed `*.zmlinc` source — in both the plugin's own tree and the shared `Common` tree — to `.yml`/`.ymlinc` via `zml2ymldomain`, then hands off to `ymlcompile` for the rest. `zml2ymldomain` is the per-domain building block it calls, taking `<domain-or-.> [skin] [base]` like `yml2xmldomain` does; use `zml2yml.py -i <file>` directly to expand a single file in isolation, e.g. to see what a table or a list becomes.

| Tool | Usage | Purpose |
|---|---|---|
| `zmlcompile` | `zmlcompile <domain> [srcbase] [dstbase] [cmnbase]` | expand and compile a whole domain |
| `zml2ymldomain` | `zml2ymldomain <domain-or-.> [skin] [base]` | expand the ZAML sources of a domain to YAML |
| `zml2yml.py` | `zml2yml.py -i <file> [-o <file>]` | expand one file |
| `zml2svg` | `zml2svg <file> [dst .svg] [--size WxH] ...` | draw the layout of a source (see [Checking a layout](Skin-Design-Guide#checking-a-layout)) |
| `zml2tablesvg` | `zml2tablesvg <.zml/.zmlinc file> [dst .svg] [--size WxH] ...` | draw the tables of a source ([above](#drawing-the-tables-zml2tablesvg)) |

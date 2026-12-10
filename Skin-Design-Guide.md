# Skin design guide

How to structure the screens of a SkinMosaic skin so that every screen of every plugin looks the same, can be restyled from one place and can be checked by a tool. The rules are the ones the Cockpit skins follow; the constructs they use (includes, frames, variables) are described in [Authoring in Mosaic](Authoring-in-Mosaic).

The short version:

> A screen is **a frame** (header with the title, footer with the buttons) plus **a body** (the content). The body is its own file, included at a position and size that come from global variables, and everything in it is positioned relative to the body, at `0,0` and `$width`/`$height`.

## The anatomy of a screen

![Anatomy of a screen: the frame provides the window, the header and the footer; the screen provides the body, whose origin is its top left corner](Skin-Anatomy.svg)

| Part | Provided by | What you write |
|---|---|---|
| Header | the frame (`ScreenHeader` widget and clock) | the `title` attribute of the `<screen>` |
| Footer | the frame (`ScreenButtonsBar` widget) | nothing: it shows the keys the screen's code defines (`key_red`, ...) |
| Body | the screen | one file, `screenpart_<Screen>Body.yml` |

The frame also draws the window itself (the rounded surface and its border), so a screen never draws its own background rectangle.

## A screen in three statements

```yaml
screen:
  backgroundColor: "md_transparent"
  flags: "wfNoBorder"
  name: "About"
  children:
    - include:
        # 1. the frame, centred on the screen ...
        file: "screenpart_Window"
        position: "center"
        #    ... in the size of its kind
        size: "$window_large_width,$window_large_height"
        #    ... with header and footer in line with the body
        window_inset_x: "$window_large_body_x"
    - include:
        # 2. the body ...
        file: "screenpart_AboutBody"
        #    ... where the frame says it is
        position: "$window_large_body_x,$window_large_body_y"
        size: "$window_large_body_width,$window_large_body_height"
```

The screen has no `position`: a screen with a name fills the output (a default of `defaults.yml`), so it is not written in every screen.

And the body, which only knows its own size: a table of two rows, the text and the pager under it:

```yaml
- param: {name: "width"}
- param: {name: "height"}
- table:
    width: "$width"
    height: "$height"
    columns: ["*"]
    rows: ["*", 25]
    body:
      - row:
          - cell:
              children:
                - widget: {name: "AboutScrollLabel", font: "md_body_medium"}
      - row:
          - cell:
              children:
                - include: {file: "screenpart_Pager", width: "e", height: "e", connection: "AboutScrollLabel"}
```

- The frame is included first and **centred**. Everything else the screen places is relative to the frame (see [Frames](Authoring-in-Mosaic#frames)): the screen never contains the offset of the window on the display.
- The body is included at the **body rectangle of that frame**: four global variables per frame, defined once (see below).
- In the body, `0,0` is the top left of the body and `$width,$height` its bottom right. The text fills the width and the height that is left (`"*"`), the pager is a row of 25 at the bottom edge. Nothing in the body mentions the window, its header or its paddings.
- The body covers its whole rectangle: its content starts at `0,0` and the frame hands in no offset. Content that is not meant to fill the rectangle (a block that floats in the window, a margin at the top) is a `table` with the `position` and the size it needs, `position: "16,121"`, `width: "$width-16"`, `height: "$height-121"`, as a table of one row and one column or as the table that holds the layout itself. `$width` and `$height` stay the size of the whole body inside it; the elements in its cells take the size of their cell (`e`, `e-77`). A body is designed so that no small adjustment is needed: a text is vertically centred (`valign: "center"`) in a row as high as the line it needs, so the space between two lines is the height of a row (or the `spacing` of the table), never an offset of a few pixels (a single digit `position`, an `e-4`) on the element. An element that is smaller than its cell (an icon, a label of a fixed height) is placed by the `halign` / `valign` of the cell (`left`/`center`/`right`, `top`/`center`/`bottom`), not by a `position`.

Everything that is not content stays in the screen next to the two includes: the `title` and the other screen attributes, widgets that belong to the header or the footer area, window backdrops (see *What stays in the screen*).

## The frames

There is one frame file in the shared `Common` directory: `screenpart_Window.yml`. It draws the window (the outer and inner surface, the header with title, path and clock from `screenpart_WindowHeader.yml`, and the buttons bar) in the `size` of the include that places it, so *small*, *medium*, *large*, *full* and *dialog* are not files of their own but sizes. A widget of your own in the header band (next to the title) needs a `zPosition` above 20, as the header covers everything below it, and has to stay clear of the clock, which takes the right 140 pixels. The sizes and body rectangles are the global variables of `frames.yml`, for a 1920x1080 output:

| Frame | File | Window (`size`) | Padding x / top / bottom | Body: x, y, width, height |
|---|---|---|---|---|
| small | `Window` | `$window_small_width,$window_small_height` = 932 x 825 | 19 / 24 / 5 | 21, 86, 890 x 652 |
| medium | `Window` | `$window_medium_width,$window_medium_height` = 1180 x 858 | 24 / 30 / 20 | 26, 92, 1128 x 664 |
| large | `Window` | `$window_large_width,$window_large_height` = 1728 x 992 | 27 / 34 / 24 | 29, 96, 1670 x 790 |
| full | `Window` | `$window_full_width,$window_full_height` = 1912 x 1091, which draws a 1912 x 1071 window (the output minus 8 and 9) | 24 / 24 / 14 | 26, 86, 1860 x 909 |
| dialog | `Window` | `$dialog_width,$dialog_height`, given by the screen | 14 / 12 / 12 | see *Dialogs* |

The variables for a frame `<f>` (`small`, `medium`, `large`, `full`, and `dialog` without the size and the two body sizes) are:

| Variable | Meaning |
|---|---|
| `$window_<f>_width`, `$window_<f>_height` | the size of the window |
| `$window_<f>_padding_x`, `_padding_top`, `_padding_bottom` | the distance of the body from the surface of the window: **the three numbers that control a frame** |
| `$window_inset_x` | the distance of the header and of the footer from the side edges of the window; not set by a screen, every include of `screenpart_Window.yml` passes `window_inset_x: "$window_<f>_body_x"`, so header, footer and body of a frame always start at the same x |
| `$window_<f>_trim_x`, `_trim_y` | how much smaller the body is than the window: twice the surface inset and padding in x, the surface trim and the top and bottom padding in y |
| `$window_<f>_body_x`, `_body_y`, `_body_width`, `_body_height` | the body rectangle, derived from the above (`_body_width` is `_width` minus `_trim_x`, `_body_height` is `_height` minus `_trim_y`) |

The body rectangle is the *surface* of the window (the area between the header and the footer, inset by `$window_surface_x` = 2 on both sides, `$window_surface_trim` = 144 shorter than the window, starting below the header, `$window_header_height` = 62) inset by the padding. Change a padding and the body of every screen with that frame follows; change a window size and the bodies follow that. No screen contains a number that belongs to the frame.

In the Cockpit skins the frames are used like this: a list or a form is a `Medium` or `Large` window, a text or info screen with two panes a `Large` one, a context menu a `Small` one, a screen that needs the whole display (movie and media lists, EPG grids, galleries) a `Full` one, and a popup with a progress bar a dialog. The choice follows the content; a screen does not draw a bigger window of its own.

## The structure of a body

![Anatomy of a body: the body is a root table, a cell holds a nested table and a list, and a row of the list is a table, too](Skin-Body-Structure.svg)

A body is laid out by **tables** and has no positions of its own. The picture is `screenpart_tmdbBody.yml` of MaterialSkinCockpit (the search, the list of what was found and its pager on the left, the cover on the right) with, below it, one row of the list of MovieCockpit's `screenpart_RecordingInfoBody.yml`.

```yaml
- param: {name: "width"}
- param: {name: "height"}
- table:
    width: "$width"
    height: "$height"
    columns: [25, 830, "*"]          # 1: the body is a table
    rows: [101, "*"]
    body:
      - row:
          - cell: {}                 # a space is an empty cell
      - row:
          - cell: {}
          - cell:                    # 2: a cell holds a table of its own
              children:
                - table:
                    columns: ["*"]
                    rows: [42, 20, "15*$list_item_height", 25, "*"]
                    body:
                      - row:
                          - cell:
                              children:
                                - widget: {name: "searchinfo", font: "md_title_large"}
                      - row:
                          - cell: {}
                      - row:
                          - cell:    # 3: a list takes its cell
                              children:
                                - widget: {name: "list", conditional: "list", itemHeight: "$list_item_height"}
                      - row:
                          - cell:
                              children:
                                - include: {file: "screenpart_Pager", width: "e", height: "25", connection: "list"}
          - cell:                    # 4: smaller than its cell: gaps are columns
              children:
                - table:
                    columns: ["*", 324, 18]
                    rows: [484]
                    body: ...
```

What the picture shows, and the rules behind it:

1. **The body is a table.** Its `width` and `height` are the `$width` and `$height` the body is given, so it covers the whole rectangle of the frame, starting at `0,0`. The only positions left in a body are that `0,0` and the ones that are parameters of an include (`position`, `width`, `height`). A body that has to lie outside the window (an overlay) is written at `0,0` and the *include* in the screen gets the position.
2. **A cell holds elements, or a table.** A nested table takes the size of its cell, so a column or a row of the layout can be a layout of its own, as deep as needed. Every part is included with `width: "e"` and `height: "e"` (or a number): a part is always given its size, and `e` is the size of the cell.
3. **Gaps are rows and columns, not offsets.** The space between a search line and a list is a row of 20, the margin at the left is a column of 25, and an empty `- cell: {}` is the space. Keep the empty cells for what only a cell can say, though: a margin at the edge of a table is its `padding` (`padding: "8,0"` is a margin of 8 left and right), the same gap between all rows or columns is its `spacing`, and an empty row or column at the end of a table is not written at all (the last `"*"` takes what is left). A single-digit nudge (`position: "0,7"`) is a sign that a row or a column is missing.
4. **An element smaller than its cell is aligned by the cell.** The cover is 324 wide in a cell that is wider: the table has a column of exactly that size (and one of 18 for the rest), or the cell has `halign` / `valign` (see [Aligning in a cell](Authoring-in-Mosaic#aligning-in-a-cell)). A text in a row has `valign: "center"` of its own, and takes the whole cell.
5. **A list takes its cell.** Without a size it is as wide as the cell and as high as a whole number of rows: a row of `15*$list_item_height` shows 15 rows and no half one. The pager of the list is the cell below it.
6. **A row of a list is a table, too.** The `list:` element has an `item` with a `height`, `columns` and a `body` of rows and cells, and its cells hold the fields of the template (`text`, `icon`, `progress`). So the fields of a row are laid out like the rest of the body, with no `pos=` in the template: here a column of 5, the label, a gap of 55 and the value, which takes the rest. See [Lists](Authoring-in-Mosaic#lists-list).

A body is therefore read from the outside in: the root table says where the big pieces are, each cell says what is in it, and a number is always the size of a row or a column, never the position of an element.

## Writing a body

A body is a table (see above). The same body is used by whatever frame gives it room, so its sizes come from the body, never from the window: a table is given `$width` and `$height`, and a `"*"` takes what the fixed rows and columns leave.

| You want | Write |
|---|---|
| fill the width | a `"*"` column, or `e` for the element in its cell |
| fill the height | a `"*"` row (the last one, or the one that is to grow) |
| stick to the right edge | a fixed column at the end (`columns: ["*", 170]`), or `halign: "right"` in a cell that is wider than the element |
| stick to the bottom edge | a fixed row at the end (`rows: ["*", 25]`), or `valign: "bottom"` |
| N equal columns | `columns: ["$width/N", ...]`, or a `for` that makes the cells (division is whole-number division) |
| a margin or a gap | a row or a column of that size, an empty `- cell: {}`, or the `spacing` / `padding` of the table |
| two things side by side | two columns; one above the other, two rows |
| a block next to the other, as a whole | a nested table in the cell |
| an element in the middle of its cell | `halign: "center"`, `valign: "center"` of the cell |
| a text in a row | `valign: "center"` of the text; the row is as high as the line it needs |
| something that spans several columns or rows | `colspan: n`, `rowspan: n` |

Write the *design*, not the arithmetic of the current window: `rows: ["*", 25]` says "the pager is at the bottom", `1170` says nothing. A formula that uses a variable (`"$width-590"`, `"15*$list_item_height"`) is evaluated by the compiler, and a column or a row can have one as its size.

**Fixed sizes are for things that have one**: an icon (`32`), a button, a poster (`324`, `480`), the height of a text line or of `13*$list_item_height` list rows. Anything that is "as wide as the screen", "as high as what is left" or "one third" is a `"*"` or a formula of `$width`/`$height`.

**Positions are left for the origin and for includes.** The elements in a body have no `position`: they are placed by their cell. What is left is the `0,0` of an overlay (written at `0,0`, with the position on its include in the screen) and the `position`, `width` and `height` of an include. A body that needs to lie *outside* the rectangle of its frame (a tile at the side of the window) is such an overlay: its include in the screen says where it is.

**Stay inside.** Everything in a body lies in `0,0` to `$width,$height`. If a screen needs more room, it needs a bigger frame, not a body that spills over the header or the footer. A table whose rows and columns add up to more than its `width` or `height` does exactly that.

**Order is the z-order inside the same `zPosition`**, as everywhere in enigma2: the elements of the cells come in the order of the rows and the cells, and an element that is to lie over another one in the same cell comes after it, or has a higher `zPosition`.

## What stays in the screen

An element that is *not* body content is written in the screen, in the coordinates of the frame, next to the two includes. These are:

- **Header and footer area.** A status line or a selector in the header (`day_selector` of TVMagazineCockpit at `1280,22`), an extra icon in the footer.
- **The backdrop of the window**: a full-window image with a negative `zPosition` (a `backdrop` widget, a `backdrop.jpg` `ePixmap`). It belongs to the window, so it is not shrunk to the body.
- **Widgets that are deliberately off the window**: hidden helper widgets parked at `1920,..` or `1824,96` (a 1x1 marker pixmap). They stay where they are.
- **Elements with `origin: "screen"`**: positioned relative to the display, not to the frame.

## Parts inside a body

A body may include parts ([includes](Authoring-in-Mosaic#includes)): a cell, a pager, a block repeated in several screens. For the design:

- **A part is given its size, always**: `width` and `height` (or `size`) on the include, and in a table `e`, the size of the cell. A part that is included without one is an error. In the cell of a table, `width: "e"` and `height: "e"` make the part as big as its cell.
- **A part is self-contained.** It declares its parameters (`width` and `height` at least) and uses those, its loop variables and the global constants of the skin (colors, fonts, radii, list and window metrics), nothing that the screen around it happens to have set.
- A part that is used **by one screen only** is not a part: its content belongs to the body file of that screen. A fixed-size panel next to a body cannot adapt to the frame.
- A part that is used by several screens is written like a body: a table over `$width` and `$height`, and nothing that knows about the window.
- **The page indicator of a list** is the shared part `screenpart_Pager.yml`, not a `Pager` widget of its own: in a cell of 25 below the list, `file: "screenpart_Pager"`, `width: "e"`, `height: "e"`, `connection: "list"`. The part also sets `conditional`, so a screen without that list skips the pager instead of failing. A pager with its own `maxPages` or a background of its own stays a widget.
- **A popup whose size follows its content** (ChoiceBox, MessageBoxSimple) sizes itself in an `applet` and then includes `screenpart_PopupLayers.yml` with `popup_bottom` (how much lower than the screen the bottom of the window is). The part draws the same two surfaces as `screenpart_Window.yml`, from the globals of `frames.yml` (`$window_popup_header_height`, `$window_footer_height`).

## Dialogs

A dialog is a window the screen sizes itself, with `dialog_width` and `dialog_height` on the include of the frame (and its `size` taken from them). A global variable cannot depend on those (it is evaluated before any screen exists), so the dialog's body rectangle is given as an origin and as the amounts the body is *smaller* than the dialog:

```yaml
    - include:
        file: "screenpart_Window"
        position: "510,365"
        dialog_height: "350"
        dialog_width: "900"
        size: "$dialog_width,$dialog_height"
        window_inset_x: "$window_dialog_body_x"
    - include:
        file: "screenpart_PiconDownloadProgressBody"
        position: "$window_dialog_body_x,$window_dialog_body_y"
        size: "$dialog_width-$window_dialog_trim_x,$dialog_height-$window_dialog_trim_y"
```

`$window_dialog_body_x`/`_y` are 16 and 74, the trims 32 and 168, from the paddings `$window_dialog_padding_x`/`_top`/`_bottom` (14 / 12 / 12), controlled like the other frames. The dialog itself is placed by the screen (`position: "510,365"` above), like any other include.

## Shared window parts

- **A part that includes a frame** (`screenpart_ConfigScreen`) is a frame plus a body: it includes the frame and its own body. A screen that includes this part gets the frame origin, and puts what it adds in a body of its own, at the same body rectangle, so that its widgets and the part's line up. It is a part like any other (there is no separate kind of file for it), named for what it is.
- **A screen that is nothing but a frame and its body** includes the frame part of its size (`screenpart_ScreenLarge`, `_Medium`, `_Small`, `_Full`, `_Wizard`) and hands it the body as `content`. The part places the frame and then the body in the frame's body rectangle:

  ```yaml
  screen:
    name: "LogManager"
    children:
      - include:
          file: "screenpart_ScreenLarge"
          position: "0,0"
          width: "$width"
          height: "$height"
          content: "screenpart_LogManagerBody"
  ```

- **Loops in a table**: a `for` makes the columns or the cells of a table (see [Authoring in Mosaic](Authoring-in-Mosaic)). A six-column screen, its lists under a row of 206:

  ```yaml
  - table:
      width: "$width"
      height: "$height"
      columns: ["$width/6", "$width/6", "$width/6", "$width/6", "$width/6", "$width/6"]
      rows: [206, "*"]
      body:
        - row:
            - cell: {colspan: 6}
        - row:
            - for:
                var: "$i"
                range: [0, 5]
                body:
                  - cell:
                      children:
                        - widget: {name: "list$i", source: "list$i"}
  ```

## Resolution and the output

The skin that is the **primary skin of the box** declares the output, in an `output.yml` of its own that its `skin.yml` includes first (before `frames.yml`, whose full-screen window is sized from it):

```yaml
output:
  id: "0"
  children:
    - resolution:
        bpp: "32"
        xres: "1920"
        yres: "1080"
```

**A plugin skin does not declare it.** enigma2 does not only read the `<output id="0">` of the primary skin: it reads it in *every* skin it loads, and each time it re-applies its built-in defaults for a set of font aliases (`Body`, `SelectionList`, ...) and list parameters (`SelectionListDescr`, `SelectionListLock`, `ExpandableListIcon`, ...) on top of what the primary skin has set. A plugin skin with an `<output>` would reset those values of the primary skin the moment the plugin loads. The compiler does not need the tag from a plugin: a skin that has read no `<resolution>` is compiled as 1920x1080, which is what `$output_width`/`$output_height` (the full-screen window) and the `$width`/`$height` of a `position: "fill"` screen are calculated from. A plugin designed for another output says so with `resolution: "..."` on its screens, which makes enigma2 scale them.

A display skin is the exception: the loader ignores the `<output id="1">` of a display skin, so `DisplaySkinCockpit` can declare its 396x240 (`display_output.yml`) without side effects.

Give the screens of a plugin `resolution: "1920,1080"`, so that enigma2 scales them when the display is another one.

**Inside a screen there are no runtime tokens**: a cell of a table resolves the anchors `e`, `c`, `center` and `%` itself, and everywhere else a position or size is written with `$width`/`$height` or `$screen_center`, never with an anchor enigma2 would resolve on the box. So the numbers in `skin.xml` are the numbers that are drawn. What is left is the placement of whole screens on the display: `position: "fill"` (nearly all of them) and `position: "center,center"` (the player and progress overlays of `Common`).

## Names and files

| File | Content |
|---|---|
| `screen_<Name>.yml` | the screen: attributes, the frame, the body, what stays in the screen |
| `screenpart_<Name>Body.yml` | the body of that screen |
| `screenpart_*.yml` | a part shared by several screens |
| `fonts.yml`, `colors.yml`, `frames.yml`, `radii.yml` | the global definitions; `Common` has the shared ones, a skin directory overrides |
| `output.yml` | the output (resolution) of a primary skin; not in a plugin skin, see above |

A skin directory lists its screens in `skin.yml`; bodies are not listed there, they are included by their screen.

## Checking a layout

### Look at it: `yml2svg`, `xml2svg`

Each draws the first-level elements of the screens as labelled boxes in one SVG, without a box:

```
yml2svg <.yml | domain> [dst .svg] [--size WxH] [--include file ...] [-c commondir]   # a source, or the compiled skin of a domain
xml2svg <.xml file> [dst .svg] [--size WxH] ...                                                # an XML file
```

- The tables of a Mosaic source (rows, columns and cells, each with its place and its line in the source) are drawn by `yml2tablesvg`, see [Drawing the tables](Authoring-in-Mosaic#drawing-the-tables-yml2tablesvg).
- A `.yml` is converted on the fly. Includes are looked up in the directory of the source and then in the shared `Common/src/skin/<skin>` and `Common/src/skin` (`-c` overrides it); the shared `fonts`, `colors`, `radii` and `frames` are included automatically. A part drawn on its own (no `<screen>`) is given the canvas with `--size`.
- Every box shows `#<n>`: the **line of the element in its Mosaic source**. If the screen is made of several files (frame, body, parts), the id is `file:line`, and the legend in the header of the SVG names the files (`1=screenpart_WindowBase.yml 5=screenpart_AboutBody.yml`). The same information is in the tooltip of a box and in its `data-src` attribute. Elements that do not come from a Mosaic source have no id.
- Labels do not overlap: they are drawn above all boxes with a halo, small boxes first; a label that does not fit inside its box is shortened, then reduced to the id, then put next to the box.
- An unknown `$variable` is reported only where it matters, in a `position` or a `size`.

What to look for: the body must lie in the body rectangle; the elements of a body must not touch the header or the footer; something that looks right at one window size should still be right when the frame is changed, which is the point of `$width`/`$height`.

### Edit it: `svg2xml`

`svg2xml <svg> <dst .xml>` reads back an SVG drawn by `xml2svg` that was edited in a vector editor (boxes moved or resized) and writes an XML file with the changed `position`/`size` as plain numbers. A box nobody touched keeps its original, possibly symbolic, position. Bring the numbers over to the Mosaic source by hand. (The labels are not attached to their boxes in the SVG, so a moved box leaves its label behind; redraw to get them back.)

### Compare builds

A refactoring of a skin must not change what is drawn, except where it is meant to. Compile the skin before and after and compare the two `skin.xml`: an identical file proves nothing moved, a difference is the list of what did. Compare the *compiled* geometry, not the sources: the same element has different source text before and after (`$width` for `1696`) and the same numbers if the design did not change.

## Changing a skin with the SVGs

The SVG of a screen is more than a picture: every box knows which line of which source it was drawn from, and the picture is made in seconds, from the sources, without a box. That is what makes the SVGs the tool for *changing* a skin. This is how they are used.

### 1. Find the line to change

![The About screen drawn by yml2svg](Skin-About.svg)

*`yml2svg screen_About.yml`. The legend in the header names the files, the id on a box says which one it came from and the line in it.*

The big box in the picture is `#5:13 AboutScrollLabel`: line 13 of file 5, which the legend says is `screenpart_AboutBody.yml`. The pager is `#6:11`, line 11 of `screenpart_Pager.yml`. You do not search the skin for the widget: open that file at that line (`Ctrl+G` in most editors). An element that a loop, table, box or list made has the line it is written on, so every pass of a loop shows the same line. The tooltip of a box shows the same `file:line` and the compiled element with its attributes as numbers, so you also see what your formula (the `"$height-30"` of a row, below) came out as.

The ids tell you *whose* element you are looking at, too: `#1`...`#4` are the parts of the frame (`screenpart_WindowBase`, `...WindowHeader`, `...Clock`, `...WindowFooter`). If a box of the frame is wrong, it is wrong in all screens: change the frame (`Common`, `frames.yml`), not the screen.

### 2. Try a change and look at it

Edit, draw again, compare. The tool resolves the includes and the `$variables` the way the real build does and converts Mosaic on the fly, so a change to a body is visible a few seconds later, in the whole screen, in its frame.

In the picture the label stops about 40 px above the pager. In the body, the label has a row of a table with a fixed height. Make the row and the label depend on the height of the body:

```yaml
- table:
    width: "$width"
    height: "$height"
    columns: ["*"]
    # was: [726, "*", 25]
    rows: ["$height-30", "*", 25]
    body:
      - row:
          - cell:
              children:
                - widget: {name: "AboutScrollLabel", font: "md_body_medium"}    # takes its cell: no size to change
```

(Only the label's row is shown; the other rows stay.) Draw again, and the box now ends just above the pager, whatever the size of the window is. Because the picture is made of the sources, a wrong guess costs nothing and there is nothing to deploy.

### 3. Draw a body at the size it will get

A body or a part has no window around it, but it can be drawn on its own, on a canvas of the size the frame will give it:

```
yml2svg screenpart_AboutBody.yml --size 1670x790      # the body rectangle of the large frame
```

`--size` is `$width`/`$height` of the part. Boxes that leave the canvas, or that do not reach the edge they should be anchored to, are visible at once. Do the same with `--size` of the next smaller frame to see whether the body still holds, or use it to draw a part (`screenpart_PrimeCell.yml --size 310x300`) at the size of the cell it is used in.

### 4. Review a change that touches many screens

Change a padding in `frames.yml` or a size in a shared part, and redraw some of the screens that use it: the boxes follow, and an overlap or a box that now sticks out is easy to see. For the whole skin, `gitupdateskin <domain> 1` (the full build, with SVGs) writes the SVG of every source next to it; a part that needs variables from the screen that includes it is skipped, it is drawn with that screen. An SVG is text, one line per box with its `x`, `y`, `width` and `height`, so the **diff of the regenerated SVGs shows which boxes moved, and by how much**, in every screen, without opening one: a change that should affect only the bodies of the `Large` screens does not show up in the others.

### 5. Move the boxes by hand

When you do not know the numbers, open the SVG in a vector editor (Inkscape), move and resize the boxes and save: `svg2xml` writes the changed `position`/`size` as XML (see *Edit it* above). The SVG knows the numbers, not the design: take them over by hand as `$width`/`$height` expressions, anchored to the edge the box belongs to, not as the pixels you happened to drop it at.

### What an SVG does not show

- Only the first-level elements of a screen (after the includes are resolved) are boxes. What a widget contains, such as the cells of a list in its `<convert>`, is not drawn.
- It is geometry, not rendering: no fonts, pixmaps or corner radii. The colour of a box is the `backgroundColor` of the element, or one of a palette.
- Font metrics (`w`, `h` in a coordinate) are not known offline and count as 0.
- Only Mosaic sources have ids; an element that comes from an XML file (an `applet_*` include) is a box without one.
- The checks of the real build (font heights, colours, unknown variables) belong to the compile; the SVG tools report an unknown `$variable` only where it makes a box wrong, in a `position` or a `size`.

## Pitfalls

- **A typo in an attribute name is not an error.** `pposition: "135,160"` compiled and ran, with a widget at `0,0`. A compiled skin of widgets without a `position` is worth a look.
- **A widget taller than its window** spills over the footer; one wider than the window is cut by the display. The body check above finds them.
- **A list whose height is not a multiple of its `itemHeight`** shows whole rows only and leaves the rest as a blank strip at the bottom (a list of 635 pixels with 45 pixel rows shows 14 rows and 5 pixels of nothing). The opposite is worse: a list of 703 pixels with 141 pixel rows clips the fifth row. Write the height as rows times the row height: the standard row is `$list_item_height` (45), a global of `lists.yml`, so a table row of `"13*$list_item_height"` is 13 rows and a change of the row height cannot leave a half row. A list in a cell without a size is given the width of the cell and a whole number of rows of its height, so a `"*"` row that holds a list has no half row either (`size: "e,e"` gives it the whole cell). The same goes for a cell that has its own width and height in a `TemplatedMultiContent`-like convert (TVMagazineCockpit): derive them from the list (`width: "$width/6"`) instead of repeating the pixels of an older frame.
- **Numbers that belong to the frame** (`96` as a top margin, `1696` as the width of the window) in a screen. They are the reason the same window looks different in two screens.
- **A part included without a size**, or one that uses a variable it does not declare. The compiler reports both as errors: pass `width` and `height` (`e` in a cell) and declare what the part uses.
- **A nudge instead of a row or a column.** `position: "0,7"` or `e-4` on an element means a row, a column or a `valign` is missing from the table. Give the gap its own row or column.
- **A full-bleed layout in a padded body.** EPG grids that run to the edge of the window have two choices: a `Full` frame with a smaller padding, or the grid inside the body with an even margin. Not edge-to-edge numbers in the body.
- **A small overlay with `backgroundColor: "md_transparent"` punches a hole in the screen below it** (an icon over a settings screen shows the live TV through it). A screen paints its background by *overwriting* the framebuffer, and a transparent colour overwrites it with alpha 0, which is what the video plane shows through (`executeClear()` of the GLES renderer). Give the overlay an opaque tile that covers the whole window, like `Mute` and `UnhandledKey` (a rounded `md_surface` `eLabel`, the screen with `cornerRadius: "$radius_popup"`), or set `alphaBlend: "1"` on the screen (tested on the box with `UnhandledKey`: the hand icon is drawn over the settings screen and the live TV no longer shows through). Not `transparent: "1"` on the screen: `eWindow` does not pass that on to the widget that paints the background, so it does nothing. A transparent background is right only where the video is meant to show: the infobar, a PiG.

## Checklist for a new screen

1. Pick the frame; include it with `position: "center"` (a dialog: where it goes).
2. Set `title`; do not draw a title.
3. Include `screenpart_<Name>Body` at `$window_<frame>_body_x,_y` with `$window_<frame>_body_width,_height`.
4. In the body: a table over `0,0` to `$width,$height`; content that does not fill it is a table with its own `position` and size. The elements take the size of their cell (`e`, `e-N`); a text is centred in its row (`valign: "center"`) and the space between rows is a row height or the table's `spacing`.
5. Keep header/footer-area widgets, window backdrops and hidden widgets in the screen.
6. Use a part only if two screens need it, and write it like a body.
7. Draw it (`yml2svg`) and check the boxes against the body rectangle.
8. Compile the skin and look at the messages: a clean build has none.

# Skin examples

Examples from the Cockpit skins for the three constructs of ZAML — `for`, `table` and `list` (see [Authoring in ZAML](Authoring-in-ZAML)) — each with what the compiler makes of it, a whole screen built from a table and lists, and why most screens can be built that way.

## Loops: `for`

The screen of TVMagazineCockpit:

![Screenshot](pic1.jpg)

The screen is the frame (`screenpart_ScreenFull`) and its body, and the menu of the day in the header is an overlay body of its own:

```yaml
# screen_TVMagazineCockpit.zmlinc
screen:
  backgroundColor: "md_transparent"
  name: "TVMagazineCockpit"
  position: "fill"
  resolution: "1920,1080"
  children:
    - include:
        file: "screenpart_ScreenFull"
        position: "0,0"
        width: "$width"
        height: "$height"
        content: "screenpart_TVMagazineCockpitBody"
    # the day selector, in the header of the window
    - include:
        file: "screenpart_TVMagazineCockpitOverlayBody"
        position: "1280,2"
        width: "420"
        height: "$window_header_height-2"
```

The body is a table of two rows: the prime time of six channels, and under it the events of these channels. Each row is a table of six equal columns, and its 2 x 6 cells are made by two loops (`for`):

```yaml
# screenpart_TVMagazineCockpitBody.zmlinc
- param: {name: "width"}
- param: {name: "height"}
- table:
    width: "$width"
    height: "$height"
    columns: ["*"]
    rows: [206, "*"]
    body:
      # the prime time of six channels, side by side
      - row:
          - cell:
              children:
                - table:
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
      # the events of these channels, a list a channel
      - row:
          - cell:
              children:
                - table:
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
                                      - widget:
                                          enableWrapAround: "1"
                                          itemCornerRadiusSelected: "$radius_item"
                                          render: "Listbox"
                                          size: "$width/6,($height-206)/140*140"
                                          source: "list$i"
                                          # ... and the colors, as in the other lists
                                          children:
                                            - include:
                                                file: "screenpart_EventCell"
                                                position: "0,0"
                                                width: "$width/6"
                                                height: "($height-206)/140*140"
```

No element has a position: the loops make the cells, the cells lie side by side, and the table puts each of them at its place.

### What the loops become

The compiler repeats the body of each loop: six prime time cells, each with its own `$index`, and six event lists, each in the next column. It also works out the cells and resolves the includes and the variables, so the screen it writes holds only elements enigma2 knows. Abridged, without what the parts contain and what the default widgets add (the body is 1860 pixels wide, so a column is 310):

```xml
<screen backgroundColor="md_transparent" flags="wfNoBorder" name="TVMagazineCockpit" position="fill" resolution="1920,1080">
	<!-- the elements of the frame: the window, the header, the footer -->
	<!-- the elements of screenpart_PrimeCell with the index 0, in the first column -->
	<!-- the elements of screenpart_PrimeCell with the index 1, 310 pixels to the right -->
	<!-- ... and so on, up to the index 5 -->
	<widget enableWrapAround="1" position="30,296" render="Listbox" size="310,..." source="list0" ...>
		<!-- the template of screenpart_EventCell -->
	</widget>
	<widget enableWrapAround="1" position="340,296" render="Listbox" size="310,..." source="list1" ...>
		<!-- the template of screenpart_EventCell -->
	</widget>
	<!-- ... and so on, up to list5, at 1580,296 -->
	<!-- the day selector of screenpart_TVMagazineCockpitOverlayBody -->
	<widget font="Roboto;20" halign="right" name="day_selector" position="1284,6" size="420,60" transparent="1" valign="center" zPosition="21"/>
</screen>
```

## Tables: `table`

The body of the channel selection of MaterialSkinCockpit (`screenpart_ChannelSelectionBody.zmlinc`): the list of the services left, a vertical line, the information of the selected service right. The table has one row of the height of the body, and six columns: a margin, the list, a gap, the line, a gap and, with `*`, the rest of the width for the information. The cells say what is in them, not where it is: `e` is the size of the cell.

```yaml
# the channel selection: the list of the services left, a vertical line, the information of the selected service right
- param: {name: "width"}
- param: {name: "height"}
- table:
    width: "$width"
    height: "$height"
    columns: [8, 1152, 23, 1, 31, "*"]
    rows: ["*"]
    body:
      - row:
          - cell: {}
          # the services
          - cell:
              children:
                - include:
                    file: "screenpart_ChannelSelectionBodyList"
                    position: "0,0"
                    width: "e"
                    height: "e"
          - cell: {}
          # the vertical line
          - cell:
              children:
                - eLabel:
                    backgroundColor: "md_outline_variant"
                    size: "e,$height-39"
                    zPosition: "-5"
          - cell: {}
          # the selected service
          - cell:
              children:
                - include:
                    file: "screenpart_ChannelSelectionBodyInfo"
                    position: "0,0"
                    width: "e"
                    height: "e"
```

### What the table becomes

The channel selection includes the body at `30,90`, with a size of 1860 x 909. The compiler works out where every cell is, places its elements there and adds the position of the body. Abridged, without the attributes that don't change:

```xml
<!-- screenpart_ChannelSelectionBodyList, in the cell at 8,0, 1152 x 909: the list and the pager -->
<widget name="list" position="38,90" size="1152,832" .../>
<widget addon="Pager" connection="list" position="38,948" size="1152,25" .../>
<!-- the vertical line, 39 pixels shorter than the body -->
<eLabel backgroundColor="md_outline_variant" position="1213,90" size="1,870" zPosition="-5"/>
<!-- screenpart_ChannelSelectionBodyInfo, in the "*" cell at 1215,0, 1860-1215 = 645 wide: the picon, the event, ... -->
<widget position="1245,135" size="200,120" source="ServiceEvent" .../>
<widget position="1245,419" size="645,43" source="ServiceEvent" .../>
```

Changing a column width (the gap, the list) moves everything right of it; no position has to be recalculated by hand.

## Lists: `list`

The list of the jobs of JobCockpit (`screenpart_JobCockpitBody.zmlinc`). Every row of the list is two lines: the name of the job over the whole width (a cell with `colspan: 3`), and under it the state, a progress bar on its track and the percentage at the end. The row is written as a table; its cells hold the fields of the template.

```yaml
- table:
    width: "$width"
    height: "$height"
    columns: ["*"]
    rows: ["*"]
    body:
      - row:
          - cell:
              children:
                - list:
                    backgroundColorSelected: "$backgroundColorSelected"
                    foregroundColorSelected: "$foregroundColorSelected"
                    itemCornerRadiusSelected: "$radius_item"
                    source: "list"
                    converter: "COCTemplatedMultiContentEx"
                    item:
                      height: 80
                      padding: "10,10"
                      fonts: ["$md_body_small"]
                      columns: [240, 1300, "*"]
                      rows: [40, 40]
                      body:
                        - row:
                            # name
                            - cell:
                                colspan: 3
                                children:
                                  - text: {font: "$md_body_small", flags: RT_HALIGN_LEFT|RT_VALIGN_CENTER, value: 0}
                        - row:
                            # state
                            - cell:
                                children:
                                  - text: {size: "200,e", font: "$md_body_small", flags: RT_HALIGN_LEFT|RT_VALIGN_CENTER, value: 1}
                            # progress: a rounded bar on its track
                            - cell:
                                children:
                                  - rect: {position: "0,center", size: "e,20", backgroundColor: "md_surface_container_highest", backgroundColorSelected: "md_outline", cornerRadius: 10}
                                  - progress: {position: "0,center", size: "e,20", value: -2, foreColor: "md_primary", foreColorSelected: "md_inverse_primary", cornerRadius: 10}
                            # percentage, at the end of the row
                            - cell:
                                children:
                                  - text: {position: "e-100,0", size: "100,e", font: "$md_body_small", flags: RT_HALIGN_RIGHT|RT_VALIGN_CENTER, value: 3}
```

The list is in the one cell of the body and takes it: the width of the cell, and the height rounded down to whole rows. The `position` of a field of the row (`0,center`, `e-100,0`) is its place in its cell, and `e` is the size of the cell.

### What the list becomes

A `Listbox` widget with the template of the row. JobCockpit includes the body at `122,146`, 1676 wide, and the list is made as high as 9 whole rows of 80 (the height of the cell, rounded down). `padding: "10,10"` is the margin left and right of the table. Abridged, without what the default widgets add:

```xml
<widget backgroundColorSelected="md_inverse_surface" foregroundColorSelected="md_inverse_on_surface" itemCornerRadiusSelected="12" position="122,146" render="Listbox" size="1676,720" source="list" ...>
	<convert type="COCTemplatedMultiContentEx">
	{
		"template": [
			MultiContentEntryText(pos=(10,0), size=(240+1300+(1676-10-10)-240-1300,40), font=0, flags=RT_HALIGN_LEFT|RT_VALIGN_CENTER, text=0),
			MultiContentEntryText(pos=(10,40), size=(200,40), font=0, flags=RT_HALIGN_LEFT|RT_VALIGN_CENTER, text=1),
			MultiContentEntryRectangle(pos=(250,50), size=(1300,20), backgroundColor="md_surface_container_highest", backgroundColorSelected="md_outline", cornerRadius=10),
			MultiContentEntryProgress(pos=(250,50), size=(1300,20), percent=-2, foreColor="md_primary", foreColorSelected="md_inverse_primary", cornerRadius=10),
			MultiContentEntryText(pos=(1550+(1676-10-10)-240-1300-100,40), size=(100,40), font=0, flags=RT_HALIGN_RIGHT|RT_VALIGN_CENTER, text=3),
		],
		"fonts": [parseFont("Roboto;26")],
		"itemHeight": 80
	}
	</convert>
</widget>
```

The template is Python that enigma2 evaluates when it draws the list, so the arithmetic of the `*` column stays in it.

The positions of the fields follow from the columns and rows: the bar and the percentage move with the column widths, the name spans all three columns. A field has a position only where it is smaller than its cell, and says where in the cell it is (`0,center`: left, in the middle).

## A whole screen: frame, table and lists

The mount manager of MaterialSkinCockpit (`DevicesMountPanel`): the devices with an icon, their name and a description of each, a message while they are scanned, and the page indicator. The screen is the frame and the body, and the MENU key of the footer as an overlay:

```yaml
# screen_DevicesMountPanel.zmlinc
screen:
  name: "DevicesMountPanel"
  position: "fill"
  title: "Mount Manager"
  children:
    # the frame of the medium window (window, header with the title, footer with the buttons) and the body in it
    - include:
        file: "screenpart_ScreenMedium"
        position: "0,0"
        width: "$width"
        height: "$height"
        content: "screenpart_DevicesMountPanelBody"
    # the MENU key in the footer: it belongs to the window, not to the body
    - include:
        file: "screenpart_DevicesMountPanelOverlayBody"
        position: "1045,792"
        width: "36"
        height: "26"
```

The body is a stack (`vbox`, a table of one column whose rows are the items): the devices, then the pager, 2 pixels apart. The item with the devices holds the list, whose row is a table again (the icon over both lines, the name over the description), and the message, which is shown over the list while the devices are scanned:

```yaml
# screenpart_DevicesMountPanelBody.zmlinc
- param: {name: "width"}
- param: {name: "height"}
- vbox:
    width: "$width"
    height: "$height"
    spacing: 2
    body:
      # the devices; the message while they are scanned, over them
      - cell:
          height: "*"
          children:
            - list:
                itemCornerRadius: "$radius_item"
                source: "list"
                transparent: "1"
                item:
                  width: "$width"
                  height: 126
                  padding: "$list_indent,$list_indent,8,8"
                  columns: [110, "*"]
                  rows: [44, "*"]
                  spacing: "20,0"
                  body:
                    - row:
                        # the icon of the device
                        - cell:
                            rowspan: 2
                            children:
                              - icon: {size: "e,e", flags: BT_SCALE|BT_KEEP_ASPECT_RATIO|BT_ALIGN_CENTER, value: 2}
                        # its name
                        - cell:
                            children:
                              - text: {font: "md_title_large", flags: RT_HALIGN_LEFT|RT_VALIGN_CENTER, value: 0}
                    - row:
                        # its description
                        - cell:
                            children:
                              - text: {font: "md_body_small", flags: RT_HALIGN_LEFT|RT_VALIGN_TOP|RT_WRAP, value: 1}
            - widget:
                font: "md_body_large"
                foregroundColor: "md_primary"
                halign: "center"
                name: "lab1"
                transparent: "1"
                valign: "center"
                zPosition: "1"
      # the pager of the devices
      - include: {file: "screenpart_Pager", width: "e", height: 25, connection: "list"}
```

There is not a single position of the window in the body: the list fills its cell (the whole rows down to the pager), the message fills it too (no position, no size), the pager is the last item. Put the body into the large window instead of the medium one and every element follows. The only positions in the screen are the `0,0` of the frame and the place of the overlay in the footer.

## Why most screens fit this pattern

The screens of enigma2 are built from very few kinds of content, and nearly all of them are arranged the same way:

- **The frame is the same for every screen.** The window, the header with the title and the clock, and the footer with the color buttons come from the shared frame (`screenpart_Window`); the screen only says which size (small, medium, large, full) and where its body goes. That part of a screen is written once, for all of them (see the [Skin design guide](Skin-Design-Guide)).
- **The body is a few rectangles in rows and columns.** A list (a menu, a setup list, the channels, the events of the EPG, the timers, recordings, files, devices, jobs, ...), maybe a second one next to it, an information pane (a description, a picon, the event, a cover, the picture of the TV), a status line, the page indicator. Side by side or one above the other: a table, with a `*` column or row for the part that takes the rest of the space.
- **The repeated content is a list, and its row is a table again.** A row is a handful of fields: a name over a description, an icon over two lines, a value at the right end, a progress bar on its track. Written as columns and rows (`colspan`, `rowspan`, `padding`), the template needs no position of the fields in the row: a field has one only where it is smaller than its cell. Lists that enigma2 fills itself (a setup list, a menu) are a single widget in their cell.
- **Sizes are relative.** `*` columns and rows, `e` in a cell, `$width`/`$height` of the body: the same body works in every frame, and a list is made a whole number of rows high from the space it gets. A changed column width or row height moves everything after it; nothing is recalculated by hand.
- **The source reads like the screen.** Rows from top to bottom, cells from left to right, each with a comment of what it is; `zml2tablesvg` draws the cells with their line in the source, `zml2svg` the elements in them.

So a new screen is: the frame of the right size, a body table with a cell for each region, a list (or a widget enigma2 fills) in the cells that repeat, the pager in the last row. All the bodies of the Cockpit skins are laid out this way. Even the ones that look different are a table of one cell: a grid drawn by its own widget (the EPG grid, the menu grid), a wizard, a log that is one scrolling text over the whole body, or a single list.

## Visual inspection
For visual inspection a screen layout graphic is generated during skin compile.

![Screenshot](TVMagazineCockpit.svg)

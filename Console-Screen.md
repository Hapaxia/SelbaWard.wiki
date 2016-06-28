# Introduction
A class to draw a console screen.

The object can be used in a similar fashion to console programming. e.g. moving a cursor around, changing foreground and background colours, "printing" and "reading" strings, "stretching" cells to allow double-height cells, scrolling, and accessing colours and cell values (the 'character' at that position) separately, as well as inverting, flipping and darkening cells using simple cell attributes.

This class is now at version 2.0. For an overview of the changes to the object, read [its change log][changelog].

_**Please note that this page is not current complete.**_

# Usage
## Alias
The class name is ConsoleScreen and exists in the selbaward namespace thus: selbaward::ConsoleScreen.

[The selbaward namespace has an alias][swalias] that allows it to be specified using just "sw". For Console Screen, that would be: sw::ConsoleScreen.

However, Console Screen also includes an alias for itself. "Cs" is the alias for selbaward::ConsoleScreen so bypasses the selbaward namespace and the need for the full class name. As with the selbaward namespace, the shortcut can be disabled. To disable the "Cs" alias, just use `#define SELBAWARD_CONSOLESCREEN_NO_CLASSNAME_SHORTCUT`, which must be defined before the inclusion of Console Screen.

Any use of Console Screen in this documentation will use the shortcut alias, Cs. The Console Screen object will also be a short version: cs.

## Declaration
`Cs cs;`  
creates a Console Screen with the default mode (see below)

`Cs cs(sf::Vector2u);`  
creates a Console Screen with a mode determined by the given [sf::Vector2u]. A mode is the number of cells used to fit the screen

## Drawing
This class inherits from [sf::Drawable] so it is drawn in the same way as all SFML drawables:  
`window.draw(cs);`  
where **window** is an [sf::RenderWindow].

## Transformations
This class inherits from [sf::Transformable] so it has all the usual SFML transformations available.

## Manipulation
### Description
Console Screen works similarly to a basic tile map in that it holds values for each cell (tile) and displays a specific part of a texture based on that value, modified by a colour. Console Screen is a specialised version that allows strings to update multiple cells at once. Console Screen also uses a similar "tile map" that draws each cells as individual solid colours beneath the texture cells. This acts as a background colour for the cells and background drawing can be switched off.

"Printing" is the act of changing the cells based on a string. This is the main way to manipulate cells. You can think of it as writing/drawing text in the same way to a console/terminal/shell.

"Print Properties" are the current state of printing. This includes things like current colours and the current position as well as some other attributes that manipulate the way cells are modified when printing. There are, in fact, two sets of print properties: the main one (cursor printing) and a temporary one (direct printing). Both work mostly indentically except direct printing doesn't move the visible cursor and also has a temporary lifetime.

Each cell has:
- a value that represents which tile to display in that cell. The value can be set using characters of a string,
- a foreground colour that determines the colour of the tile. If normal shaders are used, this colour is multiplied with the tile,
- a background colour that determines the background of the cell. This is a solid rectangle drawn directly behind the foreground tile,
- a stretch value that determines which part of the tile to draw. This can be the entire tile or just the top or bottom half of the tile,
- an inverse attribute that determines whether the foreground and background colours should be swapped when drawn,
- a bright attribute that determines if both colours should be drawn at full intensity. It defaults to true. If it is false, darkened versions of both colours are used when drawing the cell,
- a flip x attribute that determines if the tile should be flipped horizontally,
- and a flip y attribute that determines if the tile should be flipped vertically.

Which of these values and attributes are overwritten (affected) during printing can be changed and is stored in the print properties.

"Location" or "cell index" are ways of identifying the cells of the screen. Cell index ranges from zero to the number of cells minus 1 whereas the location is a two-dimensional type that stores the x (column) and y (row) of the cell. Both the column and the row start at zero (left-most column is zero and top-most row is zero)

"Character mapping" is the ability to assign - or map - a different cell value to a character so that it doesn't print its default tile value. For example, mapping "p" to the value of the tile that has an "e" in it would result in the "e" being shown whenever "p" is printed.

Colours are stored in a palette, which can be manipulated manually although a number of default palettes are provided that can be loaded easily. A colour in a palette is created using an [sf::Color]. Once stored in the palette, it is used by specifying its palette ID/index. All colours used in Console Screen use Palette IDs rather than direct colours, even in RGB mode. This means that a colour stored in a cell refers to a colour in the palette. If this colour in the palette is then changed to a different colour, the cell will still use this palette colour and therefore the updated colour. This results in the ability to change multiple cells' colours by manipulating the palette.

RGB mode allows the entire 24-bit colour RGB palette to be used. Since the almost 17 million colours of that palette are not stored in Console Screen, the palette manipulation ability is disabled; the palette is fixed and can not be changed or even re-ordered. The palette ID for colour in RGB mode correspond to their hexadecimal representation in the RRGGBB order. This means that a fully green and half red colour would have the palette ID of 0x80ff00. Note that RGB is not activated by default. Standard palette mode is set by default, which allows the many provided palettes or even your own custom palette to be used.

The entire screen (all of the cell contents) can be scrolled in any of the four directions by any amount. Scrolling is the effect of moving all cells' contents into neighbouring cells so that it appears to have moved the entire display in a specific direction. When the cells are scrolled off the edge of the screen, the cells can be lost and the opposite side has new, clear cells, or the cells can be wrapped where, instead of losing them, the move onto the opposite side instead of new cells.

"Stack printing" allows you to stack a cell. That is, have multiple characters/tiles displayed on the same cell, layered on top of each other. Stack cells are not used in the same way as the main screen; they are "free" cells that have their own location stored. They can be printed using some special methods which add stack cells to a "pile". There are two piles: under and over. Over allows you to stack cells on top of the main cells. Under allows you to stack cells below the main cells. Note that the under cells are still drawn above (in front of) the background rectangle. Note also that the backgrounds of stack cells are completely ignored. Since they have their own location, scrolling does not affect stack cells. Entire piles can be removed at once but piles are not removed when clearing the screen.

"Clearing the screen" is resetting every cell in the screen. This most importantly includes setting the cell values to zero but also sets its colours to the colours in the current print properties although you can specify specific colours to override the print properties.

"Filling the screen" is very similar to clearing the screen except that it sets every cell in the screen to match the cell that you provide. This allows you to fill the screen with any cell value as well as with any cell attributes.

Parts (or all) of the screen's contents can be copied into a buffer. Multiple buffers can be stored at once. These buffers can then be "pasted" back onto the screen, replacing the cells that they cover. They are pasted starting at the top-left corner of the screen (0, 0) by default but can be pasted elsewhere by providing an offset (which can even be negative). Buffers can even be pasted into stack piles; this creates a number of stack cells in the chosen pile that match the buffer and the locations they should be.

"Reading" is the ability to retrieve information from the cell values. This can be used to get strings from text displayed on the screen. Reading is done very similarly to printing and also uses the two print properties (cursor printing and direct printing).

"Colour commands" are ways of specifying colours based on some other information. They can be stored instead of almost any colour as a colour ID can also hold colour commands. Colour commands can be "opposite" that will just use the colour specified by the opposite colour (foreground is opposite of background), "invert" that will invert the opposite colour (e.g. FFA020 inverted is 005FDF), "contrast" that will choose fully black or fully white to be in contrast to the opposite colour.

"Cursor commands" are ways of specifying tasks for the cursor. Tasks include moving left, right, up or down; moving to the beginning of the row below; moving to the next or previous tab space and moving to the beginning or end of the row or entire screen. Cursor commands can also be mapped to a character so that certain characters inside a string can trigger cursor tasks.

### Types
_...to be completed..._

### Stream
The main method of printing and reading with Console Screen is to use the stream design, using the insertion and extraction operators (<< and >>) directly on the Console Screen object itself.

Note: cs is the Console Screen object and Cs is the Console Screen class name.

#### Printing
Multiple prints can be linked/streamed together like so:
```C++
cs << Cs::Location(8, 5) << Cs::ColorPair(9, 0) << "Some" << Cs::Down(2) << Cs::Fg(10) << "text.";
```
This moves the current print position to (8, 5), changes the foreground colour to palette colour 9 and the background colour to palette colour 0, prints "Some", moves the print position down two rows, changes the foreground colour to palette colour 10 and then finally prints "text.".

- `cs << "STR";`  
prints the string, STR, taking into account all character mapping, including mapped cursor commands. This allows cursor control inside the string. For example, "This row has ended.\n" could move the print position to a new line if '\n' is mapped to Cs::CursorCommand::Newline.

- `<< Cs::Location(x, y)`  
moves the current print location to the specified Location.

- `<< Cs::Offset(x, y)`
moves the current print location by the specified Offset. Note that x and/or y can be positive or negative.

- `<< Cs::Direct::Begin`  
- `<< Cs::Begin`  
begins a session of direct printing. This creates a temporary set of print properties for use during direct printing and remain the current print properties until the session ends.

- `<< Cs::Direct::End`  
- `<< Cs::End`  
ends a session of direct printing. The print properties return to their previous state before direct printing began.

- `<< Cs::ColorType::Foreground`  
- `<< Cs::ColorType::Background`  
- `<< Cs::Foreground`  
- `<< Cs::Background`  
sets which colour will be altered by any following colour changes (see Cs::Color() below).

- `<< Cs::Color(10)`  
changes the colour of the current ColorType (see Cs::ColorType:: above). For example, Cs::Foreground followed by cs::Color(10) will set the foreground colour of the current print properties to palette ID 10.

- `<< Cs::Fg(11)`  
changes the foreground colour of the current print properties to palette ID 11 regardless of the current ColorType.

- `<< Cs::Bg(2)`  
changes the background color of the current print properties to palette ID 2 regardless of the current ColorType.

- `<< Cs::ColorPair(10, 1)`  
changes both foreground and background colours of the current print properties at once.

- `<< Cs::Wipe(5)`  
prints a string of 5 spaces. Can be used to clear a specific part of text or for manipulating many cells' attributes without provided a string of that length.

- `<< Cs::Left(3)`  
- `<< Cs::Right(3)`  
- `<< Cs::Up(3)`  
- `<< Cs::Down(3)`  
moves the current print properties location 3 cells to the left, right, upwards or downwards.

- `<< sf::Color::Red`
changes the current ColorType colour to either the closest matching palette colour or to the palette colour after it is added. The effect of this is determined by the action flag, AddNewColorToPalette.

- `<< Cs::StretchType::None`  
- `<< Cs::StretchType::Top`  
- `<< Cs::StretchType::Bottom`  
- `<< Cs::StretchType::Both`  
changes the stretch value of the current print properties to match. "None" means no stretching, "Top" means stretch the top half to fill the cell and "Bottom" means stretch the bottom half to fill the cell. "Both" is special and cause printing to print as if "Top" was chosen but also print the same string on the row below (if there is one) as if "Bottom" was chosen. For this reason, a cell should never be set to "Both"; it should only be used for printing.

- `<< Cs::Affect::None`  
- `<< (Cs::Affect::Value | Cs::Affect::FgColor)`  
- `<< Cs::Affect::Print`  
- `<< Cs::Affect::All`  
alters which parts of the cell are affected by any printing that follows. Multiple values can be "orred" together. Possible values for the parts are: Value (cell value), FgColor (foreground Color), BgColor (background Color), Stretch (StretchType - see above), Inverse (inverse attribute flag), Bright (bright attribute flag), FlipX (flip horizontally attribute flag) and FlipY (flip vertically attribute flag). Other values are predefined combinations of these parts: None (no parts), All (all parts), Print (Value, FgColor and Stretch), Default (Print and BgColor), Attribs (Inverse, Bright, FlipX and FlipY - the attribute flags), Paint (FgColor and BgColor - for colouring cells without affecting anything else including their values).

- `<< Cs::CellAttributes(Cs::Affect::Inverse | Cs::Affect::FlipX)`  
- `<< Cs::CellAttributes()`  
- `<< Cs::CellAttributes(false, true, false, false)`  
changes all of the cell attribute flags in the current print properties (the ones that will be used when printing) to match the cell attributes you pass as a parameter. The parameter can be a single value representing which attributes are set, which can be found by "orring" Cs::Affect values together (see above), can be omitted to use default attribute flags (all off/false except bright) or all flags can be specified directly using multiple bool parameters. The order is: inverse, bright, flip x and flip y. Note that this overwrites all of the attribute flags in the current print properties.

- `<< Cs::CursorCommand::Newline`  
- `<< Cs::CursorCommand::Backspace`  
- `<< Cs::CursorCommand::Tab`  
performs the specified cursor command task. Possible values are: None (does nothing); Newline (moves the print location to the beginning of the row below the current location - note that only cursor printing can cause automatic scrolling); Tab (moves print location to next tab space); TabReverse (move print location to previous tab space); Left, Right, Up and Down (moves print location in that direction by one cell); HomeLine (moves to beginning of current row), EndLine (moves to end of current row), Home (moves to top-left cell), End (moves to bottom-right cell), Delete (clears the cell value at current print location), Backspace (moves the print location left by one cell and clears the cell value at that the new location). Delete and Backspace affect cell contents; Delete only affects cell contents (it doesn't change the print location). Note that the cursor command affects the current print properties, which is not necessarily the cursor print properties; it can be direct print properties.

#### Reading
Only one read can be performed per "stream" but multiple settings can be linked/streamed together like so:
```C++
std::string readText;
cs >> Cs::Location(8, 5) >> Cs::Right(4) >> Cs::Down(2) >> 5 >> readText;
```
This moves the current print position to (8, 5), moves the print position right by four columns, moves the print position down two rows, sets the length of the string to read to 5 and then finally reads those five characters. If this is performed immediately after the printing streaming example above, the result of this read would be "text.".
Note that reading can affect some of the print properties used by printing, such as location.

- `>> 8`  
sets the length of the string to read. Can be any unsigned integer.

- `>> stringVariable`  
reads the string of length previously set (see above) into stringVariable, replacing any string already there.

- `>> Cs::Location(x, y)`  
moves the current read location to the specified Location. Print location is used for reading so moving the read location is identical to moving the print location.

- `>> Cs::Offset(x, y)`
moves the current read location by the specified Offset. Note that x and/or y can be positive or negative. Moving the read location is identical to moving the print location.

- `>> Cs::Direct::Begin`  
- `>> Cs::Begin`  
begins a session of direct reading. Note that direct reading is identical to direct printing so this creates a temporary set of print properties in the same way that beginning a session of direct printing does. These remain the current print properties until the (print or read) session ends.

- `>> Cs::Direct::End`  
- `>> Cs::End`  
ends a session of direct reading. The print properties return to their previous state before direct printing or reading began.

- `>> Cs::Left(3)`  
- `>> Cs::Right(3)`  
- `>> Cs::Up(3)`  
- `>> Cs::Down(3)`  
moves the current read location 3 cells to the left, right, upwards or downwards. Note that this also affects the print location.

- `>> Cs::CursorCommand::Newline`  
- `>> Cs::CursorCommand::Backspace`  
- `>> Cs::CursorCommand::Tab`  
performs the specified cursor command task. Possible values are: None (does nothing); Newline (moves the read location to the beginning of the row below the current location - note that only cursor printing can cause automatic scrolling); Tab (moves read location to next tab space); TabReverse (move read location to previous tab space); Left, Right, Up and Down (moves read location in that direction by one cell); HomeLine (moves to beginning of current row), EndLine (moves to end of current row), Home (moves to top-left cell), End (moves to bottom-right cell), Delete (clears the cell value at current read location), Backspace (moves the read location left by one cell and clears the cell value at that the new location). Delete and Backspace affect cell contents, even though it may be considered reading; Delete only affects cell contents (it doesn't change the read location). Read location is a synonym for print location. Note that the cursor command affects the current print properties, which is not necessarily the cursor print properties; it can be direct print properties.

### Setup
- `setMode(sf::Vector2u)`  
takes an [sf::Vector2u] that represents the mode, which is the number of cells used to fit the screen. The mode can be provided in the constructor (see above in declaration) but can also be used here to change the mode at any time.

### Texture Setup
- `setTexture(sf::Texture)`  
takes an [sf::Texture] and stores a pointer to it. This means that the texture should exist (at its current memory position) as long as Console Screen requires it. This texture can be changed whenever you like and should be reset if the current texture is moved in memory. You can also use this method to nullify the texture by omitting the parameter.

- `setTextureTileSize(sf::Vector2u)`  
takes an [sf::Vector2u] that specifies the size of each tile (the section of texture to be shown in each cell).

- `setTextureOffset(sf::Vector2u)`  
takes an [sf::Vector2u] that specifies the offset to use inside the texture for that actual texture rectangles.

- `setNumberOfTextureTilesPerRow(unsigned int)`  
takes an unsigned int that informs Console Screen how many texture tiles there are per row in the texture.

### Switches
These methods enable or disable the switch depending on the value of the bool. The descriptions here are for when the switches are enabled.  

- `setThrowExceptions(bool)`  
throws exceptions on errors/mis-use.

- `setUpdateAutomatically(bool)`  
updates automatically (and dynamically) whenever anything changes otherwise a manual update() call is required. Note that updates cannot be performed automatically if the cell is manipulated directly.

- `setShowCursor(bool)`  
shows the cursor.

- `setShowBackground(bool)`  
shows the cells' backgrounds.

- `setScrollAutomatically(bool)`  
scrolls the screen upwards once if the cursor runs out of cells while printing or when moving the cursor using a cursor command methods.

- `setWrapOnManualScroll(bool)`  
wraps the contents to the opposite side when scrolling manually.

- `setInvertCursor(bool)`  
instructs the cell in which the cursor resides to swap its main and background colours.

- `setUseCursorColor(bool)`  
displays the cursor using its own colour otherwise it uses the colour from the cell in which it resides.

- `setAddNewColorToPalette(bool)`  
adds an [sf::Color] to the palette when it is added to print stream, which also sets the current ColorType Color to the palette colour just added. If this is set to false, the palette colour is the closest matching colour.

### Visual Representation
- `update()`  
updates the visual representation of the Console Screen from its current state. Usually not required if Update Automatically switch is enabled (see above).

- `setSize(sf::Vector2f)`  
sets the size of the Console Screen.

### Global
- `clear(Color backgroundColor)`  
clears all the cells (sets their values to zero) with the background colour specified. If no parameter is provided, the current background colour stored in the main/cursor print properties is used.

- `clear(ColorCommand)`  
clears all the cells with the background colour determined by a colour command.

- `clear(ColorPair)`  
clears all the cells with the ColorPair specified.

- `fill(Cell)`  
fills all the cells with cell provided).

- `crash()`  
randomises all values and colours of all cells to create a crash-like screen.

### Print Properties
- `resetPrintProperties(PrintType)`  
resets to the default properties one of the two sets of print properties. The PrintType is an enum class that can be Cursor (to reset the properties for cursor printing), Direct (to reset the properties for direct printing) or Current (the default, which resets the properties of whichever print properties are currently in use).

### Print methods
These methods print to the screen in the same way the streaming a string does (in fact, streaming a string uses the Print(string) method itself).  
Note that the other methods work slightly different.  
Using these methods can allow a single character to be printed whereas streaming doesn't allow characters unless they're first converted to a string.  
All characters are mapped accordingly.

- `print(char)`
prints the character at the current print properties location, using the current print properties' "affect" setup, and moves the print location to the right by one (it will move to the next line if it passes the last column).

- `print(std::string)`  
prints the string at the current print properties location, using the current print properties' "affect" setup, and moves the print location to the cell after the final character. Each character is printed to the right of the previous one, continuing on the next line if the last column has been used. Note that this is identical to `<< std::string`.

- `print(Location, char)`  
prints the character at the specified location, using the current print properties' "affect" setup. The print properties - including the location - are not affected. This is not the most effecient method as it copies entire sets of print properties multiple times.

- `print(Location, std::string)`  
prints the string at the specified location, using the current print properties' "affect" setup. The print properties - including the location - are not affected. This is not the most effecient method as it copies entire sets of print properties multiple times.

### Read methods
These methods print to the screen in the same way the streaming a string does. As opposed to the print methods, which are called by the stream printing, the read methods are provided for simplicity and internally call the stream reading.  

- `read()`
returns an std::string by reading the string starting at the current read/print properties location, using the current read length, following the same newline-when-end-of-column-is-reached method as printing and moves the read/print location to the cell to the right of the final character.

- `read(unsigned int length)`  
returns an std::string by reading the string starting at the current read/print properties location, using the specified length, following the same newline-when-end-of-column-is-reached method as printing and moves the read/print location to the cell to the right of the final character.

- `read(Location)`  
returns an std::string by reading the string starting at the specified location, using the current read length, following the same newline-when-end-of-column-is-reached method as printing and moves the read/print location to the cell to the right of the final character.

- `print(Location, unsigned int length)`  
returns an std::string by reading the string starting at the specified location, using the specified length, following the same newline-when-end-of-column-is-reached method as printing and moves the read/print location to the cell to the right of the final character.

### Cursor
- `setCursor(int cellValue)`  
sets the cell value to use for the visual representation of the cursor.

- `setCursor(char, bool)`  
sets the cell value for the cursor from the char specified, mapping the character if the bool is true, which it is by default.

- `setCursorColor(Color)`  
sets the Color (palette ID) to use for the cursor.

- `setCursorTab(unsigned int)`  
sets the tab size to the specified unsigned int.

### Cells
- `clearCellAt(sf::Vector2u location)`  
clears the cell (sets its value to zero, sets its colours to the current colours) at the given cell location.

- `setCellAt(sf::Vector2u location, Cell)`  
sets the cell at the location to the provided cell (of type Cs::Cell). This cell contains all of the information for a single cell.

- `setValueAt(sf::Vector2u location, unsigned int)`  
sets the cell's value at the location to the provided unsigned int.

- `setForegroundColorAt(sf::Vector2u location, Color)`  
sets the cell's foreground colour at the location.

- `setBackgroundColorAt(sf::Vector2u location, Color)`  
sets the cell's background colour at the location.

- `setColorsAt(sf::Vector2u location, Color color, Color backgroundColor)`  
sets both of the cell's colours at the location.

- `setStretchAt(sf::Vector2u location, StretchType)`  
sets the cell's StretchType value at the location.

- `setAttributesAt(sf::Vector2u location, CellAttributes)`  
sets the cell's attributes at the location.

- `setAttributesAt(sf::Vector2u location, Affect)`  
sets the cell's attributes at the location to match the affect "mask".

- `setAttributesToAt(sf::Vector2u location, bool attributeValue, Affect)`  
sets the cell's attributes at the location to the attributeValue provided. The attributes that are affected are selected with Affect.

### Buffers
Buffers (or "clipboards") store rectangular regions of cells - up to the entire screen size (mode), which is the default if the rectangular region is not specified. They can be used to copy small parts of text or even capture a screenshot!

- `copy(selectionRectangle)`  
copies the cells in the selection ([sf::IntRect]) to a new buffer. If selectionRectangle is omitted, the entire screen is copied.

- `paste(offset)`  
pastes the buffer onto the screen offset by the specified offset ([sf::Vector2i]), which can have negative values. If offset is omitted, offset becomes (0, 0), which means that the top-left of the buffer is pasted at the top-left of the screen.

- `removeBuffer()`  
removes the most recently added buffer. See copy() above.

- `copy(index, selectionRectangle)`  
as copy() above but instead of creating a new buffer, it copies into (replaces) an already existing buffer specifed by the buffer **index**. The selectionRectangle can also be omitted here.

- `paste(index, offset)`  
as paste() above but instead of pasting the most recently added buffer, it pastes from the buffer specified by the buffer **index**. The offset can also be omitted here.

- `removeBuffer(index)`  
removes the buffer specified by the buffer **index**.

- `removeAllBuffers()`  
removes all stored buffers.

_...to be completed..._

### Manual Scrolling
If amount is provided, the screen is scrolled that many times, otherwise it is only scrolled once.
If the Wrap On Manual Scroll switch is enabled, the cells "pushed off the edge" appear on the opposite side, otherwise the new cells are cleared.

- `scrollUp(unsigned int amount)`  
scrolls the screen up (all cells are moved upwards).

- `scrollDown(unsigned int amount)`  
scrolls the screen down (all cells are moved downwards).

- `scrollRight(unsigned int amount)`  
scrolls the screen right (all cells are moved to the right).

- `scrollLeft(unsigned int amount)`  
scrolls the screen left (all cells are moved to the left).










[swalias]: https://github.com/Hapaxia/SelbaWard/wiki/Setup#namespace
[changelog]: https://github.com/Hapaxia/SelbaWard/blob/master/changelogs/ConsoleScreen.md
[SFML]: http://www.sfml-dev.org
[sf::Drawable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Drawable.php
[sf::Transformable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Transformable.php
[sf::RenderWindow]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1RenderWindow.php
[sf::Texture]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Texture.php
[sf::Vector2f]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Vector2.php
[sf::Vector2u]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Vector2.php
[sf::Vector2i]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Vector2.php
[sf::Color]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Color.php
[sf::IntRect]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Rect.php
[sf::Rect]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Rect.php

<sub>(ConsoleScreen v2.0)</sub>
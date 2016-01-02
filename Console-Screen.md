# Introduction
A class to draw a console screen.
The object can be used in a similar fashion to console programming. e.g. moving a cursor around, changing foreground and background colours, "printing" strings, scrolling, and accessing colours and cell values (the 'character' at that position) separately.

This class is a particularly complex one so this page may grow if more information is required, especially as the class grows (more features are coming!)

# Usage

## Declaration
`sw::ConsoleScreen consoleScreen;`  
creates a Console Screen with the default grid size (cell layout)

`sw::ConsoleScreen consoleScreen(sf::Vector2u);`  
creates a Console Screen with grid size (cell layout) determined by the given [sf::Vector2u]

## Drawing
This class inherits from [sf::Drawable] so it is drawn in the same way as all SFML drawables:  
`window.draw(consoleScreen);`  
where **window** is an [sf::RenderWindow].

## Transformations
This class inherits from [sf::Transformable] so it has all the usual SFML transformations available.

## Manipulation

### Description
Console Screen works similarly to a tile map in that it holds values for each cell (tile) and displays a specific part of a texture based on that value. Console Screen is a specialised version that allows strings to update multiple cells at once.

"Printing" is the act of changing the cells based on a character or a string.
It stores a cursor (position and colour) as well as foreground and background colours that are used for future printing. All of these things can be overridden temporarily which printing.

Console Screen also provides convenient methods of scrolling the cells. That is, moving them all in the same direction. All four axis directions are available and can be scrolled any number of times. Console Screen can also automatically "wrap" the contents of the cells scrolled out of range to appear on the opposite side instead of just clearing them.

### Setup
- `create(sf::Vector2u)`  
takes an [sf::Vector2u] that represents the grid size - the number of cells. This value can also be provided in the constructor (see above in declaration) but can also be used to change the cells at any time.

- `setTexture(sf::Texture)`  
takes an [sf::Texture] and stores a pointer to it. This means that the texture should exist (at its current memory position) as long as Console Screen requires it. This texture can be changed whenever you like and should be reset if the current texture is moved in memory. You can also use this method to set the texture to a null pointer (nullptr or NULL)

- `setTextureTileSize(sf::Vector2u)`  
takes an [sf::Vector2u] that specifies the size of each tile (the section of texture to be shown in each cell)

- `setNumberOfTextureTilesPerRow(unsigned int)`  
takes an unsigned int that informs Console Screen how many texture tiles there are per row in the texture

### Switches
These methods enable or disable the switch depending on the value of the bool. If the bool is omitted, it defaults to true. The descriptions here are for when the switches are enabled

- `setExceptionsEnabled(bool)`  
throws exceptions on errors/mis-use

- `setAutomaticUpdateEnabled(bool)`  
updates automatically (and dynamically) whenever anything changes otherwise a manual update() call is required

- `setShowCursorEnabled(bool)`  
shows the cursor

- `setShowBackgroundEnabled(bool)`  
shows the cells' backgrounds

- `setScrollEnabled(bool)`  
scrolls the screen upwards once if the cursor runs out of cells while printing or when moving the cursor using the cursorDown or cursorRight methods.

- `setWrapOnManualScrollEnabled(bool)`  
wraps the contents to the opposite side when scrolling manually

### Visual Representation
- `update()`  
updates the visual representation of the Console Screen from its current state. Not required if Automatic Update switch is enabled (see above)

- `setSize(sf::Vector2f)`  
sets the size of the Console Screen

- `setRadius(float)`  
sets the radius of the circular frame of the Pie Chart (see setSize above). This effectively sets the length of each slice (at scale 1)

- `setDiameter(float)`  
sets the diameter of the circular frame of the Pie Chart (see setSize above)

### Global
- `clear()`  
clears all the cells (sets their values to zero) with the current colours

- `clear(sf::Color)`  
clears all the cells (sets their values to zero) with the current foreground colour and the specified [sf::Color] as the new background colours

- `crash()`  
randomises all values and colours of all cells to create a crash-like screen

### Current Colours
All colours are of type [sf::Color]

- `setColor(sf::Color)`  
sets the current colour (foreground colour/colour of the texture)

- `setBackgroundColor(sf::Color)`  
sets the current background colour

- `setColorCursorColor(sf::Color)`  
sets the current cursor colour (the cursor is shown in this colour regardless of the colour in its cell)

- `setColors(sf::Color color, sf::Color backgroundColor [, sf::Color cursorColor])`  
sets the current colours of the main colour (foreground colour/colour of the texture), the background colour, and (optionally) the cursor colour

### Cursor
If distance is provided, the cursor is moved that many times, otherwise it is only moved by one cell

- `cursorLeft(unsigned int distance)`  
moves the cursor left

- `cursorRight(unsigned int distance)`  
moves the cursor right

- `cursorDown(unsigned int distance)`  
moves the cursor down

- `cursorUp(unsigned int distance)`  
moves the cursor up

### Printing
If overwriteColor is true, the destination cell's colour is changed to the current colour.  
If overwriteBackgroundColor is true, the destination cell's background colour is changed to the current background colour.
If one or both are omitted, the omitted are treated as true.

#### Using The Cursor
Cursor is moved the cell directly after (to the right) of the final cell that is printed

- `printChar(unsigned char character, bool overwriteColor, bool overwriteBackgroundColor)`  
"prints" character at the cursor position

- `print(std::string, bool overwriteColor, bool overwriteBackgroundColor)`  
prints the entire string, starting from the cursor position. If the right-hand side of the screen is reached, printing will continue from the beginning of the next row down

- `printLine(std::string, bool overwriteColor, bool overwriteBackgroundColor)`  
identical to "print()" above but also calls nextline() (see below)

- `nextline()`  
moves the cursor to the beginning of the next row down

#### Directly
The location parameter is a [sf::Vector2u] representing the cell to print into (or starting cell in the case of printAt)

- `printCharAt(sf::Vector2u location, unsigned char character, bool overwriteColor, bool overwriteBackgroundColor)`  
prints the character at the specified location. Does not affect the cursor

- `printCharAt(sf::Vector2u location, unsigned char character, sf::Color color, bool overwriteBackgroundColor)`  
prints the character at the specified location with the specified colour. Does not affect the cursor

- `printCharAt(sf::Vector2u location, unsigned char character, bool overwriteColor, bool overwriteBackgroundColor)`  
prints the character at the specified location with the specified colour and background colour. Does not affect the cursor

- `printAt(sf::Vector2u location, std::string string, bool overwriteColor, bool overwriteBackgroundColor)`  
prints the string starting from the specified location. Does not affect the cursor

- `printAt(sf::Vector2u location, std::string string, sf::Color color, bool overwriteBackgroundColor)`  
prints the string starting from the specified location with the specified colour. Does not affect the cursor

- `printAt(sf::Vector2u location, std::string string, bool overwriteColor, bool overwriteBackgroundColor)`  
prints the string starting from the specified location with the specified colour and background colour. Does not affect the cursor

### Cells
The location parameter is a [sf::Vector2u] representing the cell to modify

- `clearCellAt(sf::Vector2u location)`  
clears the cell (sets its value to zero, sets its colours to the current colours) at the given cell location

- `setCellAt(sf::Vector2u location, Cell cell)`  
sets the cell at the location to the provided cell (of type ConsoleScreen::Cell). This cell contains all of the information for a single cell

- `setValueAt(sf::Vector2u location, unsigned int value)`  
sets the cell's value at the location to the provided unsigned int value

- `setColorsAt(sf::Vector2u location, sf::Color color, sf::Color backgroundColor)`  
sets both of the cell's colours at the location

- `setColorAt(sf::Vector2u location, sf::Color color)`  
sets the cell's colour (main/foreground) at the location

### Manual Scrolling
If amount is provided, the screen is scrolled that many times, otherwise it is only scrolled once
If the Wrap On Manual Scroll switch is enabled, the cells "pushed off the edge" appear on the opposite side, otherwise the new cells are cleared

- `scrollUp(unsigned int amount)`  
scrolls the screen up (all cells are moved upwards)

- `scrollDown(unsigned int amount)`  
scrolls the screen down (all cells are moved downwards)

- `scrollRight(unsigned int amount)`  
scrolls the screen right (all cells are moved to the right)

- `scrollLeft(unsigned int amount)`  
scrolls the screen left (all cells are moved to the left)

### Direct manipulation
Similar to cell manipulation above, but takes a cell index rather than a cell location

- `poke(unsigned int index, Cell cell)`  
changes the cell at index to the new cell

- `poke(unsigned int index, unsigned int value)`  
changes the value of the cell at index

- `poke(unsigned int index, sf::Color color)`  
changes the colour of the cell at index

- `poke(unsigned int index, sf::Color color, sf::Color backgroundColor)`  
changes the colours (main/foreground colour and background colour) of the cell at index

## Information
### Setup
- `getNumberOfCells()`  
returns an [sf::Vector2u] of the size of the grid (number of cells in each dimension)

- `getTotalNumberOfCells()`  
returns an unsigned int of the total number of cells in the grid. This is equivalent to getNumberOfCells().x * getNumberOfCells().y

- `getNumberOfTilesInTexture()`  
returns an [sf::Vector2u] of the number of tiles that are usable in the texture (within the specified "numberOfTextureTilesPerRow" and within the height of the texture)

- `getTotalNumberOfTilesInTexture()`  
return an unsigned int of the total number of usable tiles in the texture. This is equivalent to getNumberOfTilesInTexture().x * getNumberOfTilesInTexture().y

### Switches
A bool is returns representing if that switch is enabled

- `getExceptionsEnabled()`  
- `getAutomaticUpdatesEnabled()`  
- `getShowCursorEnabled()`  
- `getShowBackgroundEnabled()`  
- `getScrollEnabled()`  
- `getWrapOnManulScrollEnabled()`  

### Visual Representation
- `getSize()`  
returns an [sf::Vector2f] of the size of the Console Screen (see setSize above)

- `getLocalBounds()`  
returns an [sf::FloatRect][sf::Rect] that contains the Console Screen _before_ any SFML transformations

- `getGlobalBounds()`  
returns an [sf::FloatRect][sf::Rect] that contains the Console Screen _after_ any SFML transformations

### Current Colours
- `getColor()`  
returns an [sf::Color] of the current colour

- `getBackgroundColor()`  
returns an [sf::Color] of the current background colour

- `getCursorColor()`  
returns an [sf::Color] of the current cursor colour

### Cursor
- `getCursor()`  
returns an [sf::Vector2f] of the current cursor position

### Direct Manipulation
- `peek(unsigned int index)`  
returns a type ConsoleScreen::Cell (the entire cell) from the cell at index

# Simple Example
```c++
#include <SFML/Graphics.hpp>
#include <SelbaWard/ConsoleScreen.hpp>
int main()
{
    sf::RenderWindow window(sf::VideoMode(320, 300), "Console Screen simple example", sf::Style::Default);
    sf::Texture consoleScreenTexture;
    if (!consoleScreenTexture.loadFromFile("resources/Windows Console ASCII.png"))
        return EXIT_FAILURE;
    sw::ConsoleScreen consoleScreen({ 16, 9 });
    consoleScreen.setTexture(consoleScreenTexture);
    consoleScreen.setTextureTileSize({ 8, 12 });
    consoleScreen.setNumberOfTextureTilesPerRow(16);
    consoleScreen.setSize({ 256.f, 216.f }); // scaled x2
    consoleScreen.setOrigin(consoleScreen.getLocalBounds().width / 2.f, consoleScreen.getLocalBounds().height / 2.f);
    consoleScreen.setPosition(sf::Vector2f(window.getSize() / 2u));
    consoleScreen.setRotation(20);
    consoleScreen.crash(); // randomise cells' values and colours
    consoleScreen.printAt({ 5, 2 }, "Selba", sf::Color::Cyan, sf::Color::Blue);
    consoleScreen.printAt({ 6, 3 }, "Ward!", sf::Color::White, sf::Color::Blue);
    consoleScreen.setColors(sf::Color::Green, sf::Color::Black);
    consoleScreen.setCursor({ 3, 5 });
    consoleScreen.print("Console");
    consoleScreen.setCursor({ 7, 6 });
    consoleScreen.print("Screen");
    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }
        window.clear();
        window.draw(consoleScreen);
        window.display();
    }
    return EXIT_SUCCESS;
}
```
The code above displays:  
![Simple Example](http://i.imgur.com/cHFYp9S.png)  
(this will display differently every time as the majority of its cells are randomly generated)

Note: the texture for this example is available, along with more examples, in [the examples folder](https://github.com/Hapaxia/SelbaWard/tree/master/examples), although you can use your own images.













[SFML]: http://www.sfml-dev.org
[sf::Drawable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Drawable.php
[sf::Transformable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Transformable.php
[sf::RenderWindow]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1RenderWindow.php
[sf::Vector2f]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Vector2.php
[sf::Vector2u]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Vector2.php
[sf::Color]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Color.php
[sf::Rect]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Rect.php
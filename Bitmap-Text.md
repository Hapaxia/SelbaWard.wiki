# Introduction
A bitmap text object that displays text using Selba Ward's [[Bitmap Font]].

# Usage

## Declaration
`sw::BitmapText text;`

## Usage
Usage of Bitmap Text is similar to [SFML's text object][sf::Text]: you set which font to use (in this case, it's a Selba Ward Bitmap Font), set its string, colour, scale, and all the other transformations available to standard [SFML transformable] objects (e.g. position, rotation, etc.).
Bitmap Text also allows you to set the text's tracking - the global letter spacing.  
Bitmap Text includes [[Bitmap Font|Bitmap-Font]].

- `setBitmapFont(sw::BitmapFont&)`  
sets which [[bitmap font|Bitmap-Font]] to use. If the parameter is omitted, a font is no longer used (the text no longer displays anything until a font is set).

- `setString(std::string&)`  
sets the string of the text.

- `setColor(sf::Color&)`  
sets the [sf::Color] with which to multiply the font texture (white is the original texture).

- `setScale(sf::Vector2u)`  
`setScale(unsigned int scaleX, unsigned int scaleY)`  
sets the scale of the bitmap text.

- `setScale(unsigned int)`  
sets both x and y scale of the bitmap text identically.

- `setTracking(int)`  
sets the tracking i.e. the global letter spacing. Negative values are also accepted.

- `getColor()`  
returns the current [sf::Color] that is multiplied with the font texture.

- `getTracking()`  
returns a signed integer representing the current tracking.

- `getLocalBounds()`  
returns an [sf::FloatRect] that contains the Bitmap Text* _before_ any SFML transformations.

- `getGlobalBounds()`  
returns an [sf::FloatRect] that contains the Bitmap Text* _after_ any SFML transformations.

\* The bounds are taken from the entire rectangular glyphs, not just the visible parts. This means that transparent parts of glyphs count as a part of that glyph/character and are therefore included in the bounds calculations.

## Exceptions
Bitmap Text does not throw any exceptions itself.

## Displaying
This is a drawable text class and can be drawn similarly to any [SFML drawable]:
`renderTarget.draw(bitmapText);`

# Simple Example
```c++
#include <SFML/Graphics.hpp>
#include <SelbaWard/BitmapText.hpp>
#include <iostream>
int main()
{
    sf::RenderWindow window(sf::VideoMode(250, 40), "Bitmap Font/Bitmap Text simple example");
    sw::BitmapFont font;
    sw::BitmapText text;
    sf::Texture fontTexture;
    if (!fontTexture.loadFromFile("resources/Selba Ward Bitmap Font 0001.png")) // available from https://github.com/Hapaxia/SelbaWard/tree/master/examples/resources
    {
        std::cout << "Could not load font texture." << std::endl;
        return EXIT_FAILURE;
    }
    font.setExternalTexture(fontTexture);
    font.setNumberOfTilesPerRow(16);
    font.setDefaultTextureRect({ 0, 0, 8, 8 });
    text.setBitmapFont(font);
    text.setString("This is a bitmap font.");
    text.setPosition({ 10, 20 });
    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }
        window.clear();
        window.draw(text);
        window.display();
    }
    return EXIT_SUCCESS;
}
```
The code above displays a single string displayed using a [[bitmap font|Bitmap-Font]]:  
![Simple Example](http://i.imgur.com/Er0fpAZ.png)

Note: the texture for this example is available, along with more examples, in [the examples folder](https://github.com/Hapaxia/SelbaWard/tree/master/examples), although you can use your own images.














[SFML]: http://www.sfml-dev.org

[sf::Text]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Text.php
[sf::Color]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Color.php
[sf::FloatRect]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Rect.php
[SFML drawable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Drawable.php
[SFML transformable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Transformable.php
[Selba Ward Setup]: https://github.com/Hapaxia/SelbaWard/wiki/Setup

<sub>(Bitmap Text v1.1)</sub>
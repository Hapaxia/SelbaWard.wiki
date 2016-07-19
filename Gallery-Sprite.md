# Introduction
A sprite class that allows you to store multiple "exhibits" (texture rectangles and anchor points) and change the displayed exhibit at any time. This can be useful to simplify using sprite sheets and can be helpful for animation.

The exhibit can be chosen by direct index (by specifying an exhibit number) or can be offset using addition and subtraction (e.g. +1 is next exhibit).

A bonus method is included that allows you to test if a point is touching/inside the sprite's outline. That is, the actual transformed rectangle of the sprite, not the axis-aligned bounding box.

Another bonus method allows you to specify a target size that will be used to set the sprite's scale so that the current (or any specified) exhibit will be displayed at that size.

# Usage
## Declaration
- `sw::GallerySprite sprite;`  
creates a Gallery Sprite

- `sw::GallerySprite sprite(sf::Texture);`  
creates a Gallery Sprite and sets the texture to use to be the passed [sf::Texture] (see setTexture below)

## Drawing
This class inherits from [sf::Drawable] so it is drawn in the same way as all SFML drawables:  
`window.draw(sprite);`  
where **window** is an [sf::RenderWindow].

## Transformations
This class inherits from [sf::Transformable] so it has all the usual SFML transformations available.

## Manipulation
### Texture
- `setTexture(sf::Texture)`  
takes an [sf::Texture] and stores a pointer to it. This means that the texture should exist (at its current memory position) as long as Gallery Sprite requires it. This texture can be changed whenever you like and should be reset if the current texture is moved in memory. You can also use this method to nullify the texture by omitting the parameter.

### Exhibits
Exhibits are parts of a texture with an attached anchor. An exhibit is offset so that its anchor is at (0, 0) therefore anchors can be useful for aligning exhibits amongst other things.

Exhibits added range from exhibit number 1 to exhibit number 'number of exhibits'. That is, the exhibition number (for custom added exhibitions) starts at 1, not 0. However, the exhibit number zero can still be used; it always specifies the entire texture with a zeroed anchor. Therefore, any 'setting' methods cannot specify exhibit number zero as it cannot be modified. An attempt to use modify exhibit number zero will result in undefined behaviour.

sw::GallerySprite::Exhibit (hereafter shortened to just Exhibit) has two members: rectangle, which is the texture rectangle ([sf::IntRect]) of the exhibit in the texture, and anchor, which is the exhibit's anchor ([sf::Vector2f]). The anchor is specified as an offset from the exhibit's top-left corner.

- `addExhibit(Exhibit exhibit)`  
adds an exhibit to the gallery. Also returns the exhibit number. Note that specifying only an [sf::FloatRect] here would implicitly create an exhibit with that rectangle and a zero anchor.

- `setExhibit(unsigned int exhibitNumber, Exhibit exhibit)`  
changes the exhibit specified by exhibitNumber to the supplied exhibit.

- `setRect(unsigned int exhibitNumber, sf::IntRect rect)`  
changes just the texture rectangle of the exhibit specified by exhibitNumber to the supplied rectangle ([sf::IntRect]).

- `setAnchor(unsigned int exhibitNumber, sf::Vector2f anchor)`  
changes just the anchor of the exhibit specified by exhibitNumber to the supplied anchor ([sf::Vector2f]).

### Visual Representation
Gallery Sprite updates automatically whenever something is modified.

- `setColor()`  
sets the colour of the Gallery Sprite. This colour, as with a standard [sf::Sprite], is 'multiplied' with the texture. Note that if no texture exists, this becomes the colour of the resulting rectangle.

- `setScaleFromTargetSize(sf::Vector2f targetSize, unsigned int exhibitNumber)`  
sets the scale of the Gallery Sprite so that the exhibit specified by exhibitNumber would be displayed at the targetSize. If exhibitNumber is omitted, the current exhibit is used).

### Main
- `set(unsigned int exhibitNumber)`  
sets the current exhibit to the exhibit specified by exhibitNumber

### Offset Operators
Gallery Sprite overloads some operators to simplify changing exhibits. Note that no bounds checking is performed and using an exhibit number that does not exist results in undefined behaviour.

Only the operators shown here have been overloaded.

- `++sprite`  
increases the exhibit number by one. Also returns itself so that it can be used in an expression e.g `++sprite.getExhibit();`. Note that only the prefix form is available.

- `--sprite`  
decreases the exhibit number by one. Also returns itself so that it can be used in an expression e.g `--sprite.getExhibit();`. Note that only the prefix form is available.

- `sprite += 5`  
increases the exhibit number by the number added to it.

- `sprite -= 5`  
decreases the exhibit number by the number subtracted from it.

## Information
### Texture
- `getTexture()`  
returns an const reference to the [sf::Texture] used by the Gallery Sprite.

### Exhibits
- `getExhibit(unsigned int exhibitNumber)`  
returns the Exhibit (sw::GallerySprite::Exhibit) specified by exhibitNumber. If exhibitNumber is omitted, exhibit zero is returned. Note that this is a copy of the stored exhibit.

- `getRect(unsigned int exhibitNumber)`  
returns the texture rectangle ([sf::IntRect]) of the exhibit specified by exhibitNumber. If exhibitNumber is omitted, exhibit zero is used. Note that this is a copy of the stored rectangle.

- `getAnchor(unsigned int exhibitNumber)`  
returns the anchor ([sf::Vector2f]) of the exhibit specified by exhibitNumber. If exhibitNumber is omitted, exhibit zero is used. Note that this is a copy of the stored anchor.

### Visual Representation
- `getColor()`  
returns an [sf::Color] representing the colour of the Gallery Sprite.

- `getSize(unsigned int exhibitNumber)`  
returns an [sf::Vector2f] representing the size of the exhibit specified by exhibitNumber (exhibit number zero being the entire texture). If exhibitNumber is omitted, the current exhibit is used.

### Main
- `get()`  
returns an unsigned int representing the number of the current exhibit

- `getNumberOfExhibits()`  
returns an unsigned int representing the number of exhibits available. Note that exhibit number zero is not included.

### Boundaries
- `getLocalBounds()`  
returns an [sf::FloatRect] that contains the Gallery Sprite _before_ any SFML transformations

- `getGlobalBounds()`  
returns an [sf::FloatRect] that contains the Gallery Sprite _after_ any SFML transformations

- `contains(sf::Vector2f point)`  
returns a bool representing if the point ([sf::Vector2f]) is inside the sprite outline. Note that this is the actual transformed rectangle of the sprite, not the axis-aligned bounding box.

# Simple Example
```c++
#include <SFML/Graphics.hpp>
#include <SelbaWard/GallerySprite.hpp>
int main()
{
    sf::RenderWindow window(sf::VideoMode(150, 100), "Gallery Sprite simple example");
    sf::Texture texture;
    if (!texture.loadFromFile("resources/Simple Tileset.png"))
        return EXIT_FAILURE;
    sw::GallerySprite sprite(texture); // create Gallery Sprite that uses 'texture'
    sprite.addExhibit({ { 0, 0, 32, 32 } }); // add exhibit (number 1) representing top-left tile
    sprite.addExhibit({ { 32, 0, 32, 32 } }); // add exhibit (number 2) representing top-right tile
    sprite.addExhibit({ { 0, 32, 32, 32 } }); // add exhibit (number 3) representing bottom-left tile
    sprite.addExhibit({ { 32, 32, 32, 32 } }); // add exhibit (number 4) representing bottom-right tile
    sf::Clock clock;
    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }
        sprite.set(clock.getElapsedTime().asMilliseconds() / 250 % 5); // sets exhibit based on clock, which cycles through exhibits
        window.clear();
        window.draw(sprite);
        window.display();
    }
    return EXIT_SUCCESS;
}
```
The code above displays cycles through all the exhibits, one per 250ms (quarter of a second). There are five exhibits to show here because exhibit zero is always the entire texture.

Note: the texture for this example is available, along with more examples, in [the examples folder](https://github.com/Hapaxia/SelbaWard/tree/master/examples), although you can use your own images.























[SFML]: http://www.sfml-dev.org
[sf::Drawable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Drawable.php
[sf::Transformable]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Transformable.php
[sf::RenderWindow]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1RenderWindow.php
[sf::Texture]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Texture.php
[sf::Vector2f]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Vector2.php
[sf::Color]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Color.php
[sf::IntRect]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Rect.php
[sf::FloatRect]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Rect.php
[sf::Sprite]: http://www.sfml-dev.org/documentation/2.3/classsf_1_1Sprite.php

<sub>(GallerySprite v1.0)</sub>
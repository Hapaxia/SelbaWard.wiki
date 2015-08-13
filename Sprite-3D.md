# Introduction
A replacement for the standard [SFML] sprite, which includes the same functionality, with the added ability to rotate around all three axes for a full 3D effect.

# Usage

## Familiarity
This class is designed to be able to replace a standard [SFML] sprite with no changes to the code. This means that you can change from sf::Sprite to sw::Sprite3d and continue as normal.

The base usage based on sf::Sprite is not listed here. For more information on using sf::Sprite, please read [the official tutorial][sf::Sprite tutorial] and [the official documentation][sf::Sprite].

## Declaration
sprite with no texture and size of 0x0:  
`sw::Sprite3d sprite;`

sprite with [texture][sf::Texture]  
`sw::Sprite3d sprite(texture);`

sprite with [texture][sf::Texture] and [texture rectangle][sf::Rect]  
`sw::Sprite3d sprite(texture, textureRect);`

sprite with a separate front [texture][sf::Texture] and back [texture][sf::Texture]  
`sw::Sprite3d sprite(frontTexture, backTexture);`

sprite with a separate front [texture][sf::Texture] and back [texture][sf::Texture], a [texture rectangle][sf::Rect] and a default back offset of (0, 0) - see next declaration.  
`sw::Sprite3d sprite(frontTexture, textureRect, backTexture);`

sprite with a separate front [texture][sf::Texture] and back [texture][sf::Texture], a [texture rectangle][sf::Rect] and a separate texture [offset][sf::Vector2] for the back.  
`sw::Sprite3d sprite(frontTexture, textureRect, backTexture, backOffset);`

sprite copied from a [standard SFML sprite][sf::Sprite]  
`sw::Sprite3d sprite(standardSprite);`

Note: the texture rectangle defines the part of the texture to use and also base size of the sprite. The 'position' (left, right) of the texture rectangle the offset from the top-left corner. The back offset is used in the same way but cannot be a separate size, which is the reason why the back doesn't have its own texture rectangle.

## Drawing
As with the standard SFML sprite, Sprite 3D can be drawn using the standard drawing method:  
`window.draw(sprite);`  
where **window** is an [sf::RenderWindow].

Sprite 3D also falls victim to the same pitfalls as the standard sprite, such as the [White Square Problem](http://www.sfml-dev.org/tutorials/2.3/graphics-sprite.php#the-white-square-problem).

## Manipulation
Sprite 3D has all the standard SFML transformations (scale, move, setPosition, setColor etc.) and all the standard SFML sprite methods (setTexture(), setTextureRect(), getGlobalBounds() etc.).

setTexture() can also take an addition parameter: `bool resetBackOffset`. This is similar to resetRect but only affects the back texture.

In addition, a large number of new methods are available to manipulate Sprite 3D:

- getSprite()  
returns a [standard SFML sprite][sf::Sprite] formed similarly to itself (ignores all extra features - back textures, 3D rotation etc.)

**Texture**

- setBackTexture(const [sf::Texture]&, bool "resetOffset")  
sets the back texture to use for the back face. resetOffset can be omitted; if it is provided and is true, the back texture offset will be automatically reset to (0, 0)

- getBackTexture()  
returns a const pointer to the [sf::Texture] that is used to display the back face. If no back texture has set, this returns a **nullptr**

- setTextureOffset([sf::Vector2i])  
sets the texture offset position of the main texture (either both sides or only front if separate back is in used)

- getTextureOffset()  
returns an [sf::Vector2f] of only the offset position. This is equivalent to the position of the texture rectangle

- setBackTextureOffset([sf::Vector2i])  
set the texture offset position for the back texture

- getBackTextureOffset()  
return an [sf::Vector2f] of the texture offset of the back texture

- setBackFlipEnabled(bool)  
sets whether or not to correct (flip) the back face. If the bool is omitted, it's assumed to be true

- getBackFlipEnabled()  
returns a bool that is true if back face corrections are enabled (see above)

**Rotation**

- setPitch(float)  
sets the amount of rotation around the x axis ("pitch")

- setYaw(float)  
sets the amount of rotation around the y axis ("yaw")

- setRoll(float)  
sets the amount of rotation around the z axis ("roll"). This is the usual 2D rotation and can also be set by using setRotation(float)

- setRotation([sf::Vector3f])  
sets the amount of rotation around all three axes (x, y and z). Effectively sets pitch, yaw and roll at once

- setRotation3d([sf::Vector3f])  
also sets the amount of rotation around all three axes (see above)

**Mesh**

- setMeshDensity(unsigned int)  
sets how dense the mesh is. This value is the number of points along each side, not including the corners.  
e.g. A mesh that uses 5x5 points has a density of 3

- getMeshDensity()  
returns an unsigned int of the current mesh density

- setSubdivision(unsigned int)  
sets the level of subdivision. This value is how many times each quad of the base mesh (specified by mesh density) is split into four quads.

- getSubdivision()  
return an unsigned int of the current subdivision level

- setDynamicSubdivisionEnabled(bool)
enables dynamic subdivision if the bool is true or omitted. If the bool is false, dynamic subdivision is disabled

- getDynamicSubdivisionEnabled()
returns a bool that is true if dynamic subdivision is enabled



---
(to be completed)








[SFML]: http://www.sfml-dev.org

[sf::Sprite]: http://www.sfml-dev.org/documentation/2.3.1/classsf_1_1Sprite.php
[sf::Texture]: http://www.sfml-dev.org/documentation/2.3.1/classsf_1_1Texture.php
[sf::Rect]: http://www.sfml-dev.org/documentation/2.3.1/classsf_1_1Rect.php
[sf::RenderWindow]: http://www.sfml-dev.org/documentation/2.3.1/classsf_1_1RenderWindow.php

[sf::Vector3f]: http://www.sfml-dev.org/documentation/2.3.1/classsf_1_1Vector3.php
[sf::Vector2f]: http://www.sfml-dev.org/documentation/2.3.1/classsf_1_1Vector2.php
[sf::Vector2i]: http://www.sfml-dev.org/documentation/2.3.1/classsf_1_1Vector2.php


[sf::Sprite tutorial]: http://www.sfml-dev.org/tutorials/2.3/graphics-sprite.php

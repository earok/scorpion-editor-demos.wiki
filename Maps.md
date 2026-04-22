//This page is still a stub and requires extensive work to include all of the settings from the relevant tab

A map (also known as a level) is a gameplay area constructed out of 16x16 pixel tiles.

While they’re typically used to make the actual gameplay, since they’re a lot more flexible than panels they can be used to create animated and dynamic menu systems and title screens.

# Map Event
A map event is a rectangular area that can be used to trigger codeblocks when the player either:
* Enters the area
* Interacts with the area (pressing the fire button)
* Stays within the area
* Leaves the area

Or any combination of the above.

Map Event rectangles can also be flagged as “teleporters” so a player can teleport from one area to another. Teleporting from one level to another is also supported.

# Map Layer
Maps are made out of overlapping layers. Events, Paths and Templates are always placed on an Object Layer, actors (excluding templates) blocks and tiles are always played on a Tile Layer.

Tile layers can be configured to be “foreground”, a foreground layer will typically render over top of actors. Layers can also be included or excluded on a platform-by-platform basis if you wish to include some layers only on certain systems, and different layers on other systems.

All tile layers are “flattened” at compile time down to a single 2D tile layer (with some special tricks for handling foreground tiles). This means that no matter how many layers you have, the time to render each tile remains constant.

# Map Path
A map path is used by a CPU Path actor to move around a predetermined path.

Select an object layer, and use the polygon tool to draw the path on the map. Make sure the start of the path is on the same tile that your actor is placed in.

# Map Template
While actors and blocks are typically added to a Scorpion Engine game through the actor and block tilesets, actors can also be added through the “template” system.

This offers a few advantages, including:
* Being able to position an actor on an exact X/Y pixel coordinate rather than being constrained to multiples of 16 pixels.
* Being able to set the “actor_var” variables.
* Being able to override the actor’s default codeblock events for OnSpawn and OnTimer.

If you’ve opened the automatically generated tiled project file in the Scorpion Engine project folder, you should be able to open the template view on any map in the project. Make sure to have the template layer selected when adding objects.

# Tile
A tile is the building block of levels. They’re static, 16x16 pixels in size and do not visually change - although they can be visually animated, and their properties can be replaced through code blocks or by simply placing a block on the top of them.

Tiles can be placed on a foreground layer in order to obscure actors behind them.

# Tilesets
A tileset contains a link to an image with multiple tiles, as well as the configuration of each of the individual tiles.

Two special tilesets are automatically created and linked to every map in a Scorpion Engine project. One allows you to position the actors on the map, the other allows you to link the blocks on the map.

Typically, a tileset is the first thing created in a Scorpion Engine project - creating a map without a tileset is not possible.

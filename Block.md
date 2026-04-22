//This page is still a stub and requires extensive work to include all of the settings from the relevant tab

A block is a kind of dynamic tile that can be swapped out for any other block at run time, as well as trigger collision events. They’re far more performant than actors, and although they’re not as flexible, they can be used to simulate games like Snake, Tetris or Conway’s Game of Life.

In essence, they bridge the gap between actors and tiles, by being much more performant than the former and much more flexible than the latter.

# Block animations
In order to simulate animations, blocks can be set to turn into other blocks on a constant set timer. They can form a chain, for example if you use blocks to represent a spinning coin, you may want to configure something like the following:

Coin1 -> Coin2 -> Coin3 -> Coin4 -> Coin1

# Block slopes
A slope is a special kind of block. This is useful for creating hills in platformers that resemble games like Sega’s Sonic the Hedgehog, but it can also be useful for creating staircases. The shape of the slope is made out of the shape of the block itself.
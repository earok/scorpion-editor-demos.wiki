In order to keep your Scorpion Engine game running smooth, consider the optimisations below.

# All platforms

## For Actors:
- Turn on "Ghost Thru Walls (Fast)" for all objects that offer the setting that don't need to collide with walls, such as most bullets on shooting games that don't have walls.
- Turn off Projectile unless your object needs to damage an enemy. Bullets that hurt only the player don't need that tickbox since they can be handled with normal actor vs player collisions.
- Turn off Block Collider unless you need to have special effects against Blocks (such as a bullet that can destroy a Block).
- For objects that are destroyed as soon as they leave the screen, set the Recycle mode to Trash and remove all four of the now redundant "on leave screen" events to reduce the overhead of the actor.
- For actors that absolutely need to use an OnTimer every frame, reduce as many lines from these codeblocks as possible.
- Don't use melee attacks if it can be done with a normal collision event.
- If an actor is only 16x16 and doesn't move, consider using a Block instead. Blocks have a far smaller overhead than actors, and have limited capabilities for animation.

## For Animations

- For single frame animations that never automatically go to another frame, such as bullets, set the delay as "0" (infinite). This essentially removes the overhead of the animation engine on that actor.

## For Panels

- If you have a variable connected to an element on a panel, update that variable as infrequently as possible.

# Amiga

## For Animations:

- If the colors of your animation can go into the sprite range, use auto sprite or only sprite. Only sprite forces sprite usage and won't display if no sprites left, auto sprite will degrade to normal blitter objects if no sprites left.
- Consider turning off render clearing (in code) for objects that do not move.
- Consider using maskless rendering for background objects that only overlap a sprite or simple background.
- If you have a maskless rendered object, you can turn off render clearing on a moving object if you insert transparent pixels around the frame in order to "mop up" the trail of pixels.
- Use Foregrounds tiles, Animated tiles and Animated Blocks as little as you can get away with.
- A 17 pixel wide image is twice as slow as a 16 pixel wide image.

## For Project Settings
- Reduce color depth to 16 colors/4bp, this gives the best bang-per-buck. You can still use a 32 color palette with the top 16 colors using sprites.
- Index 0 should always be black (unless absolutely necessary to have it a different color) to reduce the complexity of the copper list.
- Keep the width and height of the screen as small as you can get away with to save on DMA.
- On AGA exclusive games, take advantage of the wider sprite settings in order to have more and larger sprites.

## For Panels
- Use the smallest possible color count. If your main game is a 32 color game, but there's only 4 colors on your panel, set it to 4 color mode with Override Game Palette turned off.

# Mega Drive

## For Animations
- Turn off Streaming as much as you can get away with. Especially for small and frequently used objects like bullets.
- For frequently used enemies, use synchronize cycle in order to reduce the amount of transfers to the VDP (only having one frame of a long walk cycle in memory at a time, for example).

# NeoGeo

- To reduce frame skips on fade in, reduce the number of palettes to the actual number of palettes you're using.

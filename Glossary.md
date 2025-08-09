# Actor

An actor (sometimes called a Game Object or an Entity in other frameworks) is a game object that can animate, can move, and can collide with some other actors and the environment. Excluding the player, most actors are configured to use CPU movement types.

There are various subclasses of actor, some of which are not mutually exclusive:

## Block collider
A block collider is a special kind of actor that allows for certain collision events against blocks. By default, both projectiles and players are block colliders while regular actors are not. 

But you do have the flexibility to remove the flag from players or projectiles to boost performance, or add the flag to regular actors to boost flexibility.

## Moving platform
A moving platform is a special kind of actor that allows other platformer actors to be carried by it. This could be used to simulate elevators and platforms that float across the level, as well as vehicles and animals that can be ridden by the player.

## New
The "new" actor is the one most recently created by a spawn or by another actor shooting, this makes it convenient to apply properties such as speed and direction on the next lines after the actor was spawned.

## Player
A Scorpion Engine game usually has one or more “player” actors, which are typically set to a movement type like Control or Control_Platform. A player is intended to be controlled by a real human, and player actors have special collisions that others do not (such as being able to collide against non-player actors, and register special collisions against blocks, including overlapping blocks).

## Projectile
A projectile is a special kind of actor that can collide with other actors that are not players. This includes other projectiles, so a game where your bullets could block the bullets of another enemy is possible.

While the flag is absolutely necessary for player bullets, using it on enemy bullets can be unnecessarily harmful to performance. The only reason why you might want to flag an enemy bullet as a projectile is if the enemies can harm each other, like as seen in the “monster infighting” of Doom, or in situations where bullets can collide with each other such as above. See the performance section for more details.

# Animation
An animation is a sequence of images (frames) used to display an actor on screen.

Each frame can also have a number of events attached, for synchronizing sound effects, firing bullets, striking enemies and so on.

# Yield
A “[yield](https://en.wikipedia.org/wiki/Yield_(multithreading))” means a non-interrupting wait. For example, you might want something to happen to an actor (for it to be destroyed or change animation for example) ten frames in the future, without freezing the rest of the game for ten frames.

Yields can either be:
On an individual actor
On the level itself

Each actor and the level itself has a timer, running a yield replaces whatever yield there was previously. So if you trigger one yield for ten frames, and trigger another one before those ten frames are up, the code that was meant to run after the first yield will never trigger.

Using the OnTimer function on the Actor tab sets an automatic yield to happen every X number of frames.
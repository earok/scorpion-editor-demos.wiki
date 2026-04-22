//This page is still a stub and requires extensive work to include all of the settings from the relevant tab

An actor (sometimes called a Game Object or an Entity in other frameworks) is a object that can animate, can move, and can collide with some other actors and the environment. Excluding the player, most actors are configured to use CPU movement types.

Actors are typically but not always rendered with sprites.

There are various subclasses of actor, some of which are not mutually exclusive:

# Attacker
An attacker actor has the ability to do an attack animation or launch an attack projectile.

A CPU actor will automatically attack as often as they're able to do so, whereas a player actor will only attack when the fire button is pressed.

# Block collider
A block collider is a special kind of actor that allows for certain collision events against blocks. By default, both projectiles and players are block colliders while regular actors are not. 

But you do have the flexibility to remove the flag from players or projectiles to boost performance, or add the flag to regular actors to boost flexibility.

# Moving platform
A moving platform is a special kind of actor that allows other platformer actors to be carried by it. This could be used to simulate elevators and platforms that float across the level, as well as vehicles and animals that can be ridden by the player.

Any actor with 'Can Ride Platforms' set will be able to ride a moving platform.

# New
The "new" actor is the one most recently created by a spawn or by another actor shooting, this makes it convenient to apply properties such as speed and direction on the next lines after the actor was spawned.

# Player
A Scorpion Engine game usually has one or more “player” actors, which are typically set to a movement type like Control or Control_Platform. A player is intended to be controlled by a real human, and player actors have special collisions that others do not (such as being able to collide against non-player actors, and register special collisions against blocks, including overlapping blocks).

Any actor with 'Pursue Player' set will be able to chase the current player.

# Projectile
A projectile is a special kind of actor that can collide with other actors that are not players. This includes other projectiles, so a game where your bullets could block the bullets of another enemy is possible.

While the flag is absolutely necessary for player bullets, using it on enemy bullets can be unnecessarily harmful to performance. The only reason why you might want to flag an enemy bullet as a projectile is if the enemies can harm each other, like as seen in the “monster infighting” of Doom, or in situations where bullets can collide with each other such as above. See the performance section for more details.
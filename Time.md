This page covers issues relating to time and timings in Scorpion Engine.

# Framerate

Officially, Scorpion supports four different frame rates on all platforms:
- Full PAL (50HZ)
- Full NTSC (60HZ)
- Half PAL (25HZ)
- Half NTSC (30HZ)

Each of these translates a number of game frames to a real world second (FPS, or Frames Per Second). For example, full NTSC means that for every real world second, 60 updates of logic will happen, and an animation with a total delay of 60 will take exactly one second to play.

Full NTSC may be the most popular speed for most platforms worldwide, excluding Amiga where gamers typically expect to be able to play on 50HZ systems (this is not a hard rule, there are many NTSC Amiga users, and many PAL Mega Drive users).

If you only want to target one frame rate, the above is all you need to know. If you want to target multiple, please continue reading the next section.

## Framerate Scaling

If you intend to release your game at different frame rates, you may want to consider frame rate scaling. This ensures that PAL players will not find your game too sluggish, and NTSC players will not find your game too quick.

In most cases you won't need to manually tweak values such as acceleration and top speed for the game to feel the same speed across all platforms, NTSC players may find the game more fluid but not more difficult than the PAL build. But there are a few rules you need to follow to take advantage of this effectively.

1. You need to set the Logical FPS to the lowest FPS you intend to support, or even lower. The reason for this is frame rate scaling only scales upwards. For example, one logical frame can scale up to two logical frames (30HZ->60HZ) but a logical frame cannot be divided in half going the opposite direction.

2. You ideally need to keep the Logical FPS at this for the duration of the project. Changing the Logical FPS half way through production will mean the flow of time is different and you may need to change all actor speeds, accelerations and animation delays to make the game work as before.

3. You can then set the Output FPS to whatever you wish so long as it's equal to Logical FPS or higher. If your Logical FPS is 50, a character will take identical amount of time to cross the level from left to right on Output FPS of both 50 and 60.

Remember:
- Logical FPS is the FPS the logic runs at. So if an animation is set to a delay of 50, and the logical FPS is 50, that animation will take exactly one second.
- Output FPS is the expected refresh rate of the target platform.

The Virtual Logical FPS modes add further options for ensuring that speed remains constant through platforms by making it so that all numbers are rounded by whole numbers rather than fractions. (Example: 5 PAL frames will cleanly round to 6 NTSC frames, but 4 PAL frames will only round to 4.8, which rounds down to 4 in the animation system. These two additional modes add options that ensure that all scaling is clean from only whole number multiplication).

The 10HZ virtual FPS will scale to 30HZ, 50HZ and 60HZ without any times being rounded, and the 5HZ virtual FPS will also scale to 25HZ.

# Wait

A "Wait" operation in Scorpion effectively freezes the game logic (but not the game rendering) until either the wait time is up or a button is pressed. Wait can be run at any time, including when there's no levels playing (such as during Main Menu screens).

# Timers

Timers are the core for custom logic in Scorpion Engine. Each actor has exactly one timer attached, and the level itself has a timer.

Think of it as being like an alarm clock - you set the timer, and when the timer goes off, the attached code runs. It is a common pattern to have timers at as "0" so they run every single frame.

The default timers can be configured in the Actor tab as well as the Level tab under "OnTimer". The level tab has the additional advantage of being able to set the time for the Startup code to run, typically this is 1 (so that the code immediately after the load level command executes first) but this can be set as 0 (so the code immediately after the level load command waits until the startup code has been run) first.

## Overriding a timer

Since each actor only has exactly one timer (like an analogue alarm clock), you may want to consider making actors to be dedicated alarm clocks that do not render or have any other logic.

Consider this case - you set the Level Timer to subtract 1 from the player's time every second. You then use Yield on the level to delay the spawning of an enemy for five seconds. The level timer will stop counting down every second until the enemy has been spawned, and then it will resume as normal.

In that case, it may be better to have a separate "spawner" actor that takes care of spawning an enemy after five seconds.

### Yielding a timer

Yielding is the easiest way to override a timer for an actor or the level. It will stop the code below the line from executing until the time has passed.

| Command         | Description                          |
| --------------- | ------------------------------------ |
| Yield           | Resets the level timer               |
| ActorYield      | Resets the actor's timer             |
| PlayerYield     | Resets the player's timer            |
| ProjectileYield | Resets the projectile's timer        |
| NewYield        | Resets the timer of the newest actor |

Note that Yields cannot be used together with GOSUB codeblocks, they should only be used together with codeblocks that were INLINED or accessed with GOTO.

### Scheduling a timer

Scheduling can also be done with timers. This is functionally identical to yielding except in that it directs the level or the actor to execute a specific codeblock when the timer is up without interrupting the current flow of code.

Consider this case - a player collides with a projectile, and you want to code to run after a few frames on both, but you also want to continue running code.

You could do this:

```
//Tell the player to execute PlayerDestroy in five frames
SchedulePlayerEvent PlayerDestroy Frames=5

//Tell the projectile to execute ProjectileDestroy in five frames
ScheduleProjectileEvent ProjectileDestroy Frames=5

//Immediately subtract player lives, don't wait for the above to happen
Set PlayerLives = PlayerLives - 1
```

//This page is still a stub and requires extensive work

# Yield

A “[yield](https://en.wikipedia.org/wiki/Yield_(multithreading))” means a non-interrupting wait. For example, you might want something to happen to an actor (for it to be destroyed or change animation for example) ten frames in the future, without freezing the rest of the game for ten frames.

Yields can either be:
On an individual actor
On the level itself

Each actor and the level itself has a timer, running a yield replaces whatever yield there was previously. So if you trigger one yield for ten frames, and trigger another one before those ten frames are up, the code that was meant to run after the first yield will never trigger.

Using the OnTimer function on the Actor tab sets an automatic yield to happen every X number of frames.
feature: add more rope traps

@freyavs
freyavs committed 2 hours ago
 
feature: build castle

@freyavs
freyavs committed 2 hours ago
 
feature: finish maze

@freyavs
freyavs committed 5 hours ago
 
feature: add background mountains

@freyavs
freyavs committed 17 hours ago
 
Commits on Sep 30, 2021
feature: add sprinting, maze challenge and game end

Here the commits will be discussed chronologically and by the name of the commit.
 
## Commit - feature: river to jump over
This was the start of the project, here I was doubting wether to use the landscape tool which I didn't really know, or to just use static meshes. In the end the landscape tool seemed like the right way to make a realistic looking river and even add some mountains. The water could then just be a plane with the texture of a lake or the ocean.

## Commit - feature: die when hitting water
To make this happen, I started by adding a blueprint class to the water plane. This plane should trigger an onDestroy event, which destroys the player and loads the level from the start. This didn't really work as expected, as the plane didn't trigger an overlap event, and when using a hit event it only worked when the player was hitting the water instead of walking into it. A fix will be discussed later on.

## Commit - feature: start adding castle & feature: start wall challenges
This was just the start of building the castle, and starting with some basic jump challenges.

## Commit - fix: water kills character
To fix the problem with the water, I changed the water to a normal plane and added a triggerbox underneath. This way, it also seems like the character is "drowning" as he will be going under the water instead of only touching it.

## Commit - feature: add moving obstacle
As a part of the wall challenge, I wanted something that moved back and forth that could kill the player when touching it. To do this I keep adding to the actor's original location until the total offset hits a certain number, then start subtracting until the offset hits a certain number, and so on. On overlap it will kill the actor that is touching it.

## Commit - feature: add checkpoint logic
Now that there are more challenges, the game needed a way to "reset" without sending the player back to the beginning. That's why I made a checkpoint blueprint using a trigger box. When the player passes through this box, it updates the respawn location to the location of the player when it is passing through the box. In the beginning, this location is set to the first location of the player (not working with destroying the actor and reloading the level anymore). When the player gets hit by an obstacle, the HitObstacle event gets called, which will set the location of the player to the respawn location.

## Commit - feature: add jumping potion & feature: make potion disappear and reappear
This commit includes making an object that gives the player more jump height for a given amount of time. To make this work, I built a seconds counter (which I will adjust in future commits, as there is a better way). When the player touches the potion, the potion calls a JumpIncrease event of the player and gives it a certain value, this value says how many seconds the player should be able to jump higher (=jumpTime). The potion then gets set to invisible and collisions are turned off, until the jumpTime is reached, then it reappears, and the player is able to get another boost. In the player, there is a timer going off as well, that sets the jump height back to the normal height when jumpTime is reached. So, both objects keep a counter.

## Commit - feature: add falling rocks that kill the player
To make climbing the wall extra hard, there are rocks spawned that simulate physics, and kill the player upon touching them. To spawn the rocks we use targets which we can reference in the level blueprint, where we spawn a rock every x seconds on the given targets (they are just above the "stairs" where we want them to fall on).

## Commit - feature: add trap ropes
Finally, in the castle, the challenge starts with trap ropes. When the player touches the rope, he should die. This is simply done by adding a thin cylinder on the ground and calls an ObstacleHit event of the player (which we defined when making the first moving obstacle). Here I realised that it might be a better idea to make a parent class that kills the player when touching it, and then make children of this class when making specific obstacles. As there aren't too many objects in this level, for now it is ok, but in the future this might be a better idea.

## Commit - feature: start building maze
In this commit I just started adding the walls for the maze.



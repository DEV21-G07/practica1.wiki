Here, the commits will be discussed chronologically and by the name of the commit. The commits start on wednesday, as I was having to wait on the "cuenta de laboratorio" which I got really late, and was then having some trouble with the computers at university. In the end I finally got to start working on wednesday, most of the work was evenly divided over the 3 days - with friday most of the documentation and finishing touches.
 
## Commit - feature: river to jump over
This was the start of the project, here I was doubting wether to use the landscape tool which I didn't really know, or to just use static meshes. In the end, the landscape tool seemed like the right way to make a realistic looking river and even add some mountains. The water could then just be a plane with the texture of a lake or the ocean.

## Commit - feature: die when hitting water
To make this happen, I started by adding a blueprint class to the water plane. This plane should trigger an onDestroy event, which destroys the player and loads the level from the start. This didn't really work as expected, as the plane didn't trigger an overlap event, and when using a hit event it only worked when the player was hitting the water instead of walking into it. A fix will be discussed later on.

## Commit - feature: start adding castle & feature: start wall challenges
This was just the start of building the castle, and starting with some basic jump challenges.

## Commit - fix: water kills character
To fix the problem with the water, I changed the water to a normal plane and added a trigger box underneath. This way, it also seems like the character is "drowning" as he will be going under the water instead of only touching it.

## Commit - feature: add moving obstacle
As a part of the wall challenge, I wanted something that moved back and forth that could kill the player when touching it. To do this, I keep adding to the actor's original location until the total offset hits a certain number, then start subtracting until the offset hits a certain number, and so on. On overlap, it will kill the actor that is touching it.

## Commit - feature: add checkpoint logic
Now that there are more challenges, the game needed a way to "reset" without sending the player back to the beginning. That's why I made a checkpoint blueprint using a trigger box. When the player passes through this box, it updates the respawn location to the location of the player when it is passing through the box. In the beginning, this location is set to the first location of the player (not working with destroying the actor and reloading the level anymore). When the player gets hit by an obstacle, the HitObstacle event gets called, which will set the location of the player to the respawn location.

## Commit - feature: add jumping potion & feature: make potion disappear and reappear
This commit includes making an object that gives the player more jump height for a given amount of time. To make this work, I built a seconds counter (which I will adjust in future commits, as there is a better way). When the player touches the potion, the potion calls a JumpIncrease event of the player and gives it a certain value, this value says how many seconds the player should be able to jump higher (=jumpTime). The potion then gets set to invisible and collisions are turned off, until the jumpTime is reached, then it reappears, and the player is able to get another boost. In the player, there is a timer going off as well, that sets the jump height back to the normal height when jumpTime is reached. So, both objects keep a counter.

## Commit - feature: add falling rocks that kill the player
To make climbing the wall extra hard, there are rocks spawned that simulate physics, and kill the player upon touching them. To spawn the rocks we use targets which we can reference in the level blueprint, where we spawn a rock every x seconds on the given targets (they are just above the "stairs" where we want them to fall on). I moved the ground a bit so that the falling rocks eventually roll into the water, they also have a "self destruct", as in they get destroyed after some seconds (which I timed to be just after hitting the water) so that they don't keep existing in the world, but they disappear in a natural way. It also makes coming out of the water an extra challenge as there are rocks rolling towards the player.

Here I also realized that there is a node "Delay", which I could use instead of the timers I implemented myself (which needed a lot of nodes and connections). So, the code for the potions and the jump and speed increases could be cleaned up (which I did when adding the sprinting potion in a later commit).

## Commit - feature: add trap ropes
Finally, in the castle, the challenge starts with trap ropes. When the player touches the rope, he should die. This is simply done by adding a thin cylinder on the ground and calls an ObstacleHit event of the player (which we defined when making the first moving obstacle). Here I realized that it might be a better idea to make a parent class that kills the player when touching it, and then make children of this class when making specific obstacles. As there aren't too many objects in this level, for now it is ok, but in the future this might be a better idea.

## Commit - feature: start building maze
In this commit, I just started adding the walls for the maze.

## Commit - feature: add sprinting, maze challenge and game end
To add a sprinting potion, I could just use the potion I already made for jumping. As I am using this potion for the maze challenge, it needs to work slightly different. The player must find the end of the maze in a given time, if he doesn't do this, then he should start back at the beginning. So, when taking the potion, the timer starts going off in the player and if in the end he hasn't hit the triggerbox that puts his variable MazeCompleted to true, then he must start over (it generates a ObstacleHit event, which sends the player back to the checkpoint just before the maze). There he can take the potion again and try to find his way out of the maze again. If the player doesn't take the potion, then he will go too slow and not be able to get out of the maze, even though he has the right way.

At the end of the game, there is the gold bar, which will make a text that says "Congratulations" visible. To do this, the player has a "LevelCompleted" variable which is set to true when the player touches the gold bar, the text checks this variable and makes itself visible when the variable is true.

## Commit - feature: add background mountains & feature: finish maze & feature: build castle & feature: add more rope traps
These were just some finishing touches. 

## Other commits
Commits after these are also just finishing touches.

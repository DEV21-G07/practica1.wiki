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

@freyavs
freyavs committed 17 hours ago
 
feature: start building maze

@freyavs
freyavs committed 20 hours ago
 
feature: add trap ropes

@freyavs
freyavs committed 21 hours ago
 
feature: add falling rocks that kill the player

@freyavs
freyavs committed 21 hours ago
 
feature: make potion disappear and reappear

@freyavs
freyavs committed 22 hours ago
 
feature: add jumping potion

@freyavs
freyavs committed yesterday
 
feature: add checkpoinnt logic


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
As a part of the wall challenge, I wanted something that moved back and forth that could kill the player when touching.
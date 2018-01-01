# New Components for Gameplay
If you run the game, you'll see that, while it may look the part, it doesn't do much. In this section, we will give behavior to our GameObjects and world via new, hand-coded components!

# Player Behavior

## Basic Movement

In Unity, GameObjects rely on their components to accomplish anything, be it rendering, having physics, or player movement. 

### Physics
To get the movement started, give our Player GameObject a Rigidbody component. Run the game.

![](http://bit.ly/2vPAeFK)

Our Player GameObject now has physics! The Player Gameobject (amusingly) has gravity!

The Rigidbody component is a popular component that gives a GameObject physical properties, such as mass, velocity, acceleration, drag, and the possibility of collision-detection. [Study up on this powerful component.](https://docs.unity3d.com/Manual/class-Rigidbody.html)

Disable the "Use Gravity" field in the inspector to prevent the Player GameObject from falling off the screen. 

### Arrow-Key Movement

If we want our Player gameobject to move in response to our key-presses, we'll need to create a new component to do so.

Create a new component called "ArrowKeyMovement" (click "Add Component" in the inspector, then click "New Script"). Find the script in either the inspector, or the Project view, and double-click it to launch MonoDevelop. If you're using a Windows-based machine, we strongly urge you to consider [integrating Visual Studio with Unity](https://docs.unity3d.com/Manual/VisualStudioIntegration.html), and using it instead.

![](http://bit.ly/2vQbPAd)

Type in the code below, reading the comments.

![](http://bit.ly/2vQaZ6m)

Switch back to the Unity Editor and wait for the new component to compile. If the console view doesn't show any errors, run the game. If you have a controller, plug it into a USB slot and see if it works too when you re-run the game. If you aren't seeing any changes, check to ensure you saved your new code.

![](http://bit.ly/2vPPceR)

Our goal is to authentically re-create _The Legend of Zelda_. If you've played the game, you'll notice there are several problems with out movement.

### The Player should not be able to move diagonally!

This may be fixed by adding a conditional to the GetInput() method of our ArrowKeyMovement component--

![](http://bit.ly/2vQe7iN)

Our ArrowKeyMovement component now allows movement only in 4 directions! 

![](http://bit.ly/2vQoCCI)

### The Player needs to move faster!

We could hardcode a particular speed-of-movement into our ArrowKeyMovement component, but we'll gain the ability to experiment at runtime if we create a new inspector field instead. We can introduce a new inspector field, "Movement Speed", by adding the following code to the top of the ArrowKeyMovement component--

![](http://bit.ly/2vQcqSb)

If you look at your ArrowKeyMovement component in the inspector, you'll see that our public float has become a field!

![](http://bit.ly/2vQezNE)

This will happen to almost ANY variable we make public in our components.
Next, we need to change a line of code to actually use this new public variable--

![](http://bit.ly/2vQ0VdC)

Run the game! If you aren't seeing any changes, check to ensure you saved your new code.

![](http://bit.ly/2x3s3V5)

Notice that, as shown in the gif above, you may tweak your movement speed at runtime! This is an extremely powerful feature of Unity, allowing game designers to tweak variables while playing. Use this to tweak the speed until it feels right.

When you end the game, you'll lose the tweaks you made, so be sure to plug those changes back in, then save your scene.

### Q: Why care about inspector fields / public variables?

Game teams are typically comprised of more than just engineers, with designers, artists, producers, marketers, and musicians playing a critical role. Designers in particular have a big impact on a game's content, as they are often in charge of tweaking numbers, creating levels, etc.

Designers, however, typically aren't also programmers. On _The Sims 3_, if a designer wanted to tweak a number to balance the game (for instance, to make sims run faster or eat slower), the designer had to wait for an engineer to have free time, so they could change the value hardcoded into the game.

By Creating public members (thereby creating changable component fields in the inspector) **_the game becomes more and more editable to non-engineering team members!_**

Additionally, as your game gets larger, compilation delays between code edits will increase, slowing development down. Public members allow you to experiment with the game without recompiling and losing precious time.

# Environment Behavior

With out Player gameobject now moving about, a problem has become painfully clear--

![](http://bit.ly/2x396lt)

There are no collisions on anything. Our player may walk through solid objects and walls!

## Creating a Tile_WALL prefab.

If you look in the "Level" gameobject in the Hierarchy, you'll see that it contains a lot of room gameobjects that in turn contain many tile gameobjects. These tile gameobjects are all instanced from the Tile_NONE prefab in your _GeneratedAssets folder. You can tell by clicking the "Select" button next to the "Prefab" field in the inspector--

![](http://bit.ly/2x3ppyF)

If you examine the Tile_NONE prefab, you'll see that it's very plain. It does nothing but display itself via a sprite renderer--

![](http://bit.ly/2x3nxWx)

Our goals here are to...
1. Create a new Tile_SOLID prefab that the player cannot walk through.
2. Associate every solid-looking tile in the scene with that prefab.

This is where the "494 -> Modify Tile Prefabs" menu button comes in.

![](http://bit.ly/2x3wBe5)

The "Modify Tile Prefabs" window that appears requests something known as a "Tile Prefabs Map". This is a space-delimited text file that specifies which tile images correspond to which prefabs. Check this out--

![](http://bit.ly/2x3JR2v)

On the left, you see Resources/Zelda/ZeldaTilePrefabMap.txt. On the right, you see _GeneratedAssets/TileSpriteSheet.png. The tile map text file specifies which prefab each image on the right will become associated with. Like so--

![](http://bit.ly/2x3uxCT)

The red line shows the prefab Tile_NULL becoming associated with the black tile. The blue line shows the Tile_WALL prefab becoming associated with what looks like the wall-corner tile, and so on.

Feeding this tile map text file to the 494 -> Modify Tile Prefabs tool will generate a new Tile_WALL prefab for us, and change the designated gameobjects to associate with said prefab. Do so now and click "Check Updates". The window will show you some stats about how many tiles objects are about to be changed.

If you look at the scene view (and move your mouse so it updates), you should see--
![](http://bit.ly/2h25V6k)
...every tile object that will change has been highlighted! Read the warning, then click "I Accept". If the script causes a bunch of errors, restart Unity.

Navigate to the Tile_WALL prefab in Assets/_GeneratedAssets. Give this prefab a box collider. This will propagate the change to every Tile_WALL instance in the scene (may take a minute).

If you play the game, you'll notice Link can still walk through walls. This is because the player gameobject doesn't have a collider yet! Give it a box collider!

If collisions still don't work, check to ensure that Link is on the same Z-value as the tile objects--
![](http://bit.ly/2h2a9uP)

 Move him to the right place on the z-axis, then toggle the Rigidbody component's constraint properties to prevent him from moving on the Z-axis, or rotating--

![](http://bit.ly/2h268Xa)
 

# In Conclusion...
In this section, we've programmed our player-avatar gameobject to move in response to arrow keys, and to collide with particular tiles in the world! This won't keep our players engaged for long, so in the next section we'll implement collectibles.

[[Contents|Zelda Template Tutorial]] - [[Previous Section|zelda_t3]] - [[Next Section|zelda_t5]]
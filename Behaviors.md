# Behaviors
If you run the game, you'll see that, while it may look the part, it doesn't do much. In this section, we will give behavior to our GameObjects and world.

# Player Behavior

## Basic Movement

In Unity, GameObjects rely on their components to accomplish anything, be it rendering, having physics, or player movement. 

### Physics
To get the movement started, give our Player GameObject a Rigidbody component. Run the game.

![](http://bit.ly/2vPAeFK)

Our Player GameObject now has physics!
The Rigidbody component is a popular component that gives a GameObject physical properties, such as mass, velocity, acceleration, drag, and the possibility of collision-detection. [Study up on this powerful component.](https://docs.unity3d.com/Manual/class-Rigidbody.html)

Disable the "Use Gravity" field in the inspector to prevent the Player GameObject from falling off the screen. 

### Arrow-Key Movement

If we want our Player gameobject to move in response to our key-presses, we'll need to create a new component to do so.

Create a new component called "ArrowKeyMovement" (click "Add Component" in the inspector, then click "New Script"). Find the script in either the inspector, or the Project view, and double-click it to launch MonoDevelop (or Visual Studio if enabled. Check Edit -> Preferences -> External Tools).

![](http://bit.ly/2vQbPAd)

Re-type (yes, do it) the code below, reading the comments.

![](http://bit.ly/2vQaZ6m)

Switch back to the Unity Editor and wait for the new component to compile. If the console view doesn't show any errors, run the game. If you have a controller, plug it into a USB slot and see if it works too when you re-run the game. If you aren't seeing any changes, check to ensure you saved your new code.

![](http://bit.ly/2vPPceR)

There are several problems with out movement.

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

When you end the game, you'll lose the tweaks you made, so be sure to plug those changes back in once the game ends, then save your scene.

# In Conclusion...



[[Contents|Zelda Template Tutorial]] - [[Previous Section|Creating the Player Prefab]] - [[Next Section|Collisions and Collectables]]
# Animation

Animation may be implemented in a variety of ways in Unity. Here are a few ideas--

**Basic Approach: Sprite List**

Using Time.time, the modulo operator, and a public List<Sprite>, it is possible to simply place several consecutive images (Sprites) into a list and swap them into the SpriteRenderer using SpriteRenderer.sprite.

**Laborious Approach: Self-Designed Mathematical Expressions**

Using mathematic visualization tools such as Wolfram Alpha, Mathematics, etc, design equations that provide the curves and movement you need. Nearly everything in the indie game _Freedom Planet_, [including bosses](https://www.youtube.com/watch?v=5uaLfRCUooQ), was laboriously implemented this way.

**Smart Approach: Use Unity's built-in Mecanim Animation System**
Unity provides a built-in tool for producing animations. Not only that, but _any property in unity may be animated, not just positions, rotations, etc_. This is the approach we will be using in this section.

Our goal is to use Mecanim to vary the Player Gameobject's sprite such that it looks like Link is walking.

# Mecanim

Three things are needed to run an animation using Mecanim-- an Animator Controller Asset (which is essentially a state machine), animation clip data (which serve as the nodes in the state machine), and an Animator Component (which drives the state machine during gameplay). We will use all three to implement our animations below.

1. Add an "Animator" component to your Player Gameobject.
![](http://bit.ly/2Cj1UrA)


2. Right click in the project pane and click Create -> Animation Controller. Name this new asset "PlayerAnimationController".

3. Right click in the project pane, create a new folder titled "Animations", and click-drag your "PlayerAnimationController" asset into it.

4. Return to your Player Gameobject's Animator component. Note that it is missing an Animation Controller reference in its "Controller" field in the inspector. Click and drag your PlayerAnimationController asset into this space.

5. Click "Window -> Animator" to open up the Animator view. This allows you to view and edit the state machine in your PlayerAnimationController asset. You should see the following--

![](http://bit.ly/2CmwoJ9)

What we see is a state machine without any edges, and only two nodes. If you have a middle mouse button, click and drag it to move around in this view. 

Normally, a node corresponds to an animation clip, and this state machine decides which animation should be played next.  The "Entry" and "Any State" nodes are unique however. The "Entry" node is the initial node in the state machine.

## Animation Clip #1: Walking Downward

1. Open up the Animation View by clicking "Window -> Animation". If the view isn't docked, click and drag the view's tab to dock it alongside the other tabs in your editor, like so--

![](http://bit.ly/2CitqW6)

2. With the Animation View open, select the Player gameobject in the hierarchy pane.

3. The Animation view should now show a message, along with a button prompting you to create an animation. Click it and name the animation file "run_down".

![](http://bit.ly/2CjpwMB)

4. Click the red button in the Animation View to begin recording the changes you make to the player gameobject.

![](http://bit.ly/2CkXYqo)

5. Click the timeline bar and drag it to frame #5.

![](http://bit.ly/2Ck07Tf)

6. Change the Player Gameobject's SpriteRenderer's sprite field from link_sprites_0 to link_sprites_12.

![](http://bit.ly/2CkyyJt)

If you look back at the animation view, you should see that something has changed! You should see sprites on the timeline, like so--

![](http://bit.ly/2Cixkye)

These sprites indicate what's called a "Keyframe". You created one when you changed the gameobject's sprite while the red "record" button was on.

7. Drag the timeline bar to frame #10.

![](http://bit.ly/2CjuB7U)

8. Change the gameobject's sprite back to link_sprites_0. Your animation timeline should now look like this.

![](http://bit.ly/2CjiTtF)

9. Turn off the red record button by clicking it again.

10. Click the "play" button in the animation view.

![](http://bit.ly/2ClwXD2)

If all went well, you should see Link performing a "walking downward" animation if you look in the game view.

![](http://bit.ly/2Cjrb4N)

Our first animation clip is now complete! This clip can now be dragged into your Animator View to create a new node for our state machine. Before we do that however, let's make one more animation clip.

## Animation Clip #2: Walking Eastward



Animator Controller

Navigate to the rupee.png file at Assets/Resources/Zelda. Drag it into the scene view--

![](http://bit.ly/2h2CNMd)

We would like the rupee to be collidable (so we can collect it!) If the rupee is going to collide with our player, we need to give the rupee a collider! Click on the rupee, and give it a box-collider component.

We want to detect collisions with the rupee, but we don't actually want the rupee to impede the player's movement, even for a second! To turn off physical collisions, while keeping the collision-detection, click the IsTrigger check box on the Rupee's Box Collider component--

![](http://bit.ly/2h1NxKA)

We'll eventually want to place many rupees (or spawn them from defeated enemies), so create a rupee prefab by dragging the rupee gameobject from the hierarchy view to the project view. Place a few more rupees around.

![](http://bit.ly/2h2RmiD)

### Q: Why give rupees a _box_ collider?

You may have noticed that the green box collider lines that appear when you highlight a rupee gameobject don't exactly fit the object's shape very well. The green lines show that, for the purposes of all collision-detection in our game, a rupee is actually the shape of a rectangular prism. If we turned gravity back on and gave them a Rigidbody component, we could stack the rupees despite their sharp shape.

This is done because
1. Players won't notice the inaccurate collisions on rupee collection.
2. Box colliders are computationally efficient.
3. Box colliders are very dev-time efficient (we can usually just add the component and call it a day).

Depending on your game mechanics and design, you may decide you would prefer a [Sphere Collider](https://docs.unity3d.com/Manual/class-SphereCollider.html) (such that the object will be able to roll around), or perhaps you need the accuracy afforded to you via a [Mesh Collider](https://docs.unity3d.com/Manual/class-MeshCollider.html) or [Polygon Collider](https://docs.unity3d.com/Manual/class-PolygonCollider2D.html).

Depending on what kind of physical interactions your game design calls for, you have many options to consider and experiment with.

## Responding to Collisions

When the player touches a rupee, we would like to do two things.
1. Increment a variable keeping track of our rupee count.
2. Destroy the rupee object we just "collected".

We'll need to use code to respond to collisions. Create a new component on the Player gameobject. Call it "Collector". This component will allow gameobjects to detect and collect collectables like rupees. 

By splitting this "collection behavior" off into a separate component (rather than placing the logic into the ArrowKeyMovement component), we gain flexibility. If our game-design ever called for enemies to be able to collect rupees, we could make this possible simply by adding the Collector component to an enemy prefab!

![](http://bit.ly/2h2JIVB)

When our Player collides with the trigger box collider of the rupee, the OnTriggerEnter function gets called (but only if it is spelled exactly that way! Be wary of capitalization!).

Line #11 checks to make sure that we collided with a rupee, and not something else. It attempts to verify the gameobject's identity by checking its "tag". Tags are simply a string that is associated with a game object, much like a name. Our rupees don't have a tag yet, so this collection code will not execute. To fix this, we'll need to create and assign a new tag to the rupee prefab.

Highlight the rupee prefab, and give it a new tag--

![](http://bit.ly/2h2Idqr)

After creating the "rupee" tag, you will need to return to the rupee prefab to actually assign it--

![](http://bit.ly/2h2J6iL)

Test the game and verify you can collect the rupees and see the debug messages.

## Storing the data

At the moment, we're sending debug messages when we collect a rupee. Ideally, we want to increment a counter, so we can track how many we have picked up!

Let's create a new component to keep track of things our player is carrying! Add a new component to the Player gameobject. call it "Inventory".

![](http://bit.ly/2h2P8A6)

This component will allow any gameobject to hold and track the number of rupees it has. Let's revise the Collector component so that it uses the Player's Inventory component to track collected rupees.

![](http://bit.ly/2h2K9PJ)

Line 7 adds an Inventory variable so we can store a reference to this gameobject's inventory.

Line 12 tries to grab a reference to this gameobject's inventory, if possible, when the gameobject is spawned.

Lines 13-15 print a warning message if someone tries to use a Collector component without also having an inventory component.

Lines 24-25 check to make sure we have an inventory, and if so, we add a rupee to it.

# In Conclusion...
In this section, we used basic trigger-based collisions to implement a rupee-collection mechanic.

In order to verify that our rupees are piling up as we collect them, we could either print the value of inventory.GetRupees() to the console (via [Debug.Log](https://docs.unity3d.com/ScriptReference/Debug.Log.html)), or we could create an in-game UI element to track it. We'll do the latter in the next section.

[[Contents|Zelda Template Tutorial]] - [[Previous Section|zelda_t4]] - [[Next Section|zelda_t6]]
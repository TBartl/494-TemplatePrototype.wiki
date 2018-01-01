# Animation

Animation may be implemented in a variety of ways in Unity. Here are a few approaches--

**Basic Approach: Sprite List**

Using Time.time, the modulo operator, and a public List<Sprite>, it is possible to simply place several consecutive images (Sprites) into a list<Sprite> and swap them into the SpriteRenderer over time using SpriteRenderer.sprite.

**Laborious Approach: Self-Designed Mathematical Expressions**

Using curve visualization tools such as Wolfram Alpha, Mathematica, etc, design equations that provide the curves and movement you need. Nearly everything in the indie game _Freedom Planet_, [including bosses](https://www.youtube.com/watch?v=5uaLfRCUooQ), was laboriously implemented this way.

**Smart Approach: Use Unity's built-in Mecanim Animation System**

Unity provides a built-in state machine tool for producing and triggering animations. Not only that, but _any property in unity may be animated, not just positions, rotations, sprites, etc_. This is the approach we will be exploring in this section.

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

1. In the Animation View, click "run_down -> Create New Clip...". Call the new clip "run_right".

![](http://bit.ly/2CiBdDr)

2. Click the red record button, and change the player gameobject's sprite to link_sprites_15

3. Drag the timeline bar to frame #5, and change the player gameobject's sprite to link_sprites_3.

4. Drag the timeline bar to frame #10 and change the player gameobject's sprite to link_sprites_15.

5. Turn off the red record button and click play to verify the animation looks good (note: you may change the "samples" field in the animation view to adjust the speed of playback).

![](http://bit.ly/2ClAUaQ)

## Finishing the Player Gameobject's Animation State Machine

With two of our four animations finished (two of three if you notice a neat trick), we can move on to configuring our state machine (you should be able to create the other animations using the same process).

1. Open the animator window and drag both walk_down and walk_right animations into it. You may find that the two new clips are already present--

![](http://bit.ly/2Cjgdwi)

The orange node is called the "active" node. Put differently, the orange node represents the animation that is currently running. If you play the game, you should notice Link running. If you look at the Animator window while the game is being played, you'll see a curious blue bar...

![](http://bit.ly/2CiCvyh)

This blue bar shows us the "progress" of this animation. In the above image, the animation is a little over half way completed. When the bar fills, the animation simply repeats ad infinitum. We don't really want that.

The active node in our state machine never changes because we haven't created any transitions. When the game begins, the state machine moves from the entry node into the run_down node and stays there forever-- as a result, Link runs forever. Let's create some transitions to fix this.

2. Right click on the "Any State" node, and select "Make Transition".

![](http://bit.ly/2CiDheF)

3. Click on the "walk_down" node to create an "Any State" -> "walk_down" transition.

4. Create an "Any State" -> "walk_right" transition as well. The state machine should now look like this--

![](http://bit.ly/2CiD37c)

If you click on one of the transitions, you should notice a "conditions" box in the inspector. These conditions control whether or not the transition occurs. In order to create some conditions, we'll need to introduce some "parameters" to this state machine.

![](http://bit.ly/2CiGhHX)

5. On the left side of the Animator View, click the "parameters" button.

![](http://bit.ly/2Ch6YfY)

6. Click the "+" button, and add two float parameters. Name one "horizontal_input", and the other "vertical_input".

![](http://bit.ly/2Ck71rD)

The parameters list should look like this--

![](http://bit.ly/2CjBkyp)

Now that we have some parameters, we can create the conditions we need on our transitions.

7. Return to the "Any State" -> "walk_down" transition by clicking on it, then find the conditions box again in the inspector. 

8. Since we're dealing with the transition into the walk_down animation, add the condition"vertical_input less than 0".

![](http://bit.ly/2ClbRF2)

9. Click on the "Any State" -> "walk_right" transition and add a condition "horizontal_input greater than 0".



### Getting Player Input to the Animator

The "parameters" we added to the state machine won't have actual input values unless we create a new component to sync them with the player's input. Add a new component to your Player gameobject, called "InputToAnimator"--

![](http://bit.ly/2CkMGT1)

### Removing the Animation Lag

If you play the game now you'll notice that yes, the player does change animations when different arrow keys are pressed, but there's a nasty lag to this that makes the game feel sluggish to play.

This is happening because, at the moment, Unity thinks our transitions should not occur until the current animation has completed. This could delay a transition for 1-9 frames, which players can feel. Let's fix this.

1. In the animator view, click the "Any State" -> "walk_down" transition. In the inspector, you'll see a blue horizontal bar like this--

![](http://bit.ly/2CiJPd2)

Click and drag the blue handles above the bar such that the there is no more blue transition slope, like so--

![](http://bit.ly/2CkhSSh)

2. Do the same for the "Any State" -> "walk_right" transition.

If you play the game now, you'll notice that the transitions are much faster, but that Link no longer continues his walking animation. We can easily address this.

3. In the inspector for the transitions, uncheck the "Can Transition to Self" check box under settings--

![](http://bit.ly/2CiMjbz)

### Stop Link from constantly walking

The only thing missing now is an idle state. Games with richer animations would have created explicit idle "animations" and nodes in the state machine. Since our animations are so simple, we will fake an idle "animation" by simply slowing down the playback of the running animations if the gameobject isn't moving.

1. Edit the InputToAnimator component with these additional lines--

![](http://bit.ly/2CkQ8wX)

With this change, Link should now stop animating if no arrow keys are pressed down. As soon as arrow keys are pressed, Link begins playing the proper animation--

![](http://bit.ly/2CjslgO)

# In Conclusion...

In this section, we implemented two of Link's four (three with a trick) animations via Mecanim. Mecanim, at its heart, is simply a way of triggering animations with a state machine. In the next section, you'll receive some tips on how to implement combat.

[[Contents|Zelda Template Tutorial]] - [[Previous Section|zelda_t7]] - [[Next Section|zelda_t9]]
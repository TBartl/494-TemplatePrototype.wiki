# Basic Audio

In the [Zelda task spreadsheet](https://docs.google.com/spreadsheets/d/1Qfxcbfg3mIKLsbm8GweEbRlhfzm8_J6d54FegVUSjag/edit#gid=0), you'll find a task for audio that points you to some downloadable audio files for the Legend of Zelda. Go ahead and import all the sound effects, and the "Underworld BGM" into your project now (just drag them into the project view)--

![](http://bit.ly/2h33DE4)

## Playing background music
Click on the Main Camera gameobject in the hierarchy and add the built-in "Audio Source" component.

This component comes with many options for tweaking audio. For now, configure it as shown below--

![](http://bit.ly/2h33Ln2)

The "Loop" checkbox causes the music to loop infinitely, rather than stop after playing through the music once. Test the game.

## Rupee Sound Effects

Sound effects can go a long way in making a game feel juicier and more responsive. Let's make rupee-collection more enjoyable and noticeable by adding a sound effect.

Find the rupee-collection sound effect (for me, it was "Sound Effect (14).wav").

Add a a few new lines to the Collector component--

![](http://bit.ly/2h2EVn6)

Line 7 is a public variable, giving us a new field in the inspector to drag our sound effect audio clip into.
Line 31 plays that dragged-in audio clip, and it does so at the location of the main camera. The main camera is the only object with an "Audio Listener" component on it (go check), so it acts as our ears within a scene.

Don't forget to drag the rupee sound clip into the Collector component's new field--

![](http://bit.ly/2h1AZ5Y)

# In Conclusion...


[[Contents|Zelda Template Tutorial]] - [[Previous Section|zelda_t6]] - [[Next Section|zelda_t8]]
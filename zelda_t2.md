# Instantiating the Game World Into a Scene
In this tutorial, we will use the template to generate our game world quickly.

## Obtaining the Template
The P1 Zelda Template may be obtained by visiting canvas and going to Files -> p1. Click the download button in the corner of the page 

![](http://bit.ly/2zL54ze)

### What is a unitypackage?
Think of UnityPackages as convenient, re-usable, Unity-oriented zip files. These files package up assets from a unity project (scripts, audio files, art, scenes, prefabs, etc) and may be exported and imported into other projects, providing a convenient way to distribute code and assets.

## Importing the Template Package
Once the unitypackage has finished downloading, double click the file to automatically launch Unity.
Create a new project (if one isn't already open in unity). This window should pop up--

![](https://i.imgur.com/QfukCe7.png)

### What's the "Import Unity Package" window for?
This window allows you to see everything within the unitypackage before you import it. You may de-select the check boxes next to assets if you don't want them.

Click "Import". Since new assets are added to the project, you'll need to wait for Unity to finish compiling the new code, configuring the new assets, etc.


## Generating the world.
A new "Tutorial" scene was included in the unitypackage you imported. Find it in your project pane and double-click it. This will open the scene up in your Scene view.

![](https://i.imgur.com/DQkbgp2.png)

### What are these weird things in the scene?

In the "Tutorial" scene, you should find an oddly-textured ball centered between some blocks. What could it mean?

![](https://i.imgur.com/glfSicx.png)

Run the game. You should see this--

![](https://i.imgur.com/EgLHllU.png)

With the game running, mess around a bit. Try...
1. Using the arrow keys to slowly move the ball. Run into one of the blocks.
2. Press the space bar a few times.
3. Heed the tips in the UI.

If you want to know how to do the screen-shake effect, the red-ball collision effect, or the moving UI box, take a good look at the "Camera Container", "TUTORIAL_494FunBall", and "TUTORIAL_MessagePanel" objects in the hierarchy view, respectively.

### Prepare Project for Version Control
As a two-person project, P1 can benefit greatly from proper version control usage. Read and perform the ["Setting up version control" section from this tutorial](https://tbartl.github.io/EECS-494-Metroid-Tutorials/01-ProjectSetup#setting-up-version-control), then come back.

### Create our Dungeon Scene
1. Click the File -> New Scene menu item.
2. Save the scene (ctrl-s) (do this often!)
3. Click the 494 -> Parse and Generate Map menu item.
4. Click the Input Map Texture box (the dark box that says "None (Texture 2D)").
![](https://i.imgur.com/mUNdktP.png)
5. In the "Select Texture2D" window that appears, select the "ZeldaMap" PNG file (this is the file shown in part 1 of the tutorial!).
6. Click "Generate" (wait for a few moments. The console view should say "Map Generation Successful!")
7. Double click the new "Level" object in your Hierarchy view. You should see--

![](https://i.imgur.com/ZPvy2Y4.png)

Toggle the small "2D" button in the top-left of the Scene view to get a convenient 2D-perspective on the scene.

![](https://i.imgur.com/V09P86Z.png)

Zoom in (scroll wheel), click on a tile, and realize that the PNG you provided earlier has been broken up into discrete objects!

![](https://i.imgur.com/1igxz7G.png)

In the hierarchy, you can see that...
1. There are many of these tile objects
2. They are organized into rooms
3. They are ALL instances of a generic Tile_NONE prefab (click "Prefab -> Select" in the Inspector view to see this).

![](http://bit.ly/2x1hXE7)

# In Conclusion...
What used to take students days-- the splitting of a dungeon .PNG into tile gameobjects-- has taken us less than 30 minutes. In the next part we will create a Player GameObject to inhabit this new world.

[[Contents|Zelda Template Tutorial]] - [[Previous Section|zelda_t1]] - [[Next Section|zelda_t3]]
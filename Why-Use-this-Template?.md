# Motivation for P1
EECS 494 is the only game-development course at the University of Michigan. This fact forces the course to meet particular objectives in a small portion of time.
1. Introduce entirely new game-dev technologies (Unity, various content tools, etc) to students.
2. Introduce entirely new game-dev concepts (design, analysis frameworks, playtesting) to students.
3. Prepare students for a game-dev career.

At the University of Michigan, we have three months to meet these objectives, whereas at MSU or lawrence tech, these objectives may be met over the course of several courses.

Project 1 is dedicated to game-dev technology, removing any design considerations from the students.

# History of P1
Take a look at this image of Zelda's first dungeon.

![](https://www.zeldadungeon.net/Zelda01/Walkthrough/02/Eagle-Map.png)

If you zoom in, you'll see that the dungeon is comprised of small, 16x16 pixel "tiles". There are 2,992 of them, and in the past, students needed to create each one of them separately. Clicking and dragging a "Tile" prefab into the scene 2,992 times. Aligning them perfectly. It was tedious work that imparted no wisdom-- a waste of time.

The P1 Zelda template solves this problem in seconds.

# Benefits of the P1 Zelda Template
The P1 Zelda template removes much of the tedium from Project 1. It does so via two new, custom editor features, both of which may be seen in the screenshot below, and accessed via the new "494" menu option in Unity.

![](http://i.imgur.com/5D8qulF.png)

### 1. "Parse and Generate Map"
The 494 Template provides new menu options within Unity, that allow students to automatically place every tile in a dungeon, using only a PNG of the dungeon. In the past, recreating the entire dungeon involved clicking and dragging a tile object into the scene 2992 times (17 rooms x 11 x 16 tiles per room). Comparatively, the "494 Map Generation" menu option does the same, and requires only 3 clicks. This operation only needs to be performed once, and will disappear after using it.
### 2. The 494 Modify Prefabs Feature
When looking at Zelda's first dungeon, it becomes immediately clear that there are only a small number of object types that make up the dungeon (for instance, floor tiles, wall tiles, water tiles, pushable blocks, statues, doorways, locked doors, etc). An experienced Unity programmer would want to make a prefab for each tile type, and then disperse them throughout the map. The "494 Modify Prefabs" menu option automatically distributes the proper prefabs into the map once they are created.

# In Conclusion...
In this section, we motivated usage of the P1 Template. In the next part, we'll obtain the template and put it to use generating our map.

[[Contents|Zelda Template Tutorial]] - [[Next Section|Instantiating the Game World Into a Scene]]
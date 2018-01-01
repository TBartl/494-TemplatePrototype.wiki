# UI

In the hierarchy view, click Create -> UI -> Panel--

![](http://bit.ly/2h2d3jd)

Rename the new panel object "ScorePanel". In the inspector, give the panel the following values--

![](http://bit.ly/2h1ykcu)

You should see something like this in the Game view--

![](http://bit.ly/2h2Bv3L)

Click on the Canvas gameobject in the hierarchy view, and change its Canvas Scaler component to "Scale with Screen Size"--

![](http://bit.ly/2h2E31O)

This will prevent the UI elements from changing size if the resolution of the game changes (which happens when you leave the editor and play via desktop executable or mobile app).

Right click on the ScorePanel gameobject in the hierarchy view. Click UI -> Text.

![](http://bit.ly/2h2E71y)

You should be able to see a faint piece of text in the middle of the black panel. Adjust the size and color of the text label to make it more visible.

![](http://bit.ly/2h2LSob)

We need this text gameobject to display the number of rupees the player has at runtime. To do this, let's give the text object a new custom mechanic. Title it "RupeeDisplayer"--

![](http://bit.ly/2h2M5HZ)

This component takes an Inventory component from the inspector, so drag the player gameobject into that field. If the RupeeDisplayer isn't compiling, make sure you are "using UnityEngine.UI" as in line 4 above.

![](http://bit.ly/2h33lgs)

Play the game and verify that the text gameobject shows the number of rupees the player is carrying.



[[Contents|Zelda Template Tutorial]] - [[Previous Section|zelda_t5]] - [[Next Section|zelda_t7]]
# Creating the Player Prefab
Now that the dungeon tiles have been generated, let's create a player GameObject so players can interact with the dungeon.

## Creating the GameObject.
In your Hierarchy view, click Create -> Create Empty. This creates an empty gameobject with almost no components (all gameobjects must have a Transform component, so they can be somewhere, with some orientation and scale, in the scene).

![](http://bit.ly/2zUa1ES)

Right click the new "GameObject" object in the hierarchy, and rename it "Player". Double click the "Player" GameObject in the hierarchy to focus on it in the Scene View. You should see...

![](https://i.imgur.com/KdpiJMN.png)

Erm...nothing.

If you look in the inspector, you'll see that the only component the Player GameObject has is a "Transform" component. There's no component related to rendering / visualization, so we wouldn't expect it to have any visuals!

1. Add a SpriteRenderer component.
2. The SpriteRenderer component, by default, has no idea what to draw. In the Sprite Renderer component (within the inspector), find the "Sprite" field, and click the little circle across from it.

![](https://i.imgur.com/kVSq3n8.png)

3. Select "link_sprites_0"

The Player GameObject's SpriteRenderer component is now rendering the "link_sprites_0" sprite, allowing us to see it!

![](https://i.imgur.com/3nedbwY.png)

If we toggle 2D mode off in our scene view, something odd happens...

![](https://i.imgur.com/KCDnNOJ.png)

Link has fallen behind a block tile! This is happening because the block and player gameobject are at the same z-position in the scene, and Unity has no idea which one should be in front. This is a classic problem in computer graphics called ["Z-Fighting"](https://www.wikiwand.com/en/Z-fighting). We can tell Unity how we want to order sprites via the SpriteRenderer Component's "Order in Layer" property. Set it to 1 on the Player GameObject.

![](https://i.imgur.com/xcy1G17.png)

This results in the intended rendering behavior.

![](https://i.imgur.com/qn6kycx.png)

## Prepping the Camera

If you run the game, there's a chance you'll see this...

![](http://bit.ly/2vOCHjO)

The weird horizon-like background is Unity's default Skybox. Ideally, players should never see the skybox, as the camera should remain looking exclusively at the dungeon and its tiles. Let's change the skybox to an annoying red instead, such that if we see it, we'll know there's a bug. 

On the Camera GameObject, set the "Clear Flags" field to "Solid Color", then change the "Background" field to red.

![](http://bit.ly/2vOETbg)

Now move the Camera gameobject and the Player gameobject into the first dungeon room, like so--

![](http://bit.ly/2vOAmp4)

If you play the game, you'll notice the annoying red of the background. You may also notice how the camera is showing far more than the first room. These are problems we can fix by tweaking some properties of our camera.

### Using an Orthographic Camera
Our camera is "perspective" at the moment. This means that its viewing frustum (the white lines coming out of it) is pyramid-shaped--

![](http://bit.ly/2vOB71j)

This is great for 3D games, as perspective cameras have field-of-view, which makes depth perception easier.

This is a 2D game though, so we're better off with an orthographic camera. Make the change.

![](http://bit.ly/2vOASn0)

![](http://bit.ly/2vOz9hz)

### 256:240 Aspect Ratio

The NES system originally output video data in 256x240 pixel grids. We can emulate this with a 256:240 aspect ratio.

![](http://bit.ly/2vOSK19)

We're getting close!

![](http://bit.ly/2vPpYgV)

### Sizing and moving the camera

In order to display all of the current room, we'll need to increase the size of the camera's viewing area, and adjust it to line up well with the room. We can do so via the "size" property of the Camera GameObject's Camera component--

![](http://bit.ly/2vOW2RZ)

If you recall from Zelda, the top portion of the screen will be covered in UI, so don't worry about it for now.

### Turning off Anti-Aliasing

Anti-Aliasing is a computer graphics technique that aims to "soften" jagged-looking edges when objects don't perfectly align with a display's pixel grid. Here's an example--
![](https://qph.ec.quoracdn.net/main-qimg-10856ecbea4f439fb9fb751d41ff704a)

As it turns out, anti-aliasing isn't useful in pixel-art games, and can lead to some nasty artifacts. You may have noticed the nasty "tear" that sometimes occurs between our tile objects--

![](http://bit.ly/2x2xHa6)

We can remove this nasty visual artifact by disabling anti-aliasing (and to be clear, most 3D games benefit greatly from having it!). To do so, go to Edit -> Project Settings -> Quality, and adjust the "Anti Aliasing" field in the inspector.

![](http://bit.ly/2x1VPtf)

![](http://bit.ly/2x2ow9A)

Nice!

# In Conclusion...

In this section we created a new player-avatar gameobject and set up our Main Camera to properly display the world. In the next section, we will breathe life into our player gameobject via new, custom-made components.

[[Contents|Zelda Template Tutorial]] - [[Previous Section|zelda_t2]] - [[Next Section|zelda_t4]]
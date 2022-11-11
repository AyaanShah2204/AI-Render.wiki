# Animation Rendering Instructions

With AI Render, you can render animations with all the traditional Blender animation tools, in addition to being able to animate Stable Diffusion settings and even prompt text! 

You can also use animation for batch processing - for example, to try many different settings or prompts.

## Getting started

It's important to note that **AI Render has its own `Render Animation` button, which must be used**. Rendering an animation with Blender's built in Render Animation function will not trigger Stable Diffusion.

1. **Enable AI Render** in your scene like normal

2. In the AI Render panel, twirl down `Animation`, and then **set a path for your image frames**

3. _Optionally:_ **Animate your scene in Blender** like you normally would (animating objects, poses, camera moves, etc)

4. _Optionally:_ **Animate AI Render settings** (all settings are animatable, including prompt text; see below for more info)

5. **Set your start frame, end frame and step** in Blender like normal (under `Output Properties` > `Frame Range`)

6. **Click `Render Animation` in the AI Render panel** (**Important:** You must use AI Render's button, not Blender's standard animation rendering)

Your frames will be rendered one by one in Blender and then sent to Stable Diffusion. Rendered images will be created in the path you set.

## Converting image sequence to video file

When animation rendering is done, you will have a sequence of still frames. To create a video file, use Blender's Video Sequencer like you normally would for converting an image sequence to a movie. 

If you haven't done video editing in Blender before, see [Blender's manual](https://docs.blender.org/manual/en/latest/render/output/animation.html#frame-sequence-workflow), starting on Step 8, or follow a [YouTube tutorial](https://www.youtube.com/watch?v=85zfrizPR1w).

_More instructions / images coming soon_

# Animated Prompts

In AI Render, twirl open the `Animation` panel and check `Use Animated Prompts`. Then click `Edit Animated Prompts` and you will see a text editor in the AI Render workspace. 

Use this text field to enter frame numbers and corresponding prompts. The frame number is the starting frame for that prompt. So for example, in this text:

```
1: A cactus in a blue sand desert on Mars
20: A man on the horizon of a pale blue salt dune
53: Surreal spaceship melting into an hourglass
```

...this would use the prompt "A cactus in a blue sand desert on Mars" for frames 1-19, and then the prompt "A man on the horizon of a pale blue salt dune" for frames 20-52, and so on.

_More instructions coming soon!_


# Animation Tips

...coming soon!
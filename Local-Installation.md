# Instructions for running Stable Diffusion locally

## Intro

"**Local Installation**" means that you are running Stable Diffusion on your own machine, instead of using a 3rd party service like DreamStudio. Running locally gives you the ability to create unlimited images for free, but it also requires some advanced setup and a good gpu.

Currently, AI Render only integrates with `Automatic1111's Stable Diffusion Web UI`. And their code is changing almost daily, so there's a good chance you will need to update it or install it fresh, if you already have it on your machine.

## Disclaimer

**This page will soon have more detailed instructions...** At the moment, this is meant for users who know their way around `git`, etc. 

Please test this beta release of AI Render and submit an issue if it isn't working. Or consider [contributing](https://github.com/benrugg/AI-Render/blob/main/CONTRIBUTING.md) to improve the Automatic1111 integration or add other local Stable Diffusion installations.

## Instructions

1. [Get this version of AI Render](https://github.com/benrugg/AI-Render/files/9842829/AI-Render-v0-3-3.zip) (not publicly released yet). Install it and restart Blender

2. Install the [Automatic1111 Stable Diffusion Web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) at commit f49c08e

3. Make sure Automatic1111 is running in a terminal (`./webui-user.bat` or `./run_webui_mac.sh`)

4. In the add-on preferences for AI Render, enable Local Stable Diffusion

When you render, you should see the progress in the Automatic1111 terminal, and the output image should be pulled in to Blender when it's done!

## Contributing

The way I integrated Automatic1111 is pretty brittle. As far as I can tell, they don't have an actual API yet for img2img. If anyone knows otherwise, please tell me! And if you have the python/Blender skills to help me get all the API calls running asynchronously, I would LOVE that help, too.

# Instructions for running Stable Diffusion locally

## Intro

"**Local Installation**" means that you are running Stable Diffusion on your own machine, instead of using a 3rd party service like DreamStudio. Running locally gives you the ability to create unlimited images for free, but it also requires some advanced setup and a good gpu.

Currently, AI Render only integrates with `Automatic1111's Stable Diffusion Web UI`. And their code is changing almost daily, so you will need to update it to the latest version.

## Disclaimer

_Setting up Stable Diffusion locally is for advanced users. There are a number of steps, and you may have to do some serious troubleshooting! You will also need to know your way around a Terminal, or be willing to do a lot of googling._

## Instructions

1. Get the latest version of AI Render (on [Blender Market](https://blendermarket.com/products/ai-render), [Gumroad](https://airender.gumroad.com/l/ai-render) or the [releases page](https://github.com/benrugg/AI-Render/releases)). **Install it and _restart Blender_.**

2. If you **DON'T** have the Automatic1111 Stable Diffusion Web UI installed:

    1. Install the [Automatic1111 Stable Diffusion Web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui). Follow all the installation instructions on their page, and make sure you can see it successfully running in a web browser. (You can then close the web browser).
    2. In the Automatic1111 terminal window, quit the web server and keep the terminal window open.

3. If you **DO** already have the Automatic1111 Stable Diffusion Web UI installed:

    1. Open a terminal window and `cd` to the web ui directory (wherever you previously installed it).
    2. Make sure the web ui is not running.

4. In the terminal window, in the Automatic1111 directory, run this command to make sure you've got the latest version: `git pull`

   _Note:_ If this doesn't run successfully, you'll need to do a fresh reinstall Automatic1111. (Copy the 4gb model weights file out first, so you don't have to download it again)

5. In the terminal window, update the Automatic1111 config so it starts its API:

    - **On Windows:**
        1. Run `notepad.exe .\webui-user.bat`
        2. In Notepad, change `set COMMANDLINE_ARGS=` to `set COMMANDLINE_ARGS=--api` ![webui-user screenshot](https://user-images.githubusercontent.com/1221274/197630848-7fbc7552-e2aa-4be6-8d02-e83477d23839.png)
        3. Save the file and close Notepad

    - **On Mac:**
        1. Run `vi run_webui_mac.sh`
        2. Find the line that starts with `python webui.py` and add ` --api` right after it. (In vim (the text editor), type `a` to enter edit mode. Then add ` --api` to the right place) <img width="1074" alt="run_webui_mac screenshot" src="https://user-images.githubusercontent.com/1221274/197630998-8b7cedd5-b010-4c38-ac53-8540e45c02c5.png">
        3. Save the file by hitting the `ESC` key, then typing `ZZ` (holding `Shift`)

    - **On Linux:**
        1. Run `vi webui-user.sh`
        2. Change `export COMMANDLINE_ARGS=""` to `export COMMANDLINE_ARGS="--api"` (In vim (the text editor), type `a` to enter edit mode. Then add ` --api` to the right place) <img width="1074" alt="webui-user screenshot" src="https://user-images.githubusercontent.com/1221274/197631753-6cefd5c6-767c-4562-a8ac-38ec84dd7c63.png">
        3. Save the file by hitting the `ESC` key, then typing `ZZ` (holding `Shift`)

6. Start the Automatic1111 server, using the user script you just edited:

    - **On Windows:** Run `.\webui-user.bat`
    - **On Mac:** Run `./run_webui_mac.sh`
    - **On Linux:** Run `./webui-user.sh`

7. In Blender, in the add-on preferences for AI Render, enable Local Stable Diffusion. Make sure the settings match what you saw in Automatic1111. <img width="727" alt="AI-Render Preferences" src="https://user-images.githubusercontent.com/1221274/197632937-44c9bfa0-8e2f-4a03-b5c5-903e5a744bbd.png">

You're ready to go! 

When you render, you should see the progress in the Automatic1111 terminal, and the output image should be pulled into Blender when it's done.

## Troubleshooting

- For issues when installing Automatic1111's Stable Diffusion Web UI, please [see their wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki) or other [installation tutorials](https://www.reddit.com/r/StableDiffusion/comments/xle3uw/stable_diffusion_automatic1111_full_installation/).

- If the Web UI installed successfully, when it's running, you should be able to see it at http://127.0.0.1:7860/. If you can't see it, it's not installed correctly, or it's not running.

- If you don't see the preferences in the add-on preferences screenshot above, **make sure to restart Blender** after installing the latest AI Render release.

- If you see this error: `Received an unexpected response from the Automatic1111 Stable Diffusion server`, your version of the Web UI is either too old or too new. Run these commands in the terminal (in the web ui directory), and make sure they are successful:

    1. `git pull`
    2. `git checkout df0a1f8`

- If you see this error: `It looks like the Automatic1111 server is running, but it's not in API mode`, make sure to **carefully follow steps 5 and 6 above**. (As of the writing of these instructions, the Web UI doesn't start its API by default).

- Images come back all black: Something in Stable Diffusion isn't set up correctly. If you see the same results in the Web UI, then for sure it's something about your installation, and not an issue with AI Render. You'll need to search for help, unfortunately.

- Image generation is really slow or images come back garbled/noisy: Decrease your image size. Definitely don't do 1024x1024 if you are experiencing issues. Try 512x512 and then use an AI upscaler like https://www.upscale.media/.

***

If you are still having issues, please submit a [bug report](https://github.com/benrugg/AI-Render/issues/new?assignees=&labels=&template=bug-report.yaml). If have suggestions on how to improve these instructions, please submit a [feature request](https://github.com/benrugg/AI-Render/issues/new?assignees=&labels=&template=feature-request.yaml).

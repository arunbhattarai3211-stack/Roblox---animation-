# Blockbuster Studio

A lightweight, browser-based storyboard and animation maker for creating blocky, Roblox-inspired short videos. It uses original geometric characters and scenes rather than Roblox game assets.

## Run it

Open `index.html` in a recent desktop browser. No install, build step, or server is required.

## Make a video

1. Edit each scene's name, caption, action, world, duration, and face in **Scene setup**.
2. Add scenes with the `+` card in the storyboard, then click a card to edit it.
3. Customize the character colors and accessory.
4. Preview with **Play**; export with **Export video**. The browser downloads a `.webm` video.
5. Save/Open project downloads or loads a JSON project file.

Video export requires browser support for `canvas.captureStream()` and `MediaRecorder` (available in current desktop Chrome, Edge, and Firefox). Export is silent; this first version does not include audio, imported assets, or MP4 encoding. For sharing on platforms that require MP4, convert the WebM with a trusted video editor.

## Random joke generator

Open `joke-generator.html` to use the standalone joke generator. It fetches random jokes from [JokeAPI](https://jokeapi.dev/) with safe mode enabled. You can choose a category, copy a joke, or share it using your browser's sharing options. An internet connection is required for the API.

## Notes

The project is a fan-made animation tool and is not affiliated with Roblox. Use original or properly licensed music, artwork, and character designs when publishing. Avoid implying endorsement by Roblox.

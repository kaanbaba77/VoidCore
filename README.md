# VoidCore 0.0.2 (early test version)

Runs language models on your own Windows PC and works out the fastest way to do it.

**[Download VoidCore-Setup.exe](https://github.com/kaanbaba77/VoidCore/releases/download/v0.0.2/VoidCore-Setup.exe)** (191 MB)

## Start

1. Open the downloaded file. It installs VoidCore, puts an icon on your desktop and starts it.
   VoidCore is not signed yet, so Windows may show a blue warning. Click "More info", then "Run anyway".
2. Click "Find models" and pick one. A thumbs up marks the version that suits your PC.
3. Click "Load model", then chat.

You need Windows 10 or 11 (64-bit), a recent graphics driver and at least 1.5 GB of free space, plus room for models.

## Graphics cards

- **AMD:** works right away through Vulkan, one card at a time. This is new and was not yet tried on a separate AMD card. There are no
  temperature readings yet.
- **NVIDIA (GTX 10 to RTX 50):** open Engines, then Updates, and get "llama.cpp - Stock" once (about 800 MB). It brings NVIDIA's libraries,
  which VoidCore's own faster engine needs too.
- **No supported card:** models run on the processor.

## Good to know

- Models and settings are kept in `%LOCALAPPDATA%\VoidCore`. To remove VoidCore, use Settings, Apps in
  Windows. Your models stay until you delete that folder.
- Once a day VoidCore looks on GitHub for new versions. You install one with a click under Engines, Updates. Nothing installs
  by itself, and you can turn the check off in Settings. Version 0.0.1 cannot do this yet: run the new installer once.
- VoidCore goes online to find and download models, drafts, pictures and engine updates. Your chats stay on your PC.
- If something fails, the file `%LOCALAPPDATA%\VoidCore\engine.log` usually says why. It can contain names of folders on your PC.

Third-party licenses are in the `licenses` folder of the installed app.

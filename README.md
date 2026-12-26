# VoidCore 0.0.12 (early test version)

Runs language models on your own Windows PC and works out the fastest way to do it.

**[Download VoidCore-Setup.exe](https://github.com/kaanbaba77/VoidCore/releases/download/v0.0.12/VoidCore-Setup.exe)** (209 MB)

## Start

1. Open the downloaded file. It installs VoidCore, puts an icon on your desktop and starts it.
   VoidCore is not signed yet, so Windows may show a blue warning. Click "More info", then "Run anyway".
2. Click "Find models" and pick one. A thumbs up marks the version that suits your PC.
3. Click "Load model", then chat. It starts with a safe setup. For more speed, click "Optimize" once: it tests what is fastest on your PC
   and saves the result.

You need Windows 10 or 11 (64-bit), a recent graphics driver and at least 1.5 GB of free space, plus room for models.

## Graphics cards

| Cards | What runs them | Tested on |
|---|---|---|
| NVIDIA RTX 50 | VoidCore's engine | RTX 5070 Ti |
| NVIDIA RTX 40, RTX 30, RTX 20, GTX 16, GTX 10 | VoidCore's engine | Not yet |
| NVIDIA Tesla V100 | VoidCore's engine | V100 |
| NVIDIA Titan V, Tesla T4, P40, P4 | VoidCore's engine | Not yet |
| AMD | VoidCore's engine through Vulkan | Not yet. An older version ran on an RX 9070 XT |
| Intel, or no supported card | The processor | Ryzen 7 9800X3D |

- **NVIDIA:** open Engines, then Updates, and click Update once to get the original llama.cpp (about 800 MB). It brings NVIDIA's libraries, which VoidCore's
  engine needs too. The driver has to be 528 or newer. Several cards can work together.
- **AMD:** works right away, one card at a time. Automatic picks the setup. Optimize tunes drafts and tests how much the processor should help.
  VoidCore's engine for AMD has fewer speedups than the one for NVIDIA, and there are no temperature readings yet. A recent driver
  matters: Adrenalin 26.10.1 or newer for RX 7000 and 9000. If a PC has both brands, only the NVIDIA cards are used.
- VoidCore's engine needs a processor with AVX2. Most Intel Core processors since 2013 and every Ryzen have it. On older ones
  models that fit run on Original.
- If you run VoidCore on a card that is not tested yet, please open an issue and say how it went.

## Engines

VoidCore picks one for each model. You never have to.

- **Stable** is VoidCore's own engine with all its speedups. It comes with VoidCore and changes only when VoidCore is updated.
- **Frontier** is a newer build of it for NVIDIA cards, for models Stable doesn't know yet. It only appears when there is one, and says which speedups
  are off.
- **Original** is llama.cpp as its developers publish it. It runs models that are too new for the other two, and steps in if they fail.

**Direct** is a fourth one, made only for Qwen4 35B A3B. It needs an NVIDIA RTX 50 card or a Tesla V100 with 12 GB or more, about 32 GB of
RAM and a processor with AVX2. In Discover, choose "Direct · Qwen4" next to Search, pick a model and prepare it. That downloads the
model and its draft and builds a fast copy, so it needs about 60 to 75 GB on your SSD. Anything else runs on the other engines.

## Models larger than your memory

- Models with experts (MoE) can be larger than your graphics memory and RAM together. VoidCore keeps the part that is always in use in
  memory and reads the rest from the SSD when it is needed. What it read stays in free RAM. The page says when that will be slow.
- Other models use all their weights for every word, so they have to fit in graphics memory and RAM.
- Automatic decides what goes where. To do it yourself, open Placement on the Models page and set a share for each card, RAM and the SSD.
  On AMD that is not possible for a model that also needs the SSD.

## Use it in other apps

- **Connect** gives coding tools and chat apps on your PC a local address for the model you loaded. Only your PC can reach it.
- One switch sets up OpenCode, and turning it off puts its settings back.
- A model can answer 1, 2 or 4 requests at the same time.
- Models that can see take pictures, in the chat and through Connect. They need an extra vision file, which VoidCore finds for you.

## Good to know

- Models and settings are kept in `%LOCALAPPDATA%\VoidCore`. To remove VoidCore, use Settings, Apps in
  Windows. Your models stay until you delete that folder.
- Once a day VoidCore looks on GitHub for new versions. A notice on the Models page tells you, and one Update button installs everything new. Nothing installs
  by itself, and you can turn the check off in Settings.
- VoidCore goes online to find and download models, drafts, pictures and engine updates. Your chats stay on your PC.
- If the window ever closes or flickers while an overlay tool such as RivaTuner runs, exclude `VoidCore.exe` and `msedgewebview2.exe`
  there.
- If something fails, the engine log usually says why. Open it under Settings, Engine log, or press Open log when a model does not load. It can contain names of folders on your PC.

Third-party licenses are in the `licenses` folder of the installed app.

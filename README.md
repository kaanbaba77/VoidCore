# VoidCore 0.0.63 (early test version)

Run local language models, choose a setup for your hardware, and work with files in a project folder.

**[Download VoidCore-Setup.exe](https://github.com/kaanbaba77/VoidCore/releases/latest/download/VoidCore-Setup.exe)** (444 MB)

## Start

1. This Windows preview is unsigned. Check the SHA-256 on the [release page](https://github.com/kaanbaba77/VoidCore/releases/latest) before running the installer. Open it to install and start VoidCore.
   On a new NVIDIA install, open **Engines → Updates** and get **llama.cpp · Original** once for the NVIDIA runtime libraries.
2. Click "Find models" and pick one. A thumbs up marks the version that suits your PC.
3. Click **Load model**, then chat. Use **Optimize** for a quick check or **Deep test** to compare more placements, drafts and kernels. A deeper search can find faster generation.

You need Windows 10 or 11 (64-bit) and a recent graphics driver. Allow about 4 GB of free space for installation and updates, plus room for models.

## New since 0.0.59

- **Concurrent dense** lets both GPUs work on the same feed-forward layer during generation. It supports compatible quantized dense GGUF models with separate SwiGLU projections. The full model must fit across two supported CUDA GPUs. Find it under **Models → Advanced → How it runs**.
- The setup page estimates the extra VRAM required. **Session history** shows how many layers shared work and how much memory the extra weights used.
- **Direct · Accelerated** now plans layer placement around the matching DFlash2 draft for Muse Glimmer 1.5 30B INT4 Q4_K and can adjust the proposal length between 7 and 15 tokens.

## Choosing a mode

On an RTX 5070 Ti and a 100 W Tesla V100, Automatic was slightly faster than Concurrent dense on our Muse mixed prompts and faster on the longer coding test. Results vary with hardware, context and GPU transfer speed. Different GPU calculations can change the wording of replies.

## Expert models and VLX4

- **Models → How it runs** lets you try **Direct · Dynamic experts** on supported Qwen4 35B and Qwen3.8 Flash Next setups. It tracks expert reuse to decide which weights to keep in VRAM. It requires a matching DFlash2 draft, a VLX1 expert pack and FP16 KV up to 8K.
- **Automatic** keeps fixed placement when all experts fit across both GPUs. Dynamic placement needs matching replies and a repeatable local advantage in Thorough testing.
- **Direct · NemoChonk** is an experimental option for the 95B Nano GGUF with a Q8_0 trunk and MXFP4 experts. It supports greedy text on one or two compatible GPUs. Use **Live experts** for MTP. Live experts was faster in our tests.
- **Session history** shows expert transfers or cache hits for the new workers. **VLX4** conversions let you choose a destination folder.

The Direct workers for these expert models target NVIDIA SM70 and SM120. Other configurations can keep using the existing engines.

## Low-memory setups

- **Deep test for low-memory PCs** compares four ways to run eligible mapped models. Choose **Automatic** in Models and click **Deep test** next to **Mapped experts**. VoidCore measures prompt processing and generation, then saves a choice for the current model and hardware. Open **Why this setup?** to see all four results.
- **Hardware** shows RAM-to-GPU speed, cache activity and transfer decisions for each supported CUDA Live experts device.
- **Session history** includes CPU threads, prompt lookup and storage settings for mapped models.

## Workspace

**Workspace** gives you a local coding assistant with a project checklist, staged edits, test results and page previews. Load a compatible model, open a trusted folder, then choose Chat, Plan or Agent. Built-in works without OpenCode. Some specialized engines support ordinary chat only.

- **Ask** is the default. In Agent mode, click Ask and choose **Enable Auto** to run supported tests and local HTML previews without repeated prompts. Built-in and managed OpenCode edits still require review.
- **Verify** is separate. Turn it on to check staged changes and attempt repairs. The agent can test Python and JavaScript and interact with a local HTML page. Use **Load with vision** for screenshot input if a matching projector is available.
- **OpenCode** lets you choose Desktop, Native or Managed. Desktop keeps your browser and account profile. Native uses an installed CLI and works directly on disk. Managed uses a separate runtime with changes staged for review.
- **Native Auto** requires separate confirmation after you trust a folder. Commands can run with your Windows account and affect files outside that project. Review permission settings before using it. Other requests still prompt. Leaving Native mode clears Native Auto. Closing the folder or quitting VoidCore clears both Auto choices.
- **Memory planning** accounts for separate draft buffers. Compatible Live experts sessions can resize their CUDA expert cache while running. Check Hardware for the current placement and free VRAM.

## Graphics cards

| Cards | What runs them | Tested on |
|---|---|---|
| NVIDIA RTX 50 | VoidCore's engine | RTX 5070 Ti |
| NVIDIA RTX 40, RTX 30, RTX 20, GTX 16, GTX 10 | VoidCore's engine | Not yet |
| NVIDIA Tesla V100 | VoidCore's engine | V100 |
| NVIDIA Titan V, Tesla T4, P40, P4 | VoidCore's engine | Not yet |
| AMD | VoidCore's engine through Vulkan | Ryzen 7 9800X3D integrated graphics with SmolLM2 135M. Discrete Radeon testing is still needed |
| Intel, or no supported card | The processor | Ryzen 7 9800X3D |

- **NVIDIA:** open Engines, then Updates, and click Update once to get the original llama.cpp (about 800 MB). It brings NVIDIA's libraries, which VoidCore's
  engine needs too. The driver has to be 528 or newer. Several cards can work together.
- **AMD** uses the included Vulkan engine. On PCs with both AMD and NVIDIA, unload the model and choose **Hardware → GPU backend → AMD Vulkan** to switch for this session.
  VoidCore's engine for AMD has fewer speedups than the one for NVIDIA, and there are no temperature readings yet. A recent driver
  matters: Adrenalin 26.10.1 or newer for RX 7000 and 9000. AMD and NVIDIA GPUs cannot run one model together.
- VoidCore's engine needs a processor with AVX2. Most Intel Core processors since 2013 and every Ryzen have it. On older ones
  models that fit run on Original.
- If you run VoidCore on a card that is not tested yet, please open an issue and say how it went.

## Faster loading

- **Automatic** rechecks the available memory and can reuse a matching launch plan.
- **Prepare** builds an optional compressed output layer in the background for eligible models. You can set a disk budget or cancel preparation and load the original weights.
- After a failed GGUF launch, **Safe load** tries Original with 2K context, FP16 cache and no draft. Your saved settings stay unchanged.

## Benchmark and Chat

- In **Models**, choose an unloaded GGUF and click **Benchmark**. Compare three fixed prompts against Original. Choose standard, long prompt or sustained generation and optionally measure reload time. **Copy report** includes hardware and timings, without chat text or file paths.
- Use the document button in **Chat** or drop in UTF-8 text, code, logs, CSV or JSON. The limit is six files and 256 KiB combined per message. Attachments are read-only and use model context. Saved history omits file contents, though answers can quote them.
- **Find passages** lets you review relevant excerpts from text attachments before sending them. Add a compatible local embedding GGUF with pooling metadata, up to 512 MiB. Search compares CPU and integrated Radeon speeds when available and can run alongside CUDA inference.
- **Disk prompt cache** is experimental and off by default. It can save up to 1 GiB of unencrypted prompt data, including attachments and connected app requests. Clearing chats leaves the cache intact. Unload the model and use **Settings → Stored prompt data → Clear cache** to remove it.

## Running a large model with limited memory

On a small NVIDIA GPU, start with **Automatic**, one request, 4K context and **No draft**. Keep the model on a local SSD. **Mapped experts** can run expert weights on the CPU while the GPU handles attention. The adaptive expert cache supports compatible GGUF mixture-of-experts models with an AVX2 processor and a matching engine, either Original b13712 on a single NVIDIA GPU or compatible AMD Stable setups. Other configurations keep their existing loading options.

Deep test compares the adaptive cache with a smaller cache, Windows file caching and a wider SSD read queue. It also checks thread counts and, when supported, spare GPU memory and short prompt lookup. This can take several model reloads. Ordinary loads reuse the saved result when it still applies. Speed depends on available RAM, CPU and storage. A separate draft model stays off for mapped experts.

Use **Full plan** on Models to inspect the cache limit and storage sample. The first speed estimate is approximate. **Hardware → Memory budgets** lets you leave RAM or VRAM free for other apps.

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
- **Connection setup** can add VoidCore to OpenCode while keeping your default model and title provider. Use **Browser & sign-in** for help with the Desktop profile.
- A model can answer 1, 2 or 4 requests at the same time.
- Models that can see take pictures, in the chat and through Connect. They need an extra vision file, which VoidCore finds for you.

## Good to know

- Models and settings are kept in `%LOCALAPPDATA%\VoidCore`. To remove VoidCore, use Settings, Apps in
  Windows. Your models stay until you delete that folder.
- Once a day VoidCore looks on GitHub for new versions. A notice on the Models page tells you, and one Update button installs everything new. Nothing installs
  by itself, and you can turn the check off in Settings.
- VoidCore goes online for model and software downloads and updates. Built-in inference runs locally. Connected applications, external providers and commands can send data off your PC according to their settings.
- If the window ever closes or flickers while an overlay tool such as RivaTuner runs, exclude `VoidCore.exe` and `msedgewebview2.exe`
  there.
- Under **Settings → Session history**, expand a session and choose **Copy report**. The most recent 40 summaries share up to 128 KiB. Reports include model names and hardware details and exclude prompts and replies. You can pause recording or clear the summaries.
- If a configuration is blocked before launch, use **Save report** on Models. Review raw engine logs for personal file paths before sharing.

See the installed licenses folder and the Three.js notices in app/out/browser-libs.

# VoidCore

Run local language models on Windows. Download a model, let VoidCore fit it to your hardware, then chat or work on a project with the built-in coding agent.

**[Download VoidCore for Windows x64](https://github.com/nvoided/VoidCore/releases/latest/download/VoidCore-Setup.exe)** · [Latest release and checksum](https://github.com/nvoided/VoidCore/releases/latest) · [Report a problem](https://github.com/nvoided/VoidCore/issues/new)

Windows 10 or 11 · Early preview · NVIDIA, AMD Vulkan or CPU

## What's new in [0.0.103](https://github.com/nvoided/VoidCore/releases/tag/v0.0.103)

- **Follow subagents live.** Open **Subagents** with **Ctrl+Shift+U**. Select a helper to see its assignment, messages, available thinking and tool results. Stop one helper while the others continue.
- **Work across folders.** Create a named project with **Projects → +**. Add source folders, choose their permissions and start a chat in a writable folder. Chats are grouped by their working folder.
- **Pick up where you left off.** Pin or archive conversations, search a project and recover unsent text when enabled. The agent can keep a checklist above the prompt as it works.
- **Read Markdown and math.** View tables, code and equations in replies. Open a Markdown file in **Files** and choose **Preview**.
- **Tune local models.** Open **Models → Advanced → Manual tuning** to adjust supported settings. Review memory warnings before loading and compare the requested and actual setup in **Performance Inspector**.

## Run your first model

1. **Install VoidCore.** The preview installer is unsigned. Compare its SHA-256 with the checksum on the [latest release](https://github.com/nvoided/VoidCore/releases/latest) before running it. Allow about 4 GB for installation and updates, plus space for models.
2. **Set up your hardware.** On a new NVIDIA install, open **Engines → Updates** and download **llama.cpp · Original** once. It supplies the NVIDIA runtime libraries. The AMD Vulkan engine comes with VoidCore.
3. **Choose a model.** Search **Discover** or paste a Hugging Face link. A thumbs-up marks a recommended version for your PC. You can also add a GGUF file you already have.
4. **Start chatting.** In **Models**, leave the engine on **Automatic** and click **Load model**. Open **Chat** and send a message. Once the model and required runtime are installed, you can run inference offline.

## Try the coding agent

Load a model that supports tool calls, open **Chat**, select **Agent** and choose an empty folder you trust. Keep **Ask first** on for your first project. The built-in agent works without OpenCode. If your engine only supports chat, switch to a compatible llama.cpp engine in **Models** and reload.

> Build a single-file HTML habit tracker that works offline. Let me add a habit, mark it complete, and undo it. Open it in the browser, try all three actions, and tell me what you observed.

Use **+** in the right panel to open **Browser**, **Files**, **Changes**, **Terminal** or **Background tasks**. Expand a command to see its output. For visual feedback, use a vision-capable model with **Vision** enabled.

| To do this | In VoidCore |
| --- | --- |
| Correct a running task | Send a message when **Steer** is available. Use **Queue next** for a separate follow-up. |
| Watch the agent test a page | Turn on **Follow agent**. In offline previews you can pause, step forward or capture four frames. |
| Resume another task in the same folder | Select the chat under the folder name. Finish or stop the active task and running terminal commands before switching. |
| Find an earlier decision | Select **… → Search project chats** beside a project to search its saved messages. |
| Keep a project instruction handy | Right-click a message, review the note and pin it to the project. Automatic compaction keeps recent messages and pins in context while saved history stays searchable. |
| Add a skill | Open **Connect → Skills**. Preview a local `SKILL.md`, folder or public GitHub pack. Enable the skills you want and type `/` in Agent to use them. |
| Connect a tool | Open **Connect → MCP servers → Add server**. You can enable or disable individual servers. |

**Delegate part of a task**

In Agent mode, start a message with `/subagents` to allow helpers for one turn. For ongoing delegation, select **Ultra** in the thinking menu. Choose up to three read-only helpers and mix local and cloud models. Local helpers share the loaded model. Cloud calls can use credits or subscription allowance. The main agent receives the findings and handles edits.

**How folder access works**  
Chats share the original files on disk. Additional folders start read-only. While a folder is read-only, VoidCore disables unrestricted agent commands, MCP tools and external agents. Your own Terminal still runs as your Windows user. A saved change is visible to every chat in the folder. To keep unsent drafts across restarts, turn on **Settings → Chat → Restore unsent prompts**. Agent can search and edit large UTF-8 files in sections without attaching them manually.

**Before enabling Bypass permissions**  
Commands run as your Windows user and can affect files outside the project. **Bypass permissions** lets the agent write files and run commands without individual prompts. Supported dependency installs still ask for approval. Use Bypass only with folders and tools you trust.

## Understand performance

Start with **Automatic**. On the model page, select **Why this setup?** to see how VoidCore chose the configuration. **Find fastest setup** runs a short local comparison. **Advanced → Speed tests → Thorough** tries more options on supported models and may reload the model several times.

Open **Settings → This PC → Performance Inspector** after a reply. For an agent task, the latest reading can represent one model call within a longer turn.

| What you notice | What to check |
| --- | --- |
| A long wait before the first word | Compare time to first token, fresh prompt tokens and cached tokens. A long prompt can take time even when generation is fast. |
| Slow generation | Compare generation speed at similar context lengths. On supported expert models, inspect cache hits and transfers between memory and the GPU. |
| A setup that used to be faster | **Learn from speed** is optional. It compares similar replies locally and can reconsider slower automatic settings on a later load. It leaves manual choices and the running session alone. |
| A model that fails to load | For eligible GGUF models, **Try a safer setup** retries with Original, a smaller context and no draft. Your saved settings stay unchanged. |

For a controlled comparison, unload the GGUF model and choose **Advanced → Speed tests → Benchmark**. Compare three fixed prompts against Original and optionally measure reload time.

## Hardware and model guide

<details>
<summary><strong>Graphics cards and drivers</strong></summary>

| Cards | What runs them | Tested on |
|---|---|---|
| NVIDIA RTX 50 | VoidCore's engine | RTX 5070 Ti |
| NVIDIA RTX 40, RTX 30, RTX 20, GTX 16, GTX 10 | VoidCore's engine | Not yet |
| NVIDIA Tesla V100 | VoidCore's engine | V100 |
| NVIDIA Titan V, Tesla T4, P40, P4 | VoidCore's engine | Not yet |
| AMD | VoidCore's engine through Vulkan | Ryzen 7 9800X3D integrated graphics with SmolLM2 135M. Discrete Radeon testing is still needed |
| Intel, or no supported card | The processor | Ryzen 7 9800X3D |

- For NVIDIA, use a recent driver and allow about 800 MB for the first **Original** runtime download. Several compatible NVIDIA cards can work together.
- On PCs with both AMD and NVIDIA, unload the model and choose **Settings → This PC → GPU backend → AMD Vulkan** to switch for the session. Use a recent Radeon driver. AMD and NVIDIA GPUs cannot run one model together.
- VoidCore's optimized CPU engine requires AVX2. On older processors, try **Original** with a model that fits in memory.

</details>

<details>
<summary><strong>Choosing an engine and using two GPUs</strong></summary>

Leave the engine on **Automatic** to start. To try a specific engine, open **Advanced → Engine** on the model page.

- **Stable** ships with VoidCore and receives updates with the app.
- **Frontier** offers newer builds for supported NVIDIA setups. Check the engine page to see which optimizations are available.
- **Original** is upstream llama.cpp. It can support newer model architectures before Stable does.
- **Direct** offers specialized execution for selected models and hardware. The Direct setup for Qwen4 35B A3B requires a supported RTX 50 card or Tesla V100 with at least 12 GB of VRAM, about 32 GB of RAM and an AVX2 processor. Allow about 60–75 GB of SSD space for the model, draft and prepared copy. In Discover, choose **Direct · Qwen4** beside Search to find eligible versions.

### Two GPUs

- **Concurrent dense** lets both GPUs work on the same feed-forward layer during generation. It supports compatible quantized dense GGUF models with separate SwiGLU projections. The full model must fit across two supported CUDA GPUs. Find it under **Advanced → Engine** on the model's page.
- **Direct · Accelerated** plans layer placement around the matching DFlash2 draft for Muse Glimmer 1.5 30B INT4 Q4_K and can adjust the proposal length between 7 and 15 tokens.

On an RTX 5070 Ti and a 100 W Tesla V100, Automatic was slightly faster than Concurrent dense on our mixed Muse Glimmer prompts and faster on the longer coding test. Results vary with hardware, context and GPU transfer speed. Different GPU calculations can change the wording of replies.

</details>

<details>
<summary><strong>Expert models, VLX4 and faster loading</strong></summary>

- **Advanced → Engine** lets you try **Direct · Dynamic experts** on supported Qwen4 35B and Qwen3.8 Flash Next setups. It tracks expert reuse to decide which weights to keep in VRAM. It requires a matching DFlash2 draft, a VLX1 expert pack and FP16 KV up to 8K.
- **Automatic** keeps fixed placement when all experts fit across both GPUs. Dynamic placement needs matching replies and a repeatable local advantage in Thorough testing.
- **Direct · NemoChonk** is an experimental option for the 95B Nano GGUF with a Q8_0 trunk and MXFP4 experts. It supports greedy text on one or two compatible GPUs. Use **Live experts** for MTP. Live experts was faster in our tests.
- **Session history** shows expert transfers or cache hits on supported workers.

The Direct workers for these expert models target NVIDIA SM70 and SM120. Other configurations can keep using the existing engines.

**VLX4** stores the weights in a layout designed for SSD streaming. Choose where to save the copy. A compatible reader can use the verified VLX4 directly, and you can restore the original GGUF later. Performance depends on the model, engine and storage device.

**Files → Prepare for faster loading** builds an optional compressed output layer in the background for eligible models. You can set a disk budget or cancel preparation and load the original weights.

</details>

<details>
<summary><strong>Running a model with limited memory</strong></summary>

For a small NVIDIA GPU, start with **Automatic**, one request, 4K context and **No draft**. Keep the model on a local SSD. With supported mixture-of-experts models, VoidCore can keep frequently used weights in memory and read other experts from disk as needed. **Mapped experts** can run experts on the CPU while the GPU handles attention.

A thorough speed test compares the adaptive cache with a smaller cache, Windows file caching and a wider SSD read queue. It also checks thread counts and, when supported, spare GPU memory and short prompt lookup. This can take several model reloads. Ordinary loads reuse the saved result when it still applies. Speed depends on available RAM, CPU and storage. A separate draft model stays off for mapped experts.

Use **Files → Full plan** on the model's page to inspect the cache limit and storage sample. The first speed estimate is approximate. **Settings → This PC → Memory VoidCore may use** lets you leave RAM or VRAM free for other apps.

For supported CUDA **Live experts** sessions, the GPU cache can resize while running. Open **Settings → This PC** to see placement, free VRAM and available transfer measurements.

</details>

<details>
<summary><strong>Chat attachments, search and disk cache</strong></summary>

- Use the document button in **Chat** or drop in UTF-8 text, code, logs, CSV or JSON. Choose **Keep in Chat** for read-only text. This option uses model context and accepts up to six files totaling 256 KiB per message. Trusting the folder instead opens Agent with access to project files. Saved history omits file contents, though answers can quote them.
- **Find passages** lets you review relevant excerpts from text attachments before sending them. Add a compatible local embedding GGUF with pooling metadata, up to 512 MiB. Search compares CPU and integrated Radeon speeds when available and can run alongside CUDA inference.
- **Disk prompt cache** is experimental and off by default. It can save up to 1 GiB of unencrypted prompt data, including attachments and connected app requests. Clearing chats leaves the cache intact. Unload the model and use **Settings → Chat → Stored prompt data → Clear cache** to remove it.

</details>

## Cloud models and external agents

In **Connect → Cloud models**, connect a provider and choose which models to show in the composer. For API models, set both a monthly and a per-turn spending limit. These limits start at zero and use local cost estimates. Check your provider for actual charges. Subscription usage is separate.

In **Connect → External support**, connect a separately installed Codex or Antigravity CLI. These agents use their own tools and permissions in your trusted folder. Back up your work before starting. VoidCore Undo does not cover edits made by external tools.

## Use VoidCore with other apps

Open **Connect** to get a local address for the loaded model. **Connection setup** can add VoidCore to OpenCode while keeping your default model and title provider. Supported setups can serve one, two or four requests at a time. Vision models need a compatible vision file, which VoidCore can help you find.

## Updates, privacy and support

- VoidCore checks GitHub for updates daily by default. You choose when to install an update and can turn checks off in Settings.
- VoidCore stores its profile under `%LOCALAPPDATA%\VoidCore`. Uninstalling the app leaves downloaded models in place.
- Local models run on your PC. Choosing a cloud model or external agent can send prompts, conversation history, project context and tool results to the provider. Sharing screenshots of browser tabs with ChatGPT is off by default.
- Downloads, web browsing, connected applications, MCP servers and commands can also use the network.
- If an overlay causes flickering or closes the window, try excluding `VoidCore.exe` and `msedgewebview2.exe` from the overlay.

**[Report a problem](https://github.com/nvoided/VoidCore/issues/new)** with the VoidCore version, model, quantization, hardware and steps to reproduce it. For speed issues, use **Performance Inspector → Save report**. The report omits chat text, file paths, model names and GPU identifiers, so include the model and GPU names separately. For a blocked launch, use **Save report** on the model page. For earlier runs, open **Settings → App → Session history** and choose **Copy report**. Review any raw logs before sharing them.

Third-party licenses are in the installed licenses folder. Three.js notices are in `app/out/browser-libs`.

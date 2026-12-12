# RelityCLI

[Русский](README.md)

![RelityCLI chat with a file review card below the assistant reply](docs/screenshots/chat.png)

A local AI assistant for **macOS and Windows** with a desktop chat interface. RelityCLI runs GGUF models through `llama-server` and supports additional inference backends on Apple Silicon, including MLX, mtplx, and Edge0 Strata. It can work with files, run commands, transcribe speech, and read replies aloud.

> **Alpha.** This began as a personal assistant. Read the [security notes](#security) before using agent tools or pairing another device.

## About this project

This is my first substantial project. I used AI tools and agents to help develop much of the code, architecture, and documentation. I made it public to share my progress, get feedback, and give other people learning to build assistants something to explore.

## Features

- Local LLM chat, editable messages, persistent chat history and settings, and vision through a compatible GGUF model and `mmproj`.
- Live agent activity with token counts, expandable tool details, and streamed replies.
- Per-file review with added and removed lines. Changes from the latest agent run can be reverted or restored.
- Configurable agent tools for files, shell commands, Python, desktop actions, transcription, and asking a question through the UI.
- Wake-word activation and speech recognition with GigaAM or Vosk, plus text-to-speech.
- Local SQLite memory with multilingual MiniLM embeddings and BM25. Context compaction preserves visible chat history and lets the agent continue as the model window fills.
- Optional Telegram bot and personal Telegram account integration through Telethon.
- Temporary pairing to another computer on the local network, optional phone access through a Cloudflare Worker, and in-app GitHub updates.

## Interface

During a run, the activity line shows the current step and token counts. Expand it to inspect tool results. The light above the chat changes with the agent's activity, successful tool calls, and errors.

![Live agent activity, token count, and blue light above the chat](docs/screenshots/activity.png)

Open the file review to inspect a diff. A revert or restore is available for snapshots from the latest run in the current app session. If a file was edited outside RelityCLI after the snapshot, the app preserves the current file. The diff preview stays in chat history.

![File review with added and removed lines](docs/screenshots/file-diff.png)

[Settings screenshot](docs/screenshots/settings.png) · [Phone screenshot](docs/screenshots/phone.png) · [Phone setup guide](cloudflare/remote/README.en.md)

## Requirements

- **Windows** 10 or 11, x64. An NVIDIA GPU with CUDA is recommended for model acceleration.
- **macOS** 12 or later, Intel or Apple Silicon. Apple Silicon also supports alternative inference backends.
- A compatible [llama.cpp](https://github.com/ggml-org/llama.cpp) build with `llama-server` and a GGUF model sized for your machine.
- For optional Vosk speech recognition, use [vosk-model-small-ru-0.22](https://alphacephei.com/vosk/models/vosk-model-small-ru-0.22.zip) or [vosk-model-ru-0.42](https://alphacephei.com/vosk/models/vosk-model-ru-0.42.zip).

## Installation

### Windows

1. Open the [Windows installer workflow](https://github.com/NNalyx/RelityCLI/actions/workflows/windows-installer.yml), choose the latest successful run, and download `RelityCLI-Setup-Windows-x64` from **Artifacts**.
2. Run `RelityCLI-Setup-Windows-x64.exe` and open RelityCLI from the Start menu. Setup installs Python, Git, and WebView2 as needed.
3. On the model host, choose `llama-server.exe` and a GGUF model in setup. On a client PC, choose **Continue without a model**, then pair from **Settings → Other RelityCLI devices**. The client can use a model hosted on the other computer.

### macOS or source installation

```sh
git clone https://github.com/NNalyx/RelityCLI.git
cd RelityCLI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python jarvis_web_desktop.py
```

On Windows from source, activate the environment with `.venv\Scripts\activate` and install `requirements-windows.txt`. Select the server executable, model, and optional `mmproj` in the first-run setup. The desktop window opens the local frontend on port `8765`.

For Telegram access, use the integration settings. Bot tokens are stored in `jarvis_telegram_secret.json`. Personal account credentials and sessions are stored separately in `jarvis_telegram_account_secret.json`.

On the first search of a nonempty memory, FastEmbed downloads MiniLM in the background to `~/.cache/jarvis/fastembed` (about 250 MB). Later searches run offline on the CPU. Hash vectors and BM25 are available while the model downloads or if the download fails. Existing SQLite memory entries gain MiniLM vectors when first searched with it.

On Apple Silicon, **Settings → llama.cpp · Apple Silicon** can install a compatible official prerelease alongside existing versions. Restart RelityCLI to use the new build with upstream llama.cpp presets. For [Recursive Flint INT4](https://huggingface.co/RecursiveSI/flint-int4-gguf), use Apple Silicon with at least 48 GB of unified memory and enable Metal offload with `-ngl all`.

## Using two computers

Run RelityCLI on both computers on the same network. On the computer you want to control, open **Settings → Other RelityCLI devices → Show pairing code**. On the model host, refresh discovery, select the other computer, and enter the six-digit code. The code is valid for three minutes and can be used once. Pick the paired computer from **Run on** above the input.

Discovery uses Bonjour/mDNS. If discovery is blocked on your network, enter the other computer's address manually. A pairing is scoped to the current running session. With the model hosted on your Mac, the model, chat history, and file editing stay on the Mac. Desktop actions and system commands can run on the selected device.

## Web search

In **Settings → Integrations**, follow the setup steps shown for browser search. Browser integrations read the results returned in the browser and use its existing network connection, including a configured VPN.

The optional `find_person` tool uses the separate FindMine project to rank public profiles by username. Install FindMine with its own virtual environment under `~/PycharmProjects/FindMine` or set `FINDMINE_PROJECT_DIR` before launch.

## Updates

RelityCLI checks `origin/main` and can pull new changes and restart from the interface. The Windows installer includes a Git working copy, so in-app updates work there as well. To enable updates from a source install, clone the repository with Git. The app stores settings and chat history outside version control.

## Security

- The UI opens locally. Requests to the normal API require a random token generated at launch. The server also listens on LAN interfaces for device pairing.
- Pairing grants the peer access to the receiving computer's available tools. Pair only devices you own on a trusted network.
- Shell, Python and file tools act with the permissions of the local user. Run models you trust and keep the local server off the public internet.
- For phone access, Cloudflare terminates HTTPS and the Worker relays readable chat content when syncing is enabled. See the [phone setup guide](cloudflare/remote/README.en.md#data-access).

## Project layout

| Path | Role |
| --- | --- |
| `jarvis_web_desktop.py` | FastAPI and desktop webview |
| `index.html`, `app.js`, `app.css` | Shared chat interface |
| `jarvis_agent/`, `jarvis_tools/` | Agent loop and tools |
| `config_manager.py`, `jarvis_core/` | Presets, configuration, and shared state |
| `jarvis_memory/` | SQLite memory and local embeddings |
| `jarvis_voice.py`, `jarvis_tts/` | Speech recognition and playback |
| `jarvis_telegram.py`, `jarvis_mlx/` | Telegram bot and MLX backend |
| `cloudflare/remote/` | Phone relay, responsive UI, and setup guide |

## License

[MIT](LICENSE)

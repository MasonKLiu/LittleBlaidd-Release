<p align="center"><img src="images/blaidd-avatar.png" width="128" alt="Blaidd"></p>

# LittleBlaidd — Modular Live2D AI Desktop Pet User Manual

> **Languages**: [繁體中文](./README.md) ｜ **English** ｜ [日本語](./README.ja.md)  
> **Version**: `v0.6.2` ｜ **Platform**: Windows 10 / 11 (x64)  
> A lightweight, modular desktop companion built with Tauri v2 + Rust + React + PixiJS, debuting with **Blaidd the Half-Wolf** (*Elden Ring*). Characters, modular accessories, AI models, and trained voice packs are 100% hot-swappable without code changes.

> ⚠️ **Fan-work notice**: This is an unofficial, non-commercial fan creation based on *ELDEN RING*. It is not affiliated with, authorized, or endorsed by FromSoftware, Bandai Namco, or any other rights holder. The character "Blaidd" and related names and lore belong to their respective owners. This project is **completely free and has no commercial element whatsoever** (no sales, ads, in-app purchases, or paid sponsorships) and is for personal, non-commercial use only. Please do not use this app or its assets commercially. Rights holders with any concern may contact us via Issues and it will be addressed immediately.

## Download

Get the files from **[Releases](https://github.com/MasonKLiu/LittleBlaidd-Release/releases/latest)**:

| File | What it is |
| :--- | :--- |
| `LittleBlaidd_x.x.x_x64-setup.exe` | Windows 10 / 11 installer (Blaidd included) |
| `blaidd.lbchar` | Blaidd character pack (reinstall / update the character) |
| `blaidd-onnx-cpu-en.lbvoice` | Optional English Blaidd voice (CPU-only; see the voice section below). The GPT-SoVITS voice pack is not publicly distributed. |

> This repository only hosts installers and user guides — no source code.

---

## v0.6.2 Fixes

- Headpat ears now fold down as whole pieces instead of stretching into sharp points.
- New **character packs (`.lbchar`)**: drag one onto Blaidd, or use **Settings → Characters & Wardrobe → Choose character pack (.lbchar)**. Applies instantly.

## v0.6.1 Fixes

- Subtitles appear the instant the voice starts playing.
- Speaking / listening ripples now sit around the outside of the head instead of over the face.
- Fixed overlapping voice clips; global speech cooldown (no new click/headpat line while speaking or within 6 s).
- Expressions reset to calm after ~9 s idle; blush effect removed.
- Headpat: ears fold down flat and eyes close contentedly.
- AI persona mode is now the default and also answers clicks & headpats (existing settings migrated once).

## What's New in v0.6.0

- **72-layer Blaidd with articulated eyes & brows**: re-cut art (cape, tail, pouch, mouths) plus per-eye sclera, iris, pupil, glint, upper/lower lids, brows and closed / smile / squint eye shapes.
- **Eye rig & animation**: iris, pupil and glint follow the cursor together (±9 px x, ±5 px y), clipped to the eye white; blinks collapse the eye toward y=214 then swap to closed lids; smile eyes when happy or headpatted, squint when sleepy or proud, closed while asleep; brows react to mood, speech and listening (-10..+6 px, ±12°).
- **Character Studio** lists all 74 rig layers with new quick chips for irises, lids and brows; fallback sprites and covers regenerated.

## What's New in v0.5.0

- **Eye-tracking toggle fixed**: turning off cursor tracking now smoothly resets Blaidd's eyes and head to look straight ahead, while clicking, headpats, the right-click menu and dragging keep working (smart click-through is no longer tied to eye tracking).
- **Listening animation & FX**: when the mic hears you (push-to-talk, wake word or ambient mic reaction) Blaidd perks his ears, tilts his head and widens his eyes, with loudness-driven sound waves at his ears and a "Listening" level meter.
- **Speaking mouth & voice FX**: the mouth opens and closes with the actual voice loudness (even in happy/shy expressions), with voice waves and syllable sparkles radiating from the mouth.
- **Character Studio upgrade**: new Skeleton tab (drag or type exact positions for 12 joints in a parent/child hierarchy), precise per-layer transform (offset / rotation / scale / opacity, re-parent to another joint, numeric Pin/Tip, solo view), Animation tuning tab (speed, breathing, sway, blink, head-track, listen tilt, jaw amount + state previews) and JSON import/export.
- **Voice ↔ subtitle sync**: the bubble shows "thinking" until the voice clip actually starts, then types the subtitle out in step with the audio. English speech is split into sentences and synthesized in parallel so the first line plays sooner; TTS warm-up and health-probe caching cut latency further.
- **Claude subscription**: built-in "Claude Subscription (Claude Code)" profile streams replies through your locally signed-in Claude Code — no API key. New **AI Chat Test** panel and one-click **Connect my Claude subscription** button.
- **AI "no reply" fixes**: the persona test chat ran inside the Settings window so the pet never answered — now routed to the pet; the CLI bridge no longer stalls on non-UTF-8 output.
- **Real silhouette outline glow** (GPU shader) instead of ellipse halos.
- **Full UI translation**: 230+ additional strings translated into English / 日本語 / 한국어 / 简体中文; system bubbles follow the UI language.
- **Blaidd avatar** app / tray / settings icon.

---

## 1. Key Features

- **Ultra-Lightweight Desktop Installer (~13 MB)**: Transparent always-on-top desktop pet with smart click-through (transparent pixels pass straight through to windows behind).
- **72-Layer Articulated Rig & Physics**: 12-joint forward-kinematics skeleton with breathing, cursor eye tracking, headpat reactions, pendulum physics for ears/cape/tail/greatsword, listening & speaking FX, and 7 live mood expressions.
- **14-Slot Modular Wardrobe**: Toggle individual armor pieces, fur cape, Royal Greatsword, boots, wraps, fundoshi, frost rune glow, and cross-character headphones, plus 5 one-click loadouts.
- **Zero-Setup Local Voice Engine**: Auto-runs silently when LittleBlaidd launches — no manual terminal or LAN API setup required. Drag and drop `.lbvoice` voice packs directly onto Blaidd or Settings.
- **Multi-Mode AI & Offline Dialogue**: Supports **Claude subscription (Claude Code)**, Google Antigravity (Gemini subscription), Gemini / OpenAI / Claude API Keys, local Ollama / LM Studio, custom gateways, or a 100% offline preset dialogue mode.
- **Dynamic Hardware Detection**: Automatically detects any compatible NVIDIA GPU & VRAM, or runs cleanly in CPU-only mode on laptops without discrete graphics.
- **Multi-Language UI**: Live language switching across `繁體中文`, `简体中文`, `English`, `日本語`, and `한국어`.

---

## 2. Installation & System Requirements

- **Basic Pet + AI Chat + ONNX Voice**: Windows 10/11 x64, 8 GB RAM, **no discrete GPU required**.
- **GPT-SoVITS GPU Acceleration**: Windows 10/11 x64, 16 GB RAM, NVIDIA CUDA GPU (6 GB+ VRAM recommended; CPU fallback also supported).
- Run `LittleBlaidd_x.x.x_x64-setup.exe` and launch **LittleBlaidd** from your desktop.

---

## 3. Installing Voice Models (`.lbvoice`)

Voice models are distributed separately from the lightweight installer. Before installing a custom model, LittleBlaidd uses built-in fallback speech automatically.

| Voice Pack | Engine | Size | Languages | Best For |
| :--- | :--- | :--- | :--- | :--- |
| `blaidd-gptsovits-v1.lbvoice` | **GPT-SoVITS** | ~300 MB | **English + Traditional Chinese** | Highest-fidelity voice cloning, bilingual output, multi-emotion |
| `blaidd-onnx-cpu-en.lbvoice` | **ONNX (Sherpa-ONNX)** | ~67 MB | **English only** | Zero-GPU, zero-PyTorch, ~0.2s offline CPU synthesis |

### How to Install
1. **Drag & Drop**: Drag one or both `.lbvoice` files directly onto **Blaidd on your desktop** or into **Settings → AI & Voice Engine**.
2. **Manual Browse**: Open **Settings → AI & Voice Engine → Character Voice Models**, click **Browse Voice Model Files (.lbvoice)**, and pick your file(s).
3. Files install automatically to `%APPDATA%\LittleBlaidd\voices\<model-id>\` and activate immediately.

### Voice Controls
- **Voice Output Language (`zh` / `en` / `Auto`)**: Unsupported languages for the currently selected model are automatically grayed out (e.g. `zh` is disabled when using the English-only ONNX pack).
- **Voice Engine (`Auto` / `GPT-SoVITS` / `ONNX`)**: Hot-switch engines anytime when both packs are installed.
- **Use GPU Hardware Acceleration**: Toggle GPU ON/OFF live without restarting; displays your dynamically detected GPU model & VRAM.
- **Voice Input Mode**: Choose **Hotkey (Push-to-Talk, default `Alt+Space`)** or **Auto Detect (Wake-Word / Continuous Mic)**.

---

## 4. Connecting AI Models (Setup Parameter Reference)

Open **Settings → AI & Voice Engine**, switch Dialogue Mode to **AI Persona Mode**, and configure or select a profile (you can also click **AI Setup FAQ** inside the UI anytime):

| Provider | Provider Tab | Connection Mode | Required Parameters | Recommended Model |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Subscription (Claude Code, recommended)** | `Claude` | `Local Bridge → CLI` | Pre-configured profile "Claude Subscription (Claude Code)":<br>• Command: `claude` (stream-json, tools disabled automatically)<br>• Install Claude Code and run `claude` once to sign in<br>• Or click **Connect my Claude subscription** in the AI tab | `haiku` (fastest)<br>`sonnet` / `opus` |
| **Google Antigravity (Gemini Subscription)** | `Gemini` | `Local Bridge → CLI` | Pre-configured in default profile:<br>• Command: `agy`<br>• Args: `--disable-slash-commands --output-format text --model {model} -p {prompt}` | `gemini-3.8-flash-low` |
| **Google Gemini API Key** | `Gemini` | `API Key` | • Key from `aistudio.google.com/apikey`<br>• Click **Save Securely** (Windows Credential Manager)<br>• Base URL: leave blank | `gemini-2.5-flash` |
| **OpenAI API Key** | `OpenAI` | `API Key` | • Key from `platform.openai.com/api-keys`<br>• Base URL: leave blank | `gpt-4o-mini` / `gpt-5` |
| **Anthropic Claude API Key** | `Claude` | `API Key` | • Key from `console.anthropic.com/settings/keys`<br>• Base URL: leave blank | `claude-sonnet-4-20250514` |
| **Ollama (Local)** | `Compatible` | `Local Bridge → HTTP` | • Base URL: `http://127.0.0.1:11434/v1`<br>• API Key: `ollama` or blank | Any local model |
| **LM Studio (Local)** | `Compatible` | `Local Bridge → HTTP` | • Base URL: `http://127.0.0.1:1234/v1`<br>• API Key: blank | Loaded model |
| **OpenRouter / DeepSeek** | `Compatible` | `Custom Gateway` | • Protocol: `OpenAI Compatible`<br>• Base URL: `https://openrouter.ai/api/v1` or `https://api.deepseek.com/v1`<br>• Save API Key securely | `deepseek-chat` etc. |

### AI Chat Test Panel
At the top of **Settings → AI & Voice Engine**, type a message in **AI Chat Test**: Blaidd answers on your desktop (bubble + voice + lip sync) while the panel mirrors the streamed text, mood, English voice line, latency and any error — the quickest way to verify an AI connection.

---

## 5. Bilingual Voice + Subtitle Pipeline

- **AI Mode**: When Voice Language is `English` (or using an English-only ONNX pack) while UI Language is Chinese/Japanese, LittleBlaidd instructs the AI to output `[mood:...] [voice:English line] <Localized subtitle>` in a single pass — displaying clean localized subtitles in the bubble while speaking authentic English!
- **Offline Preset Mode**: Built-in lines include paired localized subtitles (`text`) and English voice scripts (`voiceText`), so no translation model is required offline.
- **Voice-synced subtitles (v0.5.0)**: while the voice engine is online, the subtitle waits for the voice to start and then types out in sync with it.

## Character Studio (right-click → Open Character Studio)

Modelled on Inochi Creator and Spine workflows — every value has a slider, an exact numeric field and a reset:
- **Layers & Preview**: all 72 rig layers with thumbnails, visibility, z-order and PNG replacement.
- **Layer Transform & Motion**: per-layer physics plus precise offset / rotation / scale / opacity, re-parenting, numeric Pin/Tip and solo view.
- **Skeleton Joints**: 12-joint hierarchy shown as purple bones on the stage; drag or type exact 0–1 coordinates.
- **Animation Tuning**: global speed, breathing, sway, blink interval, head tracking, listening tilt and jaw amount, plus one-click state previews.
- **Import / Export JSON**, Ctrl+Z / Ctrl+Y, and **Save & Sync** to hot-reload the desktop pet.

---

## 6. Daily Controls & Troubleshooting

- **Left-click** head/body/sword for reactions; **rub head** for headpat; **drag body** to move; **right-click** for the radial ring menu.
- **No AI reply?** Send a message in **AI Chat Test** — the panel shows the exact error. For the Claude subscription, make sure Claude Code is installed and signed in (`claude auth login`).
- **Turning off eye tracking** only stops gaze-following; clicking, headpats, the right-click menu and dragging still work.
- **Stuck in Click-Through Ghost Mode?** Right-click the LittleBlaidd icon in the Windows System Tray → **Unlock Click-Through**.
- **Settings file**: `%APPDATA%\com.littleblaidd.desktop\app-settings.json`
- **Voice packs folder**: `%APPDATA%\LittleBlaidd\voices\`

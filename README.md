# Eden — Local Personal Voice Assistant (Blueprint) ✨🔊

Welcome to the Eden blueprint — a practical guide to build a local-first personal voice assistant that wakes on the keyword **EDEN**, understands English and Hindi, and responds naturally.

Why Eden? 🤖🌱
- Private-by-default: processes audio locally unless you explicitly opt into cloud services.
- Conversational: designed for natural back-and-forth with low-latency responses.
- Extensible: planned support for multimodal inputs, a voxel editor, and custom voice cloning.

Key constraints & goals 🗝️
- Primary mode: fully local / offline-first (no cloud by default)
- Preferred model: `phi-4-multimodal` (Hugging Face) — ACTION: verify model card/license and feasibility for local use
- Languages: English (primary) and Hindi (secondary)
- Wakeword: **EDEN** (custom keyword spotting)

Quick start technical choices ⚙️
- **Backend:** Node.js (Express / Fastify) — orchestration, WebSocket audio streaming
- **Frontend:** React + Vite (TypeScript) — microphone capture, wakeword indicator, playback UI
- **STT:** `whisper.cpp` (ggml) — offline, multilingual (recommended)
- **TTS:** Coqui TTS — offline, extendable for voice adaptation
- **Wakeword:** Mycroft Precise (open-source) by default; switch to Porcupine if you accept its licensing later

What this repository contains (blueprint) 📁
- `blueprint/architecture.md` — high-level dataflow and APIs
- `blueprint/stt_tts_wakeword.md` — engine choices and integration notes
- `blueprint/models_and_inference.md` — phi-4 verification and fallback rules
- `blueprint/dev_setup.md` — dev environment commands and tips
- `blueprint/roadmap_todos.md` & `blueprint/milestones.md` — planned phases and estimates
- `blueprint/voice_cloning_spec.md` & `blueprint/voxel_editor_spec.md` — future features
- `blueprint/data_privacy_security.md` — privacy, encryption, retention
- `blueprint/integration_tests.md` — recommended end-to-end tests

Quickstart (dev) — minimal steps ▶️
1. Create frontend skeleton:

```bash
mkdir frontend && cd frontend
npm init -y
npm install react react-dom vite arwes
```

2. Create backend skeleton:

```bash
mkdir backend && cd backend
npm init -y
npm install express ws multer dotenv
```

3. Optional: Python environment for local model tools (whisper/transformers):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install transformers accelerate bitsandbytes
```

<!-- Next steps ✨
- Verify access to `phi-4-multimodal` and decide local vs HF Inference API fallback.
- Implement wakeword detection and a minimal audio streaming prototype.
- Integrate `whisper.cpp` for Hindi+English STT and a Coqui TTS demo.

Feedback & collaboration 🧩
- Want different defaults (cloud-first, different STT/TTS, or another backend)? Reply with preferences and I will update the blueprint. -->

# Architecture — Eden

Overview
- Browser (React) captures microphone audio, runs local wakeword detection or forwards audio to backend when "EDEN" is detected.
- Backend (Node.js) provides WebSocket streaming endpoints, runs STT, orchestrates LLM inference, and returns text/audio to the client.

Components
- Frontend: React + Vite (TypeScript) — audio capture, wakeword indicator, audio playback, language switcher.
- Wakeword: Mycroft Precise (local) or optional Porcupine (commercial).
- STT: whisper.cpp (ggml) for offline transcription (English + Hindi support).
- Orchestrator: local LLM runtime if feasible (quantized 7B/13B), otherwise local fallback model; optional HF Inference API opt-in.
- TTS: Coqui TTS for offline speech synthesis; voice-cloning pipeline later.

Dataflow
1. Microphone frames → Wakeword detector (browser or backend).
2. On wake: start streaming frames to backend via WebSocket.
3. Backend buffers/decodes frames → STT → text.
4. Orchestrator sends text (and optional multimodal inputs) to LLM → response text.
5. Backend TTS synthesizes response → streams audio back to frontend → playback.

API surface
- `ws://backend/api/audio` — bi-directional audio streaming (frames, control messages)
- `POST /transcribe` — send audio file for transcription
- `POST /synthesize` — request TTS audio
- `POST /orchestrate` — send text and metadata, receive assistant reply

Notes
- Keep all endpoints optional to run fully local. Add an explicit opt-in for any cloud-based API calls.

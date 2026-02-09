# Roadmap & TODOs

Phase 0 — Scaffolding
- Create `frontend/` (React + Vite) and `backend/` (Node.js) skeletons
- Add `blueprint/` files (this folder)

Phase 1 — Wakeword & Audio
- Integrate Mycroft Precise for local wakeword detection
- Implement WebAudio capture and WebSocket streaming

Phase 2 — STT & Orchestrator
- Integrate whisper.cpp for offline STT (Hindi + English)
- Implement `orchestrator` service to call local LLM or HF API

Phase 3 — TTS & Playback
- Integrate Coqui TTS; support Hindi voice

Phase 4 — Polish & Security
- Encryption at rest, retention policies, E2E tests

Phase 5 — Future
- Arwes UI integration
- 3D voxel editor prototype
- Voice cloning pipeline

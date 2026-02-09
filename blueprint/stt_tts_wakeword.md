# STT, TTS and Wakeword — Choices & Configuration

Goals
- Offline-first reliable STT and TTS with Hindi support. Low-latency wakeword "EDEN".

STT options (recommended order)
- whisper.cpp (ggml): offline, multilingual; use `small` or `medium` ggml for balance of speed/accuracy. Supports Hindi well.
- VOSK: lightweight CPU-friendly alternative; lower accuracy in noisy conditions.

Wakeword options
- Mycroft Precise: open-source, trainable for custom keyword EDEN (recommended for local-first).
- Porcupine (Picovoice): high accuracy and low-latency keyword spotting; consider if you accept licensing.

TTS options
- Coqui TTS (recommended): offline, supports many languages and cloning pipelines.
- Cloud TTS (optional): Google/Azure/Amazon — higher quality out-of-the-box but cloud-dependent.

Integration notes
- Keep STT and TTS services as modular backend components called by orchestrator.
- Use audio framing (16kHz mono, 20–40ms frames) for streaming.
- Provide language hint metadata (`lang: en | hi`) to STT and orchestrator.

Wakeword dataset
- For Precise: record 200+ positives and ~1k negative/background clips for robust detection; augment with noise.

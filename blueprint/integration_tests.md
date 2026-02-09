# Integration Tests — End-to-end Scenarios

Core tests
1. Wakeword flow: Say "EDEN" → frontend detects wakeword → WebSocket opens → STT returns non-empty transcript.
2. English roundtrip: Wakeword → English speech → STT → Orchestrator → TTS → audio plays back.
3. Hindi roundtrip: Wakeword → Hindi speech → STT (hi) → Orchestrator (hi) → TTS (hi) → audio playback.
4. No-wakeword guard: random speech without "EDEN" does not trigger a session.

Performance tests
- Latency budget: wake-to-start < 500ms (detection); speech->text < 2s for short phrases (depends on model/hardware).

Test harness notes
- Use recorded test audio files for reproducible CI tests.

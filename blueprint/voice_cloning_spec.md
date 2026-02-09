# Voice Cloning — Spec (Future)

Goal
- Provide an optional pipeline to create a custom Eden voice (user-owned, opt-in) for TTS.

Approach
- Use Coqui TTS or Mozilla TTS adaptation pipelines.
- Minimal dataset: 5–30 minutes of clean, consented speech for reasonable cloning; more data improves fidelity.

Privacy & Consent
- Explicit consent UI and secure local storage for voice data. No upload to cloud by default.

Compute
- Fine-tuning/cloning requires GPU (16GB+ recommended) and careful training/validation.

Deliverables
- Spec for data collection, training steps, model packaging, and integration with Coqui TTS.

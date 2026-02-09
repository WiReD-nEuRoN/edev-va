# Data Privacy & Security

Principles
- Default to local-only processing and storage.
- Explicit opt-in for any cloud service (HF Inference API, cloud TTS/STT).

Storage
- Encrypt persisted audio and transcripts at rest (AES-256 recommended).
- Provide API and UI hooks to delete all stored user data.

Networking
- TLS for any remote API calls. Minimize metadata sent to cloud.

Legal
- Log and record consent for voice cloning and any data uploads.

Operational
- Limit retention (configurable), rotate keys, and document incident response.

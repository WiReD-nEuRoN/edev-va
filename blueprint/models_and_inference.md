# Models and Inference — phi-4 and fallbacks

Primary requirement
- phi-4-multimodal (Hugging Face) requested by the user. ACTION: check model card and license before attempting local use.

Feasibility matrix
- If phi-4 weights and local inference are available and VRAM >=24GB: attempt local quantized runtime (bitsandbytes + accelerate / vLLM).
- If not feasible (license or hardware): use quantized 7B/13B local model (ggml/gguf) for offline conversation.
- Provide an opt-in HF Inference API path for users who accept cloud usage and have credentials.

Local inference recommendations
- Prefer ggml/gguf builds for CPU/embedded usage (use text-generation-webui or a lightweight server wrapper).
- Use 4-bit quantization and offloading for memory-constrained GPUs.

Prompting and multimodal inputs
- Define stable prompt templates and system messages. Ensure language/context switching for Hindi.
- For multimodal (images/audio): design how binary inputs are passed to phi-4 based on model capabilities.

Safety and throttling
- Rate-limit long-running generation and sanitize user inputs.

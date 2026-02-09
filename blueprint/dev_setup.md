# Dev Setup — Eden (local-first)

Prerequisites (Linux)
- Node.js 18+ and npm
- Python 3.10+ (for optional local model tooling)
- git, make, Docker (optional)

Frontend (React + Vite)
```bash
cd frontend || mkdir frontend && cd frontend
npm init -y
npm install react react-dom vite arwes
npm install --save-dev typescript @types/react @types/react-dom
npx vite
```

Backend (Node.js)
```bash
mkdir backend && cd backend
npm init -y
npm install express ws multer dotenv
node src/index.js
```

Python tools (optional, for model/STT utilities)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install fastapi uvicorn transformers accelerate bitsandbytes
```

Model tools
- whisper.cpp: see https://github.com/ggerganov/whisper.cpp for builds (ggml)
- text-generation-webui: useful reference for local LLM hosting and quantization

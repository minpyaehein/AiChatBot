# SecuritasBotMM

Cybersecurity and AI Chatbot — an assistant for security questions, hunting, and triage built with Python and LLMs. SecuritasBotMM combines a Python backend LLM integration with a lightweight web frontend (HTML/CSS/JS) to provide an interactive cybersecurity-focused chatbot.

## Table of contents
- [Features](#features)
- [Tech stack](#tech-stack)
- [Quick demo](#quick-demo)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Development](#development)
- [Testing](#testing)
- [Security & Privacy](#security--privacy)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Features
- Domain-aware cybersecurity assistant (vulnerabilities, threat modelling, incident triage)
- Uses a configurable LLM backend (OpenAI, local LLM, or other provider)
- Web-based UI for interactive chat (HTML/CSS/JavaScript)
- Extensible Python backend for adding custom plugins, knowledge sources, or integrations
- Logging and conversation history (configurable retention)
- Example prompts and security-focused response templates

## Tech stack
- Backend: Python (Flask/FastAPI compatible structure)
- LLM integration: pluggable (OpenAI or other LLM providers)
- Frontend: HTML, CSS, JavaScript
- Optional: Docker for containerized deployment

## Quick demo
(Replace with screenshots or a short GIF)
- Start the backend
- Open the web UI at http://localhost:8000
- Ask SecuritasBotMM cybersecurity questions like "How to triage a suspicious endpoint?" or "Explain CVE-2023-XXXX and mitigation steps."

## Requirements
- Python 3.9+
- pip
- (Optional) Docker & Docker Compose
- An LLM API key or access to a local model (if using hosted models, e.g., OpenAI)

## Installation (local)
1. Clone the repo:
   git clone https://github.com/minpyaehein/SecuritasBotMM.git
   cd SecuritasBotMM

2. Create and activate a virtual environment:
   python -m venv .venv
   source .venv/bin/activate   # macOS / Linux
   .venv\Scripts\activate      # Windows

3. Install dependencies:
   pip install -r requirements.txt

4. Configure environment variables (see [Configuration](#configuration)).

5. Start the backend:
   python app.py
   # or if using FastAPI: uvicorn app:app --reload --port 8000

6. Open the frontend:
   Open `frontend/index.html` (or visit http://localhost:8000 if served by backend).

## Configuration
Set these environment variables (example names; adapt to your codebase):
- OPENAI_API_KEY — API key for OpenAI (if used)
- LLM_PROVIDER — provider name (openai, local, etc.)
- LLM_MODEL — model name (gpt-4o, gpt-4, local-model)
- SERVER_HOST — default `0.0.0.0`
- SERVER_PORT — default `8000`
- LOG_LEVEL — default `info`

Example (.env):
OPENAI_API_KEY=sk-...
LLM_PROVIDER=openai
LLM_MODEL=gpt-4

Note: If you use a .env file, consider adding it to `.gitignore` to avoid leaking secrets.

## Usage
- Ask domain-specific security questions.
- Use the `--mode` or UI toggles (if available) to switch between:
  - Advisory mode (best practices, mitigations)
  - Triage mode (investigative steps)
  - Forensics mode (evidence collection suggestions)

Example curl:
curl -X POST "http://localhost:8000/api/chat" -H "Content-Type: application/json" -d '{"message":"How to investigate a suspicious SSH login?"}'

## Development
- Project structure (example):
  - backend/         # Python API and LLM integration
  - frontend/        # HTML/CSS/JS
  - docs/            # design docs, threat models
  - examples/        # sample prompts and conversations
- Add new LLM provider by implementing provider adapter in `backend/llm_providers/`
- Use linters: flake8, black
- Run dev server: uvicorn backend.app:app --reload

## Testing
- Unit tests: pytest
- Run tests:
  pip install -r requirements-dev.txt
  pytest

## Docker
Add a Dockerfile for the backend and an optional docker-compose.yml:
- Build:
  docker build -t securitasbotmm .
- Run:
  docker run -e OPENAI_API_KEY=$OPENAI_API_KEY -p 8000:8000 securitasbotmm

## Security & Privacy
- Never commit API keys or sensitive data to the repository.
- Consider rate-limiting and input sanitization to avoid prompt injection.
- If logging conversation data, encrypt or redact sensitive fields and document retention.
- Clearly state what user data, if any, is stored and for how long.

## Contributing
Contributions welcome:
1. Fork the repo
2. Create a feature branch: git checkout -b feat/awesome
3. Commit your changes and push
4. Open a pull request describing your change

Please follow the code style and include tests for new features.

## License
Specify your license here (e.g., MIT). If you haven't chosen one, consider adding a LICENSE file.

## Acknowledgements
- Thanks to the open-source LLM community and security researchers.
- List any libraries or models you rely on (OpenAI, Hugging Face, etc).

## Contact
Maintainer: minpyaehein
Project: https://github.com/minpyaehein/SecuritasBotMM

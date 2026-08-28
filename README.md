# MediNexa — AI Assistant for Prescription Fulfillment

MediNexa is a Streamlit prototype that helps users decode handwritten prescriptions, explains medications in simple language (supports English and Arabic), and assists in locating nearby pharmacies or hospitals.

> Important: This project is a prototype and not a substitute for professional medical advice. Always consult a licensed doctor or pharmacist for diagnosis, dosing, or treatment decisions.

## Features
- Upload handwritten prescription images and extract structured medication data (medication name, strength, dose, frequency, duration, instructions).
- Patient-friendly explanations of prescriptions and follow-up Q&A powered by an LLM.
- Nearby pharmacy / hospital locator using OpenStreetMap (Overpass/Nominatim) with web-search fallback.
- Arabic and English support (language detection based on user input).
- Streamlit-based chat UI with session state and image preview.

## Architecture (high level)
- `app.py` — Streamlit UI: uploads, chat UI, session state, and the main user flow.
- `core/ocr.py` — Prepares images and calls a multimodal OCR model to return structured JSON for prescriptions.
- `core/llm_agent.py` — Prompts and invokes an LLM to produce concise, safe, patient-facing explanations from OCR JSON or text-only questions.
- `core/locator.py` — EmergencyLocatorAgent: resolves user location (IP or provided address) and queries Overpass/Nominatim; DuckDuckGo fallback when needed.
- `core/config.py` — Loads secrets and initializes model clients.

## How it fits together
- Streamlit UI (app.py) is the runtime entrypoint: uploads prescription images, keeps chat session state, and calls `core.router.handle_user_request`.
- `router.py` orchestrates flows: if an image is attached it calls `core.ocr` to get structured prescription JSON, then `core.llm_agent` to produce user-facing explanations; for location requests it uses `EmergencyLocatorAgent` from `core.locator`.
- `core.config` holds credentials and model client instances shared across modules.

## Requirements
See `requirements.txt`. Key dependencies include Streamlit, Pillow, requests, the Groq client, and Hugging Face clients.

## Quick start (development)
1. Clone and set up a virtual environment:
```bash
git clone https://github.com/EsraaAmmar21/AI-Agent-for-Prescription-Fulfillment.git
cd AI-Agent-for-Prescription-Fulfillment
python -m venv .venv
source .venv/bin/activate        # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

2. Provide API credentials (environment variables or Streamlit secrets):
- `GROQ_API_KEY` — API key for the LLM provider used by the project.
- `HF_TOKEN` — Hugging Face token (used to access certain models).

Example `.streamlit/secrets.toml`:
```toml
GROQ_API_KEY = "your-groq-api-key"
HF_TOKEN = "your-hf-token"
```

3. Run the Streamlit app:
```bash
streamlit run app.py
```

Open http://localhost:8501 in your browser. Upload a prescription image (PNG/JPG) and then ask questions or request the nearest pharmacy.

## Configuration
- `core/config.py` contains model IDs and client initialization (Qwen multimodal model ID, LLaMA model identifier).
- If running behind a proxy or with restricted network, ensure access to the external services used in `core/locator.py` (Overpass, Nominatim, IP geolocation) and the LLM/OCR endpoints.

## Development notes
- The OCR component intentionally avoids guessing and returns `illegible=true` when it cannot parse reliably. Validate `_parse_qwen_json` behavior with edge-case model outputs.
- LLM prompts live in `core/llm_agent.py`. Keep safety rules and disclaimers intact (do not provide personal dosing).
- To swap models, update model IDs in `core/config.py` and adapt the call patterns in `core/ocr.py` and `core/llm_agent.py`.

## Privacy & Safety
- The app handles potentially sensitive medical information. For production use:
  - Ensure secure transport (HTTPS) and proper data handling policies.
  - Minimize or avoid storing personally identifiable information.
  - Add explicit user consent and data retention policies.
  - Obtain appropriate approvals for medical data handling in your jurisdiction.

## Testing
- Add unit tests for:
  - JSON parsing of OCR outputs (`core/ocr.py::_parse_qwen_json`).
  - Prompt-generation and safety fallbacks in `core/llm_agent.py`.
  - Locator logic and responses from Overpass/Nominatim (use recorded HTTP responses / mocks).

## Contributing
- Open issues for bugs or feature requests.
- Suggest design improvements for the OCR/LLM pipeline or for privacy controls.

## License & Attribution
- Add your license of choice (e.g., MIT) at the repository root.
- Replace placeholder assets and model keys with your own when deploying.

---

If you want, I can:
- create and commit this README.md into the repo,
- add a `.streamlit/secrets.toml.example`,
- or generate CONTRIBUTING.md and SECURITY.md templates focused on handling medical data and responsible disclosure.

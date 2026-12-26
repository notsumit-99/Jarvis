# J.A.R.V.I.S. Voice AI Assistant

A local, voice-first J.A.R.V.I.S. interface built with vanilla HTML/CSS/JavaScript and FastAPI. The supplied HUD artwork is the interface; transparent overlays provide state animation, microphone level response, audio-level response, live text, and calibration without redrawing the artwork.

## Requirements

- Python 3.10+
- A Groq API key
- A Fish Audio API key and voice model id
- A modern Chromium, Firefox, or Safari browser (microphone permission required)

## Setup

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Edit .env, then:
uvicorn backend.main:app --host 127.0.0.1 --port 5173
```

### macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env, then:
uvicorn backend.main:app --host 127.0.0.1 --port 5173
```

Open http://127.0.0.1:5173. The server binds only to localhost. Check http://127.0.0.1:5173/health for configuration and provider connectivity status.

## Use

- Hold Space or click the central core to record; release Space to transcribe and ask.
- Space also interrupts playback while JARVIS is speaking.
- Use the text field when microphone access is unavailable.
- Press `C` to enter calibration mode. Drag handles to adjust overlays and press `S` to save `frontend/layout.json`.
- The settings panel persists model, wake-word, memory, and audio preferences in SQLite.
- The wake-word toggle uses browser SpeechRecognition when available, with a visible unsupported-browser error. It is supported in Chromium-based browsers and Safari with varying prefixes; Firefox generally does not expose it.
- `CALL ME` places a Twilio trial call when the four Twilio values are configured.

## Configuration

See `.env.example`. API keys remain server-side and are never sent to the browser. The current integration follows Groq's Chat Completions and Whisper endpoints and Fish Audio's `/v1/tts` JSON endpoint with the `model` header and `reference_id` body field.

If a provider key or voice id is absent, the app remains usable as a text UI but clearly reports that the corresponding provider is not configured. TTS failures fall back to visible text.

## Verification

```bash
python -m compileall backend
pytest -q
```

Live Groq/Fish/Twilio calls require valid credentials. Automated tests mock provider use by removing provider keys and exercise persistence, safe calculation, settings allowlisting, and layout validation.

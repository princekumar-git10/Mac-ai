# Mac AI — 66,000-Dot WebGL Voice Assistant

> Real-time conversational AI voice assistant powered by the **Gemini Live API** (`BidiGenerateContent` WebSocket), paired with an interactive **66,000-dot Three.js WebGL portrait** and **Google Calendar / Desktop / Image** tool execution.

---

## ✨ Overview

Mac AI combines a quiet, moss-black (`#0f110d`) WebGL hero with a low-latency bidirectional voice agent:

1. **66,000-Dot WebGL Portrait (`index.html`):**
   - Streams the 3D GLB bust with `fetch` byte progress into a **96-dot SVG ring loader** (`000`–`100`).
   - Samples 330,000 surface candidates via Three.js `0.170.0` (`GLTFLoader` + `MeshSurfaceSampler`), applies `0.022` voxel-grid density thinning, isolates the leaf sprig and wraparound sage-tinted visor (`#7fa8a3`), and renders **66,000 soft Gaussian dots** with ridge/thin depth shading (`aShade`), cursor-following light, head tracking, diagonal shine, periodic glint, 900 drifting dust points, and an inline SVG film grain overlay.
   - Features a large **"Mac AI"** architectural wordmark behind the 3D bust and subtle audio-reactive dot pulsing (`uAudio`) when the assistant speaks.
2. **Gemini Live Voice Engine (`index.html`):**
   - Connects directly from the browser over WebSocket (`models/gemini-3.1-flash-live-preview`, `Puck` voice) with 16 kHz PCM microphone capture, 24 kHz PCM playback, and barge-in interruption handling.
   - Supports **"Hey Mac"** wake-word detection (`SpeechRecognition`) with a synth chime.
   - Includes a minimal top-right HUD (**Mac AI** status/toggle + **Log** drawer), a Gemini API key modal (stored in `localStorage`), a slide-out live transcript & tool-call drawer, and an image preview lightbox modal.
3. **Python Tool Bridge (`api_server.py`, `calendar_tool.py`, `api/index.py`):**
   - `check_availability` (`/api/check_availability`) — checks Google Calendar busy slots.
   - `book_meeting` (`/api/book_meeting`) — schedules Google Calendar meetings.
   - `open_application` (`/api/open_application`) — opens macOS desktop apps (WhatsApp, Chrome, Safari, Spotify, Slack, Zoom, Calculator, Notes, Calendar) or web URLs.
   - `generate_image` (`/api/generate_image`) — generates artwork and displays it in the lightbox modal.

---

## 🗺️ Architecture

```text
🗣️ User (Mic / "Hey Mac")
       │
       ▼ (16 kHz PCM Mono)
🖥️ Browser UI (index.html — Three.js 66k-dot WebGL + AudioContext)
       │
       ├──[WSS BidiGenerateContent]──► 🤖 Gemini Live API (gemini-3.1-flash-live-preview)
       │                                      │
       ▼ (toolCall JSON) ◄────────────────────┘
🐍 Flask API Bridge (api_server.py on :5000 / Vercel api/index.py)
       │
       ├──► 📅 Google Calendar API (calendar_tool.py + token.json)
       ├──► 🖥️ Local App Launcher (macOS `open -a` / browser fallback)
       └──► 🎨 Image Generation (Pollinations URL)
```

---

## 📁 Project Structure

| File | Purpose |
|---|---|
| `index.html` | Single-file Three.js `0.170.0` 66,000-dot WebGL scene + Mac AI Gemini Live WebSocket client |
| `api_server.py` | Local Flask API bridge (`:5000`) for calendar, app launching, and image generation |
| `api/index.py` | Vercel serverless entrypoint exporting `app` from `api_server.py` |
| `calendar_tool.py` | Google Calendar availability check and meeting booking helpers |
| `auth_server.py` | One-time OAuth 2.0 helper to generate `token.json` for Google Calendar |
| `vercel.json` | Vercel routing configuration (`/api/(.*)` and `/(.*)` -> `/api/index.py`) |
| `requirements.txt` | Python dependencies (`flask`, `flask-cors`, `google-api-python-client`, etc.) |
| `UI/UX.md` | Visual & WebGL specification for the 66,000-dot portrait |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/princekumar-git10/Mac-ai.git
cd Mac-ai
```

### 2. Install Python Dependencies (Optional — required for backend tools)

```bash
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
```

### 3. Configure Google Calendar OAuth (Optional — required for calendar tools)

Create a `.env` file in the project root:

```ini
GOOGLE_CLIENT_ID=your_google_oauth_client_id
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/auth/callback
HOST_CALENDAR_ID=your_email@gmail.com
HOST_EMAIL=your_email@gmail.com
FRONTEND_URL=http://localhost:8000
SECRET_KEY=your_random_secret_key_for_sessions
```

Generate `token.json`:

```bash
python3 auth_server.py
```

Open `http://localhost:8000`, authorize Google Calendar, then stop the auth server with `Ctrl+C`.

---

## 🎙️ Running Locally

### Option A: UI + Voice Only (Static Server)

```bash
python3 -m http.server 8000
```

Open **`http://localhost:8000`** in Chrome *(use `localhost` so microphone access is permitted over HTTP)*.

### Option B: Full Stack (UI + Local Python Tools)

1. **Start the API bridge (Terminal 1):**
   ```bash
   python3 api_server.py
   ```
   *(Runs on `http://127.0.0.1:5000`)*

2. **Serve the frontend (Terminal 2):**
   ```bash
   python3 -m http.server 8000
   ```
   *(Runs on `http://localhost:8000`)*

3. **Connect:**
   - Click **Mac AI** in the top-right corner and enter your **Gemini API Key** from [Google AI Studio](https://aistudio.google.com/).
   - Click **Mac AI** again (or say **"Hey Mac"**) to start speaking, and click **Log** to view the live transcript and tool cards.

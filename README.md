# VoiceForge (Event Merch Platform)

An end-to-end event merch studio for clubs, hackathons, and networking events. Upload a logo and describe your event, and VoiceForge walks through five steps: organization setup, merch ideas, interactive mockups with logo placement, local supplier search with drafted quote emails, and event/wayfinding posters.

Built for the CANTutor Terminal X26 Hackathon (Fall 2026).

![VoiceForge Overview](docs/media/01-overview.png)

## Demo Screens

| Merch Design & Mockups | Supplier Search & Quote Drafts | Event & Wayfinding Posters |
| :---: | :---: | :---: |
| ![Merch Design](docs/media/02-design.png) | ![Suppliers](docs/media/03-suppliers.png) | ![Promotion Posters](docs/media/04-promotion.png) |

## What It Does

- Guides organizers through a 5-step browser workflow (Organisation, Merch ideas, Design, Suppliers, Promotion) alongside Brand imports, Assets, and Venue tabs.
- Places uploaded logos onto merch mockups (t-shirts, hoodies, caps, bottles, stickers, totes) with print-area, color, and size controls.
- Looks up local print vendors, estimates quantities from event headcount and budget, and drafts supplier quote-request emails for review before sending.
- Generates event posters and wayfinding signs using the selected merch designs and venue details.
- Supports voice-driven multi-step editing through a built-in browser mic, a 16-tool VoiceOS MCP server (`mcp_server.py`), and a Google Vertex AI design planner with an offline rule-based fallback.

## Architecture

```mermaid
flowchart LR
    V[VoiceOS MCP / Browser Mic] --> B[FastAPI + WebSockets<br/>backend/ & mcp_server.py]
    B <--> F[React + Vite + Three.js<br/>frontend/]
    B --> AI[Vertex AI / Gemini<br/>Design & Merch Planner]
    B --> EL[ElevenLabs Flows & TTS<br/>Images & Narration]
    B --> M3D[Meshy / Tripo3D / fal.ai<br/>Optional 3D .GLB]
```

## Tech Stack

- **Frontend:** React, Vite, Three.js, Tailwind CSS
- **Backend:** Python, FastAPI, WebSockets, MCP (`mcp_server.py`)
- **AI & Media:** Google Vertex AI (Express Mode / Gemini), ElevenLabs Flows & TTS, optional Meshy / Tripo3D / fal.ai
- **Deployment:** Docker, Render (`render.yaml`)

## Getting Started

The frontend runs locally without API keys using the built-in demo event and offline rule-based fallback.

### Run Locally

```bash
git clone https://github.com/BenjaminLuo/event-merch-platform.git
cd event-merch-platform
cp .env.example .env   # optional: add API keys for Vertex AI, ElevenLabs, or 3D mesh APIs
./start.sh
```

Open `http://127.0.0.1:5173` (or run only the frontend via `cd frontend && npm install && npm run dev`). Click **Load demo event** in the top bar to preview a populated event workflow immediately.

### Optional API Keys

| Variable | Purpose |
| :--- | :--- |
| `GOOGLE_VERTEX_API_KEY` | Vertex AI Express Mode design planner (`gemini-2.5-flash` default) |
| `GEMINI_API_KEY` | Merch idea generation via `/api/merch/ideas` |
| `ELEVENLABS_API_KEY` | Image generation (`/v1/flows/image`) and optional TTS narration |
| `MESHY_API_KEY` / `TRIPO_API_KEY` / `FAL_KEY` | Image-to-GLB 3D mesh reconstruction |

### VoiceOS MCP Integration (macOS)

Add a custom integration in VoiceOS pointing to `mcp_server.py`:

```text
/path/to/event-merch-platform/.venv/bin/python /path/to/event-merch-platform/mcp_server.py
```

## Project Structure

```text
.
├── frontend/        # React + Vite + Three.js web app (5-step flow and studios)
├── backend/         # FastAPI server, WebSockets, Vertex AI planner, supplier data
├── voice/           # Voice interface module
├── mcp_server.py    # 16-tool VoiceOS MCP server
├── docs/media/      # Application screenshots
├── IDEA.md          # Product design spec and architecture notes
├── Dockerfile       # Production container build
└── render.yaml      # Render deployment config
```

# KolLab

AI-powered audio intelligence and relationship analysis platform.

KolLab analyzes conversations, identifies speakers, generates transcripts, detects alerts, and builds relationship networks between people from audio recordings.

---

## Features

- 🎙 Speaker diarization
- 📝 Speech transcription
- 🕸 Relationship network analysis
- 🚨 Keyword alert detection
- 📊 Intelligence dashboard
- 🔎 Speaker profiling

---

## Dashboard

Real-time overview of uploads, speakers, alerts, and system activity.

![Dashboard](Screenshot%202026-05-11%20141258.png)

---

## Audio Analysis

Waveform visualization, transcript synchronization, speaker segmentation, and alert detection.

![Analysis](Screenshot%202026-05-11%20141331.png)

---

## Relationship Network

Interactive graph showing speaker connections and bridges between groups.

![Network](Screenshot%202026-05-11%20141650.png)

---

## Tech Stack

### Frontend ([audio-intel-ui/](audio-intel-ui/))
- React 19 + TypeScript
- Vite 7
- Tailwind CSS 4
- shadcn/ui (Radix primitives)
- React Router 7
- Recharts
- Tauri 2 (desktop build)

### Backend ([Backend/](Backend/))
- Python 3 + FastAPI
- Uvicorn
- SQLite (owns all persistent state: users, audios, segments, speakers, voice vectors, suggestions, relations, alerts)
- httpx (calls the ML service)
- Wikidata enrichment provider

### ML service ([ml/](ml/))
- Python 3 + FastAPI (stateless)
- PyTorch + torchaudio
- OpenAI Whisper (transcription)
- pyannote.audio 3.3 (diarization)
- SpeechBrain / ECAPA-TDNN (speaker embeddings)
- noisereduce
- Hugging Face Transformers

### Infrastructure
- Docker + Docker Compose (frontend, backend, ml)

---

## Architecture

```text
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Frontend   │ ───▶ │   Backend    │ ───▶ │      ML      │
│  React/Tauri │      │  FastAPI +   │      │   FastAPI    │
│  (5173)      │      │  SQLite      │      │  (stateless) │
│              │      │  (8001)      │      │   (8000)     │
└──────────────┘      └──────────────┘      └──────────────┘
```

The Frontend only talks to the Backend. The Backend owns all state and calls
the ML service over HTTP (`ML_API_URL`). ML is stateless — it returns
analysis results and never reads or writes its own DB.

---

## Workflow

```text
Upload Audio
    ↓
Speaker Diarization (pyannote)
    ↓
Transcription (Whisper)
    ↓
Speaker Embeddings (ECAPA-TDNN) + Matching
    ↓
Relationship & Group Analysis
    ↓
Alerts & Intelligence Visualization
```

---

## Running

**All-Docker (web):**

```bash
docker compose up frontend backend ml -d
# → http://localhost:5173
```

**Desktop (Tauri):**

```bash
cd audio-intel-ui && npm install && cd ..
npm run dev:ml
```

See [CLAUDE.md](CLAUDE.md) for service invariants and [Backend/DATABASE.md](Backend/DATABASE.md) for the SQLite schema.
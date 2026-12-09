# Precedent Finder — Integrated Website

This folder combines the cinematic scroll introduction with the existing Precedent Finder application.

## Experience

1. The cinematic courtroom introduction appears first.
2. Scroll through the video-led story until the **THE BOOK** moment.
3. At the end of the introduction, a full-screen white flash reveals the existing Precedent Finder interface.
4. The original search UI and `/api/search` backend remain in place.

## Run locally

Use Python 3.10 or newer.

### Windows PowerShell

```powershell
cd main
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Add your Groq API key to `.env`:

```env
GROQ_API_KEY=your_actual_groq_api_key
```

Then start the application from the `main` folder:

```powershell
python -m src.app
```

Open http://localhost:8000

### Linux / macOS

```bash
cd main
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Add your Groq API key to `.env`, then run:

```bash
python -m src.app
```

Open http://localhost:8000

## Important

- The merged frontend is `UI/Index.html`.
- The reveal video is `UI/media/precedent-reveal.mp4` and is served by the Starlette route `/media/precedent-reveal.mp4`.
- Existing search UI, API route, source assets, and ChromaDB data are retained.
- The original `.env` was intentionally not packaged because it may contain a private API key. Create your own `.env` from `.env.example`.
- Do not open `UI/Index.html` directly as a file; run the Python server so the search API and video route work.

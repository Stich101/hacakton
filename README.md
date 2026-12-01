# Urban Heat Lab

An evidence-led urban heat island (UHI) web application: explore land-surface temperature
across a city, compare locations side by side, inspect street-level context, and plan cooler
places. Includes a 3D talking companion (GENKUB) with speech, subtitles and pointer gaze.

> **Status:** hackathon demo. Thermal values are synthetic preview data (`tashkent-preview@1`)
> until official organizer datasets arrive. See `handoff/STATUS.md` for the current build
> state, verified checks and open external blockers.

## Stack

| Part | Technology |
| --- | --- |
| Frontend | React 19 + TypeScript, Vite, MapLibre GL, react-three-fiber / Three.js, `motion` |
| Backend | FastAPI (Python), pytest |
| AI / voice | Groq or Gemini (LLM, vision, STT), Edge Neural TTS (active), ElevenLabs adapter (prepared) |
| Data | OpenStreetMap, OpenFreeMap tiles, Wikimedia Commons street imagery, NASA FIRMS / Copernicus (optional) |

## Layout

```
app/        Vite + React frontend (2D analysis, city 3D, street explorer, planner)
server/     FastAPI backend (datasets, point-context, assistant, TTS/STT, tools)
agents/     agent assignments for the build
brief/      product brief
research/   source and resource notes
qa/         acceptance criteria + verification evidence
handoff/    status, feature matrix and continuity notes
assets/     shared assets
```

## Run locally

Backend:

```bash
cd server
python -m venv .venv
.venv/Scripts/activate        # Windows;  source .venv/bin/activate on macOS/Linux
pip install -r requirements.txt
cp ../.env.example .env       # fill in the keys you have; all are optional for the demo
uvicorn app.main:app --reload --port 8000
```

Frontend:

```bash
cd app
npm install
npm run dev                   # http://localhost:5173
```

## Checks

```bash
cd server && .venv/Scripts/python -m pytest -q      # backend suite
cd app && npm run lint && npm run build             # lint + production build
cd app && node scripts/e2e.mjs                      # end-to-end regression suite
```

## Documentation

Start with [`START-HERE.md`](START-HERE.md), then `brief/`, `research/RESOURCES.md`,
`qa/ACCEPTANCE.md` and `handoff/STATUS.md`.

## License

No license file yet — add one before distributing. Third-party attributions
(Wikimedia Commons imagery, OpenStreetMap, GENKUB by `@kubrakgv`, CC BY 4.0) are recorded
in `handoff/STATUS.md` and in-app on the sources page.

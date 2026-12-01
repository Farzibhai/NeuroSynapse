# NeuroSynapse OrganoidAI — Frontend starter

This is a React + Vite frontend prototype for a student research/hackathon project.

## Requirements
- Node.js (LTS) installed
- VS Code (recommended)

## Run it
1. Extract this ZIP.
2. Open the extracted `neurosynapse-organoidai` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local address printed by Vite (usually `http://localhost:5173`).

## Project files
- `src/App.jsx` — pages, navigation, charts, demo interactions
- `src/App.css` — styling and responsive layout
- `src/main.jsx` — React entry point
- `index.html` — page title and root element

## Current limitations
- Sample charts and metrics are synthetic demonstration values.
- The organoid graphic is a CSS illustration, not microscopy.
- The image upload previews a local image in your browser; it does not upload it to a server.
- Segmentation and AI workflow buttons demonstrate UI state only.
- No backend, database, real segmentation model, or validated signal analysis is connected.

## Next integration step
Create a Python FastAPI backend with endpoints such as:
- `POST /api/images/segment`
- `POST /api/mea/analyze`
- `POST /api/reports`

Keep raw data, metadata, processing parameters, and results traceable. Label demo data clearly. This prototype is for research workflow demonstration, not clinical use.

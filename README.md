# The Pale Blue Dot

Personal photography portfolio by Patricio Jiménez, combining a full-screen visual experience, image gallery and contact form with a Python HTTP backend.

[Photography portfolio](https://www.thepalebluedot.be)

## Architecture

| Path | Purpose |
| --- | --- |
| `frontend/index.html` | Active web entry point, gallery, viewer and contact interface |
| `backend/app.py` | Python HTTP server and API |
| `frontend/src/` | Earlier React prototype, retained for reference |
| `app.js` / `styles.css` | Earlier prototype assets, not the active entry point |

## Run locally

Requires Python 3.10 or later, according to the existing project documentation.

```bash
git clone https://github.com/PatoPitaya/thepalebluedot.git
cd thepalebluedot
python backend/app.py
```

Open http://127.0.0.1:8000/ for the portfolio and http://127.0.0.1:8000/health for the API health endpoint.

## Contact functionality

The form sends name, email and message to `/api/contact`. The documented implementation stores inquiries in `backend/contact_messages.jsonl`. Before deploying, ensure this file and any credentials are excluded from version control and public serving. Do not use real contact details for local testing.

## Development approach

A personal photography and web-development project built through self-directed learning and AI-assisted coding. The active implementation is HTML and Python; React is an earlier prototype, not the currently served frontend.

## Status

The documentation describes the existing implementation. Deployment, security and runtime behavior have not been independently audited.

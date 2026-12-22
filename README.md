<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# JARVIS Personal AI Assistant

JARVIS is a web-based personal AI assistant with an Express API and React frontend.

## Run locally

**Prerequisites:** Node.js 22.12 or later

1. Install dependencies with `npm ci`.
2. Copy `.env.example` to `.env` and set `GEMINI_API_KEY` to a Gemini API key.
3. Run `npm run dev`.

## Deploy to Render

The repository includes a Render Blueprint in `render.yaml`. In Render, create a new Blueprint from this repository and set the required `GEMINI_API_KEY` in the service environment. Set `APP_URL` to the deployed service URL if prompted. Add the deployed hostname to Firebase Authentication's authorized domains and deploy `firestore.rules` to the configured Firebase project before using sign-in or cloud data. Keep API keys in the host's secret environment settings; do not commit them. Render will build with `npm ci` and deploy future pushes automatically.

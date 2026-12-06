# KhetGPT Frontend

Multi-page website for KhetGPT, an AI field companion for Indian farmers.
Plain HTML, CSS and JavaScript with no build step and no framework.

Backend repo (required, it serves all the data):
https://github.com/2k24csaimlid2412456-arch/khetgpt-backend

## Pages

- `index.html`: home page with an overview of all features
- `diagnose.html`: upload a leaf photo, get disease detection and treatment links
- `weather.html`: weather-based disease risk, with a "Use My Location" button
- `mandi.html`: live mandi prices by crop and state
- `satellite.html`: NASA satellite imagery (True Color and NDVI)
- `schemes.html`: browse government schemes and ask questions
- `portal.html`: farmer login, profile, personalized advisory, notifications

A floating chat widget (`chat-widget.js`) appears on every page. It supports
text, Hindi voice input and leaf photo upload.

## Run Locally

1. Start the backend first (see the backend README). It must be running at
   http://127.0.0.1:8000

2. Clone and serve this folder:

        git clone https://github.com/2k24csaimlid2412456-arch/khetgpt-frontend.git
        cd khetgpt-frontend
        python3 -m http.server 5600

3. Open http://localhost:5600 in Chrome.

## Notes

- The backend URL is set as `API_BASE` near the top of each page's script and
  in `chat-widget.js`. Change it there if your backend runs elsewhere.
- Voice input uses the browser Web Speech API, so Chrome is recommended.
- Login tokens are stored in the browser's localStorage.

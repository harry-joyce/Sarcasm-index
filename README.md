# Sarcasm Index 🙄

A joke web app for iOS Safari (and any modern browser) that listens through
your microphone and counts how many times it hears:

- "wow"
- "really"
- "oh really"
- "no way"

Everything runs client-side using the Web Speech API — no audio is ever sent
anywhere or stored on a server. Counts persist locally on the device via
`localStorage`.

## Using it on iPhone

1. Open the published page in **Safari** (Chrome on iOS doesn't support the
   speech APIs this app needs).
2. Tap the microphone button and allow microphone access when prompted.
3. iOS Safari periodically pauses speech recognition after a moment of
   silence — the app automatically restarts listening, so just leave it
   running.
4. Tap the button again to stop.

## Local development

This is a single static page (`index.html`), so you can just open it in a
browser or serve the folder with any static file server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. Note: speech recognition on iOS/Safari
requires a secure context (HTTPS), so local testing over plain HTTP works
best on desktop Chrome/Safari; test the real deployed HTTPS URL on iPhone.

## Deployment

This repo deploys to GitHub Pages via `.github/workflows/deploy-pages.yml`,
which runs on every push to `main`. One-time setup required in the GitHub
UI (not possible via API used here):

1. Go to the repo's **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.

After that, every push to `main` publishes automatically.

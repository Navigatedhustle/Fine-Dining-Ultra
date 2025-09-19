# Fine Dining Coach — Render Web Service

This repo serves the fallback single-page app using NGINX in a Docker container. No YAML. No build step.

## File list
- `index.html` — single-file app (Tailwind CDN), localStorage persistence.
- `Dockerfile` — NGINX container that serves `index.html`.
- `FineDiningCoach.tsx` — optional React+TS component for future SPA use.
- `.dockerignore` — ignores common junk but allows index.html.

## Local test
```
docker build -t fine-dining-coach .
docker run -it --rm -p 8080:80 fine-dining-coach
```
Open http://localhost:8080

## Deploy on Render as Web Service
1) Push this repo to GitHub.
2) In Render, click New, then Web Service.
3) Select the repo and branch main.
4) Environment: Docker. No build command needed.
5) Create Web Service and wait for deploy.

## Updates
Edit `index.html`, commit, push. Render redeploys automatically.

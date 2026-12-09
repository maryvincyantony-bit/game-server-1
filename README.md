# Game Server 1

Standalone multiplayer game-server prototype. This is an original project and is not affiliated with or compatible with Roblox.

## Deploy on Render
- Runtime: Python
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

## Configuration
Set `INTERNAL_API_TOKEN` as a secret environment variable in Render. Never commit credentials.

This starter provides health/status endpoints and a small in-memory session registry. It is not yet a full real-time game engine.

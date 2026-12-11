# Game Server 1

Standalone multiplayer game-server prototype. This is an original project and is not affiliated with or compatible with Roblox.

## Deploy on Render
- Runtime: Python
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

## Configuration
Set `INTERNAL_API_TOKEN` as a secret environment variable in Render. Never commit credentials.

This starter provides health/status endpoints and a small in-memory session registry. It is not yet a full real-time game engine.

## Player WebSocket state restoration

- Join/reconnect through the controller first; do not send the controller's `INTERNAL_API_TOKEN` to clients.
- Connect to the worker WebSocket URL returned by the controller: `wss://.../ws/{session_id}?player_id={player_id}`.
- On connection, the worker sends `{"type":"session_state","session_id":"...","data":{...}}` before room events. The game client must apply `data` to its own game-state model before resuming play.
- The worker stores a JSON snapshot (maximum 64 KiB) and relays room messages. It is not itself a game engine and cannot interpret game-specific state.

The internal worker routes for session creation, joining, leaving, checkpoint writes and deletion require the shared server-side Bearer token.


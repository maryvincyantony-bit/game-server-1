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



## Folder-based HTML worlds

Worlds are uploaded to the controller as ZIP packages. Include the complete game
folder and preserve relative paths:

```text
game.zip
  index.html
  assets/
  scripts/
  levels/
    level-01/
      index.html
    level-02/
      index.html
```

The package may also contain one enclosing game directory with its own
`index.html`. The worker downloads and extracts the package into its local
cache when the controller calls `POST /worlds/load`.

After loading, the worker serves:
- `GET /worlds/{world_id}/content` — game entrypoint.
- `GET /worlds/{world_id}/content/{path}` — HTML, JavaScript, CSS, images and other files.
- `GET /worlds/{world_id}/manifest` — game entrypoint and level manifest.
- `GET /worlds/{world_id}/levels` — available level entrypoints.

Static game files are public content. Keep secrets and private data out of HTML,
JavaScript, and asset packages. The worker handles file delivery and WebSocket
transport; the game code remains responsible for gameplay logic and state rules.

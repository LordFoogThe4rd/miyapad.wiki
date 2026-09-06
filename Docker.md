# Docker

Run Miyapad in a Docker container with persistent storage. This is the easiest way to self-host with the full backend feature set.

---

## Quick Start (docker-compose)

1. **Set up your configuration:**
   ```bash
   cp server/.env.example server/.env
   ```
   Edit `server/.env` and set a strong password for `MIYAPAD_PASSWORD`. Also add `MIYAPAD_HOST=0.0.0.0` — the server only listens on `127.0.0.1` by default (see [[Getting-Started]]), which is unreachable from outside the container, so this is required for the port mapping to work.

2. **Start the server:**
   ```bash
   docker compose -f server/docker-compose.yml up --build -d
   ```

3. **Open your browser** to [http://localhost:3000](http://localhost:3000). The server restarts automatically unless stopped.

### Stopping

```bash
docker compose -f server/docker-compose.yml down
```

---

## Building Manually

If you prefer not to use docker-compose:

```bash
docker build -t miyapad -f server/Dockerfile .
docker run -p 3000:3000 miyapad
```

---

## Configuration

Copy `server/.env.example` to `server/.env` and configure:

| Variable | Description |
|---|---|
| `MIYAPAD_HOST` | Set to `0.0.0.0` so the server is reachable from outside the container — it binds to `127.0.0.1` only by default |
| `MIYAPAD_LOGIN` | Username for authentication |
| `MIYAPAD_PASSWORD` | **Set a strong password** — anyone with access can store/load sessions and proxy requests |
| `MIYAPAD_STORAGE_PATH` | SQLite database path (default: `/storage/web-session-storage.db`) |

See [[Server-Features]] for all available options.

---

## Data Persistence

The compose file mounts a named volume `storage` at `/storage`. Your SQLite database lives there by default and persists across container restarts.

---

## HTTPS with nginx

To serve over HTTPS:

1. Copy the override file:
   ```bash
   cp server/docker-compose.override.example.yml server/docker-compose.override.yml
   ```

2. Uncomment the `services:` line and the `ADD HTTPS SUPPORT` block.

3. Place your certificate files in `server/https/`:
   ```
   server/https/
     nginx.conf
     public.crt
     private.key
   ```

4. Restart to serve on `https://localhost:3443`.

---

## Accessing Host AI Servers from Docker

When running AI backends (Ollama, etc.) on your host machine, use `host.docker.internal` instead of `localhost` in Miyapad's server field:

| Platform | Setup |
|---|---|
| **macOS / Windows** | Works out of the box — use `http://host.docker.internal:11434` as the endpoint |
| **Linux** | Uncomment the `ADD LOCALHOST AI SERVER SUPPORT FOR LINUX USERS` block in `docker-compose.override.yml` to add `host.docker.internal:host-gateway` to `extra_hosts` |

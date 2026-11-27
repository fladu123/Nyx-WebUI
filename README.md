# Nyx

**A self-hosted AI workspace for your own Ollama models.**

Nyx gives you one local web interface for working with large language models: streaming chat, projects, documents and file context, plus model and node management, search, themes and user administration. Everything runs on your own hardware. No prompt and no file leaves your network.

---

## Features

- **Streaming chat** with any model available on your Ollama nodes
- **Projects** to group related chats
- **Documents and file context**: give the model files to work with
- **Search** across your workspace
- **Model and node management**: connect several Ollama instances, with priority-based failover
- **Administration**: user approval and roles; the first account becomes the administrator
- **Themes** for the interface

## Architecture

```text
Browser ──► nginx :80 ──┬──► /        static frontend (/var/www/nyx)
                        └──► /api     FastAPI backend (127.0.0.1:8000, systemd: nyx-backend)
                                           │
                                           ▼
                                  Ollama node(s) :11434
```

- **Frontend:** Vite build, served as static files by nginx
- **Backend:** Python / FastAPI, only reachable through the nginx proxy
- **Inference:** one or more Ollama instances on your network

## Requirements

- A Debian or Ubuntu server with `sudo` access
- At least one Ollama instance the server can reach

The installer sets up Python, Node.js, nginx, the backend and the frontend for you.

## Installation

Clone the repository on the server and run the installer:

```bash
git clone <repository-url> nyx
cd nyx
sudo bash ./install.sh
```

To use a domain name, pass it during installation:

```bash
sudo NYX_DOMAIN=nyx.example.com bash ./install.sh
```

Then open `http://<server-ip>/` (or your domain) and create the first account. **The first account is approved automatically and becomes the administrator.** Create it right after installation, before anyone else can reach the page.

### Defaults

| Component        | Default                    |
| ---------------- | -------------------------- |
| Backend service  | `nyx-backend` (systemd)    |
| Backend address  | `127.0.0.1:8000`           |
| Application dir  | `/opt/nyx`                 |
| Frontend files   | `/var/www/nyx`             |
| Web server       | nginx on port `80`         |

## Configuration

The installer reads these environment variables:

| Variable       | Default        | Purpose                                              |
| -------------- | -------------- | ---------------------------------------------------- |
| `NYX_DOMAIN`   | *(empty)*      | Domain name for the nginx server block               |
| `NYX_PORT`     | `8000`         | Local backend port                                   |
| `NYX_APP_DIR`  | `/opt/nyx`     | Install location of the backend                      |
| `NYX_WEB_ROOT` | `/var/www/nyx` | Location of the built frontend                       |
| `NYX_API_URL`  | *(empty)*      | API base URL, only if the API runs on another host   |

Example:

```bash
sudo NYX_DOMAIN=nyx.example.com \
     NYX_PORT=8000 \
     NYX_APP_DIR=/opt/nyx \
     NYX_WEB_ROOT=/var/www/nyx \
     bash ./install.sh
```

Leave `NYX_API_URL` empty with the default nginx setup. The browser then sends same-origin requests to `/api`.

### Runtime configuration

The frontend reads its runtime settings from:

```text
/var/www/nyx/config.js
```

You can change `API_URL` there without rebuilding the frontend.

## Connecting Ollama

1. Sign in as administrator.
2. Open **Nodes**.
3. Add the URL of your Ollama instance, for example:

   ```text
   http://192.168.1.138:11434
   ```

Nyx checks every configured node and switches to the next one by priority if a node is down. Select a model in the chat before you send your first message.

## Operations

```bash
sudo systemctl status nyx-backend      # service status
sudo systemctl restart nyx-backend     # restart backend
sudo journalctl -u nyx-backend -f      # follow logs
sudo nginx -t                          # test nginx config
sudo systemctl reload nginx            # apply nginx changes
```

## Development

**Frontend** (Vite dev server):

```bash
npm ci
npm run dev
```

**Backend** (second terminal):

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

On Windows PowerShell, activate the virtual environment with:

```powershell
.\.venv\Scripts\Activate.ps1
```

**Production build:**

```bash
npm run build
```

The installer runs this build automatically.

## Security notes

- Ollama has **no authentication** on port `11434`. Only expose it to the Nyx server, not to the whole network or the internet (firewall or separate VLAN).
- Nyx serves plain HTTP on port `80`. Use HTTPS (for example with a reverse proxy or Let's Encrypt) before you make it reachable outside your LAN.
- The backend listens on `127.0.0.1` only and is reached through nginx.

## License

Nyx-WebUI is free software, licensed under the **GNU Affero General Public License v3.0** (AGPL-3.0). See [LICENSE](LICENSE).

You may use, study, change and share Nyx. If you distribute a modified version, **or run it as a service that other people use over a network**, you must make your source code available under the same license.

Copyright (C) 2026 Flavio Knobel

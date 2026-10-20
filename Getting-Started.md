# Getting started

## Use the deployed application

1. Open [Injecticide over HTTPS](https://injecticide.daf-tech.com). Complete the deployment's access sign-in when requested.
2. Check the version badge; this guide's baseline is **0.4.1**.
3. Choose **Open testing & scanning** for endpoint tests or static package inspection, or **Explore architecture** for maps and test planning.
4. Follow the guide for your task. Package scanning and architecture planning do not require a model API key. Endpoint testing requires a configured target and credentials.

Use HTTPS or localhost for canvas editing. Creating components uses a browser API unavailable on ordinary remote HTTP origins; see [troubleshooting](Operations-and-Contributing#troubleshooting).

## Run a local web candidate

Use Python 3.11 for the current web application, matching its Docker runtime. The application imports `tomllib`.

```sh
git clone https://github.com/Mr-GraphnStaff/Injecticide.git
cd Injecticide
python -m venv .venv
```

Activate the environment using the command appropriate to your shell:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```sh
# Linux/macOS
. .venv/bin/activate
```

Then:

```sh
python -m pip install -r requirements.txt
python -m uvicorn webapp.api:app --host 127.0.0.1 --port 8000
```

Open `http://localhost:8000`. API documentation is at `/api/docs`; the actual version is at `/api/app/version`.

This command starts the web process only. With no `SKILL_SANDBOX_URL`, the web API uses its in-process static scan fallback; it does not reproduce production's scanner-container isolation. The research collector is a separate service. Use the checked-in Compose topology when testing those service boundaries.

The optional `python run_web.py` launcher currently binds port **8080**, not 8000. The explicit command above avoids that ambiguity.

## Keep results

- Download endpoint reports before the process/session is lost. Web test sessions are held in process memory.
- Save/export architecture maps explicitly; they are not a server-side project library.
- Share only the architecture, prompts and report content you intend to disclose. Do not place credentials in map labels or notes.

[Next: testing and scanning](Testing-and-Scanning) · [Next: architecture playground](Architecture-Playground)

Source: [web API](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/webapp/api.py), [launcher](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/run_web.py), [Compose](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/docker-compose.yml).

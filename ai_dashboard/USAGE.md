# Running Tremor-Pro locally

See the repository [README](../README.md) for the system overview, Wi-Fi setup, data notes and device safety limits.

## Requirements

- Python 3.10 or newer
- Node.js and npm
- PlatformIO Core or the VS Code PlatformIO extension for firmware work
- ESP32 DevKit-compatible board and MPU6050 module for live device capture

The dashboard and backend can be explored without connecting an ESP32, but live capture requires firmware and a device reachable from the browser.

## Backend

```powershell
cd ai_dashboard/backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

The SQLite profile database is created as `profiles.db` in the backend working directory by default. Set `TREMOR_PROFILE_DB_PATH` to use another path. Do not commit local databases or identifiable health information.

## Frontend

In a second terminal, from the repository root:

```powershell
cd ai_dashboard
npm install
npm run dev
```

Open the Vite URL (typically `http://localhost:5173`). The API defaults to `http://localhost:8000`; set `VITE_BACKEND_URL` in a local `.env` file to override it.

## Device credentials and firmware

Copy `include/TremorSecrets.example.h` to `include/TremorSecrets.h`, then set the local Wi-Fi credentials. The private file is ignored by Git. Build/upload firmware from the repository root with PlatformIO. Upload the filesystem image (`pio run -t uploadfs`) so SPIFFS contains the dashboard assets used by the device web server.

The device starts an open `TremorDevice` access point if credentials are blank or it cannot connect to the configured network. Use that development fallback only in a trusted, isolated environment; device endpoints do not have authentication.

## Analysis behavior

The default session report uses deterministic rules. The optional MedGemma endpoint is only used when `KAGGLE_MEDGEMMA_URL` is configured and reachable; failures fall back to the local rule-based report. Random Forest classification is exposed separately and depends on the model and its training data. None of these outputs are clinically validated or diagnostic.

# Deployment and operations

Detailed notes for running the review app on a server. The [README](../README.md) has the short version.

## Environment (`.env`)
Use `.env` in repo root. Current required values:

```env
SECRET_KEY=replace-with-long-random-secret
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change-admin-password
ENABLE_SOFT_DELETE=true
AUTO_INGEST_ON_STARTUP=true
```

Notes:
- Runtime reads `.env`.
- There is no `.env.example`; create `.env` yourself.

## Gradio launcher options

The launcher reads these settings:
- `GRADIO_SHARE=true|false` (default `true`)
- `GRADIO_HOST` (default `0.0.0.0`)
- `GRADIO_PORT` (default `7860`)

Examples:

```bash
GRADIO_SHARE=false ./gradio/run_gradio.sh
GRADIO_PORT=7871 ./gradio/run_gradio.sh
GRADIO_HOST=0.0.0.0 GRADIO_PORT=7871 ./gradio/run_gradio.sh
```

Behavior:
- Main app path: `/app`
- Panel path:
  - `/` when share mode is on
  - `/gradio` when share mode is off
- API path: `/api/v1/*`
- If `frontend/dist` is missing, launcher attempts build (requires npm).
- If selected port is busy, launcher exits with a clear message.

Public link notes:
- Share mode prints a temporary `*.gradio.live` URL.
- Link lifetime is temporary (typically around one week).
- If link is not printed, outbound tunnel/network may be blocked.

## Gradio deployment on a server (no Docker, no sudo)
Use this if you are deploying on a fresh server account.

### 1) What must exist
- Python 3.10+ available as `python3`
- Git (to clone/update repo)
- Dataset directories and files:
  - `data/masks`
  - `data/generated`
- Optional: Node.js + npm only if `frontend/dist` is missing

### 2) If Node/npm is not available
You have two valid paths:
- Build frontend on another machine and copy `frontend/dist` to server.
- Install Node in user-space (`nvm`) and allow server build.

### 3) Prepare repository
```bash
cd <your-workspace>
git clone <your-repo-url> dataset_review_app
cd dataset_review_app
```

### 4) Prepare dataset
```bash
mkdir -p data/masks data/generated data/.trash
# copy your files into data/masks and data/generated
```

### 5) Create `.env`
```env
SECRET_KEY=replace-with-a-long-random-secret
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change-this-password
ENABLE_SOFT_DELETE=true
AUTO_INGEST_ON_STARTUP=true
```

Optional overrides (only if needed):
```env
DATABASE_URL=sqlite:////absolute/path/to/review.db
DATASET_ROOT_DIR=/absolute/path/to/data
APP_CONFIG_PATH=/absolute/path/to/app_config.yaml
SESSION_COOKIE_SECURE=false
```

### 6) Start app
Foreground:
```bash
chmod +x gradio/run_gradio.sh
GRADIO_HOST=0.0.0.0 GRADIO_PORT=7860 GRADIO_SHARE=true ./gradio/run_gradio.sh
```

Background:
```bash
chmod +x gradio/run_gradio.sh
nohup env GRADIO_HOST=0.0.0.0 GRADIO_PORT=7860 GRADIO_SHARE=true ./gradio/run_gradio.sh > gradio.log 2>&1 &
```

### 7) Verify
```bash
curl -I http://127.0.0.1:7860/
curl -I http://127.0.0.1:7860/app
curl -I http://127.0.0.1:7860/api/v1/auth/me
```

Expected:
- `/` returns Gradio panel (`200`)
- `/app` returns React app HTML (`200`)
- `/api/v1/auth/me` returns `401` before login (this is correct)

### 8) Logs and process operations
View logs:
```bash
tail -f gradio.log
```

Stop by port:
```bash
lsof -iTCP:7860 -sTCP:LISTEN
kill <PID>
```

Restart:
```bash
lsof -iTCP:7860 -sTCP:LISTEN
kill <PID>
nohup env GRADIO_HOST=0.0.0.0 GRADIO_PORT=7860 GRADIO_SHARE=true ./gradio/run_gradio.sh > gradio.log 2>&1 &
```

### 9) Running multiple apps on same server
Use separate ports and separate state/data paths per app.

Example app A:
```bash
nohup env GRADIO_PORT=7860 ./gradio/run_gradio.sh > appA.log 2>&1 &
```

Example app B:
```bash
nohup env GRADIO_PORT=7861 DATABASE_URL=sqlite:////path/appB.db DATASET_ROOT_DIR=/path/appB_data ./gradio/run_gradio.sh > appB.log 2>&1 &
```

## Persistence and restarts
- App state persists across restart as long as DB and `data/` are preserved.
- Gradio default DB is `data/review.db`.
- Restart continues from latest saved state (autosave is immediate).
- If trash files are externally purged, old soft-delete undo/restore may fail for those purged files.

## API
- Auth:
  - `POST /api/v1/auth/login`
  - `POST /api/v1/auth/logout`
  - `GET /api/v1/auth/me`
- Review:
  - `GET /api/v1/review/queue`
  - `GET /api/v1/review/group/{group_id}`
  - `GET /api/v1/review/history`
  - `POST /api/v1/review/decision`
  - `POST /api/v1/review/decision/bulk`
  - `POST /api/v1/review/undo/{image_id}`
- File ops:
  - `POST /api/v1/files/soft-delete/{image_id}` (admin)
  - `POST /api/v1/files/undo/{image_id}` (admin)
  - `POST /api/v1/files/restore/{operation_id}` (admin)
- Progress / ingest / media:
  - `GET /api/v1/progress/summary`
  - `POST /api/v1/ingest/run` (admin)
  - `GET /api/v1/media/mask/{group_id}`
  - `GET /api/v1/media/image/{image_id}`

## Resetting to a test baseline
Save baseline once:

```bash
./infra/scripts/save-test-baseline.sh
```

Restore baseline later (files + DB review state reset + re-ingest):

```bash
./infra/scripts/restore-test-baseline.sh
```

`restore-test-baseline.sh` supports both:
- Docker backend path (if container is running)
- Local Gradio/non-Docker path


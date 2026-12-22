# Dataset review app for generated images

Generated images have to be checked before they go into a dataset, and doing it by hand in a file browser is slow and easy to get wrong. I built a web app for that review: a reviewer sees a mask next to the images generated for it, keeps the ones that match and removes the ones that don't. Every decision saves at once, the app never permanently deletes anything, and every removal is logged and can be undone. I built it to support dataset review and verification for the CUBS lab.

[How to deploy](docs/DEPLOYMENT.md)

## What it does

- **Reviews one mask at a time.** It shows a mask beside its generated images, four at a time, replaces each card as soon as it has a decision, and moves to the next mask when every image is resolved.
- **Handles images in bulk.** Reviewers select several images (mouse or keyboard shortcuts) and keep or remove them in one step. Decisions save immediately, and the last batch can be undone.
- **The app never deletes a file.** A removed image is moved to a trash folder, not deleted. Each removal records who made it and when, and an admin can restore it.
- **Separates roles.** Everyone logs in. Reviewers can keep images and browse the review history; only admins can remove files or load new data.
- **Runs where Docker isn't allowed.** It deploys with Docker Compose, or through a small Gradio launcher on a shared server without Docker or admin rights.

## How it works

1. **Ingest.** The backend scans `data/masks/` and `data/generated/` and groups each mask with its generated images by file name, using the patterns in `app_config.yaml` (for example `sample01_mask.png` with `sample01_gen_1.png` and `sample01_gen_2.png`).
2. **Review.** The React app calls a FastAPI API. Each keep or remove decision is stored as a row with the reviewer, a reason code and a timestamp; the latest decision is the image's current state, and progress counts come from those states.
3. **Remove and restore.** A removal moves the file into `data/.trash/<date>/` and writes an audit row with the original path, the trash path, who did it and when. File paths are checked to stay inside the dataset folder. Undo or restore moves the file back and marks the image for review again.
4. **Protect it.** Passwords are hashed (PBKDF2-SHA256), sessions use signed cookies, and every request that changes something needs a CSRF token.

Tools: FastAPI, SQLAlchemy, PostgreSQL (Docker) or SQLite (Gradio mode), React with TypeScript and Vite, Nginx with HTTPS, Docker Compose, Gradio and pytest.

## Run it

Put your images in `data/masks/` and `data/generated/` (named as in `app_config.yaml`), then create a `.env` file in the repository root with your own values:

```env
SECRET_KEY=replace-with-a-long-random-secret
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change-this-password
ENABLE_SOFT_DELETE=true
AUTO_INGEST_ON_STARTUP=true
```

The admin account is created from these values on first start. There is no sign-up page, so reviewer accounts are added in the database.

**Option 1: Gradio launcher (no Docker, no sudo).** Needs Python 3.10+, plus Node.js and npm if `frontend/dist` has not been built yet.

```bash
chmod +x gradio/run_gradio.sh
GRADIO_SHARE=false GRADIO_PORT=7860 ./gradio/run_gradio.sh
```

The review app is then at `http://<host>:7860/app` and the API at `/api/v1/`. With `GRADIO_SHARE=true` (the default), Gradio also prints a temporary public `*.gradio.live` link.

**Option 2: Docker Compose** (PostgreSQL, Nginx and HTTPS with a self-signed certificate):

```bash
./infra/scripts/generate-dev-cert.sh
docker compose up -d --build
```

Then open `https://localhost`. Change the default database password in `docker-compose.yml` before using it beyond your own machine.

**Tests** (backend API, parsing, decision validation and the path guard):

```bash
docker compose exec -T backend pytest -q                    # Docker
PYTHONPATH=backend .venv-gradio/bin/pytest backend/tests -q  # Gradio setup
```

[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) covers a full server setup, running several copies on one server, restarts, the API routes and resetting to a test baseline.

## Repository layout

- `backend/`: FastAPI app, services, schemas and tests
- `frontend/`: React app
- `gradio/`: Gradio launcher ([notes](gradio/README.md))
- `infra/`: Nginx config and helper scripts
- `app_config.yaml`: how file names are grouped into masks and generated images
- `docker-compose.yml`: Docker deployment

## Data and license

The repository holds no images; the app reviews whatever you place in `data/`. It has no license file. Citation metadata is in [CITATION.cff](CITATION.cff).

## Author

Nathan Sankaran (M.S. Engineering Science, Data Science, University at Buffalo) · [swaminathansankaran.com](https://www.swaminathansankaran.com) · [GitHub](https://github.com/jinnn11)

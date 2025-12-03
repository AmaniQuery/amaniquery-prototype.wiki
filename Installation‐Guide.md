# Installation Guide

This covers detailed setup for all supported environments.

## Local (Manual) Installation

Follow instructions in [Getting Started](Getting-Started).

## Using Setup Script

Run the provided setup:
```bash
python setup.py
```
- Creates virtualenv and installs dependencies
- Generates `.env` file and creates project folders

Activate the virtual environment:
- **Windows (Powershell):**
  ```powershell
  venv\Scripts\activate
  ```
- **Linux/Mac:**
  ```bash
  source venv/bin/activate
  ```

## Configure Environment

Edit `.env` file with your API/database keys (see `.env.example` for required values).

## Docker Compose (Full Stack)

```bash
docker-compose up --build
```
- Spins up backend, frontend, vector DB, and Postgres.
- Access frontend: http://localhost:3000
- API: http://localhost:8000

## Render Deployment (Production)

1. Push code to GitHub
2. Connect repo to [Render](https://dashboard.render.com)
3. Use `render.yaml` for auto deploy
4. Output: https://api-amaniquery.onrender.com

## HuggingFace Spaces

- See [docs/HUGGINGFACE_DEPLOYMENT.md](https://github.com/Benaah/amaniquery/blob/main/docs/HUGGINGFACE_DEPLOYMENT.md) for details

---

See [Troubleshooting & FAQ](Troubleshooting-&-FAQ) for common setup fixes, or [Support](https://github.com/Benaah/amaniquery/issues) for help.
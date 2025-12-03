# API Reference

AmaniQuery exposes a RESTful API for queries, sharing, and system operations.

## Main Endpoints

- `POST /query` – Query the knowledge base
- `POST /query/stream` – Real-time streaming answers
- `POST /query/hybrid` – Hybrid retrieval-augmented answers
- `GET /docs` – Interactive OpenAPI documentation (FastAPI)
- `GET /health` – Health/status check

### Social Media Sharing

| Endpoint                | Description                                   |
|-------------------------|-----------------------------------------------|
| `POST /share/format`    | Format result for platform posting            |
| `POST /share/preview`   | Preview output for each platform              |
| `POST /share/generate-link` | Generate shareable link                   |
| `GET  /share/platforms`    | List supported sharing platforms           |

### Hybrid RAG (Module 7)

See [`Module7_NiruHybrid/API_REFERENCE.md`](https://github.com/Benaah/amaniquery/blob/main/Module7_NiruHybrid/API_REFERENCE.md) for:

- `/query/hybrid`
- `/diffusion/generate`
- `/retention/update`
- `/stream/query`
- `/hybrid/stats`

### Python API

You can directly use methods from modules such as
- `Module4_NiruAPI/agents/`
- `Module7_NiruHybrid/hybrid_encoder.py`

### Model Schema

The API returns pydantic models (see `Module4_NiruAPI/models/__init__.py`).

---

**Try it out live at**: [http://localhost:8000/docs](http://localhost:8000/docs) (or your deployed API URL).
# Configuration

AmaniQuery uses environment variables and config files for setup.

## 1. Environment Variables

Copy `.env.example` to `.env` and update:

```env
# Backend
DATABASE_URL=postgresql://username:password@host/db?sslmode=require
QDRANT_URL=https://<your-qdrant-instance>
QDRANT_API_KEY=your-qdrant-key

# For pipeline modules:
MAX_WORKERS=4
BATCH_SIZE=100

# Moonshot/HuggingFace API integration
MOONSHOT_API_KEY=your-moonshot-key
```

Explore `.env.example` for the complete list.

## 2. Configuration YAML

`config/sources.yaml` allows you to:
- Add/remove document/news data sources
- Control crawl schedules
- Set embedding and chunking parameters

Example:
```yaml
kenyalaw:
  url: https://kenyalaw.org/
  fetch_interval: "1w"
```

## 3. Module-Specific Config Files

Each module (e.g., `Module2_NiruParser/config.py`) has settings you can adjust:
- Chunk size and overlap
- Embedding models
- Output locations

## 4. Frontend Variables

Frontend uses `NEXT_PUBLIC_API_URL` set in Vercel/Netlify for deployment.

---

For advanced tweaking, refer to the individual module README files.
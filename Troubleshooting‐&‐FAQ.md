# Troubleshooting & FAQ

## Common Installation & Runtime Issues

### Docker

- **Port conflicts:**  
  Run: `netstat -tulpn | grep :3000` and `:8000`
- **Database connection issues:**  
  - Check DB is running  
  - Use correct connection string (`DATABASE_URL`)

### Out of Memory / Slow Queries

- Increase memory/CPU (in Docker/K8s)
- For batch/worker tuning, edit `MAX_WORKERS`, `BATCH_SIZE` in `.env`

### Build/Deploy Problems (HuggingFace, Render, Vercel)

- *Error*: Out of memory during build  
  Solution: Use smaller images, optimize dependencies
- *Error*: Port binding failed  
  Solution: Ensure `PORT` env variable matches what is used by app

### API Doesn’t Respond

- Confirm backend is running: `python -m Module4_NiruAPI.api`
- Check logs for traceback

### Android App

- Use `10.0.2.2` (not `localhost`) for API base URL in the emulator
- Confirm backend is reachable from device

---

## Frequently Asked Questions

**Q: Can I run parts of the system independently?**  
A: Yes. Each major module (API, NLP, sharing) is decoupled.

**Q: Where is my data stored?**  
A: All processed data is in the `data/` folder. Database and vector store credentials configurable in `.env`.

**Q: How do I report bugs or get help?**  
A:  
- For bugs and feature requests: [GitHub Issues](https://github.com/Benaah/amaniquery/issues)
- For community Q&A: [GitHub Discussions](https://github.com/Benaah/amaniquery/discussions)
- For tech support: Email (see repo docs)

---

If your issue isn’t listed here, see module-specific docs, or [open a new issue](https://github.com/Benaah/amaniquery/issues).
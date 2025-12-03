# Getting Started

Welcome to **AmaniQuery** – Kenya’s open-source AI platform for legal, parliamentary, and news intelligence! 🚀

## Prerequisites

- Python 3.10+ (for backend)
- Node.js 18+ (for frontend)
- PostgreSQL (Neon.tech recommended, or compatible)
- Redis (local or remote)
- Qdrant (vector DB), MinIO/S3 (for document storage, optional)

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/Benaah/amaniquery.git
cd amaniquery
```

### 2. Backend Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt

# Copy environment template & edit with your config
cp .env.example .env
nano .env
```

Populate your `.env` file with API keys & database URLs as needed.

### 3. Initialize the Database

```bash
python -m Module3_NiruDB.populate_db
```

### 4. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

- Frontend available at http://localhost:3000

### 5. Run the Application

In one terminal:
```bash
python -m Module4_NiruAPI.api
```
- API docs at http://localhost:8000/docs

In another terminal (frontend already running):
```bash
npm run dev
```

---

**For full-stack deployment & Docker use, see the [Installation Guide](Installation-Guide).**
# ARTISAN / ARTKALA (SIH26090)

Market linkage, smart cataloging, and cluster fulfillment platform built for Smart India Hackathon problem statement **SIH26090**.

Live frontend deployment: [art-kala.vercel.app](https://art-kala.vercel.app)

![ARTKALA Marketplace Home](docs/screenshots/artkala_home.png)

## What it does

ARTISAN connects rural craft makers with individual and enterprise buyers around verified production capacity instead of static product listings:

- **Voice and photo cataloging:** Artisans upload a workbench photo and record or type a product description. The backend runs OpenCV image enhancement (`POST /ai/image-enhance`), optional local `faster-whisper` ASR (`POST /ai/transcribe`), optional Ollama (`gemma3:4b`) or OpenAI-compatible catalog extraction, and English/Hindi NLLB translation (`POST /ai/translate`).
- **Hunar Capability Twin:** Tracks claimed, verified, and quality-observed capacity per artisan (`/hunar/{artisan_id}`), updated when orders pass quality checks (`POST /quality/check`).
- **B2B demand matching and cluster allocation:** Parses bulk buyer requirements (`/buyer/requirements`), scores artisans (`/matching/{requirement_id}`), and splits large orders across a cluster's member makers (`/clusters/{cluster_id}/allocate`).
- **Cost-plus and benchmark pricing:** Computes transparent pricing floors and comparable ranges (`POST /pricing/estimate`, `POST /pricing/estimate-upload`) from material, labor, packaging, logistics, and `data/market_benchmarks.json`.

## Interface previews

| Artisan Studio (`/artisan`) | B2B Cluster Allocation (`/business`) |
| :---: | :---: |
| ![ARTKALA Artisan Studio](docs/screenshots/artkala_artisan.png) | ![ARTKALA B2B Cluster Allocation](docs/screenshots/artkala_business.png) |

## Repository structure

```text
├── SIH_artisians_backend/          # FastAPI API, SQLAlchemy models, Alembic, OpenCV & local AI services
│   ├── app/
│   │   ├── api/                    # Routers: ai, artisans, buyers, clusters, graph, hunar, matching, orders, pricing, products, quality
│   │   ├── models/                 # SQLAlchemy ORM entities
│   │   ├── schemas/                # Pydantic request/response schemas
│   │   └── services/               # Image, ASR, translation, LLM, pricing, matching, allocation & Neo4j adapters
│   ├── alembic/                    # Database migrations (configured in alembic.ini)
│   ├── data/market_benchmarks.json # Benchmark comparables dataset
│   ├── scripts/seed_demo.py        # Synthetic demo data seeder (CL_MH_BAMBOO, ART001-ART004, REQ_DEMO_2000)
│   ├── tests/                      # Pytest backend suite
│   ├── requirements.txt            # Core FastAPI, SQLAlchemy, Alembic & OpenCV dependencies
│   ├── requirements-ai.txt         # Optional local Whisper, Transformers, Torch & Sentence-Transformers
│   └── .env.example                # Backend environment template (defaults to SQLite artisan.db)
├── SIH_artkala_frontend/           # Next.js 16 App Router, React 19, Tailwind CSS 4, Three.js
│   ├── src/app/                    # App Router pages (/, /auth, /artisan, /business, /shop, /cart)
│   └── public/images/              # Static assets including artisan-potter-hero.jpg
└── docs/screenshots/               # Captured live UI screenshots
```

## Prerequisites

- Git
- Python 3.11 or 3.12+
- Node.js 18+ or 20 LTS and npm
- Optional: FFmpeg (audio uploads) and [Ollama](https://ollama.com/) (`ollama run gemma3:4b`) for local multimodal catalog generation

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/moksh-09/ArtKala.git
cd ArtKala
```

### 2. Backend (`SIH_artisians_backend`)

```bash
cd SIH_artisians_backend
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

Configure environment variables and seed demo data (uses local SQLite `artisan.db` by default, so PostgreSQL and Docker are not required):

```bash
cp .env.example .env
python scripts/seed_demo.py
uvicorn app.main:app --reload --port 8000
```

- Health check: `http://localhost:8000/health`
- Swagger UI: `http://localhost:8000/docs`
- AI provider status: `http://localhost:8000/ai/status`

#### Optional local AI models

Install `pip install -r requirements-ai.txt` (or `pip install -e '.[ai]'`) and enable the models you want in `SIH_artisians_backend/.env`:

```dotenv
# Regional speech-to-text (faster-whisper)
ENABLE_LOCAL_WHISPER=true
WHISPER_MODEL=small

# English <-> Hindi translation (NLLB-200)
ENABLE_LOCAL_TRANSLATION=true
TRANSLATION_MODEL=facebook/nllb-200-distilled-600M

# Local multimodal catalog generation (Ollama)
ENABLE_OLLAMA=true
OLLAMA_MODEL=gemma3:4b
OLLAMA_BASE_URL=http://localhost:11434
```

You can also set `OPENAI_API_KEY` (and optional `OPENAI_BASE_URL`) for hosted OpenAI-compatible inference, or enable Neo4j (`GRAPH_ENABLED=true`) for the optional graph adapter. When Neo4j is off or unreachable, matching falls back to relational queries.

### 3. Frontend (`SIH_artkala_frontend`)

In a second terminal:

```bash
cd SIH_artkala_frontend
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm install
npm run dev
```

Open `http://localhost:3000`. (`src/lib/api/apiClient.ts` defaults to `http://localhost:8000` when `NEXT_PUBLIC_API_URL` is unset.)

## Frontend routes and workflow

Verified App Router pages in `SIH_artkala_frontend/src/app/`:

- `/` — Storefront landing page, featured crafts, and capability overview.
- `/auth` — Role selector sign-in/sign-up for Artisan (`/artisan`) or Buyer (`/shop`).
- `/artisan` — Artisan studio showing active listings, capacity, QC pass rate, and B2B order milestones.
- `/artisan/products/new` — Photo + voice cataloging flow, AI draft refinement (`POST /products/refine-catalogue`), and pricing estimator.
- `/business` — Institutional B2B procurement form, cluster matching, and per-artisan capacity allocation.
- `/business/orders` — Wholesale order status tracker (`all`, `pending`, `on_the_way`, `completed`).
- `/shop` — Retail catalog with craft and material filters.
- `/shop/product/[id]` — Product detail, craft provenance, and B2B inquiry.
- `/shop/artisan/[id]` — Public artisan guild profile and Hunar capability record.
- `/cart` — Shopping cart and simulated guild order placement.

## Backend API endpoints

- `GET /health` — Service health status.
- `GET /ai/status`, `POST /ai/image-enhance`, `POST /ai/transcribe`, `POST /ai/translate`, `POST /ai/extract-product`, `POST /ai/generate-description` — Image processing and AI services.
- `POST /artisans`, `GET /artisans`, `GET /artisans/{artisan_id}`, `PATCH /artisans/{artisan_id}` — Artisan profiles.
- `POST /products`, `GET /products`, `GET /products/{product_id}`, `GET /artisans/{artisan_id}/products`, `POST /products/analyze`, `POST /products/refine-catalogue`, `POST /products/{product_id}/confirm` — Product catalog and multimodal drafting.
- `GET /hunar/{artisan_id}`, `GET /hunar/{artisan_id}/evidence` — Hunar capability twin and evidence history.
- `POST /buyer/requirements`, `GET /buyer/requirements`, `POST /matching/{requirement_id}`, `POST /clusters/{cluster_id}/allocate` — B2B requirements, matching, and cluster splitting.
- `POST /orders`, `GET /orders`, `PATCH /orders/{order_id}/status`, `POST /quality/check`, `GET /quality/checks` — Order lifecycle and quality checks.
- `POST /pricing/estimate`, `POST /pricing/estimate-upload`, `GET /pricing/benchmarks` — Cost-plus and benchmark pricing.
- `GET /graph/status`, `GET /graph/artisans/{artisan_id}`, `GET /graph/products/{product_id}/relations`, `GET /graph/requirements/{requirement_id}/matches` — Optional Neo4j graph views.

## Verification

Backend tests (`SIH_artisians_backend/`):

```bash
cd SIH_artisians_backend
PYTHONPATH=. pytest -q
```

Checked in this repository:
- `7 passed, 1 failed` in `SIH_artisians_backend/tests/`: `test_matching_allocation.py` and `test_real_ai_services.py` pass; `test_api_flow.py::test_vertical_slice_api_flow` currently fails with HTTP `422` because `POST /products` enforces a `description` length of at least 15 characters.
- `https://art-kala.vercel.app` renders live across `/`, `/artisan`, and `/business` (verified via headless Chrome captures in `docs/screenshots/`).

## Troubleshooting

- `ModuleNotFoundError: No module named 'app'` — Run `uvicorn app.main:app` or `PYTHONPATH=. pytest` from inside `SIH_artisians_backend/`.
- Port `8000` or `3000` already in use — Free the port (`lsof -ti :8000 | xargs kill -9`) or pass `--port 8001` / `-p 3001`.
- Frontend cannot reach backend — Confirm `uvicorn` is running on port `8000` and `NEXT_PUBLIC_API_URL=http://localhost:8000` is set in `SIH_artkala_frontend/.env.local`.

## License

Developed for Smart India Hackathon (`SIH26090`). Distributed under the MIT License.

# Implementation Plan: Selenium + LangExtract + NeMo Retriever Orchestrated by n8n

This plan is written so an automation assistant (like Cline) can implement the project step‑by‑step in your IDE.

Recommended repo name: `n8n-gemini-nemo-crawler`.

---

## 0. Overview

We will build:

- A **scraper service** (ARM64 Docker) that:
  - Uses **Selenium + Chromium** (headless) to load pages.
  - Uses **LangExtract (Gemini)** for structured extraction (e.g., products).
  - Uses **NeMo Retriever (nv‑ingest)** to extract + embed content.
  - Stores NeMo embeddings + text into **Postgres + pgvector**.
  - Is configured via:
    - `.env` – secrets & infra (API keys, DB creds, hostnames).
    - `config.toml` – crawl jobs and app options.
  - Exposes endpoints:
    - `POST /scrape` – LangExtract.
    - `POST /scrape_nemo_pgvector` – NeMo → pgvector.
    - `GET /jobs` – list config jobs.
    - `POST /run_job` – run a named job from `config.toml`.

- An **n8n service** that:
  - Uses Cron to trigger jobs.
  - Calls the scraper via HTTP.
  - For LangExtract jobs: normalizes data and inserts into Postgres.
  - For NeMo jobs: just calls `run_job`; scraper writes to `web_pages`.

- A **pgvector Postgres** instance used both as:
  - n8n’s internal DB.
  - Vector DB backing NeMo embeddings.

All run locally with `docker compose up -d`. n8n UI is at `http://localhost:5678`.

---

## 1. Repository Layout

Create this tree:

```text
project-root/
  .env
  config.toml
  docker-compose.yml
  image-build/
    Dockerfile
    requirements.txt
    src/
      app.py
  postgres/
    schema.sql
  n8n-workflows/
    scraper-cron-postgres.json
  scripts/
    provision-n8n-workflows.sh
```

Ensure `.env` is in `.gitignore`.

---

## 2. Environment Configuration (.env)

Create `project-root/.env`:

```env
# Postgres / pgvector
POSTGRES_USER=n8n
POSTGRES_PASSWORD=n8n
POSTGRES_DB=n8n

# n8n
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=changeme
N8N_ENCRYPTION_KEY=some-long-random-string
N8N_API_KEY=some-long-random-api-key
GENERIC_TIMEZONE=America/Denver

# LangExtract / Gemini
LANGEXTRACT_API_KEY=your_gemini_or_langextract_key_here

# NeMo Retriever (nv-ingest)
NEMO_INGEST_HOST=nemo-ingest
NEMO_INGEST_PORT=7671
```

---

## 3. Crawl Configuration (config.toml)

Create `project-root/config.toml`:

```toml
[app]
name = "crawler-pipeline"
log_level = "info"
max_concurrent_jobs = 4

[crawl]
default_use_langextract = true
default_use_nemo_pgvector = false
default_user_agent = "MyCrawler/1.0 (+mailto:me@example.com)"
default_request_timeout_sec = 30

[[crawl.jobs]]
name = "example-products"
url = "https://example.com/products"
use_langextract = true
use_nemo_pgvector = false
schedule = "0 9 * * *"

  [crawl.jobs.langextract]
  extraction_class = "product"
  scope_selector = "div.product-list"

[[crawl.jobs]]
name = "docs-semantic-search"
url = "https://example.com/docs"
use_langextract = false
use_nemo_pgvector = true
schedule = "0 2 * * *"

  [crawl.jobs.nemo]
  store_full_content = true
  collection = "docs"
```

---

## 4. Postgres + pgvector Schema

Create `postgres/schema.sql`:

```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Table for NeMo-extracted, embedded web pages
CREATE TABLE IF NOT EXISTS web_pages (
    id          bigserial PRIMARY KEY,
    url         text NOT NULL,
    title       text,
    content     text,
    embedding   vector(2048),   -- adjust to match NeMo embedding dimension
    created_at  timestamptz DEFAULT now()
);

-- Table for structured product data from LangExtract
CREATE TABLE IF NOT EXISTS products (
    id         bigserial PRIMARY KEY,
    name       text,
    price      text,
    url        text,
    created_at timestamptz DEFAULT now()
);
```

---

## 5. Docker Compose Stack

Create `docker-compose.yml`:

```yaml
version: "3.8"

services:
  pgvector:
    image: pgvector/pgvector:pg17
    container_name: pgvector
    restart: unless-stopped
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pg-/var/lib/postgresql/data
      - ./postgres/schema.sql:/docker-entrypoint-initdb.d/schema.sql

  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=${N8N_BASIC_AUTH_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_BASIC_AUTH_PASSWORD}
      - N8N_API_KEY=${N8N_API_KEY}
      - GENERIC_TIMEZONE=${GENERIC_TIMEZONE}
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=pgvector
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=${POSTGRES_DB}
      - DB_POSTGRESDB_USER=${POSTGRES_USER}
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - ~/.n8n:/home/node/.n8n
    depends_on:
      - pgvector
      - scraper

  scraper:
    build:
      context: ./image-build
      dockerfile: Dockerfile
    image: local/selenium-langextract-scraper:latest
    container_name: scraper
    restart: unless-stopped
    environment:
      - LANGEXTRACT_API_KEY=${LANGEXTRACT_API_KEY}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
      - NEMO_INGEST_HOST=${NEMO_INGEST_HOST}
      - NEMO_INGEST_PORT=${NEMO_INGEST_PORT}
    expose:
      - "8000"

  # Optional NeMo Retriever ingestion microservice
  # nemo-ingest:
  #   image: nvcr.io/<org>/<nemo-ingest-image>:<tag>
  #   container_name: nemo-ingest
  #   restart: unless-stopped
  #   environment:
  #     - NEMO_INGEST_API_KEY=...
  #   ports:
  #     - "7671:7671"

volumes:
  pg-
```

---

## 6. Scraper Service: Python Dependencies

Create `image-build/requirements.txt`:

```text
selenium
fastapi
uvicorn[standard]
langextract
nemo-retriever-ingest
psycopg[binary]
tomli
```

---

## 7. Scraper Service: Dockerfile

Create `image-build/Dockerfile`:

```dockerfile
FROM --platform=linux/arm64 python:3.11-slim

ENV DEBIAN_FRONTEND=noninteractive

WORKDIR /app

# System deps for Chromium + driver
RUN apt-get update && \
    apt-get install -y \
        chromium \
        chromium-driver \
        fonts-liberation \
        wget \
        ca-certificates \
        unzip \
    && rm -rf /var/lib/apt/lists/*

# Python deps
COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt

# Copy config and app code
COPY ../config.toml /app/config.toml
COPY src/ /app/

# Default command: start the API
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 8. Scraper Service: app.py

Create `image-build/src/app.py`:

```python
import os
import sys
from pathlib import Path
from typing import List, Optional, Tuple

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

from selenium import webdriver
from selenium.webdriver.chrome.options import Options

import psycopg
import langextract as lx

# TOML loading
if sys.version_info >= (3, 11):
    import tomllib as toml
else:
    import tomli as toml

from nemo_retriever.ingest import Ingestor, NvIngestClient

CONFIG_PATH = Path(os.environ.get("CRAWL_CONFIG_PATH", "/app/config.toml"))

PG_DSN = (
    f"host=pgvector port=5432 "
    f"dbname={os.environ.get('POSTGRES_DB')} "
    f"user={os.environ.get('POSTGRES_USER')} "
    f"password={os.environ.get('POSTGRES_PASSWORD')}"
)

NEMO_INGEST_HOST = os.environ.get("NEMO_INGEST_HOST", "nemo-ingest")
NEMO_INGEST_PORT = int(os.environ.get("NEMO_INGEST_PORT", "7671"))

HTML_DIR = "/data/html"


class CrawlJob(BaseModel):
    name: str
    url: str
    use_langextract: bool = True
    use_nemo_pgvector: bool = False
    schedule: Optional[str] = None
    langextract: Optional[dict] = None
    nemo: Optional[dict] = None


class CrawlConfig(BaseModel):
    jobs: List[CrawlJob]


def load_crawl_config() -> CrawlConfig:
    if not CONFIG_PATH.exists():
        raise RuntimeError(f"config.toml not found at {CONFIG_PATH}")
    data = toml.loads(CONFIG_PATH.read_text(encoding="utf-8"))
    jobs_raw = data.get("crawl", {}).get("jobs", [])
    jobs = [CrawlJob(**job) for job in jobs_raw]
    return CrawlConfig(jobs=jobs)


app = FastAPI()
CRAWL_CONFIG = load_crawl_config()


def create_chrome_driver() -> webdriver.Chrome:
    options = Options()
    options.add_argument("--headless=new")
    options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")
    options.add_argument("--disable-gpu")
    options.add_argument("--window-size=1280,720")
    return webdriver.Chrome(options=options)


def get_page_html(url: str) -> str:
    driver = create_chrome_driver()
    try:
        driver.get(url)
        return driver.page_source
    finally:
        driver.quit()


def get_page_html_and_title(url: str) -> Tuple[str, str]:
    driver = create_chrome_driver()
    try:
        driver.get(url)
        html = driver.page_source
        title = driver.title
        return html, title
    finally:
        driver.quit()


class ScrapeRequest(BaseModel):
    url: str


PROMPT = """
Extract product entries from this HTML.
For each product, capture:
  - name
  - price
  - url (if available)
Return a list of products.
"""

EXAMPLES = [
    lx.data.ExampleData(
        text="<div class='product'><a href='/p1'>Widget A</a><span>$10.99</span></div>",
        extractions=[
            lx.data.Extraction(
                extraction_class="product",
                extraction_text="Widget A",
                attributes={
                    "name": "Widget A",
                    "price": "$10.99",
                    "url": "/p1",
                },
            ),
        ],
    )
]


@app.post("/scrape")
def scrape(req: ScrapeRequest):
    html = get_page_html(req.url)

    result = lx.extract(
        text_or_documents=html,
        prompt_description=PROMPT,
        examples=EXAMPLES,
        model_id="gemini-2.5-flash",
        extraction_passes=1,
    )

    products = [
        ext.attributes
        for ext in result.extractions
        if ext.extraction_class == "product"
    ]
    return {"products": products}


def ensure_html_dir() -> None:
    os.makedirs(HTML_DIR, exist_ok=True)


def save_html(url: str, html: str) -> str:
    ensure_html_dir()
    fname = url.replace("://", "_").replace("/", "_")[:200]
    path = os.path.join(HTML_DIR, f"{fname}.html")
    with open(path, "w", encoding="utf-8") as f:
        f.write(html)
    return path


def nemo_embed_html_files(paths: List[str]) -> Tuple[str, List[float]]:
    client = NvIngestClient(
        message_client_hostname=NEMO_INGEST_HOST,
        message_client_port=NEMO_INGEST_PORT,
    )

    ingestor = (
        Ingestor(client=client)
        .files(paths)
        .extract(
            extract_text=True,
            extract_tables=False,
            extract_charts=False,
            extract_images=False,
        )
        .embed()
    )

    results = ingestor.ingest()
    doc = results
    content = doc.get("text") or doc.get("content") or ""
    embedding = doc.get("embedding")
    return content, embedding


def store_in_pgvector(url: str, title: str, content: str, embedding: List[float]) -> int:
    with psycopg.connect(PG_DSN) as conn:
        with conn.cursor() as cur:
            cur.execute(
                """
                INSERT INTO web_pages (url, title, content, embedding)
                VALUES (%s, %s, %s, %s)
                RETURNING id
                """,
                (url, title, content, embedding),
            )
            new_id = cur.fetchone()
        conn.commit()
    return new_id


@app.post("/scrape_nemo_pgvector")
def scrape_nemo_pgvector(req: ScrapeRequest):
    html, title = get_page_html_and_title(req.url)
    html_path = save_html(req.url, html)

    content, embedding = nemo_embed_html_files([html_path])
    page_id = store_in_pgvector(req.url, title, content, embedding)

    return {"id": page_id, "url": req.url, "title": title}


class RunJobRequest(BaseModel):
    job_name: str


@app.get("/jobs")
def list_jobs():
    return {"jobs": [job.model_dump() for job in CRAWL_CONFIG.jobs]}


@app.post("/run_job")
def run_job(req: RunJobRequest):
    job: Optional[CrawlJob] = next(
        (j for j in CRAWL_CONFIG.jobs if j.name == req.job_name),
        None,
    )
    if not job:
        raise HTTPException(status_code=404, detail="Job not found")

    results = {}

    if job.use_langextract:
        products_resp = scrape(ScrapeRequest(url=job.url))
        results["products"] = products_resp["products"]

    if job.use_nemo_pgvector:
        nemo_resp = scrape_nemo_pgvector(ScrapeRequest(url=job.url))
        results["nemo_pgvector"] = nemo_resp

    return {"job": job.name, "results": results}
```

---

## 9. n8n Workflow: LangExtract → Postgres

Create `n8n-workflows/scraper-cron-postgres.json`:

```json
{
  "name": "Scrape products and insert into Postgres",
  "active": true,
  "nodes": [
    {
      "id": "CronNode",
      "name": "Cron",
      "type": "n8n-nodes-base.cron",
      "typeVersion": 2,
      "position": ,
      "parameters": {
        "triggerTimes": [
          {
            "mode": "everyDay",
            "hour": 9,
            "minute": 0
          }
        ]
      }
    },
    {
      "id": "SetJobNode",
      "name": "Set Job Name",
      "type": "n8n-nodes-base.set",
      "typeVersion": 2,
      "position": ,
      "parameters": {
        "values": {
          "string": [
            {
              "name": "job_name",
              "value": "example-products"
            }
          ]
        },
        "options": {}
      }
    },
    {
      "id": "HttpRunJobNode",
      "name": "Call run_job",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 3,
      "position": ,
      "parameters": {
        "url": "http://scraper:8000/run_job",
        "method": "POST",
        "responseFormat": "json",
        "jsonParameters": true,
        "options": {},
        "bodyParametersJson": "={ \"job_name\": $json[\"job_name\"] }"
      }
    },
    {
      "id": "NormalizeNode",
      "name": "Normalize products",
      "type": "n8n-nodes-base.function",
      "typeVersion": 2,
      "position": ,
      "parameters": {
        "functionCode": "const items = [];\nconst products = ($json.results && $json.results.products) || [];\n\nfor (const p of products) {\n  items.push({\n    json: {\n      name: p.name,\n      price: p.price,\n      url: p.url,\n    },\n  });\n}\n\nreturn items;"
      }
    },
    {
      "id": "PostgresNode",
      "name": "Insert products",
      "type": "n8n-nodes-base.postgres",
      "typeVersion": 1,
      "position": ,
      "parameters": {
        "operation": "insert",
        "schema": "public",
        "table": "products",
        "columns": [
          "name",
          "price",
          "url"
        ]
      },
      "credentials": {
        "postgres": {
          "id": "REPLACE_WITH_CREDENTIAL_ID",
          "name": "Postgres (docker-compose)"
        }
      }
    }
  ],
  "connections": {
    "CronNode": {
      "main": [
        [
          {
            "node": "Set Job Name",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Set Job Name": {
      "main": [
        [
          {
            "node": "Call run_job",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Call run_job": {
      "main": [
        [
          {
            "node": "Normalize products",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Normalize products": {
      "main": [
        [
          {
            "node": "Insert products",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

For NeMo jobs, you can add another workflow that calls `run_job` with `docs-semantic-search` and logs success; the scraper already writes to `web_pages`.

---

## 10. Provision Script

Create `scripts/provision-n8n-workflows.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

N8N_API_KEY="${N8N_API_KEY:-your_n8n_api_key_here}"
N8N_URL="${N8N_URL:-http://localhost:5678}"

curl -X POST "${N8N_URL}/api/v1/workflows" \
  -H "Content-Type: application/json" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  --data-binary @n8n-workflows/scraper-cron-postgres.json
```

Make it executable:

```bash
chmod +x scripts/provision-n8n-workflows.sh
```

---

## 11. Bring‑Up and Test

1. Start the stack:

   ```bash
   docker compose up -d
   ```

2. Open n8n at `http://localhost:5678` and log in with `N8N_BASIC_AUTH_USER` / `N8N_BASIC_AUTH_PASSWORD`.

3. In n8n, create a Postgres credential for `pgvector`:

   - Host: `pgvector`
   - Port: `5432`
   - Database: `${POSTGRES_DB}`
   - User: `${POSTGRES_USER}`
   - Password: `${POSTGRES_PASSWORD}`

4. Provision the workflow:

   ```bash
   ./scripts/provision-n8n-workflows.sh
   ```

5. Test LangExtract path:

   - In n8n, open “Scrape products and insert into Postgres”.
   - Run once manually.
   - Check:

     ```bash
     docker exec -it pgvector psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
       -c "SELECT * FROM products ORDER BY created_at DESC LIMIT 10;"
     ```

6. Test NeMo+pgvector endpoint:

   ```bash
   curl -X POST http://localhost:8000/scrape_nemo_pgvector \
     -H "Content-Type: application/json" \
     -d '{"url": "https://example.com/docs"}'
   ```

   Then:

   ```bash
   docker exec -it pgvector psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
     -c "SELECT id, url, title, created_at FROM web_pages ORDER BY created_at DESC LIMIT 5;"
   ```

After this, you can extend `config.toml` with more jobs, tweak extraction schemas, and add query endpoints/workflows as needed.
```

Sources

<div align="center">

# 🎓 Internship Opportunities Data Pipeline

**An automated ETL pipeline that collects internship offers in Morocco, stores them in PostgreSQL, serves them through a REST API and dashboard, and emails you when a new one appears.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scrapy](https://img.shields.io/badge/Scrapy-2.19-60A839?style=for-the-badge&logo=scrapy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

[Features](#-features) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API](#-api-reference) • [Roadmap](#-roadmap)

</div>

---

## 📌 Overview

Searching for internships across several websites is slow and repetitive. This project automates it: it **extracts** offers, **transforms** and validates them, **loads** them into a relational database, and **notifies** you about new ones.

## 🏗 Architecture

![Architecture](docs/architecture.png)

```mermaid
flowchart LR
    A[Publimaroc] --> C[Scrapy spiders]
    B[Dreamjob RSS] --> C
    C --> D[(Raw JSON)]
    D --> E[Transform]
    E --> F[(Processed JSON)]
    F --> G[Load]
    G --> H[(PostgreSQL)]
    G -->|new offers| I[Resend email]
    H --> J[FastAPI]
    J --> K[Dashboard / Nginx]
```

## 🖥️ Dashboard

![Dashboard preview](docs/dashboard.png)

## ✨ Features

- 🕷️ **Multi-source collection** from Publimaroc (HTML) and Dreamjob (RSS feed)
- 🧹 **Data cleaning and validation** of text, dates and required fields
- 🔁 **Deduplication** using an MD5 hash of the offer URL and `ON CONFLICT DO NOTHING`
- 📧 **Email notifications** for each newly inserted offer
- ⚡ **REST API** with search, filters and pagination
- 📊 **Web dashboard** to browse opportunities
- ⏱️ **Scheduled runs**, with a 30-minute pause between executions
- 🛡️ **Fault isolation**: one failing spider does not stop the others

## 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| Language | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) |
| Scraping | ![Scrapy](https://img.shields.io/badge/Scrapy-60A839?logo=scrapy&logoColor=white) |
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![psycopg](https://img.shields.io/badge/psycopg-3-336791) |
| Backend | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Uvicorn](https://img.shields.io/badge/Uvicorn-499848) |
| Frontend | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) |
| Web server | ![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white) |
| Notifications | ![Resend](https://img.shields.io/badge/Resend-000000?logo=resend&logoColor=white) |
| DevOps | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) |

## 📁 Project Structure

```text
Internship-Opportunities-Data-Pipeline/
├── backend/
│   ├── app/
│   │   ├── database/          # PostgreSQL connection
│   │   ├── services/          # Query logic
│   │   └── main.py            # FastAPI routes
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/                  # HTML, CSS, JS served by Nginx
├── pipeline/
│   ├── jobs/run_pipeline.py   # Orchestrator
│   ├── scraper/spiders/       # publimaroc.py, dreamjob.py
│   ├── transform/             # Cleaning and validation
│   ├── load/                  # PostgreSQL loading
│   ├── notifications/         # Email service
│   └── requirements.txt
├── data/
│   ├── raw/                   # One JSON file per source
│   └── processed/             # Clean data and seen offers
├── docs/                      # Images
└── docker-compose.yml
```

## 🚀 Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)
- A [Resend](https://resend.com/) account and API key

### 1. Clone

```bash
git clone https://github.com/CHAYMAEHANINI/Internship-Opportunities-Data-Pipeline.git
cd Internship-Opportunities-Data-Pipeline
```

### 2. Configure

Create a `.env` file at the project root:

```env
RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=your_verified_sender
EMAIL_TO=your_email_address
```

> ⚠️ Never commit `.env`. The database credentials in `docker-compose.yml` are for local development only.

### 3. Create the database table

```bash
docker compose up -d postgres
docker compose exec postgres psql -U postgres -d internship_finder
```

Once PostgreSQL is ready, run:

```sql
CREATE TABLE IF NOT EXISTS internships (
    id                   TEXT PRIMARY KEY,
    title                TEXT NOT NULL,
    company              TEXT,
    location             TEXT,
    work_mode            TEXT,
    stipend              TEXT,
    internship_type      TEXT,
    description          TEXT,
    skills               TEXT,
    published_at         TIMESTAMP NOT NULL,
    application_deadline DATE,
    url                  TEXT NOT NULL,
    source               TEXT NOT NULL,
    scraped_at           TIMESTAMP
);
```

Type `\q` to exit.

### 4. Launch

```bash
docker compose up -d --build
```

| Service | URL |
|---|---|
| Dashboard | http://localhost:5500 |
| API | http://localhost:8000 |
| Swagger docs | http://localhost:8000/docs |
| PostgreSQL | `localhost:5433` |

### Useful commands

```bash
docker compose ps                   # Service status
docker compose logs -f scheduler    # Pipeline logs
docker compose logs -f backend      # API logs
docker compose down                 # Stop (keeps the database volume)
```

## 🔌 API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health message |
| GET | `/internships` | List, search and filter offers |
| GET | `/locations` | Available locations |
| GET | `/stats` | Totals of offers, sources and locations |

**Query parameters for `/internships`:** `search`, `location`, `source`, `work_mode`, `internship_type`, `page` (default 1), `limit` (default 10).

```bash
curl "http://localhost:8000/internships?search=python&location=Casablanca&page=1&limit=5"
```

## 🤝 Responsible Scraping

The spiders obey `robots.txt` and limit their request rate. Dreamjob is read through its RSS feed. Check each website's terms of use before adding a source.

## 🗺 Roadmap

- [ ] Automate database schema creation
- [ ] Add unit and integration tests
- [ ] Retry failed email notifications
- [ ] Escape scraped content in the dashboard
- [ ] Move database credentials to environment variables
- [ ] Add CI/CD with GitHub Actions
- [ ] Add more internship sources

## 👩‍💻 Author

**Chaymae Hanini**, Master's student in Big Data and Intelligent Systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chaymae_Hanini-0A66C2?style=flat-square)](https://www.linkedin.com/in/chaymae-hanini/)
[![GitHub](https://img.shields.io/badge/GitHub-CHAYMAEHANINI-181717?style=flat-square&logo=github)](https://github.com/CHAYMAEHANINI)

## 📄 License

Educational and portfolio project.
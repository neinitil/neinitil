### Hi there, I'm initil 👋

**Python Backend Developer** focused on asynchronous web services, high-load APIs, background workers, and workflow automation. Experienced in taking systems end-to-end: from database architecture and reverse proxy routing to Docker Compose and CI/CD pipelines.

---

### 🛠 Tech Stack

<p align="left">
  <img src="[https://skillicons.dev](https://skillicons.dev /icons?i=python,fastapi,postgres,redis,docker,nginx,githubactions,react,ts,git
)" alt="Tech Stack" />
</p>

* **Backend & Async:** Python 3.12, FastAPI, SQLAlchemy 2.0 (async), Alembic, Taskiq, `httpx`, `tenacity`
* **Databases & Infra:** PostgreSQL 16 (query optimization, `EXPLAIN ANALYZE`, composite indexes), Redis 7 (cache, Pub/Sub, broker), Docker / Docker Compose, Nginx, GitHub Actions, Pytest
* **Integrations & Frontend:** Telegram Bot API, Google Sheets API, React, TypeScript, Tailwind CSS

---

### 🚀 Featured Projects

* **[Dev-Hub — Microservices Engineering Portal](https://github.com/neinitil/dev-hub)**
  Unified portal with 3 independent async microservices behind an Nginx Reverse Proxy (configured with dynamic Docker DNS):
  * **Price Tracker:** Asynchronous price scraper (`httpx`, `tenacity`, `BeautifulSoup4`) with background workers and a cron scheduler (`Taskiq + Redis`).
  * **Link Shortener & Analytics:** URL shortener with Redis caching (`302` redirects without DB hits) and 7-day click analytics optimized on **300,000+ rows** via a composite B-Tree index in PostgreSQL (**2.5× speedup** verified by `EXPLAIN ANALYZE`).
  * **Realtime Board:** Live Kanban board powered by `FastAPI WebSockets` and `Redis Pub/Sub` for instant multi-tab synchronization.

* **[Fullstack E-Commerce & Booking System](https://github.com/neinitil/shop-fullstack)**
  End-to-end e-commerce and booking platform built with `FastAPI`, `PostgreSQL`, `Redis`, and `React` in Docker.

* **Production Python Automation**
  24/7 Telegram bots for automated lead intake, manager routing, and bidirectional synchronization with Google Sheets.

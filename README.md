### Hi there, I'm initil 👋

**Python Backend Developer** focused on asynchronous web services, high-load APIs, background workers, and workflow automation. Experienced in taking systems end-to-end: from database architecture and reverse proxy routing to Docker Compose and CI/CD pipelines.

---

### 🛠 Tech Stack

**Backend & Async:**
![Python](https://shields.io)
![FastAPI](https://shields.io)
![SQLAlchemy](https://shields.io)
![Alembic](https://shields.io)
![Taskiq](https://shields.io)

**Databases, Brokers & Infrastructure:**
![PostgreSQL](https://shields.io)
![Redis](https://shields.io)
![Docker](https://shields.io)
![Nginx](https://shields.io)
![GitHub Actions](https://shields.io)
![Pytest](https://shields.io)

**Integrations & Frontend:**
![Telegram Bot API](https://shields.io)
![Google Sheets API](https://shields.io)
![React](https://shields.io)
![TypeScript](https://shields.io)

---

### 🚀 Featured Projects

* **[Dev-Hub — Microservices Engineering Portal](https://github.com)**
  Unified portal with 3 independent async microservices behind an Nginx Reverse Proxy (configured with dynamic Docker DNS):
  * **Price Tracker:** Asynchronous price scraper (`httpx`, `tenacity`, `BeautifulSoup4`) with background workers and a cron scheduler (`Taskiq + Redis`).
  * **Link Shortener & Analytics:** URL shortener with Redis caching (`302` redirects without DB hits) and 7-day click analytics optimized on **300,000+ rows** via a composite B-Tree index in PostgreSQL (**2.5× speedup** verified by `EXPLAIN ANALYZE`).
  * **Realtime Board:** Live Kanban board powered by `FastAPI WebSockets` and `Redis Pub/Sub` for instant multi-tab synchronization.

* **[Fullstack E-Commerce & Booking System](https://github.com)** & **[Buyer Cabinet](https://github.com)**
  End-to-end e-commerce and booking platform built with `FastAPI`, `PostgreSQL`, `Redis`, and `React` in Docker.

* **Production Python Automation**
  24/7 Telegram bots for automated lead intake, manager routing, and bidirectional synchronization with Google Sheets.

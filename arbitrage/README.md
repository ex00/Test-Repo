# PROJECT SPECIFICATION: Crypto Arbitrage Detection Engine

## 1. Project Overview & Objectives

The goal of this project is to build a production-ready, containerized web application that detects **Circular Arbitrage** opportunities (e.g., $BTC \rightarrow ETH \rightarrow LTC \rightarrow BTC$) across real-time cryptocurrency exchange rates using the **Bellman-Ford algorithm**.

As a competitive programmer, your algorithmic foundation is strong. The true challenge of this project is **modern software engineering infrastructure**: transitioning from "single-file code scripts" to a decoupled MVC backend, managing isolated environments using **Docker**, utilizing advanced environment managers like **uv**, database persistence, and automating quality control with **GitHub Actions (CI)**.

### Core Learning Objectives

* Master the **MVC architecture** and layered design in web backends.
* Manage dependencies efficiently using **uv** for local development.
* Containerize a multi-service application (Backend, Database, Frontend) using **Docker** and **Docker Compose**.
* Work with relational databases (**PostgreSQL**) for permanent data storage.
* Build automated testing pipelines spanning **Unit, Integration, and UI/Selenium** tests.
* Set up a production-grade **CI (Continuous Integration)** workflow via GitHub Actions.

---

## 2. Solution Architecture & Components

The application must be split into three strictly separated tiers running in a microservice ecosystem:

```
[ Frontend: HTML5/JS ] <--- (REST / WebSockets) ---> [ Backend: FastAPI Controller ]
                                                              │
                                                              ▼
                                                   [ Async Background Worker ] ──> [ PostgreSQL ]
                                                              │
                                                              ▼
                                                    [ Bellman-Ford Solver ]

```

### A. Local Package Management (uv)

* **Requirement:** Use **uv** (the ultra-fast Python package and project manager) for your local environment setup, virtual environments, and dependency resolution.
* **Documentation:** [uv Official Docs](https://docs.astral.sh/uv/) & [uv Project Management Guide](https://docs.astral.sh/uv/concepts/projects/).

### B. Backend (Python Focus)

The backend must be built using **FastAPI**. It must follow a strict layered architectural pattern:

#### Controller Layer (API) 
Defines REST endpoints (e.g., `GET /api/cycles` to fetch history from the DB) and acts as the entry point. It must never contain raw algorithmic or data-fetching logic.

```
GET /api/cycles

Response:
[
  {
    "id": "uuid",
    "timestamp": "2026-01-01T12:00:00Z",
    "cycle_path": ["BTC", "ETH", "LTC", "BTC"],
    "roi": 1.23
  }
]
```

Documentation: [FastAPI Tutorial User Guide](https://fastapi.tiangolo.com/tutorial/) & [FastAPI Async/Await Guide](https://fastapi.tiangolo.com/async/).


#### Service Layer (The Background Worker)

**Requirements**
* Runs every 3–10 seconds
* Must NOT block API
* Use asyncio loop inside FastAPI startup event

**Flow**
* Fetch data
* Build graph
* Run algorithm
* If profitable cycle found: store in DB

**Automated Execution:** An asynchronous background task running **automatically every N seconds** to fetch exchange rates without blocking the main API thread.
The background worker must be implemented using an asyncio loop started on FastAPI startup event (not a separate service).

Example approaches: FastAPI startup event + asyncio.create_task OR a dedicated worker module inside the backend container

Documentation: [FastAPI Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/) & [Advanced Asyncio Loops](https://docs.python.org/3/library/asyncio-task.html).

**Data Fetcher:** Periodically pulls real-time trading pair data from the public, registration-free **Binance API**. eg [https://api.binance.com/api/v3/ticker/price](https://api.binance.com/api/v3/ticker/price), [https://api.binance.com/api/v3/exchangeInfo?symbol=ETHBTC](https://api.binance.com/api/v3/exchangeInfo?symbol=ETHBTC)

Documentation: 
- [Binance General API Endpoint Docs](https://developers.binance.com/docs/binance-spot-api-docs/rest-api/general-endpoints)
- [Binance Market Data API Endpoint Docs](https://developers.binance.com/docs/binance-spot-api-docs/rest-api/market-data-endpoints)
- [Python HTTPx Async Client](https://www.python-httpx.org/async/).

**Data Processor:** Cleans and processes the raw ticker JSON data. You are encouraged to explore **Polars** dataframes as an efficient framework to structure this data, though pure Python structures are acceptable.

Documentation: [Polars Official Documentation](https://docs.pola.rs/).

**Graph Transformer:** Converts exchange rates to edge weights using the formula $Weight = -\ln(\text{rate})$. This converts the multi-step percentage multiplication problem into a negative cycle addition problem.
Documentation: https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.shortest_paths.weighted.find_negative_cycle.html


#### Algorithmic Core
An isolated implementation of the **Bellman-Ford (or SPFA)** algorithm written in pure Python. It must accept a mathematical graph and return an ordered list representing the profitable path.
Documentation: 
- [Wikipedia: Bellman-Ford Algorithm](https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm)
- [NetworkX find_negative_cycle](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.shortest_paths.weighted.find_negative_cycle.html)
- [Python Bellman-Ford Practical Implementation Guide](https://github.com/shiwentao00/Python-leetcode/blob/main/graph/bellman-ford.md#implementation).


### C. Database (Storage Layer)

**Technology:** **PostgreSQL**.
**Purpose:** Whenever the background worker detects a profitable arbitrage cycle, it must permanently write the event to the database 
**Schema**:
- id: UUID
- timestamp: TIMESTAMP
- cycle_path: JSON (e.g. ["BTC", "ETH", "LTC", "BTC"])
- roi: FLOAT
- raw_rates: JSON (optional, for debugging)

Documentation: [How to Use the Postgres Docker Official Image](https://www.docker.com/blog/how-to-use-the-postgres-docker-official-image/) & [Async Databases in Python with SQLModel/SQLAlchemy](https://www.google.com/search?q=https://sqlmodel.tiangolo.com/tutorial/fastapi/session/).

### D. Frontend (LLM-Generated)

The frontend serves purely to visualize the findings. You may use an LLM (like ChatGPT or Claude) to fully generate this component.

**Requirements:** A simple dashboard displaying a live data grid/table of historically detected arbitrage loops fetched from the backend API, showing execution order and potential percentage ROI.

Frontend must:
- Fetch data from GET /api/cycles
- Render table with:
  - timestamp
  - cycle path
  - ROI %
  - (optional) show top 5 cycle path by ROI %
- Auto-refresh every 5–10 seconds

Documentation: [MDN Fetch API Guide](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) & [Intro to Tailwind CSS (for quick styling)](https://tailwindcss.com/docs/installation).

---

## 3. DevOps, Containerization & CI

This project must run locally entirely within **Docker** to ensure reproducibility.

* **Dockerization:** The Python backend must include a lightweight `Dockerfile` utilizing a slim footprint (`python:3.11-slim`).
* **Documentation:** [Dockerizing Python Applications](https://docs.docker.com/language/python/containerize/) & [Best Practices for Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/).


**Docker Compose:** Create a `docker-compose.yml` that provisions the entire environment with a single command:
1. `backend`: Your FastAPI server and background worker.
2. `database`: A PostgreSQL container with persistent volume mounts.
3. `frontend`: The UI web server.

Documentation: [Docker Compose Overview](https://docs.docker.com/compose/) & [Networking in Docker Compose](https://docs.docker.com/compose/how-tos/networking/).


**GitHub Actions (CI):** Create a `.github/workflows/ci.yml` pipeline. Every time code is pushed to GitHub, the workflow must lint the code, spin up the entire environment via Docker Compose, and run all unit, integration, and UI tests within the workflow.
CI must:

1. Run linting (ruff or flake8)
2. Run pytest (unit + integration)
3. Start docker-compose
4. Run Selenium tests for end-to-end testing

Documentation: [GitHub Actions Quickstart](https://docs.github.com/en/actions/writing-workflows/quickstart) & [Using Docker Compose in GitHub Actions](https://www.google.com/search?q=https://docs.github.com/en/actions/use-cases-and-examples/using-docker-container-actions).


---

## 4. Testing Requirements

You must prove your code works using automated scripts, not human manual testing.

### A. Unit Tests (Algorithmic Verification)

* Isolate the pure Python Bellman-Ford class. Write tests using `pytest`.
* **Test Case 1 (Efficient Market):** Pass a static graph where no arbitrage exists. Verify it safely returns an empty list or indicates no cycles.
* **Test Case 2 (Negative Cycle Detection):** Pass a mocked graph with a deliberate artificial bottleneck rate (e.g., $A \rightarrow B \rightarrow C \rightarrow A$ results in a net gain). Verify it returns the exact cyclic path.
* **Documentation:** [Pytest Getting Started Guide](https://docs.pytest.org/en/stable/getting-started.html).

### B. Integration Tests (Component Interactivity)

* Write tests that mock the external Binance API using `pytest-mock` or `responses`.
* Ensure that when fake API data containing an arbitrage opportunity is processed, the background worker successfully triggers and saves the data record into the PostgreSQL database.
* **Documentation:** [Pytest-Mock Documentation](https://pytest-mock.readthedocs.io/en/latest/) & [Mocking Python HTTP Requests with Responses](https://github.com/getsentry/responses).

### C. End-to-End UI Tests (Selenium)

* Write a Selenium script that starts a headless browser, navigates to your frontend interface, triggers the API to show the database records, and asserts that the layout components successfully render the detected arbitrage pathways on the screen.
* **Documentation:** [Selenium Python Official Bindings](https://selenium-python.readthedocs.io/) & [Running Selenium in Docker Containers](https://github.com/SeleniumHQ/docker-selenium).

## 5. Definition of Done

Project is complete when:

- Backend API runs via Docker Compose
- Background worker detects at least 1 real or mocked arbitrage cycle
- Data is persisted in PostgreSQL and retrievable via API
- Frontend displays stored cycles in a table
- All tests pass:
  - Unit tests (algorithm)
  - Integration tests (API + DB)
  - E2E tests (Selenium)
- CI pipeline runs successfully on GitHub Actions

## 6. Suggested Development Phases

### Phase 1: Algorithm Core
- Implement Bellman-Ford (or reuse existed lib implementation)
- Write unit tests

### Phase 2: Data Pipeline
- Fetch Binance data
- Transform into graph

### Phase 3: Backend API
- Build FastAPI endpoints
- Integrate algorithm

### Phase 4: Dockerization

### Phase 5: Persistence
- Add PostgreSQL
- Store arbitrage results

### Phase 6: Background Worker
- Automate periodic execution

### Phase 7: Frontend
- Display results

### Phase 8: CI Pipeline


## 7. Suggested project structure
```
project/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── services/
│   │   ├── core/
│   │   └── models/
│   ├── tests/
│   └── Dockerfile
│
├── frontend/
│   ├── index.html
│   ├── css
│   └── Dockerfile
│
├── docker-compose.yml
└── .github/workflows/ci.yml
```

_project example_: https://github.com/Sean-MW/crypto-arbitrage
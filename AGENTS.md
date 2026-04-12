# AGENTS.md — MiroFish

**Repository:** `~/MiroFish/`
**Version:** 1.0 | 2026-04-12
**Purpose:** Swarm intelligence prediction engine — multi-agent digital world simulator
**Stack:** Python (backend/Flask), React (frontend), Docker

---

## Core mission

MiroFish is a **swarm intelligence prediction engine** that creates high-fidelity parallel digital worlds. Thousands of AI agents with independent personalities simulate social dynamics and predict future trajectories.

Used in BANXE as **behavioural + regulatory scenario simulator** (Four-Partner Swarm partner #4).

---

## Four-Partner Swarm role

In all BANXE projects, MiroFish serves as **Simulation Partner**:

| BANXE project | Scenario type |
|---------------|---------------|
| banxe-emi-stack | Banking/FCA/fraud scenarios |
| vibe-coding | AML/KYC compliance scenarios |
| collaboration | Multi-agent conflict scenarios |
| banxe-mirofish | MASTER scenario templates |

---

## Instruction hierarchy

1. Explicit user instruction
2. `CLAUDE.md` — stack context (Flask + React + Docker)
3. `AGENTS.md` — this file
4. `~/.claude/CLAUDE.md` — global defaults

---

## Development commands

```bash
# Full stack
docker compose up -d

# Backend only (development)
cd backend && pip install -r requirements.txt && python run.py

# Frontend only (development)
cd frontend && npm install && npm start

# Lint (Python backend)
ruff check backend/
ruff format backend/

pre-commit run --all-files
```

---

## Architecture

```
MiroFish/
├── backend/            ← Flask API + simulation engine
│   ├── app/
│   │   ├── api/        ← REST endpoints (simulation, graph, report)
│   │   ├── services/   ← Simulation IPC, text processor, graph builder
│   │   └── config.py   ← Configuration
│   └── run.py          ← Entry point
├── frontend/           ← React web UI
├── locales/            ← EN + ZH translations
├── static/             ← Assets
├── Dockerfile          ← Docker image
└── docker-compose.yml  ← Local dev + prod
```

---

## Definition of done

- [ ] `docker compose up` → backend `:5004/health` returns 200
- [ ] `ruff check backend/` passes
- [ ] `pre-commit run --all-files` green
- [ ] Scenario runs without errors
- [ ] Locales EN + ZH in sync

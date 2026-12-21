# PygmyGoat 🐐

> **A lightweight, high-performance cluster monitoring system built with Go, Python (FastAPI), and TypeScript (React).**

---

## Project Overview

This project is a **learning laboratory** designed to build a modern distributed systems architecture from scratch. The primary goal is to master full-stack and backend software development using industry-standard technologies and best practices:

* **Go:** Low-level system interaction, lightweight agents, and concurrent metric collection.
* **Python (FastAPI):** High-performance RESTful APIs, asynchronous processing, and strict schema validation with Pydantic.
* **React + TypeScript:** Type-safe, component-driven, and interactive web dashboards.

---

## System Architecture & Tech Stack

* **Agent (Worker Node):** Written in **Go**, containerized in an **Alpine Linux** image.
* **Backend (Master):** Built with **Python (FastAPI)**, using async execution and Pydantic validation.
* **Database:** **PostgreSQL** for relational persistence, with a clear migration path to **TimescaleDB** for scalable time-series metrics.
* **Frontend (Client):** Built with **React** and **TypeScript** for real-time visualization and interactive dashboards.

### Planned Directory Structure

```text
pygmygoat/
├── agent/          # Go metric collector (Dockerfile.alpine, go.mod, cmd/, internal/)
├── backend/        # FastAPI app (app/api, app/models, app/schemas, app/services)
├── frontend/       # React + TypeScript dashboard (src/components, src/hooks, src/services)
├── docker/         # Compose files and local environment configs
└── README.md
```

---

## Core Data Contract (Draft)

The Go agent pushes periodic system snapshots to the FastAPI backend over HTTP:

* **Endpoint:** `POST /api/v1/metrics`
* **Payload example:**

```json
{
  "node_id": "node-01",
  "timestamp": "2026-12-21T12:00:00Z",
  "cpu_percent": 34.5,
  "memory_used_bytes": 4294967296,
  "memory_total_bytes": 17179869184,
  "disk_used_percent": 58.2
}
```

---

## Module Status

| Module | Component | Tech Stack | Status | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Agent** | *Worker* | Go, Alpine | Planned | System metric collector and HTTP transport. |
| **Backend** | *Master* | Python, FastAPI, PostgreSQL | Planned | REST API for metric ingestion, validation, and storage. |
| **Dashboard** | *Client* | React, TypeScript | Planned | Interactive frontend for real-time data visualization. |

---

## Development Conventions

To keep the codebase clean and consistent across all modules:

* **General:** Follow widely adopted industry conventions and idiomatic patterns for each language. Keep code, identifiers, and docstrings in English.
* **Go:** Standard project layout, explicit error handling, context-aware concurrency, and minimal external dependencies.
* **Python:** Type hints everywhere, Pydantic v2 schemas, async endpoints/DB operations, and strict separation between routes, schemas, and services.
* **TypeScript / React:** Strict mode enabled, functional components, custom hooks for data fetching, and non-mutating state/array operations.
* **API & DB:** Validate all incoming payloads at the boundary; design schema tables with time-series indexing (`timestamp`, `node_id`) in mind.
* **Learning Mode:** When reviewing or generating code, briefly explain architectural trade-offs, edge cases, and why a pattern is chosen instead of only outputting code.

---

## Getting Started

Local setup instructions will be added here once the initial `docker-compose.yml` and module scaffolds are in place.

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

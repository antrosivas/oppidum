<p align="center">
  <img src="docs/assets/logo.png" alt="Oppidum Logo" width="220">
</p>

<h1 align="center">Oppidum</h1>

<p align="center">
  <strong>Knowledge Management Platform for Competitive Examination Preparation</strong>
</p>

<p align="center">

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.13-blue.svg)
![Status](https://img.shields.io/badge/status-under%20development-orange.svg)

</p>

Oppidum is an open-source knowledge management platform designed to help organize, classify and study documentation for competitive examinations.

> **Oppidum is not a document manager. It is a knowledge management platform where documents become evidence for building structured knowledge.**

---

## Why Oppidum?

Most competitive examination candidates organize thousands of documents in folders.

Over time this leads to duplicated information, inconsistent organization and difficult knowledge retrieval.

Oppidum addresses this challenge by separating **knowledge** from **documents**.

Knowledge becomes the primary asset, while documents provide traceability and evidence.

The goal is not to manage files, but to build a reusable knowledge base that can support multiple competitive examinations simultaneously.

---

# Vision

Preparing for competitive examinations often involves managing thousands of files:

- Laws
- Technical documentation
- Books
- Notes
- Summaries
- Official syllabuses
- Previous exams
- Personal annotations

Most of this information is duplicated across different examinations and institutions.

Oppidum aims to solve this problem by building a **Knowledge Graph** where information is stored once and reused across multiple examinations.

---

# Core Principles

- **Knowledge First**
- **Documents are evidence**
- **Storage agnostic**
- **AI Ready**
- **Search Everything**
- **No duplicated knowledge**
- **Open by design**

---

# Planned Features

## Document Management

- Import existing document libraries
- PDF support
- Microsoft Office documents
- Markdown
- Images
- OCR support

## Knowledge Graph

- Knowledge Nodes
- Relationships
- Topics
- Concepts
- Legislation
- References

## Search

- Full Text Search
- Semantic Search
- Hybrid Search

## Artificial Intelligence

- Automatic classification
- Document summarization
- Question generation
- Flashcards
- Study recommendations
- Retrieval-Augmented Generation (RAG)

## Study

- Competitive examination management
- Syllabus tracking
- Study planning
- Progress monitoring
- Revision scheduling

---

## High-Level Architecture

```text
Documents
      │
      ▼
 Importers
      │
      ▼
Knowledge Graph
      │
      ├────────► Search
      │
      ├────────► Study
      │
      └────────► AI

---

# Architecture

Oppidum follows a combination of:

- Clean Architecture
- Hexagonal Architecture
- Domain-Driven Design (Lightweight)

The domain model is independent of:

- Database
- User Interface
- AI providers
- Storage backend

This makes the platform modular, testable and extensible.

---

# Technology Stack

| Component | Technology |
|------------|------------|
| Language | Python 3.13 |
| Package Manager | uv |
| API | FastAPI |
| CLI | Typer |
| ORM | SQLAlchemy 2 |
| Database | PostgreSQL 17 |
| Vector Search | pgvector |
| Validation | Pydantic v2 |
| Migrations | Alembic |
| Testing | pytest |
| Linting | Ruff |
| Type Checking | MyPy |
| Containers | Docker Compose |
| Documentation | MkDocs Material |

---

# Project Structure

```
oppidum/

docs/
src/
tests/
docker/
scripts/
migrations/

README.md
pyproject.toml
docker-compose.yml
```

---

# Getting Started

Clone the repository:

```bash
git clone https://github.com/antrosivas/oppidum.git

cd oppidum
```

Install dependencies:

```bash
uv sync
```

Start the development services:

```bash
docker compose up -d
```

Run the CLI:

```bash
uv run oppidum --help
```

---

# Current Status

🚧 **Early development**

The project is currently in the foundation phase.

Current milestone:

- Foundation
- Project architecture
- Development environment
- Database design

No production release is available yet.

> ⚠️ Oppidum is currently under active development.
> Breaking changes are expected until the first stable release (v1.0).

---

# Documentation

Project documentation is located in the `docs/` directory.

Future online documentation will be published using **MkDocs Material**.

---

# Contributing

Contributions are welcome.

Please read the contribution guidelines before opening an Issue or Pull Request.

The project follows:

- Conventional Commits
- GitHub Flow
- Clean Architecture
- Test-first mindset

---

# Roadmap

| Version | Milestone |
|----------|-----------|
| v0.1 | Foundation |
| v0.2 | Database |
| v0.3 | Import Engine |
| v0.4 | Knowledge Graph |
| v0.5 | Search |
| v0.6 | AI Integration |
| v1.0 | Stable Release |ase

---

# License

Licensed under the Apache License 2.0.

See the [LICENSE](LICENSE) file for details.

---

# Acknowledgements

Oppidum was born from the need to organize and reuse knowledge while preparing competitive examinations for the Spanish Public Administration.

Its long-term goal is to become a general-purpose open-source knowledge management platform.
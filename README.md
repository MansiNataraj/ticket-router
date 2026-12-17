# Smart Ticket Router

[![CI](https://github.com/MansiNataraj/ticket-router/actions/workflows/ci.yml/badge.svg)](https://github.com/MansiNataraj/ticket-router/actions/workflows/ci.yml)

AI-powered support ticket triage. A user describes an issue in plain language, and the app finds similar past tickets (RAG over Qdrant) and asks an LLM to pick the **category, priority and team**. A permission-based RBAC layer then routes each ticket to the right department dashboard.

## Features
- RAG pipeline: OpenAI embeddings, Qdrant similarity search, LLM classification returned as strict JSON
- Role-based access control driven by database permissions, not hard-coded roles (customer, admin and five department staff types)
- Ticket workflow with statuses: pending, accepted, in progress, completed or rejected
- Retry and circuit breaker around OpenAI calls (Resilience4j)

## Stack
Java 21, Spring Boot, Spring Security, Spring Data JPA, PostgreSQL, Flyway, Qdrant, OpenAI API, Thymeleaf

## Run it
Needs Java 21, PostgreSQL (database `ticket_db`), Qdrant and an OpenAI key.

```bash
docker run -p 6333:6333 qdrant/qdrant
export LLM_API_KEY=sk-...  DB_USERNAME=postgres  DB_PASSWORD=...
./mvnw spring-boot:run
```
Open http://localhost:8080. Migrations and sample data are created on first start.

## Run with Docker
Starts the app, PostgreSQL and Qdrant together. Only an OpenAI key is needed.

```bash
export LLM_API_KEY=sk-...
docker compose up --build
```
Open http://localhost:8080.

# NAZAR K.

**Golang Developer** | Moscow, Russia

> 🇷🇺 [Русская версия / Russian version](cv-koshkin-ru.md)

---

> **Note:** Some recent projects are covered by NDA. They involved AI/LLM automation and multi-agent systems; project names and implementation details are omitted intentionally.

---

## Professional Profile

Backend developer with 5+ years of commercial experience and production backend development in Go (Golang) in FinTech. Designed and implemented a high-load BFF service in Go handling 500+ RPS and gRPC integration between Go and Java microservices. Strong Java background enables safe evolution of Go services in polyglot microservice architectures. Works with goroutines, channels, concurrency, Protocol Buffers, PostgreSQL, Apache Kafka, Docker, and Kubernetes.

**Key strengths:** high-load services (500+ RPS), polyglot microservice architecture (Go + Java), performance optimization, integration layer design, and secure handling of sensitive data.

---

## Skills

- **Architecture & principles:** microservices, distributed systems, high-load, event-driven architecture, BFF, REST API, gRPC, GraphQL, SOAP, API design, SOLID, Agile/Scrum, unit/integration testing, code review, task decomposition.
- **Languages:** Go (Golang), Java 8/11/17, SQL, TypeScript.
- **Frameworks/tools:** Gin, Echo, Spring Boot 2/3, Spring Cloud, Spring Data, Spring WebFlux, Project Reactor, JPA/Hibernate, Camunda, Zeebe, Liquibase, Docker, Kubernetes, Helm, GitLab CI/CD, Jenkins, ELK, Prometheus, Grafana, Maven, JUnit, Mockito.
- **Data & brokers:** PostgreSQL, Redis, Apache Kafka, RabbitMQ.
- **AI tooling:** LLM, MCP servers, AI-assisted development.
- **Languages:** Russian — native; English — B2 (Upper-Intermediate).

---

## Education

Admiral F. F. Ushakov State Maritime University, Novorossiysk — Navigation (2014–2019)

---

## Professional Experience

### Independent / Freelance Projects
**Nov 2025 — Present** | Go Backend Developer / AI Automation Engineer

Some projects are under NDA and involve confidential AI/LLM solutions.

- Designed backend components for Telegram automation and workflow orchestration.
- Implemented idempotent event handling, outbox-style persistence patterns, and CLI/agent bridge integrations.
- Built web dashboards and Mini App UIs using React, TypeScript, and Express.
- Set up CI/CD pipelines, Docker-based environments, and deployment workflows.

**Stack:** Go, PostgreSQL, Docker, React, TypeScript, Express, Zod, REST API.

**Project links:**
- [music-orchestrator](https://github.com/Kisskin-Mister/music-orchestrator)
- [parseruserbot](https://github.com/Kisskin-Mister/parseruserbot)
- [ton-web3-test](https://github.com/Kisskin-Mister/ton-web3-test)

---

### Innotech / VTB Project
**Jan 2024 — Oct 2025** | Go/Java Backend Developer

Internal banking application for VTB client representatives in a polyglot microservice environment.

- Designed and implemented a Go-based BFF service and an **Anti-Corruption Layer** isolating the domain model from external APIs and legacy modules.
- Implemented gRPC integration between Java and Go services using Protobuf contracts.
- Built adapter for external interaction with tax authority systems (contract-first integration).
- Implemented automatic encryption of sensitive data in PostgreSQL.
- Monitored Redis metrics (hit rate, evictions, connections) and integrated alerting into the observability stack.
- Migrated the project from Java 11 to 17 and Spring Boot 2 to 3.
- Normalized DB schema and prepared Liquibase migrations.
- Achieved **500+ RPS** in the BFF service and reduced external service calls by 25–30% through integration logic optimization.

**Stack:** Java 11/17, Spring Boot 2/3, Go, gRPC, Protobuf, REST, GraphQL, SOAP, Kafka, PostgreSQL, Redis, Liquibase, Docker, GitLab CI/CD.

---

### Bnovo / Custom PMS Software
**Feb 2022 — Jan 2024** | Java Backend Developer

Hotel and sanatorium PMS platform (HotelTech).

- Independently designed and delivered **5 microservices** including architecture, data model, API, tests, and CI/CD.
- Developed core modules for the booking system and Camunda/Zeebe-based business process automation.
- Optimized SQL queries, implemented data migration/export modules, and prepared Liquibase migrations.
- Increased unit/integration test coverage on critical modules up to **80%**.

**Stack:** Java 17, Spring Boot, Spring Cloud, Spring Data, JPA/Hibernate, PostgreSQL, Liquibase, Camunda, Zeebe, Docker, Kubernetes, Jenkins, ELK, Grafana.

---

### WeWe Cams
**Nov 2020 — Mar 2022** | Java Backend Developer

Video streaming platform with internal currency and gamification.

- Implemented idempotent transactional model for internal currency operations.
- Developed distributed event-driven achievements system.
- Optimized reactive chains in Spring WebFlux and improved API performance.
- Implemented behavior aggregations, statistics, and reporting modules.

**Stack:** Java 8, Spring Boot, Spring WebFlux, Project Reactor, PostgreSQL, Hibernate, REST API, RTMP, JUnit, Mockito.

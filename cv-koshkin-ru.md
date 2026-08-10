# НАЗАР К.

**Golang Developer** | Москва

---

> **Примечание:** Часть недавних проектов выполняется по NDA. Связаны с AI/LLM автоматизацией и мультиагентными системами; детали реализации не раскрываются.

---

## Профессиональный профиль

Backend-разработчик с 5+ годами коммерческого опыта и production-разработкой на Go (Golang) в FinTech. Спроектировал и реализовал BFF-сервис на Go с нагрузкой 500+ RPS и gRPC-интеграцию между Go- и Java-микросервисами. Обладаю сильным Java-бэкграундом, что позволяет безопасно развивать Go-сервисы в полиглотной микросервисной архитектуре. Работаю с goroutines, channels, concurrency, Protocol Buffers, PostgreSQL, Apache Kafka, Docker и Kubernetes.

**Ключевые компетенции:** разработка высоконагруженных сервисов (500+ RPS), полиглотная микросервисная архитектура (Go + Java), оптимизация производительности и интеграционных слоев, обеспечение информационной безопасности данных.

---

## Навыки

- **Архитектура и принципы:** микросервисная архитектура, распределённые системы, Highload, Event-driven architecture, BFF, REST API, gRPC, GraphQL, SOAP, API design, SOLID, Agile/Scrum, Unit/Integration testing, Code review, декомпозиция задач.
- **Языки программирования:** Go (Golang), Java 8/11/17, SQL, TypeScript.
- **Инструменты и фреймворки:** Gin, Echo, Spring Boot 2/3, Spring Cloud, Spring Data, Spring WebFlux, Project Reactor, JPA, Hibernate, Camunda, Zeebe, Liquibase, Docker, Kubernetes (K8s), Helm, GitLab CI/CD, Jenkins, ELK, Prometheus, Grafana, Maven, JUnit, Mockito.
- **Базы данных и брокеры:** PostgreSQL, Redis, Apache Kafka, RabbitMQ.
- **AI-инструменты:** LLM, MCP-серверы, AI-assisted development.
- **Языки:** Русский — родной; Английский — B2 (Upper-Intermediate).

---

## Образование

Государственный морской университет имени адмирала Ф. Ф. Ушакова, Новороссийск — Судовождение (2014–2019)

---

## Опыт работы

### Независимая разработка / проектная работа
**Ноябрь 2025 — настоящее время** | Go Backend Developer, AI Automation Engineer

Часть проектов выполняется по NDA и связана с конфиденциальными AI/LLM решениями.

- Создание Telegram userbot для поиска вакансий и IT-новостей с идемпотентной обработкой событий.
- Проектирование мультиагентных workflow и автоматизация процессов через n8n и REST API.
- Разработка Telegram Mini App и web-dashboard для Kanban-задач (React, TS, Express).
- Проектирование backend-first MVP музыкального SaaS-сервиса с OpenAPI и PostgreSQL-ready persistence.
- Реализовал DB-backed command/outbox паттерн и безопасный CLI bridge для интеграции с внешними AI-агентами.
- Настроил CI-пайплайны и Docker Compose для всех проектов.

**Стек:** Go, PostgreSQL, Docker, React, TypeScript, Express, Zod, n8n, Telegram API.

**Ссылки на проекты:**
- [music-orchestrator](https://github.com/Kisskin-Mister/music-orchestrator)
- [parseruserbot](https://github.com/Kisskin-Mister/parseruserbot)
- [ton-web3-test](https://github.com/Kisskin-Mister/ton-web3-test)

---

### ГК Иннотех, проект ВТБ
**Январь 2024 — Октябрь 2025** | Go/Java Backend Developer

Внутреннее банковское приложение для представителей клиентов ВТБ в полиглотной микросервисной архитектуре.

- Проектирование и реализация BFF-сервиса на Go и **Anti-Corruption Layer** через паттерн «Адаптер», полностью изолировав ядро системы от изменений во внешних API и легаси-модулях.
- Реализация gRPC-взаимодействия между Java- и Go-сервисами (Protobuf).
- Разработка адаптера интеграции с ФНС через внешний контур (contract-first интеграция).
- Автоматическое шифрование чувствительных данных в PostgreSQL.
- Внедрил мониторинг метрик Redis (hit rate, evictions, connections) и алертинг, интегрировав их в общую систему наблюдения.
- Миграция проекта с Java 11 на 17 и Spring Boot 2 на 3.
- Нормализация схемы БД и подготовка миграций Liquibase.
- Обеспечил рабочую нагрузку BFF-сервиса **500+ RPS** и сократил количество обращений к интеграционному сервису на 25–30%.

**Стек:** Java 11/17, Spring Boot 2/3, Go, gRPC, Protobuf, REST, GraphQL, SOAP, Kafka, PostgreSQL, Redis, Liquibase, Docker, GitLab CI/CD.

---

### Bnovo / Custom PMS Software
**Февраль 2022 — Январь 2024** | Java Backend Developer

PMS-платформа для отелей и санаториев (HotelTech).

- Самостоятельная разработка **5 микросервисов** (архитектура, модель данных, API, тесты, CI/CD).
- Разработка модулей ядра системы бронирования.
- Проектирование процессов Camunda/Zeebe для автоматизации бизнес-процессов.
- Оптимизация SQL-запросов и разработка миграций Liquibase.
- Довёл покрытие ключевых модулей unit- и integration-тестами до **80%**.

**Стек:** Java 17, Spring Boot, Spring Cloud, Spring Data, JPA/Hibernate, PostgreSQL, Liquibase, Camunda, Zeebe, Docker, K8s, Jenkins, ELK, Grafana.

---

### WeWe Cams
**Ноябрь 2020 — Март 2022** | Java Backend Developer

Backend видеостриминговой платформы с внутренней валютой и геймификацией.

- Реализация идемпотентной транзакционной модели внутренней валюты.
- Разработка распределённой event-driven системы достижений.
- Оптимизация реактивных цепочек Spring WebFlux и производительности API.
- Реализация агрегаций, статистики и отчётов по поведению пользователей.

**Стек:** Java 8, Spring Boot, Spring WebFlux, Project Reactor, PostgreSQL, Hibernate, REST API, RTMP, JUnit, Mockito.

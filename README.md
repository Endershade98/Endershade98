
# Nunzio De Cicco

**Backend Software Engineer | Distributed Systems | Reliability & Performance**

I build backend software with a focus on correctness, reliability, and maintainability.

My engineering interests include asynchronous systems, service-to-service communication, network infrastructure, and the challenges involved in building reliable software under concurrent workloads and partial failures.

I work primarily with Python, Node.js, and C++17, combining backend application development with systems-level programming.

---

## Engineering Focus

- **Distributed Systems** — event-driven architectures, idempotency, message processing, and data consistency.
- **Backend Infrastructure** — asynchronous HTTP services, API design, caching, rate limiting, and service communication.
- **Reliability Engineering** — timeout management, retry strategies, failure handling, and automated testing.
- **Systems & Networking** — Linux networking, packet processing, connection tracking, and state machines.
- **Software Architecture** — separation of concerns, explicit domain boundaries, and testable application design.
- **Performance Engineering** — efficient I/O, concurrency, resource management, and reproducible performance evaluation.

---

## Featured Engineering Projects

### Backend Infrastructure

#### [FastAPI Proxy Server](https://github.com/Endershade98/fastapi-proxy-server)

An asynchronous HTTP proxy built with FastAPI, designed to explore traffic management, upstream communication, caching, and resilience patterns.

**Engineering highlights:**

- Asynchronous HTTP requests using HTTPX.
- Redis-backed response caching and rate limiting.
- Retry policies with exponential backoff.
- Upstream timeout and error handling.
- Unit, integration, and end-to-end test suites.
- Docker-based development environment.

**Stack:** Python · FastAPI · HTTPX · Redis · Docker · Pytest

---


### Systems & Networking

#### [Raspberry Network Guardian](https://github.com/Endershade98/raspberry-network-guardian)

A Linux network monitoring prototype written in C++17, exploring raw socket packet capture, binary protocol parsing, and stateful TCP flow processing.

**Engineering highlights:**

- Low-level packet capture using Linux AF_PACKET sockets.
- Ethernet, IPv4, and TCP header parsing.
- Explicit packet-to-domain mapping.
- Hash-based connection tracking and simplified TCP state transitions.
- Dedicated capture thread and explicit resource lifecycle management.
- Unit, integration, and end-to-end test infrastructure.
- CMake, GoogleTest, and memory diagnostics tooling.

The complete packet processing pipeline is currently assembled in integration tests. Runtime integration, parser hardening, and performance evaluation are ongoing development objectives.

**Stack:** C++17 · Linux · TCP/IP · CMake · GoogleTest · Docker

---

## Projects in Development

### AI Infrastructure

#### [EcoRouter-LLM](https://github.com/Endershade98/ecorouter-llm)

**Status:** Work in Progress

An LLM routing backend under development, focused on cost-aware inference, provider selection, and resilience.

The current repository establishes the Python project structure, architectural boundaries, development tooling, and initial test infrastructure.

**Planned engineering scope:**

- Constraint-based model selection and routing.
- Cost-aware inference policies.
- Provider fallback and cumulative request deadlines.
- Tenant isolation and usage accounting.
- Structured logging and operational metrics.

**Current tooling:** Python · Pytest · Ruff · Mypy

---

### Real-Time Systems & Client Integration

#### [React Chat Web](https://github.com/Endershade98/react-chat-web)

**Status:** Work in Progress

A React and TypeScript frontend intended to support a real-time messaging backend.

The current implementation includes application routing, initial chat interfaces, UI tests, and documented backend integration requirements.

Backend communication and real-time event integration are planned for subsequent development increments.

**Stack:** React · TypeScript · Vite · ESLint

---

## Backend Engineering Experience

My backend development experience and engineering interests include:

- Multi-channel notification workflows across push, email, WebSocket, and SMS.
- Asynchronous processing and background job orchestration.
- Real-time IoT data ingestion and streaming workflows.
- External API and CRM integrations, including webhooks and bidirectional synchronization.
- State-based workflows and automated business processes.
- Transaction management, idempotency, and data consistency.

These areas inform my approach to designing backend systems and developing my public engineering projects.

---

## Technical Stack

| Domain | Technologies |
| --- | --- |
| Languages | Python, JavaScript, TypeScript, C++17 |
| Backend | FastAPI, Django, Node.js |
| Databases | PostgreSQL, MySQL, MongoDB |
| Caching & Messaging | Redis, Redis Pub/Sub, Celery, MQTT |
| Networking & Real-Time | HTTP, TCP/IP, WebSocket, Django Channels, Linux Raw Sockets |
| Infrastructure | Docker, Docker Compose, Linux |
| Testing & Code Quality | Pytest, GoogleTest, Ruff, Mypy, ESLint |
| Build & Development | Git, CMake, Make |

---

## Engineering Principles

**Correctness before optimization.**  
Preserve domain invariants and predictable system behavior before introducing performance improvements.

**Failures are part of the system.**  
Design with timeouts, unavailable dependencies, duplicate events, and partial failures in mind.

**Architecture should serve the problem.**  
Introduce abstractions and distributed components when they solve concrete engineering requirements.

**Performance should be measured.**  
Evaluate latency, throughput, and resource consumption through reproducible experiments rather than assumptions.

**Quality should be verifiable.**  
Use automated tests, explicit contracts, and reproducible development environments to validate system behavior.

---

## Current Engineering Direction

I am currently developing my expertise in:

- Distributed system design and consistency models.
- Reliable event-driven architectures.
- Concurrent and asynchronous backend services.
- Performance profiling and load testing.
- Observability and automated delivery pipelines.
- Cost-aware AI infrastructure.

My goal is to contribute to engineering teams building reliable backend services and infrastructure where correctness, performance, and operational quality matter.

---

## Contact

- [LinkedIn](https://www.linkedin.com/in/nunzio-de-cicco)
- [Email](mailto:decicconunzio@gmail.com)


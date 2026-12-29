# Khaled Al-Nashery

**Software Engineer & Systems Architect** · Writing practical, reproducible distributed systems and microservices guides at **[alnashiri.dev](https://alnashiri.dev/)**.

Information Technology graduate focused on clear architectural boundaries, explicit engineering trade-offs, and inspectable code backed by runnable tests and primary specifications rather than framework hype.

---

## Core Focus & Primary Stack

- **Clean Architecture & Modular Systems** — Starting with encapsulated modular monoliths behind explicit Port interfaces and extracting services only when real scaling or team contention justifies the distributed cost.
- **Distributed Systems & Data Ownership** — Enforcing least-privilege database isolation, Transactional Outbox delivery, idempotent consumers, and recoverable Saga state machines.
- **Docs-as-Code & Contract Validation** — Treating OpenAPI, AsyncAPI, and C4 architecture diagrams with the same automated CI checks as production code.

**Stack:** `TypeScript` · `Node.js` · `PostgreSQL` · `REST / gRPC / Event-Driven Messaging` · `OpenAPI & AsyncAPI` · `Docker` · `GitHub Actions CI`

---

## Reproducible Architecture Labs & Benchmarks

| Repository | Focus | CI | Companion Guide |
| :--- | :--- | :---: | :--- |
| **[transactional-outbox-postgres-demo](https://github.com/khaled-al-nashery/transactional-outbox-postgres-demo)** | Atomic outbox commits, concurrent `FOR UPDATE SKIP LOCKED` relays, replay deduplication & fault-injection lab (`PostgreSQL 16` + `node:sqlite`) | [![CI](https://github.com/khaled-al-nashery/transactional-outbox-postgres-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/khaled-al-nashery/transactional-outbox-postgres-demo/actions/workflows/ci.yml) | [Distributed Transactions](https://alnashiri.dev/posts/distributed-transactions-in-microservices/) |
| **[database-per-service-isolation-demo](https://github.com/khaled-al-nashery/database-per-service-isolation-demo)** | Least-privilege schema/role isolation (`42501` checks), catalog grant audit & API Composition vs. local CQRS read model (`PostgreSQL 16`) | [![CI](https://github.com/khaled-al-nashery/database-per-service-isolation-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/khaled-al-nashery/database-per-service-isolation-demo/actions/workflows/ci.yml) | [Database per Service](https://alnashiri.dev/posts/database-per-service-microservices/) |
| **[saga-orchestration-vs-choreography-demo](https://github.com/khaled-al-nashery/saga-orchestration-vs-choreography-demo)** | Side-by-side Saga Orchestration vs. Choreography, `PAYMENT_UNKNOWN` timeout recovery, tombstones & DLQ routing | [![CI](https://github.com/khaled-al-nashery/saga-orchestration-vs-choreography-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/khaled-al-nashery/saga-orchestration-vs-choreography-demo/actions/workflows/ci.yml) | [Distributed Transactions](https://alnashiri.dev/posts/distributed-transactions-in-microservices/) |
| **[api-gateway-patterns-lab](https://github.com/khaled-al-nashery/api-gateway-patterns-lab)** | Declarative routing, HS256 JWT auth, token-bucket rate limiting, `3×3×3` retry-storm vs. circuit breaker & Web/Mobile BFF separation | [![CI](https://github.com/khaled-al-nashery/api-gateway-patterns-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/khaled-al-nashery/api-gateway-patterns-lab/actions/workflows/ci.yml) | [API Gateway](https://alnashiri.dev/posts/api-gateway-in-microservices/) |
| **[modular-monolith-to-microservices-kata](https://github.com/khaled-al-nashery/modular-monolith-to-microservices-kata)** | Port/Adapter evolution (`Monolith -> HTTP`), module boundary CI check, 500-checkout benchmark & `Idempotency-Key` + `503` fallback trace | [![CI](https://github.com/khaled-al-nashery/modular-monolith-to-microservices-kata/actions/workflows/ci.yml/badge.svg)](https://github.com/khaled-al-nashery/modular-monolith-to-microservices-kata/actions/workflows/ci.yml) | [Monolith vs. Microservices](https://alnashiri.dev/posts/microservices-vs-monolithic-architecture/) |
| **[microservices-communication-benchmark](https://github.com/khaled-al-nashery/microservices-communication-benchmark)** | Reproducible Node.js latency and payload benchmark comparing REST, gRPC, and event-driven messaging | — | [REST vs gRPC vs Events](https://alnashiri.dev/posts/rest-vs-grpc-vs-event-driven-microservices/) |
| **[microservices-documentation-demo](https://github.com/khaled-al-nashery/microservices-documentation-demo)** | Automated CI pipeline validating OpenAPI, AsyncAPI, and C4 diagrams-as-code | — | [Documentation Tools](https://alnashiri.dev/posts/microservices-documentation-tools/) |

---

## Connect & Read

- **Website:** [alnashiri.dev](https://alnashiri.dev/) · [Topic Hubs](https://alnashiri.dev/topics/)
- **LinkedIn:** [linkedin.com/in/khaled-al-nashery](https://www.linkedin.com/in/khaled-al-nashery/)
- **Email:** [khaled@alnashiri.dev](mailto:khaled@alnashiri.dev)

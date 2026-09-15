# Go Academy — Golang Engineering Curriculum

**Target:** Developers with some programming experience who are new to Go

**Length:** 24 weeks, organized into six monthly phases

**Schedule:** 2 hours per day, 5 days per week

**Session format:** Concept (45 min) → hands-on coding (60 min) → review and reflection (15 min)

**Outcome:** Design, build, test, operate, and explain production-quality Go services and distributed systems.

## How to Use This Curriculum

Each week is a five-day sprint. Every day combines reading with implementation. Fridays are integration days: use the week's ideas in a small project and write down what was difficult before moving on.

The curriculum deliberately introduces tools after the standard-library approach has exposed a problem. Learn the language first, then add frameworks and infrastructure where they provide a clear benefit.

### Primary resources

- [A Tour of Go](https://go.dev/tour/welcome/1)
- [Go by Example](https://gobyexample.com/)
- [Effective Go](https://go.dev/doc/effective_go)
- [Learn Go With Tests](https://quii.gitbook.io/learn-go-with-tests/)
- [Go project layout](https://go.dev/doc/modules/layout)
- [Gophercises](https://gophercises.com/)
- [100 Go Mistakes](https://100go.co/)

## Phase 1 — Go Foundations (Weeks 1–4)

### Week 1 — Syntax, Types, and Control Flow

**Goal:** Read, write, format, and run small Go programs confidently.

- **Day 1:** Install Go and the Go toolchain. Learn packages, `go run`, `go fmt`, variables, constants, zero values, and core types. Exercise: print five values using format verbs.
- **Day 2:** Learn `for`, `if`, `switch`, and boolean expressions. Exercise: implement FizzBuzz from 1 to 100.
- **Day 3:** Learn arrays, slices, maps, `range`, capacity, and append. Exercise: build a word-frequency counter.
- **Day 4:** Learn functions, multiple returns, variadic functions, closures, and recursion. Exercise: implement `divide(a, b float64) (float64, error)`.
- **Day 5:** Build an age-calculator CLI that parses a date of birth, reports years/months/days, and handles invalid input using only the standard library.

### Week 2 — Structs, Methods, Interfaces, and Errors

**Goal:** Understand Go's composition-based design and explicit error handling.

- **Day 1:** Learn pointers, structs, methods, pointer versus value receivers, and embedding. Exercise: implement `BankAccount` and `SavingsAccount`.
- **Day 2:** Learn interfaces and implicit satisfaction. Exercise: implement `Shape` for rectangles and circles.
- **Day 3:** Learn strings, runes, formatting, and regular expressions. Exercise: build an input sanitizer and email validator.
- **Day 4:** Learn sentinel errors, custom errors, wrapping, `errors.Is`, `errors.As`, `defer`, `panic`, and `recover`.
- **Day 5:** Build a JSON-backed task-manager CLI with `add`, `list`, and `done` commands. Add clear errors and safe file cleanup.

### Week 3 — Concurrency

**Goal:** Use goroutines and channels safely and understand cancellation.

- **Day 1:** Learn goroutines, channels, buffering, and synchronization. Exercise: calculate Fibonacci values concurrently.
- **Day 2:** Learn channel directions, `select`, timeouts, non-blocking operations, closing, and ranging over channels. Exercise: build a timeout-aware concurrent HTTP fetcher.
- **Day 3:** Learn `WaitGroup`, `Mutex`, atomic counters, and race detection. Exercise: compare mutex-based and channel-based concurrent word counters.
- **Day 4:** Learn timers, tickers, rate limiting, pipelines, fan-out/fan-in, and worker pools. Exercise: process 20 jobs with four workers.
- **Day 5:** Build a concurrent `.go` file scanner with line counts, largest-file reporting, cancellation, and partial results after a timeout.

### Week 4 — Standard Library, Testing, and Tooling

**Goal:** Build reliable programs with the standard library and Go's built-in tooling.

- **Day 1:** Work with JSON, time, sorting, URLs, and file paths. Exercise: parse, sort, and pretty-print a JSON user list.
- **Day 2:** Learn file I/O, directories, command-line arguments, flags, subcommands, and environment variables. Exercise: build a config loader.
- **Day 3:** Learn `net/http`, HTTP clients and servers, `context`, and `log/slog`. Exercise: build a context-aware HTTP proxy.
- **Day 4:** Learn table-driven tests, subtests, benchmarks, examples, fuzzing, `go vet`, and the race detector. Test the projects from Weeks 1–3.
- **Day 5:** Build an exchange-rate HTTP server with JSON endpoints, mock data, request logging, a three-second timeout, and handler tests.

## Phase 2 — Production Go Services (Weeks 5–8)

### Week 5 — Modules, Architecture, and REST APIs

**Goal:** Build a maintainable Go service with clear boundaries.

- **Day 1:** Learn modules, semantic imports, package naming, and the `cmd/`, `internal/`, `pkg/`, and `api/` layout. Initialize the capstone module.
- **Day 2:** Add the `chi` router, route parameters, middleware, recovery, request IDs, and CORS. Build an in-memory Users CRUD API.
- **Day 3:** Establish request decoding, response encoding, status codes, validation, and a consistent error envelope.
- **Day 4:** Separate Handler → Service → Repository. Define interfaces and inject dependencies.
- **Day 5:** Choose a capstone domain—marketplace, booking, or task platform—and implement its core entities with integration tests using `net/http/httptest`.

### Week 6 — PostgreSQL and SQL

**Goal:** Understand relational data and database access from Go.

- **Day 1:** Run PostgreSQL locally, connect with `database/sql`, and write schema, insert, select, update, and delete statements.
- **Day 2:** Add migrations and indexes. Learn transactions, isolation, constraints, uniqueness, and foreign keys.
- **Day 3:** Use GORM for simple CRUD so its abstractions and generated SQL can be inspected and questioned.
- **Day 4:** Study preloading, N+1 queries, transaction behavior, runtime field errors, and complex-query limitations.
- **Day 5:** Connect the complete service to PostgreSQL with GORM and document at least three concrete ORM pain points.

### Week 7 — Type-Safe SQL with sqlc

**Goal:** Replace opaque database access with explicit, generated, type-safe Go code.

- **Day 1:** Install `sqlc`, create schema/query files, configure generation, and inspect generated Go code.
- **Day 2:** Write `:one`, `:many`, and `:exec` queries, named parameters, nullable fields, `RETURNING`, and conflict handling.
- **Day 3:** Create numbered migration files and use `golang-migrate`. Replace the GORM repositories with sqlc repositories.
- **Day 4:** Add transactions, joins, aggregates, pagination, and upserts through sqlc.
- **Day 5:** Finish the replacement, remove GORM, run `go vet ./...` and `go test ./...`, and write a GORM-versus-sqlc retrospective.

### Week 8 — Service Quality and API Contracts

**Goal:** Make the service predictable for clients and maintainers.

- **Day 1:** Define API conventions for pagination, filtering, validation, errors, timestamps, and resource naming.
- **Day 2:** Add graceful shutdown, configuration validation, health endpoints, request limits, and timeouts.
- **Day 3:** Generate and maintain an OpenAPI description for the HTTP API; keep examples and error responses current.
- **Day 4:** Add unit, integration, contract, and fuzz tests. Measure coverage without treating coverage as correctness.
- **Day 5:** Harden the capstone API, document its local setup, and review its maintainability and failure behavior.

## Phase 3 — Contracts, Networking, and Containers (Weeks 9–12)

### Week 9 — Protocol Buffers and gRPC

**Goal:** Define typed service contracts and implement them in Go.

- **Day 1:** Install `protoc` and `buf`. Define protobuf messages, field numbering, compatibility, and generated Go types.
- **Day 2:** Define gRPC services and implement unary RPCs. Generate Go server and client code.
- **Day 3:** Add gRPC-Gateway HTTP annotations and serve HTTP and gRPC from one Go system.
- **Day 4:** Learn streaming RPCs, metadata, deadlines, status codes, interceptors, and `grpcurl`.
- **Day 5:** Convert one capstone boundary to proto-first gRPC and test it end to end.

### Week 10 — Advanced Go Networking

**Goal:** Build networked Go components that remain correct under load and failure.

- **Day 1:** Study HTTP transport configuration, connection reuse, retries, and response-body lifecycle.
- **Day 2:** Build TCP and streaming components with framing, backpressure, and cancellation.
- **Day 3:** Add gRPC client connection management, interceptors, authentication metadata, and deadlines.
- **Day 4:** Implement graceful server shutdown and client behavior when dependencies become unavailable.
- **Day 5:** Build a small concurrent Go service that exposes HTTP, calls a gRPC dependency, and records failure metrics.

### Week 11 — Docker and Local Infrastructure

**Goal:** Package Go services and their dependencies reproducibly.

- **Day 1:** Write a multi-stage Dockerfile for a Go service and understand static binaries, build targets, and minimal runtime images.
- **Day 2:** Add non-root execution, health checks, signal handling, caching, and reproducible builds.
- **Day 3:** Use Docker Compose for Go services, PostgreSQL, migrations, and service networking.
- **Day 4:** Separate development and production configuration. Keep secrets out of images and source control.
- **Day 5:** Dockerize the capstone and verify that `docker compose up` starts it from a clean checkout.

### Week 12 — Three-Month Go Service Capstone

**Goal:** Deliver a tested, documented, containerized Go service.

- **Day 1:** Write the domain model, API contract, database schema, and implementation plan.
- **Day 2:** Implement the core service and persistence layer.
- **Day 3:** Add authentication boundaries, validation, error handling, and observability hooks.
- **Day 4:** Add integration tests, migrations, Docker configuration, and operational documentation.
- **Day 5:** Demo the service and explain its package structure, data model, API contract, tests, and tradeoffs.

## Phase 4 — Distributed Go Systems (Weeks 13–16)

### Week 13 — Service Decomposition

**Goal:** Split a monolith using domain boundaries rather than arbitrary technical layers.

- **Day 1:** Identify coupling, shared data, transaction boundaries, and failure domains in the capstone.
- **Day 2:** Define service ownership, APIs, data ownership, and migration seams.
- **Day 3:** Extract the first Go service while keeping the system working.
- **Day 4:** Extract a second service and replace in-process calls with gRPC.
- **Day 5:** Run the two-service system locally and document the boundary decisions.

### Week 14 — gRPC in Production

**Goal:** Use gRPC beyond basic request/response examples.

- **Day 1:** Implement unary, server-streaming, client-streaming, and bidirectional-streaming RPCs.
- **Day 2:** Map domain errors to gRPC status codes and design backward-compatible protobuf changes.
- **Day 3:** Add chained interceptors for logging, metrics, authentication, recovery, and request IDs.
- **Day 4:** Propagate metadata and context across service calls.
- **Day 5:** Build a streaming Go service exercise and test cancellation, deadlines, and partial failure.

### Week 15 — Resilience and Communication Patterns

**Goal:** Make services fail gracefully.

- **Day 1:** Apply deadlines, timeouts, bounded concurrency, and cancellation.
- **Day 2:** Implement retries with exponential backoff and jitter only for safe, transient failures.
- **Day 3:** Add a circuit breaker, bulkheads, load shedding, and dependency health checks.
- **Day 4:** Compare synchronous calls, asynchronous jobs, and event notifications.
- **Day 5:** Run a three-service failure exercise and record behavior when dependencies are slow or unavailable.

### Week 16 — Go API Gateway

**Goal:** Provide one controlled entry point for multiple Go services.

- **Day 1:** Define gateway responsibilities, routing, authentication boundaries, and service discovery.
- **Day 2:** Build an HTTP gateway in Go that routes to gRPC or HTTP services.
- **Day 3:** Add request ID propagation, auth context injection, timeouts, and response translation.
- **Day 4:** Add rate limiting, CORS policy, payload limits, and access logging.
- **Day 5:** Integrate the gateway with the distributed capstone and test dependency-failure paths.

## Phase 5 — Integrations and Event-Driven Go (Weeks 17–20)

### Week 17 — Authentication and Authorization

**Goal:** Protect Go services with verifiable identities and explicit permissions.

- **Day 1:** Learn JWT structure, signing, expiration, issuer, audience, and key rotation.
- **Day 2:** Implement token-verification middleware in Go with safe key and claim validation.
- **Day 3:** Add role-based and resource-based authorization at the service layer.
- **Day 4:** Protect gRPC metadata and gateway routes; distinguish authentication from authorization.
- **Day 5:** Add authenticated end-to-end tests and document trust boundaries.

### Week 18 — Payments and Idempotency

**Goal:** Integrate an external payment provider safely from Go.

- **Day 1:** Use the Stripe Go SDK and model payment intents, statuses, and webhooks.
- **Day 2:** Add idempotency keys, unique database constraints, and safe retry behavior.
- **Day 3:** Verify webhook signatures and process duplicate or out-of-order events.
- **Day 4:** Implement a payment state machine with explicit transitions and audit records.
- **Day 5:** Build and test the complete payment flow using provider test mode and failure cases.

### Week 19 — SMS, Jobs, and Retries

**Goal:** Add reliable asynchronous work to Go services.

- **Day 1:** Call an SMS provider from Go and define delivery-status handling.
- **Day 2:** Decide when work should be synchronous versus asynchronous.
- **Day 3:** Build a background worker with bounded concurrency, retries, backoff, and dead-letter handling.
- **Day 4:** Implement the transactional outbox pattern with PostgreSQL.
- **Day 5:** Build a notification flow and test provider failure, duplicate jobs, and worker restarts.

### Week 20 — Event-Driven Architecture

**Goal:** Let services react to durable events without tight synchronous coupling.

- **Day 1:** Distinguish events, commands, queries, ownership, and delivery guarantees.
- **Day 2:** Build an in-process Go event bus with typed handlers and cancellation.
- **Day 3:** Define versioned event schemas with protobuf.
- **Day 4:** Study event sourcing, projections, ordering, replay, and eventual consistency.
- **Day 5:** Refactor one capstone workflow to publish and consume events, then test replay and duplicate delivery.

## Phase 6 — Operations and Final Project (Weeks 21–24)

### Week 21 — Observability

**Goal:** See and diagnose behavior across Go services.

- **Day 1:** Emit structured JSON logs with `log/slog`, levels, request IDs, and safe field handling.
- **Day 2:** Expose Prometheus counters, gauges, histograms, and Go runtime metrics.
- **Day 3:** Add OpenTelemetry traces and propagate trace context across HTTP and gRPC.
- **Day 4:** Define service-level indicators, dashboards, alerts, and health/readiness checks.
- **Day 5:** Diagnose a deliberately slow distributed workflow using logs, metrics, and traces.

### Week 22 — Production Deployment and Security

**Goal:** Deploy Go services in a production-like environment.

- **Day 1:** Create production Docker Compose configuration, resource limits, networks, volumes, and health dependencies.
- **Day 2:** Build CI with formatting, linting, tests, race detection, vulnerability checks, and image builds.
- **Day 3:** Run database migrations safely in deployment and practice rollback planning.
- **Day 4:** Harden services with TLS, secret management, least privilege, dependency updates, input limits, and secure headers.
- **Day 5:** Simulate deployment, restart, rollback, database failure, and zero-downtime service replacement.

### Week 23 — Final Project Sprint 1: Build

**Goal:** Build a complete distributed Go system from a written design.

- **Day 1:** Finalize the domain model, service boundaries, proto contracts, database ownership, and deployment diagram.
- **Day 2:** Scaffold services, migrations, gateway, configuration, and local infrastructure.
- **Day 3:** Implement core business workflows and gRPC communication.
- **Day 4:** Add authentication, payment integration, notifications, events, and background workers as appropriate.
- **Day 5:** Write integration tests for all critical paths and review whether each service owns its data.

### Week 24 — Final Project Sprint 2: Ship and Demo

**Goal:** Operate, test, and explain the finished Go system.

- **Day 1:** Verify gateway routes, authentication, generated clients, and error handling.
- **Day 2:** Finish structured logs, metrics, traces, dashboards, production configuration, and deployment scripts.
- **Day 3:** Run end-to-end, load, failure-path, and recovery tests.
- **Day 4:** Prepare a 15-minute demo covering a proto file, sqlc query, service boundary, Docker configuration, dashboard, and test suite.
- **Day 5:** Present the project and write a final retrospective covering architecture decisions, tradeoffs, failures, and next steps.

## Appendix A — Resource Reference

| Phase | Resources |
|---|---|
| Foundations | [Go by Example](https://gobyexample.com/) · [A Tour of Go](https://go.dev/tour/welcome/1) · [Effective Go](https://go.dev/doc/effective_go) · [Learn Go With Tests](https://quii.gitbook.io/learn-go-with-tests/) |
| Services and data | [Go modules](https://go.dev/doc/modules/managing-dependencies) · [chi](https://github.com/go-chi/chi) · [PostgreSQL](https://www.postgresql.org/docs/) · [sqlc](https://docs.sqlc.dev/) |
| Contracts and systems | [Protocol Buffers](https://protobuf.dev/) · [gRPC Go](https://grpc.io/docs/languages/go/) · [Buf](https://buf.build/docs/) · [Docker](https://docs.docker.com/) |
| Integrations and operations | [Stripe Go](https://stripe.com/docs/api?lang=go) · [Firebase Admin Go](https://firebase.google.com/docs/admin/setup) · [Prometheus Go](https://prometheus.io/docs/guides/go-application/) · [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/) |

## Appendix B — Go by Example Coverage

| Topic | Week |
|---|---|
| Types, control flow, collections, functions | 1 |
| Structs, methods, interfaces, strings, errors | 2 |
| Goroutines, channels, synchronization, worker pools | 3 |
| JSON, time, files, HTTP, context, testing | 4 |
| Generics and iterators | 8 |
| Text templates | 11 |
| SHA-256 and base64 | 17 |
| TCP, processes, signals, and embedding | 10, 22 |

## Appendix C — AI Policy

- Complete Weeks 1–4 exercises without AI assistance where possible.
- If AI generates code, explain every line and test the behavior yourself.
- Use AI primarily for debugging, review, and documentation—not for replacing design decisions.
- Keep an AI usage log for each exercise that received assistance.

## Definition of Done

By graduation, the learner should be able to:

- Write idiomatic, tested, concurrent Go.
- Design HTTP and gRPC APIs with compatible contracts.
- Persist data using PostgreSQL, migrations, and type-safe sqlc queries.
- Structure services using dependency injection and clear domain boundaries.
- Integrate authentication, payments, notifications, and asynchronous jobs safely.
- Operate a distributed Go system with logs, metrics, traces, health checks, and deployment automation.
- Explain architectural tradeoffs and demonstrate failure handling with tests.

# Go Academy — Fullstack Engineering Internship Curriculum

**Target:** Relatively new developers (some programming exposure, not Go-specific)
**Schedule:** 2 hours/day, 5 days/week, organized by weekly sprints
**Session format:** Concept (45 min) → Hands-on coding (60 min) → Review and reflection (15 min)
**Philosophy:** Learn by feeling the problem. Every tool is introduced only after you've felt the pain it solves.

---

## How to Use This Curriculum

Each week is broken into 5 study days of 2 hours each. Every day lists what to read, what to build, and an exercise that ties everything together. Fridays are always practice days — longer projects that use the whole week's concepts.

**Primary Resources**

- [Go by Example](https://gobyexample.com/) — the daily reference for code patterns
- [A Tour of Go](https://go.dev/tour/welcome/1) — interactive fundamentals
- [Effective Go](https://go.dev/doc/effective_go) — idiomatic Go reference
- [Learn Go With Tests](https://quii.gitbook.io/learn-go-with-tests/) — TDD-first learning
- [Golang Tutorial Series — golangbot.com](https://golangbot.com/learn-golang-series/) — structured chapter-by-chapter guide
- [Gophercises](https://gophercises.com/) — 20 project-based exercises
- [100 Go Mistakes](https://100go.co/) — mistakes to study after Week 4

---

# Part 1: 3-Month Track

**Goal by end of Month 3:** Build and ship a fullstack product — Go backend, React frontend, Docker, and one microservice split.

---

## Month 1 — Go Language Foundations

---

### Week 1 — Go Basics I: Syntax, Types, and Control Flow

**Goal:** Read, write, and run Go programs. Feel at home in the language.

---

**Day 1 — Environment Setup, Hello World, and Core Types**

- Install Go from [go.dev/dl](https://go.dev/dl/). Set up `GOPATH` and run `go env` to confirm the setup.
- Install VS Code with the Go extension, or GoLand.
- Read and code through [Hello World](https://gobyexample.com/hello-world), [Values](https://gobyexample.com/values), [Variables](https://gobyexample.com/variables), and [Constants](https://gobyexample.com/constants).
- Exercise: Declare 5 variables of different types and print them using `fmt.Printf` with format verbs `%d`, `%s`, `%v`, and `%T`.

> Go is statically typed, but `:=` makes it feel dynamic. Zero values mean every variable is always valid — no null pointer surprises from uninitialized variables.

---

**Day 2 — Control Flow**

- Read and code through [For](https://gobyexample.com/for), [If/Else](https://gobyexample.com/if-else), and [Switch](https://gobyexample.com/switch).
- Supplementary reading: [golangbot — if else](https://golangbot.com/if-statement/) and [loops](https://golangbot.com/loops/).
- Exercise: Write FizzBuzz in Go. Print 1–100, replacing multiples of 3 with "Fizz", multiples of 5 with "Buzz", and multiples of both with "FizzBuzz".

> `switch` in Go does not fall through by default — the opposite of C and Java. Use `fallthrough` explicitly when you need it.

---

**Day 3 — Collections: Arrays, Slices, and Maps**

- Read and code through [Arrays](https://gobyexample.com/arrays), [Slices](https://gobyexample.com/slices), [Maps](https://gobyexample.com/maps), and [Range over Built-in Types](https://gobyexample.com/range-over-built-in-types).
- Supplementary reading: [Effective Go — Slices](https://go.dev/doc/effective_go#slices) and [Maps](https://go.dev/doc/effective_go#maps).
- Exercise: Write a word frequency counter. Given a sentence string, return a `map[string]int` of word counts.

> Arrays are value types — copying is expensive. Slices are references to an underlying array and are Go's primary collection type.

---

**Day 4 — Functions**

- Read and code through [Functions](https://gobyexample.com/functions), [Multiple Return Values](https://gobyexample.com/multiple-return-values), [Variadic Functions](https://gobyexample.com/variadic-functions), [Closures](https://gobyexample.com/closures), and [Recursion](https://gobyexample.com/recursion).
- Exercise: Write a `divide(a, b float64) (float64, error)` function that returns an error when `b == 0`. Call it and handle both return values.

> Multiple return values are how Go handles errors — no exceptions. `(result, error)` is the universal Go contract.

---

**Day 5 — Practice: Age Calculator CLI**

Project from [bytesizego.com](https://www.bytesizego.com/blog/learning-golang-2026).

Build a CLI tool that:
1. Accepts a date of birth as a command-line argument, for example `1999-05-14`
2. Parses the date using `time.Parse`
3. Calculates and prints the age in years, months, and days
4. Returns a clear error message for invalid input

Constraint: Standard library only — `os`, `fmt`, `time`, `strconv`.

After building, review your code. Can you reduce lines without losing clarity?

---

### Week 2 — Go Basics II: Structs, Methods, Interfaces, and Errors

**Goal:** Understand Go's object model — composition over inheritance, implicit interfaces.

---

**Day 1 — Pointers, Structs, and Methods**

- Read and code through [Pointers](https://gobyexample.com/pointers), [Structs](https://gobyexample.com/structs), [Methods](https://gobyexample.com/methods), and [Struct Embedding](https://gobyexample.com/struct-embedding).
- Supplementary reading: [Effective Go — Methods: Pointers vs Values](https://go.dev/doc/effective_go#pointers_vs_values).
- Exercise: Create a `BankAccount` struct with `Deposit`, `Withdraw`, and `Balance` methods using a pointer receiver. Add a `SavingsAccount` struct that embeds `BankAccount`.

> Go has no classes or inheritance. Embed one struct inside another to reuse behaviour — promoted methods appear on the outer type automatically.

---

**Day 2 — Interfaces**

- Read and code through [Interfaces](https://gobyexample.com/interfaces) and [Enums](https://gobyexample.com/enums).
- Supplementary reading: [Effective Go — Interfaces](https://go.dev/doc/effective_go#interfaces) and [Crash Course on Go Interfaces — calhoun.io](https://www.calhoun.io/crash-course-on-go-interfaces/).
- Exercise: Define a `Shape` interface with `Area() float64` and `Perimeter() float64`. Implement it for `Rectangle` and `Circle`. Write a `PrintShapeInfo(s Shape)` function that works for both.

> If a type has all the methods an interface requires, it satisfies the interface automatically. There is no `implements` keyword. This is Go's biggest design win — decoupling without ceremony.

---

**Day 3 — Strings, Runes, and Formatting**

- Read and code through [Strings and Runes](https://gobyexample.com/strings-and-runes), [String Functions](https://gobyexample.com/string-functions), [String Formatting](https://gobyexample.com/string-formatting), and [Regular Expressions](https://gobyexample.com/regular-expressions).
- Exercise: Write a string sanitizer. Given raw user input, trim whitespace, validate it is a valid email address using regex, and return `(string, error)`.

---

**Day 4 — Error Handling**

- Read and code through [Errors](https://gobyexample.com/errors), [Custom Errors](https://gobyexample.com/custom-errors), [Panic](https://gobyexample.com/panic), [Defer](https://gobyexample.com/defer), and [Recover](https://gobyexample.com/recover).
- Supplementary reading: [golangbot — Error Handling](https://golangbot.com/error-handling/) and [Error Wrapping](https://golangbot.com/custom-errors/).
- Exercise: Write a `ParseConfig(filename string) (*Config, error)` function. Use `fmt.Errorf("parsing failed: %w", err)` to wrap errors. Check error types with `errors.Is` and `errors.As`.

> `defer` runs when the surrounding function returns. Use it for closing files, releasing locks, and cleanup. Deferred calls execute in last-in, first-out order.

---

**Day 5 — Practice: CLI Task Manager**

Based on [Gophercises #7](https://gophercises.com/).

Build a TODO CLI that:
1. `add <task>` — adds a task
2. `list` — lists all incomplete tasks
3. `done <id>` — marks a task complete
4. Stores tasks in a JSON file on disk

Focus on proper error handling, custom error types, and using `defer` for file cleanup.

After building, ask yourself: could any of your functions be replaced with an interface?

---

### Week 3 — Concurrency: Goroutines, Channels, and Sync Primitives

**Goal:** Understand Go's concurrency model — communicate through channels, not by sharing memory.

---

**Day 1 — Goroutines and Basic Channels**

- Supplementary reading: [Effective Go — Goroutines](https://go.dev/doc/effective_go#goroutines) and [Channels](https://go.dev/doc/effective_go#channels).
- Read and code through [Goroutines](https://gobyexample.com/goroutines), [Channels](https://gobyexample.com/channels), [Channel Buffering](https://gobyexample.com/channel-buffering), and [Channel Synchronization](https://gobyexample.com/channel-synchronization).
- Exercise: Launch 5 goroutines, each computing a different Fibonacci number concurrently. Collect results through a channel and print them.

> "Do not communicate by sharing memory — share memory by communicating." Channels are the primary synchronization tool. Goroutines start with roughly a 2KB stack, so you can spawn thousands.

---

**Day 2 — Channel Patterns**

- Read and code through [Channel Directions](https://gobyexample.com/channel-directions), [Select](https://gobyexample.com/select), [Timeouts](https://gobyexample.com/timeouts), [Non-Blocking Channel Operations](https://gobyexample.com/non-blocking-channel-operations), [Closing Channels](https://gobyexample.com/closing-channels), and [Range over Channels](https://gobyexample.com/range-over-channels).
- Exercise: Build a timeout-aware HTTP fetcher. Fetch 3 URLs concurrently using goroutines and channels. If any fetch takes more than 2 seconds, cancel it using `select` and `time.After`.

---

**Day 3 — Synchronization Primitives**

- Read and code through [WaitGroups](https://gobyexample.com/waitgroups), [Mutexes](https://gobyexample.com/mutexes), [Atomic Counters](https://gobyexample.com/atomic-counters), [Stateful Goroutines](https://gobyexample.com/stateful-goroutines), and [Rate Limiting](https://gobyexample.com/rate-limiting).
- Supplementary reading: [golangbot — Mutex](https://golangbot.com/mutex/).
- Exercise: Write a concurrent word counter. Read 5 files simultaneously using goroutines, count words in each, and merge results into a shared map. First protect the map with a `Mutex`, then refactor to use a channel instead. Compare both approaches.

---

**Day 4 — Timers, Tickers, and Worker Pools**

- Read and code through [Timers](https://gobyexample.com/timers), [Tickers](https://gobyexample.com/tickers), and [Worker Pools](https://gobyexample.com/worker-pools).
- Supplementary reading: [Go Concurrency Patterns: Pipelines and Cancellation](https://go.dev/blog/pipelines) — covers fan-out, fan-in, and done channels.
- Exercise: Implement a worker pool that processes a queue of 20 image-resize jobs, simulated with `time.Sleep`. Use 4 workers. Track completion with `WaitGroup`. Measure total time versus sequential execution.

> Worker pools are the Go pattern for bounded parallelism. Channel buffers act as the job queue, and goroutines act as the workers.

---

**Day 5 — Practice: Concurrent File Scanner**

Build a concurrent file scanner that:
1. Accepts a root directory path as a CLI argument
2. Walks the directory tree concurrently with one goroutine per subdirectory
3. Finds all `.go` files and counts lines in each
4. Prints a summary: total files, total lines, and the largest file
5. Has a 5-second timeout and reports partial results if exceeded

Tools to use: `filepath.Walk`, goroutines, channels, `WaitGroup`, `time.After`.

---

### Week 4 — Standard Library, Testing, and Tooling

**Goal:** Know the standard library well enough to build real things without third-party packages.

---

**Day 1 — JSON, Time, and Utilities**

- Read and code through [JSON](https://gobyexample.com/json), [Time](https://gobyexample.com/time), [Epoch](https://gobyexample.com/epoch), [Time Formatting/Parsing](https://gobyexample.com/time-formatting-parsing), [Sorting](https://gobyexample.com/sorting), [Sorting by Functions](https://gobyexample.com/sorting-by-functions), and [URL Parsing](https://gobyexample.com/url-parsing).
- Exercise: Parse a JSON array of user objects from a string into `[]User` structs. Sort by age. Re-encode to JSON and pretty-print using `json.MarshalIndent`.

---

**Day 2 — File I/O and CLI Tools**

- Read and code through [Reading Files](https://gobyexample.com/reading-files), [Writing Files](https://gobyexample.com/writing-files), [File Paths](https://gobyexample.com/file-paths), [Directories](https://gobyexample.com/directories), [Command-Line Arguments](https://gobyexample.com/command-line-arguments), [Command-Line Flags](https://gobyexample.com/command-line-flags), [Command-Line Subcommands](https://gobyexample.com/command-line-subcommands), and [Environment Variables](https://gobyexample.com/environment-variables).
- Exercise: Build a CLI config loader that reads a JSON config file specified by a `--config` flag, merges values with environment variables, and prints the merged result.

---

**Day 3 — HTTP Client, HTTP Server, and Context**

- Read and code through [HTTP Client](https://gobyexample.com/http-client), [HTTP Server](https://gobyexample.com/http-server), [Context](https://gobyexample.com/context), and [Logging](https://gobyexample.com/logging).
- Exercise: Write an HTTP proxy. It receives a GET request with a URL query parameter, fetches that URL using the HTTP client with a context timeout, and returns the response body.

---

**Day 4 — Testing**

- Read and code through [Testing and Benchmarking](https://gobyexample.com/testing-and-benchmarking).
- Supplementary reading: [Learn Go With Tests — Hello World chapter](https://quii.gitbook.io/learn-go-with-tests/) for the TDD mindset.
- Study the table-driven test pattern using `[]struct{ input, want }` with `t.Run`.
- Write tests for everything you built in Weeks 1–3:
  - Test your Age Calculator logic functions (not `main` directly)
  - Test your `BankAccount` methods
  - Test your string sanitizer with edge cases
- Run `go test -v ./...` and `go test -bench=.`.

> `t.Error` reports a failure and continues execution. `t.Fatal` reports a failure and stops immediately. Use `t.Fatal` when subsequent assertions would be meaningless after a failure.

---

**Day 5 — Practice: Exchange Rate Server**

Project from [bytesizego.com](https://www.bytesizego.com/blog/learning-golang-2026).

Build a simple HTTP server with:
1. `GET /exchange/{from}/{to}` — returns today's exchange rate (use static mock data)
2. `GET /exchange/{from}/{to}/history` — returns a 7-day history (mocked)
3. JSON responses on all endpoints
4. Every request logged with `slog` including method, path, and duration
5. A 3-second request timeout enforced via Context

Write at least 3 tests for your handler logic.

---

## Month 2 — Building the Monolith

---

### Week 5 — REST API Architecture and Project Structure

**Goal:** Build a well-structured Go REST API from scratch — the monolith that will evolve.

---

**Day 1 — Go Project Structure**

- Read [Go project layout conventions](https://go.dev/doc/modules/layout).
- Listen: [gopodcast.dev — Project Structure and Package Naming](https://gopodcast.dev/episodes/002-project-structure-package-name).
- Set up your project with `cmd/`, `internal/`, `pkg/`, and `api/` directories.
- Learn `go mod init`, `go mod tidy`, and how `go.sum` works.
- Exercise: Initialize a Go module for your project. Create the directory structure. Write a `main.go` that reads a port from an environment variable and starts an HTTP server.

---

**Day 2 — Routing, Handlers, and Middleware**

- Set up the [chi router](https://github.com/go-chi/chi) — idiomatic, fast, and stdlib-compatible.
- Define routes using `r.Get`, `r.Post`, `r.Put`, `r.Delete`.
- Read URL parameters with `chi.URLParam(r, "id")`.
- Add middleware for request logging, panic recovery, and CORS.
- Build a Users CRUD: `POST /users`, `GET /users/{id}`, `PUT /users/{id}`, `DELETE /users/{id}` backed by an in-memory map.

---

**Day 3 — Request and Response Patterns**

- Decode JSON request bodies: `json.NewDecoder(r.Body).Decode(&input)`.
- Encode JSON responses: `json.NewEncoder(w).Encode(response)`.
- Learn when to use HTTP status codes 200, 201, 400, 404, 422, and 500.
- Establish a consistent error response format: `{"error": "message", "code": "VALIDATION_FAILED"}`.
- Refactor your Day 2 handlers to use proper status codes and error envelopes.

---

**Day 4 — Service Layer and Repository Pattern**

- Study layered architecture: Handler → Service → Repository.
- Define a repository interface, for example `UserRepository`.
- Implement an in-memory repository that satisfies the interface.
- Inject the repository into a service, and inject the service into your handlers.
- Refactor: move all business logic out of handlers and into a `UserService`.

> Handlers should only parse requests and write responses. Business logic lives in the service layer. Data access lives in the repository. This separation makes testing and future changes straightforward.

---

**Day 5 — Practice: Build the App Domain**

Choose your 3-month capstone domain — a simple marketplace, a booking app, or a task platform. Define your core entities such as Users, Products, and Orders.

Build out the REST API for all core entities backed by in-memory repositories. Add structured logging on every request. Write integration tests using `net/http/httptest`.

---

### Week 6 — PostgreSQL and GORM (Feel the ORM Pain)

**Goal:** Connect to a real database. Use GORM first so you feel its limitations.

---

**Day 1 — PostgreSQL Setup**

- Run PostgreSQL in Docker: `docker run -e POSTGRES_PASSWORD=pass -p 5432:5432 postgres`
- Connect from Go using `database/sql` and the `lib/pq` driver directly — understand raw SQL before reaching for abstractions.
- Write raw SQL for: create table, insert, select, update, delete.
- Exercise: Write a `migrate.go` that creates your core tables using raw SQL on startup.

---

**Day 2 — GORM Introduction**

- Install GORM: `go get gorm.io/gorm`.
- Define GORM models with `gorm.Model` embedding and struct tags.
- Run `db.AutoMigrate(&User{})` for migrations.
- Use `db.Create`, `db.First`, `db.Save`, and `db.Delete` for CRUD.
- Reference: [GORM docs — Getting Started](https://gorm.io/docs/).
- Replace your in-memory repository with a GORM-backed one.

---

**Day 3 — GORM Relationships**

- Implement Belongs-To, Has-Many, and Many-to-Many associations.
- Use preloading: `db.Preload("Orders").Find(&users)`.
- Use transactions: `db.Transaction(func(tx *gorm.DB) error { ... })`.
- Add relationships between your entities, for example User has many Orders.

---

**Day 4 — Feel the Pain: GORM Limitations**

- Enable `db.Debug()` and run queries. Read the generated SQL carefully.
- Notice: N+1 queries, loss of type safety, and runtime errors from typos in field names.
- Read about why raw SQL with type safety outperforms ORMs for complex queries.
- Try a complex query in GORM and observe where it breaks down.
- Write down 3 specific pain points you experienced with GORM today.

> GORM is convenient for simple CRUD but hides SQL from you. When queries get complex, you lose visibility into what's happening in your database. This sets up the motivation for `sqlc`.

---

**Day 5 — Practice: Full GORM App**

Connect your entire REST API to PostgreSQL via GORM. Add proper error handling for uniqueness violations and not-found cases. Test with real data: create, read, update, and delete records.

Write down: what do you wish you had more control over?

---

### Week 7 — Fix the DB: Replace GORM with sqlc

**Goal:** Experience the architectural upgrade — type-safe queries, no runtime surprises.

---

**Day 1 — Why sqlc?**

- Understand code generation: write SQL, get Go functions.
- Install sqlc: `go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest`.
- Create a `sqlc.yaml` config file.
- Write your first `schema.sql` and `query.sql`.
- Run `sqlc generate` and inspect the generated code.
- Compare the generated function signature to a GORM call. Notice the difference in type safety.

---

**Day 2 — Writing sqlc Queries**

- Learn query annotations: `-- name: CreateUser :one`, `:many`, `:exec`.
- Use named parameters: `$1`, `$2`, or `sqlc.arg(name)`.
- Handle nullable fields with `pgtype.Text` or `sql.NullString`.
- Use the `RETURNING` clause to get inserted IDs.
- Write all CRUD queries for your 2–3 core entities in SQL.

---

**Day 3 — Migrating from GORM**

- Write proper migration files: `001_create_users.sql`, `002_create_orders.sql`.
- Use [golang-migrate](https://github.com/golang-migrate/migrate) to manage migrations.
- Delete your GORM models and replace repository implementations with generated sqlc code.
- Migrate all GORM repositories to sqlc repositories.

---

**Day 4 — Transactions and Advanced Queries**

- Use transactions with sqlc via `db.BeginTx` and passing `*sql.Tx` to queries.
- Write a join query: get users with their order counts in a single query.
- Add pagination: `LIMIT $1 OFFSET $2`.
- Try `RETURNING` combined with `ON CONFLICT DO UPDATE` for upserts.
- Write 2 complex queries involving joins and aggregates that were painful in GORM.

---

**Day 5 — Practice: sqlc Full Replacement**

Your entire app should now use sqlc with no GORM anywhere. Run `go vet ./...` and `go test ./...` and confirm everything still passes.

Retrospective: write a paragraph comparing GORM versus sqlc from your experience this week. What errors are now caught at compile time instead of runtime?

---

### Week 8 — React and TypeScript Frontend Basics

**Goal:** Build a frontend that talks to your Go API. Understand the full request lifecycle.

---

**Day 1 — Next.js and TypeScript Setup**

- Run `npx create-next-app@latest --typescript` to set up the project.
- Learn file-based routing: pages, layouts, and the `app/` directory.
- Study TypeScript basics: interfaces, types, generics, `unknown` versus `any`.
- Create the home page and a `/dashboard` route for your app.

---

**Day 2 — React Fundamentals**

- Build functional components with TypeScript props.
- Manage state with `useState` and lift state up between components.
- Use `useEffect` for data fetching.
- Build forms with controlled inputs and form submission handlers.
- Build a form component for creating your primary entity.

---

**Day 3 — Fetching Data from Your Go API**

- Use the `fetch` API with typed TypeScript responses.
- Handle loading states and errors manually.
- Add CORS middleware to your Go server for local development.
- Use `NEXT_PUBLIC_API_URL` environment variables in Next.js.
- Build a page that lists items from your Go API and shows a detail view.

---

**Day 4 — Feel the Pain: Manual Fetching Problems**

- Notice: loading states duplicated across components, cache misses on navigation, no optimistic updates.
- Add manual caching with `useState` and see how quickly it gets complex.
- Try to refresh data after a mutation and observe the race condition.
- Write down 3 pain points with manual `fetch` and `useEffect`.

> Manual fetching works for small demos but breaks down quickly. Every component re-fetches independently, there is no coordination between them, and you write the same loading and error boilerplate everywhere. This sets up Week 10's React Query.

---

**Day 5 — Practice: Full Frontend for Your API**

Build all CRUD pages for your primary entity:
- List page with a loading spinner
- Detail page
- Create form
- Edit form
- Delete with a confirmation prompt

Use only plain `fetch` for now — you will upgrade this in Month 3.

---

## Month 3 — API Contracts, Docker, and Ship It

---

### Week 9 — Fix the API: Protocol Buffers and gRPC

**Goal:** Define your API contract in `.proto` files and generate type-safe clients automatically.

---

**Day 1 — Why Protobuf?**

- Understand the problems with plain REST: no schema enforcement, manual client generation, breaking changes are invisible.
- Learn what protobuf is: binary serialization combined with schema and code generation.
- Install `protoc` and the `buf` CLI from [buf.build/docs/installation](https://buf.build/docs/installation).
- Write your first `.proto` file with message types for your entities.
- Run `protoc --go_out=.` and inspect the generated Go structs.

---

**Day 2 — gRPC Services**

- Define service methods in proto: `rpc CreateUser(CreateUserRequest) returns (UserResponse)`.
- Generate gRPC server and client code using `protoc-gen-go-grpc`.
- Implement the gRPC server interface in Go.
- Test with `grpcurl`: `grpcurl -d '{"name": "Alice"}' localhost:50051 users.UserService/CreateUser`.
- Define proto files for all your core entities and services.

---

**Day 3 — gRPC-Gateway: REST from Proto**

- Add `google.api.http` annotations to your proto files.
- Install `protoc-gen-grpc-gateway` and generate gateway code.
- Run both a gRPC server on port 50051 and an HTTP gateway on port 8080 simultaneously.
- Generate an OpenAPI spec from proto using `protoc-gen-openapiv2`.
- Your existing REST routes should now be served through the gateway.

---

**Day 4 — Generated TypeScript Clients**

- Use `buf generate` with a TypeScript plugin.
- Generate a TypeScript client from your proto files.
- Use the generated client in Next.js — no manual `fetch`, no URL strings, types guaranteed.
- Replace one manual `fetch` call with the generated TypeScript client.

---

**Day 5 — Practice: Full Proto-First API**

All API communication should now go through proto-defined contracts:
- `.proto` files define all messages and services
- Go gRPC server implements the services
- gRPC-Gateway serves REST endpoints
- TypeScript client is generated, not handwritten

Run the app end-to-end: frontend → gateway → gRPC server → database.

---

### Week 10 — Fix the Frontend: React Query

**Goal:** Replace manual fetching with React Query — caching, synchronization, and optimistic updates.

---

**Day 1 — React Query Fundamentals**

- Install with `npm install @tanstack/react-query`.
- Set up `QueryClient` and `QueryClientProvider`.
- Use `useQuery(queryKey, fetchFn)` for automatic caching and background refetching.
- Learn query states: `isLoading`, `isError`, `data`.
- Replace your list page's `fetch` and `useEffect` with `useQuery`.

---

**Day 2 — Mutations and Cache Invalidation**

- Use `useMutation` for create, update, and delete operations.
- Call `queryClient.invalidateQueries` to refresh stale data after a mutation.
- Use `onSuccess` and `onError` callbacks.
- Replace your create, edit, and delete operations with `useMutation`.

---

**Day 3 — Advanced Patterns**

- Implement optimistic updates — update the UI before the server confirms.
- Use prefetching to load data before navigation.
- Use dependent queries with the `enabled` flag on `useQuery`.
- Paginate with `useInfiniteQuery`.
- Add an optimistic update to your delete operation.

---

**Day 4 — Generics in Go**

- Read [When to Use Generics — go.dev](https://go.dev/blog/when-generics).
- Read and code through [Generics](https://gobyexample.com/generics) and [Range over Iterators](https://gobyexample.com/range-over-iterators).
- Exercise: Write a generic `Paginate[T any](items []T, page, pageSize int) []T` function. Write a generic `Map[T, U any](items []T, fn func(T) U) []U` function.

> Only reach for generics when you find yourself writing identical code multiple times with different types. Interfaces solve most polymorphism needs; generics solve the container and utility function cases.

---

**Day 5 — Practice: Full React Query Frontend**

All data fetching in your frontend should now use React Query:
- No manual loading state booleans
- No `useEffect` for fetching
- Mutations invalidate the correct caches
- At least one optimistic update implemented

Notice how much boilerplate disappeared.

---

### Week 11 — Docker and Containerization

**Goal:** Package your entire stack into Docker containers and make it deploy-ready.

---

**Day 1 — Docker Fundamentals**

- Read [Docker — Getting Started](https://docs.docker.com/get-started/).
- Write a `Dockerfile` for your Go service using a multi-stage build:
  - Stage 1: `FROM golang:1.24-alpine AS builder`
  - Stage 2: `FROM alpine:latest` — copy only the binary
- Run `docker build -t my-app .` and `docker run -p 8080:8080 my-app`.
- Confirm your Go server works inside Docker.

---

**Day 2 — Multi-Stage Builds and Best Practices**

- Understand why the build image and the runtime image should be different.
- Create a `.dockerignore` to exclude `vendor/` and test files.
- Add a non-root user in your container for security.
- Add a health check: `HEALTHCHECK CMD wget -q -O- http://localhost:8080/health`.
- Write a Dockerfile for your Next.js frontend.

---

**Day 3 — Docker Compose**

- Write a `docker-compose.yml` with:
  - `go-api` service
  - `frontend` service
  - `postgres` service with a named volume
  - `adminer` for database inspection
- Understand service networking: containers communicate via service name, not localhost.
- Manage environment variables with a `.env` file and `env_file:` in Compose.
- Run `docker compose up` — your entire stack starts with one command.

---

**Day 4 — Migrations in Docker and Environment Configuration**

- Add golang-migrate as a separate `migrate` service that runs before the API starts.
- Use `depends_on` with `healthcheck` to control startup order.
- Never hardcode credentials in Dockerfiles.
- Follow logs with `docker compose logs -f`.
- Verify that `docker compose up --build` runs migrations and then starts services cleanly.

---

**Day 5 — Practice: Dockerize Everything**

Your stack must run completely with:

```bash
docker compose up --build
# Visit localhost:3000 — full app working
```

Include: Go API, PostgreSQL, Next.js frontend, and migrations. Confirm no locally installed dependencies are required except Docker.

---

### Week 12 — Testing, Polish, and 3-Month Capstone

**Goal:** Write a real test suite. Build something you are proud to demo.

---

**Day 1 — Integration Testing**

- Use [dockertest](https://github.com/ory/dockertest) to spin up a real PostgreSQL instance inside your tests.
- Test your repository layer against a real database, not mocks.
- Write a test helper: `setupTestDB(t *testing.T) *sql.DB`.
- Use `t.Cleanup` for teardown.
- Write integration tests for all your sqlc repositories.

> This is why we test against real databases. Mocked tests pass but production migrations fail. Test against what actually runs in production.

---

**Day 2 — Handler and Service Tests**

- Use `net/http/httptest` with `httptest.NewRecorder()` and `httptest.NewServer()`.
- Test HTTP handlers end-to-end without starting a real server.
- Write table-driven tests for your service layer.
- Test all HTTP handlers — happy path and error cases.

---

**Day 3 — Capstone Project Kick-off**

Choose your capstone project or continue with your existing app:
- Option A: Marketplace — sellers, buyers, products, orders
- Option B: Booking App — users, services, bookings, availability
- Option C: Task Platform — users, projects, tasks, assignments

Define your entities, API endpoints, proto contracts, and database schema. Draw the full request flow from frontend to gateway to service to database.

---

**Day 4 — Capstone Development**

Build out remaining features:
- Full CRUD for all entities
- Authentication (check a request header for now — real auth comes in Month 5)
- At least one business logic feature such as calculating an order total or checking availability

Run the full test suite: `go test ./... -v`.

---

**Day 5 — Demo Day: 3-Month Checkpoint**

Demo your project:
1. `docker compose up` — starts from nothing
2. Show the working frontend
3. Show a proto file and explain: "this is the contract"
4. Show sqlc queries and explain: "this is type-safe SQL"
5. Run the test suite

Retrospective: What do you wish was easier? What questions do you still have? These point directly to Month 4–6 content.

---

# Part 2: 6-Month Track (Weeks 13–24)

**Goal by end of Month 6:** Design and deploy a distributed system — multiple microservices, gRPC, API gateway, real payments and SMS, observability, and production deployment.

---

## Month 4 — Microservices and gRPC

---

### Week 13 — Service Decomposition

**Goal:** Break the monolith. Feel why service boundaries matter.

---

**Day 1 — The Monolith Problem**

- Read [Keep the Monolith, Split the Workload — incident.io](https://incident.io/blog/monolith) — a real-world perspective on when to split.
- Study Domain-Driven Design basics: bounded contexts, aggregates, and ubiquitous language.
- Review your monolith and identify 2–3 bounded contexts, for example User Management, Ordering, and Notifications.
- Draw a context map — which domain owns which data?

---

**Day 2 — Identifying Service Boundaries**

Rules for good service boundaries:
1. Each service owns its own data — no shared database tables
2. Services communicate via defined interfaces (gRPC or events), never via direct DB joins
3. Each service can be deployed independently

Find the cross-domain dependencies in your monolith. Propose a decomposition: name your services and define what each one owns.

---

**Day 3 — Extract the First Service**

- Create a new Go module at `services/user-svc/`.
- Move User domain code: proto, service, repository, and DB schema.
- Update the main monolith to call the User service over gRPC instead of accessing the DB directly.
- Verify the full flow still works: frontend → monolith → user-svc → DB.

---

**Day 4 — Extract the Second Service**

- Extract a second domain such as orders, bookings, or notifications.
- When Service A needs data from Service B, make a deliberate choice:
  - Option 1: gRPC call at request time
  - Option 2: Denormalize or cache data in Service A
- Document your decision and the reason for it.

---

**Day 5 — Practice: Two-Service Architecture**

Your system should now have:
- Service 1: for example, User Service running as a gRPC server
- Service 2: for example, Core Domain Service that calls Service 1 over gRPC
- Both running in Docker Compose
- Frontend still working end-to-end

Run all tests and confirm nothing broke.

---

### Week 14 — gRPC Deep Dive

**Goal:** Go beyond basic unary calls — streaming, error handling, and interceptors.

---

**Day 1 — gRPC Streaming**

- Read [gRPC core concepts — streaming types](https://grpc.io/docs/what-is-grpc/core-concepts/).
- Implement server-side streaming: `rpc ListUsers(Filter) returns (stream UserResponse)`.
- Implement client-side streaming: `rpc BulkCreate(stream CreateUserRequest) returns (Summary)`.
- Understand bidirectional streaming: `rpc Chat(stream Message) returns (stream Message)`.
- Implement server-side streaming for a list endpoint with real-time updates.

---

**Day 2 — gRPC Error Handling**

- Use gRPC status codes: `codes.NotFound`, `codes.InvalidArgument`, `codes.Internal`.
- Create rich errors: `status.New(codes.NotFound, "user not found").Err()`.
- Map gRPC errors to HTTP status codes in gRPC-Gateway.
- Build a custom error interceptor for consistent error wrapping.
- Refactor all error returns in your gRPC services to use proper codes.

---

**Day 3 — Interceptors**

- Build a unary interceptor using `grpc.UnaryInterceptor`.
- Build a stream interceptor using `grpc.StreamInterceptor`.
- Implement a request logger interceptor and a panic recovery interceptor.
- Reference [go-grpc-middleware](https://github.com/grpc-ecosystem/go-grpc-middleware) for chaining multiple interceptors.
- Add logging and panic recovery interceptors to all your gRPC servers.

---

**Day 4 — gRPC Metadata and Context**

- Send metadata using `metadata.NewOutgoingContext`.
- Read metadata using `metadata.FromIncomingContext`.
- Propagate request IDs for distributed tracing.
- Set deadlines and timeouts across service calls.
- Propagate a `request-id` header from the HTTP gateway through all downstream gRPC calls.

---

**Day 5 — Practice: Gophercises**

- Work through [Gophercises #13 — Quiet HN](https://gophercises.com/) for concurrency practice.
- Solve it first with goroutines and channels, then refactor using what you have learned about gRPC.
- Review [Gophercises #16 — Twitter Contest CLI](https://gophercises.com/) and focus on `sync` patterns.

---

### Week 15 — Service Resilience and Communication Patterns

**Goal:** Build services that fail gracefully — timeouts, retries, and circuit breakers.

---

**Day 1 — Deadlines and Timeouts**

- Use context deadlines in gRPC: `ctx, cancel := context.WithTimeout(ctx, 5*time.Second)`.
- Understand how deadlines propagate downstream automatically.
- Handle `context.DeadlineExceeded` errors correctly.
- Add a 3-second deadline to every inter-service gRPC call in your system.

---

**Day 2 — Retries and Backoff**

- Configure a gRPC retry policy in `grpc.Dial` service config.
- Implement exponential backoff: `time.Sleep(baseDelay * 2^attempt)`.
- Know which errors to retry: `codes.Unavailable` and `codes.DeadlineExceeded`. Do not retry `codes.InvalidArgument`.
- Add retry with exponential backoff to your User Service client.

---

**Day 3 — Circuit Breaker Pattern**

- Understand the circuit breaker state machine: closed → open → half-open.
- Use [sony/gobreaker](https://github.com/sony/gobreaker) as a simple circuit breaker in Go.
- Wrap your gRPC client calls in a circuit breaker.
- Simulate: stop Service A and confirm that Service B degrades gracefully instead of hanging.

---

**Day 4 — Health Checks**

- Read the [gRPC Health Checking Protocol](https://github.com/grpc/grpc/blob/master/doc/health-checking.md).
- Implement `grpc_health_v1.HealthServer` in your services.
- Add Docker Compose `healthcheck` using `grpc-health-probe`.
- Ensure Docker Compose only starts dependent services after upstream health checks pass.

---

**Day 5 — Practice: Three-Service System**

Add a third service such as a Notification Service or Analytics Service. Your chain is now Service A → Service B → Service C.

All services must have: timeouts, retries, health checks, and circuit breakers.

Chaos test: stop Service C. Does Service A still respond in a degraded state or does it crash?

---

## Month 5 — Gateway, Auth, and Real Integrations

---

### Week 16 — API Gateway with jsonproxy

**Goal:** Single entry point for all services — routing, auth injection, and rate limiting.

---

**Day 1 — Why a Gateway?**

- Understand the problems without a gateway: clients need to know every service address, CORS must be configured per service, and auth must be validated everywhere.
- Study [jsonproxy](https://github.com/akshayjshah/jsonproxy) — a lightweight JSON proxy for gRPC services.
- Read about [Envoy](https://www.envoyproxy.io/) to understand the broader landscape.
- Draw a before-and-after architecture diagram: client calling N services directly versus client calling one gateway.

---

**Day 2 — jsonproxy Setup**

- Write jsonproxy configuration with service routes and upstream addresses.
- Configure routes: `/api/users/*` → `user-svc:50051` and `/api/orders/*` → `order-svc:50052`.
- Add a `gateway` service to Docker Compose on port 80.
- All frontend API calls should now go to `localhost/api/...` through a single port.

---

**Day 3 — Auth Injection at the Gateway**

- Add gateway middleware to validate JWT tokens from the `Authorization` header.
- Extract user ID and role from token claims.
- Inject them as gRPC metadata headers: `x-user-id` and `x-user-role`.
- Services trust these headers because they can only come from the gateway.
- Implement auth injection — individual services no longer validate JWTs themselves.

---

**Day 4 — Rate Limiting and CORS at the Gateway**

- Implement token bucket rate limiting per client IP.
- Move CORS headers to the gateway and remove them from individual services.
- Generate and propagate request IDs at the gateway.
- Set a rate limit of 100 requests per minute per IP.

---

**Day 5 — Practice: Gateway Integration**

Your system should now have:
- Gateway on port 80 as the single entry point
- All services behind the gateway and not exposed externally
- Auth validated once at the gateway and propagated via metadata
- Frontend connecting only to the gateway

Test: an unauthenticated request returns 401. A request with a valid token succeeds.

---

### Week 17 — Firebase JWT Authentication

**Goal:** Production-grade auth — token verification, role-based access, and frontend integration.

---

**Day 1 — JWT Fundamentals**

- Study JWT structure: header, payload, and signature.
- Understand claims: `sub` (user ID), `exp` (expiry), `iat` (issued at), and custom claims.
- Set up Firebase Auth: create a project and enable sign-in methods.
- Add the Firebase Admin SDK: `firebase.google.com/go/v4`.
- Write a token verifier: `VerifyToken(ctx, token) (*auth.Token, error)`.

---

**Day 2 — Auth Middleware in Go**

- Extract the token from the `Authorization: Bearer <token>` header.
- Verify it with the Firebase Admin SDK.
- Store verified claims in `context.Context`.
- Write a helper: `UserIDFromContext(ctx context.Context) (string, error)`.
- Add auth middleware to your gateway.

---

**Day 3 — Role-Based Access Control**

- Set custom claims in Firebase: for example `admin: true` using the Admin SDK.
- Write RBAC middleware that checks the `x-user-role` header injected by the gateway.
- Protect routes: only admins can delete, only owners can update.
- Implement: `GET /admin/users` accessible only with the admin role.

---

**Day 4 — Frontend Firebase Auth**

- Install Firebase: `npm install firebase`.
- Use `signInWithEmailAndPassword` and `createUserWithEmailAndPassword`.
- Get a JWT for API calls: `auth.currentUser.getIdToken()`.
- Add an Axios or fetch interceptor to automatically attach the token to all requests.
- Add login and register pages to your Next.js frontend.

---

**Day 5 — Practice: Authenticated Full Stack**

The full auth flow should work end-to-end:
1. Register → Firebase creates the user
2. Login → receive a JWT
3. Frontend attaches JWT to all API calls
4. Gateway validates JWT and injects user ID
5. Services read user ID from metadata, never from the request body

Test: unauthenticated request returns 401. Wrong role returns 403.

---

### Week 18 — Payment Integration: Stripe and Idempotency

**Goal:** Real money movement — understand idempotency, webhooks, and payment state machines.

---

**Day 1 — Stripe Overview and Go SDK**

- Study the Stripe payment flow: PaymentIntent → confirm → webhook → fulfill.
- Install the Stripe Go SDK: `go get github.com/stripe/stripe-go/v76`.
- Create a PaymentIntent using `stripe.PaymentIntentNew(params)`.
- Use test mode with the test card `4242 4242 4242 4242`.
- Create a `/payments/create-intent` endpoint that returns a `client_secret`.

---

**Day 2 — Idempotency**

- Understand idempotency: the same request sent multiple times produces the same result with no double charges.
- Use Stripe idempotency keys per request.
- Store the idempotency key and result in the database. If the key already exists, return the stored result.
- Generate keys: `idempotencyKey = fmt.Sprintf("%s-%s", userID, orderID)`.
- Make your payment creation endpoint idempotent. Retry it 3 times and verify only one charge is created.

---

**Day 3 — Webhooks**

- Stripe sends events to your server: `payment_intent.succeeded`, `payment_intent.payment_failed`.
- Create a webhook endpoint: `POST /webhooks/stripe`.
- Verify the webhook signature: `webhook.ConstructEvent(payload, header, secret)`.
- Process events: update order status when payment succeeds.
- Use the [Stripe CLI](https://stripe.com/docs/stripe-cli) to forward webhook events to localhost for local testing.

---

**Day 4 — Payment State Machine**

- Define order states: `pending` → `payment_processing` → `paid` → `fulfilled` (or `failed`).
- Implement state transitions in your Order service.
- Only allow valid transitions — for example, you cannot go from `pending` to `fulfilled` directly.
- Persist state changes in the database with timestamps.
- Draw the state machine diagram first, then implement it.

---

**Day 5 — Practice: End-to-End Payment Flow**

The working checkout flow:
1. User creates order → status: `pending`
2. Frontend shows the Stripe payment form using Stripe Elements
3. Payment confirmed → Stripe fires webhook
4. Backend receives webhook → updates order to `paid`
5. User sees "Payment Successful" on the frontend

Test with both success and failure test cards.

---

### Week 19 — SMS Integration and Async Patterns

**Goal:** Add notifications. Understand async — fire and forget, job queues, and retries.

---

**Day 1 — SMS with Twilio**

- Install the Twilio SDK: `go get github.com/twilio/twilio-go`.
- Send SMS using `messagesClient.Create(params)` with To, From, and Body fields.
- Use Twilio test credentials so no real SMS is sent during development.
- Build `NotificationService.SendSMS(to, message string) error`.

---

**Day 2 — Sync vs Async Decision**

- Problem: if payment succeeds but SMS fails, is the order failed?
- Answer: SMS is a side effect and should be async. Do not block the payment flow on it.
- Pattern 1: goroutine fire-and-forget using `go sendSMS(...)` — simplest approach, no retry.
- Pattern 2: channel-based in-memory job queue.
- Implement fire-and-forget SMS sending after payment is confirmed.

---

**Day 3 — Background Workers and Retry**

- Create a persistent job queue in PostgreSQL with a `jobs` table containing columns for `id`, `type`, `payload`, `status`, `attempts`, and `next_retry_at`.
- Build a worker that polls the `jobs` table every 5 seconds and processes pending jobs.
- On failure: increment `attempts` and set `next_retry_at = now + (2^attempts * 30s)`.
- After 5 failures: mark the job as `failed` (dead letter).
- Replace fire-and-forget with the DB-backed job queue.

---

**Day 4 — Outbox Pattern**

- Problem: saving an order and enqueuing a notification happen in two different systems. What if one fails?
- Solution — outbox pattern: write both in the same DB transaction, then a separate worker publishes the event.
- Add an `outbox_events` table and write to it in the same transaction as the order.
- Build an outbox worker that polls the table, sends events, and marks them as processed.
- Implement: when an order transitions to `paid`, write to the outbox. The outbox worker sends the SMS.

---

**Day 5 — Practice: Full Notification System**

The full flow:
1. Payment webhook received → order updated to `paid` in one transaction that also writes an outbox event
2. Outbox worker picks up the event → sends SMS to user
3. SMS send fails → retry 3 times with exponential backoff
4. After 5 failures → mark as dead letter and alert admin

Test: revoke Twilio credentials mid-flow. Verify the order still succeeds and SMS delivery retries.

---

## Month 6 — Observability, Production, and Final Project

---

### Week 20 — Event-Driven Architecture

**Goal:** Build services that react to events instead of calling each other directly.

---

**Day 1 — Events, Commands, and Queries**

- Commands: "do this" — imperative, synchronous, for example `CreateOrder`.
- Events: "this happened" — past tense, async, for example `OrderPlaced`.
- Queries: "tell me this" — read-only, no side effects, for example `GetOrder`.
- Listen: [Event-Driven Architecture in Golang — GoTime ep 297](https://changelog.com/gotime/297).
- Map all your system's operations into Commands, Events, and Queries.

---

**Day 2 — In-Process Event Bus**

Build a simple pub/sub system in Go:

```go
type EventBus struct {
    subscribers map[string][]func(Event)
    mu          sync.RWMutex
}
```

Implement `Subscribe(eventType string, handler func(Event))` and `Publish(event Event)`.

Wire up: an `OrderPaid` event triggers `SendConfirmationEmail`, `SendSMS`, and `UpdateInventory`.

---

**Day 3 — Event Schemas with Protobuf**

- Define events in `.proto` files the same way you define API contracts.
- Serialize events to protobuf bytes for storage and transmission.
- Understand event versioning: adding fields is safe, removing fields is not.
- Define proto messages for all your domain events.

---

**Day 4 — Event Sourcing Concepts**

- Event sourcing: store what happened, not the current state.
- Projection: rebuild current state by replaying events.
- Implement a simple event store: `INSERT INTO events (aggregate_id, type, payload, version)`.
- Rebuild order state by replaying `OrderCreated` → `OrderPaid` → `OrderFulfilled`.
- Implement event sourcing for your Order entity alongside the regular state table.

---

**Day 5 — Practice: Event-Driven Refactor**

Refactor one cross-service communication from a gRPC call to an event:
- Before: Payment Service calls Notification Service via gRPC
- After: Payment Service emits a `PaymentConfirmed` event, Notification Service subscribes

Verify: if Notification Service is down, Payment Service continues operating normally.

---

### Week 21 — Observability

**Goal:** See what is happening in your distributed system — logs, metrics, and traces.

---

**Day 1 — Structured Logging**

- Use `log/slog`, Go 1.21's built-in structured logging package.
- Use JSON format for production: `slog.New(slog.NewJSONHandler(os.Stdout, nil))`.
- Use log levels: `DEBUG`, `INFO`, `WARN`, `ERROR`.
- Add request context to every log line: `logger.With("request_id", reqID, "user_id", userID)`.
- Every service should log every request with method, path, status, latency, user_id, and request_id.

---

**Day 2 — Metrics with Prometheus**

- Install: `go get github.com/prometheus/client_golang`.
- Define a counter: `requests_total` with labels for method, path, and status.
- Define a histogram: `request_duration_seconds` with labels for method and path.
- Define a gauge: `active_connections`.
- Expose a `/metrics` endpoint for Prometheus to scrape.
- Add metrics to all your services and run Prometheus in Docker Compose.

---

**Day 3 — Distributed Tracing**

- Understand why tracing matters: when a request spans 3 services, tracing tells you which one was slow.
- Read the [OpenTelemetry Go SDK docs](https://opentelemetry.io/docs/instrumentation/go/).
- Create spans with parent/child relationships and span attributes.
- Propagate trace context via gRPC metadata and HTTP headers.
- Trace one complete request through: Gateway → Service A → Service B → DB.

---

**Day 4 — Health Checks and Dashboards**

- Add a health check endpoint: `GET /healthz` returns `{"status": "ok", "db": "ok"}`.
- Understand the difference between readiness and liveness probes.
- Add Grafana to Docker Compose to visualize Prometheus metrics.
- Build a dashboard showing requests per second, error rate, and P99 latency per service.

---

**Day 5 — Practice: Observable System**

Your system should now have:
- Structured JSON logs visible in `docker compose logs`
- Prometheus metrics at `localhost:9090`
- Grafana dashboard at `localhost:3001`
- At least one trace visible end-to-end

Simulate a slow database query. Find it using tracing.

---

### Week 22 — Production Deployment

**Goal:** Deploy your system to a production-like environment with security, CI/CD, and zero-downtime deploys.

---

**Day 1 — Production Docker Compose**

- Create a `docker-compose.prod.yml` with production overrides separate from your dev compose file.
- Production settings: no volume mounts, resource limits, restart policies.
- Manage secrets using Docker secrets or environment-specific `.env` files.
- Read chapters 1–3 of [12 Factor App with Docker and Go](https://leanpub.com/12fa-docker-golang).
- Create a production Compose config for your system.

---

**Day 2 — CI/CD with GitHub Actions**

Create `.github/workflows/ci.yml` that runs on every push:
- `go vet ./...`
- `go test ./... -race`
- `docker build` to verify the image builds

Create `.github/workflows/deploy.yml` with a manual trigger that:
- Builds and pushes a Docker image to a registry
- SSHs to a server and runs `docker compose pull && docker compose up -d`

Set up CI for your repository so every push runs tests automatically.

---

**Day 3 — Database Migrations in Production**

- Run migrations before deploying new application code.
- Understand backwards-compatible migrations: adding columns is safe, renaming columns is dangerous.
- Zero-downtime column changes: add with `NOT NULL DEFAULT`, backfill data, then remove the default — three separate steps.
- Use golang-migrate: `migrate -database $DB_URL -path ./migrations up`.
- Write one migration that is safe to run while the old version is still serving traffic.

---

**Day 4 — Security Hardening**

- Use TLS everywhere: HTTPS in production, TLS between services.
- Note that sqlc already prevents SQL injection because it uses parameterized queries.
- Add rate limiting at the gateway to protect against brute force.
- Audit dependencies: `go list -json -m all | nancy sleuth`.
- Run containers as a non-root user: `USER nonroot:nonroot` in your Dockerfile.
- Perform a security checklist audit of your entire system.

---

**Day 5 — Practice: Deployment Simulation**

Simulate a production deployment:
1. Treat a separate Docker network as "production"
2. Run `docker compose -f docker-compose.prod.yml up -d`
3. Run database migrations
4. Deploy a new version without downtime using a rolling restart
5. Verify health checks pass
6. Roll back to the previous version

---

### Weeks 23–24 — Final Project

**Goal:** Build a complete, production-grade system from scratch using everything you have learned.

---

### Week 23 — Final Project Sprint 1: Build

Choose one project:

**Option 1: Marketplace Platform** (Etsy-style)
- Services: `user-svc`, `product-svc`, `order-svc`, `notification-svc`
- Features: seller registration, product listings, buyer checkout, commission calculation, SMS order confirmation

**Option 2: Field Service App**
- Services: `user-svc`, `job-svc`, `dispatch-svc`, `billing-svc`
- Features: job booking, technician assignment, job status tracking, invoice generation, SMS reminders

**Option 3: SaaS Boilerplate**
- Services: `auth-svc`, `org-svc`, `billing-svc`, `webhook-svc`
- Features: org creation, team invitations, Stripe subscription billing, usage metering, outgoing webhooks

---

**All projects must include:**

| Requirement | Implemented? |
|-------------|-------------|
| 3+ microservices | No |
| Proto-first API design | No |
| sqlc for all DB queries | No |
| jsonproxy API gateway | No |
| Firebase JWT auth | No |
| Stripe payment integration | No |
| SMS notifications (async) | No |
| Docker Compose deployment | No |
| Structured logging | No |
| Prometheus metrics | No |
| Integration tests | No |
| Idempotent payment endpoints | No |

---

**Day 1–4 (8h total): Core Implementation**

- Day 1: Service scaffolding, proto definitions, database schemas
- Day 2: Core business logic and gRPC implementations
- Day 3: Gateway config and auth integration
- Day 4: Payments, SMS, and async jobs

**Day 5 (2h): Testing and Polish**

- Write integration tests for all critical paths.
- Review: does each service own its data? Are service boundaries clean?

---

### Week 24 — Final Project Sprint 2: Ship and Demo

---

**Day 1 — Frontend Integration**

- Connect the Next.js frontend to your gateway.
- All pages use React Query and generated TypeScript clients.
- Auth flow working: login → JWT → all API calls authenticated.

---

**Day 2 — Observability and Production Config**

- All services emit structured JSON logs.
- Prometheus metrics and Grafana dashboard are running.
- Production Docker Compose config is in place.
- `docker compose up` starts the entire system cleanly.

---

**Day 3 — Final Testing**

- End-to-end test: register → authenticate → complete the core flow → payment → SMS confirmation.
- Load test: 50 concurrent users — does the system hold?
- Error paths: what happens when payment fails? When the database is down?

---

**Day 4 — Demo Preparation**

Prepare a 15-minute demo covering:
1. Live app walkthrough of the golden path
2. A `.proto` file — explain contract-first design
3. A `sqlc` query file — explain type-safe SQL
4. The `docker-compose.yml` — explain infrastructure as code
5. One Grafana dashboard — explain observability
6. A live run of the test suite

---

**Day 5 — Demo Day: 6-Month Graduation**

Present your project to the cohort.

Final retrospective:
- Which architecture decision are you most confident about?
- What would you do differently?
- What are you reading or building next?

---

## Appendix A — Weekly Resource Reference

| Week | Primary Resources |
|------|-------------------|
| 1–2 | [gobyexample.com](https://gobyexample.com/) · [golangbot.com/learn-golang-series](https://golangbot.com/learn-golang-series/) |
| 3 | [go.dev/blog/pipelines](https://go.dev/blog/pipelines) · [Effective Go — Concurrency](https://go.dev/doc/effective_go#concurrency) |
| 4 | [Learn Go With Tests](https://quii.gitbook.io/learn-go-with-tests/) · [gobyexample.com/testing-and-benchmarking](https://gobyexample.com/testing-and-benchmarking) |
| 5–7 | [Let's Go! by Alex Edwards](https://lets-go.alexedwards.net/) · [GORM docs](https://gorm.io/docs/) · [sqlc docs](https://docs.sqlc.dev/) |
| 8–10 | [React Query docs](https://tanstack.com/query/latest) · [Next.js docs](https://nextjs.org/docs) |
| 9 | [buf.build docs](https://buf.build/docs/) · [gRPC-Gateway](https://grpc-ecosystem.github.io/grpc-gateway/) |
| 11 | [Docker docs](https://docs.docker.com/) · [12 Factor App](https://12factor.net/) |
| 13–15 | [Domain-Driven Design with Golang](https://www.packtpub.com/product/domain-driven-design-with-golang/9781804611358) · [gopodcast.dev/episodes/001](https://gopodcast.dev/episodes/001-error-handling-in-go) |
| 14 | [Building Production-Ready Services with gRPC and Go — bytesizego](https://www.bytesizego.com/courses) |
| 18 | [Stripe Go SDK docs](https://stripe.com/docs/api?lang=go) |
| 20 | [Event-Driven Architecture in Golang — GoTime 297](https://changelog.com/gotime/297) |
| 21 | [Foundations of Go Performance — GoTime 304](https://changelog.com/gotime/304) · [OpenTelemetry Go](https://opentelemetry.io/docs/instrumentation/go/) |

---

## Appendix B — Gophercises Mapping

| Exercise | When to do it | Concepts reinforced |
|----------|--------------|---------------------|
| #1 Quiz Game | Week 3 | goroutines, channels, timeouts, flags |
| #2 URL Shortener | Week 5 | http.Handler, maps, YAML |
| #4 HTML Link Parser | Week 4 | io.Reader, recursion, parsing |
| #7 CLI Task Manager | Week 2 | CLIs, structs, file I/O |
| #8 Phone Normalizer | Week 6 | SQL, regexp, testing |
| #9 Deck of Cards | Week 2 | testing, iota, sorting |
| #11 Blackjack AI | Week 2–3 | interfaces, simulation |
| #13 Quiet HN | Week 3 | concurrency, channels, caching |
| #14 Recover Middleware | Week 3 | panic, recover, defer, middleware |
| #17 Secrets CLI | Week 17 | crypto, io, interfaces |

---

## Appendix C — Go by Example Topic Coverage Map

| Topic | Week |
|-------|------|
| Hello World, Values, Variables, Constants | Week 1 |
| For, If/Else, Switch | Week 1 |
| Arrays, Slices, Maps, Range | Week 1 |
| Functions, Multiple Return, Variadic | Week 1 |
| Closures, Recursion | Week 2 |
| Pointers, Structs, Methods, Struct Embedding | Week 2 |
| Interfaces, Enums | Week 2 |
| Strings and Runes, String Functions, String Formatting | Week 2 |
| Regular Expressions | Week 2 |
| Errors, Custom Errors, Panic, Defer, Recover | Week 2 |
| Goroutines, Channels, Channel Buffering | Week 3 |
| Channel Sync, Directions, Select, Timeouts, Non-Blocking | Week 3 |
| Closing Channels, Range over Channels | Week 3 |
| Timers, Tickers, Worker Pools | Week 3 |
| WaitGroups, Rate Limiting, Atomic Counters, Mutexes | Week 3 |
| Stateful Goroutines | Week 3 |
| Sorting, Sorting by Functions | Week 4 |
| JSON, Time, URL Parsing | Week 4 |
| Reading/Writing Files, File Paths, Directories | Week 4 |
| Command-Line Args, Flags, Subcommands, Env Vars | Week 4 |
| Logging, HTTP Client, HTTP Server, Context | Week 4 |
| Testing and Benchmarking | Week 4 |
| Generics, Range over Iterators | Week 10 |
| Text Templates | Week 11 |
| SHA256, Base64 Encoding | Week 17 |
| TCP Server | Week 14 |
| Spawning Processes, Exec'ing Processes, Signals, Exit | Week 22 |
| Embed Directive | Week 22 |

---

## Appendix D — Go Version Notes (2025–2026)

Based on [bytesizego.com — Learning Golang 2026](https://www.bytesizego.com/blog/learning-golang-2026):

| Version | Key Changes | When relevant |
|---------|------------|--------------|
| Go 1.24 (Feb 2025) | Generic type aliases, Swiss Table maps, FIPS 140-3 compliance | Week 10 |
| Go 1.25 (Aug 2025) | Experimental GC, `encoding/json/v2` package | Week 4, Week 21 |
| Go 1.26 (Feb 2026) | Green Tea GC default, 30% cgo overhead reduction, `crypto/hpke` | Week 22 |

Use Go 1.24 or later for this curriculum. The `encoding/json/v2` package in Go 1.25 improves JSON handling significantly — read the migration guide once it stabilizes.

---

## Appendix E — AI Policy

Following the program's AI policy:

- Learn fundamentals first — complete Weeks 1–4 without AI assistance on exercises.
- Explain any AI-assisted code — if AI generates a function, you must be able to explain every line.
- Use AI for debugging, not design — stuck on a compile error is fine. Designing your service architecture is not.
- Submit AI usage logs — track which exercises used AI help and which did not.

---

*This curriculum is built around the Go Academy Fullstack Engineering Internship Program architecture ladder, the complete [Go by Example](https://gobyexample.com/) topic list (85 topics), and the 2026 learning resource guide from [bytesizego.com](https://www.bytesizego.com/blog/learning-golang-2026).*

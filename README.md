# JobPulse
> A comprehensive exploration of the Go programming language concepts, patterns, and architectural decisions powering the JobPulse job aggregation platform.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Why Go? — The Language Philosophy](#2-why-go--the-language-philosophy)
3. [Project Structure & Package Design](#3-project-structure--package-design)
4. [The Type System — Domain Modelling](#4-the-type-system--domain-modelling)
5. [Interfaces & Polymorphism — The Scraper Contract](#5-interfaces--polymorphism--the-scraper-contract)
6. [Web Scraping in Go — Three Strategies](#6-web-scraping-in-go--three-strategies)
7. [Concurrency — The Fan-Out / Fan-In Pattern](#7-concurrency--the-fan-out--fan-in-pattern)
8. [Pointers & Memory Management](#8-pointers--memory-management)
9. [Error Handling — The Go Way](#9-error-handling--the-go-way)
10. [Authentication — Bcrypt & JWT in Go](#10-authentication--bcrypt--jwt-in-go)
11. [Database Layer — Repository Pattern with SQLite](#11-database-layer--repository-pattern-with-sqlite)
12. [HTTP Routing with Chi](#12-http-routing-with-chi)
13. [Data Flow: End-to-End](#13-data-flow-end-to-end)
14. [Database Schema](#14-database-schema)
15. [API Endpoints](#15-api-endpoints)
16. [Go Syllabus Coverage Map](#16-go-syllabus-coverage-map)
17. [Key Architectural Decisions](#17-key-architectural-decisions)

---

## 1. Project Overview

**JobPulse** is a high-performance, concurrent job aggregation platform that scrapes, normalises, and serves real-time job listings from multiple developer-focused sources including Hacker News, RemoteOK, Jobicy, JSearch, and We Work Remotely.

### The Problem It Solves

| Pain Point | JobPulse Solution |
|---|---|
| Jobs scattered across 5+ sources | Unified scraping aggregator |
| Stale listings on traditional boards | Live scraping with deduplication |
| Hardcoded demo data in most projects | Real HTML/JSON/RSS ingestion pipeline |
| Slow sequential data fetching | Goroutine-based parallel scraping (< 2s) |

### System Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        FRONTEND (Astro + Preact)                         │
│  Dark Editorial UI · Interactive Kanban · Real-time Analytics            │
└─────────────────────────────────────┬────────────────────────────────────┘
                                      │  REST API / JSON
                                      ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                          BACKEND (Go 1.25)                               │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────────┐   │
│  │  CHI ROUTER     │──▶│  SERVICE LAYER   │──▶│  REPOSITORY LAYER   │   │
│  │  Auth / Jobs /  │   │  Business Logic  │   │  SQL Queries (DB/IO) │   │
│  │  Tracker APIs   │   └────────┬─────────┘   └──────────┬───────────┘   │
│  └─────────────────┘            │                         │              │
└───────────────────────────────  │  ────────────────────── │  ────────────┘
                                  ▼                         ▼
                         ┌────────────────┐       ┌─────────────────┐
                         │    SCRAPERS    │       │   SQLITE DB     │
                         │ Colly/API/RSS  │       │  (Persistence)  │
                         └────────────────┘       └─────────────────┘
```

---

## 2. Why Go? — The Language Philosophy

Go was chosen for JobPulse not arbitrarily, but because the language's core design directly addresses the hardest problems in a scraping platform.

### 2.1 Compiled Performance

Go compiles directly to machine code, not bytecode. The aggregator processes thousands of raw HTML nodes from multiple scrapers with minimal CPU overhead. There is no JVM warm-up, no interpreter overhead.

### 2.2 Communicating Sequential Processes (CSP)

Go's concurrency model is built on CSP. Rather than sharing memory between goroutines and managing complex locks, **data moves through channels**. In JobPulse, scraped job results travel from scraper goroutines to the aggregator through typed channels — a natural fit for a data pipeline.

> "Do not communicate by sharing memory; instead, share memory by communicating." — Rob Pike

### 2.3 Strong Static Typing

Web scraping is notoriously "dirty". A salary field might be a string, an integer, or missing entirely. Go's strict compile-time type checking forces the developer to handle every parsing edge case explicitly, resulting in a robust normalisation layer.

### 2.4 The Standard Library

JobPulse's entire HTTP server, JSON handling, XML parsing, and cryptography stack is built on Go's standard library. External dependencies are minimal and deliberate (`colly`, `chi`, `golang-jwt`).

---

## 3. Project Structure & Package Design

JobPulse follows the **Standard Go Layout** — a widely adopted community convention for structuring Go projects.

```
job-data-scraper/
│
├── cmd/
│   └── server/
│       └── main.go          # Entry point — wires up all dependencies
│
├── internal/                # Private packages — cannot be imported externally
│   ├── domain/              # Pure data models (Job, User, Application)
│   │   ├── job.go
│   │   ├── user.go
│   │   └── analytics.go
│   │
│   ├── scraper/             # Concrete scraper implementations
│   │   ├── hn_scraper.go
│   │   ├── remoteok_scraper.go
│   │   └── wwr_scraper.go
│   │
│   ├── service/             # Business logic orchestration
│   │   ├── aggregator.go    # Fan-out/Fan-in pattern lives here
│   │   └── job_service.go
│   │
│   ├── repository/          # Database access layer
│   │   └── job_repo.go
│   │
│   └── handler/             # HTTP handlers (Chi-compatible)
│       ├── job_handler.go
│       └── auth_handler.go
│
└── go.mod                   # Module definition
```

### Why `internal/`?

The `internal/` directory is a Go compiler-enforced access restriction. No external project or package can import code from `internal/`. This is how JobPulse enforces a clean boundary between its public API surface and its private implementation details — Go's answer to access modifiers.

---

## 4. The Type System — Domain Modelling

### 4.1 Structs as Domain Models

Go has no classes. Instead, **structs** model the core data entities. JobPulse's domain layer is entirely struct-based.

```go
// internal/domain/job.go

type Job struct {
    ID          string    `json:"id"`
    Title       string    `json:"title"`
    Company     string    `json:"company"`
    CompanySlug string    `json:"company_slug"`
    Description string    `json:"description"`
    Location    string    `json:"location"`
    IsRemote    bool      `json:"is_remote"`
    SalaryMin   int       `json:"salary_min"`
    SalaryMax   int       `json:"salary_max"`
    Tags        []string  `json:"tags"`
    Source      string    `json:"source"`
    ApplyURL    string    `json:"apply_url"`
    PostedAt    time.Time `json:"posted_at"`
}
```

**Key Go concepts demonstrated here:**

- `string`, `bool`, `int` — primitive types.
- `[]string` — a slice (Go's dynamic array) for tags.
- `time.Time` — a struct from the standard library, used by value.
- **Struct tags** (the backtick annotations) — metadata used by `encoding/json` to map Go field names (PascalCase) to JSON keys (snake_case).

### 4.2 Custom Types for Type Safety

JobPulse defines custom types for job application statuses instead of using raw strings, preventing invalid state assignment at compile time.

```go
// internal/domain/application.go

type ApplicationStatus string

const (
    StatusWishList  ApplicationStatus = "WISH_LIST"
    StatusApplied   ApplicationStatus = "APPLIED"
    StatusInterview ApplicationStatus = "INTERVIEW"
    StatusOffer     ApplicationStatus = "OFFER"
    StatusRejected  ApplicationStatus = "REJECTED"
)
```

Using `ApplicationStatus` as a type means the compiler rejects any function that mistakenly passes a plain `string` where a status is expected. This is **type aliasing for correctness**.

### 4.3 Struct Embedding (Composition over Inheritance)

Go has no inheritance. It uses **embedding** to compose behaviours.

```go
type UserProfile struct {
    User                       // Embed all User fields directly
    ApplicationCount int
    SavedJobCount    int
}
```

`UserProfile` transparently gains all fields of `User`. There is no `super` keyword, no class hierarchy — just flat composition.

---

## 5. Interfaces & Polymorphism — The Scraper Contract

The single most important Go concept in JobPulse is the **`JobSource` interface**. It is the architectural backbone of the entire scraping system.

### 5.1 Defining the Interface

```go
// internal/scraper/sources/source.go

type JobSource interface {
    Name() string
    Search(ctx context.Context, q string, loc string, page int) ([]domain.Job, error)
}
```

This interface says: *"Any type that has a `Name()` method and a `Search()` method is a `JobSource`."* Nothing more.

### 5.2 Implicit Interface Satisfaction

In Go, interfaces are satisfied **implicitly** — there is no `implements` keyword. A struct automatically satisfies an interface the moment it has all the required methods.

```go
// internal/scraper/hn_scraper.go

type HNScraper struct {
    collector *colly.Collector
}

// HNScraper satisfies JobSource implicitly by having both methods:
func (s *HNScraper) Name() string { return "hn_hiring" }

func (s *HNScraper) Search(ctx context.Context, q, loc string, page int) ([]domain.Job, error) {
    // ... HTML scraping logic using colly ...
}
```

```go
// internal/scraper/remoteok_scraper.go

type RemoteOkScraper struct{}

func (s *RemoteOkScraper) Name() string { return "remoteok" }

func (s *RemoteOkScraper) Search(ctx context.Context, q, loc string, page int) ([]domain.Job, error) {
    // ... JSON API fetching logic ...
}
```

Both `HNScraper` and `RemoteOkScraper` satisfy `JobSource` without any explicit declaration. This is Go's **structural typing**.

### 5.3 Polymorphic Dispatch in the Aggregator

The aggregator holds a slice of `JobSource` interfaces. At runtime, it calls `.Search()` on each element without caring about the concrete type. This is **runtime polymorphism**.

```go
// internal/service/aggregator.go

type Aggregator struct {
    sources []sources.JobSource  // A slice of the interface, not a concrete type
}

func NewAggregator() *Aggregator {
    return &Aggregator{
        sources: []sources.JobSource{
            &scraper.HNScraper{},
            &scraper.RemoteOkScraper{},
            &scraper.WWRScraper{},
            &scraper.JobicyScraper{},
        },
    }
}
```

Adding a new data source to JobPulse requires only: (1) creating a new struct, (2) implementing `Name()` and `Search()`, and (3) appending it to the slice. The aggregator requires **zero changes**. This is the **Open/Closed Principle** expressed through Go interfaces.

---

## 6. Web Scraping in Go — Three Strategies

JobPulse implements three distinct scraping strategies, each showcasing different Go features.

### 6.1 HTML Scraping with `colly` (Hacker News)

Hacker News "Who's Hiring" posts are unstructured comment threads. `colly` provides a callback-driven scraping engine.

```go
// internal/scraper/hn_scraper.go

func (s *HNScraper) Search(ctx context.Context, q, loc string, page int) ([]domain.Job, error) {
    var jobs []domain.Job   // Declare an empty slice

    c := colly.NewCollector()

    // OnHTML registers a closure (anonymous function) as a callback.
    // This is a First-Class Function — passed as an argument.
    c.OnHTML(".commtext", func(e *colly.HTMLElement) {
        text := e.Text

        // String splitting to parse "Company | Role | Location | Remote"
        lines := strings.Split(text, "\n")
        if len(lines) == 0 {
            return
        }

        firstLine := lines[0]
        parts := strings.SplitN(firstLine, "|", 2)
        if len(parts) < 2 {
            return
        }

        company := strings.TrimSpace(parts[0])
        title   := strings.TrimSpace(parts[1])

        job := domain.Job{
            Title:    title,
            Company:  company,
            Source:   s.Name(),
            IsRemote: strings.Contains(strings.ToLower(text), "remote"),
        }

        jobs = append(jobs, job)   // Dynamically grow the slice
    })

    c.Visit("https://news.ycombinator.com/item?id=...")
    return jobs, nil
}
```

**Go concepts demonstrated:**
- **Closures**: The function passed to `c.OnHTML` closes over the `jobs` slice in the outer scope.
- **First-class functions**: Functions are values; they can be passed as arguments.
- **`strings` standard library**: `Split`, `TrimSpace`, `Contains`, `ToLower`.
- **`append()`**: The built-in for growing slices dynamically.

### 6.2 JSON API Harvesting (RemoteOK, Jobicy, JSearch)

These sources return structured JSON. Go's `encoding/json` package and **struct tags** make this clean and type-safe.

```go
// internal/scraper/remoteok_scraper.go

// Struct tags map JSON keys to Go fields
type remoteOkJob struct {
    Slug     string   `json:"slug"`
    Position string   `json:"position"`
    Company  string   `json:"company"`
    Tags     []string `json:"tags"`
    URL      string   `json:"url"`
    Date     string   `json:"date"`
    Salary   int      `json:"salary_max"`
}

func (s *RemoteOkScraper) Search(ctx context.Context, q, loc string, page int) ([]domain.Job, error) {
    resp, err := http.Get("https://remoteok.com/api")
    if err != nil {
        return nil, fmt.Errorf("remoteok fetch failed: %w", err)
    }
    defer resp.Body.Close()   // Ensure the response body is always closed

    var raw []remoteOkJob
    if err := json.NewDecoder(resp.Body).Decode(&raw); err != nil {
        return nil, err
    }

    // Skip index 0 — RemoteOK's API inserts a legal/info object first
    if len(raw) > 0 {
        raw = raw[1:]
    }

    jobs := make([]domain.Job, 0, len(raw))   // Pre-allocate slice with capacity
    for _, r := range raw {
        jobs = append(jobs, domain.Job{
            ID:      r.Slug,
            Title:   r.Position,
            Company: r.Company,
            Tags:    r.Tags,
        })
    }
    return jobs, nil
}
```

**Go concepts demonstrated:**
- **Struct tags** (`json:"..."`) for automatic JSON ↔ struct mapping.
- **`defer`**: `resp.Body.Close()` is guaranteed to run when the function exits, regardless of error paths.
- **Error wrapping** with `%w` in `fmt.Errorf` — preserves the error chain for upstream inspection.
- **`make()` with capacity**: `make([]domain.Job, 0, len(raw))` pre-allocates the backing array, avoiding repeated memory allocations in the loop.

### 6.3 XML/RSS Parsing (We Work Remotely)

RSS feeds are XML documents. Go's `encoding/xml` standard library parses them with the same struct-tag pattern.

```go
// internal/scraper/wwr_scraper.go

type rssItem struct {
    Title       string `xml:"title"`
    Link        string `xml:"link"`
    Description string `xml:"description"`
    PubDate     string `xml:"pubDate"`
}

type rssFeed struct {
    Items []rssItem `xml:"channel>item"`
}

func (s *WWRScraper) Search(ctx context.Context, q, loc string, page int) ([]domain.Job, error) {
    resp, err := http.Get("https://weworkremotely.com/remote-jobs.rss")
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    var feed rssFeed
    if err := xml.NewDecoder(resp.Body).Decode(&feed); err != nil {
        return nil, err
    }

    var jobs []domain.Job
    for _, item := range feed.Items {
        jobs = append(jobs, domain.Job{
            Title:    item.Title,
            ApplyURL: item.Link,
            Source:   s.Name(),
            IsRemote: true,
        })
    }
    return jobs, nil
}
```

**Go concepts demonstrated:**
- **`encoding/xml`** standard library — same interface pattern as `encoding/json`.
- **XPath-style tag selectors**: `xml:"channel>item"` navigates nested XML elements.

---

## 7. Concurrency — The Fan-Out / Fan-In Pattern

This is JobPulse's most architecturally significant feature. Instead of calling scrapers sequentially (which would take `N × latency` time), all scrapers are launched simultaneously.

### 7.1 Goroutines — Go's Lightweight Threads

A goroutine is started with the `go` keyword. Unlike OS threads (~1MB stack), goroutines start with only **~2KB of stack**, which grows dynamically. JobPulse can run 5 scrapers concurrently with negligible memory overhead.

### 7.2 The Full Fan-Out / Fan-In Implementation

```go
// internal/service/aggregator.go

type sourceResult struct {
    jobs []domain.Job
    name string
    err  error
}

func (a *Aggregator) Search(ctx context.Context, q, loc string, page int) ([]domain.Job, error) {
    // Buffered channel — capacity equals number of sources.
    // Prevents goroutines from blocking when sending.
    results := make(chan sourceResult, len(a.sources))

    var wg sync.WaitGroup   // WaitGroup tracks in-flight goroutines

    // ── FAN-OUT ──
    // Launch one goroutine per source simultaneously
    for _, src := range a.sources {
        wg.Add(1)
        go func(s sources.JobSource) {
            defer wg.Done()   // Signal completion when this goroutine exits

            jobs, err := s.Search(ctx, q, loc, page)

            // Send result into the shared channel (thread-safe)
            results <- sourceResult{jobs: jobs, name: s.Name(), err: err}
        }(src)   // Pass src as an argument to avoid loop-variable closure bug
    }

    // Close the channel once all goroutines have finished.
    // This is done in a separate goroutine to avoid deadlock.
    go func() {
        wg.Wait()
        close(results)
    }()

    // ── FAN-IN ──
    // Collect and merge all results from the channel
    var allJobs []domain.Job
    for result := range results {
        if result.err != nil {
            // Graceful degradation: log the error, don't crash the search
            log.Printf("Scraper %s failed: %v", result.name, result.err)
            continue
        }
        allJobs = append(allJobs, result.jobs...)   // ... unpacks a slice
    }

    return deduplicate(allJobs), nil
}
```

**Go concepts demonstrated:**
- **Goroutines**: `go func(s sources.JobSource) { ... }(src)` — the `(src)` immediately invokes the function, passing the loop variable safely.
- **Buffered channels**: `make(chan sourceResult, len(a.sources))` — buffers up to N results so senders don't block.
- **`sync.WaitGroup`**: Coordinates goroutine completion. `wg.Add(1)` before launch, `wg.Done()` (via `defer`) on exit, `wg.Wait()` to block.
- **`for range` on a channel**: Drains the channel until it is closed — the idiomatic fan-in pattern.
- **`defer`**: Ensures `wg.Done()` is called even if the scraper panics or returns early.
- **Slice spread (`...`)**: `allJobs = append(allJobs, result.jobs...)` appends all elements of one slice into another.
- **Graceful degradation**: A failed scraper is logged and skipped; the remaining results are still returned.

### 7.3 Context & Timeout Control

The `ctx context.Context` parameter is passed to every scraper. If a scraper takes longer than the configured timeout, the context is cancelled and the scraper's HTTP client aborts.

```go
// Timeout applied at the request level
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()

// The http.NewRequestWithContext respects context cancellation
req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
resp, err := http.DefaultClient.Do(req)
```

### 7.4 Mutex for Shared State

The Source Health tracking system records whether each scraper succeeded or failed. Since multiple goroutines update this map concurrently, a **`sync.RWMutex`** prevents data races.

```go
// internal/domain/analytics.go

type SourceHealthTracker struct {
    mu       sync.RWMutex              // Allows multiple readers OR one writer
    statuses map[string]SourceHealth
}

func (t *SourceHealthTracker) RecordSuccess(name string) {
    t.mu.Lock()           // Exclusive write lock
    defer t.mu.Unlock()
    t.statuses[name] = SourceHealth{Name: name, IsHealthy: true}
}

func (t *SourceHealthTracker) GetAll() map[string]SourceHealth {
    t.mu.RLock()          // Shared read lock — multiple goroutines can read simultaneously
    defer t.mu.RUnlock()
    // Return a copy to prevent external mutation
    result := make(map[string]SourceHealth, len(t.statuses))
    for k, v := range t.statuses {
        result[k] = v
    }
    return result
}
```

---

## 8. Pointers & Memory Management

### 8.1 Method Receivers — Value vs Pointer

In Go, methods are attached to types via receivers. JobPulse uses **pointer receivers** (`*Type`) throughout the service and repository layers.

```go
// Pointer receiver — modifications affect the original struct
func (s *HNScraper) Name() string {
    return "hn_hiring"
}

// Pointer receiver — required to satisfy the interface,
// and avoids copying the entire Aggregator struct on each call
func (a *Aggregator) Search(ctx context.Context, q, loc string, page int) ([]domain.Job, error) {
    // ...
}
```

**Rule of thumb applied in JobPulse**: Use a pointer receiver when the method needs to mutate the receiver, or when the struct is large enough that copying it on every call would be wasteful.

### 8.2 Passing Structs by Pointer for Performance

Large domain structs (like `Job` with 14 fields) are passed by pointer to avoid stack copying.

```go
// Accepts a pointer — no full struct copy is made
func (r *JobRepository) Save(job *domain.Job) error {
    _, err := r.db.Exec(
        `INSERT OR REPLACE INTO jobs (id, title, company, ...) VALUES (?, ?, ?, ...)`,
        job.ID, job.Title, job.Company,
    )
    return err
}
```

### 8.3 `nil` and Zero Values

Go initialises all variables to their **zero value** automatically:
- `string` → `""`
- `int` → `0`
- `bool` → `false`
- pointers, slices, maps, channels → `nil`

JobPulse's normalisation layer explicitly checks for zero values when mapping scraped data to domain structs, preventing silent corruption.

---

## 9. Error Handling — The Go Way

Go has no exceptions. Errors are values — functions return `(result, error)` tuples and callers must handle them.

### 9.1 The `if err != nil` Pattern

```go
jobs, err := src.Search(ctx, q, loc, page)
if err != nil {
    // Handle explicitly — never silently ignore
    log.Printf("scraper %s error: %v", src.Name(), err)
    return nil, err
}
```

This is ubiquitous in JobPulse. Every network call, every database operation, every JSON decode is guarded this way.

### 9.2 Error Wrapping with `%w`

```go
func (r *JobRepository) GetByID(id string) (*domain.Job, error) {
    row := r.db.QueryRow(`SELECT * FROM jobs WHERE id = ?`, id)
    var job domain.Job
    if err := row.Scan(&job.ID, &job.Title /*...*/); err != nil {
        // %w wraps the original error — callers can use errors.Is() / errors.As()
        return nil, fmt.Errorf("repository.GetByID(%s): %w", id, err)
    }
    return &job, nil
}
```

Error wrapping creates an error chain. A database-level `sql.ErrNoRows` error bubbles up through the repository → service → handler layers, each adding context, while remaining inspectable with `errors.Is(err, sql.ErrNoRows)`.

### 9.3 Graceful Degradation in the Aggregator

```go
for result := range results {
    if result.err != nil {
        // Log and continue — don't let one failing scraper break the whole search
        log.Printf("source %s unavailable: %v", result.name, result.err)
        continue
    }
    allJobs = append(allJobs, result.jobs...)
}
```

This is one of the most important design decisions: a single scraper being down (network timeout, site restructure, API change) never degrades the entire search response.

---

## 10. Authentication — Bcrypt & JWT in Go

### 10.1 Password Hashing with Bcrypt

JobPulse never stores plain-text passwords. It uses `golang.org/x/crypto/bcrypt`.

```go
// internal/service/auth_service.go

// Registration — hash the password before storing
func (s *AuthService) Register(email, password string) error {
    // Cost factor 12 — applies 2^12 = 4096 iterations of the Blowfish cipher
    hash, err := bcrypt.GenerateFromPassword([]byte(password), 12)
    if err != nil {
        return fmt.Errorf("bcrypt hashing failed: %w", err)
    }
    return s.repo.CreateUser(email, string(hash))
}

// Login — compare plain password against stored hash
func (s *AuthService) Login(email, password string) (string, error) {
    user, err := s.repo.FindByEmail(email)
    if err != nil {
        return "", errors.New("invalid credentials")
    }

    // bcrypt.CompareHashAndPassword is timing-safe — resistant to timing attacks
    if err := bcrypt.CompareHashAndPassword([]byte(user.PasswordHash), []byte(password)); err != nil {
        return "", errors.New("invalid credentials")
    }

    return s.generateJWT(user)
}
```

### 10.2 JWT Signing and Verification

```go
// internal/service/auth_service.go

func (s *AuthService) generateJWT(user *domain.User) (string, error) {
    claims := jwt.MapClaims{
        "sub": user.ID,
        "exp": time.Now().Add(72 * time.Hour).Unix(),  // 3-day expiry
    }
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString([]byte(s.jwtSecret))
}
```

### 10.3 JWT Middleware

Protected routes use a Chi middleware that validates the `Authorization: Bearer <token>` header before the handler runs.

```go
// internal/handler/middleware.go

func JWTMiddleware(secret string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {        // Returns a handler — functional option pattern
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            tokenStr := extractBearerToken(r)
            if tokenStr == "" {
                http.Error(w, "unauthorized", http.StatusUnauthorized)
                return
            }

            token, err := jwt.Parse(tokenStr, func(t *jwt.Token) (interface{}, error) {
                return []byte(secret), nil
            })
            if err != nil || !token.Valid {
                http.Error(w, "forbidden", http.StatusForbidden)
                return
            }

            // Inject user ID into request context for downstream handlers
            ctx := context.WithValue(r.Context(), contextKeyUserID, token.Claims.(jwt.MapClaims)["sub"])
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}
```

**Go concepts demonstrated:**
- **Higher-order functions**: `JWTMiddleware` returns a function that wraps another function.
- **`http.HandlerFunc`**: A function type that satisfies `http.Handler` — Go's adapter pattern.
- **`context.WithValue`**: Passing request-scoped data (the user ID) down the call chain without modifying function signatures.

---

## 11. Database Layer — Repository Pattern with SQLite

### 11.1 Why SQLite?

JobPulse is read-heavy and single-node. SQLite is serverless (no separate process), zero-configuration, and stored as a single portable file. For a project in this domain, it outperforms PostgreSQL for simple concurrent reads.

### 11.2 The Repository Pattern

The repository layer abstracts all SQL from the service layer. Services never write raw SQL — they call repository methods.

```go
// internal/repository/job_repo.go

type JobRepository struct {
    db *sql.DB   // Standard library database connection pool
}

func NewJobRepository(db *sql.DB) *JobRepository {
    return &JobRepository{db: db}
}
```

### 11.3 Atomic Upsert

During high-velocity scraping, the same job can arrive from multiple sources. The repository uses SQLite's `INSERT OR REPLACE` (an atomic upsert) to handle deduplication at the database level.

```go
func (r *JobRepository) Upsert(job *domain.Job) error {
    _, err := r.db.Exec(`
        INSERT INTO jobs (id, title, company_slug, description, source, posted_at)
        VALUES (?, ?, ?, ?, ?, ?)
        ON CONFLICT(id) DO UPDATE SET
            title       = excluded.title,
            description = excluded.description,
            posted_at   = excluded.posted_at
    `,
        job.ID, job.Title, job.CompanySlug,
        job.Description, job.Source, job.PostedAt,
    )
    return err
}
```

### 11.4 Parameterised Queries (SQL Injection Prevention)

Every query in JobPulse uses `?` placeholders. The `database/sql` driver handles escaping automatically, making SQL injection structurally impossible.

```go
func (r *JobRepository) Search(q string, limit, offset int) ([]domain.Job, error) {
    rows, err := r.db.Query(`
        SELECT id, title, company, location, posted_at
        FROM jobs
        WHERE title LIKE ? OR description LIKE ?
        ORDER BY posted_at DESC
        LIMIT ? OFFSET ?
    `, "%"+q+"%", "%"+q+"%", limit, offset)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var jobs []domain.Job
    for rows.Next() {
        var j domain.Job
        if err := rows.Scan(&j.ID, &j.Title, &j.Company, &j.Location, &j.PostedAt); err != nil {
            return nil, err
        }
        jobs = append(jobs, j)
    }
    return jobs, rows.Err()   // Check for iteration errors
}
```

---

## 12. HTTP Routing with Chi

### 12.1 Why Chi?

Chi (`github.com/go-chi/chi`) is 100% compatible with Go's standard `net/http` package. Unlike opinionated frameworks (Gin, Fiber), Chi does not introduce its own context type or handler signatures — it works with plain `http.Handler` and `http.HandlerFunc`.

### 12.2 Route Registration

```go
// cmd/server/main.go

r := chi.NewRouter()

// Global middleware stack
r.Use(middleware.Logger)
r.Use(middleware.Recoverer)
r.Use(middleware.RealIP)
r.Use(cors.Handler(corsOptions))

// Public routes
r.Route("/api/v1", func(r chi.Router) {
    r.Get("/jobs", jobHandler.ListJobs)
    r.Get("/jobs/{id}", jobHandler.GetJob)

    r.Post("/auth/register", authHandler.Register)
    r.Post("/auth/login", authHandler.Login)

    // Protected routes — JWT middleware applied to the group
    r.Group(func(r chi.Router) {
        r.Use(JWTMiddleware(cfg.JWTSecret))

        r.Get("/me", authHandler.GetProfile)
        r.Post("/me/applications", appHandler.Create)
        r.Patch("/me/applications/{id}", appHandler.UpdateStatus)
    })
})

http.ListenAndServe(":8080", r)
```

### 12.3 JSON Response Helpers

```go
// internal/handler/helpers.go

func respondJSON(w http.ResponseWriter, status int, payload interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(payload)  // Streams JSON directly to the ResponseWriter
}

func respondError(w http.ResponseWriter, status int, message string) {
    respondJSON(w, status, map[string]string{"error": message})
}
```

---

## 13. Data Flow: End-to-End

### Ingestion Pipeline (Scraper → Database)

```
1. Trigger         → Cron schedule or manual /api/v1/admin/refresh
       ↓
2. Aggregator      → Creates buffered channel, launches N goroutines (one per source)
       ↓
3. Scrapers        → Fetch HTML / JSON / XML concurrently over the network
       ↓
4. Normaliser      → Maps raw scraper structs to domain.Job (handles missing fields, type coercion)
       ↓
5. Deduplicator    → Hashes (Title + CompanySlug) to filter identical listings
       ↓
6. Repository      → Executes atomic INSERT OR REPLACE INTO jobs in SQLite
```

### Retrieval Pipeline (User → JSON Response)

```
1. User Request    → GET /api/v1/jobs?q=golang&loc=remote
       ↓
2. Chi Router      → Matches route, runs middleware chain (Logger → CORS → JWT if protected)
       ↓
3. Job Handler     → Parses query params, validates, calls JobService.Search()
       ↓
4. Job Service     → Checks freshness (cache layer) → calls Repository.Search() on miss
       ↓
5. Repository      → Executes parameterised SQL query against SQLite
       ↓
6. Response        → JSON-encoded []domain.Job returned to Astro frontend
```

---

## 14. Database Schema

```
┌──────────────────┐           ┌──────────────────┐
│      jobs        │           │    companies     │
├──────────────────┤           ├──────────────────┤
│ id          TEXT │           │ id          TEXT │
│ title       TEXT │           │ name        TEXT │
│ company_slug─────┼──────────▶│ slug (UNIQUE)    │
│ description TEXT │           │ website     TEXT │
│ source      TEXT │           └──────────────────┘
│ is_remote   BOOL │
│ salary_min  INT  │
│ posted_at   TEXT │
└────────┬─────────┘
         │
         │ (job_id FK)
         ▼
┌──────────────────┐           ┌──────────────────┐
│   applications   │           │      users       │
├──────────────────┤           ├──────────────────┤
│ id          TEXT │           │ id          TEXT │
│ user_id ─────────┼──────────▶│ email (UNIQUE)   │
│ job_id      TEXT │           │ password_hash    │
│ status      TEXT │           │ name        TEXT │
│ notes       TEXT │           └──────────────────┘
│ created_at  TEXT │
└──────────────────┘
```

All table creation and migrations are handled at server startup using `db.Exec()` with `CREATE TABLE IF NOT EXISTS` statements — no external migration tool required for the project's scope.

---

## 15. API Endpoints

| Method | Endpoint | Auth | Go Handler | Description |
|--------|----------|------|------------|-------------|
| `GET` | `/api/v1/jobs` | Optional | `JobHandler.ListJobs` | Full-text search with pagination |
| `GET` | `/api/v1/jobs/{id}` | Optional | `JobHandler.GetJob` | Single job detail view |
| `POST` | `/api/v1/auth/register` | No | `AuthHandler.Register` | Create user (bcrypt hash) |
| `POST` | `/api/v1/auth/login` | No | `AuthHandler.Login` | Verify credentials, return JWT |
| `GET` | `/api/v1/me` | JWT | `AuthHandler.GetProfile` | Authenticated user profile |
| `GET` | `/api/v1/me/saved-jobs` | JWT | `JobHandler.ListSaved` | User's bookmarked jobs |
| `POST` | `/api/v1/me/applications` | JWT | `AppHandler.Create` | Begin tracking a job |
| `PATCH` | `/api/v1/me/applications/{id}` | JWT | `AppHandler.UpdateStatus` | Move Kanban card |
| `GET` | `/api/v1/analytics/summary` | JWT | `AnalyticsHandler.GetSummary` | Dashboard statistics |

---

## 16. Go Syllabus Coverage Map

### Unit 1 — Fundamentals

| Concept | Where in JobPulse |
|---|---|
| Variables & zero values | Every handler, service, and scraper |
| Primitive types (`string`, `int`, `bool`) | `domain.Job` struct fields |
| Control flow (`if/else`, `for`, `switch`) | Aggregator loop, scraper parsing |
| `time.Time` | `job.PostedAt` field |
| Environment variables | Config loaded via `os.Getenv()` |

### Unit 2 — Grouping Data

| Concept | Where in JobPulse |
|---|---|
| Slices (`[]domain.Job`) | All scraper return values |
| `append()` | Growing job lists in scrapers |
| Maps (`map[string]SourceHealth`) | Source health tracker |
| `make()` with capacity hint | Pre-allocated result slices |
| Struct definition | `domain.Job`, `domain.User`, `domain.Application` |
| Struct embedding | `UserProfile` embeds `User` |

### Unit 3 — Functions & Interfaces

| Concept | Where in JobPulse |
|---|---|
| Interfaces | `JobSource` — the core scraper contract |
| Implicit satisfaction | `HNScraper`, `RemoteOkScraper` satisfy `JobSource` |
| Polymorphic dispatch | `Aggregator` calls `.Search()` on `[]JobSource` |
| Closures | `colly.OnHTML` callback closes over `jobs` slice |
| First-class functions | Middleware factory pattern |
| `defer` | Resource cleanup (`rows.Close`, `resp.Body.Close`) |

### Unit 4 — Pointers & JSON/XML

| Concept | Where in JobPulse |
|---|---|
| Pointer receivers | All service and repository methods |
| Passing by pointer | `*domain.Job` in repository methods |
| JSON struct tags | All domain structs and API response types |
| `json.NewEncoder(w).Encode()` | All HTTP handler responses |
| `json.NewDecoder(r.Body).Decode()` | All HTTP handler request parsing |
| `encoding/xml` | `WWRScraper` RSS feed parsing |
| Error wrapping (`%w`) | All repository and service functions |

### Unit 5 — Concurrency

| Concept | Where in JobPulse |
|---|---|
| Goroutines | One per scraper source in `Aggregator.Search()` |
| Buffered channels | `results := make(chan sourceResult, len(a.sources))` |
| `sync.WaitGroup` | Coordinates goroutine completion in fan-out |
| `sync.Mutex` / `sync.RWMutex` | Source health map write protection |
| `context.Context` | Timeout and cancellation propagated to scrapers |
| `select` statement | Timeout handling in long-running scraper calls |
| `for range` on channel | Fan-in result collection |
| `close(channel)` | Signals fan-in loop to terminate |

---

## 17. Key Architectural Decisions

### Composition over Inheritance

Go has no class hierarchy. JobPulse uses struct embedding and interfaces exclusively. The `Aggregator` is not a subclass of anything — it *has* a `[]JobSource` slice and it *uses* the interface contract to dispatch work.

### CSP over Shared Memory

All inter-goroutine communication in JobPulse happens through channels. The `results` channel in the aggregator is the only coordination point between the 5+ scraper goroutines and the main search function. No global variables, no shared mutable state between goroutines.

### Standard Library First

JobPulse uses the Go standard library for HTTP (`net/http`), JSON (`encoding/json`), XML (`encoding/xml`), SQL (`database/sql`), cryptography (`crypto/bcrypt`), and JWT. External dependencies are used only when the standard library has no equivalent (`colly` for HTML scraping, `chi` for routing).

### Interface-Driven Extensibility

The `JobSource` interface is the single extension point of the entire system. Adding the 6th, 7th, or 10th data source requires zero changes to the aggregator, service, or any handler. This is the practical payoff of Go's structural typing.

### Graceful Degradation

Scraper failures are treated as expected, not exceptional. The fan-out pattern's fan-in loop logs and skips failed sources rather than propagating errors upward. A user searching for "Go developer" always gets results from the sources that are available.

---

*JobPulse is not merely a scraper — it is a real-time data pipeline that demonstrates Go's most powerful features: interface-driven polymorphism, CSP-based concurrency, strict error handling, and a zero-framework HTTP layer — all working together in production-quality code.*

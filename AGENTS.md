# AGENTS.md

Instructions for AI coding agents working in `go-server-petstore`.

## Project Overview & Stack

- **Service**: Go HTTP REST API (`middleland.net/swaggerapi`) for a Petstore backend designed to run behind an API Gateway (KrakenD).
- **Language & Go version**: Go 1.25 (`go.mod`).
- **Core dependencies**:
  - `github.com/gorilla/mux` — HTTP routing and path variables
  - `go.mongodb.org/mongo-driver` — MongoDB persistence (`pets`, `stores`, `users` collections)
  - `github.com/prometheus/client_golang` — Prometheus metrics at `GET /metrics`
- **Security model**: Gateway-delegated authentication (`X-User-Id` / `X-Forwarded-User`, `X-User-Roles` / `X-User-Role`, `X-User-Email`, optional `X-Gateway-Secret`), ABAC resource ownership, input validation, and business limits (`MaxAdoptionsPerUser = 3`).

## Directory Layout

- `main.go` — Entrypoint, env config loading, MongoDB connection, HTTP server & graceful shutdown
- `main_test.go` — Top-level build sanity test
- `petstore/` — Core application package:
  - `application.go` — `Application` struct, `WriteJSON`, `ErrorResponse`, `serverError`, auth toggle
  - `config.go` — `LoadConfig()` helper
  - `routers.go` — `NewRouter()` route table, `AuthMiddleware` wiring, `/metrics`, `Index`
  - `auth.go` — `AuthMiddleware`, `AuthUser`, `GetAuthUser`, `CanManageResource`
  - `middleware.go` — Security headers, CORS, `Content-Type`
  - `logger.go` — Request logger with CRLF sanitization
  - `metrics.go` — Prometheus `http_requests_total` counter and `MetricsHandler`
  - `validation.go` — `ValidatePet`, `ValidateOrder`, `ValidateID`, `LimitRequestBody`, constants
  - `api_pet.go`, `api_store.go`, `api_user.go` — HTTP handlers
  - `model_*.go` — Domain structs (`Pet`, `Order`, `User`, `Category`, `Tag`, `ApiResponse`)
  - `mongo_pet_model.go`, `mongo_store_model.go`, `user_model.go` — MongoDB data-access models
  - `*_test.go` — Unit and security regression tests
- `api/swagger.yaml` — OpenAPI/Swagger 2.0 specification
- `docs/` — Documentation and ADRs (`docs/adrs/`)
- `.github/workflows/` — CI (`ci.yml`) and Docker image (`docker-image.yml`) workflows
- `Makefile`, `Dockerfile`, `docker-compose.yml`, `.golangci.yml`, `.env.example`

## Exact Build, Test & Run Commands

```bash
# Build binary (outputs bin/petstore)
go build -v -ldflags="-w -s" -o bin/petstore main.go
# Or build all packages
go build -v ./...

# Run tests
go test -v ./...
go test -v -race -cover ./...

# Format, vet, and lint (see .golangci.yml)
gofmt -s -w .
go vet ./...
golangci-lint run ./...

# Run locally (requires MongoDB or set ENABLE_AUTH_VALIDATION=false for auth bypass in dev)
go run main.go

# Makefile shortcuts
make check          # fmt, tidy, lint, test-race, build
make test-coverage  # generates bin/coverage.html
make compose-up     # starts MongoDB + API via Docker Compose
```

## API & Database Conventions & Guardrails

- **Routing & Auth**: Register new routes in `petstore/routers.go`. All routes except `Index` and `LoginUser` (and `/metrics`) are wrapped with `app.AuthMiddleware`. Do not bypass `AuthMiddleware` for state-changing endpoints.
- **Response Helpers**: Always return JSON via `app.WriteJSON(w, status, data)` and errors via `app.ErrorResponse(w, status, message)` or `app.serverError(w, err)`.
- **Input Validation**:
  - Call `LimitRequestBody(w, r)` (1 MB cap via `MaxBodyBytes`) before decoding JSON request bodies.
  - Validate payloads with `ValidatePet`, `ValidateOrder`, and path IDs with `ValidateID` (accepts positive `int64` or 24-char hex `primitive.ObjectID`).
- **Authorization (ABAC) & Business Limits**:
  - Retrieve the caller with `GetAuthUser(r.Context())`.
  - Enforce ownership checks on mutable/private resources using `user.CanManageResource(ownerID)` (admins bypass; empty `ownerID` allows legacy unowned resources).
  - Enforce `MaxAdoptionsPerUser` (`3`) for non-admin users in `AddPet` and `PlaceOrder`.
- **Database & Nil-DB Guard**:
  - Handlers guard against `app.pets == nil || app.pets.C == nil` (and similarly for `app.users`, `app.stores`) so unit tests run without a live MongoDB instance. Preserve this pattern when adding handlers.
  - Note that `petstore/api_store.go` currently maintains an in-memory `Orders` slice protected by `orderMutex` alongside optional `app.stores` persistence.
- **Security & Logging**:
  - Never log unsanitized user-controlled request fields (see CRLF stripping in `petstore/logger.go`).
  - Use `crypto/subtle.ConstantTimeCompare` for secret comparisons (as in `GATEWAY_SECRET`).
  - Keep `.golangci.yml` linters (`gosec`, `bodyclose`, `errcheck`, `nilerr`, `staticcheck`, etc.) passing.

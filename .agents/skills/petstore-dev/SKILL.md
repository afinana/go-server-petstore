---
name: petstore-dev
description: >-
  Workflow for developing, securing, and verifying changes in the Go Petstore
  backend service (handlers, validation, ABAC authorization, MongoDB models, and tests).
---

# Go Petstore Development Workflow

Use this skill when adding or modifying HTTP endpoints, validation rules, authorization logic, or MongoDB models in `go-server-petstore`.

## Steps

1. **Locate the layer to change**:
   - Routes & auth wrapping: `petstore/routers.go`
   - HTTP handlers: `petstore/api_pet.go`, `petstore/api_store.go`, `petstore/api_user.go`
   - Validation & limits: `petstore/validation.go`
   - Auth & ABAC helpers: `petstore/auth.go`
   - Persistence: `petstore/mongo_pet_model.go`, `petstore/mongo_store_model.go`, `petstore/user_model.go`

2. **Apply required handler guardrails**:
   - Call `LimitRequestBody(w, r)` before `json.NewDecoder(r.Body).Decode(...)`.
   - Validate path parameters with `ValidateID` and payloads with `ValidatePet` / `ValidateOrder`.
   - Extract the caller via `user, ok := GetAuthUser(r.Context())` and enforce `user.CanManageResource(ownerID)` for ownership-restricted operations.
   - Keep `nil` checks on `app.pets` / `app.stores` / `app.users` (and `.C`) so unit tests without MongoDB continue to pass.
   - Return responses with `app.WriteJSON`, `app.ErrorResponse`, or `app.serverError`.

3. **Add or update tests**:
   - Add unit and security regression tests in `petstore/*_test.go` (e.g. `security_test.go`, `auth_test.go`, `handlers_test.go`).
   - Cover invalid JSON, invalid IDs, unauthorized/forbidden access (ABAC), and `MaxAdoptionsPerUser` limits where applicable.

4. **Verify**:
   ```bash
   gofmt -s -w .
   go test -v -race -cover ./...
   go build -v ./...
   golangci-lint run ./...
   ```

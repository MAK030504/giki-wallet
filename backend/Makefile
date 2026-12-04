.PHONY: run build test migrate-up migrate-down migrate-status migrate-install sqlc-generate clean docker-build docker-up docker-down docker-db docker-clean test-integration test-docker

# Load local environment variables (DB_*, etc.) from backend/.env if present.
# Override any value on the command line, e.g. `make migrate-up DB_HOST=db`.
ifneq (,$(wildcard .env))
include .env
export
endif

# Database connection defaults (used when .env does not define them)
DB_HOST ?= localhost
DB_PORT ?= 5432
DB_USER ?= postgres
DB_NAME ?= giki_wallet_db
DB_SSL_MODE ?= disable

# Migrations are Goose-format files in sql/schema (see sql/Dockerfile).
MIGRATIONS_DIR ?= sql/schema
GOOSE_VERSION ?= v3.26.0
# Use an installed goose if you have it (`make migrate-install`), otherwise
# fall back to running it through the Go toolchain.
GOOSE ?= go run github.com/pressly/goose/v3/cmd/goose@$(GOOSE_VERSION)

DB_DSN ?= postgres://$(DB_USER):$(DB_PASSWORD)@$(DB_HOST):$(DB_PORT)/$(DB_NAME)?sslmode=$(DB_SSL_MODE)

# Run the server
run:
	go run cmd/main.go

# Build the application
build:
	go build -o bin/server cmd/main.go


# Run unit tests
test:
	go test ./...

# Run integration tests (requires running Docker services)
test-integration:
	@echo "Running integration tests..."
	@./tests/integration_test.sh

# Run full Docker test suite (starts services, runs tests, stops services)
test-docker:
	@echo "Starting Docker services..."
	@cd .. && docker-compose up -d
	@echo "Waiting for services to be ready..."
	@sleep 10
	@echo "Running integration tests..."
	@./tests/integration_test.sh || (cd .. && docker-compose down && exit 1)
	@echo "Stopping Docker services..."
	@cd .. && docker-compose down
	@echo "✓ All tests completed successfully"

# Generate sqlc code
sqlc-generate:
	sqlc generate

# Run migrations up
migrate-up:
	$(GOOSE) -dir "$(MIGRATIONS_DIR)" postgres "$(DB_DSN)" up

# Roll back the most recently applied migration
migrate-down:
	$(GOOSE) -dir "$(MIGRATIONS_DIR)" postgres "$(DB_DSN)" down

# Show migration status
migrate-status:
	$(GOOSE) -dir "$(MIGRATIONS_DIR)" postgres "$(DB_DSN)" status

# Install the Goose CLI locally (then use `make migrate-up GOOSE=goose`)
migrate-install:
	go install github.com/pressly/goose/v3/cmd/goose@$(GOOSE_VERSION)

# Clean generated files
clean:
	rm -rf bin/
	rm -rf internal/database/*.go
	rm -f *.db

# Install dependencies
deps:
	go mod download
	go mod tidy

# Format code
fmt:
	go fmt ./...

# Lint code
lint:
	golangci-lint run

# Docker commands
docker-build:
	cd .. && docker-compose build

docker-up:
	cd .. && docker-compose up -d

docker-down:
	cd .. && docker-compose down

docker-logs:
	cd .. && docker-compose logs -f

docker-db:
	docker build -f Dockerfile.db -t transport-db .

docker-clean:
	cd .. && docker-compose down -v
	docker rmi transport-db transport-system-api || true

# Development helpers
dev:
	cd .. && docker-compose up

dev-rebuild:
	cd .. && docker-compose up --build

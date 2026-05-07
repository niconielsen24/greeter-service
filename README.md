# greeter-service

A gRPC service written in Go. Part of the gRPC practice project.

This service implements the `Greeter` contract defined in the `proto` repo. It is not exposed to the public internet — it only accepts connections from `api-gateway` over the internal Docker network.

## Architecture

```
api-gateway → gRPC (port 50051) → greeter-service
```

## Structure

```
greeter-service/
├── cmd/
│   └── server/
│       └── main.go         # Entry point, starts gRPC server
├── internal/
│   └── handler/
│       └── greeter.go      # Greeter service implementation
├── .github/
│   └── workflows/
│       └── deploy.yml      # CI/CD: test → build → push → deploy
└── Dockerfile
```

## Running locally

```bash
go run ./cmd/server
```

Service listens on `:50051` by default.

## Deployment

Deployed as a Docker container on a single VM alongside `api-gateway` using Docker Compose. GitHub Actions triggers on push to `main`:

1. `go test ./...`
2. `docker build` and push to container registry
3. SSH to VM and restart the container

# syntax=docker/dockerfile:1

FROM golang:1.27-alpine3.24 AS builder

WORKDIR /app

ENV GOTOOLCHAIN=local

# CGO (gcc + musl-dev) is required by mattn/go-sqlite3 for the default in-memory persistence provider
RUN apk add --no-cache gcc musl-dev

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=1 GOOS=linux go build -trimpath -ldflags="-s -w" -o /app/server .

FROM alpine:3.25

ARG APK_CACHE_BUST=1
RUN apk upgrade --no-cache && \
    apk add --no-cache ca-certificates && \
    addgroup -S -g 10001 appgroup && \
    adduser -S -u 10001 -G appgroup -H -s /sbin/nologin appuser

WORKDIR /app

COPY --from=builder --chown=10001:10001 /app/server /app/server

ENV GIN_MODE=release

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:8080/health || exit 1

ENTRYPOINT ["/app/server"]

# syntax=docker/dockerfile:1.7

# ==============================================================================
# Stage 1: Builder - Compile Go whatsmeow static binary
# ==============================================================================
FROM golang:1.26-alpine AS builder

WORKDIR /build

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /build/whatsmeow ./cmd/server


# ==============================================================================
# Stage 2: Runtime - Minimal Alpine image (~20MB)
# ==============================================================================
FROM alpine:3.21

RUN apk add --no-cache ca-certificates tzdata \
    && addgroup -g 1000 appgroup \
    && adduser -u 1000 -G appgroup -D appuser

WORKDIR /app

COPY --from=builder --chown=appuser:appgroup /build/whatsmeow /app/whatsmeow
RUN mkdir -p /app/sessions && chown -R appuser:appgroup /app/sessions

USER appuser

EXPOSE 3002

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD wget -qO- http://127.0.0.1:${WHATSAPP_PORT:-3002}/docs >/dev/null || exit 1

CMD ["/app/whatsmeow"]

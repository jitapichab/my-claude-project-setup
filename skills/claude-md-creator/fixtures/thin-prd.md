# OrbitLite

Lightweight payment webhook receiver. Forwards Stripe and Adyen webhooks into our internal queue after signature verification.

Tech: Python 3.12, FastAPI, uvicorn, Redis for idempotency keys.

Commands:
- `make dev` - run locally
- `make test` - run pytest
- `make lint` - run ruff

We use conventional commits and work on `main`. PRs are squash-merged after one review.

Non-default rules:
- Never log raw webhook bodies (PCI).
- Every handler must verify signature before reading body.
- Redis key for idempotency: sha256(provider + event_id), TTL 24h.

See `@docs/webhook-signing.md` for the detailed signing algorithm.

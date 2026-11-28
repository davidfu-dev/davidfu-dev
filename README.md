# David Fu — Backend & AI Workflow Engineer

**Async Text-Only | LLM Pipelines, Playwright Automation & Docker/VPS Deployment**

I build deterministic document and LLM pipelines, and I rescue brittle AI prototypes by turning them into hardened, containerized Linux VPS deployments. I work 100% async and text-only: written specs, reproducible Docker deliverables, zero-meeting overhead.

---

## Core Engagement Tracks

**AI Workflows & Deterministic Extraction**
- PDF / DOCX / image-to-JSON pipelines with strict schema validation (Pydantic, Zod)
- Atomic masking that protects structured content from LLM hallucination
- Retry and cost telemetry, plus webhook automation around every pipeline stage

**Prototype Hardening & Production Deployment**
- Completing and deploying unfinished AI and web apps
- Multi-stage Docker slimming, Nginx SSE-safe reverse proxies, automated Let's Encrypt HTTPS
- Auth and Stripe webhook idempotency, Linux VPS setup and hand-off

---

## Production Demos & Open-Source Work

### [HalfHalf — Automated PDF Layout Solver & AI Document Compression Engine](https://github.com/davidfu-dev/halfhalf)

- Warm Playwright Chromium headless pool solves optimal font size (6–24 pt) via binary search in under 2 s
- 24-column 2D Skyline bin-packing with per-block stretch-fill for stable page layout
- Deterministic `atom-mask` protects LaTeX (KaTeX), code (Shiki), and tables before LLM prose compression
- Zero-trust BYOK plus an Nginx SSE-safe Docker Compose stack, backed by 230 automated contract and unit tests

<!-- M3_SLOT -->
### [Doc2Webhook — AI Invoice & Contract to JSON/Webhook Pipeline](https://github.com/davidfu-dev/production-ai-saas-demos/tree/main/doc2webhook)

- Extracts invoices and service contracts (PDF, image, or public URL) into strict Pydantic v2 schemas
- Validation-feedback retry loop (up to 2 repairs) with per-attempt latency and token cost telemetry
- Invoice arithmetic reconciliation (`sum(line_items) == subtotal`, `subtotal + tax - discount == total`)
- SSRF-checked URL fetch and webhook dispatch, RFC 4180 CSV export, zero-key sample replay, BYOK held in request memory only; 54 automated tests

<!-- M4_SLOT -->
### [SaaS Starter Kit — Auth, Tenant Isolation & Idempotent Stripe Webhooks](https://github.com/davidfu-dev/production-ai-saas-demos/tree/main/saas-starter-kit)

- Express + TypeScript API with `scrypt` passwords, HMAC-signed `HttpOnly` sessions, and GitHub OAuth with `state` verification
- Owner-scoped project API (cross-tenant access returns `404`) with a Free-plan quota enforced server-side
- Stripe Test Mode checkout; raw-body signature verification and atomic `event.id` deduplication for webhook retries
- Postgres / Nginx / Let's Encrypt Docker Compose stack and a two-stage GitHub Actions CI/CD pipeline, covered by end-to-end HTTP tests

---

## Systems & ML Infrastructure Engineering (Anonymized Production Highlights)

- **Zero-Drift Numerical Implementation**: Built a pure-NumPy Expectation-Maximization Gaussian Mixture Model (`full`, `tied`, `diag`, `spherical` covariances with BIC model selection), computing posteriors in log-space (log-sum-exp) and using precision-matrix Cholesky factors instead of matrix inversion to prevent high-dimensional underflow and eliminate `scikit-learn` version drift between training and serving.
- **Shift-Left Serving Verification**: Shared a single mathematical core module across decoupled training and inference containers, enforcing post-training weight-reload parity checks (failing the job if reloaded predictions diverge) and startup forward-pass smoke tests before exposing HTTP/gRPC endpoints.
- **Contract-Driven ML Containerization**: Packaged supervised (Extra-Trees) and unsupervised operators into reproducible dual-image Docker artifacts (`python-slim`, external object-storage weight mounting, strict `--config` JSON and non-zero traceback exit contracts, and 3-tier automated verification scripts).

---

## Stack & Async Delivery Workflow

`TypeScript · Node.js · Python · Playwright · Express · FastAPI · React · Docker Compose · Nginx · Linux/VPS · GitHub Actions`

**How we work together**
1. **Written Spec & Acceptance Command** — we agree on scope and a single command that proves it works
2. **Scoped Implementation & Automated Tests** — code lands with tests and review notes
3. **Dockerized Hand-off & Runbook** — you get a reproducible stack and a written runbook

**Contact**: [fu10086cong@gmail.com](mailto:fu10086cong@gmail.com) · 100% Async Written Communication (English) · UTC+8 · < 12h Response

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
- Taking half-finished AI/web apps across the finish line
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
<!-- M4_SLOT -->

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
2. **Scoped Implementation & Automated Tests** — code lands with tests, no surprises
3. **Dockerized Hand-off & Runbook** — you get a reproducible stack and a written runbook

**Contact**: [fu10086cong@gmail.com](mailto:fu10086cong@gmail.com) · 100% Async Written Communication (English) · UTC+8 · < 12h Response

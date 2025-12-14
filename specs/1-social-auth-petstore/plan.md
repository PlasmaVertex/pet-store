# Implementation Plan: Social-Auth Petstore

**Branch**: `1-social-auth-petstore` | **Date**: 2025-12-14 | **Spec**: `spec.md`

## Summary
Deliver a polished, responsive pet listing site with social sign-in (Apple, Google, Facebook), email signup fallback, rich media support (images + videos), per-listing care guides (downloadable PDF), and an admin backend for inventory/media management. The initial release will support reservation-only flow (no payments).

## Technical Context
**Language/Version**: Node.js 18+ (backend), TypeScript recommended; Frontend: React 18 with SSR (Next.js) or similar (NEEDS CLARIFICATION optional)
**Primary Dependencies**: OAuth client libs for Google/Facebook/Apple, storage: S3-compatible object storage, CDN for media, video transcoder (cloud service or ffmpeg pipeline), PostgreSQL, Redis for caching/sessions
**Storage**: PostgreSQL for transactional data; S3-compatible object storage for media
**Testing**: Jest/Playwright or Cypress for E2E; unit tests with Jest; contract/integration tests as needed
**Target Platform**: Linux containers (Docker) deployed to CI/CD -> staging -> production
**Project Type**: Web application (frontend + backend)
**Performance Goals**: Listing hero content renders within 2s for 90% of requests; media thumbnails generated within 5s for 95% of uploads
**Constraints**: No payment integration in initial scope; social provider credentials must be provisioned before integration

## Constitution Check
GATE: Must pass before Phase 0 research. Below are checks derived from the Petstore constitution.

- Security & Privacy: TLS mandatory; PII minimized; social auth tokens stored securely; no card data stored (no payments at launch). PASS (design)
- Data Integrity: Reservation workflow must be auditable and consistent. PASS (design)
- Test-First: Unit, integration, and E2E tests required for auth, upload, reservation flows. PASS (enforce in CI)
- Observability: Instrument listing views, auth events, uploads, and admin actions; define SLOs for listing availability and upload processing. PASS (plan)
- API Versioning: Design APIs with versioning header or path. PASS (plan)

## Project Structure
```
backend/
  ├─ src/
  │   ├─ api/
  │   ├─ services/
  │   ├─ models/
  │   └─ jobs/        # media processing, reconciliation
  └─ tests/
frontend/
  ├─ app/             # pages/components
  └─ tests/
infra/
  ├─ k8s/ or helm/
  └─ ci/
shared/
  └─ types/

specs/1-social-auth-petstore/
  ├─ spec.md
  ├─ plan.md
  └─ tasks.md
```

## Phase Plan (high level)
1. Phase 1 - Setup: repo layout, CI, linting, environment config, database migration tool
2. Phase 2 - Foundational: Auth integration stubs (OAuth flows with test providers), media storage and upload API, basic frontend shell, admin auth + RBAC
3. Phase 3 - Core features: Listing pages, media gallery, care guides, admin CRUD, reservation flow
4. Phase 4 - Polish: Image/video optimization, thumbnails, transcoding, accessibility, responsive UI
5. Phase 5 - Tests & SLOs: Add E2E tests, SLO dashboards, alerts, backups

## Complexity Tracking
- Video processing can be complex: recommend offloading to managed transcoding (e.g., cloud service) to reduce operational overhead.
- Social auth with Apple requires Apple Developer enrollment and special configuration (Apple requires domain association). Plan for integration effort.

## Acceptance Criteria (for plan)
- All critical flows (auth, listing, upload, reservation) have automated tests and pass in CI.
- Admin can manage inventory and media reliably with audit logs.
- Observability metrics and alerts for upload failures and reservation processing.

*** End Plan

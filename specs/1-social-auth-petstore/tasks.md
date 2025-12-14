---
description: "Task list for Social-Auth Petstore feature"
---

# Tasks: Social-Auth Petstore

**Prerequisites**: `spec.md`, `plan.md`

## Phase 1: Setup (Shared Infrastructure)
- [ ] T001 Initialize monorepo structure (backend/, frontend/, infra/, shared/)
- [ ] T002 Add CI pipeline: lint, unit tests, build artifacts
- [ ] T003 Configure environment management and secrets handling
- [ ] T004 Setup PostgreSQL in dev and CI; configure migrations (e.g., Flyway/Knex/TypeORM)
- [ ] T005 Configure object storage bucket and CDN for media (dev/test placeholders)

## Phase 2: Foundational (Blocking Prerequisites)
- [ ] T006 [P] Implement OAuth scaffolding for Google, Facebook, Apple (env vars, redirect endpoints)
- [ ] T007 [P] Implement email/password signup with email verification (fallback auth)
- [ ] T008 Implement RBAC core (roles: Admin, Editor, Viewer)
- [ ] T009 Implement media upload API and storage integration (images/videos)
- [ ] T010 [P] Add background job runner for media processing (transcoding, thumbnails)
- [ ] T011 Add observability hooks: logging, basic metrics for auth and uploads

## Phase 3: Core Feature Implementation (P1 stories)
### User Story 1: Browse & Learn
- [ ] T012 Implement public listing API (paginated)
- [ ] T013 Implement frontend listing page and search/filter UI
- [ ] T014 Implement media gallery component (images + video thumbnails)
- [ ] T015 Implement care guide rendering and PDF download support

### User Story 2: Social Login & Registration
- [ ] T016 Integrate Google OAuth end-to-end and tests
- [ ] T017 Integrate Facebook OAuth end-to-end and tests
- [ ] T018 Integrate Apple Sign In (domain association) and tests
- [ ] T019 Implement account creation flow and session handling on frontend

### User Story 3: Owner/Adopter Guidance
- [ ] T020 Implement CareGuide model, editor in admin UI, and PDF export
- [ ] T021 Add versioning/audit for care guide changes

### User Story 4: Admin Inventory & Media Management
- [ ] T022 Implement admin CRUD for PetListing
- [ ] T023 Implement multi-file upload UI with progress for images/videos
- [ ] T024 Implement upload retry/resume and size/format validation
- [ ] T025 Implement reservation management UI and notification hooks

## Phase 4: Polish & Cross-Cutting
- [ ] T026 Implement image optimization and responsive sources (srcset)
- [ ] T027 Implement video transcoding pipeline and adaptive streaming (HLS) if needed
- [ ] T028 Accessibility audit and fixes
- [ ] T029 Performance tuning for listing page load times

## Phase 5: Tests, Observability, & Release
- [ ] T030 Add E2E tests covering login, listing, upload, reservation
- [ ] T031 Configure SLOs and alerts for listing availability and upload processing
- [ ] T032 Create release checklist and run a staging smoke test

## Notes
- Mark [P] tasks as parallelizable where possible.  
- Each task should include tests that fail first (TDD) before implementation.  

*** End Tasks

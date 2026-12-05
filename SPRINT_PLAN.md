# LeafIQ Product Backlog and Sprint Plan

Document for Jira task **LIQ-10: Finalize Product Backlog and Sprint Planning for LeafIQ**.

> **Reconciliation, Verification & Scope Notices:**
> - **Alignment:** Derived from [README.md](./README.md), [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) (`LIQ-2`), [PRODUCT_VISION.md](./PRODUCT_VISION.md) (`LIQ-3`), [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) (`LIQ-4`), [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) (`LIQ-5`), [MVP_SCOPE.md](./MVP_SCOPE.md) (`LIQ-6`), [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md) (`LIQ-7`), [UI_UX_DESIGN.md](./UI_UX_DESIGN.md) (`LIQ-8`), [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) (`LIQ-9`), and [CONTRIBUTING.md](./CONTRIBUTING.md) (`LIQ-9`).
> - **Proposed Roadmap & Pending Jira Reconciliation:** No Jira CSV export or backlog snapshot file exists in this repository. Accordingly, Sprints 1–9 below represent a **proposed sprint roadmap** whose reconciliation with the live LeafIQ Jira backlog is **pending**. Existing approved Jira sprint assignments and identifiers take precedence once verified in Jira.
> - **No Fabricated Estimates or Metrics:** Unknown sprint dates, story points, team velocity, and available capacity are marked **TBD**. All performance and ML accuracy numbers referenced from `LIQ-5` are **proposed quality targets**, not verified measurements.
> - **Scope Fidelity:** Optional **Should Have** features (Sprint 7) and **Could Have** features (`MVP_SCOPE.md`) are **not** promoted to mandatory **Must Have** MVP requirements.
> - **Zero-Cost Budget:** All sprint execution, tooling, testing, and deployment must maintain a **\$0 paid service budget**.

---

## 1. Introduction

LeafIQ is an AI-powered Android mobile application designed to help paddy farmers screen crop leaf diseases through image-based analysis using a React Native (Expo + TypeScript + Expo Router) client, local `AsyncStorage` persistence, a local Python FastAPI REST backend, and a FastAI/PyTorch `ResNet18` baseline model (subject to model validation).

With foundational planning, architecture, UI/UX design, and monorepo standards established in Sprint 1 (`LIQ-2`–`LIQ-10`), this document defines the Agile backlog management framework, the proposed 9-sprint execution roadmap, requirement traceability, quality gates, and Sprint 1 closure / Sprint 2 readiness checklists.

---

## 2. Project Objectives

1. Deliver a functional, zero-cost Android APK + local FastAPI MVP enabling paddy leaf image screening (`Must Have` scope in `MVP_SCOPE.md`).
2. Validate all pending local Windows toolchain dependencies (`Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, Gradle, Expo, FastAI, PyTorch) before full feature implementation.
3. Validate the `ResNet18` baseline model rigorously on an independent, leakage-free held-out dataset without fabricating accuracy or diagnostic guarantees.
4. Execute disciplined Agile sprints using GitHub, GitHub CLI (`gh`), Jira, and Google Antigravity in compliance with [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md).

---

## 3. Agile Development Methodology

LeafIQ follows an **iterative Agile (Scrum-inspired) delivery model** tailored to a single monorepo and zero-cost solo/small-team workflow:

- **Sprint Cadence:** Sequential, goal-oriented sprints (`Sprint 1` through `Sprint 9`; exact sprint duration and calendar dates **TBD**).
- **Incremental Integration:** Every Jira task (`LIQ-XX`) is implemented on a dedicated task branch (`LIQ-XX-task-description`), manually reviewed, tested, and merged into `main` via pull request.
- **Quality-First Progression:** Technical prerequisites (toolchain compatibility in Sprint 2; ML artifact validation in Sprint 3) act as explicit entry gates before downstream feature sprints.

---

## 4. Product Backlog Organization

Backlog items in Jira are structured into a standard four-tier hierarchy:

| Issue Type | Purpose in LeafIQ | Examples / Scope |
| --- | --- | --- |
| **Epic** | High-level thematic milestone spanning one or more sprints | Project Foundation, Environment & Scaffolding, ML Pipeline, FastAPI Backend, Mobile UI, Integration, QA & Release |
| **Story** | User-facing capability (`US-001`–`US-006` in `FUNCTIONAL_REQUIREMENTS.md`) | Leaf Capture & Upload, Disease Prediction & Honest Result Display, Local Scan History (`Should Have`) |
| **Task** | Concrete technical, documentation, or setup work item (`LIQ-XX`) | `LIQ-2`–`LIQ-10`, Repo Init, Endpoint Implementation, Model Validation, APK Build |
| **Bug** | Defect discovered during testing, integration, or manual review | Validation bypass, Android back-stack error, layout clipping under font scaling |

### Backlog Refinement & Scope Change Management
- **Backlog Refinement:** Before each upcoming sprint, upcoming tasks are reviewed to confirm acceptance criteria, dependencies, `TBD` constants, and alignment with `MVP_SCOPE.md`.
- **Technical Debt Management:** Refactors or toolchain/lint debt identified during a sprint are logged as explicit backlog tasks and scheduled alongside feature work rather than hidden inside unrelated PRs.
- **Bug Prioritization:** Critical/High bugs blocking **Must Have** workflows, security/privacy (`NFR-010`–`NFR-014`), or APK builds take priority over **Should Have** / **Could Have** enhancements.
- **Scope Change Management:** Promoting a **Could Have** item (e.g., Dark Mode, Sharing Results, Enhanced Image Quality Checks) or expanding beyond `MVP_SCOPE.md` requires formal FR/NFR updates and explicit backlog re-prioritization—never silent scope expansion.

---

## 5. Backlog Prioritization

Prioritization strictly follows the **MoSCoW** framework defined in [MVP_SCOPE.md](./MVP_SCOPE.md):

| Priority Level | Treatment in Sprint Roadmap |
| --- | --- |
| **Must Have** | Mandatory for MVP release (Sprints 1–6 core + Sprints 8–9 validation & APK release). |
| **Should Have** | Targeted in **Sprint 7** (`FR-011` verified guidance, `FR-012`–`FR-014` local `AsyncStorage` history, `FR-019` preferences) **only if approved and capacity permits** without compromising Must Have quality. |
| **Could Have** | Deferred/stretch candidates (`FR-020` Telugu localization, Dark mode, Sharing prediction results, Enhanced image quality checks); not scheduled into mandatory MVP sprints. |
| **Won't Have (MVP)** | Explicitly excluded (User auth, Cloud DB, Multi-crop, AI chatbot, Weather API, iOS app, Offline ML inference, Paid cloud infrastructure). |

---

## 6. Requirement Traceability

Mapping of existing Functional Requirements (`FR-001`–`FR-020`) and Non-Functional Requirements (`NFR-001`–`NFR-025`) to proposed implementation and verification sprints:

### 6.1 Functional Requirement Sprint Mapping

| FR ID | Summary | MoSCoW (`LIQ-6`) | Primary Implementation Sprint(s) | Verification Sprint(s) |
| --- | --- | --- | --- | --- |
| `FR-001` | Capture leaf images via device camera | Must Have | Sprint 5 | Sprints 6, 8, 9 |
| `FR-002` | Select leaf images from gallery | Must Have | Sprint 5 | Sprints 6, 8, 9 |
| `FR-003` | Validate image formats & file sizes | Must Have | Sprint 4 (backend), Sprint 5 (client) | Sprints 4, 6, 8 |
| `FR-004` | Preprocess images per ML model spec | Must Have | Sprint 3, Sprint 4 | Sprints 3, 4, 8 |
| `FR-005` | Predict supported paddy diseases | Must Have | Sprint 3, Sprint 4 | Sprints 3, 4, 6, 8 |
| `FR-006` | Identify healthy leaves (if model supports) | Must Have (Conditional) | Sprint 3, Sprint 4, Sprint 6 | Sprints 3, 6, 8 |
| `FR-007` | Display predicted disease name | Must Have | Sprint 6 | Sprints 6, 8 |
| `FR-008` | Display non-diagnostic confidence score | Must Have | Sprint 6 | Sprints 6, 8 |
| `FR-009` | Handle uncertain / low-confidence predictions | Must Have | Sprint 3, Sprint 6 | Sprints 3, 6, 8 |
| `FR-010` | Display disease descriptions & symptoms | Must Have | Sprint 6 (or Sprint 4 optional API) | Sprints 6, 8 |
| `FR-011` | Display verified disease management guidance | Should Have | Sprint 7 (if approved) | Sprints 7, 8 |
| `FR-012` | Save scan results using `AsyncStorage` | Should Have | Sprint 7 (if approved) | Sprints 7, 8 |
| `FR-013` | View previous scan results | Should Have | Sprint 7 (if approved) | Sprints 7, 8 |
| `FR-014` | Delete previous scan results | Should Have | Sprint 7 (if approved) | Sprints 7, 8 |
| `FR-015` | Navigation between application screens | Must Have | Sprint 5 | Sprints 5, 6, 8, 9 |
| `FR-016` | Handle backend connectivity failures | Must Have | Sprint 6 | Sprints 6, 8, 9 |
| `FR-017` | Handle invalid images & prediction failures | Must Have | Sprint 4, Sprint 6 | Sprints 4, 6, 8 |
| `FR-018` | Request & manage camera/gallery permissions | Must Have | Sprint 5 | Sprints 5, 8, 9 |
| `FR-019` | Manage application preferences | Should Have | Sprint 7 (if approved) | Sprints 7, 8 |
| `FR-020` | Regional language support (Telugu candidate) | Could Have | Post-MVP (externalized `i18n` prep only) | Deferred |

### 6.2 Non-Functional Requirement Sprint Mapping

| NFR IDs | Quality Domain | Primary Enforcement Sprint(s) | Verification Gate Sprint(s) |
| --- | --- | --- | --- |
| `NFR-001` – `NFR-004` | Performance (3s cold start, 5s prediction targets, preprocessing, RAM/CPU) | Sprints 2, 3, 4, 5, 6 | Sprint 8, Sprint 9 |
| `NFR-005` – `NFR-006` | ML Quality (`>= 90%` accuracy target subject to validation, macro F1, leakage, OOD/uncertainty) | Sprint 3 | Sprint 3, Sprint 8, Sprint 9 |
| `NFR-007` – `NFR-009` | Reliability (graceful errors, timeout/retry recovery, `AsyncStorage` integrity) | Sprints 4, 6, 7 | Sprint 8, Sprint 9 |
| `NFR-010` – `NFR-012` | Security (upload validation, dev HTTP vs prod HTTPS, `0` critical vulns, no secrets) | Sprints 2, 4, 6, 9 | Sprint 8, Sprint 9 |
| `NFR-013` – `NFR-014` | Privacy (ephemeral server images, EXIF strip, minimal data/permissions) | Sprints 4, 5, 7 | Sprint 8, Sprint 9 |
| `NFR-015` – `NFR-016` | Usability & Accessibility (`<= 3` steps, `>= 48 dp`, WCAG AA contrast, font scaling) | Sprints 5, 6, 7 | Sprint 8 |
| `NFR-017` – `NFR-018` | Compatibility (Android APK & pending `LIQ-2` toolchain checks) | Sprint 2, Sprint 9 | Sprint 2, Sprint 8, Sprint 9 |
| `NFR-019` – `NFR-023` | Maintainability, Testability (`>= 80%` coverage target), Scalability, Portability | Sprints 1–8 (`LIQ-9` + tests) | Sprint 8, Sprint 9 |
| `NFR-024` – `NFR-025` | Zero-cost `$0` budget & network/battery/storage efficiency | All Sprints (1–9) | Sprint 8, Sprint 9 |

---

## 7. Sprint Planning Methodology

1. **Confirm Prerequisites:** Verify exit criteria and compatibility gates from preceding sprints.
2. **Reconcile with Jira:** Pull active sprint tasks from the LeafIQ Jira board (never duplicate existing issues).
3. **Verify Dependencies & Critical Path:** Sequence tasks so blocking interfaces (schemas, model transforms, API routes) precede dependent integration.
4. **Assign Realistic Scope:** Commit **Must Have** work before optional **Should Have** items (`TBD` capacity/story points).
5. **Define Exit Gates:** Agree on testable acceptance criteria and required local/PR checks before starting sprint implementation.

---

## 8. Sprint 1 Plan

- **Sprint Number:** Sprint 1 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Project Foundation and Planning
- **Sprint Objective:** Establish the verified environment baseline, product vision, requirements, MVP scope, system architecture, UI/UX design, repository structure, and Agile sprint plan.
- **Scope:** Planning, architecture, UX specification, governance standards, and monorepo scaffolding without application code or dependencies.
- **Entry Criteria:** LeafIQ GitHub repository initialized; Jira project accessible; local Windows workstation available.
- **Planned Tasks:**
  - Jira and GitHub integration verification.
  - Development environment validation.
  - Product vision and objectives.
  - Functional requirements specification.
  - Non-functional requirements specification.
  - MVP scope finalization.
  - System architecture design.
  - Application wireframes and user flows.
  - Repository structure and development standards.
  - Product backlog and sprint planning.
- **Existing Jira Issue References (Verified in Repo/Git History):**
  - `LIQ-2` (Development setup — `DEVELOPMENT_SETUP.md`)
  - `LIQ-3` (Product vision — `PRODUCT_VISION.md`)
  - `LIQ-4` (Functional requirements — `FUNCTIONAL_REQUIREMENTS.md`)
  - `LIQ-5` (Non-functional requirements — `NON_FUNCTIONAL_REQUIREMENTS.md`)
  - `LIQ-6` (MVP scope — `MVP_SCOPE.md`)
  - `LIQ-7` (System architecture — `SYSTEM_ARCHITECTURE.md`)
  - `LIQ-8` (UI/UX design — `UI_UX_DESIGN.md`)
  - `LIQ-9` (Repository structure & standards — `DEVELOPMENT_STANDARDS.md`, `CONTRIBUTING.md`, etc.)
  - `LIQ-10` (Sprint plan — `SPRINT_PLAN.md`, current task)
  - `LIQ-122` (Observed in git commit `c158621 LIQ-122: Verify Jira-GitHub integration` merged to `main`; live Jira board verification still **pending**).
- **Dependencies:** Sequential refinement from vision -> FR/NFR -> MVP scope -> architecture -> UI/UX -> repo standards -> sprint plan.
- **Expected Deliverables:** Root documentation suite (`DEVELOPMENT_SETUP.md`, `PRODUCT_VISION.md`, `FUNCTIONAL_REQUIREMENTS.md`, `NON_FUNCTIONAL_REQUIREMENTS.md`, `MVP_SCOPE.md`, `SYSTEM_ARCHITECTURE.md`, `UI_UX_DESIGN.md`, `DEVELOPMENT_STANDARDS.md`, `CONTRIBUTING.md`, `README.md`, `SPRINT_PLAN.md`), `.gitignore`, `.editorconfig`, `.gitattributes`, `.github/PULL_REQUEST_TEMPLATE.md`, and scaffolded `.gitkeep` directories.
- **Acceptance Criteria:** All Sprint 1 documents reviewed, consistent across requirements/scope/architecture, merged into `main`, and zero application code/paid services introduced.
- **Exit Criteria:** `SPRINT_PLAN.md` (`LIQ-10`) manually reviewed and merged into `main`; Jira tasks reconciled and updated.
- **Risks:** Live Jira board statuses/IDs not yet reconciled with repo; `LIQ-2` toolchain compatibility still pending into Sprint 2.
- **Testing Requirements:** Manual document cross-checks, `.gitignore` rule verification, Markdown/Mermaid review.
- **Definition of Done:** All Sprint 1 PRs merged into `main`, manual review complete, Jira issues updated.

---

## 9. Sprint 2 Plan

- **Sprint Number:** Sprint 2 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Development Environment and Initialization
- **Sprint Objective:** Resolve outstanding `LIQ-2` toolchain compatibility checks and initialize runnable baseline Expo (frontend) and FastAPI (backend) skeletons with basic test harnesses.
- **Scope:** Compatibility verification, base project initialization (`frontend/`, `backend/`), environment templates (`.env.example`), linters, and smoke tests.
- **Entry Criteria:** Sprint 1 merged into `main`; `DEVELOPMENT_SETUP.md` and `DEVELOPMENT_STANDARDS.md` approved.
- **Planned Tasks:**
  - Validate toolchain compatibility (`Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, Gradle, Expo, React Native, FastAI, PyTorch).
  - Resolve any discovered dependency compatibility issues (`python -m pip` on Windows).
  - Initialize the React Native + Expo + TypeScript + Expo Router application in `frontend/`.
  - Initialize the Python + FastAPI application in `backend/`.
  - Configure development environments (`.env.example`, TypeScript strict mode, ESLint/Prettier, Ruff).
  - Establish basic testing infrastructure (Jest in `frontend/tests/`, Pytest in `backend/tests/`).
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprint 1 completion; local Windows toolchain (`LIQ-2`).
- **Expected Deliverables:** Runnable "hello-world" Expo Android dev build, runnable FastAPI baseline app, pinned `package-lock.json` / `requirements.txt`, `.env.example` templates, passing smoke tests, and updated compatibility record in `DEVELOPMENT_SETUP.md`.
- **Acceptance Criteria:** Clean APK/dev build succeeds without manual workarounds; `tsc --noEmit`, ESLint, Ruff, Jest, and `python -m pytest` execute cleanly; zero secrets committed.
- **Exit Criteria:** All Sprint 2 PRs merged to `main`; outstanding `LIQ-2` compatibility matrix marked Verified (or adjusted versions approved).
- **Risks:** `Node.js 26.13.1`, `JDK 27.0.1.1`, or `android-37.0` incompatibilities with Expo/Gradle; Windows Application Control blocking Python binaries outside `python -m`.
- **Testing Requirements:** Baseline Jest smoke test, `python -m pytest` smoke test, `tsc --noEmit`, lint checks, Android emulator/device launch check.
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 10. Sprint 3 Plan

- **Sprint Number:** Sprint 3 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Machine Learning Model Integration
- **Sprint Objective:** Inspect and validate the trained ML artifact (`resnet18_paddy_baseline.pkl` if available and valid), verify FastAI/PyTorch compatibility, confirm supported classes and preprocessing, and implement safe model loading and inference.
- **Scope:** ML artifact validation, preprocessing pipeline, `no_grad` inference module, class mapping, confidence extraction, uncertainty thresholding, and held-out evaluation.
- **Entry Criteria:** Sprint 2 Python environment (`3.11.9`) initialized; access to model artifact and held-out dataset.
- **Planned Tasks:**
  - Inspect the existing trained model artifact (`resnet18_paddy_baseline.pkl`, not currently present in repo).
  - Validate FastAI and PyTorch compatibility with Python `3.11.9`.
  - Confirm supported disease classes and whether a `Healthy` class (`FR-006`) is supported.
  - Validate image preprocessing (resize, crop, RGB order, normalization, EXIF handling).
  - Implement trusted startup model loading and `no_grad` inference service (`ml/` / `backend/app/services/`).
  - Evaluate model performance and limitations (accuracy, precision, recall, macro F1, per-class metrics, confusion matrix, leakage check, imbalance analysis, OOD/confidence threshold calibration).
  - Establish model versioning and metadata manifest (SHA-256 checksum, version tag).
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprint 2 backend/Python environment; availability of dataset and `resnet18_paddy_baseline.pkl`.
- **Expected Deliverables:** Validated ML inference module, model metadata/version manifest, reproducible evaluation script in `ml/evaluation/`, and documented evaluation report (`NFR-005`, `NFR-006`).
- **Acceptance Criteria:** Startup loads only trusted local artifact (no uploaded `.pkl` endpoints); preprocessing matches training; evaluation report captures all required multi-class metrics and calibrated confidence threshold (`TBD`) without fabricating accuracy.
- **Exit Criteria:** Evaluation report reviewed; inference wrapper passes unit tests; Sprint 3 PRs merged to `main`.
- **Risks:** Missing or pickle-incompatible `.pkl` artifact; dataset leakage or class imbalance preventing `>= 90%` proposed accuracy target; closed-set overconfidence on non-paddy images.
- **Testing Requirements:** Unit tests for preprocessing transforms, class mapping, `is_uncertain` thresholding, and dummy/fixture inference; offline evaluation script on locked held-out test set + negative OOD samples.
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 11. Sprint 4 Plan

- **Sprint Number:** Sprint 4 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Backend Development
- **Sprint Objective:** Build the complete FastAPI REST backend with configuration management, `/health`, strict image upload validation, `/api/v1/predict`, structured schemas, exception handling, and comprehensive backend tests.
- **Scope:** Essential MVP endpoints (`GET /health`, `POST /api/v1/predict`) and optional reference/diagnostic endpoints (`GET /api/v1/diseases`, `GET /api/v1/diseases/{id}`, `GET /api/v1/model/info`) as prioritized.
- **Entry Criteria:** Sprint 2 FastAPI skeleton and Sprint 3 validated ML inference service merged to `main`.
- **Planned Tasks:**
  - Implement backend configuration management (`backend/app/core/` with `.env.example`).
  - Implement `GET /health` endpoint (liveness + model readiness).
  - Implement strict image validation (extension, MIME, magic bytes, file size, pixel dimensions per `NFR-010`).
  - Implement `POST /api/v1/predict` (`multipart/form-data`, EXIF GPS stripping, preprocessing, inference, non-diagnostic disclaimer).
  - Define Pydantic request, response, and structured error schemas (`backend/app/schemas/`).
  - Implement global exception handling (never exposing raw tracebacks).
  - Add backend unit, API integration, and malicious-input security tests (`backend/tests/`).
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprint 2 (`backend/` setup) and Sprint 3 (ML inference & preprocessing specs).
- **Expected Deliverables:** Working local FastAPI server exposing OpenAPI docs, Pydantic schemas, image security validator, ephemeral upload handling, and passing Pytest suite.
- **Acceptance Criteria:** Valid leaf photos return structured prediction JSON; invalid/oversized/corrupted/spoofed files fail with structured `4xx` errors before inference; zero permanent user image storage on server (`NFR-013`).
- **Exit Criteria:** Backend test coverage meets target (`>= 80%` proposed on core logic); PRs merged to `main`.
- **Risks:** Memory spikes on large camera images; mismatches between Pydantic JSON fields and frontend TypeScript contracts; Windows firewall blocking LAN test port.
- **Testing Requirements:** `python -m pytest` unit tests, FastAPI `TestClient` integration tests, decompression-bomb & spoofed-MIME negative security tests, Ruff lint check.
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 12. Sprint 5 Plan

- **Sprint Number:** Sprint 5 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Mobile Application Development
- **Sprint Objective:** Implement the Expo Router navigation shell, Light theme visual design system, accessible reusable UI components, Home, Camera, Gallery selection, Image Preview, and Android permission handling.
- **Scope:** Frontend UI screens (`UI-001`–`UI-005`, `UI-014` info screen) and client-side media/validation services matching `UI_UX_DESIGN.md`.
- **Entry Criteria:** Sprint 2 Expo app initialized; `UI_UX_DESIGN.md` approved.
- **Planned Tasks:**
  - Implement Expo Router navigation structure (`_layout.tsx`, Home, Preview, Results placeholder route, About) without dead optional tabs.
  - Implement the visual design system tokens (`#2E7D32`, `#81C784`, `#F5F9F5`, `#FFFFFF`, `#1B1B1B`, `#616161`, `#D32F2F`, `#F9A825`, typography, `4–32 dp` spacing).
  - Implement accessible reusable UI components (`>= 48 x 48 dp` touch targets, verified WCAG contrast rules).
  - Implement Home screen (`UI-002`) and About LeafIQ screen (`UI-014`).
  - Implement Camera functionality (`UI-003`) and Gallery selection (`UI-004`).
  - Implement Image Preview screen (`UI-005`) with client format/size validation (`FR-003`).
  - Implement just-in-time Camera/Gallery permission handling and App Settings fallback (`FR-018`).
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprint 2 (`frontend/` setup); `UI_UX_DESIGN.md` open decisions resolved (`expo-camera` vs native picker).
- **Expected Deliverables:** Navigable Android mobile UI covering launch, permissions, camera/gallery acquisition, preview/retake, and client pre-validation, plus frontend unit tests.
- **Acceptance Criteria:** Core acquisition flow completes cleanly on Android emulator/device; permission denials (once and permanent) recover cleanly; all buttons `>= 48 dp` and contrast compliant.
- **Exit Criteria:** Frontend lint, TypeScript strict check, and Jest tests pass; PRs merged to `main`.
- **Risks:** Expo camera/image-picker permission differences across Android API levels; layout clipping under enlarged Android font scaling.
- **Testing Requirements:** Jest component/utility unit tests (`imageValidator`, permission state mapping), `tsc --noEmit`, ESLint/Prettier, manual UI walkthrough on compact Android viewport.
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 13. Sprint 6 Plan

- **Sprint Number:** Sprint 6 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Frontend and Backend Integration
- **Sprint Objective:** Connect the Android mobile app to the local FastAPI backend over REST (`multipart/form-data`) and deliver full end-to-end prediction results, disease descriptions/symptoms, uncertainty handling, and connectivity/error recovery.
- **Scope:** Client–server integration (`FR-005`–`FR-010`, `FR-016`, `FR-017`; `UI-006`, `UI-007`, `UI-008`, `UI-009`, `UI-010`).
- **Entry Criteria:** Sprint 4 FastAPI backend and Sprint 5 Mobile UI merged to `main`.
- **Planned Tasks:**
  - Implement typed REST API client (`frontend/services/`) with configurable base URL (`EXPO_PUBLIC_API_BASE_URL` / `adb reverse` / LAN).
  - Connect `Image Preview` (`UI-005`) to `POST /api/v1/predict` and `GET /health`.
  - Implement Prediction Loading state (`UI-006`) with request cancellation and bounded timeout (`NFR-008`).
  - Implement Prediction Results (`UI-007`) and Disease Details (`UI-008`) screens with non-diagnostic confidence framing (`FR-008`) and conditional Healthy leaf handling (`FR-006`).
  - Implement Low-Confidence / Uncertain state (`UI-009`, `FR-009`).
  - Implement Backend Connectivity & Prediction Error handling (`UI-010`, `FR-016`, `FR-017`) with image retention and one-tap Retry.
  - Validate end-to-end disease prediction across Android emulator/device and local FastAPI host.
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprint 4 (API contract & server) and Sprint 5 (UI screens & preview).
- **Expected Deliverables:** Working end-to-end Android-to-FastAPI paddy leaf screening workflow covering all **Must Have** functional flows.
- **Acceptance Criteria:** Real/fixture paddy images traverse mobile -> FastAPI -> ResNet18 -> mobile results; offline/timeout/invalid-image errors recover cleanly without crashes; disclaimers appear on 100% of predictions.
- **Exit Criteria:** End-to-end **Must Have** integration tests pass; PRs merged to `main`.
- **Risks:** `localhost` vs `10.0.2.2` / LAN connectivity confusion; multipart upload formatting quirks on Android React Native `fetch`.
- **Testing Requirements:** Frontend mocked API tests (`Jest`), live local E2E integration tests (`emulator`/`USB` + FastAPI), fault-injection tests (stopped server, timeout, `413`/`415`/`500` responses).
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 14. Sprint 7 Plan

- **Sprint Number:** Sprint 7 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Additional MVP Features (**Should Have** — Conditional on Approval & Capacity)
- **Sprint Objective:** Implement approved **Should Have** enhancements from `MVP_SCOPE.md` without compromising **Must Have** stability or introducing unapproved scope creep.
- **Scope:** Conditional delivery of `FR-011`, `FR-012`, `FR-013`, `FR-014`, and `FR-019` (`UI-011`, `UI-012`, `UI-013`). Optional features not approved remain excluded without dead UI tabs.
- **Entry Criteria:** Sprint 6 **Must Have** core E2E workflow verified and merged; product owner confirmation on which **Should Have** items are approved.
- **Planned Tasks:**
  - Implement verified disease management guidance (`FR-011`) on `UI-007` and `UI-008` (if authoritative agronomic content is verified).
  - Implement local scan history persistence (`FR-012`) using `AsyncStorage` (+ app-private thumbnail URI storage, never raw binary blobs in `AsyncStorage`) if approved.
  - Implement Scan History screen (`UI-011`, `FR-013`) and History Details screen (`UI-012`) with missing-image fallback if approved.
  - Implement confirmation-protected scan deletion (`FR-014`) removing both `AsyncStorage` records and cached thumbnails if approved.
  - Implement Application Preferences / Settings screen (`UI-013`, `FR-019`) with local backend URL configuration and `/health` connection test if approved.
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprint 6 E2E core; curated/verified management guidance text (`FR-011`).
- **Expected Deliverables:** Approved **Should Have** features integrated cleanly into Expo Router and `AsyncStorage` service layer, with unit/persistence tests.
- **Acceptance Criteria:** Saved scans persist across restarts; delete requires confirmation; unapproved **Should Have** / **Could Have** items (e.g., Telugu `FR-020`, Dark Mode) do not leave dead tabs or placeholder toggles.
- **Exit Criteria:** All approved Sprint 7 features tested and merged to `main`.
- **Risks:** Unverified management guidance delaying `FR-011`; `AsyncStorage` bloat if raw camera images are stored instead of compressed thumbnails/URIs.
- **Testing Requirements:** Mocked `AsyncStorage` unit/fault tests (`NFR-009`), restart persistence tests on Android, URL validation tests in Settings.
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 15. Sprint 8 Plan

- **Sprint Number:** Sprint 8 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Testing and Optimization
- **Sprint Objective:** Execute full-system quality assurance across automated tests, ML evaluation, performance, Android compatibility, accessibility, security, privacy, and defect resolution against `NON_FUNCTIONAL_REQUIREMENTS.md`.
- **Scope:** Cross-cutting testing, profiling, auditing, and bug fixing across `frontend/`, `backend/`, and `ml/`.
- **Entry Criteria:** Feature-complete MVP codebase (Sprints 6–7) merged to `main`.
- **Planned Tasks:**
  - Complete frontend unit testing (`>= 80%` core business logic coverage target, `NFR-021`).
  - Complete backend unit & API integration testing (`>= 80%` core logic coverage target, `NFR-021`).
  - Execute end-to-end prediction & error-recovery tests (`NFR-007`, `NFR-008`).
  - Finalize ML held-out model evaluation & calibration review (`NFR-005`, `NFR-006`).
  - Measure cold startup (`<= 3s` target, `NFR-001`) and E2E prediction latency (`<= 5s` target, `NFR-002`) on defined reference hardware (`TBD`).
  - Execute Android compatibility tests across target API levels & screen sizes (`NFR-017`).
  - Execute accessibility audit (`>= 48 dp` touch targets, WCAG contrast, TalkBack, font scaling per `NFR-016`).
  - Conduct security & privacy review (`npm audit`, Python OSS audit, secret scan, least-privilege manifest check, EXIF strip check per `NFR-010`–`NFR-014`).
  - Resolve prioritized defects.
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprints 3–7 deliverables; availability of physical Android test device (`TBD`).
- **Expected Deliverables:** Coverage reports, measured performance/ML evaluation logs (distinct from proposed targets), accessibility & security audit checklists, and bug-fix PRs.
- **Acceptance Criteria:** Zero unresolved critical security vulnerabilities (`NFR-012`); zero P0/P1 functional crashes; all `LIQ-5` quality gates evaluated with honest, measured evidence.
- **Exit Criteria:** QA sign-off and all defect-fix PRs merged to `main`.
- **Risks:** Performance targets (`3s`/`5s`) missed on low-end Android hardware or CPU-only local host; model evaluation revealing underperforming minority classes.
- **Testing Requirements:** Full Jest, Pytest, ML held-out evaluation, Android Profiler / `adb shell am start -W`, Accessibility Scanner, and security/secret scans.
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 16. Sprint 9 Plan

- **Sprint Number:** Sprint 9 *(Proposed — Pending Jira Reconciliation)*
- **Sprint Name:** Deployment and Release
- **Sprint Objective:** Build, verify, and package the release Android APK alongside local FastAPI deployment documentation, release readiness checks, and documented project limitations.
- **Scope:** Android release build configuration, APK generation, physical/emulator verification, user & deployment docs, and final MVP release packaging under \$0 spend.
- **Entry Criteria:** Sprint 8 testing, security/privacy review, and bug fixes merged to `main`.
- **Planned Tasks:**
  - Configure Android release APK build settings (production network security config vs local dev build profile per `NFR-011`, no committed keystores).
  - Generate an installable Android APK (`NFR-017`, `NFR-018`).
  - Validate APK installation (`ADB 37.0.3`) and end-to-end execution on target Android device/emulator.
  - Verify local FastAPI backend connectivity (USB `adb reverse` and local Wi-Fi LAN with configurable URL).
  - Complete Release Readiness Criteria checklist (`MVP_SCOPE.md` Section 15).
  - Prepare end-user documentation and local backend deployment runbook (`docs/`).
  - Record known limitations (network requirement, supported classes, non-diagnostic scope, unverified/deferred items).
  - Tag and prepare final MVP project release on GitHub.
- **Existing Jira Issue References:** `TBD (Pending Jira Reconciliation)`
- **Dependencies:** Sprint 8 QA sign-off; Android SDK/Build Tools/Gradle validated in Sprint 2.
- **Expected Deliverables:** Verified installable Android APK (stored/distributed outside git or via GitHub Releases, `.apk` gitignored in source tree), local backend deployment guide, user guide, release notes, and known-limitations summary.
- **Acceptance Criteria:** Fresh APK installs and executes full scan/error/history flows against local FastAPI backend; \$0 paid service budget verified; release checklist signed off.
- **Exit Criteria:** Release PR merged to `main`; release tag created; Jira epic/sprint closed.
- **Risks:** Gradle/signing keystore configuration mistakes; cleartext HTTP blocked inadvertently during local LAN evaluation if dev vs prod profiles are misconfigured.
- **Testing Requirements:** Clean APK smoke test via `adb install`, camera/gallery permission flow test, local backend prediction & offline-server retry test.
- **Definition of Done:** Criteria in Section 24 satisfied; PRs merged to `main`; Jira updated.

---

## 17. Sprint Dependency Matrix

| Sprint | Depends On | Unblocks | Key Gate / Handoff |
| --- | --- | --- | --- |
| **Sprint 1** (Foundation & Planning) | None | Sprint 2 | Approved specs, monorepo structure, standards |
| **Sprint 2** (Env & Initialization) | Sprint 1 | Sprints 3, 4, 5 | Validated `LIQ-2` toolchain + runnable Expo & FastAPI skeletons |
| **Sprint 3** (ML Integration) | Sprint 2 | Sprint 4, Sprint 6, Sprint 8 | Validated model artifact, preprocessing spec, confidence threshold |
| **Sprint 4** (Backend Development) | Sprints 2, 3 | Sprint 6, Sprint 8 | Working `/health` & `/api/v1/predict` REST contract |
| **Sprint 5** (Mobile UI Development) | Sprint 2 | Sprint 6, Sprint 7 | Navigable screens (`UI-001`–`UI-005`), permissions, client validation |
| **Sprint 6** (Frontend–Backend Integration) | Sprints 4, 5 | Sprint 7, Sprint 8 | End-to-end **Must Have** prediction, uncertainty & error flows |
| **Sprint 7** (Should Have Features) | Sprint 6 | Sprint 8 | Approved `AsyncStorage` history, preferences, verified guidance |
| **Sprint 8** (Testing & Optimization) | Sprints 3–7 | Sprint 9 | Passed NFR quality gates, audits, and bug resolution |
| **Sprint 9** (Deployment & Release) | Sprint 8 | MVP Release | Verified Android APK, local deployment docs, release sign-off |

---

## 18. Implementation Critical Path

```mermaid
flowchart LR
    S1["Sprint 1: Foundation & Planning"] --> S2["Sprint 2: Toolchain Validation & App Init"]
    S2 --> S3["Sprint 3: ML Artifact & Inference"]
    S2 --> S5["Sprint 5: Mobile UI & Permissions"]
    S3 --> S4["Sprint 4: FastAPI Backend"]
    S4 --> S6["Sprint 6: Frontend-Backend E2E Integration"]
    S5 --> S6
    S6 --> S7["Sprint 7: Approved Should Have Features"]
    S6 --> S8["Sprint 8: Testing, ML Eval & Audits"]
    S7 --> S8
    S8 --> S9["Sprint 9: Android APK Build & Release"]
```

**Critical Path:** `Sprint 1 -> Sprint 2 -> Sprint 3 -> Sprint 4 -> Sprint 6 -> Sprint 8 -> Sprint 9` (Sprint 5 runs in parallel with Sprints 3–4 once Sprint 2 initializes the repositories; Sprint 7 runs after Sprint 6 core integration if **Should Have** items are approved).

---

## 19. Project Milestones

```mermaid
flowchart LR
    M1["M1: Sprint 1 - Planning & Standards"] --> M2["M2: Sprint 2 - Toolchain & Skeletons"]
    M2 --> M3["M3: Sprints 3-4 - ML & FastAPI Backend"]
    M3 --> M4["M4: Sprints 5-6 - Mobile UI & E2E Core"]
    M4 --> M5["M5: Sprints 7-8 - Should Haves, QA & Audits"]
    M5 --> M6["M6: Sprint 9 - Android APK Release"]
```

| Milestone | Target Completion | Key Verification |
| --- | --- | --- |
| **M1: Planning & Architecture Baseline** | End of Sprint 1 | `LIQ-2`–`LIQ-10` docs & repo structure merged to `main` |
| **M2: Verified Toolchain & Skeletons** | End of Sprint 2 | `Node 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, Gradle, Expo & FastAPI validated |
| **M3: Validated ML Model & Local API** | End of Sprint 4 | Held-out evaluation complete; `/health` and `/api/v1/predict` passing tests |
| **M4: End-to-End Must Have MVP** | End of Sprint 6 | Full Android-to-FastAPI leaf scan, uncertainty & error recovery working |
| **M5: Feature-Complete MVP & QA Sign-Off** | End of Sprint 8 | Approved Should Haves complete; `LIQ-5` NFR gates & audits passed |
| **M6: MVP Release Candidate** | End of Sprint 9 | Installable Android APK + local backend runbook released at \$0 cost |

---

## 20. Estimation and Capacity Planning

- **Estimation Methodology:** Planning Poker / relative **Fibonacci story points** (`1, 2, 3, 5, 8, 13`; tasks `> 8` split into smaller deliverable Jira subtasks) combined with explicit identification of technical unknowns (`TBD` spikes for `LIQ-2` toolchain checks and `LIQ-3` model compatibility).
- **Sprint Dates & Team Capacity:** Currently **TBD** (pending team schedule confirmation and Jira sprint configuration). No synthetic velocity or dates are assumed.

---

## 21. Jira and GitHub Workflow

```mermaid
flowchart TD
    Plan["Sprint Planning & Refinement"] --> Pick["Select Ready Jira Task (LIQ-XX)"]
    Pick --> Branch["Create Branch from main (LIQ-XX-task-description)"]
    Branch --> Impl["Implement via Google Antigravity (Scoped to LIQ-XX)"]
    Impl --> Test["Run Local Checks (Lint, TypeCheck, Tests)"]
    Test --> Review["Manual Diff Review (git status / git diff)"]
    Review --> Commit["Commit (LIQ-XX Short description) & Push"]
    Commit --> PR["Create PR via GitHub CLI (gh pr create)"]
    PR --> Check["Code Review & Required Checks"]
    Check -->|Changes Needed| Impl
    Check -->|Approved| Merge["Merge to main & Delete Task Branch"]
    Merge --> Jira["Update Jira Status -> Done"]
    Jira --> Retro["Sprint Review & Retrospective"]
```

---

## 22. AI-Assisted Development Workflow

Consistent with [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) Section 27 and [CONTRIBUTING.md](./CONTRIBUTING.md):

1. **Context Loading:** Before writing code or docs, Google Antigravity reads `DEVELOPMENT_SETUP.md`, `DEVELOPMENT_STANDARDS.md`, `MVP_SCOPE.md`, `SYSTEM_ARCHITECTURE.md`, `UI_UX_DESIGN.md`, and `SPRINT_PLAN.md`.
2. **Branch Safety Check:** Verify `git branch --show-current`; stop if on `main` or if unexpected uncommitted changes exist.
3. **Strict Task Scoping:** Implement only the assigned `LIQ-XX` issue; do not introduce unapproved dependencies, paid tools, or unrelated refactors.
4. **Honesty & Security Guardrails:** Report conflicts/assumptions upfront; never expose secrets/IPs; never fabricate test passes or ML accuracy.
5. **Human-in-the-Loop Gate:** Stop before `git commit`, `git push`, or `git merge` and provide a structured summary of modified files and observed verification output for manual review.

---

## 23. Definition of Ready

A Jira task (`LIQ-XX`) may enter an active sprint only when:
1. Clear description, scope, and testable acceptance criteria exist in Jira.
2. Alignment with `MVP_SCOPE.md`, `SYSTEM_ARCHITECTURE.md`, and `UI_UX_DESIGN.md` is confirmed.
3. Upstream blocking dependencies and required inputs (e.g., dataset, API schema, design tokens) are resolved or explicitly scoped.
4. Estimated effort (`TBD` story points) fits cleanly within a single sprint.

---

## 24. Definition of Done

A Jira task or sprint deliverable is **Done** only when all 9 criteria from [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) are met:
1. Jira acceptance criteria are satisfied.
2. Changes are limited to the assigned scope.
3. Relevant documentation is updated.
4. Applicable tests have passed.
5. Security and privacy requirements are satisfied.
6. Changes have been manually reviewed.
7. Required pull request checks have passed.
8. Pull request has been merged into `main`.
9. Jira status has been updated.

---

## 25. Testing and Quality Gates

| Quality Gate (`LIQ-5` & `LIQ-6`) | Proposed Target / Policy | Verification Method | Status |
| --- | --- | --- | --- |
| **Functional Completeness** | 100% of **Must Have** FRs (`FR-001`–`FR-010`, `FR-015`–`FR-018`) + approved **Should Haves** | E2E & acceptance test checklist | Pending Implementation |
| **Model Evaluation (`NFR-005`)** | Proposed `>= 90%` held-out accuracy (subject to feasibility); precision, recall, macro F1, per-class metrics, confusion matrix, leakage & imbalance checks | Reproducible offline evaluation script on locked held-out test set | Pending Validation |
| **Prediction Reliability (`NFR-006`)** | Calibrated low-confidence threshold (`TBD`), OOD negative tests, non-diagnostic disclaimer on 100% of predictions | Threshold sweep, OOD batch, UI inspection | Pending Calibration |
| **Error Handling (`NFR-007`, `NFR-008`)** | Zero unhandled crashes across fault scenarios; bounded HTTP timeout; image retained on Retry | Automated negative tests + manual fault injection | Pending Implementation |
| **Performance (`NFR-001`, `NFR-002`)** | Proposed targets: `<= 3s` cold start; `<= 5s` E2E prediction on reference hardware (`TBD`) | Android Profiler / `adb shell am start -W` + client-backend timing | Proposed Target |
| **Automated Coverage (`NFR-021`)** | Proposed `>= 80%` core business logic coverage (frontend & backend) | Jest coverage + `python -m pytest --cov` | Proposed Target |
| **Security & Privacy (`NFR-010`–`NFR-014`)** | `0` unresolved critical vulnerabilities; `0` secrets in GitHub; magic-byte/size/pixel validation; EXIF strip; dev HTTP vs prod HTTPS | `npm audit`, Python OSS audit, secret scan, manifest & upload tests | Pending Implementation |
| **Accessibility (`NFR-016`)** | `>= 48 x 48 dp` touch targets, WCAG AA contrast rules (`UI_UX_DESIGN.md`), font scaling, TalkBack labels | Accessibility Scanner + manual TalkBack check | Pending Implementation |
| **Android APK & Backend Connectivity (`NFR-017`, `NFR-018`)** | Clean APK install via `adb`, verified USB/LAN backend connectivity | Physical/emulator APK smoke test | Pending Toolchain Check |
| **Documentation Completeness** | All specs, deployment guide, user guide, and known limitations current | Manual doc review | Ongoing |
| **Zero-Paid-Service Budget (`NFR-024`)** | **\$0** paid tools, cloud hosting, or APIs | License & dependency BOM audit | Active Policy |

---

## 26. Release Readiness Criteria

Before tagging and distributing the Sprint 9 MVP Android APK:
1. All Sprint 8 quality gates (Section 25) have **measured, documented pass evidence** (no proposed targets passed off as measured facts).
2. All outstanding `LIQ-2` toolchain compatibility checks (`Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, Gradle, Expo, FastAI, PyTorch) are resolved and documented.
3. Physical Android device testing is completed against the local FastAPI backend.
4. Known limitations (network access required for predictions, supported classes only, informational-only framing) are clearly published in release notes and `UI-014`.

---

## 27. Risk Register

| Risk ID | Risk Description | Likelihood / Impact | Mitigation Strategy | Target Sprint(s) |
| --- | --- | --- | --- | --- |
| **RSK-01** | `Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, or `Build Tools 36.0.0` incompatible with Expo/React Native/Gradle | High / High | Run compatibility smoke build first in Sprint 2; document any required version pins before feature work. | Sprint 2 |
| **RSK-02** | `resnet18_paddy_baseline.pkl` missing, corrupt, or incompatible with Python `3.11.9` / FastAI / PyTorch | High / High | Inspect and validate artifact in Sprint 3; keep safe startup loading and prepare retraining script in `ml/training/` if needed. | Sprint 3 |
| **RSK-03** | Dataset leakage, class imbalance, or poor OOD handling prevents reliable predictions | Medium / High | Enforce leaf-grouped splits, macro F1 & confusion matrix review, and conservative `is_uncertain` threshold (`NFR-005`, `NFR-006`). | Sprints 3, 8 |
| **RSK-04** | Jira backlog mismatch (live Jira sprints/IDs differ from proposed roadmap) | Medium / Medium | Reconcile live Jira board manually before Sprint 2 starts; preserve existing Jira IDs and never duplicate issues. | Sprint 1 Exit / Sprint 2 Entry |
| **RSK-05** | Windows Application Control blocks `pip.exe` or scripts | Medium / Medium | Standardize all Python tooling on `python -m pip`, `python -m pytest`, `python -m ruff`. | Sprints 2–9 |
| **RSK-06** | Local network / `localhost` confusion blocks physical Android testing | Medium / Medium | Support configurable backend URL (`EXPO_PUBLIC_API_BASE_URL` / Settings) and `adb reverse` documentation. | Sprints 6, 9 |
| **RSK-07** | Scope creep from **Should Have** / **Could Have** features delays **Must Have** MVP | Medium / High | Gate Sprint 7 strictly behind Sprint 6 Must Have completion; keep Could Haves out of MVP. | Sprints 5–7 |

---

## 28. Cost Management

- **Budget Target:** **\$0 (Zero)** across development, testing, ML training/evaluation, version control, project management, and deployment (`NFR-024`).
- **Permitted Stack Only:** Open-source libraries, local FastAPI execution, standalone Android APK, GitHub free tier, Jira free tier, Google Antigravity, and optional GitHub CLI.
- **Cost Gate:** Any task or PR introducing paid cloud services, metered APIs, or commercial licenses is rejected automatically during PR review.

---

## 29. Sprint Review and Retrospective Process

- **Sprint Review (End of Each Sprint):**
  - Demonstrate completed working artifacts (docs in Sprint 1, runnable skeletons in Sprint 2, model metrics in Sprint 3, live API/UI/APK in Sprints 4–9) against Sprint Acceptance Criteria.
  - Record only **observed, verified** results—never unverified claims.
  - Confirm backlog adjustments for the next sprint.
- **Sprint Retrospective (End of Each Sprint):**
  - Review what went well, bottlenecks (e.g., toolchain friction, Antigravity workflow adjustments, testing gaps), and concrete process improvements for the next sprint.

---

## 30. Sprint 1 Closure Checklist

- [x] `DEVELOPMENT_SETUP.md` (`LIQ-2`), `PRODUCT_VISION.md` (`LIQ-3`), `FUNCTIONAL_REQUIREMENTS.md` (`LIQ-4`), `NON_FUNCTIONAL_REQUIREMENTS.md` (`LIQ-5`), `MVP_SCOPE.md` (`LIQ-6`), `SYSTEM_ARCHITECTURE.md` (`LIQ-7`), `UI_UX_DESIGN.md` (`LIQ-8`), `DEVELOPMENT_STANDARDS.md` & `CONTRIBUTING.md` (`LIQ-9`) created.
- [ ] `SPRINT_PLAN.md` (`LIQ-10`) manually reviewed, committed, PR created via `gh`, and merged into `main`.
- [ ] Reconcile live Jira Sprint 1–9 issues and confirm Jira–GitHub integration status on the Jira board (`LIQ-122` commit exists in Git; live Jira confirmation pending).
- [ ] Update Sprint 1 Jira task statuses to **Done** after PR merges.

---

## 31. Sprint 2 Readiness Checklist

Before starting Sprint 2 implementation tasks:
- [ ] All Sprint 1 PRs (including `LIQ-10`) are merged into up-to-date `main`.
- [ ] Live Jira Sprint 2 tasks are reconciled, assigned real `LIQ-XX` keys, and meet Definition of Ready.
- [ ] Local Windows workstation tools (`Git 2.56.1`, `Python 3.11.9`, `python -m pip`, `Node.js 26.13.1`, `npm 11.20.0`, `JDK 27.0.1.1`, `ANDROID_HOME`, `ADB 37.0.3`, `gh` CLI) are accessible in the developer terminal.
- [ ] Sprint 2 starts with explicit compatibility spike/validation for `Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, Expo, React Native, Gradle, FastAI, and PyTorch.

---

## 32. Assumptions and Unresolved Decisions

### Assumptions
- Developers have access to a Windows workstation capable of running local FastAPI inference and building Android APKs without paid cloud runners.
- An independent held-out paddy dataset and `resnet18_paddy_baseline.pkl` (or training dataset to produce/validate a ResNet18 baseline) will be made available by Sprint 3.
- Free tiers of GitHub and Jira remain sufficient for project lifecycle tracking.

### Unresolved Decisions & Pending Prerequisites
1. **Jira Backlog Reconciliation:** Map exact Jira issue IDs (`LIQ-XX`), priorities, story points (`TBD`), and sprint dates (`TBD`) from the live Jira project into this roadmap without creating duplicate issues.
2. **Jira–GitHub Integration Verification:** Confirm on the live Jira board that branch/PR/commit links (`LIQ-122` and `LIQ-2`–`LIQ-10`) sync properly in Jira.
3. **Outstanding `LIQ-2` Toolchain Compatibility:** Validate `Node.js 26.13.1`, `Java JDK 27.0.1.1`, `Android SDK android-37.0`, `Android Build Tools 36.0.0`, Expo, React Native, and Gradle compatibility.
4. **ML Prerequisites:** Validate FastAI & PyTorch compatibility, `resnet18_paddy_baseline.pkl` validity, supported paddy disease classes (`FR-005`, `FR-006`), calibrated confidence threshold (`FR-009`), and actual held-out model performance (`NFR-005`).
5. **Physical Android Device & Scope Approvals:** Confirm physical Android device availability for Sprint 8/9 testing, `SYSTEM_ARCHITECTURE.md` Section 21 sync with `LIQ-9` (`frontend/` vs `mobile/`), and which **Should Have** items in Sprint 7 are approved for MVP delivery.

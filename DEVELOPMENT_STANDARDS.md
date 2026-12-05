# LeafIQ Development Standards

Document for Jira task **LIQ-9: Establish Repository Structure and Development Standards for LeafIQ**.

> **Alignment & Verification Notices:**
> - Grounded in [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) (`LIQ-2`), [PRODUCT_VISION.md](./PRODUCT_VISION.md) (`LIQ-3`), [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) (`LIQ-4`), [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) (`LIQ-5`), [MVP_SCOPE.md](./MVP_SCOPE.md) (`LIQ-6`), and [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md) (`LIQ-7`). (`UI_UX_DESIGN.md` was authored under `LIQ-8` and is pending merge to `main`.)
> - **Pending Compatibility:** Toolchain compatibility checks (`Node.js 26.13.1`, `Java JDK 27.0.1.1`, `Android SDK android-37.0`, `Android Build Tools 36.0.0`, Gradle, React Native/Expo, FastAI/PyTorch) remain **pending validation** (`NFR-018`).
> - **Windows Python Constraint:** Windows Application Control blocks `pip.exe`; always invoke Python tooling via `python -m pip` (and `python -m pytest`, `python -m ruff`, etc.).

---

## 1. Introduction and Purpose

LeafIQ is an AI-powered Android mobile application designed to assist paddy farmers with image-based leaf disease screening under a strict zero-cost budget. This document defines the engineering standards, monorepo structure, Git/Jira workflow, language-specific coding rules, testing and security requirements, and AI-assisted development rules governing all contributions to the LeafIQ repository.

---

## 2. Repository Architecture

LeafIQ uses a **single monorepo** (`LeafIQ/`) containing four primary functional areas—`frontend/`, `backend/`, `ml/`, and `docs/`—plus repository-level governance files (`.github/`, `.gitignore`, `.editorconfig`, `.gitattributes`, and root planning/specification documents).

```text
LeafIQ/
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/               # Placeholder (.gitkeep); executable CI added later
├── backend/
│   ├── app/
│   │   ├── api/                 # FastAPI route handlers
│   │   ├── core/                # App config, settings, logging, exception handlers
│   │   ├── schemas/             # Pydantic request/response/error schemas
│   │   └── services/            # Image validation, preprocessing, ML inference wrappers
│   └── tests/                   # Pytest unit, integration & security input tests
├── docs/
│   ├── api/                     # Future OpenAPI/REST contract supplements
│   └── architecture/            # Future architecture diagrams & ADRs
├── frontend/
│   ├── app/                     # Expo Router screens and layouts
│   ├── assets/                  # App icons, splash assets, static images
│   ├── components/              # Reusable accessible React Native UI components
│   ├── constants/               # Design tokens, disease catalog, i18n strings
│   ├── hooks/                   # Custom React hooks
│   ├── services/                # REST client, media/permissions, AsyncStorage wrappers
│   ├── tests/                   # Jest unit & component tests
│   ├── types/                   # Shared TypeScript interfaces & API types
│   └── utils/                   # Pure formatting & client validation helpers
├── ml/
│   ├── evaluation/              # Held-out evaluation, confusion matrix & OOD scripts
│   ├── models/                  # Local trusted model artifacts (binary weights gitignored)
│   ├── notebooks/               # Exploratory experiments (never production inference)
│   └── training/                # Reproducible training & split-generation scripts
├── .editorconfig
├── .gitattributes
├── .gitignore
├── CONTRIBUTING.md
├── DEVELOPMENT_SETUP.md
├── DEVELOPMENT_STANDARDS.md
├── FUNCTIONAL_REQUIREMENTS.md
├── MVP_SCOPE.md
├── NON_FUNCTIONAL_REQUIREMENTS.md
├── PRODUCT_VISION.md
├── README.md
└── SYSTEM_ARCHITECTURE.md
```

> **Note on `.gitkeep` Placeholders:** Empty directories contain `.gitkeep` solely so Git tracks the directory structure prior to app initialization. When initializing Expo (`frontend/app/`) or Python packages (`backend/`), verify that `.gitkeep` does not conflict with Expo Router route discovery or tooling—remove `.gitkeep` from any directory once real tracked files are added there.

---

## 3. Directory Responsibilities

| Directory | Responsibility |
| --- | --- |
| `frontend/app/` | Expo Router file-based navigation layouts and screen routes (`index`, `preview`, `result`, etc.). |
| `frontend/components/` | Reusable, accessible functional UI components (`>= 48 x 48 dp` touch targets). |
| `frontend/services/` | API HTTP client, runtime permissions/media pickers, `AsyncStorage` persistence wrappers. |
| `frontend/hooks/` | Reusable React hooks encapsulating UI/service state. |
| `frontend/types/` | Shared TypeScript types/interfaces for API payloads, scan history, and preferences. |
| `frontend/constants/` | Color/typography/spacing tokens, curated disease reference catalog, externalized `i18n` strings. |
| `frontend/utils/` | Pure helper functions (client format/size validation, confidence formatting, date helpers). |
| `frontend/assets/` | Static images, icons, and fonts bundled in the Android APK. |
| `frontend/tests/` | Jest unit and component tests (offline, mocked storage/network). |
| `backend/app/api/` | Thin FastAPI routers (`/health`, `/api/v1/predict`, optional `/diseases`, `/model/info`). |
| `backend/app/core/` | Application configuration (`pydantic-settings`), startup lifecycle, logging, global error handlers. |
| `backend/app/services/` | Image security/magic-byte validation, EXIF stripping/preprocessing, trusted ML inference service. |
| `backend/app/schemas/` | Pydantic v2 request, response, and structured error schemas. |
| `backend/tests/` | Pytest unit, FastAPI `TestClient` integration, and negative security input tests. |
| `ml/notebooks/` | Exploratory Jupyter notebooks (must not be imported by backend production code). |
| `ml/training/` | Deterministic, seed-controlled FastAI/PyTorch training and leakage-free splitting scripts. |
| `ml/evaluation/` | Held-out test evaluation (accuracy, precision, recall, macro F1, per-class metrics, confusion matrix, OOD checks). |
| `ml/models/` | Local workspace for trusted artifacts (e.g., `resnet18_paddy_baseline.pkl` once validated; binaries ignored by `.gitignore`). |
| `docs/architecture/` | Future supplemental architecture notes and ADRs (root specification docs remain in repo root). |
| `docs/api/` | Future supplemental REST API contract specs and exported OpenAPI documents. |
| `.github/workflows/` | Placeholder for future zero-cost GitHub Actions CI workflows (no executable workflows yet). |

---

## 4. Git Branching Strategy

- **`main` is the stable integration branch:** `main` always holds reviewed, clean, merge-ready work. Never commit directly to `main`.
- **One task-specific branch per Jira issue:** Every Jira issue gets its own dedicated branch created from up-to-date `main`.
- **Single-responsibility branches:** Avoid mixing unrelated changes, refactoring, or multi-ticket work in one branch.
- **Delete completed task branches after merging:** Clean up both local and remote task branches once the pull request is merged into `main`.

---

## 5. Jira Issue Integration

- Every branch, commit, and pull request must map to an active Jira issue (`LIQ-XX`).
- Include the Jira issue key (`LIQ-XX`) in:
  - Branch names
  - Commit messages
  - Pull request titles and PR template (`Related Jira Issue`)
- Update the Jira issue status only after manual review and PR merge (per Definition of Done).

---

## 6. Branch Naming Conventions

- **Standard convention:** `LIQ-XX-task-description` (uppercase `LIQ-XX` prefix followed by lowercase kebab-case short description).
  - Examples: `LIQ-10-initialize-expo-app`, `LIQ-14-fastapi-predict-endpoint`.
- **Historical note:** Earlier planning branches (`LIQ-2` through `LIQ-9`) were created using bare `LIQ-XX` names; all new implementation branches should follow `LIQ-XX-task-description`.

---

## 7. Commit Message Conventions

- **Format:** `LIQ-XX Short meaningful description`
  - Example: `LIQ-9 Establish repository structure and development standards`
- Use imperative mood, keep the subject line concise (`<= 72` characters), and ensure every commit represents a coherent, reviewed change.
- Always review `git status` and `git diff` before committing.

---

## 8. Pull Request Workflow

1. Verify all changes are scoped to the Jira task and local checks/reviews pass.
2. Push the task branch to `origin`.
3. Create a pull request targeting `main` using **GitHub CLI (`gh`)** (or GitHub UI if `gh` is not yet configured):
   ```powershell
   gh pr create --base main --title "LIQ-XX Short meaningful description" --body-file .github/PULL_REQUEST_TEMPLATE.md
   ```
4. Complete every section of `.github/PULL_REQUEST_TEMPLATE.md`.
5. Wait for manual code review and required checks; **never bypass branch protection or required checks**.
6. Merge via approved PR strategy and delete the completed task branch (`gh pr merge --delete-branch` or manual branch cleanup).

---

## 9. Code Review Standards

Reviewers and authors must verify:
- Scope matches the assigned Jira issue (`LIQ-XX`) with no unrelated edits.
- Requirements from `FUNCTIONAL_REQUIREMENTS.md`, `NON_FUNCTIONAL_REQUIREMENTS.md`, `MVP_SCOPE.md`, `SYSTEM_ARCHITECTURE.md`, and `UI_UX_DESIGN.md` are respected.
- No hardcoded secrets, personal IP addresses, or machine-specific paths (`C:\Users\...`).
- Error handling, input validation, accessibility (`>= 48 dp` targets, contrast rules), and non-diagnostic AI framing are intact.
- Documentation and automated tests are updated alongside code changes.

---

## 10. TypeScript Coding Standards

- Enable **`strict: true`** in `tsconfig.json` (no implicit `any`, strict null checks).
- **Indentation:** 2 spaces.
- **Naming:** `camelCase` for functions, variables, and hooks (`useLeafScan`); `PascalCase` for types, interfaces, enums, and components; `UPPER_SNAKE_CASE` for module-level constants.
- Prefer explicit return types on exported service/utility functions and shared API response types in `frontend/types/`.
- Never swallow async errors silently; map errors to typed domain error objects.

---

## 11. React Native Coding Standards

- Use **React Native** with **Expo**, **TypeScript**, and **Expo Router**.
- Write **reusable functional components** with clean props interfaces (`PascalCase` component names, e.g., `LeafImageCard`).
- Keep Expo Router files in `frontend/app/` thin—delegate networking, storage, and validation to `frontend/services/` and `frontend/utils/`.
- Do not place raw `fetch` URLs or direct `AsyncStorage` keys inside screen components.
- Enforce accessibility props (`accessibilityLabel`, `accessibilityRole`), `>= 48 x 48 dp` touch targets, safe-area awareness, and light-theme color rules (`#81C784` and `#F9A825` only as fills with `#1B1B1B` dark text).

---

## 12. Python Coding Standards

- Target **Python 3.11.9** (`DEVELOPMENT_SETUP.md`) and follow **PEP 8** conventions.
- **Indentation:** 4 spaces (max line length `100` chars per `.editorconfig`).
- **Naming:** `snake_case` for files, modules, functions, and variables; `PascalCase` for classes and Pydantic models; `UPPER_SNAKE_CASE` for constants.
- Use **Python type hints** on all function parameters, return values, and service interfaces.
- Write concise docstrings for public modules, classes, and functions.

---

## 13. FastAPI Development Standards

- Separate HTTP routing (`backend/app/api/`) from validation/preprocessing/ML business logic (`backend/app/services/`) and config (`backend/app/core/`).
- Define explicit **Pydantic** schemas (`backend/app/schemas/`) for all API requests, responses, and structured errors (`{ "error": { "code", "message", "request_id" } }`).
- Validate uploaded image files strictly (extension, MIME, magic bytes, byte ceiling, pixel-dimension cap) before pixel decoding or inference.
- Execute model loading during FastAPI lifespan startup—never per request—and run CPU/GPU inference without blocking the async event loop.
- Never return internal Python tracebacks or file paths in HTTP error responses.

---

## 14. Machine Learning Development Standards

- Use **FastAI** and **PyTorch** with the **ResNet18** baseline (`PRODUCT_VISION.md`).
- **Reproducibility:** Pin random seeds, hyperparameters, and library versions for every training and evaluation run.
- **Dataset Governance:** Document dataset sources, licenses, class counts, and collection conditions before training.
- **Leakage-Free Splits:** Maintain strictly separated training, validation, and independent held-out test sets grouped by leaf/source to prevent data leakage (`NFR-005`).
- **Evaluation Rigor:** Record overall accuracy, precision, recall, macro F1-score, per-class metrics, confusion matrix analysis, class-imbalance handling, and out-of-distribution/low-confidence calibration (`NFR-005`, `NFR-006`).
- **Preprocessing Parity:** Document exact image size, RGB channel ordering, and normalization transforms so `backend/app/services/` matches training identically.
- **Trusted Artifacts Only:** Load only verified local model artifacts (`resnet18_paddy_baseline.pkl` or versioned equivalent); never accept uploaded `.pkl` files over HTTP.
- **Honest Claims:** Never invent verified model accuracy, disease classes, or diagnostic guarantees.

---

## 15. File and Directory Naming Conventions

| Scope | Naming Convention | Framework Exceptions |
| --- | --- | --- |
| **Frontend Components** | `PascalCase.tsx` or `kebab-case.tsx` (`kebab-case` preferred for general modules; e.g., `leaf-image-card.tsx` or `LeafImageCard.tsx` — pick one consistently per directory, `kebab-case` default for utils/services/hooks) | Expo Router special files (`_layout.tsx`, `index.tsx`, `[id].tsx`, `+not-found.tsx`) **must** follow Expo Router syntax |
| **Frontend Services / Utils / Types** | `kebab-case.ts` (e.g., `prediction-api.ts`, `image-validator.ts`) | Hook files follow `use-something.ts` or `useSomething.ts` (`kebab-case` preferred) |
| **Backend & ML Python Files** | `snake_case.py` (e.g., `image_validator.py`, `predict_router.py`) | Standard Python `conftest.py`, `__init__.py` |
| **Documentation** | `UPPER_SNAKE_CASE.md` at repo root; `kebab-case.md` inside `docs/` | Standard `README.md`, `CONTRIBUTING.md` |

---

## 16. Formatting and Linting Standards

- **Editor baseline:** `.editorconfig` (UTF-8, LF line endings, final newline, trim trailing whitespace except Markdown, 2 spaces for JS/TS/JSON/YAML, 4 spaces for Python).
- **Frontend proposed tooling:** **ESLint** + **Prettier** + `tsc --noEmit` (strict mode).
- **Backend & ML proposed tooling:** **Ruff** (linting and formatting) + static type checks where configured.
- **Line endings:** `.gitattributes` standardizes LF for source/docs and CRLF for Windows scripts (`.ps1`, `.bat`, `.cmd`), with binary handling for images, APKs, and model weights.

---

## 17. Testing Standards

- **Frontend proposed tooling:** **Jest** (with React Native Testing Library) for unit/component tests in `frontend/tests/`.
- **Backend proposed tooling:** **Pytest** (`python -m pytest`) in `backend/tests/` for unit, FastAPI `TestClient` integration, and malicious/invalid image security tests.
- **Coverage target (`NFR-021`):** Proposed target of **at least 80%** automated test coverage across core business logic (client validation, threshold handling, `AsyncStorage` wrappers, backend validation/preprocessing/inference wrappers).
- **ML Validation:** Reproducible offline held-out evaluation scripts in `ml/evaluation/` (`>= 90%` proposed test accuracy target subject to dataset feasibility validation).
- All unit/integration tests must run offline without live external network dependencies or fabricated results.

---

## 18. Error Handling Standards

- Fail fast on invalid inputs and permissions; never crash the app or freeze loading spinners.
- **Backend:** Use centralized FastAPI exception handlers returning `{ "error": { "code", "message", "request_id" } }`.
- **Frontend:** Map network timeouts, offline backend (`FR-016`), `4xx`/`5xx` API errors (`FR-017`), permission denials (`FR-018`), and `AsyncStorage` errors (`NFR-009`) to plain-language user messages with recovery actions (`Retry`, `Choose Another Image`, `Open Android Settings`), retaining the user's selected image across connectivity retries.

---

## 19. Logging Standards

- Use structured, level-appropriate logging (`INFO`, `WARNING`, `ERROR`) in the backend with `request_id` correlation.
- **Never log:** Secrets, API keys, raw image bytes, base64 payloads, personal user data, or GPS EXIF metadata.
- Keep production mobile console logging minimal and free of sensitive URLs or user file paths.

---

## 20. Security and Privacy Standards

- **No Secrets in Git:** Never commit `.env`, API tokens, passwords, or Android signing keystores (`.keystore`, `.jks`).
- **Input Hardening (`NFR-010`):** Validate file extensions, MIME types, magic bytes, max upload size, and max pixel dimensions (decompression-bomb protection) before decoding/inference.
- **Trusted ML Loading:** Only load trusted local model artifacts; prohibit any endpoint accepting arbitrary `.pkl` uploads.
- **Image Privacy & Minimal Data (`NFR-013`, `NFR-014`):** Process backend uploads ephemerally without permanent server retention; strip EXIF metadata (including GPS); collect zero PII or user accounts; never store raw binary images or secrets in `AsyncStorage`.
- **Transport Security (`NFR-011`):** Local development HTTP is isolated to local emulator/ADB/LAN testing; production deployments require **HTTPS/TLS 1.2+** with cleartext HTTP disabled in release APK configs.

---

## 21. Dependency Management

- **Zero-Cost Rule (`NFR-024`):** Only free, open-source dependencies may be added; no paid SDKs or commercial APIs.
- **Windows `pip` Rule (`DEVELOPMENT_SETUP.md`):** Always run `python -m pip install ...` and `python -m pip list` instead of `pip.exe` (blocked by Windows Application Control).
- **Lockfiles & Audits (`NFR-012`):** Commit `package-lock.json` and pinned Python `requirements.txt` once initialized; run `npm audit` and Python OSS vulnerability checks before release (`0` unresolved critical vulnerabilities target).
- **Minimalism:** Do not install unapproved or speculative packages; toolchain compatibility (`LIQ-2` / `NFR-018`) must be validated when dependencies are introduced.

---

## 22. Environment Configuration

- Use environment variables and commit only sanitized `.env.example` templates—never commit real `.env` files.
- Never hardcode personal IP addresses (`192.168.x.x`) or developer-specific absolute paths (`C:\Users\...`) in code or config.
- Mobile API base URLs must remain configurable (`EXPO_PUBLIC_API_BASE_URL` / `Settings` override) to support Android emulator (`10.0.2.2`), USB `adb reverse`, and local LAN testing (`SYSTEM_ARCHITECTURE.md` Section 22).

---

## 23. ML Artifact and Dataset Management

- **Do not commit large datasets or generated model binaries by default:** `.gitignore` excludes `datasets/`, `ml/datasets/`, `*.csv`, `*.zip`, and `.pkl`/`.pt`/`.pth`/`.onnx` model binaries while keeping `ml/models/.gitkeep` tracked.
- **Storage & Retrieval:** Store datasets and trained weights in approved local/shared external storage (`TBD` zero-cost storage location) accompanied by a small tracked JSON/Markdown metadata card (`model_version`, dataset source/license, preprocessing spec, SHA-256 checksum, evaluation metrics).
- **Verification:** Backend startup validates artifact existence, checksum (when configured), and framework compatibility before marking `/health` ready.

---

## 24. Documentation Standards

- Keep root planning/architecture specs (`PRODUCT_VISION.md`, `FUNCTIONAL_REQUIREMENTS.md`, `NON_FUNCTIONAL_REQUIREMENTS.md`, `MVP_SCOPE.md`, `SYSTEM_ARCHITECTURE.md`, `DEVELOPMENT_SETUP.md`, `DEVELOPMENT_STANDARDS.md`, `CONTRIBUTING.md`, `README.md`) in the repository root.
- Place supplemental architecture/API docs under `docs/architecture/` and `docs/api/`.
- Update relevant documentation whenever API contracts, environment variables, dependencies, or workflows change.
- Never document unverified claims, fake benchmarks, or unsupported disease classes as facts.

---

## 25. Definition of Ready

A Jira task (`LIQ-XX`) is ready for implementation when:
1. Requirements, scope, and acceptance criteria are clearly defined in Jira and aligned with `MVP_SCOPE.md` and `SYSTEM_ARCHITECTURE.md`.
2. Dependencies and prerequisites (including any `TBD` constants or toolchain checks needed for the task) are identified.
3. No unresolved conflicts with existing approved documentation block the work.

---

## 26. Definition of Done

A task is complete **only when all of the following are satisfied**:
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

## 27. AI-Assisted Development Guidelines

Google Antigravity and any other AI coding assistants working in this repository **must**:
1. Read relevant project documentation before implementation.
2. Verify the active Git branch (never work directly on `main`).
3. Implement only the assigned Jira task.
4. Avoid unnecessary dependencies.
5. Avoid unrelated refactoring.
6. Report assumptions and conflicts transparently.
7. Never expose credentials or sensitive information.
8. Never invent test results, model accuracy, or unverified capabilities.
9. Never commit, push, or merge without explicit user approval.
10. Provide a clear summary of modified files and verification results for manual review.

---

## 28. Development Workflow

1. Select a **Ready** Jira task (`LIQ-XX`).
2. Pull latest `main` and create branch `LIQ-XX-task-description`.
3. Read relevant specification docs (`DEVELOPMENT_SETUP.md`, `MVP_SCOPE.md`, `SYSTEM_ARCHITECTURE.md`, `UI_UX_DESIGN.md`, `DEVELOPMENT_STANDARDS.md`).
4. Implement scoped changes (manually or with Antigravity), adhering to `.editorconfig` and coding/security standards.
5. Run applicable local checks (lint, type-check, unit/integration tests).
6. Review `git status` and `git diff` manually.
7. Commit using `LIQ-XX Short meaningful description` and push branch.
8. Open a PR with GitHub CLI using `.github/PULL_REQUEST_TEMPLATE.md`, pass checks/review, merge into `main`, delete the branch, and update Jira.

---

## 29. Outstanding Technical Decisions

1. **Repository Structure Alignment with `SYSTEM_ARCHITECTURE.md`:** `LIQ-9` established `frontend/` (with `frontend/tests/`), `backend/app/core/`, `ml/{notebooks,training,evaluation,models}/`, and `docs/{architecture,api}/`, whereas `SYSTEM_ARCHITECTURE.md` Section 21 previously proposed `mobile/` (with `__tests__/`), `backend/app/data/`, `backend/models/`, and flat `ml/`. A follow-up documentation update should align `SYSTEM_ARCHITECTURE.md` Section 21 with this approved `LIQ-9` layout.
2. **Pending `LIQ-2` / `NFR-018` Compatibility Checks:** Compatibility of `Node.js 26.13.1`, `Java JDK 27.0.1.1`, `Android SDK android-37.0`, `Android Build Tools 36.0.0`, Gradle, Expo, React Native, FastAI, and PyTorch (`resnet18_paddy_baseline.pkl`) remains **pending validation** until project initialization (`LIQ-10+`).
3. **`UI_UX_DESIGN.md` Merge Status:** Authored on branch `LIQ-8` and not yet merged into `main`/`LIQ-9`; merge `LIQ-8` before starting UI implementation.
4. **GitHub CLI (`gh`) Local Setup:** Verify `gh --version` and `gh auth status` on the Windows workstation before relying on CLI PR automation.
5. **Exact Linter/Formatter Configs:** Finalize `eslint.config.*`, `.prettierrc`, `pyproject.toml` (Ruff/Pytest), and Jest configs when initializing `frontend/` and `backend/` in subsequent Jira tasks.

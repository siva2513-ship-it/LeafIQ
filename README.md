# 🌾 LeafIQ

**AI-powered Android mobile application for paddy crop disease screening — built to be accessible, transparent, and zero-cost (`$0` development budget).**

![Platform](https://img.shields.io/badge/Platform-Android%20APK-3DDC84?style=flat-square&logo=android&logoColor=white)
![Frontend](https://img.shields.io/badge/Frontend-React%20Native%20%7C%20Expo%20%7C%20TypeScript-000020?style=flat-square&logo=expo&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Python%203.11%20%7C%20FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![ML](https://img.shields.io/badge/ML-PyTorch%20%7C%20FastAI%20%7C%20ResNet18-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Storage](https://img.shields.io/badge/Local%20Storage-AsyncStorage-2E7D32?style=flat-square)
![Budget](https://img.shields.io/badge/Service%20Budget-%240%20Zero--Cost-2E7D32?style=flat-square)
![Status](https://img.shields.io/badge/Status-Sprint%201%20Foundation%20Complete-F9A825?style=flat-square)

> **Important Notice:** LeafIQ is currently in the **post-Sprint 1 planning, architecture, and scaffolding phase**—application source code and ML model validation have **not** been implemented yet. Disease predictions and confidence scores are designed strictly as **informational screening assistance**, **not** as guaranteed agricultural diagnoses.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Problem Statement](#problem-statement)
3. [Project Objectives](#project-objectives)
4. [Target Users](#target-users)
5. [MVP Features (Planned)](#mvp-features-planned)
6. [Technology Stack](#technology-stack)
7. [System Architecture](#system-architecture)
8. [Disease Prediction Workflow](#disease-prediction-workflow)
9. [Repository Directory Structure](#repository-directory-structure)
10. [Project Documentation](#project-documentation)
11. [Development Environment](#development-environment)
12. [Getting Started](#getting-started)
13. [Sprint 1–9 Development Roadmap](#sprint-19-development-roadmap)
14. [Current Project Status](#current-project-status)
15. [Agile Development Workflow](#agile-development-workflow)
16. [Testing and Quality Strategy](#testing-and-quality-strategy)
17. [Security and Privacy](#security-and-privacy)
18. [Known Limitations](#known-limitations)
19. [Future Enhancements](#future-enhancements)
20. [Contribution Guidelines](#contribution-guidelines)
21. [License](#license)

---

## Project Overview

**LeafIQ** is an AI-powered mobile application designed to help paddy farmers identify crop diseases through image-based leaf analysis. Using an Android client (**React Native + Expo + TypeScript + Expo Router**) connected over a local network to a **Python FastAPI** inference service running a **FastAI / PyTorch (`ResNet18`)** classifier (subject to model validation), LeafIQ aims to provide fast, understandable screening feedback without paid cloud services or user accounts.

---

## Problem Statement

Timely identification of paddy crop diseases helps protect yield and prevent unnecessary crop loss, yet farmers face practical barriers in the field:

- **Limited access to specialists:** Agronomic experts may be unavailable, delayed, or costly in rural areas.
- **Overlapping visual symptoms:** Early or visually similar leaf symptoms are difficult to distinguish reliably by manual inspection alone.
- **Cost and complexity barriers:** Paid diagnostic tools or complex interfaces limit everyday adoption.

LeafIQ addresses these barriers with a simple, zero-cost Android leaf-screening workflow that presents plain-language descriptions, symptoms, and clear uncertainty guidance.

---

## Project Objectives

- Enable users to capture or upload paddy leaf images on Android devices.
- Identify supported paddy diseases (and healthy leaves if supported by the validated model) using a trained deep learning classifier.
- Display understandable prediction results, visual symptoms, and honest non-diagnostic confidence framing.
- Reduce the difficulty of identifying crop diseases with a clean, accessible mobile interface.
- Maintain a strict **\$0 (zero-cost)** development and deployment budget.
- Establish a modular, scalable foundation for future enhancements.

---

## Target Users

| User Group | Role & Context |
| --- | --- |
| **Paddy Farmers (Primary)** | Smallholder and commercial rice growers using Android smartphones who need a free, simple way to screen suspicious leaf symptoms. |
| **Agricultural Extension Workers & Field Advisors (Secondary)** | Local advisors helping farmers screen leaves, verify symptom descriptions, and discuss field management options. |

---

## MVP Features (Planned)

Feature scope is governed by the MoSCoW prioritization in [MVP_SCOPE.md](./MVP_SCOPE.md) *(all runtime features below are planned for Sprints 2–9 and not yet implemented)*:

| MoSCoW Tier | Planned Capabilities |
| --- | --- |
| **Must Have (MVP Core)** | Device camera capture (`FR-001`), gallery image selection (`FR-002`), format/size validation (`FR-003`), model-aligned preprocessing (`FR-004`), AI disease prediction (`FR-005`), conditional healthy-leaf identification if supported by model (`FR-006`), disease name & non-diagnostic confidence display (`FR-007`, `FR-008`), low-confidence/uncertain handling (`FR-009`), disease descriptions & symptoms (`FR-010`), Expo Router navigation (`FR-015`), backend connectivity & invalid-image/prediction error handling (`FR-016`, `FR-017`), camera/gallery permissions (`FR-018`), Android APK generation. |
| **Should Have (Conditional MVP Targets)** | Verified disease management guidance (`FR-011`), local scan history via `AsyncStorage` (`FR-012`), view & delete saved scan results (`FR-013`, `FR-014`), application preferences (`FR-019`). |
| **Could Have (Stretch / Post-Core)** | Telugu language support (`FR-020` refinement), Dark mode, Sharing prediction results, Enhanced image quality checks *(last three require new FRs if promoted)*. |
| **Won't Have (Excluded from Initial MVP)** | User authentication, cloud database, multi-crop disease detection, AI chatbot, weather integration, iOS app, offline on-device ML inference, paid cloud infrastructure. |

---

## Technology Stack

| Layer | Planned Technology | Notes / Verification Status |
| --- | --- | --- |
| **Mobile Frontend** | React Native, Expo, TypeScript, Expo Router | Compatibility with `Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, Gradle pending (`LIQ-2`/`NFR-018`) |
| **Local Persistence** | `AsyncStorage` (+ app-private file URIs if history images retained) | Lightweight JSON metadata only; no binary images or secrets in `AsyncStorage` |
| **Backend API** | Python `3.11.9`, FastAPI, Pydantic, REST (`multipart/form-data` + JSON) | Local backend deployment; Python packages managed via `python -m pip` |
| **Machine Learning** | FastAI, PyTorch, `ResNet18` baseline | `resnet18_paddy_baseline.pkl` artifact & accuracy validation pending |
| **Deployment** | Android APK (`ADB 37.0.3`) + Local FastAPI server | Requires network connectivity between Android app and local FastAPI host |
| **Engineering & PM** | Git (`2.56.1`), GitHub, GitHub CLI (`gh`), Jira, Google Antigravity | Zero-cost OSS & free-tier tooling |

---

## System Architecture

LeafIQ follows a **layered client–server architecture** ([SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md)):

```mermaid
flowchart TD
    subgraph Client["Presentation & Client Layer (Android APK - React Native / Expo)"]
        Router["Expo Router Navigation"]
        UI["Screens (Home, Camera, Preview, Results, Details, Optional History/Settings)"]
        ClientSvc["Services (Permissions, Pre-Validation, REST Client, AsyncStorage)"]
    end

    subgraph Server["Local Backend Layer (Python FastAPI)"]
        API["REST Endpoints (/health, /api/v1/predict, Optional Reference Routes)"]
        SecVal["Upload Guard (MIME, Magic Bytes, Size, Pixel Cap)"]
        Preproc["Preprocessing (Decode, EXIF Strip, Resize, Normalize)"]
    end

    subgraph ML["Machine Learning Layer (In-Process FastAI / PyTorch)"]
        Loader["Trusted Artifact Loader (Startup Verification)"]
        Model["ResNet18 Baseline (no_grad Eval Mode)"]
        Uncert["Class Mapper & Confidence / Uncertainty Evaluator"]
    end

    Router --> UI
    UI --> ClientSvc
    ClientSvc -->|"Local Network HTTP / Prod HTTPS (multipart/form-data)"| API
    API --> SecVal
    SecVal --> Preproc
    Preproc --> Model
    Loader --> Model
    Model --> Uncert
```

### Local Backend Connectivity
Because **offline ML inference is not supported in the MVP**, the Android APK connects to the FastAPI backend running on a local development machine via one of three configurable base URL paths (never hardcoded personal IPs):
- **Android Emulator:** `http://10.0.2.2:<PORT>`
- **Physical Android Device (USB Debugging):** `adb reverse tcp:<PORT> tcp:<PORT>` with `http://127.0.0.1:<PORT>`
- **Physical Android Device (Local Wi-Fi LAN):** Configurable LAN host URL (`EXPO_PUBLIC_API_BASE_URL` or Settings override)—noting that `localhost` on a physical Android device refers to the phone itself, not the backend computer.

*(Local cleartext HTTP is restricted to local development; any future production deployment requires mandatory **HTTPS/TLS** per `NFR-011`.)*

---

## Disease Prediction Workflow

```mermaid
flowchart TD
    Start["Open LeafIQ App (Home)"] --> Source{"Camera or Gallery"}
    Source --> Perm["Check / Request OS Permission"]
    Perm -->|Denied| PermErr["Rationale / Android Settings Prompt"]
    Perm -->|Granted| Acquire["Capture or Select Leaf Photo"]
    Acquire --> Preview["Image Preview & Client Format/Size Check"]
    Preview -->|Invalid| InvalidErr["Validation Error + Choose Another"]
    Preview -->|"Analyze Leaf"| Upload["POST /api/v1/predict (Local Network)"]
    Upload -->|"Offline / Timeout"| NetErr["Connectivity Error + Retry (Image Retained)"]
    Upload -->|"4xx / 5xx Error"| ApiErr["Plain-Language Error + Retry"]
    Upload -->|"200 OK"| Check{"Confidence >= TBD Threshold?"}
    Check -->|"No (Uncertain)"| UncUI["Uncertain Prediction Warning + Retake Tips"]
    Check -->|"Yes"| ResultUI["Display Condition Name, Non-Diagnostic Confidence & Symptoms"]
```

---

## Repository Directory Structure

Current observed directory structure on `main` (empty implementation folders contain `.gitkeep` placeholders):

```text
LeafIQ/
├── .editorconfig                    # UTF-8, LF/CRLF, indentation rules
├── .gitattributes                   # Text normalization & binary file rules
├── .gitignore                       # Node, Expo, Python, Android build, keys, datasets & ML weights exclusions
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md     # Standardized PR checklist with Jira linkage
│   └── workflows/                   # Future CI/CD workflow directory (.gitkeep)
├── backend/
│   ├── app/
│   │   ├── api/                     # FastAPI route handlers (.gitkeep)
│   │   ├── core/                    # Config, logging & error handlers (.gitkeep)
│   │   ├── schemas/                 # Pydantic schemas (.gitkeep)
│   │   └── services/                # Validation, preprocessing & ML inference (.gitkeep)
│   └── tests/                       # Pytest unit & integration tests (.gitkeep)
├── docs/
│   ├── api/                         # Supplemental API specs (.gitkeep)
│   └── architecture/                # Supplemental architecture notes (.gitkeep)
├── frontend/
│   ├── app/                         # Expo Router screens (.gitkeep)
│   ├── assets/                      # Static icons & splash assets (.gitkeep)
│   ├── components/                  # Reusable UI components (.gitkeep)
│   ├── constants/                   # Design tokens, catalog & i18n keys (.gitkeep)
│   ├── hooks/                       # Custom React hooks (.gitkeep)
│   ├── services/                    # API client, permissions & AsyncStorage (.gitkeep)
│   ├── tests/                       # Jest unit & component tests (.gitkeep)
│   ├── types/                       # Shared TypeScript interfaces (.gitkeep)
│   └── utils/                       # Pure client validation & helpers (.gitkeep)
├── ml/
│   ├── evaluation/                  # Held-out evaluation & confusion matrix scripts (.gitkeep)
│   ├── models/                      # Local trusted model weights directory (.gitkeep; binaries gitignored)
│   ├── notebooks/                   # Exploratory notebooks (.gitkeep)
│   └── training/                    # Reproducible training scripts (.gitkeep)
├── CONTRIBUTING.md                  # Windows PowerShell contribution & PR guide
├── DEVELOPMENT_SETUP.md             # Verified workstation toolchain & pending checks
├── DEVELOPMENT_STANDARDS.md         # Engineering, coding, ML, security & AI rules
├── FUNCTIONAL_REQUIREMENTS.md       # FR-001 to FR-020 & workflow specs
├── MVP_SCOPE.md                     # MoSCoW prioritization & MVP boundaries
├── NON_FUNCTIONAL_REQUIREMENTS.md   # NFR-001 to NFR-025 & proposed quality targets
├── PRODUCT_VISION.md                # Vision, objectives & approved stack
├── README.md                        # Project overview (this file)
├── SPRINT_PLAN.md                   # Proposed Sprint 1–9 roadmap & quality gates
├── SYSTEM_ARCHITECTURE.md           # Layered architecture, REST APIs & ADRs
└── UI_UX_DESIGN.md                  # Design system, UI-001–UI-014 wireframes & 18 flows
```

---

## Project Documentation

| Document | Jira Task | Summary |
| --- | --- | --- |
| [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) | `LIQ-2` | Verified Windows toolchain versions, `python -m pip` rule, and pending compatibility checks |
| [PRODUCT_VISION.md](./PRODUCT_VISION.md) | `LIQ-3` | Product overview, problem statement, vision, objectives, and approved technology stack |
| [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) | `LIQ-4` | Functional requirements (`FR-001`–`FR-020`), user stories, use cases, and traceability |
| [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) | `LIQ-5` | Non-functional requirements (`NFR-001`–`NFR-025`), ML rigor, and proposed targets |
| [MVP_SCOPE.md](./MVP_SCOPE.md) | `LIQ-6` | MoSCoW prioritization, MVP boundaries, and release readiness criteria |
| [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md) | `LIQ-7` | Layered architecture, REST endpoint specs, local deployment, security, and ADRs |
| [UI_UX_DESIGN.md](./UI_UX_DESIGN.md) | `LIQ-8` | Light theme design tokens, WCAG contrast checks, `UI-001`–`UI-014` wireframes, and 18 flows |
| [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) | `LIQ-9` | Monorepo standards for Git, Jira, TypeScript, React Native, Python, FastAPI, ML, and AI tools |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | `LIQ-9` | Step-by-step Windows PowerShell contributor workflow and Definition of Done |
| [SPRINT_PLAN.md](./SPRINT_PLAN.md) | `LIQ-10` | Proposed Sprint 1–9 roadmap, backlog management, risk register, and readiness checklists |
| [.github/PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md) | `LIQ-9` | Standardized GitHub PR review and security checklist |

---

## Development Environment

Recorded baseline from [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md):

| Component | Recorded Value / Status |
| --- | --- |
| **Operating System & IDE** | Windows + Google Antigravity |
| **Git** | `2.56.1` |
| **Python / pip** | `3.11.9` / `26.3` *(must invoke via `python -m pip` because Windows Application Control blocks `pip.exe`)* |
| **Node.js / npm** | `26.13.1` / `11.20.0` *(framework compatibility pending validation)* |
| **Java JDK** | `27.0.1.1` *(Gradle/Android compatibility pending validation)* |
| **Android SDK / Build Tools / ADB** | `android-37.0` / `36.0.0` / `37.0.3` (`ANDROID_HOME` configured; compatibility pending validation) |
| **Version Control & PM** | GitHub & Jira |

---

## Getting Started

> **Note:** The Expo mobile application (`frontend/`) and FastAPI server (`backend/`) have **not been initialized yet** (scheduled for Sprint 2 in [SPRINT_PLAN.md](./SPRINT_PLAN.md)). Follow these steps to clone the repository and verify your local Windows environment:

```powershell
# 1. Clone the repository
git clone https://github.com/siva2513-ship-it/LeafIQ.git
cd LeafIQ

# 2. Verify local toolchain versions (use python -m pip on Windows)
git --version
python --version
python -m pip --version
java -version
adb version
```

Once Sprint 2 initializes `frontend/` and `backend/`, environment setup and run commands will be added here and in `frontend/` / `backend/` configuration templates (`.env.example`).

---

## Sprint 1–9 Development Roadmap

Detailed in [SPRINT_PLAN.md](./SPRINT_PLAN.md) *(Sprints 2–9 are **proposed** and pending live Jira backlog reconciliation)*:

| Sprint | Focus Area | Status |
| --- | --- | --- |
| **Sprint 1** | Project Foundation and Planning (`LIQ-2`–`LIQ-10`) | Documentation & scaffolding merged/created *(Jira reconciliation pending)* |
| **Sprint 2** | Development Environment Validation & Expo/FastAPI Initialization | Proposed / Planned |
| **Sprint 3** | Machine Learning Model Inspection, Validation & Inference Integration | Proposed / Planned |
| **Sprint 4** | FastAPI Backend Endpoints, Image Validation & Tests | Proposed / Planned |
| **Sprint 5** | Mobile UI Screens, Navigation & Permission Handling | Proposed / Planned |
| **Sprint 6** | Frontend–Backend E2E Integration, Results, Uncertainty & Error Recovery | Proposed / Planned |
| **Sprint 7** | Approved **Should Have** Features (History, Preferences, Verified Guidance) | Proposed / Conditional |
| **Sprint 8** | Full Testing, ML Evaluation, Performance, Accessibility & Security Audits | Proposed / Planned |
| **Sprint 9** | Android Release APK Build, Local Deployment Verification & Release | Proposed / Planned |

---

## Current Project Status

- **Completed in Sprint 1:** Core planning, requirements, MVP scope, system architecture, UI/UX wireframes, monorepo directory scaffolding, governance standards, and sprint planning documents.
- **Not Yet Implemented:** Application source code (`frontend/`, `backend/`, `ml/`), automated test suites, executable CI/CD workflows, and installable Android APK.
- **Pending Validation:**
  - Compatibility of `Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, Gradle, Expo, React Native, FastAI, and PyTorch.
  - Availability, compatibility, supported classes, confidence threshold, and held-out evaluation of the ML model (`resnet18_paddy_baseline.pkl` is not currently in the repository).
  - Live Jira backlog reconciliation and Jira-side integration confirmation.

---

## Agile Development Workflow

1. Select a Ready Jira task (`LIQ-XX`) and branch from `main` using `LIQ-XX-task-description`.
2. Implement scoped changes (manually or with Google Antigravity) following [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md).
3. Run applicable local lint, type-check, and test commands (`python -m ...` for Python tools).
4. Review `git status` and `git diff` manually, then commit (`LIQ-XX Short meaningful description`) and push.
5. Open a PR via GitHub CLI (`gh pr create`) using [.github/PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md), pass review/checks, merge into `main`, delete the branch, and update Jira.

---

## Testing and Quality Strategy

Quality targets defined in [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) are **proposed targets** for verification in Sprints 2–9 (no runtime benchmarks or accuracy results have been measured yet):

- **Automated Testing (`NFR-021`):** Proposed `>= 80%` automated test coverage on core business logic via Jest (`frontend/tests/`) and Pytest (`backend/tests/`), plus API integration and negative security tests.
- **ML Evaluation (`NFR-005`, `NFR-006`):** Proposed `>= 90%` held-out test accuracy target (subject to feasibility validation), evaluated alongside precision, recall, macro F1-score, per-class metrics, confusion matrix analysis, leakage prevention, class imbalance mitigation, and OOD/low-confidence calibration.
- **Performance Targets (`NFR-001`, `NFR-002`):** Proposed `<= 3s` cold startup and `<= 5s` E2E local-networked prediction on defined reference hardware (`TBD`).
- **Accessibility & Compatibility (`NFR-016`, `NFR-017`):** `>= 48 x 48 dp` touch targets, verified WCAG 2.1 AA contrast pairings, font-scaling support, and Android emulator/physical device testing.

---

## Security and Privacy

- **Strict Upload Guard (`NFR-010`):** Validate image extensions, MIME types, magic bytes, file sizes, and pixel dimensions (decompression-bomb protection) before decoding/inference.
- **Trusted ML Artifacts Only:** Load only verified local artifacts during backend startup; never accept uploaded `.pkl` files over HTTP.
- **Image Privacy & Minimal Data (`NFR-013`, `NFR-014`):** No user accounts or PII; EXIF metadata (including GPS) stripped on backend; uploaded images processed ephemerally without permanent server retention; no secrets or raw binary images stored in `AsyncStorage`.
- **Transport & Secret Hygiene (`NFR-011`, `NFR-012`):** Local dev HTTP isolated from mandatory production HTTPS/TLS; `.env`, keystores, datasets, and `.pkl` weights excluded via [.gitignore](./.gitignore); target `0` unresolved critical vulnerabilities at release.

---

## Known Limitations

- **Network Required for Predictions:** The MVP does **not** support offline ML inference; an active local connection to the FastAPI backend is required.
- **Unvalidated Model & Classes:** Supported paddy disease classes, `Healthy` class availability (`FR-006`), confidence thresholds, and actual model accuracy are **not yet verified**.
- **Informational Assistance Only:** Predictions and confidence scores do not constitute guaranteed agricultural diagnoses.
- **Android Only (MVP):** iOS builds, cloud databases, user authentication, and multi-crop detection are excluded from the initial MVP.
- **Pending Toolchain Validation:** `LIQ-2` compatibility checks remain open until Sprint 2 initialization.

---

## Future Enhancements

Planned post-MVP directions from [PRODUCT_VISION.md](./PRODUCT_VISION.md), [MVP_SCOPE.md](./MVP_SCOPE.md), and [SPRINT_PLAN.md](./SPRINT_PLAN.md):

- **Regional Localization (`FR-020`):** Telugu language support and additional regional farming languages once verified translations are available.
- **UI & Utility Extensions:** Dark mode, sharing prediction results, and enhanced image quality checks (pending dedicated FR specification).
- **Offline Edge Inference:** Exploring on-device model execution for areas without local network access.
- **Expanded Scope:** Multi-crop disease support (`NFR-022`) and optional scalable cloud hosting (with mandatory HTTPS).

---

## Contribution Guidelines

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) before starting work. All pull requests must use [.github/PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md).

---

## License

No software license has been assigned or `LICENSE` file added to this repository yet (`TBD` — pending formal license selection).

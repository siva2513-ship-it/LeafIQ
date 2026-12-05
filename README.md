# LeafIQ

AI-powered mobile application designed to help paddy farmers screen crop leaf diseases through image-based analysis, built with a zero-cost development target.

---

## Project Overview

LeafIQ enables paddy farmers and agricultural extension workers to capture or upload paddy leaf photos on an Android smartphone, send them over a local network to a FastAPI inference service powered by a deep learning classifier (`ResNet18` baseline via FastAI/PyTorch, subject to model validation), and view plain-language disease descriptions, symptoms, and honest uncertainty feedback.

> **Informational Aid Notice:** Disease predictions and model confidence scores are intended strictly as informational screening assistance, **not** as guaranteed agricultural diagnoses.

---

## Product Objectives

- Enable users to capture or upload paddy leaf images on Android devices.
- Identify supported paddy diseases (and healthy leaves if supported by the validated model) using a trained deep learning model.
- Display understandable prediction results, symptoms, and cautious low-confidence warnings.
- Reduce the difficulty of screening crop diseases with a simple, accessible mobile UI.
- Maintain a **\$0 (zero-cost)** development and deployment budget.
- Establish a modular, scalable foundation for future enhancements (such as local scan history, verified guidance, and regional language support like Telugu).

---

## Proposed Technology Stack

| Layer / Area | Technology |
| --- | --- |
| **Frontend & Navigation** | React Native, Expo, TypeScript, Expo Router |
| **Local Persistence** | AsyncStorage (+ device file URI storage if history images are retained) |
| **Backend API** | Python (`3.11.9`), FastAPI, Pydantic, REST (`multipart/form-data` + JSON) |
| **Machine Learning** | FastAI, PyTorch, `ResNet18` baseline (subject to validation) |
| **Deployment Target** | Android APK + Local FastAPI backend |
| **Version Control & PM** | Git (`2.56.1`), GitHub, GitHub CLI (`gh`), Jira |
| **Development IDE** | Google Antigravity |

---

## Repository Structure

```text
LeafIQ/
├── frontend/                  # Expo + React Native + TypeScript mobile app (scaffolded)
│   ├── app/                   # Expo Router screens
│   ├── components/            # Reusable UI components
│   ├── services/              # API client, permissions, AsyncStorage
│   ├── hooks/                 # Custom React hooks
│   ├── types/                 # Shared TypeScript types
│   ├── constants/             # Design tokens, disease catalog, i18n keys
│   ├── utils/                 # Pure client utilities & validation
│   ├── assets/                # Static app assets
│   └── tests/                 # Jest unit & component tests
├── backend/                   # Python FastAPI local inference backend (scaffolded)
│   ├── app/
│   │   ├── api/               # REST API routes
│   │   ├── core/              # Settings, logging, exception handling
│   │   ├── services/          # Image validation, preprocessing, ML inference
│   │   └── schemas/           # Pydantic models
│   └── tests/                 # Pytest unit & API integration tests
├── ml/                        # Machine learning experiments & validation (scaffolded)
│   ├── notebooks/             # Exploratory notebooks
│   ├── training/              # Reproducible training scripts
│   ├── evaluation/            # Held-out evaluation & confusion matrix scripts
│   └── models/                # Local trusted model artifacts (binaries gitignored)
├── docs/                      # Supplemental architecture & API docs
│   ├── architecture/
│   └── api/
└── .github/                   # PR template & future CI workflow directory
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
```

---

## Development Documentation

- [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) — Verified Windows environment, toolchain versions, `python -m pip` rule, and pending compatibility checks (`LIQ-2`)
- [PRODUCT_VISION.md](./PRODUCT_VISION.md) — Product vision, objectives, and success metric targets (`LIQ-3`)
- [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) — Functional specifications `FR-001`–`FR-020` and workflows (`LIQ-4`)
- [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) — Quality targets, ML evaluation rigor, security/privacy, and NFRs `NFR-001`–`NFR-025` (`LIQ-5`)
- [MVP_SCOPE.md](./MVP_SCOPE.md) — MoSCoW prioritization and MVP scope boundaries (`LIQ-6`)
- [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md) — Layered client–server architecture, REST APIs, deployment, and ADRs (`LIQ-7`)
- [UI_UX_DESIGN.md](./UI_UX_DESIGN.md) — Design system, screen wireframes `UI-001`–`UI-014`, and 18 user flows (`LIQ-8`; pending merge to `main` if viewing from `LIQ-9`)
- [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) — Monorepo coding, Git, testing, ML, security, and AI-assisted development standards (`LIQ-9`)

---

## Contribution Guidelines

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) before creating a branch or submitting a pull request.

---

## Current Development Status

- **Phase:** Planning, architecture, UI/UX specification, and repository scaffolding (`LIQ-2`–`LIQ-9`).
- **Not Yet Implemented:** The Expo mobile application, FastAPI backend source code, automated test suites, and CI workflows have **not** been initialized or implemented yet.
- **Pending Validation:** ML model training/held-out validation (`resnet18_paddy_baseline.pkl`) and toolchain compatibility checks (`Node.js 26.13.1`, `Java JDK 27.0.1.1`, `Android SDK android-37.0`, `Android Build Tools 36.0.0`, Gradle, Expo, React Native, FastAI, PyTorch) remain **pending**.

---

## Project Limitations

- **No Offline ML Inference in MVP:** The Android MVP requires active local-network or USB ADB connectivity to the local FastAPI backend to perform predictions.
- **Unverified Model Capabilities:** No supported disease classes, accuracy figures, or confidence thresholds are finalized or verified yet.
- **Informational Use Only:** Predictions are decision-support aids and do not replace qualified agricultural specialists.
- **Android Target Only (MVP):** iOS builds, user accounts, cloud databases, and paid cloud services are out of scope.

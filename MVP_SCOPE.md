# LeafIQ Minimum Viable Product (MVP) Scope

Document for Jira task **LIQ-6: Finalize MVP Scope for LeafIQ**.

> **Scope, Verification & Boundary Notice:**
> - This document is aligned with [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) (`LIQ-2`), [PRODUCT_VISION.md](./PRODUCT_VISION.md) (`LIQ-3`), [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) (`LIQ-4`), and [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) (`LIQ-5`).
> - **Network Requirement (No Offline ML Inference):** The LeafIQ Android MVP **requires network connectivity to the local FastAPI backend** (e.g., local Wi-Fi LAN or USB ADB forwarding) to run disease predictions. **Offline machine learning inference is NOT supported in the MVP.**
> - **Non-Diagnostic Framing:** All ML predictions and confidence scores are **informational assistance only** and must never be presented as guaranteed agricultural diagnoses.
> - **Proposed Targets vs. Measured Results:** All quality metrics referenced from `LIQ-5` are **proposed targets** pending implementation, dataset feasibility validation, and benchmarking—not verified results. Unconfirmed values (supported disease classes, confidence thresholds, image limits) remain **TBD**.
> - **Architecture Boundary:** Detailed system architecture, component interfaces, database/storage schemas, and API endpoint specifications belong to **LIQ-7** and are intentionally excluded from this scope document.
> - **Zero-Cost Constraint:** Development, tooling, and deployment operate under a strict **\$0 paid service budget**.

---

## 1. Introduction

LeafIQ is an AI-powered Android mobile application designed to help paddy farmers identify crop diseases through image-based analysis. Following the product vision (`LIQ-3`), functional requirements (`LIQ-4`), and non-functional requirements (`LIQ-5`), this document finalizes the **Minimum Viable Product (MVP)** boundaries using the **MoSCoW** prioritization framework.

The MVP focuses on delivering a reliable, zero-cost, end-to-end paddy leaf screening workflow—capturing or selecting a leaf photo on an Android smartphone, sending it to a locally hosted FastAPI inference backend running a validated ResNet18 model, and displaying understandable informational results, symptoms, and safe uncertainty handling.

---

## 2. MVP Objective

Define a realistic, testable, and zero-cost Minimum Viable Product for LeafIQ that:

1. Delivers a complete Android-to-local-FastAPI image analysis workflow for paddy leaf screening (**Must Have**).
2. Presents understandable disease predictions (and healthy leaf status if supported by the validated model), honest non-diagnostic confidence scores, disease descriptions/symptoms, and conservative low-confidence handling.
3. Supports high-value farmer usability additions—verified management guidance, local `AsyncStorage` scan history, and app preferences—as **Should Have** targets where delivery capacity permits.
4. Enforces strict scope discipline by excluding cloud infrastructure, user accounts, multi-crop support, offline ML inference, iOS builds, and paid services from the initial MVP.

---

## 3. Product Vision Alignment

This MVP scope directly advances the vision and objectives established in `PRODUCT_VISION.md` (`LIQ-3`):

| Product Vision Element (`LIQ-3`) | MVP Scope Realization (`LIQ-6`) |
| --- | --- |
| **Accessible, affordable, easy-to-use AI screening** | Standalone Android APK with simple camera/gallery workflow and plain-language results |
| **Capture or upload paddy leaf images** | **Must Have:** Device camera capture (`FR-001`), gallery selection (`FR-002`), permission handling (`FR-018`) |
| **Identify supported diseases with trained DL model** | **Must Have:** Image validation/preprocessing (`FR-003`, `FR-004`) and FastAPI + ResNet18 prediction (`FR-005`, `FR-006`) |
| **Display understandable prediction results** | **Must Have:** Disease name (`FR-007`), non-diagnostic confidence (`FR-008`), uncertainty handling (`FR-009`), descriptions/symptoms (`FR-010`) |
| **Zero-cost development target** | **Must Have / Constraint:** 100% free open-source stack, local FastAPI backend, Android APK, \$0 external service spend (`NFR-024`) |
| **Scalable foundation for future improvements** | **Should/Could/Roadmap:** Modular `AsyncStorage` history/preferences (`FR-012`–`FR-014`, `FR-019`) and deferred roadmap items (`LIQ-6` Section 19) |

---

## 4. Target Users

- **Primary Users — Paddy Farmers:** Rice/paddy growers using Android smartphones who need a free, simple way to screen suspicious paddy leaf symptoms and view understandable guidance.
- **Secondary Users — Agricultural Extension Workers / Field Advisors:** Local advisors helping farmers capture leaf images, interpret confidence and symptom descriptions, and consult local agronomic practices.
- **Internal Evaluation Users (Dev / QA):** Project developers and testers validating the Android APK against the local FastAPI backend during `LIQ-2`–`LIQ-7+` milestones.

---

## 5. Core User Journey

The core MVP user journey takes a farmer from launching the Android APK through image acquisition, network-dependent local-backend analysis, and reviewing informational results (with error/uncertainty recovery paths):

```mermaid
journey
    title LeafIQ MVP Core User Journey (Networked Local Backend)
    section Launch & Permissions
      Open LeafIQ Android App: 5: Farmer
      Choose Camera or Gallery: 5: Farmer
      Grant OS Media/Camera Permission: 4: Farmer, Android OS
    section Image Capture & Validation
      Capture or Select Leaf Photo: 5: Farmer
      Validate Format & File Size: 4: Mobile App
    section Local Backend Analysis
      Connect to Local FastAPI Backend: 4: Mobile App, FastAPI
      Preprocess & Run ResNet18 Model: 4: FastAPI, ML Model
    section Review Informational Result
      View Disease Name & Confidence Disclaimer: 5: Farmer, Mobile App
      Read Symptoms or Low-Confidence Warning: 4: Farmer, Mobile App
      Optionally Save to AsyncStorage History: 4: Farmer, Mobile App
```

---

## 6. MoSCoW Prioritization

The MVP scope is categorized using **MoSCoW** (`Must Have`, `Should Have`, `Could Have`, `Won't Have`):

| MoSCoW Category | Scope Item | Mapped FR / NFR | Notes |
| --- | --- | --- | --- |
| **Must Have** | Camera image capture | `FR-001` | Core field input path |
| **Must Have** | Gallery image selection | `FR-002` | Core stored-photo input path |
| **Must Have** | Image validation (format & file size) | `FR-003`, `NFR-010` | Client & backend pre-inference protection |
| **Must Have** | Image preprocessing | `FR-004`, `NFR-003` | Matches validated ML training transforms (`TBD`) |
| **Must Have** | AI-powered paddy disease prediction | `FR-005`, `NFR-002`, `NFR-005` | Requires local FastAPI network connection |
| **Must Have** | Healthy leaf identification (if supported by model) | `FR-006` | Conditional on validated dataset class list (`TBD`) |
| **Must Have** | Disease name and confidence score display | `FR-007`, `FR-008`, `NFR-006` | Informational framing; not guaranteed diagnosis |
| **Must Have** | Disease descriptions and symptoms | `FR-010`, `NFR-015` | Plain-language visual cross-check |
| **Must Have** | Low-confidence and uncertain prediction handling | `FR-009`, `NFR-006` | Threshold `TBD`; recapture + expert advice prompt |
| **Must Have** | Backend connectivity and prediction error handling | `FR-016`, `FR-017`, `NFR-007`, `NFR-008` | Graceful retry & invalid-image messaging |
| **Must Have** | Camera and gallery permission management | `FR-018`, `NFR-014` | Runtime prompts & App Settings guidance |
| **Must Have** | Basic application navigation | `FR-015`, `NFR-015`, `NFR-016` | Expo Router screen transitions |
| **Must Have** | Android APK generation | `NFR-017`, `NFR-018` | Build/deployment deliverable (no separate FR ID) |
| **Should Have** | Local scan history using `AsyncStorage` | `FR-012`, `NFR-009` | On-device persistence for completed scans |
| **Should Have** | View previous scan results | `FR-013`, `NFR-009` | Browse & inspect saved local records |
| **Should Have** | Delete previous scan results | `FR-014`, `NFR-013` | Confirmation-protected local record removal |
| **Should Have** | Verified disease management guidance | `FR-011` | Reference-backed preventive/management tips + disclaimer |
| **Should Have** | Application preferences | `FR-019` | Local settings persisted in `AsyncStorage` |
| **Could Have** | Telugu language support | `FR-020` (specialized) | Specializes `FR-020`'s `TBD` language into Telugu |
| **Could Have** | Dark mode | *None (New Proposed Feature)* | Requires new FR (`TBD`) if prioritized |
| **Could Have** | Sharing prediction results | *None (New Proposed Feature)* | Requires new FR (`TBD`) if prioritized |
| **Could Have** | Enhanced image quality checks | *None (New Proposed Feature)* | E.g., blur/lighting check beyond `FR-003`; needs new FR (`TBD`) |
| **Won't Have** | User authentication | *Excluded* | Consistent with `NFR-014` minimal data collection |
| **Won't Have** | Cloud database | *Excluded* | Avoids remote PII/hosting complexity & cost |
| **Won't Have** | Multi-crop disease detection | *Excluded* | Deferred to long-term roadmap (`NFR-022`) |
| **Won't Have** | AI chatbot | *Excluded* | Out of scope for image classification MVP |
| **Won't Have** | Weather integration | *Excluded* | External API dependency out of scope |
| **Won't Have** | iOS application | *Excluded* | Initial target is Android APK only |
| **Won't Have** | Offline machine learning inference | *Excluded* | MVP relies on networked local FastAPI backend |
| **Won't Have** | Paid cloud infrastructure | *Excluded* | Violates \$0 zero-cost budget (`NFR-024`) |

---

## 7. In-Scope Features

### 7.1 Mandatory MVP Core (**Must Have**)
Every **Must Have** item is mandatory for an acceptable MVP release:
- **Image Acquisition & Permissions:** Camera capture (`FR-001`), gallery image selection (`FR-002`), and Android runtime permission handling (`FR-018`).
- **Validation & Networked Inference Pipeline:** Format/size validation (`FR-003`), model-aligned preprocessing (`FR-004`), and FastAPI ResNet18 prediction (`FR-005`) plus healthy-leaf classification if supported by the validated model (`FR-006`). **Requires active local-network connection to the local FastAPI backend.**
- **Informational Result Presentation:** Clear predicted disease name (`FR-007`), non-diagnostic confidence score display (`FR-008`), low-confidence/uncertain handling (`FR-009`), and plain-language disease descriptions and symptoms (`FR-010`).
- **Shell & Resilience:** Multi-screen Expo Router navigation (`FR-015`), connectivity failure recovery (`FR-016`), invalid-image/prediction error handling (`FR-017`), and installable **Android APK generation**.

### 7.2 Secondary MVP Targets (**Should Have**)
**Should Have** items are targeted for the initial MVP release unless constrained by schedule or unresolved validation blockers:
- **Verified Disease Management Guidance (`FR-011`):** Authoritative preventive and management practices paired with agricultural specialist verification disclaimers.
- **Local Scan History (`FR-012`, `FR-013`, `FR-014`):** Saving, viewing, and deleting prior scan records locally using `AsyncStorage`.
- **Application Preferences (`FR-019`):** Persisting lightweight client settings (e.g., local backend URL configuration or history save options, exact keys `TBD`) in `AsyncStorage`.

### 7.3 Stretch Candidates (**Could Have** — Included Only If Capacity Permits)
- **Telugu Language Support (`FR-020` refinement)**, **Dark Mode**, **Sharing Prediction Results**, and **Enhanced Image Quality Checks**.
- **Gap Note — Proposed Features Without Existing FR IDs:** **Dark mode**, **Sharing prediction results**, and **Enhanced image quality checks** do **not** currently have functional requirement IDs in `FUNCTIONAL_REQUIREMENTS.md`. **Telugu language support** specifies a concrete language for `FR-020` (which currently marks target languages `TBD`). If any of these are pulled into active implementation, corresponding FR specifications (`FR-021+` and `FR-020` update) must be added first.

---

## 8. Out-of-Scope Features

The following items are **Won't Have in the initial MVP** and are explicitly excluded from MVP implementation and testing:

1. **User Authentication:** No sign-up, login, passwords, or user account management.
2. **Cloud Database:** No remote relational/NoSQL database hosting scan history or user profiles.
3. **Multi-Crop Disease Detection:** Only paddy (rice) leaves are within MVP scope.
4. **AI Chatbot:** No conversational LLM assistant or free-text Q&A interface.
5. **Weather Integration:** No external weather forecast or meteorological API calls.
6. **iOS Application:** No iOS build, Xcode configuration, or Apple App Store packaging.
7. **Offline Machine Learning Inference:** No on-device TFLite/ONNX/ExecuTorch inference in the MVP; predictions require network connectivity to the local FastAPI backend.
8. **Paid Cloud Infrastructure:** No paid GPU instances, paid managed hosting, paid APIs, or commercial SaaS services.

*(Also out of scope for `LIQ-6`: Detailed system architecture and API/schema design, which belong to **LIQ-7**.)*

---

## 9. Functional Requirement Traceability Matrix

All 20 functional requirements from `FUNCTIONAL_REQUIREMENTS.md` (`LIQ-4`) mapped to MoSCoW priority and MVP release scope:

| FR ID | Requirement Name | MoSCoW Priority | MVP Release Scope | Notes / Conditions |
| --- | --- | --- | --- | --- |
| `FR-001` | Capture paddy leaf images using the device camera | **Must Have** | In Scope — MVP Core | Requires `FR-018` |
| `FR-002` | Select paddy leaf images from the device gallery | **Must Have** | In Scope — MVP Core | Requires `FR-018` |
| `FR-003` | Validate supported image formats and file sizes | **Must Have** | In Scope — MVP Core | Exact limits `TBD` |
| `FR-004` | Preprocess images according to trained ML model requirements | **Must Have** | In Scope — MVP Core | Exact transforms `TBD` |
| `FR-005` | Predict supported paddy leaf diseases using the trained model | **Must Have** | In Scope — MVP Core | Requires local FastAPI network access |
| `FR-006` | Identify healthy paddy leaves if supported by the model | **Must Have** | In Scope — MVP Core (Conditional) | Contingent on validated dataset having Healthy class (`TBD`) |
| `FR-007` | Display the predicted disease name | **Must Have** | In Scope — MVP Core | Informational label only |
| `FR-008` | Display confidence score without claiming diagnostic accuracy | **Must Have** | In Scope — MVP Core | Must include non-diagnostic disclaimer |
| `FR-009` | Handle uncertain or low-confidence predictions | **Must Have** | In Scope — MVP Core | Confidence threshold `TBD` |
| `FR-010` | Display disease descriptions and symptoms | **Must Have** | In Scope — MVP Core | Curated content per supported class (`TBD`) |
| `FR-011` | Display verified disease management guidance | **Should Have** | In Scope — MVP Target (Secondary) | Requires verified agronomic references (`TBD`) |
| `FR-012` | Save scan results using local storage | **Should Have** | In Scope — MVP Target (Secondary) | Persisted via `AsyncStorage` |
| `FR-013` | Allow users to view previous scan results | **Should Have** | In Scope — MVP Target (Secondary) | Reads from `AsyncStorage` |
| `FR-014` | Allow users to delete previous scan results | **Should Have** | In Scope — MVP Target (Secondary) | Confirmation prompt required |
| `FR-015` | Provide navigation between application screens | **Must Have** | In Scope — MVP Core | Expo Router navigation |
| `FR-016` | Handle backend connectivity failures | **Must Have** | In Scope — MVP Core | Retry & retained image state |
| `FR-017` | Handle invalid images and prediction failures | **Must Have** | In Scope — MVP Core | Structured error feedback |
| `FR-018` | Request and manage camera and gallery permissions | **Must Have** | In Scope — MVP Core | Runtime Android permissions + Settings fallback |
| `FR-019` | Allow users to manage application preferences | **Should Have** | In Scope — MVP Target (Secondary) | Persisted via `AsyncStorage` |
| `FR-020` | Support regional languages (proposed future capability) | **Could Have** (Telugu) | Stretch / Post-MVP Candidate | Specializes regional language target to **Telugu**; English baseline first |

### Additional Proposed Scope Items Without Existing FR IDs

| Proposed Feature / Deliverable | MoSCoW Category | Current FR Status | Recommended Action |
| --- | --- | --- | --- |
| **Android APK generation** | **Must Have** | Covered by `PRODUCT_VISION.md`, `NFR-017`, `NFR-018` (Build Deliverable) | Track as release deliverable & CI/build gate rather than runtime FR |
| **Dark mode** | **Could Have** | **No FR ID in `LIQ-4`** | Define `FR-021` (or equivalent) if promoted into MVP/post-MVP build |
| **Sharing prediction results** | **Could Have** | **No FR ID in `LIQ-4`** | Define `FR-022` (and privacy/disclaimer rules) if promoted |
| **Enhanced image quality checks** | **Could Have** | **No FR ID in `LIQ-4`** (extends beyond `FR-003`) | Define `FR-023` (blur/lighting heuristics `TBD`) if promoted |

---

## 10. Non-Functional Requirement Traceability Matrix

All 25 non-functional requirements from `NON_FUNCTIONAL_REQUIREMENTS.md` (`LIQ-5`) mapped to MVP quality gates and validation methods:

| NFR ID | Requirement Name | Applicable MVP Quality Gate | Validation Method | Status |
| --- | --- | --- | --- | --- |
| `NFR-001` | Application startup performance | Proposed target: cold start `<= 3s` on reference device (`TBD`) | `adb shell am start -W` / Android Profiler (`>= 5` cold starts) | Proposed Target |
| `NFR-002` | Disease prediction response time | Proposed target: end-to-end `<= 5s` over local network (`TBD`) | Client-to-FastAPI end-to-end timing integration test | Proposed Target |
| `NFR-003` | Image preprocessing efficiency | Bounded preprocessing latency without UI thread freeze | Backend `time.perf_counter` profiling & UI responsiveness check | Proposed Target |
| `NFR-004` | CPU and memory utilization | No OOM crashes or leaks across repeated scan cycles | Soak test via Android Profiler & Python memory profiling | Proposed Target |
| `NFR-005` | ML classification performance | Proposed target: `>= 90%` held-out test accuracy (subject to feasibility); macro F1, per-class metrics, confusion matrix, imbalance & leakage checks | Reproducible offline evaluation script on locked held-out test set | Proposed Target (Subject to Validation) |
| `NFR-006` | Prediction confidence & uncertainty handling | Calibrated low-confidence threshold (`TBD`), OOD negative tests, non-diagnostic disclaimer on 100% of results | Threshold sweep, OOD test batch, UI copy inspection | Proposed Target (Threshold TBD) |
| `NFR-007` | Graceful application failure handling | Zero unhandled crashes on fault scenarios | Automated negative unit/integration tests + manual fault QA | Proposed Target |
| `NFR-008` | Backend connectivity recovery | Bounded HTTP timeout (`TBD`), image preserved, retry succeeds when backend returns | Mocked timeout/drop tests + live server toggle test | Proposed Target |
| `NFR-009` | Local storage data integrity | Zero data loss on `AsyncStorage` save/delete (applies to Should Have history/prefs) | Mocked `AsyncStorage` fault tests + Android restart tests | Proposed Target |
| `NFR-010` | Input validation & malicious input protection | Strict MIME/magic-byte, file size (`TBD`), and pixel-dimension (`TBD`) checks before inference | Automated FastAPI negative/malformed payload security tests | Proposed Target |
| `NFR-011` | Secure API communication | Local dev HTTP isolated from mandatory HTTPS/TLS in production profile | Build config, Android network security config, & CORS review | Proposed Policy |
| `NFR-012` | Dependency security & credential management | `0` unresolved critical vulnerabilities at release; `0` secrets committed to GitHub | `npm audit`, Python audit tool (`TBD`), & repo secret scan | Proposed Target |
| `NFR-013` | User image privacy | No external third-party uploads; transient backend processing; delete cleanup (`FR-014`) | Code review, network traffic inspection, storage cleanup check | Proposed Policy |
| `NFR-014` | Minimal personal data collection | No user accounts/PII; least-privilege Android permissions; EXIF GPS stripped/ignored | APK manifest audit, schema audit, FastAPI log check | Proposed Policy |
| `NFR-015` | Farmer-friendly user interface | `<= 3` primary steps after permissions; plain non-jargon language | UX heuristic walkthrough & UI copy audit | Proposed Target |
| `NFR-016` | Accessibility, readability & touch targets | `>= 48 x 48 dp` touch targets; WCAG 2.1 AA contrast (`TBD` palette); font-scale resilience | Accessibility lint, contrast check, Android Accessibility Scanner | Proposed Target |
| `NFR-017` | Android device & OS compatibility | APK installs & passes core smoke tests across defined Android API matrix (`TBD`) | `adb` APK install & smoke test across emulator + physical device | Pending Validation |
| `NFR-018` | Development toolchain compatibility | **Prerequisite Gate:** Verify Node.js `26.13.1`, JDK `27.0.1.1`, `android-37.0`, Build Tools `36.0.0`, Gradle | Expo prebuild, Gradle APK build, & FastAPI startup verification | **Pending Validation (`LIQ-2`)** |
| `NFR-019` | Modular & maintainable architecture | Clean separation of UI, `AsyncStorage` service, API client, FastAPI routes, ML inference | PR architecture review & dependency boundary check | Proposed Standard |
| `NFR-020` | Coding standards & documentation | `tsc --noEmit` clean, linters pass (`TBD`), OpenAPI & docs current | Automated type-check/lint execution & doc review | Proposed Standard |
| `NFR-021` | Automated testing & testability | Proposed target: `>= 80%` automated test coverage on core business logic | Frontend test runner (`TBD`) + backend `pytest --cov` | Proposed Target |
| `NFR-022` | Scalability for additional crops & diseases | Data-driven class/guidance registry; config-driven model loading | Design review & mock multi-class regression test | Proposed Target |
| `NFR-023` | Reproducible development environment | Pinned manifests (`package-lock.json`, Python `python -m pip` reqs), no hardcoded host paths | Clean Windows clone build verification & static path scan | Proposed Standard |
| `NFR-024` | Zero-cost development & service budget | Proposed target: `\$0` paid tools, licenses, APIs, or cloud services | Bill-of-materials license & service audit | Proposed Policy / Target |
| `NFR-025` | Network, battery & storage efficiency | No background polling; bounded upload size (`TBD`); lightweight local storage | Payload inspection, Android Energy Profiler, `AsyncStorage` size check | Proposed Target |

---

## 11. Proposed Technology Stack

### 11.1 Cross-Check Against Existing Documentation

| Stack Item (Proposed in `LIQ-6`) | Existing Docs Status (`LIQ-2`–`LIQ-5`) | Cross-Check Finding / Conflict Report |
| --- | --- | --- |
| **React Native** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Compatibility with Node.js `26.13.1` & JDK `27.0.1.1` pending validation (`LIQ-2`/`NFR-018`). |
| **Expo** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Expo SDK compatibility with `android-37.0` / Build Tools `36.0.0` pending validation. |
| **TypeScript** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Strict compilation gate (`NFR-020`). |
| **Expo Router** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Drives `FR-015` screen navigation. |
| **FastAPI** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Runs locally; packages installed via `python -m pip` (`LIQ-2`). |
| **FastAI** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Python `3.11.9` compatibility with selected FastAI/PyTorch release to be verified at setup. |
| **PyTorch** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Subject to model training & validation (`NFR-005`). |
| **ResNet18 baseline model** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Baseline architecture explicitly subject to model validation. |
| **AsyncStorage** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Supports **Should Have** local history (`FR-012`–`FR-014`) and preferences (`FR-019`). |
| **REST API communication** | Aligned (`LIQ-4` HTTP/JSON, `LIQ-5` API comm) | **Consistent.** Explicitly formalizes HTTP/JSON REST style implied in `FUNCTIONAL_REQUIREMENTS.md`; detailed endpoints deferred to `LIQ-7`. |
| **Local backend deployment** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Requires network access from Android device to local FastAPI host. |
| **Android APK deployment** | Approved (`LIQ-3`, `LIQ-4`, `LIQ-5`) | **Consistent.** Installed via `ADB 37.0.3` / Android APK distribution. |
| **GitHub** | Approved (`LIQ-2`, `LIQ-3`, `LIQ-5`) | **Consistent.** Source control and PR review platform. |
| **Jira** | Approved (`LIQ-2`, `LIQ-3`) | **Consistent.** Task and sprint tracking (`LIQ-2`–`LIQ-6+`). |
| **Google Antigravity** | Approved (`LIQ-2`, `LIQ-3`, `LIQ-5`) | **Consistent.** Verified development IDE. |
| **GitHub CLI** | **Not previously documented in `LIQ-2`–`LIQ-5`** | **Minor Gap / Addition Reported:** `GitHub CLI` (`gh`) was not verified in `DEVELOPMENT_SETUP.md` (`LIQ-2`) or listed in `PRODUCT_VISION.md` (`LIQ-3`). It is free/open-source (zero-cost compliant), but its local installation/authentication status is unverified and optional unless required for contributor automation. |

> **Conflict Summary:** No paid services or contradictory frameworks were introduced. The only stack discrepancy is **GitHub CLI** being newly proposed here without prior verification in `DEVELOPMENT_SETUP.md`. In addition, the toolchain versions recorded in `DEVELOPMENT_SETUP.md` (Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK `android-37.0`, Build Tools `36.0.0`) remain **unvalidated** against React Native, Expo, and Gradle.

---

## 12. High-Level MVP Workflow

> **Network Dependency Note:** In the MVP, the Android APK **must have network connectivity to the local FastAPI backend** (over local Wi-Fi LAN or USB ADB reverse tunnel) to execute predictions. Offline on-device ML inference is out of scope (**Won't Have**).

```mermaid
flowchart TD
    Start["Open LeafIQ Android App (Must Have - FR-015)"] --> InputChoice{"Select Image Source"}
    InputChoice -->|Camera| PermCheck["Check / Request Permissions (Must Have - FR-018)"]
    InputChoice -->|Gallery| PermCheck

    PermCheck -->|Denied| PermUI["Show Rationale / Android Settings Prompt"]
    PermCheck -->|Granted| Acquire["Capture or Select Paddy Leaf Image (FR-001, FR-002)"]

    Acquire --> Validate["Validate Image Format & Size (Must Have - FR-003)"]
    Validate -->|Invalid| InvalidErr["Display Validation Error & Retake (FR-017)"]
    Validate -->|Valid| NetworkReq["Send Photo over Local Network to FastAPI Backend"]

    NetworkReq -->|Backend Unreachable / Timeout| ConnErr["Display Connectivity Error + Retry (Must Have - FR-016)"]
    ConnErr -->|Retry| NetworkReq

    NetworkReq -->|Connected| Preprocess["Preprocess & Run ResNet18 Inference (Must Have - FR-004, FR-005)"]
    Preprocess -->|Failure| PredErr["Display Prediction Error (Must Have - FR-017)"]
    Preprocess -->|Success| ConfCheck{"Confidence >= TBD Threshold? (FR-009)"}

    ConfCheck -->|Low Confidence| Uncertain["Show Uncertain Warning + Retake Guidance (Must Have - FR-009)"]
    ConfCheck -->|Confident| HealthyCheck{"Healthy Class Supported & Predicted? (FR-006)"}

    HealthyCheck -->|Yes| ShowHealthy["Show Healthy Leaf Informational Status + Disclaimer"]
    HealthyCheck -->|No| ShowDisease["Show Disease Name, Non-Diagnostic Confidence & Symptoms (Must Have - FR-007, FR-008, FR-010)"]

    ShowDisease --> Guidance["Show Verified Management Guidance if Included (Should Have - FR-011)"]
    ShowHealthy --> SaveHist["Save Result to AsyncStorage if Included (Should Have - FR-012)"]
    Uncertain --> SaveHist
    Guidance --> SaveHist
```

---

## 13. MVP Deliverables

1. **Validated Toolchain & Dependency Baseline:** Verified compatibility check results for Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK `android-37.0`, Build Tools `36.0.0`, Gradle, Expo/React Native, and Python `3.11.9` (`python -m pip`).
2. **Trained & Evaluated ResNet18 Baseline Model:** Model artifact plus reproducible evaluation report on an independent held-out test set (accuracy, precision, recall, macro F1, per-class metrics, confusion matrix, and calibrated confidence threshold `TBD`).
3. **Local FastAPI Inference Backend:** Runnable local REST API service supporting image validation, model-aligned preprocessing, inference, and structured error responses, installable via `python -m pip`.
4. **LeafIQ Android Mobile Application Source:** Expo + React Native + TypeScript + Expo Router project implementing all **Must Have** features (and targeted **Should Have** features as prioritized).
5. **Curated Disease Reference Content:** Verified plain-language descriptions and symptoms (`FR-010`)—and verified management guidance (`FR-011`) for **Should Have**—for every supported class (`TBD`).
6. **Installable Android APK:** Signed/installable Android APK tested via `adb` against the local FastAPI backend.
7. **Automated Test Suite & Documentation:** Unit/integration tests meeting `NFR-021` targets, repository runbooks, and `LIQ-7` architecture documentation.

---

## 14. MVP Acceptance Criteria

The LeafIQ MVP is considered functionally and scope-complete when:

1. **Must Have Completeness:** All 13 **Must Have** items (Section 6) are implemented, integrated end-to-end, and verified on an Android device/emulator connected to the local FastAPI backend.
2. **Should Have Disposition:** Each **Should Have** item (`FR-011`, `FR-012`, `FR-013`, `FR-014`, `FR-019`) is either delivered and verified or explicitly documented as deferred to a post-MVP iteration before release sign-off.
3. **Strict Scope Boundaries:** Zero **Won't Have** features (user auth, cloud DB, multi-crop, chatbot, weather, iOS, offline ML, paid cloud) are included, and **Could Have** additions without FR IDs are not added silently without corresponding FR definitions.
4. **Honest Informational Framing:** Every prediction screen displays non-diagnostic disclaimers (`FR-008`), handles low-confidence outputs conservatively (`FR-009`), and never fabricates unsupported disease classes or accuracy claims.
5. **Zero-Cost Compliance:** Total external software, API, and infrastructure spend remains **\$0** (`NFR-024`).

---

## 15. Release Readiness Criteria

Before building and distributing the MVP Android APK for evaluation, all of the following release gates must pass (distinguishing proposed targets from verified evidence):

1. **Toolchain Gate (`NFR-018` / `LIQ-2`):** Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK `android-37.0`, Build Tools `36.0.0`, and Gradle produce a clean Android APK without manual workarounds.
2. **ML Validation Gate (`NFR-005`, `NFR-006`):** Independent held-out evaluation report completed (proposed `>= 90%` accuracy target checked for feasibility; precision, recall, macro F1, per-class metrics, confusion matrix, data-leakage audit, and OOD/low-confidence calibration documented).
3. **Automated Quality Gate (`NFR-020`, `NFR-021`):** TypeScript check (`tsc --noEmit`), linters, backend/frontend automated test suites (proposed `>= 80%` core business logic coverage target), and fault-handling tests pass.
4. **Performance Gate (`NFR-001`, `NFR-002`):** Cold startup (`<= 3s` proposed target) and networked local-backend prediction (`<= 5s` proposed target) measured and recorded against the defined reference device and host (`TBD`).
5. **Security & Privacy Gate (`NFR-010`–`NFR-014`):** Zero unresolved critical dependency vulnerabilities (`NFR-012`), zero secrets committed to GitHub, upload validation verified, and least-privilege Android permissions verified.
6. **APK Smoke Test Gate (`NFR-017`):** End-to-end scan, error-recovery, and permission flows verified on a physical Android device or target emulator connected to the local FastAPI backend.

---

## 16. Risks and Dependencies

### Key Risks
1. **Unvalidated Toolchain Compatibility (`LIQ-2` / `NFR-018`):** Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK `android-37.0`, and Build Tools `36.0.0` are newer than many existing React Native/Expo/Gradle defaults and have **not yet been validated**. Native Android build failures could delay implementation until versions are verified or adjusted.
2. **Dataset & ML Feasibility (`NFR-005`, `NFR-006`):** Achieving the proposed `>= 90%` accuracy target, confirming whether a `Healthy` class is supported (`FR-006`), and preventing data leakage depend on the finalized paddy dataset.
3. **Local Network Dependency (`Won't Have` Offline ML):** Because the MVP requires network access to the local FastAPI backend, field testing away from local Wi-Fi or a tethered laptop running FastAPI will hit connectivity errors (`FR-016`).
4. **Scope Creep from `Could Have` Features:** Implementing Dark Mode, Result Sharing, Enhanced Quality Checks, or Telugu localization prematurely could delay **Must Have** core delivery and bypass formal FR specification.
5. **Windows Application Control (`LIQ-2`):** Scripts or docs invoking `pip.exe` directly instead of `python -m pip` will fail on the Windows development workstation.

### Key Dependencies
- **LIQ-2 (`DEVELOPMENT_SETUP.md`):** Completion of toolchain compatibility checks as an **implementation prerequisite**.
- **LIQ-7 (Next Task):** Detailed system architecture, folder structure, API contract, and storage schema design.
- **ML Training & Dataset Availability:** Curated paddy leaf dataset, trained ResNet18 artifact, and agronomic reference text (`FR-010`, `FR-011`).

---

## 17. Technical Constraints

1. **Toolchain Implementation Prerequisites (`DEVELOPMENT_SETUP.md`):** Before application implementation begins, compatibility must be verified for **Node.js `26.13.1`**, **Java JDK `27.0.1.1`**, **Android SDK Platform `android-37.0`**, **Android Build Tools `36.0.0`**, and **Gradle** with the selected React Native/Expo versions.
2. **Windows `pip` Invocation:** All Python dependency installation and auditing commands must use `python -m pip` because Windows Application Control blocks `pip.exe`.
3. **Network-Connected Local Backend:** The Android APK relies on REST API calls to a locally hosted FastAPI service; no offline inference runtime is bundled in the MVP.
4. **Android-Only Distribution:** Initial deployment targets an Android APK (`ADB 37.0.3`, `ANDROID_HOME` configured); iOS builds are excluded.
5. **Architecture Deferred to `LIQ-7`:** Exact FastAPI endpoint routes, TypeScript module layout, and `AsyncStorage` schema definitions are deferred to `LIQ-7`.

---

## 18. Cost Constraints

Consistent with `PRODUCT_VISION.md` (`LIQ-3`) and `NFR-024` (`LIQ-5`):

- **Paid Development & Service Budget:** **\$0 (Zero)**.
- **Zero Paid Services Permitted:** No paid cloud compute, paid ML inference endpoints, paid image storage, paid analytics/crash-reporting tiers, or commercial UI/SDK licenses may be introduced in the MVP.
- **Open-Source & Free Tooling Only:** React Native, Expo, TypeScript, Expo Router, AsyncStorage, FastAPI, FastAI, PyTorch, ResNet18, GitHub, Jira free tier, Google Antigravity, and optional GitHub CLI (if verified locally).

---

## 19. Future Enhancement Roadmap

Items deferred beyond the initial MVP core (spanning `Could Have`, `Won't Have`, and `PRODUCT_VISION.md` long-term goals):

| Roadmap Horizon | Candidate Enhancements | Notes / Dependencies |
| --- | --- | --- |
| **Post-MVP Phase 1 (Quick Extensions)** | Telugu language localization (`FR-020`), Dark Mode, Sharing prediction results, Enhanced image quality checks | Requires new FRs (`FR-021+`) for unmapped items and verified Telugu agronomic translations |
| **Post-MVP Phase 2 (Field & Edge)** | Offline on-device ML inference (e.g., mobile model export/quantization), additional regional languages (`FR-020`) | Eliminates local-backend network dependency in remote paddy fields |
| **Post-MVP Phase 3 (Scale & Ecosystem)** | Multi-crop disease detection (`NFR-022`), optional cloud hosting with mandatory HTTPS (`NFR-011`) and cloud DB, user accounts, weather integration, AI advisory chatbot, iOS app | Requires revisiting \$0 budget constraint (`NFR-024`) and privacy/auth architecture |

---

## 20. Assumptions and Open Questions

### Assumptions
- Target users have an Android smartphone with a working camera and local network/USB access to the local FastAPI host during MVP validation.
- A suitable paddy leaf disease dataset is available for training and independent held-out evaluation of the ResNet18 baseline model.
- Open-source Expo/React Native/FastAPI/PyTorch packages remain free and compatible with a viable toolchain configuration.

### Unresolved Decisions & Open Questions (For Manual Review)
1. **Toolchain Compatibility Prerequisite (`LIQ-2` / `NFR-018`):** Are Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK `android-37.0`, and Build Tools `36.0.0` compatible with the target Expo / React Native / Gradle versions, or must approved toolchain/SDK versions be adjusted before `LIQ-7`/implementation?
2. **GitHub CLI (`gh`) Verification:** Is `GitHub CLI` installed and authenticated on the Windows workstation, or should it remain optional alongside standard `git` (`2.56.1`)?
3. **Should Have Inclusion Cutoff:** Should all five **Should Have** features (`FR-011`, `FR-012`, `FR-013`, `FR-014`, `FR-019`) ship in the initial MVP APK, or will `FR-011` (verified guidance) and `FR-012`–`FR-014` (scan history) be gated on content curation and schedule?
4. **Healthy Class Support (`FR-006`):** Does the chosen paddy dataset include a verified `Healthy` class alongside disease classes (`TBD`)?
5. **Confidence Threshold & Reference Hardware (`FR-009`, `NFR-001`, `NFR-002`, `NFR-006`):** What calibrated confidence threshold, supported disease class list, image size/format limits (`FR-003`), and reference Android/host hardware specs will be locked before release testing?
6. **New FRs for `Could Have` Candidates:** If **Dark Mode**, **Sharing Prediction Results**, or **Enhanced Image Quality Checks** are approved for future work, who will author their corresponding functional requirements in `FUNCTIONAL_REQUIREMENTS.md`?

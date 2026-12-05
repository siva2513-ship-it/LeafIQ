# LeafIQ Non-Functional Requirements Specification

Document for Jira task **LIQ-5: Define Non-Functional Requirements for LeafIQ**.

> **Scope, Verification & Boundary Notice:**
> - This document is aligned with [PRODUCT_VISION.md](./PRODUCT_VISION.md) (`LIQ-3`), [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) (`LIQ-2`), and [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) (`LIQ-4`).
> - **Proposed Targets vs. Verified Measurements:** All quantitative metrics in this specification are **proposed quality targets** for design and testing. No runtime benchmarks, device profiles, or ML accuracy results have been measured or verified at this stage. Unconfirmed thresholds and reference configurations are marked **TBD**.
> - **Non-Diagnostic Framing:** Model predictions and confidence scores are informational decision-support aids only and must never be presented as guaranteed diagnostic accuracy.
> - **MVP Scope Exclusion:** Finalizing MVP scope and release cutoffs belongs to **LIQ-6** and is intentionally excluded here.
> - **Zero-Cost Constraint:** No paid cloud services, commercial licenses, or enterprise infrastructure are introduced.

---

## 1. Introduction

LeafIQ is an AI-powered Android mobile application designed to help paddy farmers identify crop diseases through image-based analysis. Consistent with `PRODUCT_VISION.md` and `FUNCTIONAL_REQUIREMENTS.md`, the system consists of a React Native (Expo + TypeScript + Expo Router + `AsyncStorage`) Android client communicating with a local Python FastAPI inference backend powered by a FastAI / PyTorch / ResNet18 deep learning model (subject to model validation).

While `FUNCTIONAL_REQUIREMENTS.md` (`LIQ-4`) defines *what* LeafIQ does (`FR-001` through `FR-020`), this document specifies *how well* the system must perform across quality attributes including performance, ML evaluation rigor, reliability, security, privacy, usability, compatibility, maintainability, testability, scalability, portability, cost, and resource efficiency (`NFR-001` through `NFR-025`).

---

## 2. Purpose and Scope

### Purpose
- Define measurable, verifiable non-functional requirements (**NFR-001** through **NFR-025**) aligned with LeafIQ's zero-cost, farmer-first product vision.
- Establish clear ML evaluation methodology and uncertainty safeguards before model training and validation results are claimed.
- Capture outstanding development toolchain compatibility checks identified in `DEVELOPMENT_SETUP.md` (`LIQ-2`).
- Provide explicit verification methods, measurement conditions, and traceability to functional requirements (`FR-001`–`FR-020`).

### Scope
- **In Scope:** Quality attributes for the LeafIQ Android APK client, `AsyncStorage` local persistence, local FastAPI backend, ML training/inference evaluation standards, and local development/deployment constraints.
- **Out of Scope:**
  - MVP feature selection and release phasing (deferred to **LIQ-6**).
  - Implementation of application source code or dependency installation/downgrading.
  - Paid third-party monitoring, commercial cloud hosting, or enterprise security infrastructure.

---

## 3. Quality Attributes

LeafIQ organizes its non-functional quality requirements into thirteen attribute domains mapped to `NFR-001` through `NFR-025`:

| Quality Attribute | Requirement IDs | Summary Focus |
| --- | --- | --- |
| **Performance** | `NFR-001` – `NFR-004` | Cold startup time, end-to-end prediction latency, preprocessing efficiency, CPU/memory bounds |
| **Machine Learning Quality** | `NFR-005` – `NFR-006` | Held-out evaluation metrics, imbalance/leakage controls, confidence & uncertainty handling |
| **Reliability** | `NFR-007` – `NFR-009` | Graceful failure handling, backend connectivity recovery, `AsyncStorage` integrity |
| **Security** | `NFR-010` – `NFR-012` | Input/upload hardening, dev vs. production API transport security, dependency & secret hygiene |
| **Privacy** | `NFR-013` – `NFR-014` | User image retention/privacy and minimal personal data collection |
| **Usability & Accessibility** | `NFR-015` – `NFR-016` | Farmer-friendly workflows, readability, contrast, and touch target sizing |
| **Compatibility** | `NFR-017` – `NFR-018` | Android device/OS support and pending `LIQ-2` toolchain compatibility validation |
| **Maintainability** | `NFR-019` – `NFR-020` | Modular Expo/FastAPI/ML separation, coding standards, and documentation |
| **Testability** | `NFR-021` | Automated unit/integration testing and core business logic coverage targets |
| **Scalability** | `NFR-022` | Extensibility for additional paddy diseases, crops, and guidance metadata |
| **Portability** | `NFR-023` | Reproducible setup across Windows development environments (`python -m pip`, pinned manifests) |
| **Cost Constraints** | `NFR-024` | Strict \$0 paid development and service budget target |
| **Resource Efficiency** | `NFR-025` | Network payload discipline, battery awareness, and local device storage limits |

---

## 4. Performance Requirements

### NFR-001: Application Startup Performance
- **Unique NFR ID:** `NFR-001`
- **Category:** Performance
- **Requirement Name:** Application Startup Performance
- **Description:** The LeafIQ Android application shall launch cleanly and reach an interactive initial screen promptly so farmers can begin scanning leaves without perceptible delay.
- **Rationale:** Farmers using the app in field conditions expect immediate responsiveness when inspecting crop symptoms.
- **Priority:** High
- **Measurable Acceptance Criteria:** Proposed target: Application cold startup time from app icon tap to interactive Home/Scan screen is **within 3 seconds** on a defined reference Android device.
- **Verification Method:** Instrumented cold-start timing via Android Studio Profiler / `adb shell am start -W` across at least 5 cold-start runs (median and worst-case recorded).
- **Measurement Conditions:** Android release/preview APK running on a defined mid-range reference Android device (`TBD` model, RAM, and Android API level) after process termination and cache stabilization; excludes first-launch OS permission dialog interaction time.
- **Related Functional Requirement IDs:** `FR-015`
- **Dependencies:** `NFR-017`, `NFR-018`
- **Validation Status:** Proposed Target (Pending Measurement)

### NFR-002: Disease Prediction Response Time
- **Unique NFR ID:** `NFR-002`
- **Category:** Performance
- **Requirement Name:** Disease Prediction Response Time
- **Description:** The end-to-end disease prediction workflow—from submitting a validated leaf image in the mobile app through FastAPI preprocessing, model inference, and rendering the result screen—shall complete within an acceptable interactive threshold.
- **Rationale:** Long waits during leaf analysis discourage field adoption and increase user uncertainty about whether the app has frozen.
- **Priority:** High
- **Measurable Acceptance Criteria:** Proposed target: End-to-end prediction response time is **within 5 seconds** (95th percentile, `TBD` sample size) under defined local network and backend conditions, with visible loading feedback shown immediately upon submission.
- **Verification Method:** Automated integration timing tests and end-to-end client-to-backend request instrumentation measuring `submit_tap` to `result_rendered`.
- **Measurement Conditions:** Validated leaf image within `TBD` size limits transmitted over defined local Wi-Fi LAN or USB ADB reverse tunnel to the local FastAPI backend running on defined development host hardware (`TBD` CPU/GPU/RAM), with the ResNet18 model preloaded in memory (excluding initial server cold boot).
- **Related Functional Requirement IDs:** `FR-003`, `FR-004`, `FR-005`, `FR-007`, `FR-008`, `FR-009`
- **Dependencies:** `NFR-003`, `NFR-004`, `NFR-025`
- **Validation Status:** Proposed Target (Pending Measurement)

### NFR-003: Image Preprocessing Efficiency
- **Unique NFR ID:** `NFR-003`
- **Category:** Performance
- **Requirement Name:** Image Preprocessing Efficiency
- **Description:** Client-side image preparation (optional resizing/compression if adopted, `TBD`) and backend image decoding, EXIF orientation handling, resizing, and tensor normalization shall execute efficiently without blocking the FastAPI event loop or stalling the mobile UI thread.
- **Rationale:** High-resolution smartphone camera photos can cause avoidable network overhead and CPU bottlenecks if decoded or transformed inefficiently.
- **Priority:** Medium
- **Measurable Acceptance Criteria:** Backend preprocessing overhead accounts for a bounded fraction of the end-to-end budget (`TBD` ms target per image on reference host), and mobile UI frame drops do not freeze user controls during image selection or upload preparation.
- **Verification Method:** Backend unit/benchmark profiling (`time.perf_counter`) across representative smartphone image resolutions (`TBD`) and React Native UI thread profiling.
- **Measurement Conditions:** Test batch of representative JPEG/PNG images (`TBD` resolutions and file sizes) processed against the FastAPI preprocessing module on reference host hardware (`TBD`).
- **Related Functional Requirement IDs:** `FR-003`, `FR-004`
- **Dependencies:** `NFR-002`, `NFR-004`, `NFR-025`
- **Validation Status:** Proposed Target (Thresholds TBD)

### NFR-004: CPU and Memory Utilization
- **Unique NFR ID:** `NFR-004`
- **Category:** Performance
- **Requirement Name:** CPU and Memory Utilization
- **Description:** Both the Android client and the local FastAPI + PyTorch/FastAI backend shall operate within sustainable CPU and RAM footprints without memory leaks across repeated consecutive scans.
- **Rationale:** Mobile devices in agricultural contexts frequently have constrained RAM, and local backend hosts must remain stable across repeated inference requests.
- **Priority:** Medium
- **Measurable Acceptance Criteria:** No out-of-memory crashes or unbounded memory growth across `TBD` consecutive image scan cycles on either the Android client or FastAPI server; peak memory ceilings (`TBD` MB client / `TBD` MB backend) remain within target hardware limits.
- **Verification Method:** Repeated-scan soak test (`TBD` iterations) monitored via Android Profiler / `dumpsys meminfo` and Python memory/process monitoring (`psutil` / FastAPI server metrics).
- **Measurement Conditions:** Defined reference Android device (`TBD`) and local backend host (`TBD`) running sequential image capture, prediction, and history save/view cycles.
- **Related Functional Requirement IDs:** `FR-001`, `FR-002`, `FR-004`, `FR-005`, `FR-012`, `FR-013`
- **Dependencies:** `NFR-002`, `NFR-003`, `NFR-025`
- **Validation Status:** Proposed Target (Thresholds TBD)

---

## 5. Machine Learning Quality Requirements

> **Important ML Framing:** No model accuracy, dataset composition, or confidence threshold has been verified yet. Confidence scores must never be presented as guaranteed diagnostic accuracy. Limitations involving unsupported disease classes, unfamiliar/out-of-distribution images, poor lighting, and low-confidence outputs must be transparently handled and communicated.

### NFR-005: Machine Learning Classification Performance
- **Unique NFR ID:** `NFR-005`
- **Category:** Machine Learning Quality
- **Requirement Name:** Machine Learning Classification Performance
- **Description:** The trained FastAI / PyTorch / ResNet18 model shall undergo rigorous offline evaluation on an independent held-out test dataset before release, reporting comprehensive multi-class metrics and addressing class imbalance and data leakage.
- **Rationale:** Relying solely on overall accuracy can hide poor performance on minority paddy disease classes or inflate scores caused by near-duplicate images leaking across splits.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Proposed target: **At least 90% overall test accuracy** on an independent held-out test dataset, **subject to feasibility validation** on the finalized paddy dataset.
  - Evaluation report must include **accuracy, precision, recall, macro F1-score, per-class performance metrics, and full confusion matrix analysis** (minimum acceptable per-class F1/recall floor `TBD`).
  - Training/validation/test splits must enforce strict **data leakage prevention** (e.g., grouping augmented variants, burst shots, or field-session photos from the same leaf/source into a single split, exact grouping key `TBD`).
  - **Class imbalance** in training data must be measured and mitigated during training/evaluation (e.g., class-weighted loss, stratified splitting, or controlled augmentation—exact strategy `TBD`) rather than masked by majority-class accuracy.
- **Verification Method:** Reproducible ML evaluation script executed on the locked held-out test set producing metric tables, per-class precision/recall/F1 breakdowns, and a confusion matrix artifact.
- **Measurement Conditions:** Independent held-out test dataset (`TBD` sample count and class list) never used during training, hyperparameter tuning, or threshold calibration, evaluated using the exact preprocessing pipeline defined for `FR-004`.
- **Related Functional Requirement IDs:** `FR-004`, `FR-005`, `FR-006`
- **Dependencies:** `NFR-006`, `NFR-021`
- **Validation Status:** Proposed Target (Subject to Dataset & Model Feasibility Validation)

### NFR-006: Prediction Confidence and Uncertainty Handling
- **Unique NFR ID:** `NFR-006`
- **Category:** Machine Learning Quality
- **Requirement Name:** Prediction Confidence and Uncertainty Handling
- **Description:** The model inference pipeline and mobile UI shall calibrate/interpret prediction confidence conservatively, handle low-confidence or ambiguous outputs explicitly, and document limitations for unsupported diseases and unfamiliar (out-of-distribution) images.
- **Rationale:** Closed-set classifiers (such as a standard ResNet18 softmax head) assign probabilities summing to 100% even when given non-paddy objects, heavily blurred images, or unsupported paddy diseases. Treating raw confidence as diagnostic certainty risks misleading farmers.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Any prediction with confidence below the calibrated threshold (`TBD`, established during validation) triggers the uncertain/low-confidence workflow (`FR-009`) instead of an assertive disease identification.
  - Out-of-distribution / unfamiliar image tests (`TBD` negative test set: non-leaf, non-paddy, extreme blur/darkness) and calibration checks (`TBD` Expected Calibration Error or temperature-scaling evaluation) are documented prior to release.
  - 100% of result views display non-diagnostic informational framing (`FR-008`) and note that unsupported diseases or poor image quality cannot be reliably classified.
- **Verification Method:** Validation-set threshold sweep / calibration analysis, negative/OOD test suite execution, and UI copy verification.
- **Measurement Conditions:** Validation split and curated negative/ambiguous image test set (`TBD`) evaluated with the candidate trained model prior to setting the production `TBD` confidence threshold.
- **Related Functional Requirement IDs:** `FR-005`, `FR-006`, `FR-008`, `FR-009`
- **Dependencies:** `NFR-005`, `NFR-007`
- **Validation Status:** Proposed Target (Threshold & Calibration Method TBD)

---

## 6. Reliability Requirements

### NFR-007: Graceful Application Failure Handling
- **Unique NFR ID:** `NFR-007`
- **Category:** Reliability
- **Requirement Name:** Graceful Application Failure Handling
- **Description:** Unhandled exceptions, invalid image inputs, permission denials, or backend inference errors shall be caught cleanly across both the React Native client and FastAPI backend without app crashes, frozen loading states, or exposed technical stack traces.
- **Rationale:** Unexpected crashes or raw error dumps erode farmer trust and prevent recovery in the field.
- **Priority:** High
- **Measurable Acceptance Criteria:** Zero unhandled crash events across defined negative test scenarios (denied permissions, corrupted files, unsupported formats, backend `4xx`/`5xx` responses); loading indicators terminate cleanly within `TBD` ms on error.
- **Verification Method:** Automated error-path unit/integration tests and manual exploratory fault-injection QA on Android.
- **Measurement Conditions:** Fault-injection test suite simulating malformed multipart uploads, corrupted image bytes, permission revocations, and FastAPI internal exceptions.
- **Related Functional Requirement IDs:** `FR-003`, `FR-004`, `FR-005`, `FR-016`, `FR-017`, `FR-018`
- **Dependencies:** `NFR-008`, `NFR-010`
- **Validation Status:** Proposed Target (Pending Verification)

### NFR-008: Backend Connectivity Recovery
- **Unique NFR ID:** `NFR-008`
- **Category:** Reliability
- **Requirement Name:** Backend Connectivity Recovery
- **Description:** The mobile client shall enforce bounded HTTP request timeouts (`TBD` seconds), preserve user state (selected/captured leaf image) during transient network failures, and enable one-tap retry recovery when the local FastAPI backend becomes reachable again.
- **Rationale:** Local Wi-Fi connections or locally hosted development backends may drop or start after the user has already captured a photo.
- **Priority:** High
- **Measurable Acceptance Criteria:** Requests to an unreachable/stalled backend fail cleanly within the configured timeout (`TBD` seconds), retain the active image URI in memory, and succeed on retry once connectivity is restored without requiring the user to re-capture the photo.
- **Verification Method:** Integration tests with mocked network drops/timeouts and manual testing toggling the local FastAPI server offline and online.
- **Measurement Conditions:** Android client connected over local network/ADB to local FastAPI service under simulated server-down, packet-drop, and slow-response conditions (`TBD` timeout value).
- **Related Functional Requirement IDs:** `FR-016`, `FR-019`
- **Dependencies:** `NFR-007`, `NFR-025`
- **Validation Status:** Proposed Target (Timeout TBD)

### NFR-009: Local Storage Data Integrity
- **Unique NFR ID:** `NFR-009`
- **Category:** Reliability
- **Requirement Name:** Local Storage Data Integrity
- **Description:** Scan history records and application preferences stored in `AsyncStorage` shall maintain schema integrity across writes, reads, deletions, and app restarts, and recover safely if a stored entry or referenced image file is malformed or missing.
- **Rationale:** Farmers rely on saved scan history for field follow-up and discussions with agricultural advisors; partial writes or missing thumbnails must not corrupt the entire history screen.
- **Priority:** Medium
- **Measurable Acceptance Criteria:** Zero data loss on valid save/delete operations across `TBD` app restart cycles; corrupted/unparseable individual records or missing local image files do not crash the History screen (`FR-013`) and degrade gracefully with fallback display or safe cleanup.
- **Verification Method:** Unit tests with mocked `AsyncStorage` (including corrupted JSON payloads and missing file URIs) plus Android persistence integration tests.
- **Measurement Conditions:** Android test build executing consecutive save, restart, view, and delete operations alongside fault-injected `AsyncStorage` states.
- **Related Functional Requirement IDs:** `FR-012`, `FR-013`, `FR-014`, `FR-019`
- **Dependencies:** `NFR-007`, `NFR-021`
- **Validation Status:** Proposed Target (Pending Verification)

---

## 7. Security Requirements

> **Local Development vs. Production Deployment Distinction:** During local development and local-backend evaluation (`PRODUCT_VISION.md`), HTTP communication over loopback, USB ADB reverse forwarding, or an isolated local development LAN may be used for convenience. For any **production or external-network deployment**, encrypted transport (**HTTPS/TLS**) is mandatory. Secrets, tokens, and signing credentials must never be committed to GitHub in either environment.

### NFR-010: Input Validation and Malicious Input Protection
- **Unique NFR ID:** `NFR-010`
- **Category:** Security
- **Requirement Name:** Input Validation and Malicious Input Protection
- **Description:** The FastAPI backend and mobile client shall enforce strict allowlist validation on uploaded files (MIME type, magic bytes/image header verification, maximum payload size `TBD`, and maximum pixel dimensions `TBD` to prevent decompression bombs) and sanitize any stored/rendered metadata.
- **Rationale:** Unvalidated file uploads expose the FastAPI service to malformed payloads, oversized uploads, path traversal in filenames, or image-decoding denial-of-service attacks.
- **Priority:** High
- **Measurable Acceptance Criteria:** 100% of test payloads involving disallowed extensions, spoofed MIME headers, oversized files (`>` `TBD` MB), path-traversal filenames, or malformed/decompression-bomb images are rejected with `4xx` responses before model inference executes.
- **Verification Method:** Automated API security/negative-input test suite against FastAPI endpoints and static code inspection of upload handling.
- **Measurement Conditions:** FastAPI test client submitting crafted valid and malicious multipart payloads against the prediction endpoint.
- **Related Functional Requirement IDs:** `FR-003`, `FR-004`, `FR-017`
- **Dependencies:** `NFR-007`
- **Validation Status:** Proposed Target (Limits TBD)

### NFR-011: Secure API Communication
- **Unique NFR ID:** `NFR-011`
- **Category:** Security
- **Requirement Name:** Secure API Communication
- **Description:** API communication between the LeafIQ mobile app and backend shall enforce environment-appropriate transport security, distinguishing local development workflows from production deployments.
- **Rationale:** Protecting leaf images, user preferences, and prediction payloads in transit prevents interception or tampering on untrusted networks while remaining practical for zero-cost local development.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - **Local Development Mode:** Cleartext HTTP is restricted strictly to explicitly configured local development endpoints (e.g., `localhost`, emulator loopback, or trusted local dev host `TBD`) and must not be left enabled by default in production release builds.
  - **Production / Non-Local Deployment:** 100% of API requests require **HTTPS (TLS 1.2 or higher)** with valid certificate verification; cleartext HTTP traffic is blocked via Android network security configuration in production builds.
  - FastAPI CORS and endpoint exposure are scoped explicitly rather than left unrestricted in production.
- **Verification Method:** Inspection of Android network security configuration, Expo build environment config, FastAPI CORS settings, and integration tests verifying HTTPS enforcement in production profile.
- **Measurement Conditions:** Evaluated separately against local development profile (`DEBUG`/local backend) and production release APK profile.
- **Related Functional Requirement IDs:** `FR-005`, `FR-016`, `FR-019`
- **Dependencies:** `NFR-012`, `NFR-013`
- **Validation Status:** Proposed Policy (Pending Implementation & Build Profile Verification)

### NFR-012: Dependency Security and Credential Management
- **Unique NFR ID:** `NFR-012`
- **Category:** Security
- **Requirement Name:** Dependency Security and Credential Management
- **Description:** Project dependencies (Node.js/npm and Python/`python -m pip`) shall be scanned for known vulnerabilities before release, and all secrets, signing keys, and environment-specific credentials shall be excluded from version control.
- **Rationale:** Third-party ML, web, and mobile packages can introduce critical vulnerabilities, and accidentally committed secrets in GitHub expose the repository permanently.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Proposed target: **Zero known unresolved critical security vulnerabilities** across npm and Python dependencies at release time (verified via `npm audit` / `pip-audit` or equivalent free OSS scanners).
  - **Zero secrets committed to GitHub:** No API tokens, passwords, `.env` secrets, or Android release keystores appear in git history or tracked files (`.gitignore` rules enforced).
- **Verification Method:** Automated dependency vulnerability audit commands (`npm audit`, `python -m pip` audit tooling `TBD`) and secret-scanning checks on the repository before release.
- **Measurement Conditions:** Executed against locked dependency manifests (`package-lock.json`, `requirements.txt` / lockfile `TBD`) and full repository tree on target release branch.
- **Related Functional Requirement IDs:** `FR-019`
- **Dependencies:** `NFR-011`, `NFR-023`, `NFR-024`
- **Validation Status:** Proposed Target (Pending Dependency Selection & Audit)

---

## 8. Privacy Requirements

### NFR-013: User Image Privacy
- **Unique NFR ID:** `NFR-013`
- **Category:** Privacy
- **Requirement Name:** User Image Privacy
- **Description:** User-captured and uploaded paddy leaf images shall be used exclusively for disease analysis and user-controlled local scan history (`AsyncStorage`/local device storage), with clear environment boundaries between local processing and any future remote deployment.
- **Rationale:** Farmers expect photos taken on their devices not to be silently uploaded to external third parties, monetized, or retained on servers without consent.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Zero images are transmitted to external third-party cloud APIs or analytics services.
  - During local backend inference, submitted images are processed transiently in memory or temporary files cleaned up immediately after prediction (`TBD` cleanup verification), unless explicitly retained by the user locally on-device (`FR-012`).
  - Deleting a scan record (`FR-014`) removes app-stored scan metadata (and any app-managed cached image copy, `TBD`) from local storage.
  - Camera/gallery access occurs only upon explicit user action and granted OS permission (`FR-018`).
- **Verification Method:** Code review of image upload/temp-file lifecycle, network traffic inspection during idle and scan flows, and verification of delete-flow storage cleanup.
- **Measurement Conditions:** Tested during active scan and delete flows on both local development backend and release APK configuration.
- **Related Functional Requirement IDs:** `FR-001`, `FR-002`, `FR-012`, `FR-014`, `FR-018`
- **Dependencies:** `NFR-011`, `NFR-014`
- **Validation Status:** Proposed Policy (Pending Verification)

### NFR-014: Minimal Personal Data Collection
- **Unique NFR ID:** `NFR-014`
- **Category:** Privacy
- **Requirement Name:** Minimal Personal Data Collection
- **Description:** LeafIQ shall operate without requiring user accounts, phone numbers, email addresses, precise GPS location, or unrelated device identifiers, collecting only the minimum technical data needed to analyze leaf images and persist user-initiated history/preferences locally.
- **Rationale:** Minimizing personal data collection protects farmer privacy, eliminates authentication friction, and supports zero-cost local operation without user-database overhead.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - App functions end-to-end without login/registration or collecting personally identifiable information (PII).
  - Android manifest requests only permissions strictly required by functional features (e.g., Camera and Media/Gallery read access per `FR-018`, plus Internet/Network access for backend requests)—no background location, contacts, or device-ID tracking permissions.
  - EXIF metadata (such as embedded GPS tags in camera photos) is stripped or ignored during backend processing and never logged or stored server-side.
- **Verification Method:** Inspection of `AndroidManifest.xml` / Expo `app.json` permissions, `AsyncStorage` schema audit, and FastAPI logging inspection.
- **Measurement Conditions:** Inspected on built Android APK manifest and local FastAPI log output across full scan workflows.
- **Related Functional Requirement IDs:** `FR-001`, `FR-002`, `FR-012`, `FR-018`, `FR-019`
- **Dependencies:** `NFR-013`
- **Validation Status:** Proposed Policy (Pending Verification)

---

## 9. Usability and Accessibility Requirements

### NFR-015: Farmer-Friendly User Interface
- **Unique NFR ID:** `NFR-015`
- **Category:** Usability & Accessibility
- **Requirement Name:** Farmer-Friendly User Interface
- **Description:** The mobile interface shall feature a clean, uncluttered layout with plain, jargon-free language, clear visual hierarchy, and a minimal number of steps from app launch to viewing a leaf prediction and guidance.
- **Rationale:** Primary users are paddy farmers who may have varying levels of smartphone literacy and often use the app outdoors in bright sunlight.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Core workflow (choose Camera/Gallery -> preview/confirm -> view prediction/guidance) completes in `<= 3` primary user interactions after permission grant (`TBD` exact screen count).
  - All primary labels, error messages, and disease descriptions avoid raw technical jargon (e.g., HTTP codes, stack traces, raw tensor/class keys) and clearly separate informational guidance from diagnostic claims.
  - Architecture supports externalized UI text to enable future regional languages (`FR-020`).
- **Verification Method:** UX heuristic walkthrough, screen-flow step count verification, and copy review against `PRODUCT_VISION.md` and `FUNCTIONAL_REQUIREMENTS.md`.
- **Measurement Conditions:** Evaluated across all core screens (`Home/Scan`, `Result`, `History`, `Preferences`) on a reference Android smartphone screen size (`TBD`).
- **Related Functional Requirement IDs:** `FR-007`, `FR-008`, `FR-009`, `FR-010`, `FR-011`, `FR-015`, `FR-020`
- **Dependencies:** `NFR-016`
- **Validation Status:** Proposed Target (Pending UI Design & Review)

### NFR-016: Accessibility, Readability and Touch Target Requirements
- **Unique NFR ID:** `NFR-016`
- **Category:** Usability & Accessibility
- **Requirement Name:** Accessibility, Readability and Touch Target Requirements
- **Description:** Interactive controls, typography, color contrast, and screen-reader labels shall support comfortable one-handed operation and outdoor legibility across varied screen sizes and OS font-scaling preferences.
- **Rationale:** Field use involves sunlight glare, movement, and diverse visual capabilities; small buttons or low-contrast text directly impair usability.
- **Priority:** Medium
- **Measurable Acceptance Criteria:**
  - All primary interactive touch targets meet Android accessibility sizing guidelines (**at least `48 x 48` dp**).
  - Body text and interactive labels meet **WCAG 2.1 AA contrast ratios** (`>= 4.5:1` for normal text, `>= 3:1` for large text/UI components, `TBD` palette verification).
  - Layout remains readable without clipped or overlapping text when Android system font scaling is increased (up to `TBD` scale, e.g., `1.3x`–`1.5x`).
  - Interactive buttons and status banners include meaningful accessibility labels (`accessibilityLabel` / `accessibilityRole`).
- **Verification Method:** Automated UI/accessibility lint checks, manual contrast check on finalized theme colors, and Android Accessibility Scanner / TalkBack manual check.
- **Measurement Conditions:** Tested on standard and compact Android screen resolutions (`TBD`) under default and enlarged system font settings.
- **Related Functional Requirement IDs:** `FR-001`, `FR-002`, `FR-007`, `FR-013`, `FR-015`
- **Dependencies:** `NFR-015`, `NFR-017`
- **Validation Status:** Proposed Target (Pending UI Theme & Implementation)

---

## 10. Compatibility Requirements

### NFR-017: Android Device and Operating System Compatibility
- **Unique NFR ID:** `NFR-017`
- **Category:** Compatibility
- **Requirement Name:** Android Device and Operating System Compatibility
- **Description:** The LeafIQ mobile application shall install and run reliably as a standalone Android APK across supported Android OS versions, common smartphone screen densities, and standard hardware configurations (camera + local storage).
- **Rationale:** Farmers use a wide range of budget and mid-range Android phones rather than flagship devices alone.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Minimum supported Android API level (`minSdkVersion`, `TBD`, aligned with selected Expo/React Native SDK) and target API level (`targetSdkVersion`, `TBD`, aligned with Android SDK validation) are explicitly defined and verified.
  - Core flows (navigation, camera/gallery selection, prediction display, `AsyncStorage` persistence) execute without layout breakage on representative Android physical/emulator profiles (`TBD` screen sizes and OS versions).
- **Verification Method:** Android APK build and smoke/regression test execution across defined Android emulator API levels and at least one physical Android device (`TBD`).
- **Measurement Conditions:** Tested using signed debug/release APK installed via `adb` (`ADB 37.0.3` per `DEVELOPMENT_SETUP.md`) across defined API matrix (`TBD`).
- **Related Functional Requirement IDs:** `FR-001`, `FR-002`, `FR-015`, `FR-018`
- **Dependencies:** `NFR-018`, `NFR-023`
- **Validation Status:** Pending Validation (Target SDK Matrix TBD)

### NFR-018: Development Toolchain Compatibility
- **Unique NFR ID:** `NFR-018`
- **Category:** Compatibility
- **Requirement Name:** Development Toolchain Compatibility
- **Description:** All selected project dependencies (React Native, Expo, Expo Router, Gradle/Android Gradle Plugin, FastAPI, FastAI, PyTorch) shall be validated for compatibility against the verified local Windows development toolchain documented in `DEVELOPMENT_SETUP.md` (`LIQ-2`), without making premature compatibility assumptions.
- **Rationale:** `DEVELOPMENT_SETUP.md` recorded very recent toolchain versions whose compatibility with React Native, Expo, Gradle, and ML packages has not yet been tested; unresolved mismatches can block Android APK builds or native module compilation.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Explicit compatibility verification completed and recorded for the outstanding `LIQ-2` toolchain checks:
    1. **Node.js `26.13.1`** (with `npm 11.20.0`) compatibility with the chosen React Native and Expo versions.
    2. **Java JDK `27.0.1.1`** compatibility with Gradle, Android Gradle Plugin (AGP), and Android build scripts.
    3. **Android SDK Platform `android-37.0`** compatibility with Expo/React Native target SDK configuration.
    4. **Android Build Tools `36.0.0`** compatibility with the project's Gradle/Android build pipeline.
  - Compatibility check results (`Python 3.11.9`, `python -m pip` `26.3`, `ADB 37.0.3`, `ANDROID_HOME` configured) are verified via a clean baseline build (`expo` prebuild/Android APK compilation and FastAPI startup) or documented version constraints if adjustments are approved later.
- **Verification Method:** Baseline build verification checklist (Expo diagnostics, Gradle/APK build execution, FastAPI test server startup) recorded in repository documentation.
- **Measurement Conditions:** Windows development environment configured per `DEVELOPMENT_SETUP.md` using `python -m pip` for Python packages (because Windows Application Control blocks `pip.exe`).
- **Related Functional Requirement IDs:** All (`FR-001`–`FR-020`, foundational build requirement)
- **Dependencies:** `DEVELOPMENT_SETUP.md` (`LIQ-2`), `NFR-023`
- **Validation Status:** **Pending Validation** (Outstanding `LIQ-2` Checks — Compatibility Not Yet Established)

---

## 11. Maintainability Requirements

### NFR-019: Modular and Maintainable Software Architecture
- **Unique NFR ID:** `NFR-019`
- **Category:** Maintainability
- **Requirement Name:** Modular and Maintainable Software Architecture
- **Description:** The codebase shall enforce clean separation of concerns across UI screens/components (Expo Router + React Native), client state/storage (`AsyncStorage` wrapper), API networking client, FastAPI request/routing layer, image preprocessing, ML model inference, and externalized disease content/localization resources.
- **Rationale:** Clear boundaries prevent UI coupling to ML internals, enable independent unit testing, and allow future upgrades (e.g., new model weights or localization) with minimal rework.
- **Priority:** Medium
- **Measurable Acceptance Criteria:**
  - ML inference and image preprocessing logic are decoupled from FastAPI HTTP route handlers (`TBD` module layout).
  - Mobile screens do not call `AsyncStorage` or raw `fetch` URLs inline; storage and API logic reside in dedicated service/repository modules.
  - Disease descriptions, symptoms, management guidance, and UI strings are stored in structured, replaceable data/resource modules (`FR-010`, `FR-011`, `FR-020`).
- **Verification Method:** Architecture/PR review against agreed repository structure and static dependency boundary checks.
- **Measurement Conditions:** Inspected during code reviews prior to merging feature branches on GitHub.
- **Related Functional Requirement IDs:** `FR-004`, `FR-005`, `FR-010`, `FR-011`, `FR-012`, `FR-015`, `FR-020`
- **Dependencies:** `NFR-020`, `NFR-021`, `NFR-022`
- **Validation Status:** Proposed Standard (Pending Code Implementation)

### NFR-020: Coding Standards and Documentation
- **Unique NFR ID:** `NFR-020`
- **Category:** Maintainability
- **Requirement Name:** Coding Standards and Documentation
- **Description:** TypeScript and Python codebases shall follow consistent formatting, static type-checking, linting rules, and concise technical documentation (including API contracts and setup instructions).
- **Rationale:** Consistent typing and automated linting catch integration mismatches early and keep the repository approachable for contributors.
- **Priority:** Medium
- **Measurable Acceptance Criteria:**
  - TypeScript compiles cleanly with strict type checking (`tsc --noEmit` passes with 0 errors) and configured linter passes (`TBD` ESLint/Prettier setup).
  - Python FastAPI/ML code passes configured linter/formatter checks (`TBD`, e.g., Ruff/Flake8/Black) and exposes OpenAPI schema documentation automatically via FastAPI.
  - Repository setup, API request/response schemas, and model artifacts have accurate, up-to-date README/docs aligned with `DEVELOPMENT_SETUP.md`.
- **Verification Method:** Automated lint/type-check execution in local dev/CI and documentation review.
- **Measurement Conditions:** Executed on clean repository checkout with project linters and TypeScript compiler configured (`TBD`).
- **Related Functional Requirement IDs:** `FR-005`, `FR-015`, `FR-017`
- **Dependencies:** `NFR-019`, `NFR-021`
- **Validation Status:** Proposed Standard (Pending Tooling Setup)

---

## 12. Testability Requirements

### NFR-021: Automated Testing and Testability
- **Unique NFR ID:** `NFR-021`
- **Category:** Testability
- **Requirement Name:** Automated Testing and Testability
- **Description:** Core business logic across the mobile client (validation, confidence-threshold handling, `AsyncStorage` history management, API error mapping) and the FastAPI backend (image validation, preprocessing transforms, prediction serialization, error responses) shall be structured for deterministic automated testing with mocked external dependencies.
- **Rationale:** High automated test coverage on core logic prevents regressions as the UI, API, and ML model evolve.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Proposed target: **At least 80% automated test coverage** (line/branch coverage `TBD`) across core business logic modules on both frontend services/utilities and backend validation/preprocessing/inference wrappers.
  - All functional error paths (`FR-016`, `FR-017`, `FR-018`) and threshold logic (`FR-009`) have deterministic automated unit/integration tests runnable offline without live network dependencies.
  - Model evaluation scripts are deterministic (fixed random seeds where applicable, `TBD`).
- **Verification Method:** Execution of frontend test runner (`TBD`, e.g., Jest/React Native Testing Library) and backend test runner (`pytest` via Python environment) with coverage reports.
- **Measurement Conditions:** Executed offline in sandboxed/local environment using mocked `AsyncStorage`, mocked HTTP responses, and fixture test images (`TBD`).
- **Related Functional Requirement IDs:** `FR-003`–`FR-014`, `FR-016`–`FR-019`
- **Dependencies:** `NFR-005`, `NFR-019`, `NFR-020`
- **Validation Status:** Proposed Target (Pending Test Suite Creation)

---

## 13. Scalability Requirements

### NFR-022: Scalability for Additional Crops and Diseases
- **Unique NFR ID:** `NFR-022`
- **Category:** Scalability
- **Requirement Name:** Scalability for Additional Crops and Diseases
- **Description:** The backend prediction schema, ML model loading mechanism, and mobile disease-reference catalog shall be data-driven so that adding new paddy disease classes, updated ResNet18/PyTorch weights, or future crop types does not require structural rewrites of navigation or UI screens.
- **Rationale:** `PRODUCT_VISION.md` identifies broader disease and crop coverage as a core long-term goal; hardcoding class names or guidance across multiple components creates brittle maintenance overhead.
- **Priority:** Medium
- **Measurable Acceptance Criteria:**
  - Class labels, disease descriptions, symptoms, and verified guidance (`FR-010`, `FR-011`) are resolved dynamically from a structured registry/mapping keyed by class ID rather than hardcoded conditional UI branches per disease.
  - Backend model configuration supports swapping model weights/class maps via configuration without altering API endpoint signatures (`TBD` versioning field in prediction JSON).
- **Verification Method:** Design inspection and regression test verifying that adding a mock disease class entry in configuration/metadata renders correctly in the UI without screen code edits.
- **Measurement Conditions:** Verified via unit/integration tests using a mock multi-class label map (`TBD`).
- **Related Functional Requirement IDs:** `FR-005`, `FR-006`, `FR-007`, `FR-010`, `FR-011`, `FR-020`
- **Dependencies:** `NFR-019`
- **Validation Status:** Proposed Target (Pending Implementation)

---

## 14. Portability Requirements

### NFR-023: Reproducible Development Environment
- **Unique NFR ID:** `NFR-023`
- **Category:** Portability
- **Requirement Name:** Reproducible Development Environment
- **Description:** Project dependencies, environment variables, and setup workflows shall be declaratively pinned and documented so any developer using the supported Windows + Google Antigravity + GitHub setup (and future environments) can reproduce the build and local backend consistently.
- **Rationale:** `DEVELOPMENT_SETUP.md` highlights Windows-specific constraints (e.g., Windows Application Control blocking `pip.exe`, requiring `python -m pip`) and specific SDK paths (`ANDROID_HOME`) that must be handled cleanly across machines.
- **Priority:** Medium
- **Measurable Acceptance Criteria:**
  - Python dependencies are pinned in a versioned manifest (`requirements.txt` or lockfile `TBD`) installable via `python -m pip` (no direct reliance on `pip.exe`).
  - JavaScript/TypeScript dependencies are pinned via `package.json` and lockfile (`package-lock.json`).
  - No machine-specific absolute file paths (such as hardcoded `C:\Users\...`) exist in application source code or build configuration; environment variables and `.env.example` templates are used instead.
- **Verification Method:** Static scan for hardcoded user paths and clean setup verification from a fresh clone following `DEVELOPMENT_SETUP.md`.
- **Measurement Conditions:** Tested on Windows host with Python `3.11.9`, `python -m pip`, and configured `ANDROID_HOME`.
- **Related Functional Requirement IDs:** `FR-015`, `FR-019`
- **Dependencies:** `NFR-018`, `NFR-020`
- **Validation Status:** Proposed Standard (Pending Repo Implementation)

---

## 15. Cost Constraints

### NFR-024: Zero-Cost Development and Service Budget Target
- **Unique NFR ID:** `NFR-024`
- **Category:** Cost Constraints
- **Requirement Name:** Zero-Cost Development and Service Budget Target
- **Description:** LeafIQ development, testing, model training/inference tooling, and initial distribution (Android APK + local FastAPI backend) shall incur zero monetary cost for software licenses, cloud APIs, managed databases, or hosting subscriptions.
- **Rationale:** `PRODUCT_VISION.md` establishes a strict zero-cost development target to keep the solution accessible and sustainable without external funding.
- **Priority:** High
- **Measurable Acceptance Criteria:**
  - Proposed target: **Paid development service budget = \$0 (zero)**.
  - 100% of frameworks, libraries, model architectures, local storage (`AsyncStorage`), and tooling (React Native, Expo, TypeScript, Expo Router, FastAPI, FastAI, PyTorch, ResNet18, GitHub, Jira free tier, Google Antigravity) operate without paid subscriptions, metered third-party inference APIs, or proprietary paid SDKs.
- **Verification Method:** Bill-of-materials / dependency license and service audit during architecture review and release sign-off.
- **Measurement Conditions:** Audited across `package.json`, Python dependency manifests, Expo build configuration, and backend infrastructure scripts.
- **Related Functional Requirement IDs:** All (`FR-001`–`FR-020`)
- **Dependencies:** `NFR-012`, `NFR-018`
- **Validation Status:** Proposed Policy / Target (Ongoing Audit)

---

## 16. Resource Efficiency Requirements

### NFR-025: Network, Battery and Storage Efficiency
- **Unique NFR ID:** `NFR-025`
- **Category:** Resource Efficiency
- **Requirement Name:** Network, Battery and Storage Efficiency
- **Description:** The mobile application shall minimize unnecessary network traffic, avoid background polling/battery drain, and manage local image/history storage footprint responsibly on Android devices.
- **Rationale:** Rural and agricultural environments often involve limited mobile data, older batteries, and constrained internal phone storage.
- **Priority:** Medium
- **Measurable Acceptance Criteria:**
  - Zero background network polling or continuous camera/GPS wake locks when the user is not actively capturing or submitting a scan.
  - Upload payload sizes are bounded (`TBD` max MB/dimensions via `FR-003`, with optional client-side compression/resizing `TBD`) to minimize transfer overhead.
  - Local `AsyncStorage` scan history avoids storing duplicated bloated raw bitmaps inside JSON keys (stores lightweight URIs/compressed thumbnails `TBD`) and supports user-initiated deletion (`FR-014`).
- **Verification Method:** Network payload inspection, Android Battery/Energy Profiler review during idle and active states, and `AsyncStorage` payload size inspection.
- **Measurement Conditions:** Measured over a `TBD`-minute idle + `TBD`-scan active session on a reference Android device (`TBD`).
- **Related Functional Requirement IDs:** `FR-001`, `FR-002`, `FR-003`, `FR-012`, `FR-014`, `FR-016`
- **Dependencies:** `NFR-003`, `NFR-004`, `NFR-009`
- **Validation Status:** Proposed Target (Thresholds TBD)

---

## 17. Quality Metrics and Measurement Methods

> **Note:** All target values below represent **proposed targets** pending implementation, reference-device definition, and model validation. No targets listed here represent achieved or measured results.

| Metric | Proposed Target | Scope / Requirement | Measurement Method | Defined Measurement Conditions | Validation Status |
| --- | --- | --- | --- | --- | --- |
| **Application Cold Startup Time** | `<= 3 seconds` | `NFR-001` | Android Profiler / `adb shell am start -W` across `>= 5` cold starts | Reference Android device (`TBD` specs), release/preview APK, cold process state | Proposed Target (Not Measured) |
| **End-to-End Prediction Response Time** | `<= 5 seconds` (p95, `TBD`) | `NFR-002` | Client-to-backend timestamp instrumentation (`submit` -> `render`) | Validated image (`TBD` max size), local Wi-Fi/USB ADB, local FastAPI with preloaded ResNet18 (`TBD` host specs) | Proposed Target (Not Measured) |
| **Model Held-Out Test Accuracy** | `>= 90%` (subject to feasibility validation) | `NFR-005` | Offline evaluation script on locked held-out test set | Independent, leakage-free held-out test dataset (`TBD` size/classes), matching `FR-004` preprocessing | Proposed Target (Subject to Validation) |
| **Multi-Class ML Diagnostics** | Accuracy, Precision, Recall, Macro F1, Per-Class Metrics, Confusion Matrix | `NFR-005` | `scikit-learn` / PyTorch evaluation suite | Same locked held-out test set; class imbalance and OOD/low-confidence cases analyzed (`TBD` per-class floor) | Proposed Standard (Not Measured) |
| **Core Business Logic Test Coverage** | `>= 80%` | `NFR-021` | Frontend test coverage (`TBD` Jest) + Backend `pytest --cov` | Offline test run with mocked `AsyncStorage`, HTTP, and fixture images | Proposed Target (Not Measured) |
| **Unresolved Critical Security Vulnerabilities** | `0` at release | `NFR-012` | Dependency audit (`npm audit`, Python audit tool `TBD`) & secret scan | Locked manifests on release candidate branch | Proposed Target (Not Audited) |
| **Paid Development Service Budget** | `\$0` (Zero) | `NFR-024` | Dependency license & infrastructure bill-of-materials audit | Full project stack (Expo, FastAPI, FastAI, PyTorch, local deployment) | Proposed Target (Ongoing) |
| **Touch Target Minimum Size** | `>= 48 x 48 dp` | `NFR-016` | UI layout inspection & Android Accessibility Scanner | Reference Android screen profiles (`TBD`) | Proposed Target (Not Measured) |

---

## 18. Requirement Traceability Matrix

| NFR ID | Requirement Name | Category | Related Functional Requirements | Product Vision Objective / Constraint (`PRODUCT_VISION.md`) |
| --- | --- | --- | --- | --- |
| `NFR-001` | Application startup performance | Performance | `FR-015` | Simple and user-friendly mobile experience |
| `NFR-002` | Disease prediction response time | Performance | `FR-003`, `FR-004`, `FR-005`, `FR-007`, `FR-008`, `FR-009` | Accessible, easy-to-use mobile screening |
| `NFR-003` | Image preprocessing efficiency | Performance | `FR-003`, `FR-004` | Identify supported diseases; responsive UX |
| `NFR-004` | CPU and memory utilization | Performance | `FR-001`, `FR-002`, `FR-004`, `FR-005`, `FR-012`, `FR-013` | Accessible on standard Android smartphones and local backend |
| `NFR-005` | Machine learning classification performance | ML Quality | `FR-004`, `FR-005`, `FR-006` | Identify supported paddy diseases (subject to model validation) |
| `NFR-006` | Prediction confidence and uncertainty handling | ML Quality | `FR-005`, `FR-006`, `FR-008`, `FR-009` | Display understandable results; avoid false diagnostic certainty |
| `NFR-007` | Graceful application failure handling | Reliability | `FR-003`, `FR-004`, `FR-005`, `FR-016`, `FR-017`, `FR-018` | Simple and user-friendly mobile experience |
| `NFR-008` | Backend connectivity recovery | Reliability | `FR-016`, `FR-019` | Reliable local-backend mobile integration |
| `NFR-009` | Local storage data integrity | Reliability | `FR-012`, `FR-013`, `FR-014`, `FR-019` | Lightweight local persistence (`AsyncStorage`) |
| `NFR-010` | Input validation and malicious input protection | Security | `FR-003`, `FR-004`, `FR-017` | Robust FastAPI inference service |
| `NFR-011` | Secure API communication | Security | `FR-005`, `FR-016`, `FR-019` | Safe local dev and production-ready architecture |
| `NFR-012` | Dependency security and credential management | Security | `FR-019` | Clean GitHub engineering hygiene |
| `NFR-013` | User image privacy | Privacy | `FR-001`, `FR-002`, `FR-012`, `FR-014`, `FR-018` | Farmer trust and local-first image handling |
| `NFR-014` | Minimal personal data collection | Privacy | `FR-001`, `FR-002`, `FR-012`, `FR-018`, `FR-019` | Zero-cost, low-friction farmer experience |
| `NFR-015` | Farmer-friendly user interface | Usability & Accessibility | `FR-007`, `FR-008`, `FR-009`, `FR-010`, `FR-011`, `FR-015`, `FR-020` | Reduce difficulty; understandable results; accessible UX |
| `NFR-016` | Accessibility, readability and touch target requirements | Usability & Accessibility | `FR-001`, `FR-002`, `FR-007`, `FR-013`, `FR-015` | Easy to use for farmers across devices |
| `NFR-017` | Android device and OS compatibility | Compatibility | `FR-001`, `FR-002`, `FR-015`, `FR-018` | Android APK target |
| `NFR-018` | Development toolchain compatibility | Compatibility | All (`FR-001`–`FR-020`) | Alignment with `DEVELOPMENT_SETUP.md` (`LIQ-2`) |
| `NFR-019` | Modular and maintainable software architecture | Maintainability | `FR-004`, `FR-005`, `FR-010`, `FR-011`, `FR-012`, `FR-015`, `FR-020` | Scalable foundation for future improvements |
| `NFR-020` | Coding standards and documentation | Maintainability | `FR-005`, `FR-015`, `FR-017` | Maintainable open-source engineering quality |
| `NFR-021` | Automated testing and testability | Testability | `FR-003`–`FR-014`, `FR-016`–`FR-019` | Verified integration and quality readiness |
| `NFR-022` | Scalability for additional crops and diseases | Scalability | `FR-005`, `FR-006`, `FR-007`, `FR-010`, `FR-011`, `FR-020` | Scalable foundation / long-term vision |
| `NFR-023` | Reproducible development environment | Portability | `FR-015`, `FR-019` | Windows / `python -m pip` / GitHub collaboration |
| `NFR-024` | Zero-cost development and service budget target | Cost Constraints | All (`FR-001`–`FR-020`) | Maintain a zero-cost development target |
| `NFR-025` | Network, battery and storage efficiency | Resource Efficiency | `FR-001`, `FR-002`, `FR-003`, `FR-012`, `FR-014`, `FR-016` | Practical field usability on Android smartphones |

---

## 19. Risks, Dependencies and Assumptions

### Key Technical & Project Risks
1. **Unvalidated Toolchain Versions (`LIQ-2` / `NFR-018`):** `DEVELOPMENT_SETUP.md` lists **Node.js `26.13.1`**, **Java JDK `27.0.1.1`**, **Android SDK Platform `android-37.0`**, and **Android Build Tools `36.0.0`**. Compatibility with the selected React Native, Expo, Gradle, and Android dependencies is **pending validation** and has not yet been established; version incompatibilities could require toolchain pinning or dependency alignment before APK builds succeed.
2. **Dataset Feasibility & Class Imbalance (`NFR-005`):** Achieving the proposed `>= 90%` held-out test accuracy target depends on dataset quality, label accuracy, class balance, and absence of near-duplicate image leakage across splits.
3. **Out-of-Distribution / Unfamiliar Inputs (`NFR-006`):** Real-world field photos containing cluttered backgrounds, poor lighting, non-paddy plants, or unsupported diseases can produce overconfident false positives if confidence thresholds and uncertainty handling are not carefully calibrated.
4. **Windows Application Control (`DEVELOPMENT_SETUP.md`):** Because `pip.exe` is blocked on the development workstation, automated scripts or CI instructions that call `pip` directly instead of `python -m pip` will fail locally.
5. **Local Backend Reachability (`NFR-002`, `NFR-008`):** Local FastAPI inference requires reliable local Wi-Fi or USB ADB port forwarding between the Android device and development host during local deployment.

### Dependencies
- **LIQ-2 (`DEVELOPMENT_SETUP.md`):** Pending toolchain compatibility checks for Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK `android-37.0`, and Build Tools `36.0.0`.
- **LIQ-4 (`FUNCTIONAL_REQUIREMENTS.md`):** Functional behaviors `FR-001` through `FR-020` mapped in Section 18.
- **LIQ-6 (Subsequent Task):** Final MVP scope and release prioritization.
- **ML Dataset & Training Pipeline:** Availability of an independent, non-leaked held-out test dataset for evaluating `ResNet18` (FastAI / PyTorch).

### Assumptions
- Initial deployment uses an Android APK communicating with a local FastAPI backend; production cloud hosting (and its mandatory HTTPS enforcement under `NFR-011`) is deferred unless future project scope expands.
- Free, open-source tooling and local compute remain sufficient to train, evaluate, and run the model under the zero-cost budget constraint (`NFR-024`).
- Target Android devices provide sufficient camera quality and storage for standard leaf images and lightweight `AsyncStorage` records.

---

## 20. Acceptance Criteria

This Non-Functional Requirements Specification (**LIQ-5**) is complete and ready for manual review when:

1. All 25 non-functional requirements (**NFR-001** through **NFR-025**) are documented with all 12 required attributes (ID, category, name, description, rationale, priority, measurable acceptance criteria, verification method, measurement conditions, related FR IDs, dependencies, and validation status).
2. All 21 required sections are included and remain consistent with `DEVELOPMENT_SETUP.md`, `PRODUCT_VISION.md`, and `FUNCTIONAL_REQUIREMENTS.md`.
3. Proposed measurable quality targets (3s cold start, 5s prediction, >= 90% held-out accuracy subject to feasibility validation, >= 80% core logic test coverage, 0 unresolved critical vulnerabilities, \$0 paid service budget) are clearly distinguished from verified measurements, with unconfirmed parameters marked `TBD`.
4. ML evaluation explicitly addresses accuracy, precision, recall, macro F1-score, per-class performance, confusion matrix analysis, class imbalance, data leakage, uncertainty handling, and non-diagnostic framing.
5. Outstanding `LIQ-2` toolchain compatibility checks (Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK platform `android-37.0`, Android Build Tools `36.0.0`) are explicitly documented as **pending validation**.
6. Security and privacy sections distinguish local development from production deployment, require HTTPS/TLS for production, prohibit committing secrets to GitHub, and exclude paid services and finalized MVP scoping (`LIQ-6`).

---

## 21. Open Questions

The following items remain **TBD** and require resolution during toolchain validation, ML experimentation, and `LIQ-6` planning:

1. **Toolchain Compatibility (`NFR-018`):** Do React Native, Expo, and Gradle build cleanly with Node.js `26.13.1`, Java JDK `27.0.1.1`, Android SDK `android-37.0`, and Build Tools `36.0.0`, or will specific version pins be required?
2. **Reference Device & Host Specifications (`NFR-001`, `NFR-002`, `NFR-017`):** Which specific Android smartphone model (`RAM`, SoC, `minSdkVersion`/`targetSdkVersion`) and local FastAPI host hardware specs will serve as the official benchmark baseline?
3. **ML Dataset & Thresholds (`NFR-005`, `NFR-006`):** What is the finalized dataset size, supported class list (including whether a Healthy class is supported), leakage-free split key, minimum acceptable per-class F1 floor, and calibrated low-confidence threshold?
4. **Payload & Preprocessing Limits (`NFR-003`, `NFR-010`, `NFR-025`):** What maximum upload file size, supported image formats, client-side resizing policy (if any), and backend decompression-bomb pixel ceiling will be enforced?
5. **Network Timeout & History Cap (`NFR-008`, `NFR-009`, `NFR-025`):** What HTTP request timeout duration and maximum local `AsyncStorage` history/thumbnail retention policy should be configured?
6. **Tooling Selection (`NFR-012`, `NFR-020`, `NFR-021`):** Which specific free linters, coverage tools, and Python vulnerability scanners (`pip-audit` vs. alternatives runnable via `python -m`) will be standardized across the repo?

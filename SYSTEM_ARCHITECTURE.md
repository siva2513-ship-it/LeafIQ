# LeafIQ System Architecture Specification

Document for Jira task **LIQ-7: Design System Architecture for LeafIQ**.

> **Architecture Scope & Verification Notices:**
> - **Alignment:** Derived from [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) (`LIQ-2`), [PRODUCT_VISION.md](./PRODUCT_VISION.md) (`LIQ-3`), [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) (`LIQ-4`), [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) (`LIQ-5`), and [MVP_SCOPE.md](./MVP_SCOPE.md) (`LIQ-6`).
> - **No Offline ML Inference:** The MVP Android application requires network access to the local FastAPI backend to perform disease predictions. Offline on-device inference is out of scope.
> - **Informational Framing:** Model predictions and confidence scores are informational assistance only, not guaranteed diagnoses.
> - **Pending Compatibility & Artifact Validation:** Toolchain compatibility (`Node.js 26.13.1`, `Java JDK 27.0.1.1`, `Android SDK android-37.0`, `Build Tools 36.0.0`, React Native/Expo, Gradle) and `resnet18_paddy_baseline.pkl` FastAI/PyTorch compatibility are **not yet validated** and remain prerequisites before implementation.
> - **Boundary Exclusions:** Detailed UI wireframes belong to **LIQ-8**. Actual repository directory creation and boilerplate scaffolding belong to **LIQ-9**. No paid services, microservices, Kubernetes, or cloud databases are introduced.

---

## 1. Introduction

LeafIQ is an AI-powered Android mobile application designed to help paddy farmers screen crop leaf diseases through image-based analysis under a strict zero-cost development budget. This document specifies the modular, layered client–server architecture connecting the React Native (Expo + TypeScript) mobile client, local `AsyncStorage` persistence, local Python FastAPI REST backend, and FastAI/PyTorch `ResNet18` inference pipeline.

---

## 2. Purpose and Scope

### Purpose
- Translate the functional (`FR-001`–`FR-020`), non-functional (`NFR-001`–`NFR-025`), and MVP MoSCoW scope requirements into concrete system layers, components, data flows, API contracts, deployment topologies, and Architecture Decision Records (ADRs).
- Establish security, privacy, testing, and compatibility boundaries prior to UI wireframing (`LIQ-8`) and repository scaffolding (`LIQ-9`).

### Scope
- **In Scope:** Layered client–server architecture, component responsibilities, local storage design, REST endpoint contracts (MVP core vs. optional endpoints), local deployment connectivity, security/privacy controls, CI/CD and testing architecture, traceability, and ADRs.
- **Out of Scope:** Detailed screen wireframes (`LIQ-8`), creating actual source directories/code (`LIQ-9`), installing dependencies, training models, or introducing paid cloud infrastructure.

---

## 3. Architectural Goals

1. **Modularity & Separation of Concerns (`NFR-019`):** Decouple mobile UI screens, client storage/networking, FastAPI HTTP transport, image preprocessing, and ML model inference so each layer can be tested and evolved independently.
2. **Testability (`NFR-021`):** Enable deterministic offline unit and integration testing across core business logic (`>= 80%` proposed coverage target) using mocked HTTP, storage, and fixture images.
3. **Reliability & Graceful Degradation (`NFR-007`, `NFR-008`):** Handle permission denials, invalid files, backend disconnects, and low-confidence model outputs without crashes or misleading diagnostic claims.
4. **Security & Privacy by Design (`NFR-010`–`NFR-014`):** Enforce strict image upload validation, load only trusted ML artifacts, keep PII minimal, avoid retaining uploaded images unnecessarily on the backend, and isolate local HTTP development from mandatory production HTTPS.
5. **Zero-Cost Simplicity (`NFR-024`):** Operate entirely with free, open-source tooling, an Android APK client, and a local FastAPI server.
6. **Future Extensibility (`NFR-022`, `FR-020`):** Support data-driven disease metadata, regional language externalization (e.g., Telugu), and eventual model upgrades without rewriting core UI navigation.

---

## 4. Architectural Constraints

| Constraint | Source | Architectural Impact |
| --- | --- | --- |
| **\$0 Paid Service Budget** | `LIQ-3`, `NFR-024`, `LIQ-6` | No cloud DB, managed GPU hosting, paid APIs, or commercial monitoring SDKs. |
| **Networked Local Backend Only (MVP)** | `LIQ-6` | Android client calls local FastAPI over local network/ADB; no offline ML inference. |
| **Android APK Target Only** | `LIQ-3`, `LIQ-6` | Client architecture targets Android permissions, APK packaging, and `ADB 37.0.3`. |
| **Windows Application Control (`pip.exe` blocked)** | `LIQ-2` | All Python tooling, dependency installs, and test/audit runners must invoke `python -m <module>`. |
| **Pending Toolchain Validation** | `LIQ-2`, `NFR-018` | `Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, Expo, and Gradle compatibility must be validated before build sign-off. |
| **Untrusted Artifact Prohibition** | `LIQ-7` | Backend must never accept uploaded `.pkl` files; only locally verified, trusted model artifacts may load. |
| **No Hardcoded Hosts or Secrets** | `NFR-012`, `NFR-023` | API base URLs and local paths must be externalized via configuration; no personal IPs or secrets in GitHub. |

---

## 5. Architecture Principles

1. **Layered Client–Server Separation:** Presentation -> Application Services -> REST Transport -> FastAPI API -> Domain/Preprocessing -> ML Inference.
2. **Fail Fast, Recover Safely:** Validate permissions, MIME types, file sizes, and magic bytes before heavy processing; preserve user state across transient network failures.
3. **Conservative AI Presentation:** Model confidence is never treated as diagnostic truth; uncertainty handling and non-diagnostic disclaimers are first-class architectural states.
4. **Data Minimization:** Store only essential scan metadata in `AsyncStorage`; never store secrets or raw base64/binary images in `AsyncStorage`.
5. **Config Over Hardcoding:** Disease labels/metadata, API base URLs, confidence thresholds (`TBD`), and UI strings live in structured configuration/resource modules.

---

## 6. Technology Stack

Cross-checked against `LIQ-2` through `LIQ-6`:

| Layer | Technology | Role | Validation / Notes |
| --- | --- | --- | --- |
| **Presentation (Mobile)** | React Native, Expo, TypeScript, Expo Router | Android UI, navigation, camera/gallery integration | Compatibility with `Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0` pending (`LIQ-2`/`NFR-018`) |
| **Local Persistence** | `AsyncStorage` (+ device app file storage if images retained) | Preferences & optional scan history metadata | JSON metadata in `AsyncStorage`; images stored as file URIs, not binary blobs |
| **API & Backend** | Python `3.11.9`, FastAPI, REST (`multipart/form-data` + JSON) | Request validation, preprocessing coordination, inference API | Dependencies installed via `python -m pip` (`pip 26.3`) |
| **Machine Learning** | FastAI, PyTorch, `ResNet18` baseline | Image classification & confidence extraction | `resnet18_paddy_baseline.pkl` not yet present in repo root; artifact & version compatibility pending |
| **Deployment** | Android APK (`ADB 37.0.3`, `ANDROID_HOME`), Local FastAPI host | Standalone Android install & local inference server | Local HTTP dev vs. mandatory production HTTPS (`NFR-011`) |
| **Engineering Tooling** | Git `2.56.1`, GitHub, Jira, Google Antigravity, GitHub CLI (optional) | VCS, issue tracking, IDE | `GitHub CLI` (`gh`) noted in `LIQ-6` as unverified addition beyond `LIQ-2` |

---

## 7. System Context Diagram

```mermaid
flowchart LR
    Farmer["Paddy Farmer / Extension Worker (Primary User)"]
    Device["Android Smartphone (Camera, Gallery, Local Storage)"]
    App["LeafIQ Android Application (React Native / Expo)"]
    Backend["Local FastAPI Backend (Python REST API)"]
    Model["Trained ML Model Artifact (FastAI / PyTorch ResNet18)"]
    Ref["Curated Disease Reference Data (Descriptions, Symptoms, Verified Guidance)"]

    Farmer -->|"Captures/selects leaf photo & reviews results"| App
    App <-->|"Camera, Gallery & AsyncStorage access"| Device
    App -->|"POST image via multipart/form-data (Local Network)"| Backend
    Backend -->|"Informational prediction JSON"| App
    Backend -->|"Preprocessed tensor inference"| Model
    Model -->|"Class probabilities & label"| Backend
    Backend -.->|"Optional reference lookup"| Ref
    App -.->|"Bundled/local disease content"| Ref
```

---

## 8. High-Level Architecture Diagram

```mermaid
flowchart TD
    subgraph Mobile["Presentation & Client Layer (Android APK - React Native / Expo)"]
        Router["Expo Router Navigation Shell"]
        Screens["UI Screens (Scan, Result, History, Preferences)"]
        PermSvc["Permission Manager (Camera & Gallery)"]
        ClientVal["Client Image Pre-Validator"]
        ApiClient["REST API Client (Timeout & Retry)"]
        StorageSvc["Local Storage Service (AsyncStorage + File URI Manager)"]
    end

    subgraph Server["Backend Service Layer (Local Python FastAPI)"]
        Endpoints["REST Controllers (/health, /predict, optional /diseases, /model/info)"]
        ReqVal["Upload & Security Validator (MIME, Magic Bytes, Size, Dimensions)"]
        Preproc["Preprocessing Coordinator (Decode, EXIF Strip/Orient, Resize, Normalize)"]
        ErrHandler["Global Exception & Error Mapper"]
        Config["Backend Config Manager (Env Vars / Settings)"]
    end

    subgraph ML["Machine Learning Layer (In-Process FastAI / PyTorch)"]
        Loader["Trusted Artifact Loader (Startup Initialization + Checksum/Schema Check)"]
        ResNet["ResNet18 Baseline Model (no_grad Eval Mode)"]
        Postproc["Class Mapper & Confidence / Uncertainty Evaluator"]
        Meta["Model Metadata & Version Registry"]
    end

    Router --> Screens
    Screens --> PermSvc
    Screens --> ClientVal
    Screens --> StorageSvc
    ClientVal --> ApiClient
    ApiClient -->|"HTTP/HTTPS REST (JSON / multipart)"| Endpoints
    Endpoints --> ReqVal
    ReqVal --> Preproc
    Preproc --> ResNet
    Loader --> ResNet
    ResNet --> Postproc
    Meta --> Postproc
    Endpoints --> ErrHandler
    Config --> Loader
    Config --> ReqVal
```

---

## 9. Component Architecture

| Component | Layer | Core Responsibilities | Mapped FRs / NFRs |
| --- | --- | --- | --- |
| **Expo Router Shell** | Presentation | Route management, tab/stack transitions, Android back handling | `FR-015`, `NFR-015` |
| **Scan & Result UI** | Presentation | Image capture/gallery triggers, preview, prediction/confidence/disclaimer display, error/retry UI | `FR-001`, `FR-002`, `FR-007`–`FR-011`, `FR-016`, `FR-017` |
| **Permission & Media Service** | Client Service | OS permission checks, rationale UI, App Settings redirect, camera/gallery picker wrapper | `FR-001`, `FR-002`, `FR-018`, `NFR-014` |
| **Client Pre-Validator** | Client Service | Early MIME/extension and file size check before network upload | `FR-003`, `NFR-025` |
| **REST API Client** | Client Service | Configurable base URL, `multipart/form-data` upload, bounded timeout, error normalization | `FR-005`, `FR-016`, `FR-017`, `NFR-008`, `NFR-011` |
| **Local Storage Service** | Local Storage | `AsyncStorage` history/preferences CRUD, schema resilience, file URI retention/cleanup | `FR-012`–`FR-014`, `FR-019`, `NFR-009`, `NFR-013` |
| **FastAPI API Layer** | Backend | Endpoint routing, OpenAPI schema, CORS, `/health`, structured JSON & error responses | `FR-005`, `FR-017`, `NFR-011`, `NFR-020` |
| **Image Security & Validator** | Backend | Enforce allowlisted MIME + magic bytes, size ceiling, pixel-dimension limits (decompression bomb guard) | `FR-003`, `FR-010`, `NFR-010` |
| **Preprocessing Coordinator** | Backend | Safe decode, EXIF orientation/GPS strip, model-aligned resize/normalization | `FR-004`, `NFR-003`, `NFR-014` |
| **ML Inference Service** | ML Layer | Startup trusted model load, `no_grad` inference, softmax confidence, uncertainty flag | `FR-005`, `FR-006`, `FR-009`, `NFR-005`, `NFR-006` |

---

## 10. Mobile Application Architecture

Built with **React Native**, **Expo**, **TypeScript**, and **Expo Router** (note: detailed visual layouts and screen wireframes are deferred to **LIQ-8**):

### Layering Inside the Mobile App
1. **Route & Screen Layer (`app/` via Expo Router):** Thin route components (`Home/Scan`, `Result`, `History`, `Preferences` — exact route names `TBD` in `LIQ-8`/`LIQ-9`) responsible only for rendering state and dispatching service calls.
2. **Reusable UI Component Library:** Shared accessible building blocks (`>= 48 x 48 dp` touch targets, WCAG AA contrast, font-scale resilience per `NFR-016`) such as Image Preview Card, Confidence & Disclaimer Banner, Uncertainty Warning Card, Symptom/Guidance Accordion, and Error/Retry Banner.
3. **Client Domain & Service Layer:**
   - `mediaService`: Encapsulates `expo-image-picker` / `expo-camera` and permission state transitions (`granted`, `denied`, `permanently_denied`).
   - `imageValidator`: Checks file format and byte size (`TBD`) prior to upload.
   - `predictionApiClient`: Sends `multipart/form-data` requests to configurable backend base URL with bounded timeout (`TBD`), mapping network failures (`FR-016`) and API errors (`FR-017`) into typed domain errors.
   - `historyService` & `preferencesService`: Wraps `AsyncStorage` (`FR-012`–`FR-014`, `FR-019`) with schema validation and safe fallback handling (`NFR-009`).
   - `diseaseCatalog` & `i18n` Resources: Static/bundled plain-language descriptions, symptoms, verified guidance, and externalized UI string keys (`FR-010`, `FR-011`, `FR-020` future Telugu readiness).

---

## 11. Backend Architecture

Built with **Python 3.11.9** and **FastAPI** following a clean controller–service–model separation:

1. **API Router Layer:** Exposes versioned REST routes (`/health`, `/api/v1/predict`, and optional `/api/v1/diseases`, `/api/v1/diseases/{id}`, `/api/v1/model/info`). Contains no ML tensor math or file-system business logic.
2. **Request & Image Validation Middleware/Service:**
   - Rejects missing files, oversized payloads (`413`), unsupported extensions/MIME types, spoofed headers (via magic-byte signature verification), and excessive image pixel dimensions (`TBD` decompression-bomb guard) before decoding/inference (`NFR-010`).
   - Never writes persistent copies of uploaded user photos; processes images in memory or cleaned-up temporary buffers (`NFR-013`).
3. **Preprocessing Coordinator:**
   - Safely decodes bytes (`PIL`/`Pillow`), applies EXIF orientation correction if needed while stripping EXIF metadata (including GPS tags per `NFR-014`), converts to RGB, and applies the exact model transforms (`TBD`).
4. **ML Inference Service:**
   - Wraps the loaded model (`ResNet18`) inside a thread-safe inference call executed via FastAPI async/worker-thread execution so the event loop is not blocked during CPU/GPU inference.
5. **Response Serialization & Exception Handling:**
   - Serializes strict Pydantic response models and registers global FastAPI exception handlers returning consistent structured error JSON without internal stack traces (`FR-017`, `NFR-007`).
6. **Health Monitoring & Configuration Management:**
   - `GET /health` reports service liveness and whether the ML model artifact loaded successfully (`ready` vs `degraded`).
   - `pydantic-settings` / environment variables manage host, port, allowed CORS origins, upload limits, confidence threshold (`TBD`), and trusted model artifact path.

---

## 12. Machine Learning Architecture

### Core Design
- **Frameworks & Baseline:** **FastAI**, **PyTorch**, and **ResNet18** baseline classifier (subject to model validation per `PRODUCT_VISION.md` and `NFR-005`).
- **Model Artifact Status:** Reference artifact **`resnet18_paddy_baseline.pkl`** (if available and validated) was **checked in the current repository root and is not presently committed**. Do **not** assume an exported `.pkl` artifact is valid or compatible with the runtime environment until explicitly verified.

### Artifact Validation & Safe Loading Prerequisites
1. **Trusted Local Path Only:** The model loader reads only from a configured local file path (or verified local artifact directory). **The backend must NEVER expose an endpoint that accepts arbitrary uploaded `.pkl` / pickle files**, because Python `pickle` deserialization executes arbitrary code.
2. **Startup Initialization & Integrity Check:**
   - Model loads once during FastAPI lifespan startup (not per HTTP request) to keep prediction latency within `NFR-002` targets.
   - Startup validation verifies: file existence, optional SHA-256 checksum match (`TBD`), FastAI/PyTorch version compatibility, expected input shape/transforms, non-empty class vocabulary, and a lightweight dummy-tensor smoke inference before marking `/health` as model-ready.
   - If artifact validation fails, the service logs a clear diagnostic startup error and marks model status unavailable rather than serving broken predictions.

### Inference, Mapping & Uncertainty Pipeline
1. **Model-Specific Preprocessing:** Apply the exact resize, crop, channel order (RGB), and normalization statistics recorded during training (`TBD` exact dimensions/stats).
2. **No-Gradient Inference:** Execute forward pass under `torch.no_grad()` / `model.eval()` (or FastAI inference mode) to avoid gradient allocation and keep RAM bounded (`NFR-004`).
3. **Class Mapping & Healthy Support:** Map output index to canonical class key (`TBD`), recognizing a `Healthy` class (`FR-006`) **only** if confirmed present in the validated model vocabulary.
4. **Confidence Extraction & Uncertainty Handling:** Compute softmax probabilities (`max_prob`), compare against the calibrated `TBD` confidence threshold (`FR-009`, `NFR-006`), and emit an `is_uncertain` flag when below threshold (plus optional top-k metadata `TBD`).
5. **Model Metadata & Version Management:** Track `model_name`, `model_version`, `architecture` (`resnet18`), `supported_classes` (`TBD`), `confidence_threshold` (`TBD`), and `validation_status` so responses are traceable and auditable.

---

## 13. Local Storage Architecture

Built on **`AsyncStorage`** (with optional app-private file storage via Expo file system if image thumbnails/photos are retained locally):

- **MVP Scope Alignment:** Scan history (`FR-012`–`FR-014`) and preferences (`FR-019`) are **Should Have** MVP targets. The architecture isolates storage behind a clean interface so **Must Have** flows operate identically whether history is enabled or deferred.
- **Strict `AsyncStorage` Rules:**
  - **Store lightweight JSON only:** Scan records (`id`, `timestamp`, `imageUri`, `predictedClass`, `displayName`, `confidence`, `isUncertain`, `modelVersion`) and preferences (`backendBaseUrl`, `autoSaveHistory`, `language` future hook).
  - **Never store secrets or tokens** in `AsyncStorage` (no auth in MVP; future secrets would require encrypted secure storage).
  - **Never store large base64/binary images** inside `AsyncStorage` JSON keys (Android `AsyncStorage` SQLite backing has size/performance limits and degrades startup `NFR-001`).
- **Device Image File Retention & Cleanup:**
  - If scan history retains leaf thumbnails/photos (`FR-012`), copy/resize a compressed thumbnail into the app's private local document/cache directory (e.g., `expo-file-system`) and store only the **file URI** string in `AsyncStorage`.
  - On history entry deletion (`FR-014`), delete both the `AsyncStorage` record and the app-managed local image file (never deleting original user gallery photos).
  - If a referenced local image URI is later missing on disk, `FR-013` displays a safe placeholder fallback without crashing (`NFR-009`).

---

## 14. API Architecture

### 14.1 Endpoint Classification (MVP Essential vs. Optional)

| Endpoint | Classification | Purpose Summary |
| --- | --- | --- |
| `GET /health` | **Essential MVP Endpoint** | Liveness, model readiness, and connectivity check |
| `POST /api/v1/predict` | **Essential MVP Endpoint** | Upload paddy leaf image (`multipart/form-data`) and return structured prediction JSON |
| `GET /api/v1/diseases` | **Optional / Reference Endpoint** | List supported disease classes & metadata (can alternatively be bundled in app) |
| `GET /api/v1/diseases/{id}` | **Optional / Reference Endpoint** | Fetch description, symptoms, and verified guidance for one disease ID |
| `GET /api/v1/model/info` | **Optional / Diagnostic Endpoint** | Inspect loaded model version, architecture, supported classes, and threshold metadata |

---

### 14.2 Essential MVP Endpoints

#### 1. `GET /health`
- **HTTP Method:** `GET`
- **URL Path:** `/health`
- **Purpose:** Verify local FastAPI server reachability and whether the ML model artifact loaded successfully (`FR-016`, `NFR-008`).
- **Request Format:** No request body or required parameters.
- **Response Schema (`application/json`):**
  - `status`: `"ok"` | `"degraded"`
  - `service`: string (`"leafiq-api"`)
  - `model_loaded`: boolean
  - `model_version`: string | null (`TBD`)
  - `timestamp`: ISO-8601 UTC string
- **Validation Rules:** Read-only; rejects unsupported HTTP methods (`405`).
- **HTTP Status Codes:** `200 OK` (service healthy or degraded with `model_loaded: false`; or `503 Service Unavailable` if readiness gate fails `TBD`).
- **Error Responses:** Standard FastAPI `405` / `500` structured JSON if internal failure occurs.
- **Related FR IDs:** `FR-016`, `FR-019` (indirectly supports verifying configured backend URL)

**Illustrative Example (Placeholder Values Only):**
```json
{
  "status": "ok",
  "service": "leafiq-api",
  "model_loaded": true,
  "model_version": "placeholder-v0.0.0-tbd",
  "timestamp": "2026-12-05T00:00:00Z"
}
```

#### 2. `POST /api/v1/predict`
- **HTTP Method:** `POST`
- **URL Path:** `/api/v1/predict`
- **Purpose:** Accept a paddy leaf image, validate and preprocess it, run ML inference, and return informational prediction results (`FR-003`–`FR-009`).
- **Request Format:** `multipart/form-data` with field `file` (binary image upload; optional query/form metadata `TBD`).
- **Response Schema (`application/json`):**
  - `request_id`: string (UUID)
  - `prediction`:
    - `class_id`: string (e.g., placeholder class key, `TBD`)
    - `display_name`: string (human-readable name, `TBD`)
    - `is_healthy`: boolean (only `true` if model supports healthy class `FR-006`)
    - `confidence`: number (`0.0` to `1.0`)
    - `is_uncertain`: boolean (`confidence < configured_threshold_tbd`)
    - `confidence_threshold`: number | null (`TBD`)
  - `model`: `{ "name": string, "version": string, "architecture": "resnet18" }`
  - `disclaimer`: string (explicit non-diagnostic informational notice)
  - `timestamp`: ISO-8601 UTC string
- **Validation Rules:**
  - `Content-Type` must be `multipart/form-data` with non-empty `file` part.
  - File extension, MIME type, and actual magic bytes must match allowlisted raster image formats (`TBD`, e.g., JPEG/PNG).
  - Byte size `<= TBD` MB; decoded image pixel dimensions `<= TBD` (`NFR-010`).
  - Image must decode cleanly as a valid image (`FR-004`).
- **HTTP Status Codes:** `200 OK`, `400 Bad Request` (corrupted/unreadable image), `413 Payload Too Large`, `415 Unsupported Media Type`, `422 Unprocessable Entity` (missing/invalid multipart field), `500 Internal Server Error` (unexpected inference failure), `503 Service Unavailable` (model not loaded).
- **Error Responses (`application/json`):** `{ "error": { "code": string, "message": string, "request_id": string } }` (no stack traces).
- **Related FR IDs:** `FR-003`, `FR-004`, `FR-005`, `FR-006`, `FR-007`, `FR-008`, `FR-009`, `FR-017`

**Illustrative Example (Placeholder Values Only — Not Actual Model Output or Real Classes):**
```http
POST /api/v1/predict HTTP/1.1
Content-Type: multipart/form-data; boundary=----LeafIQBoundary

------LeafIQBoundary
Content-Disposition: form-data; name="file"; filename="sample_leaf.jpg"
Content-Type: image/jpeg
<binary-image-bytes>
------LeafIQBoundary--
```
```json
{
  "request_id": "00000000-0000-0000-0000-000000000000",
  "prediction": {
    "class_id": "placeholder_class_tbd",
    "display_name": "Placeholder Condition (TBD)",
    "is_healthy": false,
    "confidence": 0.0,
    "is_uncertain": true,
    "confidence_threshold": null
  },
  "model": {
    "name": "resnet18_paddy_baseline",
    "version": "placeholder-unvalidated",
    "architecture": "resnet18"
  },
  "disclaimer": "Informational screening aid only. Not a guaranteed agricultural diagnosis.",
  "timestamp": "2026-12-05T00:00:00Z"
}
```

---

### 14.3 Optional / Reference Endpoints

> **Note:** In the MVP, disease descriptions, symptoms (`FR-010`), and verified guidance (`FR-011`) can be bundled locally in the mobile app so `History` (`FR-013`) works offline without calling the backend. These optional endpoints support centralized reference lookup and backend diagnostics if needed.

#### 3. `GET /api/v1/diseases` (Optional)
- **HTTP Method:** `GET`
- **URL Path:** `/api/v1/diseases`
- **Purpose:** Return the list of supported paddy condition metadata summaries (`FR-010`, `FR-011`).
- **Request Format:** Optional query parameter `lang` (`en` default; future `FR-020` `TBD`).
- **Response Schema (`application/json`):** `{ "items": [ { "id": string, "display_name": string, "summary": string, "is_healthy": boolean } ], "count": number }`
- **Validation Rules:** Reject unsupported query types (`422`).
- **HTTP Status Codes:** `200 OK`, `422 Unprocessable Entity`, `500 Internal Server Error`.
- **Error Responses:** Structured JSON `{ "error": { "code": string, "message": string, "request_id": string } }`.
- **Related FR IDs:** `FR-010`, `FR-011`, `FR-020`

**Illustrative Example (Placeholder):**
```json
{
  "items": [
    {
      "id": "placeholder_class_tbd",
      "display_name": "Placeholder Condition (TBD)",
      "summary": "Curated summary pending dataset finalization.",
      "is_healthy": false
    }
  ],
  "count": 1
}
```

#### 4. `GET /api/v1/diseases/{id}` (Optional)
- **HTTP Method:** `GET`
- **URL Path:** `/api/v1/diseases/{id}`
- **Purpose:** Return full description, visual symptoms, and verified management guidance for a specific class ID (`FR-010`, `FR-011`).
- **Request Format:** Path parameter `id` (alphanumeric/underscore slug, max length `TBD`).
- **Response Schema (`application/json`):** `{ "id": string, "display_name": string, "description": string, "symptoms": string[], "management_guidance": string[], "source_note": string }`
- **Validation Rules:** Validate `id` format against safe slug regex (`^[a-z0-9_]+$`, `TBD`); return `404` if not found.
- **HTTP Status Codes:** `200 OK`, `400 Bad Request` / `422 Unprocessable Entity`, `404 Not Found`, `500 Internal Server Error`.
- **Error Responses:** `{ "error": { "code": "DISEASE_NOT_FOUND", "message": "Requested class ID was not found.", "request_id": string } }`.
- **Related FR IDs:** `FR-010`, `FR-011`, `FR-020`

**Illustrative Example (Placeholder):**
```json
{
  "id": "placeholder_class_tbd",
  "display_name": "Placeholder Condition (TBD)",
  "description": "Placeholder description pending agronomic content curation.",
  "symptoms": ["Placeholder visual symptom (TBD)"],
  "management_guidance": ["Placeholder verified guidance (TBD)"],
  "source_note": "Consult local agricultural extension specialists before treatment."
}
```

#### 5. `GET /api/v1/model/info` (Optional)
- **HTTP Method:** `GET`
- **URL Path:** `/api/v1/model/info`
- **Purpose:** Expose non-sensitive metadata about the loaded ML model (`NFR-022`, debugging/diagnostics).
- **Request Format:** No parameters or body.
- **Response Schema (`application/json`):** `{ "name": string, "version": string, "architecture": string, "supported_classes": string[], "healthy_supported": boolean, "confidence_threshold": number | null, "validation_status": string }`
- **Validation Rules:** Read-only; never exposes file system paths, host environment variables, or weights.
- **HTTP Status Codes:** `200 OK`, `503 Service Unavailable` (if model failed to load), `500 Internal Server Error`.
- **Error Responses:** `{ "error": { "code": "MODEL_UNAVAILABLE", "message": "Model metadata is unavailable.", "request_id": string } }`.
- **Related FR IDs:** `FR-005`, `FR-006`, `FR-009`

**Illustrative Example (Placeholder):**
```json
{
  "name": "resnet18_paddy_baseline",
  "version": "placeholder-unvalidated",
  "architecture": "resnet18",
  "supported_classes": ["placeholder_class_tbd"],
  "healthy_supported": false,
  "confidence_threshold": null,
  "validation_status": "pending_validation"
}
```

---

## 15. Data Flow Architecture

```mermaid
flowchart LR
    U["Camera / Gallery Image (Device)"] --> V1["Client Pre-Check (Format & Size)"]
    V1 -->|"multipart/form-data"| V2["FastAPI Upload Guard (MIME, Magic Bytes, Size, Pixels)"]
    V2 -->|"Raw Bytes"| P1["Decode, Strip EXIF & Orient"]
    P1 -->|"RGB Image"| P2["Resize & Normalize Tensor (Model Spec TBD)"]
    P2 -->|"Tensor"| M1["ResNet18 Inference (no_grad)"]
    M1 -->|"Logits / Probabilities"| M2["Class Map & Uncertainty Check (TBD Threshold)"]
    M2 -->|"Prediction JSON"| UI["Result Formatter + Non-Diagnostic Disclaimer"]
    UI -->|"Display"| Screen["Result Screen (Name, Confidence, Symptoms, Guidance)"]
    UI -->|"Optional Save (Should Have)"| Store["AsyncStorage JSON + App File Thumbnail URI"]
```

---

## 16. Disease Prediction Sequence Diagram

```mermaid
sequenceDiagram
    actor Farmer as Paddy Farmer
    participant UI as Expo UI / Router
    participant Perm as Permission & Media Svc
    participant Client as REST API Client
    participant API as FastAPI Backend
    participant ML as ResNet18 Inference Svc
    participant Store as AsyncStorage (Optional)

    Farmer->>UI: Tap Capture or Gallery
    UI->>Perm: Check/Request Camera or Gallery Permission
    alt Permission Denied
        Perm-->>UI: Denied / Permanently Denied
        UI-->>Farmer: Show Rationale & Android Settings Link
    else Permission Granted
        Perm-->>UI: Local Image URI + Metadata
        UI->>UI: Validate Format & File Size (Client)
        Farmer->>UI: Confirm Analyze Leaf
        UI->>Client: POST /api/v1/predict (multipart/form-data)
        alt Network / Timeout Failure
            Client--xAPI: Connection Refused or Timeout
            Client-->>UI: Connectivity Error (Preserve Image)
            UI-->>Farmer: Show Retry / Check Backend Prompt
        else Backend Responds
            API->>API: Validate Magic Bytes, Size & Dimensions
            alt Invalid Image or Inference Error
                API-->>Client: 4xx / 5xx Structured Error JSON
                Client-->>UI: Mapped User-Friendly Error
                UI-->>Farmer: Prompt for Valid Image / Retry
            else Valid Input
                API->>ML: Preprocess (Strip EXIF) & Run no_grad Inference
                ML-->>API: Class Label, Confidence, is_uncertain
                API-->>Client: 200 Prediction JSON + Disclaimer
                Client-->>UI: Structured Prediction Result
                alt is_uncertain == true
                    UI-->>Farmer: Show Low-Confidence Warning + Retake Tips
                else Confident Prediction
                    UI-->>Farmer: Show Disease/Healthy Name, Confidence, Symptoms & Guidance
                end
                opt Should Have: Save Scan History
                    UI->>Store: Save Scan Metadata JSON (+ File URI)
                end
            end
        end
    end
```

---

## 17. Error Handling Architecture

```mermaid
flowchart TD
    Err["Error Event Detected"] --> Cat{"Error Category"}

    Cat -->|"Permission Denied (FR-018)"| E1["Show Non-Blocking Rationale / App Settings Shortcut"]
    Cat -->|"Invalid Client File (FR-003)"| E2["Show Format/Size Hint Before Upload (FR-017)"]
    Cat -->|"Network / Timeout (FR-016)"| E3["Stop Spinner, Retain Image, Offer Retry + Backend URL Check"]
    Cat -->|"FastAPI 4xx Validation Error"| E4["Map Error Code to Plain-Language Photo Guidance (FR-017)"]
    Cat -->|"FastAPI 5xx / Model Unavailable"| E5["Log Server Detail Internally, Return Safe Error Code, Offer Retry"]
    Cat -->|"Low Confidence Prediction (FR-009)"| E6["Show Uncertain Status, Retake Tips & Expert Consultation Notice"]
    Cat -->|"AsyncStorage Fault (NFR-009)"| E7["Log Non-Fatal Warning, Preserve Active Result / Fallback Empty List"]
```

- **Backend Global Error Contract:** Every `4xx`/`5xx` error returns `{ "error": { "code", "message", "request_id" } }`. Internal tracebacks are logged only on the server and never sent to the client.
- **No Poisoned History:** Failed predictions or validation errors (`FR-016`, `FR-017`) are never saved to `AsyncStorage` history.

---

## 18. Security and Privacy Architecture

1. **Uploaded Image Validation (`NFR-010`):** Validate extension, `Content-Type`, file magic bytes, max byte size (`TBD`), and max image width/height (`TBD`) prior to full pixel decoding to block spoofed files and decompression bombs.
2. **Reject Unsupported/Malformed Inputs:** Fail closed with `400`/`413`/`415` responses before ML inference runs.
3. **Zero Unnecessary Server Retention (`NFR-013`):** Process uploaded images in memory or ephemeral buffers cleaned up immediately after the response; never persist user photos on the FastAPI host by default.
4. **EXIF / Metadata Stripping (`NFR-014`):** Strip EXIF tags (including embedded GPS coordinates) during preprocessing and never log raw image bytes or PII.
5. **No Arbitrary Model Uploads / Trusted Artifacts Only:** Load only the locally configured, trusted model artifact (`resnet18_paddy_baseline.pkl`, once validated) during startup; prohibit any API endpoint that accepts uploaded `.pkl` files.
6. **Secret & Credential Hygiene (`NFR-012`):** Exclude `.env`, keystores, and credentials via `.gitignore`; prohibit committing secrets to GitHub.
7. **Transport Security (`NFR-011`):**
   - **Local Development:** HTTP allowed strictly for explicitly configured local dev hosts (emulator loopback, USB ADB reverse, or local LAN dev server).
   - **Production Deployment:** Mandatory **HTTPS (TLS 1.2+)**; cleartext HTTP disabled in Android production network security configuration, and FastAPI CORS restricted to explicit origins.
8. **Opaque Errors & Honest AI Framing:** Never leak stack traces to end users (`NFR-007`), and pair every prediction with non-diagnostic framing and uncertainty notices (`NFR-006`).

---

## 19. Configuration Management

| Scope | Configuration Mechanism | Examples (No Hardcoded Secrets or Personal IPs) |
| --- | --- | --- |
| **Mobile Client (Expo)** | `EXPO_PUBLIC_*` env vars + `AsyncStorage` Preferences (`FR-019` override for dev) | `EXPO_PUBLIC_API_BASE_URL` (e.g., `http://10.0.2.2:8000` emulator placeholder), `EXPO_PUBLIC_REQUEST_TIMEOUT_MS` (`TBD`), `EXPO_PUBLIC_MAX_IMAGE_MB` (`TBD`) |
| **FastAPI Backend** | Environment variables / `.env` (gitignored) + `.env.example` template | `LEAFIQ_MODEL_PATH`, `LEAFIQ_MODEL_SHA256` (`TBD`), `LEAFIQ_CONFIDENCE_THRESHOLD` (`TBD`), `LEAFIQ_MAX_UPLOAD_BYTES` (`TBD`), `LEAFIQ_MAX_IMAGE_PIXELS` (`TBD`), `LEAFIQ_CORS_ORIGINS` |
| **Windows Python Constraints** | Documented scripts using `python -m pip` and `python -m uvicorn` | Avoids `pip.exe` Windows Application Control block (`LIQ-2`) |

---

## 20. Model Lifecycle and Version Management

1. **Dataset & Training Discipline (`NFR-005`):** Enforce leakage-free train/val/test splits (grouped by leaf/source), measure class imbalance, and evaluate on an independent held-out test set (accuracy, precision, recall, macro F1, per-class metrics, confusion matrix).
2. **Artifact Packaging & Verification:** Export model artifact (`resnet18_paddy_baseline.pkl` or versioned equivalent) alongside a companion metadata manifest (`model_version`, `architecture`, `classes`, `input_size`, `normalization`, `confidence_threshold`, `sha256`, `framework_versions`).
3. **Compatibility Gate:** Before loading in production/MVP backend, verify exact Python `3.11.9`, FastAI, and PyTorch compatibility with the saved artifact (resolving pickle/module-path mismatches if trained elsewhere).
4. **Uncertainty Calibration (`NFR-006`):** Calibrate low-confidence threshold on validation + negative/OOD samples before locking `LEAFIQ_CONFIDENCE_THRESHOLD`.
5. **Versioned API Responses:** Return `model.version` in `POST /api/v1/predict` and `GET /api/v1/model/info` so scan results saved in `AsyncStorage` remain traceable to the exact model version that produced them.

---

## 21. Proposed Repository Structure

> **Boundary Note:** This structure is a **proposed blueprint only**. No directories or source files are created in `LIQ-7`; actual scaffolding belongs to **LIQ-9**.

```text
LeafIQ/
├── README.md
├── DEVELOPMENT_SETUP.md
├── PRODUCT_VISION.md
├── FUNCTIONAL_REQUIREMENTS.md
├── NON_FUNCTIONAL_REQUIREMENTS.md
├── MVP_SCOPE.md
├── SYSTEM_ARCHITECTURE.md
├── .gitignore
├── .github/
│   └── workflows/                 # Zero-cost CI checks (lint, tests, audits)
├── mobile/                        # React Native + Expo + TypeScript app
│   ├── app/                       # Expo Router screens (Scan, Result, History, Preferences)
│   ├── components/                # Reusable accessible UI components
│   ├── services/                  # API client, media/permissions, validation, AsyncStorage
│   ├── constants/                 # Disease catalog, theme, i18n strings (FR-020 ready)
│   ├── __tests__/                 # Frontend unit & integration tests
│   ├── app.json
│   ├── package.json
│   └── .env.example
├── backend/                       # Python FastAPI local inference service
│   ├── app/
│   │   ├── main.py                # FastAPI entrypoint & lifespan model startup
│   │   ├── config.py              # Environment settings
│   │   ├── api/                   # Route handlers (/health, /api/v1/predict, optional routes)
│   │   ├── schemas/               # Pydantic request/response/error models
│   │   ├── services/              # Image validation, EXIF/preprocessing, inference wrapper
│   │   └── data/                  # Optional disease metadata & version info
│   ├── models/                    # Local trusted model artifacts (e.g., validated .pkl - gitignored if large)
│   ├── tests/                     # Backend unit, API integration & negative security tests
│   ├── requirements.txt
│   └── .env.example
└── ml/                            # Offline training, held-out evaluation & artifact validation scripts
    ├── evaluate.py
    └── validate_artifact.py
```

---

## 22. Deployment Architecture

> **MVP Connectivity Requirement:** The Android APK requires active network access to the local FastAPI backend for disease predictions. Offline ML inference is **not** supported in the MVP.

```mermaid
flowchart LR
    subgraph DevHost["Backend Development Machine (Windows / Local Server)"]
        FastAPI["FastAPI Server (uvicorn :8000)"]
        Model["Trusted ResNet18 Model Artifact"]
        FastAPI --- Model
    end

    subgraph Emu["Option A: Android Emulator"]
        EmuApp["LeafIQ APK (Base URL: http://10.0.2.2:8000)"]
    end

    subgraph USB["Option B: Physical Android Device via USB"]
        UsbApp["LeafIQ APK (adb reverse tcp:8000 tcp:8000 -> http://127.0.0.1:8000)"]
    end

    subgraph LAN["Option C: Physical Android Device on Local Wi-Fi"]
        LanApp["LeafIQ APK (Configurable URL: http://HOST_LAN_IP:8000)"]
    end

    EmuApp -->|"Emulator Host Loopback (Dev HTTP)"| FastAPI
    UsbApp -->|"ADB USB Tunnel (Dev HTTP)"| FastAPI
    LanApp -->|"Local Wi-Fi LAN (Dev HTTP)"| FastAPI
```

### Connectivity Scenarios & Base URL Guidance
- **Why `localhost` Fails on a Physical Device over Wi-Fi:** On an Android smartphone, `localhost` (`127.0.0.1`) resolves to **the Android phone itself**, not the developer's Windows computer running FastAPI.
- **Android Emulator:** Connects to the host machine via standard emulator alias `http://10.0.2.2:<PORT>`.
- **Physical Android Device (USB Debugging):** Use `adb reverse tcp:<PORT> tcp:<PORT>` (via `ADB 37.0.3`), allowing the device to reach the host backend via `http://127.0.0.1:<PORT>` without exposing LAN ports.
- **Physical Android Device (Same Local Wi-Fi Network):** Configure the backend base URL via `EXPO_PUBLIC_API_BASE_URL` or the Preferences screen (`FR-019`) to point to the host machine's local LAN IPv4 address (`http://<LOCAL_HOST_IP>:<PORT>`), with FastAPI bound to `0.0.0.0` and local firewall rules permitting the port. Never hardcode personal IPs in git.
- **Dev HTTP vs. Production HTTPS:** Cleartext HTTP is acceptable only for these local development/evaluation topologies. Any future non-local or production deployment requires **HTTPS/TLS** (`NFR-011`) and Android release builds blocking cleartext HTTP.

---

## 23. Testing Architecture

| Test Layer | Target Scope & Tooling | Mapped Components | Mapped FRs / NFRs |
| --- | --- | --- | --- |
| **Frontend Unit Tests** | Client validation, threshold logic, error mappers, `AsyncStorage` history/prefs services (Jest / RNTL, offline mocked) | `imageValidator`, `predictionApiClient`, `historyService`, `preferencesService` | `FR-003`, `FR-008`, `FR-009`, `FR-012`–`FR-014`, `FR-016`–`FR-019`, `NFR-009`, `NFR-021` (`>= 80%` target) |
| **Backend Unit Tests** | Magic-byte validation, dimension guard, EXIF strip, preprocessing transforms, response serialization (`python -m pytest`) | `Image Security & Validator`, `Preprocessing Coordinator`, `ML Inference Service` | `FR-003`–`FR-006`, `NFR-003`, `NFR-010`, `NFR-014`, `NFR-021` (`>= 80%` target) |
| **API Integration Tests** | FastAPI `TestClient` against `/health`, `/api/v1/predict`, optional routes with valid, corrupted, oversized, and spoofed files | `FastAPI API Layer`, `Global Exception Mapper` | `FR-003`–`FR-005`, `FR-017`, `NFR-007`, `NFR-010` |
| **ML Model Validation** | Held-out test evaluation (accuracy `>= 90%` proposed target subject to feasibility, precision, recall, macro F1, per-class, confusion matrix), leakage audit, OOD/calibration check | `ResNet18 Baseline`, `resnet18_paddy_baseline.pkl` | `FR-005`, `FR-006`, `FR-009`, `NFR-005`, `NFR-006` |
| **End-to-End Prediction Tests** | Android client -> local FastAPI server -> result render & timing checks (`<= 5s` proposed target) | Full Client–Server Stack | `FR-001`–`FR-011`, `NFR-002` |
| **Error Handling Tests** | Server offline, timeout, denied/permanent-denied permissions, corrupted `AsyncStorage`, invalid uploads | `Permission Svc`, `REST Client`, `Storage Svc`, `FastAPI` | `FR-016`–`FR-018`, `NFR-007`, `NFR-008`, `NFR-009` |
| **Android Compatibility Tests** | APK install via `adb`, cold start (`<= 3s` target), touch targets (`>= 48dp`), permissions, emulator & physical device smoke runs | Android APK Build | `FR-001`, `FR-002`, `FR-015`, `FR-018`, `NFR-001`, `NFR-016`, `NFR-017`, `NFR-018` |

---

## 24. CI/CD Architecture

Zero-cost GitHub Actions / local pre-merge workflow (`NFR-020`, `NFR-021`, `NFR-024`):

```mermaid
flowchart LR
    PR["Push / Pull Request to Feature Branch"] --> SecretScan["Secret Scan & Policy Check (NFR-012)"]
    PR --> MobileCI["Mobile Checks (tsc --noEmit, Lint, Jest + Coverage)"]
    PR --> BackendCI["Backend Checks (Lint, python -m pytest + Coverage, Security Input Tests)"]
    MobileCI --> Audit["Dependency Audits (npm audit / Python OSS audit)"]
    BackendCI --> Audit
    SecretScan --> Gate{"All Quality Gates Pass?"}
    Audit --> Gate
    Gate -->|Yes| Review["Manual Code Review & Merge to Target Branch"]
    Gate -->|No| Fix["Fail Build & Report Diagnostics"]
    Review --> ReleaseAPK["Manual / Tagged Android APK Build & Toolchain Check (NFR-017, NFR-018)"]
```

---

## 25. Functional Requirement Traceability

| FR ID | Architecture Component(s) | Layer |
| --- | --- | --- |
| `FR-001` | Scan UI, Permission & Media Service (Camera) | Presentation / Client |
| `FR-002` | Scan UI, Permission & Media Service (Gallery) | Presentation / Client |
| `FR-003` | Client Pre-Validator, FastAPI Image Security & Validator | Client & Backend |
| `FR-004` | Preprocessing Coordinator (Decode, EXIF Strip, Resize/Normalize) | Backend |
| `FR-005` | `POST /api/v1/predict`, ML Inference Service (`ResNet18`) | Backend & ML |
| `FR-006` | ML Class Mapper (`is_healthy` conditional on validated model) | ML & Presentation |
| `FR-007` | Result Screen, Class Display Mapper | Presentation |
| `FR-008` | Confidence & Disclaimer Banner | Presentation |
| `FR-009` | Uncertainty Evaluator (`is_uncertain`), Uncertainty Warning Card | ML & Presentation |
| `FR-010` | Disease Catalog / Optional `GET /api/v1/diseases/{id}` | Presentation / Optional Backend |
| `FR-011` | Disease Catalog (Verified Guidance) / Optional `GET /api/v1/diseases/{id}` | Presentation / Optional Backend |
| `FR-012` | Local Storage Service (`AsyncStorage` + App File URI Manager) | Local Storage |
| `FR-013` | History UI + Local Storage Service (`AsyncStorage` read) | Presentation & Local Storage |
| `FR-014` | History UI + Local Storage Service (`AsyncStorage` + file delete) | Presentation & Local Storage |
| `FR-015` | Expo Router Shell | Presentation |
| `FR-016` | REST API Client (Timeout/Retry), Connectivity Error UI, `GET /health` | Client & Backend |
| `FR-017` | FastAPI Global Exception Handler, Client Error Mapper, Error UI | Backend & Presentation |
| `FR-018` | Permission & Media Service, Android Settings Redirect | Presentation / Client |
| `FR-019` | Preferences UI, Local Storage Service (`AsyncStorage` settings) | Presentation & Local Storage |
| `FR-020` | Externalized `i18n` Resource Module (Future Telugu Hook) | Presentation (Future) |

*(Per `MVP_SCOPE.md`, proposed `Could Have` features—Dark mode, Sharing prediction results, and Enhanced image quality checks—have no FR IDs yet and are not allocated dedicated architectural components until specified.)*

---

## 26. Non-Functional Requirement Traceability

| NFR ID | Architectural Mechanism | Primary Layer(s) |
| --- | --- | --- |
| `NFR-001` | Lean Expo Router bundle, lightweight `AsyncStorage` metadata (no binary blobs) | Presentation / Storage |
| `NFR-002` | Startup-preloaded model, non-blocking inference worker, bounded image payload | Backend & ML |
| `NFR-003` | Early client pre-check, single-pass PIL decode/resize/normalize | Client & Backend |
| `NFR-004` | `torch.no_grad()` inference, memory-only/ephemeral upload buffers | Backend & ML |
| `NFR-005` | Offline held-out evaluation pipeline, leakage grouping, imbalance handling | ML Lifecycle |
| `NFR-006` | Calibrated `confidence_threshold`, `is_uncertain` flag, OOD tests, disclaimer copy | ML & Presentation |
| `NFR-007` | FastAPI global exception handlers, typed client error states, React error boundaries | Client & Backend |
| `NFR-008` | Bounded HTTP client timeouts, retained image URI state, `GET /health` check, retry | Client |
| `NFR-009` | JSON schema validation on `AsyncStorage` reads, missing-file placeholder fallback | Local Storage |
| `NFR-010` | MIME + magic-byte check, byte ceiling, pixel dimension cap (`TBD`) | Backend |
| `NFR-011` | Configurable dev HTTP vs. production TLS/HTTPS enforcement & scoped CORS | Deployment / Backend / Client |
| `NFR-012` | `.gitignore` hygiene, secret scanning, `npm audit` & Python `python -m` audit | CI/CD & Config |
| `NFR-013` | Ephemeral backend processing, no third-party uploads, local delete cleanup | Backend & Storage |
| `NFR-014` | No auth/PII, least-privilege Android permissions, EXIF GPS stripping | Client & Backend |
| `NFR-015` | Simple 3-step scan flow, plain language, externalized string resources | Presentation |
| `NFR-016` | Shared accessible UI components (`>= 48dp` targets, WCAG AA contrast, font scaling) | Presentation |
| `NFR-017` | Expo Android APK configuration & multi-API emulator/device smoke tests | Deployment & Testing |
| `NFR-018` | Pending compatibility gate for `Node 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `36.0.0`, Gradle | Toolchain / CI |
| `NFR-019` | Strict separation of routes, services, API controllers, preprocessing, and ML | All Layers |
| `NFR-020` | TypeScript strict mode, Python/TS linters, FastAPI OpenAPI docs | All Layers |
| `NFR-021` | Mocked offline unit/integration suites targeting `>= 80%` core logic coverage | Testing |
| `NFR-022` | Data-driven class registry, versioned model metadata, decoupled UI screens | ML, Backend & Presentation |
| `NFR-023` | Pinned manifests, `.env.example`, `python -m pip`, no hardcoded host paths | Config & Tooling |
| `NFR-024` | 100% free OSS stack, local FastAPI, Android APK, GitHub Actions free tier | All Layers |
| `NFR-025` | Zero background polling, bounded uploads, lightweight URI-based `AsyncStorage` | Client & Storage |

---

## 27. Architecture Decision Records

| ADR | Proposed Decision | Alternatives Considered | Rationale | Advantages | Disadvantages | Validation Status |
| --- | --- | --- | --- | --- | --- | --- |
| **ADR-001** | **Client–Server Inference** (Android + Local FastAPI) | On-device TFLite/ONNX/ExecuTorch inference | Supports rapid FastAI/PyTorch `ResNet18` iteration without mobile native ML runtime conversion in MVP | Simpler Python ML integration; smaller APK; easier model updates | Requires local network access to backend; no offline predictions in MVP | Approved in `LIQ-3`/`LIQ-6` (Pending E2E test) |
| **ADR-002** | **FastAPI Backend** | Flask, Django | Native async/OpenAPI support, Pydantic validation, lightweight Python ML serving | Automatic request/response validation & docs; high performance; clean typing | Requires Python runtime on local host; `python -m pip` needed on Windows | Approved in `LIQ-3` (Pending build) |
| **ADR-003** | **React Native + Expo + TypeScript** | Native Kotlin/Android, Flutter | Approved cross-platform JS/TS stack with Expo Router and managed camera/gallery APIs | Fast UI iteration; Expo Router; strong TS typing | Pending compatibility check against `Node 26.13.1`, `JDK 27.0.1.1`, `android-37.0` | Pending `LIQ-2` Compatibility Validation |
| **ADR-004** | **ResNet18 Baseline** (FastAI / PyTorch) | Larger CNNs (ResNet50, EfficientNet) or ViTs | Lightweight baseline suited for local CPU/host inference and small-to-medium datasets | Fast inference; low memory; proven transfer-learning baseline | Closed-set softmax limitations require strict OOD/uncertainty threshold | Pending Dataset & Model Validation |
| **ADR-005** | **`AsyncStorage`** (+ App File Storage for thumbnails) | SQLite (`expo-sqlite`), Realm, Cloud DB | Approved lightweight key-value persistence for small scan history & preferences (`LIQ-3`) | Zero-cost, simple API, minimal dependencies | Not suited for binary images or large relational queries | Approved for Should Have Scope |
| **ADR-006** | **Monorepo Structure** (`/mobile`, `/backend`, `/ml`) | Separate Git repositories | Keeps docs, API contracts, mobile app, and backend/ML synchronized in one repo | Single PRs for cross-layer changes; shared docs & CI | Requires clear folder boundaries & separate language toolchains | Proposed (`LIQ-9` implementation) |
| **ADR-007** | **Local Backend Deployment** | Free-tier cloud PaaS / paid cloud VMs | Honors strict \$0 budget, image privacy, and `PRODUCT_VISION.md` deployment target | Zero hosting cost; full data locality | Device must share local network or USB ADB with host computer | Approved in `LIQ-3`/`LIQ-6` |
| **ADR-008** | **REST API Communication** (`multipart/form-data` + JSON) | GraphQL, gRPC | Simple, universally supported binary file upload + structured JSON response | Easy debugging; FastAPI OpenAPI support; native `fetch` support | Slightly larger payload overhead than binary gRPC (negligible for single image) | Approved in `LIQ-6` |

---

## 28. Risks and Mitigation Strategies

| Risk | Severity | Impact | Mitigation Strategy |
| --- | --- | --- | --- |
| **Unvalidated Toolchain Versions (`LIQ-2` / `NFR-018`)** | High | `Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, React Native/Expo, or Gradle may conflict and block APK builds | Run an explicit toolchain smoke build early in `LIQ-9`; do not assume compatibility until an APK builds cleanly. |
| **Model Artifact (`resnet18_paddy_baseline.pkl`) Missing / Incompatible** | High | Artifact is not currently in repo; FastAI/PyTorch pickle versions may mismatch Python `3.11.9` | Require startup artifact validation, checksum/version manifest, and safe local loading; never accept uploaded `.pkl` files. |
| **Closed-Set Overconfidence on Unfamiliar Images** | High | ResNet18 may assign high softmax scores to non-paddy or unsupported diseases | Enforce calibrated low-confidence threshold (`FR-009`), OOD test set (`NFR-006`), and mandatory non-diagnostic UI disclaimers (`FR-008`). |
| **Localhost Confusion on Physical Android Devices** | Medium | Developers/testers pointing APK to `localhost` fail to reach host backend over Wi-Fi | Document `10.0.2.2` (emulator), `adb reverse` (USB), and configurable LAN base URL (`FR-019`) without hardcoding personal IPs. |
| **Windows Application Control Blocking `pip.exe`** | Medium | Direct `pip` commands fail locally (`LIQ-2`) | Standardize all docs, scripts, and CI local instructions on `python -m pip`. |
| **Image Payload / Memory Exhaustion** | Medium | Large camera photos or decompression bombs stall backend/mobile RAM | Validate MIME/magic bytes, file size, and max pixel dimensions (`NFR-010`); store only file URIs in `AsyncStorage`. |

---

## 29. Dependencies and Assumptions

### Dependencies
- **LIQ-2 (`DEVELOPMENT_SETUP.md`):** Pending validation of `Node.js 26.13.1`, `Java JDK 27.0.1.1`, `Android SDK android-37.0`, `Build Tools 36.0.0`, Gradle, and React Native/Expo packages.
- **LIQ-8 (Next Task):** Detailed UI wireframes and visual design system.
- **LIQ-9 (Subsequent Task):** Actual monorepo directory scaffolding and baseline project setup.
- **ML Artifact & Dataset Readiness:** Availability and validation of `resnet18_paddy_baseline.pkl` (or re-trained equivalent), FastAI/PyTorch compatibility verification, and held-out test metrics (`NFR-005`).

### Assumptions
- Local FastAPI backend runs on a developer workstation reachable by the Android emulator or physical device over USB ADB or local Wi-Fi.
- Free, open-source tooling and GitHub Actions free tier remain sufficient under the \$0 budget constraint (`NFR-024`).
- Curated disease descriptions, symptoms, and verified guidance (`FR-010`, `FR-011`) will be supplied as structured data before release.

---

## 30. Acceptance Criteria

This System Architecture Specification (**LIQ-7**) is complete for manual review when:

1. All 31 required sections and all 7 required Mermaid diagrams (System Context, High-Level Component Architecture, Image Prediction Data Flow, Disease Prediction Sequence, Error Handling Flowchart, Local Deployment Architecture, and Proposed CI/CD Workflow) are present and syntactically valid.
2. Layered separation across Presentation, Backend, ML, and Local Storage aligns with `LIQ-2` through `LIQ-6` without introducing paid services, microservices, Kubernetes, or cloud databases.
3. Essential MVP endpoints (`GET /health`, `POST /api/v1/predict`) are separated from optional endpoints (`GET /api/v1/diseases`, `GET /api/v1/diseases/{id}`, `GET /api/v1/model/info`), each with all 9 required documentation fields and placeholder-only examples.
4. Security/privacy safeguards explicitly prohibit arbitrary pickle uploads, require trusted model artifact validation, avoid binary blobs/secrets in `AsyncStorage`, distinguish local dev HTTP from production HTTPS, and explain Android emulator/USB/LAN connectivity without hardcoded personal IPs.
5. Outstanding compatibility checks (`Node.js 26.13.1`, `JDK 27.0.1.1`, `android-37.0`, `Build Tools 36.0.0`, React Native/Expo, Gradle, FastAI/PyTorch artifact compatibility) are explicitly recorded as **pending validation**.
6. UI wireframes (`LIQ-8`) and actual folder/code creation (`LIQ-9`) are left untouched.

---

## 31. Open Technical Decisions

1. **Toolchain Compatibility Outcome (`LIQ-2` / `NFR-018`):** Will Expo, React Native, and Gradle build cleanly on `Node.js 26.13.1`, `Java JDK 27.0.1.1`, `android-37.0`, and `Build Tools 36.0.0`, or will specific version pins be required during `LIQ-9`?
2. **Model Artifact Availability & Compatibility:** Where is `resnet18_paddy_baseline.pkl` stored/sourced, which exact FastAI/PyTorch versions created it, and does it pass held-out validation (`NFR-005`)?
3. **Validation & Preprocessing Constants (`TBD`):** What exact allowlisted image formats, max upload size (MB), max decoded pixel dimensions, model input resolution, and calibrated low-confidence threshold will be configured?
4. **Healthy Class & Disease Registry (`FR-006`, `FR-010`, `FR-011`):** Should disease metadata live primarily in the mobile app bundle (supporting offline History review) or be served via the optional `/api/v1/diseases` endpoints?
5. **Client-Side Image Compression (`NFR-003`, `NFR-025`):** Should the mobile client resize/compress oversized camera photos before uploading to `/api/v1/predict`, and what local thumbnail retention limit should apply for `Should Have` scan history?
6. **Expo Managed vs. Prebuild / Bare Workflow:** Which Expo workflow best resolves any `JDK 27` / `android-37.0` / Gradle constraints when generating the Android APK?

# LeafIQ Functional Requirements Specification

Document for Jira task **LIQ-4: Define Functional Requirements for LeafIQ**.

> **Scope & Boundary Notice:**
> - This document is aligned with [PRODUCT_VISION.md](./PRODUCT_VISION.md) (`LIQ-3`) and [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) (`LIQ-2`).
> - **Disease predictions are informational assistance only** and must not be presented as guaranteed agricultural or clinical diagnoses.
> - **Detailed non-functional requirements** (e.g., latency SLAs, security hardening, reliability metrics) are excluded here and deferred to **LIQ-5**.
> - **MVP scope finalization** and release cutoffs are excluded here and deferred to **LIQ-6**.
> - Unverified technical parameters (such as supported disease classes, exact file size limits, preprocessing dimensions, and confidence thresholds) are explicitly marked **TBD** pending model training, dataset verification, and architectural design.

---

## 1. Introduction

LeafIQ is an AI-powered mobile application designed to help paddy farmers identify crop diseases through image-based analysis. Using a React Native (Expo + TypeScript) Android client communicating with a local FastAPI inference backend and a deep learning image classification model (FastAI / PyTorch / ResNet18, subject to model validation), LeafIQ enables users to capture or upload paddy leaf photos and review understandable, informational prediction results.

This document specifies the functional behaviors required across the LeafIQ mobile application, local persistence layer, and inference integration workflow.

---

## 2. Purpose

The purpose of this Functional Requirements Specification (FRS) is to:

- Define clear, testable functional behaviors (**FR-001** through **FR-020**) derived from the product vision and objectives in `PRODUCT_VISION.md`.
- Establish shared understanding among product, mobile, backend, ML, and QA contributors before implementation and testing.
- Document input/output expectations, user workflows, and error-handling paths while avoiding unverified claims about model classes, accuracy, or thresholds.
- Provide requirement traceability back to product objectives and forward to user stories, use cases, and acceptance criteria.

---

## 3. Product Scope

### In Scope (Functional Specification)
- Mobile image acquisition via device camera or device image gallery, including runtime permission handling.
- Client and/or backend image format and size validation before inference.
- Model-aligned image preprocessing and paddy leaf classification via the local FastAPI backend.
- Informational presentation of predicted disease names (or healthy leaf status, if supported by the trained model), confidence scores with non-diagnostic framing, low-confidence handling, disease descriptions/symptoms, and verified disease management guidance.
- Local persistence (`AsyncStorage`) for saving, viewing, and deleting previous scan results, as well as managing user preferences.
- Multi-screen navigation using Expo Router.
- Graceful handling of backend connectivity errors, invalid images, and prediction failures.
- Capturing regional language support as a proposed future capability (**FR-020**).

### Out of Scope for This Document
- Finalizing MVP vs. post-MVP delivery boundaries (deferred to **LIQ-6**).
- Defining quantitative non-functional requirements such as performance benchmarks, scalability quotas, or security controls (deferred to **LIQ-5**).
- Paid cloud APIs, paid third-party services, or commercial hosting dependencies (zero-cost development constraint from `PRODUCT_VISION.md`).
- Implementing application source code or installing project dependencies.

### Technology Stack Alignment
Consistent with `PRODUCT_VISION.md`:
- **Frontend & Navigation:** React Native, Expo, TypeScript, Expo Router
- **Local Storage:** AsyncStorage
- **Backend & ML:** FastAPI, FastAI, PyTorch, ResNet18 (subject to model validation)
- **Deployment Target:** Android APK with local backend

---

## 4. User Roles and Actors

| Actor | Type | Description | Primary Interactions |
| --- | --- | --- | --- |
| **Paddy Farmer** | Primary Human User | Rice/paddy grower using an Android smartphone in field or home settings to screen paddy leaf symptoms. | Grants permissions, captures/selects leaf images, reviews predictions and guidance, manages scan history and preferences. |
| **Agricultural Extension Worker / Field Advisor** | Secondary Human User | Community advisor or field helper assisting farmers with leaf screening and interpreting guidance. | Captures/selects images on behalf of farmers, reviews confidence and verified management guidance, reviews saved scan records. |
| **LeafIQ Mobile App (Client)** | System Actor | React Native / Expo Android application (`AsyncStorage`, Expo Router). | Manages UI navigation, permissions, local validation, `AsyncStorage` read/write/delete, and HTTP requests to FastAPI. |
| **Local FastAPI Inference Backend** | System Actor | Locally hosted Python FastAPI service exposing prediction endpoints. | Validates incoming image payloads, applies preprocessing, invokes the trained ML model, and returns structured prediction metadata. |
| **Trained ML Model** | System Actor | Deep learning classifier (FastAI / PyTorch / ResNet18, subject to validation). | Generates class predictions and confidence scores for supported paddy leaf categories. |

---

## 5. Functional Requirements

> **Priority Note:** Priorities (`High`, `Medium`, `Low`, `Future`) reflect functional criticality relative to core LeafIQ objectives. Final MVP inclusion decisions remain deferred to **LIQ-6**.

---

### FR-001: Capture Paddy Leaf Images Using the Device Camera

- **Unique Requirement ID:** `FR-001`
- **Requirement Name:** Capture Paddy Leaf Images Using the Device Camera
- **Description:** The mobile application shall allow users to capture a new photograph of a paddy leaf directly using the Android device's camera for disease analysis.
- **User Story:** As a paddy farmer, I want to take a photo of a paddy leaf using my phone camera so that I can quickly analyze suspicious leaf symptoms in the field.
- **Preconditions:**
  - The user is on an image acquisition screen.
  - The device has a functional camera.
  - Camera permission has been granted (`FR-018`).
- **Expected System Behavior:**
  - Trigger the camera capture interface via Expo camera/image-picker APIs.
  - Allow the user to capture a photo and confirm or retake it before submission.
  - Pass the confirmed image URI/metadata to validation (`FR-003`).
- **Input:** User tap on the "Capture Image" action and camera frame capture event.
- **Output:** Captured local image reference (URI, filename, MIME type, file size metadata) ready for preview and validation.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Selecting the camera option opens the device camera interface when camera permission is granted.
  2. Capturing and confirming a photo displays the captured image for preview/submission.
  3. Canceling the camera capture returns the user cleanly to the previous screen without crashing or creating a scan record.
- **Dependencies:** `FR-015`, `FR-018`

---

### FR-002: Select Paddy Leaf Images from the Device Gallery

- **Unique Requirement ID:** `FR-002`
- **Requirement Name:** Select Paddy Leaf Images from the Device Gallery
- **Description:** The mobile application shall allow users to select an existing paddy leaf image stored in the Android device's photo gallery/media library for analysis.
- **User Story:** As a paddy farmer or field advisor, I want to upload an existing leaf photo from my phone gallery so that I can analyze images captured earlier.
- **Preconditions:**
  - The user is on an image acquisition screen.
  - Media/gallery read permission has been granted where required by the OS (`FR-018`).
- **Expected System Behavior:**
  - Open the native Android media picker filtered to image files.
  - Retrieve the selected image URI and metadata upon user selection.
  - Pass the selected image to validation (`FR-003`).
- **Input:** User tap on the "Upload from Gallery" action and image selection from the device media library.
- **Output:** Selected local image reference (URI, filename, MIME type, file size metadata) ready for preview and validation.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Selecting the gallery option opens the device image picker when gallery access is permitted.
  2. Choosing an image displays the selected image for preview/submission.
  3. Canceling selection without choosing a file returns the user to the acquisition screen with no error state.
- **Dependencies:** `FR-015`, `FR-018`

---

### FR-003: Validate Supported Image Formats and File Sizes

- **Unique Requirement ID:** `FR-003`
- **Requirement Name:** Validate Supported Image Formats and File Sizes
- **Description:** The system shall validate that any captured or selected image conforms to supported image formats and maximum/minimum file size constraints before running ML inference.
- **User Story:** As a user, I want invalid or oversized files to be caught early with clear feedback so that I do not waste time waiting on failed analysis requests.
- **Preconditions:**
  - An image has been captured (`FR-001`) or selected (`FR-002`), or received by the FastAPI endpoint.
  - Supported MIME types/extensions and maximum file size limits are configured (`TBD`).
- **Expected System Behavior:**
  - Check image file format/MIME type against the supported allowlist (exact formats `TBD`, e.g., JPEG/PNG pending backend specification).
  - Check image file size against configured bounds (`TBD`).
  - Reject unsupported formats, empty/corrupted files, or oversized files and trigger invalid-image error handling (`FR-017`).
  - Forward valid images for preprocessing (`FR-004`).
- **Input:** Image file/URI, MIME type/extension, and byte size.
- **Output:** Validation pass signal forwarding the image, or a structured validation failure reason (`FR-017`).
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Valid images within the `TBD` format and size rules pass validation and proceed toward analysis.
  2. Files with unsupported formats or exceeding the `TBD` size limit are rejected prior to model inference.
  3. Both client-side pre-checks (where applicable) and FastAPI request validation enforce consistent rules.
- **Dependencies:** `FR-001`, `FR-002`, `FR-017`

---

### FR-004: Preprocess Images According to the Trained ML Model Requirements

- **Unique Requirement ID:** `FR-004`
- **Requirement Name:** Preprocess Images According to the Trained ML Model Requirements
- **Description:** The backend inference pipeline shall decode and preprocess validated input images into the exact tensor format, dimensions, color space, and normalization expected by the trained ML model.
- **User Story:** As a system maintainer, I want input images preprocessed consistently with the training pipeline so that model predictions are technically valid.
- **Preconditions:**
  - A validated image has been received by the FastAPI backend (`FR-003`).
  - Model preprocessing parameters (target resolution, color channel order, normalization statistics) are defined (`TBD`, matching the validated FastAI/PyTorch/ResNet18 training pipeline).
- **Expected System Behavior:**
  - Decode the uploaded image safely (handling orientation metadata such as EXIF rotation if applicable, `TBD`).
  - Resize/crop and normalize the image using the exact transforms defined during model training (`TBD`).
  - If image decoding fails (e.g., corrupted payload), abort preprocessing and return a structured invalid-image failure (`FR-017`).
- **Input:** Validated raw image bytes/stream.
- **Output:** Model-ready tensor/array matching the trained model's input specification (`TBD`), or a decoding error (`FR-017`).
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Valid images of varying initial dimensions are transformed into the exact input dimensions (`TBD`) and channel format expected by the model.
  2. Corrupted image bytes that pass basic metadata checks fail cleanly during decoding and trigger `FR-017`.
  3. Preprocessing transforms match the finalized training configuration once verified.
- **Dependencies:** `FR-003`, `FR-017`

---

### FR-005: Predict Supported Paddy Leaf Diseases Using the Trained Model

- **Unique Requirement ID:** `FR-005`
- **Requirement Name:** Predict Supported Paddy Leaf Diseases Using the Trained Model
- **Description:** The FastAPI backend shall execute inference using the trained deep learning model (FastAI / PyTorch / ResNet18, subject to model validation) to classify supported paddy leaf disease categories.
- **User Story:** As a paddy farmer, I want the system to analyze my leaf photo using the trained AI model so that I can learn which supported disease may affect my crop.
- **Preconditions:**
  - The trained model artifact is loaded and available in the local FastAPI backend.
  - Preprocessed image input has been produced (`FR-004`).
  - Supported paddy disease classes are defined by the validated model (`TBD`).
- **Expected System Behavior:**
  - Run model inference in evaluation mode (`no_grad` / inference mode).
  - Compute class probabilities/confidence scores across the model's supported output classes (`TBD`).
  - Identify the top predicted class and associated confidence score.
  - Return a structured prediction response (informational result only) to the mobile app.
  - If inference raises a runtime exception, return a prediction failure response (`FR-017`).
- **Input:** Preprocessed image tensor (`FR-004`).
- **Output:** Structured prediction payload containing predicted class label (`TBD`), confidence score, model version/identifier (`TBD`), and timestamp.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Submitting a valid preprocessed image returns a predicted class from the model's supported class list (`TBD`) and a numeric confidence score.
  2. Inference does not modify model weights or require paid external APIs.
  3. Model runtime failures return a structured error handled by `FR-017`.
- **Dependencies:** `FR-004`, `FR-017`

---

### FR-006: Identify Healthy Paddy Leaves If Supported by the Model

- **Unique Requirement ID:** `FR-006`
- **Requirement Name:** Identify Healthy Paddy Leaves If Supported by the Model
- **Description:** If the validated training dataset and trained model include a healthy leaf class, the system shall recognize and present healthy paddy leaf predictions distinctly from disease predictions.
- **User Story:** As a paddy farmer, I want the app to tell me when a leaf appears healthy (if the model supports a healthy class) so that I do not apply unnecessary treatments.
- **Preconditions:**
  - Model inference completes (`FR-005`).
  - Whether a `Healthy` class is included in the trained model's class list is confirmed (`TBD`).
- **Expected System Behavior:**
  - When the trained model supports a healthy class and predicts it above the confidence threshold (`TBD`), classify the result as healthy rather than diseased.
  - Display clear informational messaging indicating no supported disease symptoms were detected in the image, while noting that visual screening does not guarantee full-crop health.
  - Avoid showing disease treatment steps as active instructions for a healthy leaf result (show preventive/monitoring notes if configured, `TBD`).
- **Input:** Model prediction output (`FR-005`) matching the healthy class identifier (`TBD`).
- **Output:** Healthy-status prediction result view with informational disclaimer.
- **Priority:** Medium
- **Testable Acceptance Criteria:**
  1. If the validated model includes a healthy class, a prediction matching that class renders a dedicated healthy-leaf informational state.
  2. If the final validated model does not include a healthy class, this capability is documented as unsupported (`TBD`) and not fabricated in UI output.
  3. Healthy predictions remain subject to low-confidence checks (`FR-009`).
- **Dependencies:** `FR-005`, `FR-007`, `FR-009`

---

### FR-007: Display the Predicted Disease Name

- **Unique Requirement ID:** `FR-007`
- **Requirement Name:** Display the Predicted Disease Name
- **Description:** The mobile application shall clearly display the predicted paddy disease name (or healthy label, per `FR-006`) on the scan result screen in user-friendly terminology.
- **User Story:** As a paddy farmer, I want to see the predicted disease name clearly on my screen so that I know which condition the model detected.
- **Preconditions:**
  - A prediction response has been received from the FastAPI backend (`FR-005`).
- **Expected System Behavior:**
  - Map the model's raw class key (`TBD`) to a human-readable display name.
  - Present the predicted label prominently alongside the scanned leaf image thumbnail and an informational-use notice stating the result is not a guaranteed diagnosis.
- **Input:** Prediction class label from backend response (`FR-005`).
- **Output:** Rendered disease/condition name and informational disclaimer on the result screen.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. When a prediction meets confidence requirements (`FR-009`), the mapped human-readable disease name is displayed on the result screen.
  2. Raw internal model identifiers (if different from display labels) are not shown directly as the primary title.
  3. An informational disclaimer accompanies the displayed prediction.
- **Dependencies:** `FR-005`, `FR-006`, `FR-009`, `FR-015`

---

### FR-008: Display the Model Confidence Score Without Presenting It as Guaranteed Diagnostic Accuracy

- **Unique Requirement ID:** `FR-008`
- **Requirement Name:** Display the Model Confidence Score Without Presenting It as Guaranteed Diagnostic Accuracy
- **Description:** The mobile application shall display the model's prediction confidence score clearly while explicitly framing it as an estimate of model certainty rather than guaranteed diagnostic accuracy.
- **User Story:** As a farmer or field advisor, I want to see how confident the model is in its prediction without being misled into thinking the score guarantees an exact diagnosis.
- **Preconditions:**
  - A prediction response containing a confidence score has been received (`FR-005`).
- **Expected System Behavior:**
  - Format and display the numeric confidence score (e.g., percentage format `TBD`) returned by the backend.
  - Include concise explanatory wording clarifying that confidence reflects model similarity to training examples and is informational assistance only, not a confirmed agronomic diagnosis.
- **Input:** Numeric confidence value from the prediction response (`FR-005`).
- **Output:** Formatted confidence indicator paired with non-diagnostic framing text.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. The result screen displays the confidence score corresponding to the backend response.
  2. Accompanying UI text explicitly clarifies that the score is not guaranteed diagnostic accuracy.
  3. No UI copy claims verified clinical/field accuracy or guaranteed outcomes.
- **Dependencies:** `FR-005`, `FR-007`

---

### FR-009: Handle Uncertain or Low-Confidence Predictions

- **Unique Requirement ID:** `FR-009`
- **Requirement Name:** Handle Uncertain or Low-Confidence Predictions
- **Description:** When a model prediction falls below a configured confidence threshold (`TBD`) or exhibits high uncertainty, the system shall avoid presenting an assertive disease identification and instead guide the user toward re-capturing a clearer image or consulting an agricultural expert.
- **User Story:** As a paddy farmer, I want the app to warn me when it is unsure about an image so that I do not act on an unreliable prediction.
- **Preconditions:**
  - Model inference returns a confidence score (`FR-005`).
  - A confidence threshold value is configured (`TBD`, subject to model validation).
- **Expected System Behavior:**
  - Compare the top prediction confidence score against the configured threshold (`TBD`).
  - If below threshold, display an "Uncertain / Low Confidence" status instead of presenting a definitive disease match.
  - Provide practical recapture tips (e.g., better lighting, focused single leaf, plain background) and recommend consulting a local agricultural extension officer.
  - Optionally show the top candidate as tentative informational context or suppress disease-specific treatment guidance (`TBD`).
- **Input:** Prediction class label and confidence score (`FR-005`), plus configured uncertainty threshold (`TBD`).
- **Output:** Uncertain-prediction UI state with retake action and non-diagnostic guidance.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Predictions with confidence below the configured `TBD` threshold trigger the uncertain/low-confidence UI state.
  2. In the low-confidence state, the UI does not present a definitive disease diagnosis.
  3. The user is offered an option to retake or select another image.
- **Dependencies:** `FR-005`, `FR-007`, `FR-008`

---

### FR-010: Display Disease Descriptions and Symptoms

- **Unique Requirement ID:** `FR-010`
- **Requirement Name:** Display Disease Descriptions and Symptoms
- **Description:** For each supported disease prediction, the mobile application shall display a structured, understandable description of the disease and its common visual symptoms so users can cross-check against the leaf in front of them.
- **User Story:** As a paddy farmer, I want to read a simple description and list of symptoms for the predicted disease so that I can visually verify whether it matches my crop.
- **Preconditions:**
  - A supported disease prediction (`FR-005`, `FR-007`) has been produced and is not blocked as invalid.
  - Disease description and symptom reference content is curated for each supported class (`TBD`).
- **Expected System Behavior:**
  - Retrieve the disease description and key visual symptoms mapped to the predicted class (`TBD`).
  - Display the information in plain, farmer-friendly language on the scan result screen (and when viewing saved scans via `FR-013`).
  - If content for a class is unavailable, display a safe fallback notice rather than broken UI.
- **Input:** Predicted disease identifier (`FR-005`).
- **Output:** Rendered disease overview and bulleted/structured symptom details.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. For each supported disease class (`TBD`), selecting or viewing a prediction renders its corresponding description and symptom list.
  2. Text uses understandable, non-jargon language consistent with `PRODUCT_VISION.md`.
  3. Missing metadata falls back gracefully without crashing the screen.
- **Dependencies:** `FR-005`, `FR-007`, `FR-013`

---

### FR-011: Display Verified Disease Management Guidance

- **Unique Requirement ID:** `FR-011`
- **Requirement Name:** Display Verified Disease Management Guidance
- **Description:** The mobile application shall display verified, reference-backed disease management and preventive guidance associated with a predicted paddy disease, paired with a reminder to verify with local agricultural authorities before chemical or field interventions.
- **User Story:** As a paddy farmer, I want to see trustworthy management and prevention tips for a predicted disease so that I know what next steps to consider or discuss with an advisor.
- **Preconditions:**
  - A supported disease prediction above the uncertainty threshold (`FR-005`, `FR-009`) is displayed.
  - Verified management guidance content (agronomic references `TBD`) is bundled or served for each supported disease class.
- **Expected System Behavior:**
  - Retrieve verified preventive and management practices mapped to the predicted disease (`TBD`).
  - Present guidance clearly separated into informational recommendations (e.g., field hygiene, monitoring, consulting extension services; exact verified content `TBD`).
  - Include a clear disclaimer advising users to consult local agricultural specialists before applying treatments or pesticides.
- **Input:** Predicted disease identifier (`FR-005`) passing confidence rules (`FR-009`).
- **Output:** Rendered verified management guidance section and agricultural consultation notice.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Verified guidance content is displayed for supported disease predictions above the `TBD` confidence threshold.
  2. Management guidance is not displayed as an automated medical/chemical prescription and includes a verification disclaimer.
  3. Unverified or fabricated treatment advice is not generated dynamically.
- **Dependencies:** `FR-005`, `FR-009`, `FR-010`

---

### FR-012: Save Scan Results Using Local Storage

- **Unique Requirement ID:** `FR-012`
- **Requirement Name:** Save Scan Results Using Local Storage
- **Description:** The mobile application shall persist completed scan records (including image reference, predicted label, confidence score, timestamp, and associated metadata) on the user's device using `AsyncStorage`.
- **User Story:** As a paddy farmer, I want my leaf scan results saved on my phone so that I can refer back to them later even without calling the backend again.
- **Preconditions:**
  - A scan workflow has produced a valid prediction or uncertain-result record (`FR-005`, `FR-009`).
  - Local device storage (`AsyncStorage`) is available.
- **Expected System Behavior:**
  - Serialize the scan record (unique scan ID, local image URI/reference, predicted class/status, confidence score, timestamp, and informational notes/guidance key) into `AsyncStorage`.
  - Support automatic saving on completion or explicit user save action depending on configured workflow/preference (`FR-019`, exact default `TBD`).
  - Handle storage write errors gracefully without crashing the result view.
- **Input:** Completed scan result object and local image reference.
- **Output:** Persisted scan entry in `AsyncStorage` and confirmation state in UI.
- **Priority:** Medium
- **Testable Acceptance Criteria:**
  1. Completed scan results are written to `AsyncStorage` with a unique identifier and timestamp.
  2. Saved records persist across application restarts.
  3. Storage write failures display a non-fatal notice without losing the current on-screen result.
- **Dependencies:** `FR-005`, `FR-007`, `FR-008`, `FR-013`, `FR-019`

---

### FR-013: Allow Users to View Previous Scan Results

- **Unique Requirement ID:** `FR-013`
- **Requirement Name:** Allow Users to View Previous Scan Results
- **Description:** The mobile application shall provide a Scan History view allowing users to browse previously saved scan records and open individual entries to review full prediction details, descriptions, and guidance.
- **User Story:** As a paddy farmer or field advisor, I want to view my past leaf scans so that I can track symptoms over time or show results to an expert.
- **Preconditions:**
  - User navigates to the History screen (`FR-015`).
  - `AsyncStorage` is accessible.
- **Expected System Behavior:**
  - Read saved scan records from `AsyncStorage`, ordered newest-first (`TBD`).
  - Display a list summary for each record (thumbnail if local file still exists, predicted condition/status, confidence score, scan date/time).
  - Allow tapping any record to open its detailed view (`FR-007`, `FR-008`, `FR-010`, `FR-011`).
  - Display a clear empty-state message when no saved scans exist, and handle missing local image files gracefully.
- **Input:** Navigation to History screen and optional selection of a specific scan record.
- **Output:** List of saved scan summaries and/or detailed view of a selected saved scan.
- **Priority:** Medium
- **Testable Acceptance Criteria:**
  1. Previously saved scans appear in the History list after app restart.
  2. Selecting a saved scan opens its complete saved result details.
  3. If no scans are saved, an informative empty state is shown instead of an error.
  4. If a referenced local image was removed outside the app, the record still opens with a placeholder fallback.
- **Dependencies:** `FR-010`, `FR-011`, `FR-012`, `FR-015`

---

### FR-014: Allow Users to Delete Previous Scan Results

- **Unique Requirement ID:** `FR-014`
- **Requirement Name:** Allow Users to Delete Previous Scan Results
- **Description:** The mobile application shall allow users to delete individual saved scan records (and optionally clear history, `TBD`) from local `AsyncStorage`.
- **User Story:** As a user, I want to delete old or unwanted scan results so that I can keep my scan history clean and free up device space.
- **Preconditions:**
  - At least one saved scan exists in `AsyncStorage` (`FR-012`, `FR-013`).
- **Expected System Behavior:**
  - Provide a delete action on a history item and/or its detail view.
  - Prompt the user for confirmation before permanent deletion to prevent accidental data loss.
  - Remove the confirmed record from `AsyncStorage` (and clean up app-managed cached image copies if applicable, `TBD`) and immediately refresh the displayed history list.
- **Input:** User tap on Delete action and confirmation response.
- **Output:** Updated `AsyncStorage` state with the target scan removed and refreshed History UI.
- **Priority:** Medium
- **Testable Acceptance Criteria:**
  1. Initiating delete prompts for confirmation before removing data.
  2. Canceling confirmation leaves the saved scan intact.
  3. Confirming deletion removes the record from both the History UI and `AsyncStorage` across app restarts.
- **Dependencies:** `FR-012`, `FR-013`

---

### FR-015: Provide Navigation Between Application Screens

- **Unique Requirement ID:** `FR-015`
- **Requirement Name:** Provide Navigation Between Application Screens
- **Description:** The mobile application shall provide intuitive, consistent navigation between core screens (such as Home/Scan, Image Preview/Analysis, Scan Results, Scan History, and Preferences/Settings) using Expo Router.
- **User Story:** As a user, I want to move easily between scanning leaves, viewing results, checking history, and adjusting settings without getting lost.
- **Preconditions:**
  - The LeafIQ mobile app is launched on an Android device.
  - Expo Router routes are configured.
- **Expected System Behavior:**
  - Provide primary navigation controls (e.g., tabs and/or stack headers via Expo Router, exact layout `TBD`) across top-level screens.
  - Support standard Android back-button and header back-navigation behavior between nested screens (e.g., History list -> History detail).
  - Preserve predictable state when switching screens and avoid dead-end views.
- **Input:** User tap on navigation tabs/buttons or Android system back action.
- **Output:** Transition to the target screen with appropriate header/navigation state.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Users can reach all primary application sections (Scan, History, Settings/Preferences) within 1–2 taps.
  2. Forward and back navigation between Scan -> Result and History -> History Detail works consistently without broken routes.
  3. Android hardware/gesture back navigation behaves cleanly without unexpected app exits on nested routes.
- **Dependencies:** None (foundational client shell)

---

### FR-016: Handle Backend Connectivity Failures

- **Unique Requirement ID:** `FR-016`
- **Requirement Name:** Handle Backend Connectivity Failures
- **Description:** The mobile application shall detect when the local FastAPI backend is unreachable, offline, timed out, or returning connection errors, and present clear recovery actions without crashing or losing the user's selected image.
- **User Story:** As a user, I want to see a clear message and retry option if the app cannot reach the analysis backend so that I know what went wrong and do not lose my photo.
- **Preconditions:**
  - The user submits a validated image for analysis (`FR-003`).
  - The FastAPI backend is unavailable, misconfigured, timed out, or disconnected on the local network.
- **Expected System Behavior:**
  - Catch network exceptions, connection refusals, DNS/host errors, and request timeouts (`TBD` timeout duration).
  - Stop any active loading indicator cleanly.
  - Display a user-friendly connectivity error message (avoiding raw stack traces) explaining that the analysis service could not be reached.
  - Retain the selected image in context and offer "Retry" or "Choose Another Image" actions.
- **Input:** Failed HTTP connection or timeout event during prediction request.
- **Output:** Connectivity error state with Retry and Back/Cancel controls.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Submitting an image while the local FastAPI server is stopped displays a clear connectivity error message within the UI.
  2. The app remains responsive and does not crash on network errors or timeouts.
  3. Tapping "Retry" after restoring backend connectivity re-submits the retained image successfully.
- **Dependencies:** `FR-003`, `FR-005`, `FR-015`

---

### FR-017: Handle Invalid Images and Prediction Failures

- **Unique Requirement ID:** `FR-017`
- **Requirement Name:** Handle Invalid Images and Prediction Failures
- **Description:** The system shall gracefully handle invalid, unsupported, or corrupted images as well as backend inference/processing failures, returning structured errors and actionable recovery guidance to the user.
- **User Story:** As a user, I want clear guidance when an image cannot be processed or analysis fails so that I can select or capture a valid photo.
- **Preconditions:**
  - Image validation (`FR-003`), preprocessing (`FR-004`), or model prediction (`FR-005`) encounters an invalid file or server-side processing failure.
- **Expected System Behavior:**
  - FastAPI returns structured HTTP error responses (e.g., `4xx` for invalid/unsupported/corrupted image inputs, `5xx` for internal inference errors) without leaking internal stack traces to end users.
  - Mobile app maps validation and prediction errors to understandable user messages (e.g., unsupported file format, file too large, unreadable image, or temporary analysis error).
  - Do not save failed attempts as valid disease diagnoses in scan history (`FR-012`).
  - Provide options to select or capture a new image or retry.
- **Input:** Rejected validation result (`FR-003`), decode error (`FR-004`), or backend inference error (`FR-005`).
- **Output:** Understandable error message and recovery action in the mobile UI; structured error JSON from FastAPI.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. Attempting to submit an unsupported format, oversized file, or corrupted image displays a clear validation error and prevents false predictions.
  2. Simulated backend `500` inference errors render a safe fallback error state with a retry/resubmit option.
  3. Failed scans are not stored as completed disease predictions in `AsyncStorage`.
- **Dependencies:** `FR-003`, `FR-004`, `FR-005`

---

### FR-018: Request and Manage Camera and Gallery Permissions

- **Unique Requirement ID:** `FR-018`
- **Requirement Name:** Request and Manage Camera and Gallery Permissions
- **Description:** The mobile application shall request runtime permissions for the device camera and photo gallery before accessing them, and handle granted, denied, or permanently denied states gracefully.
- **User Story:** As a user, I want the app to explain why it needs camera or photo access and guide me if permission was denied so that I remain in control of my device privacy.
- **Preconditions:**
  - The user triggers camera capture (`FR-001`) or gallery selection (`FR-002`) on Android.
- **Expected System Behavior:**
  - Check current permission status prior to invoking camera or media library APIs.
  - Request permission using standard Android/Expo runtime permission dialogs when undetermined.
  - If denied once, inform the user why the permission is needed and allow re-prompting on subsequent attempts (or switching to the other input method if permitted).
  - If permanently denied ("Don't ask again"), display clear instructions and a button to open Android App Settings so the user can enable permission manually.
- **Input:** User action requiring camera or gallery access and OS permission grant/denial response.
- **Output:** Permission granted flow into `FR-001`/`FR-002`, or permission-rationale/App-Settings guidance UI.
- **Priority:** High
- **Testable Acceptance Criteria:**
  1. First-time camera or gallery use triggers the OS runtime permission request.
  2. Denying permission prevents crashes and displays an understandable explanation message.
  3. When permission is permanently denied, the UI provides a working shortcut/guidance to Android App Settings.
- **Dependencies:** `FR-001`, `FR-002`, `FR-015`

---

### FR-019: Allow Users to Manage Application Preferences

- **Unique Requirement ID:** `FR-019`
- **Requirement Name:** Allow Users to Manage Application Preferences
- **Description:** The mobile application shall provide a Preferences/Settings screen allowing users to configure supported application preferences and persist them locally in `AsyncStorage`.
- **User Story:** As a user, I want to manage my app preferences (such as local backend connection settings during development/local deployment, scan-saving behavior, or display options) so the app fits my setup.
- **Preconditions:**
  - User navigates to the Preferences/Settings screen (`FR-015`).
  - `AsyncStorage` is available.
- **Expected System Behavior:**
  - Load saved preference values from `AsyncStorage` on app startup (falling back to safe defaults if unset).
  - Allow editing supported preferences (exact preference set `TBD`, e.g., auto-save scan history toggle, local backend URL configuration for local deployment, and future language selection hook for `FR-020`).
  - Validate user-entered preference inputs where applicable (e.g., valid HTTP/HTTPS URL format if local backend URL is configurable, `TBD`) and persist updates to `AsyncStorage`.
- **Input:** User changes to preference controls on the Settings screen.
- **Output:** Persisted preference values in `AsyncStorage` and immediate application of updated settings.
- **Priority:** Medium
- **Testable Acceptance Criteria:**
  1. Changing a supported preference persists across app restarts via `AsyncStorage`.
  2. Invalid preference input (if text input is supported, e.g., malformed URL) is rejected with inline validation feedback.
  3. Default preferences work out-of-the-box on first launch without manual setup.
- **Dependencies:** `FR-012`, `FR-015`, `FR-020`

---

### FR-020: Support Regional Languages as a Proposed Future Capability

- **Unique Requirement ID:** `FR-020`
- **Requirement Name:** Support Regional Languages (Proposed Future Capability)
- **Description:** LeafIQ should prepare its UI and disease-content architecture to support localization into regional farming languages as a proposed future enhancement beyond initial English-language delivery.
- **User Story:** As a paddy farmer more comfortable in a regional language, I want future versions of LeafIQ to display screens, results, and guidance in my local language so I can understand them effortlessly.
- **Preconditions:**
  - Core UI copy and disease reference content are structured cleanly (e.g., separated from business logic to permit localization keys, `TBD`).
  - Supported target regional languages are not yet finalized (`TBD`).
- **Expected System Behavior:**
  - Externalize UI strings and disease description/guidance mappings where practical or design interfaces so localization packs can be integrated without rewriting core workflows.
  - Expose language selection in Preferences (`FR-019`) once one or more additional regional languages are implemented and verified (`TBD`).
  - Clearly treat regional language translation as a **proposed future capability** until validated translations are added.
- **Input:** Future user language selection (`TBD`) from Preferences (`FR-019`).
- **Output:** Localized UI labels, informational disclaimers, disease descriptions, and verified management guidance in the selected regional language (`TBD`).
- **Priority:** Future (Low for initial baseline; deferred scheduling to `LIQ-6`)
- **Testable Acceptance Criteria:**
  1. Documentation and UI architecture avoid hardcoding assumptions that block externalized string resources.
  2. Once regional language packs (`TBD`) are added in a future release, switching language updates UI labels and disease guidance consistently.
  3. Until implemented, no unverified regional language support is claimed to end users.
- **Dependencies:** `FR-010`, `FR-011`, `FR-019`

---

## 6. User Stories

| Story ID | Role | User Story | Mapped Requirements |
| --- | --- | --- | --- |
| **US-001** | Paddy Farmer | As a paddy farmer, I want to grant camera/gallery access cleanly and capture or upload a leaf photo so I can start an analysis in the field. | `FR-001`, `FR-002`, `FR-018` |
| **US-002** | Paddy Farmer | As a paddy farmer, I want the app to verify my image and run AI analysis on the backend so I receive a prediction for supported paddy diseases or healthy status. | `FR-003`, `FR-004`, `FR-005`, `FR-006` |
| **US-003** | Paddy Farmer | As a paddy farmer, I want to see the predicted disease name, an honestly framed confidence score, symptoms, and verified guidance—or an uncertainty warning when confidence is low—so I can make informed decisions. | `FR-007`, `FR-008`, `FR-009`, `FR-010`, `FR-011` |
| **US-004** | Agricultural Extension Worker | As a field advisor, I want to save, review, and delete past scan records on the device so I can track field visits and manage local storage. | `FR-012`, `FR-013`, `FR-014` |
| **US-005** | Paddy Farmer | As a user, I want smooth screen navigation and helpful messages if my photo is invalid or the backend is offline so I know how to recover. | `FR-015`, `FR-016`, `FR-017` |
| **US-006** | Paddy Farmer | As a user, I want to configure app preferences and eventually use LeafIQ in my regional language so the app fits my needs. | `FR-019`, `FR-020` |

---

## 7. Use Cases

### UC-001: Scan Paddy Leaf and View Informational Prediction
- **Primary Actor:** Paddy Farmer (or Agricultural Extension Worker)
- **Supporting Actors:** LeafIQ Mobile App, Local FastAPI Backend, Trained ML Model
- **Related Requirements:** `FR-001`, `FR-002`, `FR-003`, `FR-004`, `FR-005`, `FR-006`, `FR-007`, `FR-008`, `FR-009`, `FR-010`, `FR-011`, `FR-012`, `FR-016`, `FR-017`, `FR-018`
- **Preconditions:** App is installed on Android; local FastAPI backend is running and reachable.
- **Main Success Flow:**
  1. User opens the Scan screen (`FR-015`) and chooses Camera (`FR-001`) or Gallery (`FR-002`).
  2. App verifies/requests the required runtime permission (`FR-018`).
  3. User captures or selects a paddy leaf image.
  4. App validates image format and size (`FR-003`) and sends the image to the FastAPI backend.
  5. Backend validates and preprocesses the image (`FR-003`, `FR-004`) and runs model inference (`FR-005`).
  6. Backend returns predicted class label and confidence score.
  7. App checks whether confidence meets the `TBD` threshold (`FR-009`) and whether the prediction represents a supported disease or healthy leaf (`FR-006`).
  8. App displays predicted name (`FR-007`), confidence score with non-diagnostic framing (`FR-008`), description/symptoms (`FR-010`), and verified management guidance (`FR-011`).
  9. Scan result is saved locally in `AsyncStorage` (`FR-012`).
- **Alternate / Exception Flows:**
  - *A1 (Permission Denied):* App explains why access is required and provides retry or App Settings link (`FR-018`).
  - *A2 (Invalid Image):* App or backend rejects file and shows actionable validation error (`FR-003`, `FR-017`).
  - *A3 (Low Confidence):* App displays uncertain-prediction warning with recapture tips (`FR-009`).
  - *A4 (Backend Unreachable / Inference Error):* App preserves selected image and presents Retry / Change Image options (`FR-016`, `FR-017`).

### UC-002: Review and Manage Saved Scan History
- **Primary Actor:** Paddy Farmer (or Agricultural Extension Worker)
- **Supporting Actors:** LeafIQ Mobile App (`AsyncStorage`)
- **Related Requirements:** `FR-012`, `FR-013`, `FR-014`, `FR-015`
- **Preconditions:** App is launched; user navigates to Scan History (`FR-015`).
- **Main Success Flow:**
  1. App loads saved scan entries from `AsyncStorage` and renders the history list (`FR-013`).
  2. User selects an entry to inspect saved prediction label, confidence, symptoms, and guidance (`FR-013`).
  3. Optionally, user taps Delete on an entry, confirms the prompt, and the app removes it from `AsyncStorage` (`FR-014`).
- **Alternate Flows:**
  - *A1 (Empty History):* App displays an empty-state prompt encouraging the user to run a scan.
  - *A2 (Delete Cancelled):* App retains the record unchanged.

### UC-003: Manage Application Preferences
- **Primary Actor:** Paddy Farmer
- **Supporting Actors:** LeafIQ Mobile App (`AsyncStorage`)
- **Related Requirements:** `FR-015`, `FR-019`, `FR-020`
- **Preconditions:** User navigates to Preferences/Settings (`FR-015`).
- **Main Success Flow:**
  1. App loads persisted settings from `AsyncStorage` (`FR-019`).
  2. User updates a supported preference (e.g., history auto-save or local backend endpoint, `TBD`).
  3. App validates and saves the updated preference to `AsyncStorage`.
  4. Regional language options remain marked as future capability (`FR-020`) until localized assets are delivered.

---

## 8. Application Workflow

### 8.1 End-to-End Leaf Scan and Analysis Workflow

```mermaid
flowchart TD
    A["Launch LeafIQ App (Home / Scan)"] --> B{"Choose Image Source"}
    B -->|Camera| C["Check Camera Permission (FR-018)"]
    B -->|Gallery| D["Check Gallery Permission (FR-018)"]

    C -->|Denied| E["Show Rationale / Settings Prompt (FR-018)"]
    D -->|Denied| E

    C -->|Granted| F["Capture Leaf Image (FR-001)"]
    D -->|Granted| G["Select Leaf Image (FR-002)"]

    F --> H["Validate Format and Size (FR-003)"]
    G --> H

    H -->|Invalid| I["Show Invalid Image Error (FR-017)"]
    H -->|Valid| J["Send Image to Local FastAPI Backend"]

    J -->|Network / Timeout Error| K["Show Connectivity Error + Retry (FR-016)"]
    K -->|Retry| J

    J -->|Request Received| L["Backend Validation & Preprocessing (FR-003, FR-004)"]
    L -->|Decode / Inference Error| M["Show Prediction Failure Error (FR-017)"]
    L -->|Success| N["Run Trained ML Model Inference (FR-005)"]

    N --> O{"Confidence >= TBD Threshold? (FR-009)"}
    O -->|No / Uncertain| P["Display Low-Confidence Warning + Retake Tips (FR-009)"]
    O -->|Yes| Q{"Healthy Class Supported & Predicted? (FR-006)"}

    Q -->|Yes| R["Display Healthy Leaf Informational Status (FR-006, FR-008)"]
    Q -->|No - Disease| S["Display Predicted Name, Confidence, Symptoms & Guidance (FR-007, FR-008, FR-010, FR-011)"]

    P --> T["Save Scan Record to AsyncStorage (FR-012)"]
    R --> T
    S --> T
```

### 8.2 Client–Backend–Storage Interaction Sequence

```mermaid
sequenceDiagram
    actor User as Paddy Farmer
    participant App as LeafIQ Mobile App (Expo)
    participant Store as AsyncStorage
    participant API as Local FastAPI Backend
    participant ML as Trained ML Model

    User->>App: Select Camera or Gallery (FR-001, FR-002)
    App->>App: Check Runtime Permission (FR-018)
    App->>App: Client Format & Size Check (FR-003)
    App->>API: POST Leaf Image Payload
    alt Backend Unreachable
        API--xApp: Connection / Timeout Failure
        App-->>User: Connectivity Error + Retry Option (FR-016)
    else Backend Reachable
        API->>API: Validate & Preprocess Image (FR-003, FR-004)
        alt Invalid Image or Inference Failure
            API-->>App: Structured Error Response
            App-->>User: Actionable Error Message (FR-017)
        else Inference Succeeded
            API->>ML: Run Classification Inference (FR-005)
            ML-->>API: Class Label + Confidence Score
            API-->>App: Prediction JSON (FR-005)
            App->>App: Evaluate Threshold & Map Content (FR-006..FR-011)
            App->>Store: Persist Scan Result (FR-012)
            App-->>User: Render Informational Result & Disclaimer
        end
    end
```

---

## 9. Input and Output Requirements

### 9.1 Inputs

| Input Item | Source | Format / Constraints | Related FRs |
| --- | --- | --- | --- |
| Paddy leaf photograph | Device camera or photo gallery | Supported image format and max/min byte size (`TBD`, e.g., common raster formats pending backend specification) | `FR-001`, `FR-002`, `FR-003` |
| Runtime OS permissions | Android OS | Camera and media/gallery permission states (`granted`, `denied`, `permanently_denied`) | `FR-018` |
| Application preferences | User input on Settings screen | Key-value settings stored in `AsyncStorage` (exact schema `TBD`) | `FR-019`, `FR-020` |
| History selection / delete confirmation | User interaction on History screen | Scan record unique ID and explicit delete confirmation | `FR-013`, `FR-014` |

### 9.2 Outputs

| Output Item | Destination | Format / Content | Related FRs |
| --- | --- | --- | --- |
| Prediction API response | FastAPI -> Mobile App | Structured JSON containing predicted class (`TBD`), numeric confidence score, status (`success` / `error`), and model metadata (`TBD`) | `FR-005`, `FR-006`, `FR-017` |
| Scan result display | Mobile UI | Predicted condition name (or uncertain warning), non-diagnostic confidence score, disclaimer, description/symptoms, and verified management guidance | `FR-006`, `FR-007`, `FR-008`, `FR-009`, `FR-010`, `FR-011` |
| Saved scan records | `AsyncStorage` | Serialized JSON records (ID, image URI, label, confidence, timestamp, guidance reference) | `FR-012`, `FR-013`, `FR-014` |
| User error / permission prompts | Mobile UI | Human-readable error messages, retry triggers, and App Settings deep-link guidance | `FR-016`, `FR-017`, `FR-018` |

---

## 10. Error Handling Requirements

| Error Scenario | Detection Point | Required System Behavior | Mapped FRs |
| --- | --- | --- | --- |
| **Camera or Gallery Permission Denied** | Mobile App (`FR-018`) | Block media capture cleanly, explain why permission is needed, allow re-request or direct user to Android App Settings when permanently denied. | `FR-018` |
| **Unsupported File Format or Oversized Image** | Mobile App & FastAPI (`FR-003`) | Reject before ML inference, explain supported constraints (`TBD`), and let user choose/capture another image. | `FR-003`, `FR-017` |
| **Corrupted / Unreadable Image** | FastAPI Preprocessing (`FR-004`) | Return structured `4xx` error; mobile UI prompts user to capture or select a valid image. | `FR-004`, `FR-017` |
| **Local Backend Unreachable / Timed Out** | Mobile App HTTP Client (`FR-016`) | Cancel spinner, retain user's selected image, display connectivity error message, and provide Retry / Settings check options. | `FR-016` |
| **Model Loading or Inference Exception** | FastAPI Inference (`FR-005`) | Return structured `5xx` error without exposing raw tracebacks; mobile UI shows non-fatal failure notice and prevents saving a bogus diagnosis. | `FR-005`, `FR-017` |
| **Low-Confidence / Uncertain Prediction** | Mobile App / Backend (`FR-009`) | Suppress assertive disease label, display uncertainty warning, suggest clearer image capture and expert consultation. | `FR-009` |
| **`AsyncStorage` Read/Write/Delete Failure** | Mobile App Storage (`FR-012`–`FR-014`, `FR-019`) | Catch storage exceptions gracefully, inform the user without crashing active screens, and fall back to safe defaults where applicable. | `FR-012`, `FR-013`, `FR-014`, `FR-019` |

---

## 11. Requirement Traceability Matrix

| Requirement ID | Requirement Name | Product Objective (`PRODUCT_VISION.md`) | User Story | Use Case |
| --- | --- | --- | --- | --- |
| `FR-001` | Capture paddy leaf images using the device camera | Enable users to capture or upload paddy leaf images | `US-001` | `UC-001` |
| `FR-002` | Select paddy leaf images from the device gallery | Enable users to capture or upload paddy leaf images | `US-001` | `UC-001` |
| `FR-003` | Validate supported image formats and file sizes | Provide a simple and user-friendly mobile experience | `US-002` | `UC-001` |
| `FR-004` | Preprocess images according to trained ML model requirements | Identify supported paddy diseases using a trained deep learning model | `US-002` | `UC-001` |
| `FR-005` | Predict supported paddy leaf diseases using the trained model | Identify supported paddy diseases using a trained deep learning model | `US-002` | `UC-001` |
| `FR-006` | Identify healthy paddy leaves if supported by the model | Identify supported paddy diseases using a trained deep learning model | `US-002` | `UC-001` |
| `FR-007` | Display the predicted disease name | Display understandable prediction results | `US-003` | `UC-001` |
| `FR-008` | Display model confidence without claiming diagnostic accuracy | Display understandable prediction results | `US-003` | `UC-001` |
| `FR-009` | Handle uncertain or low-confidence predictions | Display understandable prediction results; Reduce difficulty | `US-003` | `UC-001` |
| `FR-010` | Display disease descriptions and symptoms | Reduce the difficulty of identifying crop diseases | `US-003` | `UC-001` |
| `FR-011` | Display verified disease management guidance | Reduce the difficulty of identifying crop diseases | `US-003` | `UC-001` |
| `FR-012` | Save scan results using local storage | Provide a simple and user-friendly mobile experience | `US-004` | `UC-001`, `UC-002` |
| `FR-013` | Allow users to view previous scan results | Provide a simple and user-friendly mobile experience | `US-004` | `UC-002` |
| `FR-014` | Allow users to delete previous scan results | Provide a simple and user-friendly mobile experience | `US-004` | `UC-002` |
| `FR-015` | Provide navigation between application screens | Provide a simple and user-friendly mobile experience | `US-005` | `UC-001`, `UC-002`, `UC-003` |
| `FR-016` | Handle backend connectivity failures | Provide a simple and user-friendly mobile experience | `US-005` | `UC-001` |
| `FR-017` | Handle invalid images and prediction failures | Provide a simple and user-friendly mobile experience | `US-005` | `UC-001` |
| `FR-018` | Request and manage camera and gallery permissions | Provide a simple and user-friendly mobile experience | `US-001` | `UC-001` |
| `FR-019` | Allow users to manage application preferences | Provide a simple and user-friendly mobile experience; Zero-cost local setup | `US-006` | `UC-003` |
| `FR-020` | Support regional languages as a proposed future capability | Establish a scalable foundation for future improvements | `US-006` | `UC-003` |

---

## 12. Dependencies and Assumptions

### Technical & Project Dependencies
- **Model Training & Validation:** Exact supported paddy disease classes, inclusion of a healthy leaf class (`FR-006`), preprocessing dimensions (`FR-004`), and confidence threshold (`FR-009`) depend on training and validating the FastAI / PyTorch / ResNet18 model.
- **Toolchain Compatibility (from `DEVELOPMENT_SETUP.md`):** Node.js (`26.13.1`), Java JDK (`27.0.1.1`), and Android SDK (`android-37.0` / Build Tools `36.0.0`) compatibility with the React Native / Expo dependencies remains pending verification.
- **Python Package Management Note (from `DEVELOPMENT_SETUP.md`):** Windows Application Control blocks `pip.exe` on the development machine, so FastAPI and ML Python dependencies must be managed using `python -m pip`.
- **Agronomic Reference Content:** Disease descriptions (`FR-010`) and verified management guidance (`FR-011`) depend on curating authoritative, farmer-friendly agricultural reference materials.
- **Subsequent Jira Tasks:** Detailed non-functional requirements belong to **LIQ-5**, and final MVP scope boundaries belong to **LIQ-6**.

### Functional Assumptions
- Users operate an Android smartphone capable of running the LeafIQ APK with camera/gallery access and sufficient storage for `AsyncStorage` scan history.
- During initial local deployment, the Android device or emulator can reach the locally running FastAPI backend over local network/loopback/ADB forwarding (`TBD`).
- All software components remain free and open-source in accordance with the zero-cost development target in `PRODUCT_VISION.md`.
- Predictions are consumed strictly as informational decision-support aids rather than certified agricultural diagnoses.

---

## 13. Acceptance Criteria

This Functional Requirements Specification (**LIQ-4**) is complete and ready for review when:

1. All 20 functional requirements (**FR-001** through **FR-020**) are documented with unique ID, name, description, user story, preconditions, expected behavior, input, output, priority, testable acceptance criteria, and dependencies.
2. All 14 required sections are present, structured clearly, and consistent with `PRODUCT_VISION.md` and `DEVELOPMENT_SETUP.md`.
3. User workflows are illustrated using valid Mermaid diagrams.
4. No disease class lists, model accuracy numbers, confidence thresholds, or unverified capabilities are fabricated (unknown values are marked `TBD`).
5. Disease predictions are explicitly treated as informational assistance rather than guaranteed diagnoses.
6. Detailed non-functional requirements (`LIQ-5`) and finalized MVP scope (`LIQ-6`) are not prematurely locked in, and zero paid services are introduced.

---

## 14. Open Questions

The following items are marked **TBD** and must be resolved in subsequent ML validation, architecture, and planning tasks (`LIQ-5`, `LIQ-6`, and implementation tasks):

1. **Supported Classes (`FR-005`, `FR-006`):** Which exact paddy leaf disease classes—and whether a `Healthy` leaf class—will be supported by the validated ResNet18 model?
2. **Confidence Threshold (`FR-009`):** What numeric confidence threshold (or entropy/margin criterion) will define an uncertain/low-confidence prediction after model validation?
3. **Image Constraints (`FR-003`, `FR-004`):** What exact image formats (e.g., JPEG, PNG, WebP), maximum file size, and target model input dimensions/normalization parameters will be enforced?
4. **Verified Content Sources (`FR-010`, `FR-011`):** Which authoritative agricultural extension sources will be used to populate and verify disease descriptions, symptoms, and management guidance?
5. **History & Cleanup Behavior (`FR-012`, `FR-014`):** Should completed scans auto-save by default or require manual save, and should deleting a history entry also delete any app-cached thumbnail copy?
6. **Preferences Scope (`FR-019`):** Should users be able to configure the local FastAPI backend URL directly in Preferences for local-network testing, and what other preferences are needed initially?
7. **Regional Language Roadmap (`FR-020`):** Which target regional languages will be prioritized first when localization is scheduled?
8. **Toolchain Compatibility (`DEVELOPMENT_SETUP.md`):** Will Node.js `26.13.1`, Java `27.0.1.1`, and Android SDK `android-37.0` work cleanly with the selected Expo / React Native versions once dependencies are evaluated?

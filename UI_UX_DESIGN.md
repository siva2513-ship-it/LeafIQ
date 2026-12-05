# LeafIQ UI/UX Design, Wireframes, and User Flows

Document for Jira task **LIQ-8: Design Application Wireframes and User Flows for LeafIQ**.

> **Design Scope, Verification & Boundary Notices:**
> - **Alignment:** Aligned with [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) (`LIQ-2`), [PRODUCT_VISION.md](./PRODUCT_VISION.md) (`LIQ-3`), [FUNCTIONAL_REQUIREMENTS.md](./FUNCTIONAL_REQUIREMENTS.md) (`LIQ-4`), [NON_FUNCTIONAL_REQUIREMENTS.md](./NON_FUNCTIONAL_REQUIREMENTS.md) (`LIQ-5`), [MVP_SCOPE.md](./MVP_SCOPE.md) (`LIQ-6`), and [SYSTEM_ARCHITECTURE.md](./SYSTEM_ARCHITECTURE.md) (`LIQ-7`).
> - **No Unapproved MVP Expansion:** All screens and flows adhere strictly to `MVP_SCOPE.md`. Optional **Should Have** (`History`, `Settings`, `Verified Management Guidance`) and **Could Have** (`Telugu`) items are explicitly flagged; excluded optional features must **not** appear as disabled tabs or dead placeholder buttons. **Dark mode** (`Could Have`, no FR ID) is excluded from the default Light MVP UI.
> - **Placeholder-Only Example Data:** All disease names, confidence percentages, descriptions, symptoms, and guidance in ASCII wireframes are **explicit placeholders**. No disease classes, treatments, model accuracy figures, or confidence thresholds (`TBD`) are invented.
> - **Non-Diagnostic Framing:** Prediction confidence scores are presented as informational screening indicators—never as guaranteed diagnostic accuracy.
> - **Networked MVP Dependency:** Prediction flows require connectivity to the local FastAPI backend (`LIQ-6`/`LIQ-7`); no offline ML inference UI is claimed.
> - **Boundary Note:** No React Native components, source files, or directories are created in `LIQ-8` (implementation belongs to `LIQ-9+`). No paid design tools or services are required.

---

## 1. Introduction

LeafIQ is an AI-powered Android mobile application built with React Native, Expo, TypeScript, and Expo Router to help paddy farmers screen crop leaf diseases through image-based analysis. This document defines the visual design system, screen inventory, ASCII wireframes (`UI-001`–`UI-014`), Expo Router navigation architecture, 18 user flow diagrams, accessibility rules, and UI acceptance criteria.

---

## 2. UI/UX Objectives

1. **Minimal Steps to Scan:** Guide farmers from app launch to an understandable leaf screening result in as few taps as possible (`<= 3` primary actions after permissions, `NFR-015`), with zero login or onboarding walls.
2. **Clarity Over Jargon:** Replace HTTP codes, raw class keys, and ML terminology with plain, farmer-friendly language and clear visual feedback.
3. **Honest AI & Safe Uncertainty:** Visually distinguish model confidence from diagnostic certainty, highlight uncertain predictions (`FR-009`), and never rely on color alone to convey status.
4. **Field-Ready Accessibility:** Enforce `>= 48 x 48 dp` touch targets, verified WCAG 2.1 contrast combinations, font-scaling resilience, and readable layouts on compact Android smartphones.
5. **Scope-Faithful Modularity:** Keep optional **Should Have** (`History`, `Settings`) and **Could Have** (`Telugu`) surfaces cleanly detachable so unbuilt features never leave broken navigation entries.

---

## 3. Target User Characteristics

| User Segment | Field & Device Context | UI/UX Implications |
| --- | --- | --- |
| **Primary: Paddy Farmers** | Budget/mid-range Android phones, outdoor sunlight glare, one-handed field operation, varied digital literacy, possible regional language preference (e.g., Telugu). | High contrast, large `>= 48 dp` buttons, minimal text density per card, simple labels, clear camera/retake guidance. |
| **Secondary: Agricultural Extension Workers / Field Advisors** | Assisting farmers in fields or checking saved past scans during visits. | Clear symptom lists, structured guidance disclaimers, readable history details (`Should Have`). |

---

## 4. Design Principles

1. **Simple and intuitive navigation:** Predictable top-level destinations with standard Android back behavior.
2. **Minimal steps for disease detection:** Camera and Gallery actions immediately visible on Home (`UI-002`).
3. **Large and accessible touch targets:** All interactive controls `>= 48 x 48 dp`.
4. **Clear visual feedback:** Immediate loading indicators, image previews, and explicit button states.
5. **Minimal technical terminology:** Plain-language explanations for errors, confidence, and permissions.
6. **Consistent colors, typography and spacing:** Tokenized Light theme palette, `Roboto`/Android system font, and `4–32 dp` spacing grid.
7. **Readable content on smaller Android devices:** Single-column scroll layouts, wrapping labels, and `16 sp` base body text.
8. **Explicit communication of prediction uncertainty:** Dedicated low-confidence state (`UI-009`) and non-diagnostic disclaimers (`UI-007`).
9. **Graceful error handling:** Clear recovery actions (`Retry`, `Choose Another Image`, `Open Settings`) without losing the user's selected photo.
10. **No unnecessary user authentication or onboarding steps:** Launch directly into the core scanning experience (`NFR-014`).

---

## 5. Visual Identity

- **Tone & Character:** Calm, trustworthy, agricultural, and practical—using natural leaf greens on crisp off-white surfaces to stay legible outdoors.
- **Default Theme:** Light (`#F5F9F5` background, `#FFFFFF` cards).
- **Default Language:** English (`en`); optional **Telugu** (`te`) hook aligned with `MVP_SCOPE.md` **Could Have** (`FR-020`).
- **Iconography + Text Rule:** Every status badge, warning, error banner, and navigation item pairs an icon with a descriptive text label—never relying on color or icon alone.

---

## 6. Color Palette

### Design Tokens

| Token Name | Hex Value | Intended UI Role |
| --- | --- | --- |
| `primaryGreen` | `#2E7D32` | Primary CTA buttons, active navigation indicators, primary headers/accents |
| `secondaryGreen` | `#81C784` | Soft highlight badges, subtle card accents, progress/selection tints (paired **only** with `#1B1B1B` text) |
| `background` | `#F5F9F5` | Default screen canvas background |
| `surface` | `#FFFFFF` | Cards, bottom sheets, dialogs, input containers |
| `primaryText` | `#1B1B1B` | Primary headings, body copy, button labels on light/secondary surfaces |
| `secondaryText` | `#616161` | Helper captions, timestamps, subtitles, metadata labels |
| `error` | `#D32F2F` | Error banners/borders, destructive delete actions, error text on white/off-white |
| `warning` | `#F9A825` | Low-confidence/caution banner background or accent border (paired **only** with `#1B1B1B` text) |

### WCAG 2.1 Contrast Validation Matrix

Exact relative-luminance contrast ratios computed for the proposed palette (`>= 4.5:1` required for normal text, `>= 3.0:1` for large text/UI components):

| Foreground | Background | Measured Ratio | WCAG 2.1 Result & Usage Rule |
| --- | --- | --- | --- |
| `#1B1B1B` (`primaryText`) | `#FFFFFF` (`surface`) | **17.22:1** | **PASS (AAA/AA)** — Default body & heading text on cards |
| `#1B1B1B` (`primaryText`) | `#F5F9F5` (`background`) | **16.20:1** | **PASS (AAA/AA)** — Default text on screen background |
| `#616161` (`secondaryText`) | `#FFFFFF` (`surface`) | **6.19:1** | **PASS (AA)** — Secondary labels on cards |
| `#616161` (`secondaryText`) | `#F5F9F5` (`background`) | **5.83:1** | **PASS (AA)** — Captions on screen background |
| `#FFFFFF` (`surface`) | `#2E7D32` (`primaryGreen`) | **5.13:1** | **PASS (AA)** — White labels on primary green buttons |
| `#2E7D32` (`primaryGreen`) | `#FFFFFF` (`surface`) | **5.13:1** | **PASS (AA)** — Outlined green buttons/links on cards |
| `#2E7D32` (`primaryGreen`) | `#F5F9F5` (`background`) | **4.82:1** | **PASS (AA)** — Green headings/links on background |
| `#D32F2F` (`error`) | `#FFFFFF` (`surface`) | **4.98:1** | **PASS (AA)** — Error text/icons on cards |
| `#D32F2F` (`error`) | `#F5F9F5` (`background`) | **4.68:1** | **PASS (AA)** — Error text on background (`#FFFFFF` on `#D32F2F` = **4.98:1 PASS**) |
| `#1B1B1B` (`primaryText`) | `#81C784` (`secondaryGreen`) | **8.56:1** | **PASS (AAA/AA)** — Dark text inside `#81C784` highlight chips |
| `#1B1B1B` (`primaryText`) | `#F9A825` (`warning`) | **8.74:1** | **PASS (AAA/AA)** — Dark text inside `#F9A825` warning banners/badges |
| `#81C784` (`secondaryGreen`) | `#FFFFFF` / `#F5F9F5` | **2.01:1 / 1.89:1** | **FAIL** — Never use `#81C784` for text, icons, or `#FFFFFF` on `#81C784` |
| `#F9A825` (`warning`) | `#FFFFFF` / `#F5F9F5` | **1.97:1 / 1.85:1** | **FAIL** — Never use `#F9A825` for text on light backgrounds or white text on `#F9A825`; pair `#F9A825` fills with `#1B1B1B` text + warning icon |

---

## 7. Typography

- **Font Family:** `Roboto` (Android system default sans-serif fallback).
- **Scale & Hierarchy:**

| Role | Size | Weight | Line Height (Proposed) | Color Token |
| --- | --- | --- | --- | --- |
| **Screen Heading** | `24 sp` | Bold (`700`) | `32 sp` | `#1B1B1B` |
| **Section Heading** | `20 sp` | SemiBold (`600`) | `28 sp` | `#1B1B1B` |
| **Body Text** | `16 sp` | Regular (`400`) | `24 sp` | `#1B1B1B` |
| **Secondary / Caption** | `14 sp` (`TBD`) | Regular (`400`) | `20 sp` | `#616161` |
| **Button Label** | `16 sp` | SemiBold (`600`) | `22 sp` | `#FFFFFF` or `#2E7D32` / `#1B1B1B` |

- **Font Scaling:** Avoid fixed-height text containers so Android OS font scaling (up to `1.3x–1.5x` per `NFR-016`) wraps cleanly without truncation.

---

## 8. Spacing and Layout System

- **Spacing Scale:** `4 dp`, `8 dp`, `12 dp`, `16 dp`, `24 dp`, `32 dp`.
- **Screen Horizontal & Vertical Padding:** `16 dp`.
- **Card & Button Border Radius:** `12 dp`.
- **Minimum Interactive Touch Target:** `48 x 48 dp` (buttons at least `48–56 dp` tall; minimum `8–12 dp` gap between adjacent touch targets).
- **Layout Grid:** Single-column vertical scroll layout with `16 dp` gutters and `12–16 dp` vertical spacing between cards so smaller Android screens (`320–360 dp` width) never require horizontal scrolling.

---

## 9. Reusable UI Components

1. **`PrimaryButton` & `SecondaryButton`:** `>= 48 dp` height, `12 dp` radius, optional leading icon + text label, built-in loading spinner state.
2. **`LeafImageCard`:** Displays captured/selected leaf photo with `12 dp` radius, accessible image description, and fallback placeholder if missing.
3. **`StatusBadge`:** Icon + text pill (e.g., Informational Result, Uncertain/Low Confidence on `#F9A825` with `#1B1B1B`, Error on `#D32F2F` with `#FFFFFF`).
4. **`DisclaimerBanner`:** Persistent non-diagnostic notice (`"Informational screening aid only — not a guaranteed diagnosis"`).
5. **`InfoAccordion` / `GuidanceCard`:** Expandable or stacked `12 dp` surface card for Disease Description, Symptoms, and Verified Management Guidance (`Should Have`).
6. **`InlineErrorBanner` & `ConfirmDialog`:** Reusable recovery prompt (`Retry`, `Choose Another Image`, `Open Settings`) and destructive confirmation modal (e.g., Delete Scan History).
7. **`TopHeaderBar`:** `>= 48 dp` back button (when nested), `24 sp` or `20 sp` screen title, optional About (`i`) icon button.

---

## 10. Screen Inventory

To avoid unnecessary standalone routes, LeafIQ distinguishes **Standalone Application Screens**, **Native Android Interfaces**, and **Reusable UI States / Dialogs**:

| ID | Name | UI Classification | Route / Hosting | MVP Priority (`LIQ-6`) | Related FRs |
| --- | --- | --- | --- | --- | --- |
| `UI-001` | Splash Screen | **Launch / Native Boot State** | Expo `SplashScreen` (no route) | **Must Have** | `FR-015`, `NFR-001` |
| `UI-002` | Home Screen | **Standalone Screen** | `/(tabs)/index` (or `/`) | **Must Have** | `FR-001`, `FR-002`, `FR-015`, `FR-018` |
| `UI-003` | Camera Screen | **Capture Screen or Native Camera** | `/camera` (or native Camera Intent) | **Must Have** | `FR-001`, `FR-018` |
| `UI-004` | Gallery Selection | **Native Android Interface** | System Media Picker (no custom route) | **Must Have** | `FR-002`, `FR-018` |
| `UI-005` | Image Preview Screen | **Standalone Screen** | `/preview` | **Must Have** | `FR-001`–`FR-003`, `FR-015`, `FR-017` |
| `UI-006` | Prediction Loading State | **UI State / Overlay** | Hosted inside `/preview` (no route) | **Must Have** | `FR-005`, `FR-016`, `NFR-002` |
| `UI-007` | Prediction Results Screen | **Standalone Screen** | `/result` | **Must Have** | `FR-005`–`FR-012` |
| `UI-008` | Disease Details Screen | **Standalone Screen** | `/disease/[id]` | **Must Have** (`FR-010`) / **Should Have** (`FR-011`) | `FR-010`, `FR-011` |
| `UI-009` | Uncertain Prediction State | **Conditional UI State** | Hosted inside `/result` (no separate route) | **Must Have** | `FR-009`, `FR-008` |
| `UI-010` | Error State / Dialog | **Reusable UI State / Modal** | Inline across `/preview`, `/result`, `/history` | **Must Have** | `FR-016`, `FR-017`, `FR-018` |
| `UI-011` | Scan History Screen | **Optional Standalone Screen** | `/(tabs)/history` (hidden if excluded) | **Should Have** | `FR-012`–`FR-014`, `FR-015` |
| `UI-012` | History Details Screen | **Optional Standalone Screen** | `/history/[id]` (hidden if excluded) | **Should Have** | `FR-013`, `FR-014`, `FR-010`, `FR-011` |
| `UI-013` | Settings Screen | **Optional Standalone Screen** | `/(tabs)/settings` (hidden if excluded) | **Should Have** (`FR-019`) / **Could Have** (`FR-020`) | `FR-019`, `FR-020` |
| `UI-014` | About LeafIQ Screen | **Standalone Info Screen** | `/about` | **Must Have** (Supporting Info) | `FR-008`, `FR-015`, `NFR-006` |

---

## 11. Screen Wireframes

> **Note:** All example disease labels, confidence percentages, descriptions, symptoms, and guidance text shown in ASCII wireframes below are **explicitly marked placeholders** (`[Placeholder: ...]`), not real disease classes or validated outputs.

---

### UI-001: Splash Screen
- **Unique Screen ID:** `UI-001`
- **Screen Name:** Splash Screen (Native App Launch State)
- **Purpose:** Display LeafIQ branding briefly while Expo/React Native initializes and loads local preferences (`NFR-001`).
- **MVP Priority:** Must Have
- **Entry Conditions:** User taps the LeafIQ icon on the Android launcher.
- **UI Components:** Centered LeafIQ emblem, app name (`24 sp`), tagline (`"Paddy Leaf Screening Aid"`).
- **Screen Layout:**
```text
+--------------------------------------+
|                                      |
|                                      |
|             [ LeafIQ Logo ]          |
|                 LeafIQ               |
|      Paddy Leaf Disease Screening    |
|                                      |
|         ( ) Initializing...          |
|                                      |
+--------------------------------------+
```
- **User Actions:** None (automatic transition).
- **Navigation Destinations:** Home Screen (`UI-002`).
- **Data Requirements:** Optional `AsyncStorage` preference preload (`FR-019`) if enabled.
- **Loading States:** Native splash remains visible until root layout mounts (`<= 3s` proposed cold-start target, `NFR-001`).
- **Empty States:** N/A.
- **Error States:** Storage preload failure falls back silently to safe default preferences (`NFR-009`).
- **Accessibility Requirements:** Respects system screen density; avoids flashing animations.
- **Related FR / NFR IDs:** `FR-015`, `NFR-001`, `NFR-009`
- **Testable Acceptance Criteria:**
  1. App cold-launches directly into Home (`UI-002`) without login or onboarding screens.
  2. Splash dismisses cleanly once the root Expo Router shell is ready.

---

### UI-002: Home Screen
- **Unique Screen ID:** `UI-002`
- **Screen Name:** Home Screen
- **Purpose:** Serve as the primary entry point for capturing or selecting a paddy leaf photo with minimal taps.
- **MVP Priority:** Must Have
- **Entry Conditions:** App finishes launch (`UI-001`) or user taps "Home" / "Scan Another Leaf".
- **UI Components:** Top header with Info (`UI-014`) button, concise instruction card (`"Take or upload a clear single-leaf photo"`), `PrimaryButton` ("Capture Leaf Photo"), `SecondaryButton` ("Upload from Gallery"), informational disclaimer footer, optional bottom tabs (`History`, `Settings` **only if Should Have features are enabled**).
- **Screen Layout:**
```text
+--------------------------------------+
|  LeafIQ                         (i)  |  <- Header (i -> UI-014)
+--------------------------------------+
|  [Surface Card - 12dp radius]        |
|  Identify Paddy Leaf Symptoms        |  <- 20sp Section Heading
|  Take a clear photo of one leaf in   |  <- 16sp Body
|  good daylight on a plain background.|
|                                      |
|  +--------------------------------+  |
|  | [Cam Icon] Capture Leaf Photo  |  |  <- #2E7D32, >=48dp tall
|  +--------------------------------+  |
|                                      |
|  +--------------------------------+  |
|  | [Img Icon] Upload from Gallery |  |  <- Outlined #2E7D32, >=48dp
|  +--------------------------------+  |
|                                      |
|  [Info Icon] Results are screening   |
|  aids only, not guaranteed diagnoses.|
+--------------------------------------+
|  [Scan]*   [History**]  [Settings**] |  <- **Shown ONLY if enabled
+--------------------------------------+
```
- **User Actions:** Tap "Capture Leaf Photo", tap "Upload from Gallery", tap `(i)` About icon, or switch enabled bottom tabs.
- **Navigation Destinations:** `UI-003` (Camera), `UI-004` (Native Gallery Picker), `UI-014` (About), optional `UI-011` (History) / `UI-013` (Settings).
- **Data Requirements:** None required before user action.
- **Loading States:** Brief button press feedback while checking runtime permissions (`FR-018`).
- **Empty States:** N/A (action-focused home).
- **Error States:** Permission rationale/Settings prompt (`UI-010`) if camera or gallery permission is denied (`FR-018`).
- **Accessibility Requirements:** All buttons `>= 48 x 48 dp`; explicit `accessibilityLabel` on `(i)` icon and CTAs; `#FFFFFF` on `#2E7D32` (`5.13:1`).
- **Related FR / NFR IDs:** `FR-001`, `FR-002`, `FR-015`, `FR-018`, `NFR-015`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Camera and Gallery buttons are immediately visible without scrolling on a `360 x 640 dp` Android screen.
  2. Tapping `(i)` opens `UI-014`.
  3. Disabled/excluded **Should Have** tabs do not render in the tab bar.

---

### UI-003: Camera Screen
- **Unique Screen ID:** `UI-003`
- **Screen Name:** Camera Screen (In-App Camera View or Native Android Camera Intent)
- **Purpose:** Capture a focused paddy leaf photo using the Android device camera (`FR-001`).
- **MVP Priority:** Must Have
- **Entry Conditions:** User taps "Capture Leaf Photo" on `UI-002` and camera permission is granted (`FR-018`).
- **UI Components:** Fullscreen camera viewfinder (or native Android camera UI), leaf framing hint banner, Capture Shutter button (`>= 64 x 64 dp`), Cancel/Back button (`>= 48 x 48 dp`), optional Flash toggle (`TBD`).
- **Screen Layout:**
```text
+--------------------------------------+
|  [X] Close               [Flash TBD] |  <- >=48dp touch targets
|                                      |
|      +------------------------+      |
|      |  Center one paddy leaf |      |
|      |    inside the frame    |      |
|      +------------------------+      |
|                                      |
|            ( [O] Capture )           |  <- >=64dp shutter button
+--------------------------------------+
```
- **User Actions:** Frame leaf and tap Capture; tap Flash (`TBD`); tap Close/Back to cancel.
- **Navigation Destinations:** `UI-005` (Image Preview on capture) or back to `UI-002` (on cancel).
- **Data Requirements:** Temporary local image URI + file metadata (size, MIME type).
- **Loading States:** Camera sensor warm-up indicator until preview stream is ready.
- **Empty States:** N/A.
- **Error States:** Camera hardware unavailable or capture failure triggers `UI-010` inline/dialog error with option to use Gallery (`UI-004`).
- **Accessibility Requirements:** High-contrast translucent control bar, `accessibilityLabel="Take paddy leaf photo"`, `accessibilityLabel="Close camera"`.
- **Related FR / NFR IDs:** `FR-001`, `FR-015`, `FR-018`, `NFR-014`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Canceling capture returns cleanly to `UI-002` with zero orphaned records.
  2. Capturing a photo passes its local URI to `UI-005`.

---

### UI-004: Gallery Selection
- **Unique Screen ID:** `UI-004`
- **Screen Name:** Gallery Selection (Native Android Media Picker Interface)
- **Purpose:** Allow users to choose an existing paddy leaf photo from Android device storage without building a custom file browser (`FR-002`).
- **MVP Priority:** Must Have
- **Entry Conditions:** User taps "Upload from Gallery" on `UI-002` (or "Choose Another Image" on `UI-005`/`UI-010`) and media permission (where required by Android OS version) is granted (`FR-018`).
- **UI Components:** Native Android Photo Picker / Media Library sheet filtered to images (`image/*`).
- **Screen Layout:**
```text
+--------------------------------------+
| [Native Android Photo Picker Sheet]  |
|  Photos                    [Cancel]  |
|  +--------+  +--------+  +--------+  |
|  | img 1  |  | img 2  |  | img 3  |  |
|  +--------+  +--------+  +--------+  |
|  +--------+  +--------+  +--------+  |
|  | img 4  |  | img 5  |  | img 6  |  |
|  +--------+  +--------+  +--------+  |
+--------------------------------------+
```
- **User Actions:** Tap an image to select it, or cancel/press Back.
- **Navigation Destinations:** `UI-005` (Image Preview on selection) or remains on caller screen (`UI-002`/`UI-005`) on cancellation.
- **Data Requirements:** Selected image URI, filename, MIME type, and file size.
- **Loading States:** Handled by Android OS picker while loading thumbnails.
- **Empty States:** Handled by Android OS picker if device gallery has no photos.
- **Error States:** Denied permission triggers `UI-010` rationale/Settings prompt (`FR-018`); unsupported file format/size triggers validation error in `UI-005`/`UI-010` (`FR-003`, `FR-017`).
- **Accessibility Requirements:** Relies on native Android accessible picker; caller screen preserves focus on return.
- **Related FR / NFR IDs:** `FR-002`, `FR-003`, `FR-017`, `FR-018`, `NFR-014`
- **Testable Acceptance Criteria:**
  1. Gallery picker filters to image files only.
  2. Canceling selection returns to the previous screen with no error alert (`Flow 12`).

---

### UI-005: Image Preview Screen
- **Unique Screen ID:** `UI-005`
- **Screen Name:** Image Preview Screen
- **Purpose:** Let the user inspect the captured/selected leaf photo, run client format/size validation (`FR-003`), retake/reselect if blurry, and submit to the local FastAPI backend (`FR-005`).
- **MVP Priority:** Must Have
- **Entry Conditions:** Valid photo URI returned from `UI-003` or `UI-004`.
- **UI Components:** Top header with Back, `LeafImageCard` preview, inline validation status chip (`Format & Size Validated` or validation error), `PrimaryButton` ("Analyze Leaf"), `SecondaryButton` ("Retake / Choose Another").
- **Screen Layout:**
```text
+--------------------------------------+
|  [<-] Preview Leaf Photo             |
+--------------------------------------+
|  +--------------------------------+  |
|  |                                |  |
|  |    [ Selected Leaf Image ]     |  |
|  |                                |  |
|  +--------------------------------+  |
|                                      |
|  Check leaf clarity before analysis: |
|  - Leaf is in focus & well lit       |
|                                      |
|  +--------------------------------+  |
|  | [Search Icon] Analyze Leaf     |  |  <- #2E7D32, >=48dp
|  +--------------------------------+  |
|  +--------------------------------+  |
|  | [Refresh Icon] Retake / Change |  |  <- Outlined, >=48dp
|  +--------------------------------+  |
+--------------------------------------+
```
- **User Actions:** Tap "Analyze Leaf", tap "Retake / Change" (opens `UI-003` or `UI-004`), or press Back.
- **Navigation Destinations:** Transitions in-place to `UI-006` loading state on submit, then `UI-007` (Results) or `UI-010` (Error state).
- **Data Requirements:** Local image URI, file size, MIME type, source (`camera` | `gallery`).
- **Loading States:** Transitions to `UI-006` overlay/inline progress state during `POST /api/v1/predict`.
- **Empty States:** N/A (redirects to `UI-002` if navigated without an image).
- **Error States:** Pre-upload invalid format/oversized image (`FR-003`, `FR-017`) disables "Analyze Leaf" and displays `UI-010` inline error banner with "Choose Another Photo".
- **Accessibility Requirements:** Preview image includes `accessibilityLabel="Selected paddy leaf photo preview"`; both buttons `>= 48 dp`.
- **Related FR / NFR IDs:** `FR-001`–`FR-005`, `FR-015`–`FR-017`, `NFR-003`, `NFR-015`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Invalid file format/size is caught before upload with a clear message and "Retake / Change" action.
  2. Tapping "Retake / Change" discards the pending preview cleanly.

---

### UI-006: Prediction Loading State
- **Unique Screen ID:** `UI-006`
- **Screen Name:** Prediction Loading State (UI State within `/preview`, Not a Standalone Route)
- **Purpose:** Provide clear, non-blocking visual feedback while the image is uploaded and analyzed by the local FastAPI backend (`NFR-002`).
- **MVP Priority:** Must Have
- **Entry Conditions:** User taps "Analyze Leaf" on `UI-005` with a valid image.
- **UI Components:** Dimmed leaf preview thumbnail, `ActivityIndicator` (`#2E7D32`), plain-language status text (`"Analyzing leaf image..."`, `"Connecting to local analysis service..."`), optional "Cancel Request" button (`>= 48 dp`).
- **Screen Layout:**
```text
+--------------------------------------+
|       Analyzing Leaf Photo           |
+--------------------------------------+
|  +--------------------------------+  |
|  |   [ Dimmed Leaf Thumbnail ]    |  |
|  +--------------------------------+  |
|                                      |
|           ( * ) Loading...           |
|                                      |
|     Analyzing leaf image with        |
|     local LeafIQ service.            |
|     Please wait a moment.            |
|                                      |
|  +--------------------------------+  |
|  |         Cancel Analysis        |  |  <- >=48dp, returns to UI-005
|  +--------------------------------+  |
+--------------------------------------+
```
- **User Actions:** Wait for response or tap "Cancel Analysis".
- **Navigation Destinations:** Automatically navigates to `UI-007` (Results, including `UI-009` if uncertain) on `200 OK`; transitions to `UI-010` (Error) on failure/timeout; returns to `UI-005` if canceled.
- **Data Requirements:** Active `AbortController` / request handle tied to `POST /api/v1/predict`.
- **Loading States:** Active state itself (disables duplicate submissions).
- **Empty States:** N/A.
- **Error States:** Request timeout (`TBD` seconds, `NFR-008`) or network failure stops spinner and renders `UI-010` while keeping the image URI intact.
- **Accessibility Requirements:** `accessibilityLiveRegion="polite"` announces `"Analyzing leaf image"` to TalkBack.
- **Related FR / NFR IDs:** `FR-005`, `FR-016`, `FR-017`, `NFR-002`, `NFR-007`, `NFR-008`
- **Testable Acceptance Criteria:**
  1. Tapping "Analyze Leaf" immediately shows the loading state and prevents duplicate POST requests.
  2. Canceling or timing out terminates the loading indicator cleanly without crashing.

---

### UI-007: Prediction Results Screen
- **Unique Screen ID:** `UI-007`
- **Screen Name:** Prediction Results Screen
- **Purpose:** Present the informational paddy leaf prediction (or healthy leaf status if supported by the model), confidence score with non-diagnostic framing, symptom summary, optional verified guidance (`Should Have`), and next actions (`FR-006`–`FR-012`).
- **MVP Priority:** Must Have (`FR-006`–`FR-010`); Verified Guidance (`FR-011`) and Save to History (`FR-012`) are **Should Have** hooks.
- **Entry Conditions:** `POST /api/v1/predict` returns `200 OK` with `is_uncertain == false` (if `is_uncertain == true`, renders `UI-009` state on this screen).
- **UI Components:** Top header with Back/Home, `LeafImageCard` thumbnail, `StatusBadge` (`"Informational Result"` or `"Healthy Leaf"` if supported), Predicted Name (`24 sp`), Confidence bar/label with non-diagnostic subtitle, `DisclaimerBanner`, Disease Description & Symptoms preview card + "View Full Disease Info" button (`UI-008`), optional Verified Management Guidance summary (`Should Have`), optional Save/Saved indicator (`Should Have`), `PrimaryButton` ("Scan Another Leaf").
- **Screen Layout:**
```text
+--------------------------------------+
|  [<-] Analysis Result        [Home]  |
+--------------------------------------+
|  [ Leaf Thumbnail ]                  |
|  [Info Icon] Informational Result    |  <- #81C784 fill + #1B1B1B text
|                                      |
|  [Placeholder: Disease Name (TBD)]   |  <- 24sp Heading
|  Model Confidence: [Placeholder: XX%]|  <- 16sp Body
|  (Not a guaranteed diagnosis)        |  <- 14sp #616161
|                                      |
|  +--------------------------------+  |
|  | Description & Symptoms         |  |  <- 20sp Section Heading
|  | [Placeholder: Short overview   |  |
|  |  and visual symptoms (TBD)...] |  |
|  | [View Full Details ->]         |  |  <- Opens UI-008 (>=48dp)
|  +--------------------------------+  |
|                                      |
|  +--------------------------------+  |  <- Optional Should Have (FR-011)
|  | Verified Management Guidance   |  |     Omitted if not included/curated
|  | [Placeholder: Verified tips]   |  |
|  +--------------------------------+  |
|                                      |
|  [!] Screening aid only. Confirm     |
|      with local agricultural expert. |
|                                      |
|  +--------------------------------+  |
|  |      Scan Another Leaf         |  |  <- #2E7D32, >=48dp
|  +--------------------------------+  |
+--------------------------------------+
```
- **User Actions:** Tap "View Full Details", tap "Scan Another Leaf", tap Home, or (if manual save preference is set, `Should Have`) tap "Save Result".
- **Navigation Destinations:** `UI-008` (Disease Details), `UI-002` (Home).
- **Data Requirements:** Prediction JSON (`class_id`, `display_name`, `is_healthy`, `confidence`, `is_uncertain`, `model.version`, `disclaimer`), local image URI, and bundled/fetched disease reference entry (`FR-010`, `FR-011`).
- **Loading States:** N/A (data arrives before navigation; optional `AsyncStorage` save shows subtle `"Saved locally"` badge).
- **Empty States:** If metadata for a class ID is missing, renders safe fallback text (`"Reference details unavailable"`) without crashing.
- **Error States:** `AsyncStorage` save failure shows non-blocking `UI-010` notice while keeping the prediction visible (`NFR-009`).
- **Accessibility Requirements:** Confidence text paired with non-diagnostic copy; status badge uses icon + `#1B1B1B` text on `#81C784` (`8.56:1`); logical top-to-bottom TalkBack order.
- **Related FR / NFR IDs:** `FR-005`–`FR-012`, `FR-015`, `NFR-006`, `NFR-009`, `NFR-015`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Displays predicted name, confidence score (when meaningful), non-diagnostic disclaimer, description/symptoms, and "Scan Another Leaf".
  2. Never presents model confidence as guaranteed accuracy.
  3. Healthy leaf status renders only when `is_healthy == true` is returned by a validated model supporting that class (`FR-006`).

---

### UI-008: Disease Details Screen
- **Unique Screen ID:** `UI-008`
- **Screen Name:** Disease Details Screen
- **Purpose:** Display comprehensive, farmer-friendly disease descriptions, visual symptoms (`FR-010`), and verified management guidance (`FR-011`, **Should Have**) for manual verification.
- **MVP Priority:** Must Have (`FR-010` description/symptoms); Verified Management Guidance (`FR-011`) is **Should Have**.
- **Entry Conditions:** User taps "View Full Details" on `UI-007` (or opens a saved scan's disease reference from `UI-012`).
- **UI Components:** Top header with Back, Condition Title (`24 sp`), Overview card, Bulleted Visual Symptoms card, optional Verified Management Guidance card (`Should Have`), Agricultural Specialist Consultation Banner.
- **Screen Layout:**
```text
+--------------------------------------+
|  [<-] Disease Information            |
+--------------------------------------+
|  [Placeholder: Disease Name (TBD)]   |  <- 24sp Heading
|                                      |
|  About This Condition                |  <- 20sp Section
|  [Placeholder: Plain-language        |
|   description (TBD).]                |
|                                      |
|  Common Leaf Symptoms                |  <- 20sp Section
|  - [Placeholder: Symptom 1 (TBD)]    |
|  - [Placeholder: Symptom 2 (TBD)]    |
|                                      |
|  Verified Guidance (If Included)     |  <- Should Have (FR-011)
|  - [Placeholder: Verified practice]  |
|  - Source: [Placeholder: Ref (TBD)]  |
|                                      |
|  [!] Consult local agriculture       |
|      officer before chemical use.    |
+--------------------------------------+
```
- **User Actions:** Scroll content, tap Back.
- **Navigation Destinations:** Returns to `UI-007` or `UI-012`.
- **Data Requirements:** `diseaseCatalog` entry matched by `class_id` (or `GET /api/v1/diseases/{id}` if optional endpoint is used).
- **Loading States:** Instant from local bundle (or brief skeleton/spinner if fetched remotely).
- **Empty States:** Fallback notice if guidance/description for a class is not yet curated.
- **Error States:** Inline retry if optional remote lookup fails, falling back to bundled data.
- **Accessibility Requirements:** Bulleted list uses semantic text blocks; `16 sp` body text with `>= 16.2:1` contrast; full font-scale wrapping.
- **Related FR / NFR IDs:** `FR-010`, `FR-011`, `FR-015`, `NFR-015`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Displays description and visual symptoms for the selected condition without jargon.
  2. Verified guidance (`FR-011`) includes an explicit consultation disclaimer when displayed.

---

### UI-009: Uncertain Prediction State
- **Unique Screen ID:** `UI-009`
- **Screen Name:** Uncertain Prediction State (Conditional UI State within `/result`, Not a Separate Route)
- **Purpose:** Warn the farmer clearly when the model returns a low-confidence or ambiguous prediction (`is_uncertain == true`), suppressing assertive disease claims and guiding photo recapture (`FR-009`).
- **MVP Priority:** Must Have
- **Entry Conditions:** `POST /api/v1/predict` returns `is_uncertain == true` (`confidence < TBD threshold`).
- **UI Components:** `LeafImageCard`, Warning `StatusBadge` (`#F9A825` fill + `#1B1B1B` text + `[!]` icon: `"Uncertain Result — Low Confidence"`), plain explanation, Recapture Checklist card, `PrimaryButton` ("Retake / Choose Another Photo"), `SecondaryButton` ("Return Home").
- **Screen Layout:**
```text
+--------------------------------------+
|  [<-] Analysis Result        [Home]  |
+--------------------------------------+
|  [ Leaf Thumbnail ]                  |
|                                      |
|  +--------------------------------+  |
|  | [!] UNCERTAIN RESULT           |  |  <- #F9A825 fill + #1B1B1B text
|  |     Low Confidence Prediction  |  |     (8.74:1 contrast)
|  +--------------------------------+  |
|                                      |
|  LeafIQ is not confident enough to   |
|  identify a condition from this      |
|  photo. This may happen if the leaf  |
|  is blurry, poorly lit, or shows an  |
|  unsupported condition.              |
|                                      |
|  Tips for a Better Photo:            |
|  - Focus closely on a single leaf    |
|  - Use bright natural daylight       |
|  - Avoid busy backgrounds            |
|                                      |
|  +--------------------------------+  |
|  | [Cam] Retake / Choose Another  |  |  <- #2E7D32, >=48dp
|  +--------------------------------+  |
|  +--------------------------------+  |
|  |          Back to Home          |  |  <- >=48dp
|  +--------------------------------+  |
+--------------------------------------+
```
- **User Actions:** Tap "Retake / Choose Another", tap "Back to Home".
- **Navigation Destinations:** `UI-002` (Home) or `UI-003`/`UI-004` (Retake/Reselect).
- **Data Requirements:** `prediction.is_uncertain == true` (numeric confidence optionally shown with low-confidence context or omitted per `TBD` policy, never as diagnostic certainty).
- **Loading States:** N/A.
- **Empty States:** N/A.
- **Error States:** N/A (this state handles model uncertainty safely).
- **Accessibility Requirements:** Uses `#1B1B1B` on `#F9A825` (`8.74:1`) + `[!]` icon + `"UNCERTAIN RESULT"` heading—never relying on yellow color alone.
- **Related FR / NFR IDs:** `FR-008`, `FR-009`, `FR-015`, `NFR-006`, `NFR-015`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. When `is_uncertain == true`, no definitive disease diagnosis or treatment instructions are shown.
  2. Displays retake tips and an agricultural specialist consultation reminder.

---

### UI-010: Error State / Dialog
- **Unique Screen ID:** `UI-010`
- **Screen Name:** Error State / Reusable Error Dialog (UI State, Not a Standalone Route)
- **Purpose:** Handle backend connectivity failures (`FR-016`), prediction/invalid-image errors (`FR-017`), and camera/gallery permission denials (`FR-018`) gracefully with actionable recovery buttons.
- **MVP Priority:** Must Have
- **Entry Conditions:** Client validation failure (`FR-003`), backend unreachable/timeout (`FR-016`), `4xx`/`5xx` API error (`FR-017`), or denied OS permission (`FR-018`).
- **UI Components:** Error icon + `#D32F2F` bordered Surface card (or `#D32F2F` badge with `#FFFFFF` text), plain-language error title (`20 sp`), actionable explanation (`16 sp`), context-appropriate buttons (`Retry`, `Choose Another Image`, `Open Android Settings`, `Dismiss`).
- **Screen Layout:**
```text
+--------------------------------------+
|  [Surface Card - #D32F2F border]     |
|  +--------------------------------+  |
|  | [X] Error Title (Plain Text)   |  |  <- #D32F2F on #FFFFFF (4.98:1)
|  +--------------------------------+  |
|  Examples by Scenario:               |
|  - Connectivity: "Cannot reach the   |
|    local LeafIQ analysis service."   |
|  - Invalid Image: "Unsupported file  |
|    format or file is too large."     |
|  - Permission: "Camera permission is |
|    needed to take leaf photos."      |
|                                      |
|  +--------------------------------+  |
|  | [Retry / Open Settings / Pick] |  |  <- >=48dp primary recovery CTA
|  +--------------------------------+  |
|  +--------------------------------+  |
|  |         Cancel / Home          |  |  <- >=48dp secondary action
|  +--------------------------------+  |
+--------------------------------------+
```
- **User Actions:** Tap Retry (re-submits retained image on connectivity/timeout error), tap Choose Another Image, tap Open Android Settings (on permanent permission denial), or Dismiss/Go Home.
- **Navigation Destinations:** Retries current request (`UI-006`), opens Android App Settings, opens `UI-004`, or returns to `UI-002`.
- **Data Requirements:** Normalized client error type (`NETWORK_UNREACHABLE`, `TIMEOUT`, `INVALID_IMAGE`, `SERVER_ERROR`, `PERMISSION_DENIED`)—never raw stack traces.
- **Loading States:** Retry triggers `UI-006` loading state.
- **Empty States:** N/A.
- **Error States:** Self-contained error presentation.
- **Accessibility Requirements:** `#D32F2F` on `#FFFFFF` (`4.98:1`) + `[X]` icon + explicit text title; `accessibilityLiveRegion="assertive"` for dynamic inline errors.
- **Related FR / NFR IDs:** `FR-003`, `FR-016`, `FR-017`, `FR-018`, `NFR-007`, `NFR-008`, `NFR-015`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Backend offline/timeout errors retain the user's selected image and allow one-tap Retry.
  2. Permanent permission denial offers a working button to open Android App Settings.
  3. Zero technical stack traces or raw HTTP status codes are exposed as primary error copy.

---

### UI-011: Scan History Screen
- **Unique Screen ID:** `UI-011`
- **Screen Name:** Scan History Screen
- **Purpose:** Allow farmers and advisors to browse previously saved local scan results (`FR-013`) and delete entries (`FR-014`).
- **MVP Priority:** **Should Have** (Hidden from navigation if excluded from an initial Must-Have build).
- **Entry Conditions:** User taps the History tab (when enabled).
- **UI Components:** Top header (`"Scan History"`), scrollable list of scan summary cards (thumbnail or fallback icon, predicted label or `"Uncertain"`, confidence badge, date/time, delete icon button `>= 48 x 48 dp`), Empty-State card, Delete Confirmation modal (`ConfirmDialog`).
- **Screen Layout:**
```text
+--------------------------------------+
|  Scan History                        |
+--------------------------------------+
|  +--------------------------------+  |
|  | [Thumb] [Placeholder: Name]    |  |
|  |         [XX%] | Dec 05, 2026   |  |  <- Tap card -> UI-012
|  |                        [Trash] |  |  <- >=48x48dp delete button
|  +--------------------------------+  |
|  +--------------------------------+  |
|  | [Thumb] [!] Uncertain Result   |  |
|  |         Dec 04, 2026   [Trash] |  |
|  +--------------------------------+  |
+--------------------------------------+
|  [Scan]    [History]*    [Settings]  |
+--------------------------------------+
```
- **User Actions:** Tap a history card to view details, tap `[Trash]` delete icon -> confirm/cancel in modal dialog.
- **Navigation Destinations:** `UI-012` (History Details), or back to Scan/Settings tabs.
- **Data Requirements:** Array of scan metadata records read from `AsyncStorage` (`FR-012`, `FR-013`).
- **Loading States:** Brief list loading indicator on initial `AsyncStorage` read.
- **Empty States:** Centered illustration/icon + `"No saved scans yet"` + `PrimaryButton` ("Scan a Leaf" -> `UI-002`).
- **Error States:** Corrupted storage entry skipped/recovered gracefully (`NFR-009`); missing local image file shows safe placeholder thumbnail.
- **Accessibility Requirements:** Each list row and `[Trash]` button has distinct `>= 48 x 48 dp` hit area and clear `accessibilityLabel` (e.g., `"Delete scan from Dec 05"`).
- **Related FR / NFR IDs:** `FR-012`, `FR-013`, `FR-014`, `FR-015`, `NFR-009`, `NFR-013`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Empty history renders an informative empty state with a shortcut to Home/Scan.
  2. Tapping Delete opens a confirmation dialog before removing data from `AsyncStorage`.

---

### UI-012: History Details Screen
- **Unique Screen ID:** `UI-012`
- **Screen Name:** History Details Screen
- **Purpose:** Display full saved scan details, timestamp, non-diagnostic framing, and disease/guidance info (`FR-013`), with an option to delete the record (`FR-014`).
- **MVP Priority:** **Should Have** (Only reachable when Scan History `UI-011` is enabled).
- **Entry Conditions:** User taps a scan entry in `UI-011`.
- **UI Components:** Top header with Back + Delete icon (`>= 48 dp`), `LeafImageCard` (with missing-file fallback), Timestamp, Predicted label / Uncertain badge, Confidence & Disclaimer, Description/Symptoms + optional Guidance (`UI-008` link), Delete Confirmation modal.
- **Screen Layout:**
```text
+--------------------------------------+
|  [<-] Saved Scan            [Trash]  |  <- >=48dp Back & Delete
+--------------------------------------+
|  Scanned: Dec 05, 2026               |  <- 14sp #616161
|  [ Saved Leaf Image / Placeholder ]  |
|                                      |
|  [Placeholder: Disease Name (TBD)]   |  <- 24sp
|  Model Confidence: [Placeholder: XX%]|
|  (Not a guaranteed diagnosis)        |
|                                      |
|  +--------------------------------+  |
|  | View Disease Info & Guidance   |  |  <- Opens UI-008
|  +--------------------------------+  |
|  [!] Informational record only.      |
+--------------------------------------+
```
- **User Actions:** Inspect saved scan, open `UI-008` Disease Details, tap `[Trash]` to delete with confirmation, or navigate Back.
- **Navigation Destinations:** `UI-008` (Disease Details) or back to `UI-011` (after Back or confirmed deletion).
- **Data Requirements:** Single scan record loaded by `id` from `AsyncStorage` + matching `diseaseCatalog` metadata.
- **Loading States:** Brief state while reading record by ID.
- **Empty States:** `"Scan record not found"` fallback with `"Back to History"` button if deleted/missing.
- **Error States:** Storage read/delete error shows `UI-010` notice without crashing.
- **Accessibility Requirements:** Missing thumbnail fallback includes `accessibilityLabel="Saved leaf image unavailable"`; header delete button `>= 48 x 48 dp`.
- **Related FR / NFR IDs:** `FR-010`, `FR-011`, `FR-013`, `FR-014`, `FR-015`, `NFR-009`, `NFR-013`
- **Testable Acceptance Criteria:**
  1. Displays saved prediction details offline without requiring backend connectivity.
  2. Missing local image file renders a placeholder without crashing the screen.

---

### UI-013: Settings Screen
- **Unique Screen ID:** `UI-013`
- **Screen Name:** Settings Screen (Preferences)
- **Purpose:** Allow users/testers to configure supported local preferences stored in `AsyncStorage` (`FR-019`), such as local backend server URL (critical for LAN/ADB testing per `LIQ-7`), scan auto-save toggle (`Should Have`), optional Telugu language selector (`Could Have`, `FR-020`), and link to About LeafIQ (`UI-014`).
- **MVP Priority:** **Should Have** (`FR-019`); Telugu selector is **Could Have** (`FR-020`, shown **only** when Telugu translations are implemented).
- **Entry Conditions:** User taps Settings tab or Settings gear icon (when enabled).
- **UI Components:** Top header (`"Settings"`), Local Backend URL input + "Test Connection" button (`GET /health`), Auto-save History switch (only if `FR-012` enabled), Language selector (only if `FR-020` Telugu enabled), "About LeafIQ" row (`UI-014`).
- **Screen Layout:**
```text
+--------------------------------------+
|  Settings                            |
+--------------------------------------+
|  Local Analysis Server               |  <- 20sp Section
|  Backend URL:                        |
|  [ http://10.0.2.2:8000          ]   |  <- Configurable (FR-019)
|  +--------------------------------+  |
|  |    Test Server Connection      |  |  <- Calls GET /health (>=48dp)
|  +--------------------------------+  |
|                                      |
|  Preferences (If Enabled)            |
|  Auto-save scan results       [ON]   |  <- Only if FR-012 enabled
|  Language (If Telugu Ready) [English]|  <- Only if FR-020 enabled
|                                      |
|  +--------------------------------+  |
|  | About LeafIQ & Limitations [>] |  |  <- Opens UI-014 (>=48dp)
|  +--------------------------------+  |
+--------------------------------------+
```
- **User Actions:** Edit and save backend URL, tap "Test Server Connection", toggle auto-save, open About LeafIQ (`UI-014`).
- **Navigation Destinations:** `UI-014` (About LeafIQ), tab switch to `UI-002` / `UI-011`.
- **Data Requirements:** `preferencesService` JSON in `AsyncStorage`.
- **Loading States:** Inline spinner on "Test Server Connection" (`GET /health`).
- **Empty States:** Default backend URL and settings pre-populated on first launch (`FR-019`).
- **Error States:** Malformed URL shows inline `#D32F2F` validation message; failed `/health` check shows clear connectivity status (`FR-016`).
- **Accessibility Requirements:** Every toggle and row is `>= 48 dp` tall with clear labels; no disabled "Coming Soon" placeholder toggles for unbuilt features.
- **Related FR / NFR IDs:** `FR-015`, `FR-016`, `FR-019`, `FR-020`, `NFR-009`, `NFR-011`, `NFR-016`
- **Testable Acceptance Criteria:**
  1. Valid preference updates persist in `AsyncStorage` across restarts.
  2. Invalid backend URL format is rejected with clear inline feedback.
  3. Unimplemented **Could Have** toggles (e.g., Dark Mode or unbuilt Telugu) are not exposed as non-functional UI controls.

---

### UI-014: About LeafIQ Screen
- **Unique Screen ID:** `UI-014`
- **Screen Name:** About LeafIQ Screen
- **Purpose:** Communicate LeafIQ's purpose, informational (non-diagnostic) limitations, AI uncertainty boundaries (`NFR-006`), local-backend network requirement, and app/model version metadata.
- **MVP Priority:** Must Have (Supporting Info — accessible from `UI-002` header `(i)` and `UI-013` Settings).
- **Entry Conditions:** User taps `(i)` on `UI-002` or "About LeafIQ" on `UI-013`.
- **UI Components:** Top header with Back, App Purpose card, Important Limitations & Non-Diagnostic Notice card, Model & Connectivity Info card (`model.version` / `TBD`, requires local backend connection).
- **Screen Layout:**
```text
+--------------------------------------+
|  [<-] About LeafIQ                   |
+--------------------------------------+
|  LeafIQ (MVP)                        |  <- 24sp Heading
|  AI-assisted paddy leaf screening    |
|  tool for farmers.                   |
|                                      |
|  Important Limitations               |  <- 20sp Section
|  - Informational assistance only;    |
|    not a guaranteed diagnosis.       |
|  - Limited to supported paddy leaf   |
|    conditions in the trained model.  |
|  - Requires connection to the local  |
|    LeafIQ analysis service.          |
|                                      |
|  Version Info                        |
|  App Version: [Placeholder: v0.x]    |
|  Model Version: [Placeholder: TBD]   |
+--------------------------------------+
```
- **User Actions:** Scroll informational sections, tap Back.
- **Navigation Destinations:** Returns to caller (`UI-002` or `UI-013`).
- **Data Requirements:** Static app metadata + optional `GET /api/v1/model/info` or cached `model.version` (`TBD`).
- **Loading States:** Static content renders immediately.
- **Empty States:** Displays `"Model version unavailable (offline)"` if backend has not been queried yet.
- **Error States:** Optional `/model/info` fetch failure never breaks the screen.
- **Accessibility Requirements:** Logical heading hierarchy (`24 sp` -> `20 sp` -> `16 sp`), `>= 48 dp` Back button.
- **Related FR / NFR IDs:** `FR-008`, `FR-015`, `NFR-006`, `NFR-015`, `NFR-024`
- **Testable Acceptance Criteria:**
  1. Explicitly states that results are informational aids, not guaranteed diagnoses.
  2. Explicitly notes that predictions require local backend connectivity and are limited to supported classes.

---

## 12. Navigation Architecture

Consistent with `SYSTEM_ARCHITECTURE.md` (`LIQ-7`), LeafIQ uses **Expo Router** (file-based stack + conditional tabs):

```text
Root Stack (_layout.tsx - SafeAreaProvider + ErrorBoundary)
├── (tabs)/                       # Root Tab Navigator (when Should Have tabs enabled)
│   ├── index.tsx                 # UI-002 Home / Scan (Always visible)
│   ├── history.tsx               # UI-011 Scan History (RENDERED ONLY if FR-012..014 enabled)
│   └── settings.tsx              # UI-013 Settings (RENDERED ONLY if FR-019 enabled)
├── camera.tsx                    # UI-003 Camera Capture (Stack/Modal; if custom camera used)
├── preview.tsx                   # UI-005 Image Preview + UI-006 Loading State
├── result.tsx                    # UI-007 Prediction Results + UI-009 Uncertain State
├── disease/[id].tsx              # UI-008 Disease Details
├── history/[id].tsx              # UI-012 History Details (ONLY if History enabled)
└── about.tsx                     # UI-014 About LeafIQ
```

### Navigation Rules & Android Behavior
- **Conditional Optional Tabs:** If `Scan History` (`Should Have`) or `Settings` (`Should Have`) are excluded from a build, their tab routes are hidden from the tab bar (`href: null` or excluded). If **both** are excluded, `(tabs)` collapses to a single-screen Home root without an unnecessary 1-item bottom tab bar.
- **Camera, Preview, Results & Details Stack:** `UI-002` -> (`UI-003` or `UI-004` native picker) -> `UI-005` (hosts `UI-006` loading) -> `UI-007` (or `UI-009` uncertain state) -> `UI-008`.
- **Android Back Button Behavior:**
  - On `UI-002` (Home): Standard Android exit/background behavior.
  - On `UI-011`/`UI-013` tabs: Returns to Home tab or standard tab behavior.
  - On `UI-003`, `UI-005`, `UI-008`, `UI-012`, `UI-014`: Pops to previous screen.
  - On `UI-006` (active upload): Back button cancels/aborts the HTTP request safely or confirms abort, returning to `UI-005`.
  - On `UI-007` (`Result`): Back returns cleanly to `UI-002` (Home) or `UI-005` (`Preview`), avoiding returning into an already-completed loading state (`UI-006`).
- **Safe Area Handling:** All screens wrap headers and bottom CTAs/tab bars in `SafeAreaView` / `useSafeAreaInsets()` so Android status bars and gesture navigation bars never overlap `>= 48 dp` buttons.
- **Modals and Dialogs:** Native Android Pickers (`UI-004`), Permission Prompts (`FR-018`), and Delete Confirmation (`FR-014`) use modal sheets/alerts rather than full-screen push routes.

---

## 13. User Flow Diagrams

All **18 required user journeys** are modeled below using Mermaid flowcharts:

### Flows 1–4: Launch, Camera/Gallery Detection, and Preview/Retake

```mermaid
flowchart TD
    F1_Start["Flow 1: App Launch (UI-001)"] --> Home["UI-002 Home Screen"]
    Home -->|"Tap Capture (Flow 2)"| CamPerm{"Camera Permission Granted?"}
    CamPerm -->|No| Flow11["See Flow 11: Camera Permission Recovery"]
    CamPerm -->|Yes| Cam["UI-003 Camera Screen: Capture Photo"]
    Cam -->|Cancel| Home
    Cam -->|"Confirm Photo"| Preview["Flow 4: UI-005 Image Preview"]

    Home -->|"Tap Gallery (Flow 3)"| GalPerm{"Gallery Permission Granted?"}
    GalPerm -->|No| GalDenied["UI-010 Permission Rationale / Settings"]
    GalPerm -->|Yes| Gal["UI-004 Native Android Photo Picker"]
    Gal -->|"Flow 12: Cancel Picker"| Home
    Gal -->|"Select Image"| Preview

    Preview -->|"Flow 4: Tap Retake / Change"| Home
    Preview -->|"Tap Analyze Leaf"| Validate["Validate Format & Size (FR-003)"]
```

### Flows 5–8: Prediction Outcomes (Disease, Healthy, Low Confidence) and Invalid Images

```mermaid
flowchart TD
    Validate["Validate Format & Size (FR-003)"] -->|"Flow 8: Invalid Format or Size"| ErrInvalid["UI-010 Invalid Image Error + Choose Another"]
    ErrInvalid --> Preview["Return to UI-005 / Reselect"]

    Validate -->|Valid| Load["UI-006 Prediction Loading State (POST /api/v1/predict)"]
    Load -->|"Backend 4xx Invalid / Corrupted"| ErrInvalid
    Load -->|"200 OK"| Conf{"is_uncertain == true? (FR-009)"}

    Conf -->|"Yes (Flow 7: Low Confidence)"| Unc["UI-009 Uncertain Prediction State + Retake Tips"]
    Conf -->|No| Healthy{"is_healthy == true? (FR-006)"}

    Healthy -->|"Yes (Flow 6: Healthy Leaf, if supported)"| ResHealthy["UI-007 Healthy Leaf Informational Status + Disclaimer"]
    Healthy -->|"No (Flow 5: Disease Prediction)"| ResDisease["UI-007 Disease Name, Non-Diagnostic Confidence & Symptoms"]
```

### Flows 9–12: Connectivity Failure, Timeout/Retry, Permission Recovery, and Gallery Cancel

```mermaid
flowchart TD
    Load["UI-006 Active Prediction Request"] -->|"Flow 9: Server Offline / Unreachable"| ErrConn["UI-010 Connectivity Error (Image Retained)"]
    Load -->|"Flow 10: Request Timeout"| ErrTimeout["UI-010 Timeout Error (Image Retained)"]

    ErrConn -->|"Tap Retry"| Load
    ErrTimeout -->|"Tap Retry"| Load
    ErrConn -->|"Tap Choose Another / Home"| Home["UI-002 Home"]

    Perm["Flow 11: Camera Permission Denied"] --> PermType{"Permanently Denied?"}
    PermType -->|No| RetryPerm["Show Rationale -> Re-request OS Dialog"]
    PermType -->|Yes| SettingsPerm["Show UI-010 Guide -> Open Android App Settings"]
    RetryPerm -->|Granted| Cam["UI-003 Camera Screen"]
    SettingsPerm -->|"User Enables & Returns"| Home

    Gal["Flow 12: UI-004 Native Gallery"] -->|"User Taps Cancel / Back"| Home
```

### Flows 13–18: Disease Info, Scan History Save/View/Delete, Settings, and Return Home

```mermaid
flowchart TD
    Res["UI-007 Result Screen"] -->|"Flow 13: Tap View Full Details"| Details["UI-008 Disease Details Screen"]
    Details -->|Back| Res

    Res -->|"Flow 14: Auto/Manual Save (If Included)"| Save["Save Metadata to AsyncStorage (+ File URI)"]
    Res -->|"Flow 18: Tap Scan Another Leaf / Home"| Home["UI-002 Home Screen"]

    Home -->|"Tap History Tab (If Included)"| Hist["Flow 15: UI-011 Scan History Screen"]
    Hist -->|"Tap Saved Item"| HistDet["UI-012 History Details Screen"]
    HistDet -->|"Flow 13: View Disease Info"| Details

    Hist -->|"Flow 16: Tap Delete"| Confirm{"Confirm Deletion Dialog?"}
    HistDet -->|"Flow 16: Tap Delete"| Confirm
    Confirm -->|Cancel| Hist
    Confirm -->|Confirm| Remove["Delete AsyncStorage Entry & Cached File"] --> Hist

    Home -->|"Tap Settings Tab (If Included)"| Set["Flow 17: UI-013 Settings Screen"]
    Set -->|"Edit Backend URL / Test / Prefs"| SavePref["Persist in AsyncStorage"]
    Set -->|"Tap About"| About["UI-014 About LeafIQ"]
    About -->|Back| Set
    Set -->|"Flow 18: Tap Scan Tab"| Home
```

---

## 14. Prediction Result Presentation

On `UI-007` (and `UI-012` when reviewing saved history), results follow a strict informational hierarchy:

1. **Selected Leaf Image:** Thumbnail preview so the farmer confirms the analyzed photo.
2. **Status Badge + Predicted Condition Name:** Paired icon + text badge + `24 sp` plain-language display name (`[Placeholder: Condition Name (TBD)]`, or `"Healthy Leaf"` only if supported and predicted under `FR-006`).
3. **Confidence Score (When Meaningful) vs. Diagnostic Certainty:**
   - Displayed only when `is_uncertain == false` (or framed tentatively per `TBD` `FR-009` policy).
   - Always paired with explicit clarifying text: `"Model Confidence: [Placeholder: XX%] — Informational indicator, not a guaranteed diagnosis."`
4. **Uncertainty Warning (`UI-009`):** When `is_uncertain == true`, replace assertive disease labels with the `#F9A825` + `#1B1B1B` `[!] UNCERTAIN RESULT` banner and photo-retake tips.
5. **Disease Description & Symptoms:** Plain-language overview and bulleted visual symptoms (`FR-010`, link to `UI-008`).
6. **Verified Management Guidance (When Available — Should Have):** Shown only when curated/verified (`FR-011`) and prediction is confident, paired with a specialist consultation notice.
7. **Scan Another Leaf Action:** Primary `#2E7D32` CTA returning cleanly to `UI-002`.

---

## 15. Loading, Empty and Error States

| State Type | Where Applied | Visual & Behavioral Design |
| --- | --- | --- |
| **Loading States** | `UI-001` Launch, `UI-006` Prediction, `UI-011` History Load, `UI-013` `/health` Test | Visible spinner + plain status text; disables duplicate taps; bounded timeout (`NFR-008`); supports cancellation on `UI-006`. |
| **Empty States** | `UI-011` Scan History, `UI-012` Missing Record, `UI-008` Missing Guidance | Friendly icon + clear explanation (`"No saved scans yet"`) + primary next step (`"Scan a Leaf"`). |
| **Error States (`UI-010`)** | Permission Denied (`FR-018`), Invalid Image (`FR-003`/`FR-017`), Offline/Timeout (`FR-016`), Backend `5xx` (`FR-017`), Storage Error (`NFR-009`) | `#D32F2F` accent + `[X]` icon + plain message + recovery button (`Retry`, `Choose Another`, `Open Settings`); selected image retained across network retries. |

---

## 16. Permission Handling

- **Just-In-Time Requesting:** Never request Camera or Media permissions at app launch (`UI-001`/`UI-002`); request only when the user taps Camera (`UI-003`) or Gallery (`UI-004`) (`FR-018`, `NFR-014`).
- **Denied Once:** Show a polite rationale explaining why LeafIQ needs photo access and allow re-trying or switching to the alternate input method.
- **Permanently Denied:** Display step-by-step instructions and an **"Open Android Settings"** button (`Linking.openSettings()`) so the user can restore permission manually.

---

## 17. Accessibility Requirements

- **Touch Targets:** Minimum `48 x 48 dp` on every button, tab, header icon, switch, and list delete icon (`NFR-016`).
- **Color Contrast:** Verified `>= 4.5:1` combinations (Section 6); `#81C784` and `#F9A825` are restricted to surface/badge fills paired exclusively with `#1B1B1B` dark text.
- **Screen Readers & Focus Order:** Meaningful `accessibilityLabel`, `accessibilityHint`, `accessibilityRole`, and `accessibilityLiveRegion` on dynamic loading/error banners; logical top-to-bottom focus flow.
- **Font Scaling:** Relative `sp` typography and flexible vertical card layouts supporting Android font scaling without text clipping.
- **Non-Color Indicators:** Every warning, error, healthy, and uncertain state pairs color with an explicit icon and descriptive text.

---

## 18. Responsive Android Layouts

- **Compact Phones (`~320–360 dp` width):** Single-column stacked cards, `16 dp` outer padding, full-width stacked primary/secondary buttons (`>= 48 dp` tall), scrollable containers (`ScrollView`) so content never overflows vertically or horizontally.
- **Standard & Large Phones (`390–430+ dp` width) / Tablets:** Constrained max content width (`~560–600 dp` centered `TBD`) so cards and text lines remain comfortable to read without stretching awkwardly across wide screens.

---

## 19. Localization Strategy

- **Default Language:** English (`en`) across all MVP screens, disease descriptions, symptoms, and error messages.
- **Optional Regional Language — Telugu (`te`):** Aligned with `MVP_SCOPE.md` (`Could Have`, specializing `FR-020`), UI strings and disease catalog entries are designed to be loaded from externalized key-value resource modules (`constants/i18n/`).
- **MVP Discipline:** The language switcher in `UI-013` Settings is shown **only** once verified Telugu UI strings and agronomist-reviewed Telugu disease content are available—no untranslated or half-localized language option will be exposed.

---

## 20. Functional Requirement Traceability

| FR ID | Screen(s) / UI State(s) | User Flow(s) |
| --- | --- | --- |
| `FR-001` | `UI-002`, `UI-003`, `UI-005` | Flow 2, Flow 4 |
| `FR-002` | `UI-002`, `UI-004`, `UI-005` | Flow 3, Flow 4, Flow 12 |
| `FR-003` | `UI-005`, `UI-010` | Flow 8 |
| `FR-004` | `UI-006` (triggers backend preprocessing) | Flows 5–8 |
| `FR-005` | `UI-006`, `UI-007` | Flow 5 |
| `FR-006` | `UI-007` (conditional healthy badge/view) | Flow 6 |
| `FR-007` | `UI-007`, `UI-012` | Flow 5, Flow 15 |
| `FR-008` | `UI-007`, `UI-012`, `UI-014` | Flow 5, Flow 6, Flow 15 |
| `FR-009` | `UI-009` (inside `/result`) | Flow 7 |
| `FR-010` | `UI-007`, `UI-008`, `UI-012` | Flow 5, Flow 13, Flow 15 |
| `FR-011` | `UI-007` (summary), `UI-008`, `UI-012` (**Should Have**) | Flow 13 |
| `FR-012` | `UI-007` (save status), `UI-011` (**Should Have**) | Flow 14 |
| `FR-013` | `UI-011`, `UI-012` (**Should Have**) | Flow 15 |
| `FR-014` | `UI-011`, `UI-012` + `ConfirmDialog` (**Should Have**) | Flow 16 |
| `FR-015` | `UI-001`, `UI-002`, Expo Router Shell | Flows 1, 18 |
| `FR-016` | `UI-006`, `UI-010`, `UI-013` (`/health` test) | Flows 9, 10 |
| `FR-017` | `UI-005`, `UI-010` | Flows 8, 9, 10 |
| `FR-018` | `UI-002`, `UI-003`, `UI-004`, `UI-010` | Flow 11 |
| `FR-019` | `UI-013` (**Should Have**) | Flow 17 |
| `FR-020` | `UI-013` (conditional Telugu selector, **Could Have**) | Flow 17 (Future/Optional) |

---

## 21. Non-Functional Requirement Traceability

| NFR ID | UI/UX Design Mechanism | Verified / Applied In |
| --- | --- | --- |
| `NFR-001` | Lightweight `UI-001` native splash directly to `UI-002` (no login/onboarding) | `UI-001`, `UI-002`, Section 12 |
| `NFR-002` | Immediate `UI-006` loading feedback + cancel/timeout handling | `UI-006`, Flow 10 |
| `NFR-006` | `UI-009` uncertainty UI, non-diagnostic confidence copy, `UI-014` limitations | `UI-007`, `UI-009`, `UI-014`, Section 14 |
| `NFR-007` | Non-fatal `UI-010` error states without raw stack traces | `UI-010`, Section 15 |
| `NFR-008` | Retained photo URI on `UI-005`/`UI-010` with one-tap Retry | `UI-010`, Flows 9 & 10 |
| `NFR-009` | Empty/missing-image fallback states in `UI-011` and `UI-012` | `UI-011`, `UI-012` |
| `NFR-014` | No login/PII screens; just-in-time camera/gallery permissions | `UI-001`, `UI-002`, Section 16 |
| `NFR-015` | `<= 3` step scan flow, plain-language copy, zero technical jargon | Sections 4, 11, 13 |
| `NFR-016` | `>= 48 x 48 dp` targets, verified WCAG contrast pairs, font scaling, TalkBack labels | Sections 6, 7, 8, 17 |
| `NFR-017` | Single-column responsive scroll layouts for compact & large Android screens | Section 18 |

---

## 22. UI Acceptance Criteria

1. All 14 screens/states (`UI-001`–`UI-014`) and all 18 user flows are documented consistently with `MVP_SCOPE.md` and `SYSTEM_ARCHITECTURE.md`.
2. Every color pairing used in UI specifications satisfies WCAG 2.1 contrast (`>= 4.5:1` normal text, `>= 3.0:1` large/UI), with `#81C784` and `#F9A825` strictly restricted to fills paired with `#1B1B1B` dark text.
3. No screen exposes unimplemented **Should Have** or **Could Have** tabs/toggles as dead placeholders.
4. Prediction results clearly separate model confidence from diagnostic certainty, handle uncertainty (`UI-009`), and use only explicitly labeled placeholder content.
5. No React Native source files, directories, or paid design tool dependencies are created.

---

## 23. Usability Testing Strategy

1. **Pre-Implementation Walkthrough:** Heuristic review of `UI-001`–`UI-014` wireframes and 18 Mermaid flows against `NFR-015` (step count, jargon removal, non-diagnostic clarity).
2. **Accessibility Audit (Once Implemented in `LIQ-9+`):** Verify touch target bounds (`>= 48 dp`), TalkBack navigation order, Android `fontScale` (`1.3x–1.5x`), and Android Accessibility Scanner checks on physical/emulator devices.
3. **Field-Condition & Comprehension Testing:** Evaluate outdoor screen legibility, low-confidence recapture guidance (`UI-009`), and error recovery (`UI-010`) with representative farmer/advisor reviewers using zero-cost manual feedback sessions.

---

## 24. Risks and Assumptions

### Risks
1. **Color Misuse in Implementation:** Using `#81C784` or `#F9A825` as text on white/light backgrounds fails WCAG AA (`2.01:1` / `1.97:1`). Mitigated by Section 6 rules enforcing `#1B1B1B` text on those fills.
2. **Conditional Navigation Complexity:** If **Should Have** `History`/`Settings` are deferred during MVP, stale tab references could appear if not conditionally omitted (`Section 12`).
3. **Camera Implementation Variance (`UI-003`):** Custom `expo-camera` view vs. native `expo-image-picker` camera intent affects whether `UI-003` is a custom React Native route or native OS modal.
4. **Over-Trust in Confidence Scores:** Even with disclaimers, high percentages can be misread as certainty; mitigated by pairing confidence with plain non-diagnostic subtitles (`UI-007`).

### Assumptions
- Light theme is the sole MVP theme (Dark mode is `Could Have` without an FR ID and remains out of MVP).
- Disease reference text (`FR-010`, `FR-011`) will be curated in plain English prior to optional Telugu translation (`FR-020`).
- Local backend URL configuration in `UI-013` (or env var fallback if `UI-013` is deferred) satisfies `LIQ-7` LAN/ADB testing needs.

---

## 25. Open Design Decisions

1. **Custom Camera Screen vs. Native Camera Intent (`UI-003`):** Should `UI-003` use a custom `expo-camera` screen (with an explicit leaf framing overlay) or delegate directly to Android's native camera app via `expo-image-picker`?
2. **Result Back-Navigation Target (`UI-007`):** Should pressing Android Back on `UI-007` return to `UI-005` (Image Preview) or directly to `UI-002` (Home)?
3. **Low-Confidence Score Visibility (`UI-009`):** When `is_uncertain == true`, should the numeric percentage be hidden entirely (showing only `"Low Confidence"`) or displayed muted alongside the warning?
4. **Confidence Visual Indicator (`UI-007`):** Should confidence be shown as a percentage + progress bar, or qualitative tier + percentage (`TBD` pending user comprehension check)?
5. **Backend URL Configuration if `UI-013` Settings is Deferred:** If `Should Have` `Settings` (`FR-019`) is omitted from the first APK build, confirm that build-time `EXPO_PUBLIC_API_BASE_URL` (plus `adb reverse`) covers local testing.
6. **Telugu Localization Timing (`FR-020`):** Confirm whether `UI-013` language selection waits for a post-MVP Phase 1 release alongside verified Telugu agronomic translations.

# LeafIQ Product Vision and Objectives

Document for Jira task **LIQ-3: Define Product Vision and Objectives for LeafIQ**.

> **Scope Note:** This document defines the high-level product vision, objectives, and strategic direction for LeafIQ. Detailed functional requirements and MVP scope are intentionally deferred to subsequent Jira tasks.

---

## 1. Product Overview

LeafIQ is an AI-powered mobile application designed to help paddy farmers identify crop diseases through image-based analysis.

By combining an accessible mobile interface with a deep learning image classification backend, LeafIQ aims to assist users in recognizing supported paddy leaf diseases from captured or uploaded photos and presenting clear, understandable prediction results.

---

## 2. Problem Statement

Timely and accurate identification of paddy crop diseases is critical to protecting yield and reducing unnecessary crop loss. However, many paddy farmers face practical barriers when trying to diagnose leaf symptoms in the field:

- **Limited access to agricultural specialists:** Expert agronomic diagnosis may be unavailable, delayed, or costly in rural farming areas.
- **Difficulty distinguishing visual symptoms:** Early or overlapping disease symptoms on paddy leaves can be difficult to identify reliably through manual inspection alone.
- **Cost and complexity of existing tools:** Paid diagnostic services or complex software tools create financial and usability barriers for everyday farm use.

Without an affordable, straightforward way to check leaf images, farmers risk delayed intervention or inappropriate treatment decisions.

---

## 3. Product Vision

Make AI-powered paddy disease identification accessible, affordable, and easy to use for farmers.

---

## 4. Target Audience

- **Primary Users — Paddy Farmers:** Smallholder and commercial rice/paddy growers who use Android smartphones and need a simple, zero-cost way to inspect suspicious paddy leaf symptoms.
- **Secondary Beneficiaries — Agricultural Extension Workers & Field Advisors:** Local advisors or community helpers assisting farmers with initial leaf screening and disease awareness.
- **Project & Engineering Stakeholders:** Developers and researchers building, validating, and maintaining the mobile application, backend API, and deep learning pipeline.

---

## 5. Product Objectives

- Enable users to capture or upload paddy leaf images.
- Identify supported paddy diseases using a trained deep learning model.
- Display understandable prediction results.
- Reduce the difficulty of identifying crop diseases.
- Provide a simple and user-friendly mobile experience.
- Maintain a zero-cost development target.
- Establish a scalable foundation for future improvements.

---

## 6. Value Proposition

LeafIQ delivers practical value by bridging mobile usability and deep learning-based leaf analysis without adding software cost:

- **Accessible Mobile Screening:** Brings image-based paddy disease identification directly to a standard Android smartphone workflow (camera capture or image upload).
- **Understandable Output:** Translates model predictions into clear, farmer-friendly results rather than raw technical outputs.
- **Zero-Cost Development Approach:** Built entirely using open-source tools and local execution targets, keeping development and initial deployment free of paid cloud or licensing fees.
- **Modular Architecture:** Separates the React Native mobile client, FastAPI inference service, and PyTorch/FastAI model pipeline so each layer can evolve independently.

---

## 7. Proposed Success Metrics

> **Status Note:** All metrics below are **proposed targets** for future evaluation. No model accuracy results or runtime capabilities are claimed or verified at this stage.

| Category | Proposed Target | Evaluation Basis |
| --- | --- | --- |
| Model Classification Readiness | Meet validation thresholds established during model training and evaluation on supported paddy disease classes | Measured during dedicated ML model validation (FastAI / PyTorch / ResNet18) prior to release |
| End-to-End Image Analysis Flow | Successful image capture/upload, FastAPI inference request, and readable result display without crashes | Verified through integration testing between the Android APK and local backend |
| Result Understandability | Prediction outputs are clear and interpretable to non-technical users | Reviewed via usability walkthroughs and structured result formatting checks |
| Mobile Experience Simplicity | Minimal steps required to submit a leaf image and view results | Evaluated during UI/UX review of the mobile workflow |
| Budget Adherence | \$0 external infrastructure, licensing, or paid API spend during development | Tracked across tooling, hosting (local backend), and Android APK build setup |

---

## 8. Constraints and Assumptions

### Approved Technology Stack

| Layer / Area | Approved Choice |
| --- | --- |
| Frontend | React Native, Expo, and TypeScript |
| Navigation | Expo Router |
| Backend | FastAPI |
| Machine Learning | FastAI, PyTorch, and ResNet18, subject to model validation |
| Local Storage | AsyncStorage |
| Deployment | Android APK and local backend |
| Version Control | GitHub |
| Project Management | Jira |
| Development IDE | Google Antigravity |

### Constraints
- **Zero-Cost Development Target:** Development and initial deployment rely on free, open-source frameworks, an Android APK build, and a local backend rather than paid cloud services.
- **Platform Target:** Initial mobile distribution targets Android devices via an Android APK.
- **Model Scope & Validation Dependency:** Disease identification is limited to the paddy disease classes supported by the trained model, and the `ResNet18` architecture (via FastAI/PyTorch) remains subject to model validation.
- **Deferred Scope:** Detailed functional requirements, screen-by-screen specifications, and MVP scope boundaries are excluded here and will be finalized in subsequent Jira tasks.

### Assumptions
- Target users have access to an Android smartphone capable of capturing or storing clear paddy leaf photographs.
- During initial development and local deployment phases, the mobile client can communicate with a locally hosted FastAPI backend.
- Training and validation datasets for supported paddy diseases will be available for evaluating model performance before any capability claims are made.
- Local storage (`AsyncStorage`) is sufficient for lightweight client-side persistence in the initial architecture.

---

## 9. Long-Term Product Vision

Beyond establishing the core image-based paddy disease identification workflow, LeafIQ is structured to support gradual expansion over time, such as:

- **Broader Disease and Crop Coverage:** Expanding supported paddy disease categories and potentially other crops as validated datasets and models become available.
- **Richer Actionable Guidance:** Enhancing prediction displays with localized, agronomist-reviewed management guidance and preventive tips alongside identification results.
- **Improved Offline & Edge Capabilities:** Exploring on-device model inference or lightweight synchronization to support areas with limited connectivity.
- **Scalable Deployment Options:** Transitioning from a local backend to scalable cloud or hybrid hosting if future project requirements and resources warrant it.
- **Multilingual & Accessibility Enhancements:** Supporting regional languages and voice/visual aids to reach a wider farming community.

# Contributing to LeafIQ

Contribution workflow for **LeafIQ**, an AI-powered paddy crop disease detection Android application. All contributors (human developers and AI assistants using Google Antigravity) must follow [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md) and [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md).

---

## 1. Development Environment Prerequisites

Verify your Windows toolchain per [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md) before starting implementation:

- **OS & IDE:** Windows + Google Antigravity
- **Git:** `2.56.1` (with GitHub access)
- **GitHub CLI (`gh`):** Recommended for terminal pull request workflows (verify installation & auth locally)
- **Python & pip:** Python `3.11.9`, pip `26.3`
  - **Windows Application Control Note:** `pip.exe` is blocked on the development machine. Always invoke pip as `python -m pip`.
- **Node.js & npm:** Node.js `26.13.1`, npm `11.20.0` *(framework compatibility pending validation)*
- **Java & Android SDK:** Java JDK `27.0.1.1`, Android SDK Platform `android-37.0`, Android Build Tools `36.0.0`, ADB `37.0.3`, `ANDROID_HOME` configured *(Gradle/Expo/React Native compatibility pending validation)*

Quick verification in **Windows PowerShell**:

```powershell
git --version
python --version
python -m pip --version
java -version
adb version
```

---

## 2. Repository Cloning

```powershell
git clone https://github.com/<owner>/LeafIQ.git
cd LeafIQ
git checkout main
git pull origin main
```

---

## 3. Jira Task Selection

1. Open the LeafIQ Jira board and select a **Ready** issue (`LIQ-XX`) meeting the Definition of Ready in [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md).
2. Read the task description, acceptance criteria, and all relevant specification documents (`PRODUCT_VISION.md`, `FUNCTIONAL_REQUIREMENTS.md`, `NON_FUNCTIONAL_REQUIREMENTS.md`, `MVP_SCOPE.md`, `SYSTEM_ARCHITECTURE.md`, `UI_UX_DESIGN.md`).

---

## 4. Branch Creation

Never commit directly to `main`. Create one branch per Jira task from up-to-date `main`:

```powershell
git checkout main
git pull origin main
git checkout -b LIQ-XX-task-description
git branch --show-current
```

*(Confirm `git branch --show-current` outputs your `LIQ-XX-...` task branch before editing any files.)*

---

## 5. Task Implementation Using Google Antigravity

When implementing a task with Google Antigravity:
- Instruct the agent to verify the active branch first and stop if on `main`.
- Ensure the agent reads relevant project documentation before making changes.
- Keep work strictly scoped to `LIQ-XX`—no unrelated refactors, unapproved dependencies, paid services, hardcoded secrets, or fabricated metrics.
- Require the agent to pause before committing, pushing, or merging so you can perform a manual review.

---

## 6. Manual Change Review

Inspect every modified and created file in PowerShell before committing:

```powershell
git status
git diff
```

Verify:
- Only files relevant to `LIQ-XX` were touched.
- No `.env`, keystores, datasets, or binary `.pkl`/`.apk` artifacts are staged.
- Code formatting matches `.editorconfig` and [DEVELOPMENT_STANDARDS.md](./DEVELOPMENT_STANDARDS.md).

---

## 7. Testing Expectations

Run all applicable checks for the areas you modified (once project tooling is initialized in `frontend/` and `backend/`):

```powershell
# Frontend (when initialized in frontend/)
Set-Location frontend
npm run lint
npx tsc --noEmit
npm test
Set-Location ..

# Backend (when initialized in backend/ — use python -m)
Set-Location backend
python -m ruff check .
python -m pytest
Set-Location ..
```

*(For documentation-only or scaffolding tasks, verify links, file placement, `.gitignore` behavior, and acceptance criteria manually, and note test N/A rationale in the PR.)*

---

## 8. Commit and Push Workflow

Stage reviewed files, commit with the Jira key prefix (`LIQ-XX Short meaningful description`), and push to `origin`:

```powershell
git status
git add <reviewed-files>
git commit -m "LIQ-XX Short meaningful description"
git push -u origin LIQ-XX-task-description
```

---

## 9. GitHub CLI Pull Request Creation

Use GitHub CLI (`gh`) to create a pull request against `main` using `.github/PULL_REQUEST_TEMPLATE.md`:

```powershell
gh auth status
gh pr create --base main --head LIQ-XX-task-description --title "LIQ-XX Short meaningful description" --body-file .github/PULL_REQUEST_TEMPLATE.md
```

Fill in all template sections (Jira key, summary, changes, files affected, testing performed, acceptance criteria, known limitations, security/privacy checks).

---

## 10. Pull Request Review

- Review the GitHub PR diff and verify all automated/manual checks pass.
- Do **not** bypass branch protection or required checks.
- Address review feedback on the same `LIQ-XX-task-description` branch and push updates for re-review.

---

## 11. Merge and Branch Deletion

Once approved and all required checks pass, merge via GitHub CLI (or GitHub PR UI) and delete the feature branch:

```powershell
gh pr merge --squash --delete-branch
git checkout main
git pull origin main
git branch -d LIQ-XX-task-description
```

*(If `--delete-branch` already removed the local branch, `git branch -d` can be skipped.)*

---

## 12. Jira Task Completion

After the PR is merged into `main`:
1. Link the merged PR / commit to Jira issue `LIQ-XX` (if not auto-linked).
2. Verify all acceptance criteria are met.
3. Transition the Jira task status to **Done**.

---

## 13. Definition of Done

A Jira task is complete only when all items below are satisfied:
- [ ] Jira acceptance criteria are satisfied
- [ ] Changes are limited to the assigned scope
- [ ] Relevant documentation is updated
- [ ] Applicable tests have passed
- [ ] Security and privacy requirements are satisfied
- [ ] Changes have been manually reviewed
- [ ] Required pull request checks have passed
- [ ] Pull request has been merged into `main`
- [ ] Jira status has been updated

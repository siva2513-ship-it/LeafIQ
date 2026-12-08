# LeafIQ Mobile Application

## Overview

The LeafIQ mobile application is developed using React Native, Expo and TypeScript.

## Directory Structure

| Directory | Responsibility |
|---|---|
| `app/` | Application screens and Expo Router routes |
| `assets/` | Static images, icons, fonts and other resources |
| `components/` | Reusable user interface components |
| `constants/` | Shared application constants |
| `hooks/` | Custom React hooks |
| `services/` | API communication and application services |
| `tests/` | Application test files |
| `types/` | Shared TypeScript interfaces and type definitions |
| `utils/` | Reusable utility functions |

## Root Files

- `App.tsx` — Current root application component.
- `index.ts` — Application entry point.
- `app.json` — Expo application configuration.
- `package.json` — Dependencies and development scripts.
- `package-lock.json` — Resolved dependency versions.
- `tsconfig.json` — TypeScript compiler configuration.

## Import Conventions

- Use the `@/` alias for imports across frontend directories.
- Use relative imports for closely related files within the same directory.
- Avoid unnecessary deeply nested relative imports.
- Avoid circular dependencies.

## Directory Conventions

- Keep reusable UI components separate from application screens.
- Keep API communication inside the services directory.
- Keep shared types inside the types directory.
- Keep reusable utility functions independent of UI components where possible.
- Preserve empty directories using `.gitkeep` until implementation begins.
- Introduce new directories only when required by application features.

## Navigation

The `app/` directory is reserved for Expo Router routes. Navigation will be implemented in the corresponding planned sprint.

## Task Reference

LIQ-13 — Establish Mobile Application Directory Structure.
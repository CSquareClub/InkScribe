# InkScribe Changelog

This document tracks major changes, feature implementations, and releases across the InkScribe project sprints.

---

## [1.2.0] - 2026-08-21
### Added
- Created comprehensive documentation pages in `docs/` folder:
  - `installation.md` for local environment configuration.
  - `user-guide.md` for user workflows and permissions.
  - `testing-report.md` for quality coverage reports.
  - `deployment.md` for hosting guidelines.

### Fixed
- Fixed Oxlint warnings in client application:
  - Removed unused `Edit3` import in `App.jsx`.
  - Removed unused `hasUnsavedChanges` state and corresponding set functions in `App.jsx`.
  - Added missing `onAwarenessUpdate` hook dependency to `useEffect` inside `components/Editor.jsx` to satisfy React hook dependency tracking rules.

---

## [1.1.0] - 2026-07-22
### Added
- Completed **Sprint 2: Real-Time Sync**:
  - Implemented the Node.js WebSocket synchronization server (`src/sync-server`) using the `y-websocket` protocol.
  - Integrated `yjs` client-side CRDT engine with the React TipTap text editor.
  - Enabled cursor tracking and active collaborator indicators with random distinct styling.
  - Added `test-sync.js` to automatically verify real-time update propagation.

---

## [1.0.0] - 2026-07-22
### Added
- Completed **Sprint 1: Foundation & Single-User Editor**:
  - Structured directories (`docs/`, `src/`, `tests/`, `demo/`).
  - Implemented single-user React rich text editor using TipTap wrapper.
  - Developed the Express REST API backend (`src/api-server`) with routing for authentication (JWT signup/login) and document CRUD metadata.
  - Developed PostgreSQL database schema with auto-fallback to mock in-memory state engine.
  - Added `test-auth-docs.js` E2E validation script.

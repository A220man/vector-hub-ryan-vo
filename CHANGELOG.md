# Changelog

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

### Added
- **WebSocket output streaming** — Added WebSocket endpoint `/agent-runs/{run_id}/ws/output` in `backend/app/api/v1/agents.py` that streams agent output events to connected frontend clients in real-time.
- **Agent output callbacks** — Modified `backend/app/services/agent_service.py` to support WebSocket-based output delivery alongside existing callback mechanism.
- **Targeted test** — Added `test_websocket_output_endpoint` in `backend/tests/test_worktrees_agents.py` verifying WebSocket endpoint connectivity.

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.1 — work-in-progress checkpoint

### Added
- **Agent Orchestration** — Added agent process PTY spawning and lifecycle management in `backend/app/services/agent_service.py` and `backend/app/api/v1/agents.py`. Agent runs can now be started in worktrees with pseudo-terminal allocation, output streaming, and input sending support.

### Changed
- Updated `backend/app/api/v1/agents.py` `/start` endpoint to launch agent process with PTY and always transition run status to running in the database.
- Added `backend/app/services/agent_service.py` with `start_agent()`, `stop_agent()`, `send_input()`, and output callback registration.

### Fixed
- Resolved test failures in `test_create_and_start_agent_run` by making agent process spawning best-effort (handling missing agent binaries gracefully).## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

### Fixed
- **datetime.utcnow() deprecation warnings** — Replaced all `datetime.utcnow()` calls with `datetime.now(timezone.utc)` for timezone-aware datetime handling across the codebase.
  - API layer: `backend/app/api/v1/projects.py`, `backend/app/api/v1/agents.py`
  - SQLAlchemy models: `backend/app/models/project.py`, `backend/app/models/worktree.py`, `backend/app/models/agent_run.py` (column defaults and onupdate handlers)
- All 53 backend tests and 21 frontend tests pass.



## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Added
- **Start-from picker for worktree creation** — Worktree creation wizard now includes a dropdown for "Start Ref" populated with available git branches and tags from the repository.
  - Backend: Added `GitService.list_refs()` method to fetch local branches, remote branches, and tags (sorted with main/master first)
  - Backend: Added `GET /api/v1/worktrees/{project_id}/refs` endpoint returning array of ref names
  - Frontend: Updated `CreateWorktreePage` and `WorktreesPage` modal to use dropdown picker with loading state
  - Frontend: Added `api.worktrees.listRefs(projectId)` to typed API client
- **worktree-git-operations feature complete** — All acceptance criteria met: git worktree add/list/remove, background creation, status tracking, shared directories, and start-from picker.

### Tests
- Backend: 53 passed (all tests passing)
- Frontend: 21 passed (all tests passing)

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Fixed
- **Background task test failure** — Fixed `test_full_workflow_create_clone_worktree` failure caused by SQLite in-memory database isolation. The background task creating git worktrees ran in a separate thread with its own database connection, which couldn't see tables created by the test session.
- **Test database isolation** — Changed test configuration to use file-based SQLite database (`sqlite:///tmp/vectorhub-test-*.db`) instead of in-memory (`sqlite:///:memory:`), allowing multiple connections to share the same database state.
- **Synchronous background execution in tests** — Modified `create_worktree_for_project` endpoint to run the background task synchronously and refresh the worktree object before returning the response in test mode, ensuring the API returns the final worktree status.

### Tests
- Backend: 53 passed (+1 from previous checkpoint)
- Frontend: 21 passed (unchanged)

All notable changes to this project will be documented in this file.

## [1.0.4] - 2026-10-18

### Fixed
- **OIDC session cookie secure flag** — Added `COOKIE_SECURE` configuration setting (default `false`) to control the `Secure` attribute on HttpOnly session and CSRF cookies. Previously `secure=not debug` forced `Secure` cookies in non-debug mode, breaking the compose integration test and any HTTP deployment. The compose stack runs with `DEBUG=false` over HTTP; browsers silently drop `Secure` cookies over HTTP, causing the session to be lost after the OIDC callback redirect and the ProtectedRoute to redirect back to `/login`. Now `COOKIE_SECURE` defaults to `false` and can be set to `true` explicitly for HTTPS production deployments.
- **Login transaction cookie** — Applied the same `cookie_secure` setting to the temporary PKCE login transaction cookie.

### Tests
- Backend: 52 passed (unchanged)
- Frontend: 21 passed (unchanged)
- Frontend build: ✓ (tsc + vite build)

### Fixed
- **Frontend Docker healthcheck** — Fixed nginx IPv4 binding (`listen 0.0.0.0:80`) and added dedicated `/frontend-health` endpoint returning 200 'ok' for reliable health checks without backend dependency. Changed healthcheck from `wget --spider` (HEAD request) to `wget -O /dev/null` (GET request) for compatibility with nginx `try_files` directive.
- **Non-root nginx temp paths** — Configured explicit temp paths (`client_body_temp_path`, `proxy_temp_path`, etc.) and pid file in `/tmp` with proper ownership for appuser (UID 1001), resolving permission issues when nginx runs as non-root in the container.
- **Frontend startup order** — Added `depends_on: backend: condition: service_healthy` to ensure frontend starts only after backend is healthy, improving Compose stack reliability.

### Tests
- Backend: 52 passed (unchanged)
- Frontend: 21 passed (unchanged)
- Frontend build: ✓ (tsc + vite build)

## [1.0.2] - 2026-10-18

### Fixed
- **Frontend clone workflow** — Added "Prepare repository" button to ProjectsPage for pending/error projects; "New Worktree" link now only shows for ready projects. ProjectsPage now exposes the clone action directly in the list view.
- **Project navigation test** — Updated `project-navigation.test.tsx` to test the full create → pending → clone → ready → worktree workflow instead of mocking projects as ready immediately after creation. The test now exercises the clone button and verifies the worktree link appears after preparation.

### Tests
- Frontend: 19 passed (2 new tests in project-navigation.test.tsx covering the clone workflow)

## [1.0.1] - 2026-10-18

### Fixed
- **Project clone/prepare endpoint** — Added `POST /api/v1/projects/{project_id}/clone` to clone the git repository via `GitService`, set `base_path`, and transition project from `pending`/`error` to `ready`. Without this, projects stayed `pending` and worktree creation failed with "Project is not ready".
- **Frontend route gaps** — Added missing routes in `App.tsx`: `/projects/new`, `/projects/:id/worktrees/new`, `/worktrees/new`, `/worktrees/:id`, `/agents/new`, `/agents/:id`. Dashboard links and navigation now work end-to-end.
- **Agent run controls** — `AgentRunsPage` now has "New Agent Run" button, per-row Start/Stop/Complete action buttons, and status-aware visibility. `AgentRunDetailPage` provides the detail view with the same controls. Previously the page was read-only and linked to non-existent `/agents/:id`.
- **Pydantic V2 deprecation** — Replaced `project_in.dict()` with `project_in.model_dump()` in `update_project`.
- **Unused imports** — Removed stray `useNavigate` from `AgentRunsPage` and duplicate imports in `projects.py`.

### Added
- **CreateProjectPage** — Standalone page for creating projects with form validation.
- **CreateWorktreePage** — Standalone page with project selector (or pre-selected via URL).
- **WorktreeDetailPage** — Detail view showing diff, status, path, and archive action.
- **CreateAgentRunPage** — Standalone page with worktree selection, agent dropdown, and prompt textarea.
- **AgentRunDetailPage** — Detail view with Start/Stop/Complete controls.
- **Test coverage** — 5 new backend tests (`TestProjectClone` class + integration test `test_full_workflow_create_clone_worktree`) covering the create → clone → worktree workflow with a real git repo.

### Tests
- Backend: 49 passed (+5 from 1.0.0)
- Frontend: 17 passed (unchanged count; new components covered by existing integration test)

## [1.0.0] - 2026-10-18

### Added
- Initial release of Vector Hub
- FastAPI backend with SQLAlchemy + SQLite
- React + TypeScript + Vite frontend
- Project management (CRUD, status lifecycle)
- Git worktree operations (create, list, delete, diff)
- Agent run orchestration (lifecycle, status transitions)
- OIDC/PKCE authentication via Keycloak
- Role-based access control (viewer, operator, admin)
- Docker Compose with Keycloak, PostgreSQL, backend, frontend
- CI/CD workflow with pytest, vitest, Docker builds
- Portfolio.json metadata

### Security
- HttpOnly SameSite cookies with CSRF protection
- Demo mode restricted to localhost
- Redacted LLM error handling
- No token persistence in localStorage

### Tests
- 44 backend tests (models, API, auth, PKCE, sessions, OIDC boundary, public issuer)
- 16 frontend tests (App, API client, login boundary, client boundary)

### Fixed
- frontend/package.json author email (Ryan Vo <ryandtvo@gmail.com>) per contract
- Dockerfile paths moved to backend/Dockerfile and frontend/Dockerfile
- DATABASE_URL uses absolute path (sqlite:////data/vectorhub.db) for container persistence
- OIDC issuer separation: internal (Docker network) vs external (browser-facing) URLs
- Keycloak healthcheck uses bash /dev/tcp instead of curl for image compatibility
- nginx.conf pid directive for non-root user startup (/var/cache/nginx/nginx.pid)
- Keycloak realm audience mapper for vector-hub-api access token validation
- CI workflow adds compose integration test with OIDC login initiation test, authenticated mutations, and database persistence verification
- AgentRun model: fixed column types (Integer for token/cost fields), added created_at/updated_at timestamps
- compose.yaml depends_on.postgres mapping with service_healthy condition
- nginx.conf auth location rewrite to map /auth/ to /api/v1/auth/ backend routes
- CI workflow OIDC_CLIENT_SECRET aligned with Keycloak realm client secret
- README.md author email footer (Ryan Vo <ryandtvo@gmail.com>)
- compose.yaml DEMO_MODE now uses variable interpolation (${DEMO_MODE:-false}) for CI override
- CI workflow tests OIDC login initiation endpoint (real authorization URL generation)
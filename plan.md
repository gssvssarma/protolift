# Mobile Remote Development Workspace — Product & Execution Plan

**Status:** Product blueprint and autonomous implementation brief  
**Repository:** https://github.com/gssvssarma/protolift  
**Primary objective:** Make it practical to build, edit, run, preview, manage and deploy a software project from a phone, without needing to carry a laptop.

> **Instruction to the coding agent:** Treat this document as the working product specification. Do not stop after producing a UI mock-up or architecture document. Inspect the existing repository, implement the product in working vertical slices, run the tests, fix failures, update the implementation checklist, and continue until the acceptance criteria are met or a real external dependency blocks further progress. Do not ask the user to make routine engineering decisions; choose a sensible default, document it, and proceed.

---

## 1. Product vision

A developer should be able to leave their laptop at home, open a phone, connect to a development workspace, and continue working on the same project.

The phone is the control surface. The actual development environment runs on a remote machine:

- A cloud development machine in the user's AWS account (first priority), with GCP support retained and expanded after the AWS vertical slice works.
- A personal laptop or desktop registered as a host (second delivery stage). It must be powered on and online to be reachable.
- The mobile browser or installed Progressive Web App (PWA) connects securely to that machine.

The user must be able to:

1. Create or connect to a workspace.
2. Browse folders and files.
3. Open, edit, search and save source code from a phone.
4. Run commands and development servers.
5. View live application previews without exposing arbitrary ports to the public internet.
6. Inspect Git changes, commit and push.
7. Run a configured deployment and inspect its logs and result.
8. Start, stop, resume and delete cloud workspaces with clear cost information.
9. Continue working from the remote machine even when the user's laptop is offline, in cloud-workspace mode.

This is a **mobile-first remote development workspace**, not merely a dashboard that starts and stops EC2 instances.

### Product promise

**Open your phone. Open your workspace. Keep building.**

The product should feel like a lightweight development environment designed for a small screen, not a desktop IDE squeezed into a phone browser.

---

## 2. Existing repository: mandatory starting point

The repository already contains a substantial Go-based cloud development engine. Build on it; do not discard it or rewrite it without evidence.

### Existing capabilities to preserve

The current codebase includes:

- A Go CLI and an application/domain/ports/adapters architecture.
- AWS and GCP cloud adapters.
- Cloud machine lifecycle operations.
- SSH/SSM-based access and port forwarding.
- Mutagen-based two-way file synchronization for the existing laptop-led workflow.
- Docker Compose and configured-folder project startup.
- Per-project and global cost budgets, cost estimates, idle shutdown and maximum runtime controls.
- A local control screen in internal/webui.
- An MCP server in internal/mcpserver.
- An architecture test suite and existing Go tests.

Read these files before changing architecture:

- README.md
- ARCHITECTURE.md
- OWNERSHIP.md
- SECURITY.md
- TRADEMARKS.md
- go.mod
- internal/env/manager.go
- internal/env/application/
- internal/env/ports/
- internal/env/adapters/awscloud/
- internal/env/adapters/gcpcloud/
- internal/env/adapters/sshremote/
- internal/env/adapters/mutagensync/
- internal/webui/
- internal/mcpserver/
- .github/workflows/

### Critical design constraints

1. **Do not break the existing CLI.** Existing commands, flags, configuration, budgets, cloud adapters, error codes and tests must continue to work.
2. **Do not turn the current local control screen into a public server.** internal/webui is explicitly loopback-only. Its token, host checks and local confirmation behavior are designed for that surface. Do not expose it on 0.0.0.0, a public IP, or an internet-facing load balancer.
3. **Do not reuse laptop-wins synchronization for cloud-first mobile workspaces.** The existing laptop-led Mutagen workflow has different ownership semantics. When a project is edited directly on a cloud machine from a phone, the cloud workspace must be the source of truth. Never silently overwrite remote edits when a laptop reconnects.
4. **Keep responsibilities separated.** Respect OWNERSHIP.md, the existing env.Manager facade, domain rules and adapter boundaries. Add a new workspace capability with clear ownership rather than mixing every new feature into the existing CLI or local UI.
5. **Preserve existing license and attribution notices.** Do not remove copyright headers, LICENSE, NOTICE, or upstream attribution.
6. **Brand/IP checkpoint:** TRADEMARKS.md in this repository says the names “protolift” and “Proto.Engineer” and their logos are not licensed for use as the name/logo of a fork or separate product without written permission. Do not present this mobile product as an official upstream product or reuse those marks/logos in new product branding. Use a neutral temporary UI label such as **Mobile Workspace** until the product owner completes name clearance and selects a distinct name. Keep the existing repository identifiers unchanged unless the owner explicitly authorizes a separate, legally reviewed rename.

### Two different workspace ownership modes

Implement these as explicit, mutually understood modes:

| Mode | Source of truth | Expected behavior |
|---|---|---|
| cloud | Remote workspace disk | The phone edits files directly on the remote machine. The workspace remains usable when the laptop is offline. Git is the preferred way to move changes between machines. |
| local-host | The selected folder on the host laptop/desktop | The host agent operates on that folder. The host must be powered on, connected and authorized. |

The current laptop-to-cloud mirror workflow remains available as a separate legacy/compatibility mode. Do not silently mix its synchronization rules with cloud mode.

---

## 3. Target user journeys

### Journey A — Start coding from a phone

1. Open the installed PWA on the phone.
2. Authenticate to the user's private development network.
3. See the existing workspaces and their current state.
4. Choose **Create workspace**.
5. Select AWS, region, a machine size, and a Git repository/branch, or choose an existing workspace.
6. See an estimated running cost, storage cost where known, budget limits and shutdown policy.
7. Explicitly confirm a paid resource creation.
8. The remote machine starts, the workspace is cloned or mounted, and the workspace agent becomes healthy.
9. Open the editor and modify files.
10. Run the project, open its preview, inspect Git changes, commit/push, and deploy.

### Journey B — Resume a workspace

1. Open the PWA.
2. Choose a stopped workspace.
3. See the estimated cost before starting it.
4. Confirm start.
5. The app reconnects to the workspace and restores file, terminal and preview context where possible.
6. Continue editing from the last saved remote state.

### Journey C — Use a personal laptop as the host

1. Install the host agent on the laptop.
2. Explicitly select and authorize one or more workspace roots.
3. Pair the laptop with the user's account/private network using a short-lived pairing flow.
4. Open the phone PWA and select the laptop workspace.
5. Edit and run files through the host agent.
6. If the laptop sleeps or disconnects, show it as offline and explain why it cannot be reached. Never imply that a powered-off personal laptop can run code.

### Journey D — Deploy

1. Inspect the current branch, changed files and diff.
2. Run tests/build and show output.
3. Select a configured deployment target.
4. Display the exact target, commands/actions, expected impact and whether it is production.
5. Require an explicit confirmation for production deployment or any billable/destructive operation.
6. Execute on the remote machine or through the configured deployment provider.
7. Show logs, deployment state, URL and rollback/recovery instructions where supported.

---

## 4. Architecture

### 4.1 Preferred first-version architecture

Use a private-network-first architecture. Do not build a public relay/control-plane SaaS as a prerequisite for the first working product.

~~~text
             PHONE
     ┌──────────────────────┐
     │ Mobile PWA           │
     │ - Workspace list    │
     │ - File explorer     │
     │ - Code editor       │
     │ - Terminal          │
     │ - Live preview      │
     │ - Git / Deploy      │
     └──────────┬───────────┘
                │
        Tailscale private
        network + HTTPS
                │
     ┌──────────▼───────────┐
     │ Tailscale Serve      │
     │ private tailnet URL  │
     └──────────┬───────────┘
                │ localhost proxy
     ┌──────────▼───────────┐
     │ Workspace API/Agent  │
     │ Go HTTP + WebSocket  │
     ├──────────────────────┤
     │ Workspace manager   │
     │ File service        │
     │ PTY/terminal service│
     │ Process manager     │
     │ Preview proxy       │
     │ Git service         │
     │ Deploy adapters     │
     └──────────┬───────────┘
                │
       ┌────────┴───────────┐
       │                    │
┌──────▼────────┐   ┌───────▼────────┐
│ Cloud machine │   │ Personal host  │
│ AWS EC2 first │   │ Laptop/desktop │
│ GCP next      │   │ when online    │
└───────────────┘   └────────────────┘

Cloud provisioning and cost lifecycle:
Workspace application → existing env.Manager/cloud adapters
~~~

### 4.2 Private connectivity

Use **Tailscale Serve** as the first supported private access path:

- Install/connect Tailscale on the phone and on the remote workspace host.
- Serve the workspace API/UI through a private tailnet HTTPS URL.
- Keep the application itself bound to 127.0.0.1; let Tailscale Serve proxy to it.
- Use tailnet access controls and the identity information forwarded by Tailscale Serve.
- Validate the authenticated Tailscale identity against an explicit user/owner allowlist.
- Add application-level session authorization for state-changing actions. Network membership alone must not authorize destructive operations.
- Never enable Tailscale Funnel by default.
- Never open the workspace API, SSH, terminal, editor or preview ports to 0.0.0.0/0.
- Keep AWS security groups closed to inbound traffic. Preserve the existing SSM access model for machine administration.

Tailscale Serve documentation: https://tailscale.com/docs/features/tailscale-serve  
Tailscale access-control documentation: https://tailscale.com/docs/features/access-control

The implementation may initially invoke the installed Tailscale CLI through a narrow adapter. Keep the transport behind an interface so tsnet or a different private transport can be evaluated later. Do not write custom VPN or cryptographic tunnel code.

A future hosted relay/zero-trust gateway can be considered only after the private-network version works and the product owner explicitly chooses the operational, privacy and cost trade-offs. A public relay is not part of the MVP.

### 4.3 Backend

Keep the backend in **Go**, consistent with this repository.

Introduce a separate workspace subsystem, for example:

- internal/workspace/domain
- internal/workspace/application
- internal/workspace/ports
- internal/workspace/adapters/
- internal/workspace/api
- internal/workspace/agent

Exact names may change after the repository audit, but ownership and dependency direction must remain clear.

The workspace subsystem should own:

- Workspace identity and metadata.
- Cloud-first workspace creation and lifecycle orchestration.
- Host registration and pairing.
- File tree/read/write/search operations.
- Terminal process/session management.
- Development process lifecycle.
- Port discovery and preview routing.
- Git status/diff/commit/push operations.
- Deployment configuration and deployment execution.
- Workspace event/status streaming.

Reuse the existing env.Manager and provider adapters for capabilities they already own. Do not duplicate AWS/GCP pricing, provisioning or budget logic in the new subsystem. Extend the existing facade or add a narrow port only when necessary.

### 4.4 Frontend

Build a mobile-first **React + TypeScript + Vite PWA**.

Recommended building blocks:

- CodeMirror 6 for the in-browser code editor. Prioritize touch editing, syntax highlighting, search, tabs, unsaved state and a compact mobile toolbar.
- xterm.js for terminal rendering, connected to a real remote PTY. Add a custom mobile shortcut row for Tab, Esc, Ctrl, arrows, paste and other common keys. Do not assume a desktop keyboard exists.
- A small state/data layer with clear loading, offline, reconnecting, conflict and error states.
- A PWA install flow and app manifest. Cache the application shell only at first; do not claim that remote workspaces or edits are available offline.
- Responsive layout: phone portrait first, landscape support, and a more spacious tablet/desktop workspace.

The frontend should be compiled to static assets and served by the Go application where practical, preserving a straightforward deployment model. Avoid introducing a second always-on application server unless there is a concrete technical reason.

### 4.5 Remote workspace filesystem

For cloud mode:

- Clone a Git repository directly onto the cloud machine, or create an empty remote workspace.
- Store workspaces under a dedicated root such as /workspaces/<workspace-id>.
- The remote disk is authoritative for the cloud workspace.
- The mobile editor reads/writes directly through the workspace API.
- Use atomic writes, file revision/ETag checks and conflict responses.
- Preserve file permissions and avoid following symlinks outside the workspace root.
- Exclude build output and huge dependency folders from normal file-tree rendering, while allowing access through terminal.
- Do not expose host filesystem paths outside the authorized workspace root.

For local-host mode:

- The host agent operates only inside explicitly authorized roots.
- Pairing must not grant access to the whole home directory or filesystem by default.
- The host agent must not silently expose unrelated local services.

### 4.6 Terminal and process sessions

The backend must create real PTY sessions on the remote host and connect them to the browser through authenticated WebSockets.

Requirements:

- Terminal sessions must survive temporary phone browser disconnects.
- Reconnecting should restore the same session or clearly explain that it ended.
- Keep process state on the remote machine; do not make a browser tab the owner of a long-running build or dev server.
- Support resize events, safe session termination and bounded resource use.
- Use a dedicated unprivileged OS user for workspace processes wherever practical.
- Provide a mobile terminal shortcut bar and a clear paste experience.
- Record session start/end metadata without logging typed secrets or full terminal input.

### 4.7 Live preview

- Discover project ports from the project configuration and running processes.
- Show a list of detected ports with service labels when known.
- Route browser preview traffic through an authenticated backend proxy.
- Support HTTP and WebSocket upgrades.
- Bind development servers to loopback unless a specific private proxy requirement makes that impossible.
- Do not expose arbitrary workspace ports publicly.
- Validate the requested workspace and port against the active workspace's approved port list.
- Give the preview its own tab/view and a refresh/open-in-browser action.

### 4.8 Git and deployments

Git operations must execute on the remote workspace host. The browser must never receive long-lived GitHub tokens or cloud credentials.

First useful Git slice:

- Current branch and clean/dirty state.
- Changed-file list.
- Diff viewer.
- Commit with user-provided message.
- Push to the configured remote.
- Pull/fetch with conflict detection and an understandable recovery path.

Use credentials already configured securely on the host for the first implementation. Add a GitHub App/OAuth integration only as a separate, well-defined feature; use authorization code with PKCE for public clients where applicable. Never embed an OAuth client secret in frontend code.

GitHub OAuth security guidance: https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/best-practices-for-creating-an-oauth-app

Deployment model:

- Define a provider-neutral DeployProvider interface.
- First adapter: a configured command/deployment target on the remote workspace, with safe execution, logs and status. A Docker Compose-based staging deployment is a reasonable first vertical slice when the project already uses Compose.
- Integrate with existing GitHub Actions workflows where useful, so push can trigger the project's own CI/CD.
- Later adapters may include Cloud Run, AWS App Runner/ECS, Vercel or Cloudflare Pages. Add them only after the generic deployment contract is stable.
- Deployment configuration must be explicit and reviewable. Never infer a production deployment from a generic run command.
- Require a confirmation screen for production deployment, deletion, resizing that increases spend, or any action with material cost or irreversible effects.

---

## 5. UX and screen requirements

Use a polished, fast, accessible interface. No non-functional buttons, fake charts, placeholder terminal output or demo-only screens in the completed product.

### Main navigation

Mobile bottom navigation:

1. **Workspaces**
2. **Files**
3. **Terminal**
4. **Preview**
5. **Deploy**

Contextual tabs/actions can appear inside a workspace.

### Workspaces screen

Show:

- Workspace name and repository.
- Host type: cloud or personal computer.
- Provider/region and machine size for cloud.
- Running, stopped, starting, stopping, offline or error state.
- Current cost estimate, configured budget and last activity.
- Start/resume, stop, open and delete actions with confirmation as appropriate.
- Last known branch and deployment state where available.

### Editor screen

Show:

- File/folder navigation that works on narrow screens.
- Tabs for open files.
- Syntax highlighting, line numbers and search.
- Autosave with explicit Saving / Saved / Offline / Conflict status.
- Manual Save action as a fallback.
- Undo/redo and useful keyboard shortcuts.
- A mobile toolbar for common characters and actions.
- A clear warning before navigating away from unsaved changes.
- File revision conflict handling rather than last-write-wins overwrites.

### Terminal screen

Show:

- Reconnect state.
- Scrollback.
- Mobile key toolbar.
- Paste action.
- Stop-session control.
- Clear visual distinction between shell command execution and one-click product actions.

### Preview screen

Show:

- Port/service selector.
- Responsive embedded preview.
- Refresh, open externally and copy private preview URL.
- Clear unavailable/offline/error states.

### Deploy screen

Show:

- Git branch/status and changed files.
- Diff and commit/push actions.
- Test/build/deploy actions.
- Target environment and production/staging designation.
- Logs, progress, completion/failure and deployment URL.
- Confirmation details before production or billable actions.

### Design quality

- Mobile portrait must be the primary design target.
- Touch targets should be comfortably usable.
- Avoid desktop-only hover interactions.
- Use accessible labels, keyboard navigation and screen-reader semantics.
- Support dark and light themes.
- Avoid unnecessary animation and large mobile bundles.
- Preserve editor state when switching tabs or temporarily losing connectivity.

---

## 6. API contract (initial proposal)

Version the API from the beginning. Adjust route names as implementation requires, but keep equivalent capabilities.

| Method | Route | Purpose |
|---|---|---|
| GET | /api/v1/health | Agent/API health and version |
| GET | /api/v1/workspaces | List authorized workspaces |
| POST | /api/v1/workspaces | Create a cloud or register a local-host workspace |
| GET | /api/v1/workspaces/{id} | Workspace details and state |
| POST | /api/v1/workspaces/{id}/start | Start/resume |
| POST | /api/v1/workspaces/{id}/stop | Stop compute and preserve data |
| DELETE | /api/v1/workspaces/{id} | Delete after explicit confirmation |
| GET | /api/v1/workspaces/{id}/files?path= | List directory |
| GET | /api/v1/workspaces/{id}/file?path= | Read file and revision |
| PUT | /api/v1/workspaces/{id}/file?path= | Write file using revision check |
| GET | /api/v1/workspaces/{id}/git | Branch, status and changed files |
| GET | /api/v1/workspaces/{id}/git/diff | Read diff |
| POST | /api/v1/workspaces/{id}/git/commit | Commit |
| POST | /api/v1/workspaces/{id}/git/push | Push |
| POST | /api/v1/workspaces/{id}/run | Run an approved task |
| POST | /api/v1/workspaces/{id}/deploy | Deploy to configured target |
| WS | /api/v1/workspaces/{id}/terminal | Authenticated PTY stream |
| WS | /api/v1/workspaces/{id}/events | Status, file and process events |
| GET | /preview/{workspace-id}/{port}/... | Authenticated preview proxy |

API implementation must include request limits, timeouts, structured errors, authorization checks and tests. Do not trust workspace IDs, file paths, port numbers, command names or deployment target names supplied by the browser.

---

## 7. Data model

Use the smallest durable data model that supports the product. Avoid adding a hosted database before it is necessary.

### Workspace

- id
- name
- mode: cloud or local-host
- provider: aws, gcp or local
- region
- host_id
- cloud_resource_id where applicable
- root_path
- git_remote
- git_branch
- status
- approved_ports
- created_at
- last_activity_at
- cost/budget metadata sourced from the existing cost system where applicable

### Host

- id
- name
- host_type
- agent_version
- connectivity_status
- last_seen_at
- authorized_roots
- paired_identity

### Session

- id
- workspace_id
- session_type
- created_at
- last_activity_at
- status

Never store plaintext cloud access keys, GitHub tokens or passwords in workspace metadata. Use the operating system credential store, the cloud provider's secret facility or short-lived credentials as appropriate.

---

## 8. Delivery phases

Work in the following order. Complete and test each vertical slice before expanding it.

### Phase 0 — Audit and baseline

- Read all architecture, ownership, security, trademark, license and contribution documents.
- Run existing Go tests, vet and build.
- Record the current baseline and any pre-existing failures.
- Inspect the current cloud lifecycle, cost controls, SSH/SSM, Mutagen, web UI and MCP server.
- Write docs/IMPLEMENTATION_STATUS.md with findings and phase checklist.
- Record the exact boundary between existing laptop-led mode and new cloud-first mode.
- Do not perform a broad refactor.

**Exit criteria:** Existing application behavior is understood and baseline checks are recorded.

### Phase 1 — Mobile PWA and mockable workspace API

- Create the React/TypeScript/Vite PWA.
- Implement mobile-first navigation and responsive workspace screens.
- Create typed API contracts and a Go workspace API skeleton.
- Add a mock workspace provider so the UI can be tested without AWS credentials.
- Implement workspace list/detail, state badges, loading/error/empty states and confirmation dialogs.
- Add PWA manifest/install support.
- Add frontend lint, type-check, unit tests and responsive browser tests.

**Exit criteria:** The app works at phone and desktop sizes with mock data; no primary action is a dead button.

### Phase 2 — Real cloud-first AWS workspace

- Implement a new cloud-first workspace use case.
- Reuse existing AWS lifecycle, tagging, cost and budget logic.
- Clone a Git repository directly onto the cloud machine, or create an empty workspace.
- Provision the workspace agent and its API on the remote machine.
- Preserve no-inbound-firewall posture and existing SSM administration.
- Add private Tailscale connectivity and Serve configuration.
- Add start/stop/resume and workspace status.
- Keep workspace files persistent when compute is stopped.
- Add clear cost estimate and confirmation before creation/start where billing begins.
- Test against fakes and local integration fixtures first. Real AWS testing requires the owner to supply/configure credentials and approve spend.

**Exit criteria:** A user can create a cloud workspace, access it over a private phone connection, stop it without deleting files, and resume it.

### Phase 3 — Mobile file editor

- Implement secure file tree, read, write, create, rename and delete operations.
- Implement CodeMirror 6 editor and syntax language loading.
- Add tabs, search, autosave, explicit save state and file revisions.
- Add safe path validation, symlink protection, file-size limits and atomic saves.
- Add file conflict handling and tests.
- Make the cloud filesystem authoritative in cloud mode.

**Exit criteria:** A user can edit and save a real project file from a phone, refresh the browser, reconnect and see the saved change on the remote machine.

### Phase 4 — Terminal and live preview

- Implement PTY-backed terminal sessions and authenticated WebSockets.
- Add mobile-specific keyboard shortcuts and reconnection.
- Implement process management for dev servers.
- Discover and validate allowed preview ports.
- Implement authenticated HTTP/WebSocket preview proxy.
- Add terminal and preview mobile end-to-end tests.

**Exit criteria:** A user can start a dev server from the phone terminal and view the actual running application from the phone.

### Phase 5 — Git and deployment

- Implement Git status, diff, commit and push on the remote host.
- Ensure Git credentials never enter browser JavaScript or local storage.
- Implement configured build/test/deploy tasks.
- Add a deployment adapter contract and one useful initial adapter.
- Integrate deployment output and status into the phone UI.
- Require confirmation for production and destructive operations.
- Add failure, retry and rollback guidance.

**Exit criteria:** A user can edit, test, commit, push and trigger a configured deployment from the phone, then see the real result.

### Phase 6 — Personal laptop/desktop host

- Package a small Go host agent for Windows, macOS and Linux.
- Allow only explicitly selected project roots.
- Pair host to account/private network through expiring, single-use pairing codes.
- Run as a user-level service with least privilege.
- Use the same workspace API/protocol as cloud hosts.
- Report sleeping, offline and unreachable hosts accurately.
- Make disconnect/reconnect safe.
- Never require inbound firewall ports on the host.

**Exit criteria:** With the laptop powered on and online, the phone can edit and run an authorized local project. With the laptop off, the app reports that the host is offline.

### Phase 7 — Hardening and product polish

- Improve onboarding and first-run diagnostics.
- Add workspace backup/export and recovery documentation.
- Add observability without collecting source code or secrets.
- Add upgrade/version compatibility checks for host agents.
- Add rate limits, audit metadata and resource quotas.
- Improve accessibility and phone performance.
- Add GCP workspace support through the existing provider boundary.
- Complete security review and release documentation.

**Exit criteria:** A clean install can complete the primary user journey using documented setup steps, with reliable recovery from common errors.

---

## 9. Security and safety requirements — non-negotiable

This product can execute code and access source files. Treat it as a sensitive remote administration tool.

### Network and identity

- Private access by default. No public workspace endpoint in the MVP.
- Backend listens on loopback when behind Tailscale Serve.
- Validate identity headers only when requests arrive through the trusted local proxy. Never trust arbitrary client-supplied identity headers from a network-facing listener.
- Allow only explicitly authorized identities.
- Use secure, HTTP-only, same-site cookies for web sessions where sessions are used.
- Protect state-changing requests against CSRF and validate WebSocket origins and session authorization.
- Expire sessions and pairing codes. Provide a way to revoke a host/device.
- Do not enable public tunneling as a convenience shortcut.

### Filesystem

- Canonicalize every path and prove it stays inside the authorized workspace root.
- Protect against .., encoded traversal, symlinks and race conditions.
- Use atomic writes and revision checks.
- Apply request/file size limits.
- Do not expose arbitrary host directories.
- Never print or transmit .env, private keys or credentials in logs.
- Keep secrets out of Git operations unless the user explicitly opens the file in the authorized editor.

### Commands and processes

- Run as an unprivileged user wherever practical.
- Restrict process working directories to the workspace.
- Use argument arrays or a well-defined command runner; never build shell commands by concatenating untrusted browser input.
- Define approved tasks in workspace configuration.
- The interactive terminal is privileged access equivalent to shell access; it must be available only to an authorized user.
- Use timeouts, process limits and cleanup for abandoned jobs.

### Cloud and billing

- Reuse existing budget and shutdown mechanisms.
- Show costs as estimates and explain excluded charges.
- Require a clear affirmative confirmation before creating paid resources, increasing size, or initiating production deployment.
- Require a separate destructive confirmation before deleting a workspace or its disk.
- Default to stop/preserve rather than delete.
- Never silently exceed a configured budget.
- Test all billing decisions using fake providers before real cloud use.

### Secrets and privacy

- Never put AWS/GCP credentials, GitHub tokens, SSH private keys or session secrets in frontend bundles, URLs, logs or analytics.
- Never commit credentials or generated secrets.
- Keep source code and terminal contents on the user's own host/cloud workspace in the private-network MVP.
- Do not add telemetry that uploads source code, filenames, environment variables, terminal input or secrets.
- If an external AI feature is introduced later, make provider, data sharing and consent explicit.

---

## 10. Testing strategy

Every phase must add tests for its own behavior. Do not defer testing until the end.

### Backend

- Unit tests for workspace domain rules and lifecycle transitions.
- Fake cloud/host/filesystem/process adapters.
- API authorization and validation tests.
- Path traversal, symlink escape, oversized upload and revision-conflict tests.
- WebSocket authorization, disconnect and reconnect tests.
- Cost and deletion confirmation tests.
- Race tests where relevant.
- Existing architecture tests must continue to pass.

### Frontend

- Component tests for editor state, dirty/saved/conflict state, terminal connection and confirmation dialogs.
- API error and reconnect handling.
- Keyboard and touch interaction tests.
- Accessibility checks for labels, focus and navigation.
- Playwright end-to-end tests at representative phone dimensions and desktop/tablet dimensions.

### End-to-end scenarios

1. Create a fake cloud workspace without cloud credentials.
2. Start, stop and resume it while preserving its files.
3. Edit a file from a mobile browser and verify the remote file changes.
4. Refresh/reconnect and verify the saved content remains.
5. Try a path traversal and prove it is rejected.
6. Try to access a disallowed port and prove it is rejected.
7. Start a test server and view the real preview through the proxy.
8. Disconnect/reconnect the terminal without losing the remote process.
9. Commit and push using a mocked Git remote.
10. Trigger a mocked deployment and verify logs/status.
11. Attempt a production deploy/delete without confirmation and prove it is blocked.
12. Run the existing CLI test/build flow to detect regressions.

### Required checks

Run the relevant equivalents of:

- gofmt
- go vet ./...
- go test ./...
- go test -race ./... where the environment supports it
- Frontend lint
- Frontend type-check
- Frontend unit tests
- Production frontend build
- Playwright end-to-end suite
- Full Go binary build

Never report a check as passing unless it was actually executed successfully. Distinguish tests that were run from tests blocked by missing credentials, network access or unavailable devices.

---

## 11. Autonomous execution protocol for Antigravity

The coding agent is expected to make sustained progress without needing the user to approve routine implementation choices.

At the beginning:

1. Inspect the complete repository tree and relevant files.
2. Read this plan and existing repository instructions.
3. Run and record the current test/build baseline.
4. Create docs/IMPLEMENTATION_STATUS.md.
5. Convert every phase into small, verifiable tasks with checkboxes.
6. Identify dependencies and choose the smallest useful vertical slice.

During implementation:

1. Work phase by phase in the specified order.
2. Implement real backend behavior and connect the frontend to it.
3. Prefer simple, maintainable code over speculative abstractions.
4. Use mocks/fakes when external credentials are unavailable.
5. Run focused tests after each task and the full suite after each phase.
6. Fix regressions before moving on.
7. Update docs/IMPLEMENTATION_STATUS.md with completed work, commands run, test outcomes, known defects and the next concrete task.
8. Keep README and setup instructions in sync with the actual product.
9. Keep the app runnable after each completed vertical slice.
10. Continue through the phases without stopping merely because the first screen or MVP shell is complete.

Decision rules:

- If a detail is unspecified, choose a secure, low-cost, reversible default and record the assumption.
- If a dependency is unavailable, implement behind an interface and test with a fake adapter; continue with work that does not require that dependency.
- If a cloud account, DNS name, Tailscale tailnet, OAuth registration, device or secret is required, create the integration and setup documentation, but do not invent credentials.
- Do not create billable cloud resources, deploy to production, delete real data, publish releases or change account security settings without the owner's explicit approval.
- Do not make broad unrelated refactors.
- Do not weaken existing security controls just to make a demo work.
- Do not claim a feature is complete based only on a mock screen.
- Do not leave TODO buttons or pretend-success responses in a completed phase.
- When blocked, record the exact blocker and continue with all independent tasks.

Completion is defined by working acceptance criteria, tests and documentation—not by the number of files generated or the appearance of a dashboard.

The agent should continue implementing and improving within the active task/session and available execution budget. Do not create an unsafe infinite loop or claim to work in the background after the coding session ends. The status file must make the next task unambiguous so work can resume cleanly.

---

## 12. MVP acceptance checklist

The first release is not ready until all items below are true:

- [ ] The PWA opens and is usable on a phone in portrait orientation.
- [ ] The user can authenticate through the private network.
- [ ] A cloud workspace can be created from a Git repository.
- [ ] The app shows real workspace state and cost information.
- [ ] The user can stop and resume the workspace without losing files.
- [ ] The user can browse and edit real remote files.
- [ ] Saved files remain saved after browser refresh and reconnect.
- [ ] The user can open a real remote terminal.
- [ ] A terminal process survives temporary browser disconnection.
- [ ] The user can start a development server and view its real preview.
- [ ] Git status, diff, commit and push work on the remote machine.
- [ ] A configured deployment can be triggered and its real logs/status viewed.
- [ ] Destructive and billable actions require appropriate confirmation.
- [ ] No arbitrary public inbound port is opened to make the experience work.
- [ ] The legacy CLI, local UI, MCP interface, budgets and existing tests still work.
- [ ] Setup, security, cost, backup and troubleshooting documentation is complete.

---

## 13. Explicitly out of scope for the first release

Do not let these items delay the first working mobile development experience:

- Multi-user collaborative editing.
- Public anonymous workspace sharing.
- A custom global relay network.
- Kubernetes orchestration.
- A full native Android/iOS app; start with a PWA.
- An in-house cloud provider or billing system.
- An AI coding agent that autonomously deploys to production.
- Complex enterprise organization management.
- Automatic bidirectional sync between an offline laptop and a cloud-first workspace without conflict handling.

These can be reconsidered after the core product is reliable.

---

## 14. Definition of success

A developer can be away from their laptop, open the app on their phone, connect to a running cloud workspace, make a meaningful code change, run and inspect the application, commit/push the change and trigger a configured deployment.

The experience must be secure, responsive, recoverable and cost-aware. The remote workspace—not the phone browser tab—owns the running processes and saved project state.

**Build the real workflow, not just the dashboard.**

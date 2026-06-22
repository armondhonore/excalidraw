# Nexlayer — excalidraw

<!-- nexlayer:meta version=1 analyzed=2026-06-22T22:14:11Z repo=https://github.com/armondhonore/excalidraw branch=master -->

> **For AI agents (Claude Code, Cursor, Gemini CLI, Copilot):**
> This file is the **project context** for this Nexlayer deployment — tech stack, env vars, secrets, live URL.
> For full platform detail (nexlayer.yaml schema, Dockerfile rules, CI/CD, task recipes) read **`nexlayer.skills`** in this repo.
>
> **Critical rules (full detail in `nexlayer.skills`):**
> - Inter-pod refs: `${podName:port}` only — never `localhost` or bare hostnames
> - Docker Hub images: prefix with `mirror.gcr.io/library/` — bare tags fail on the cluster
> - Secrets: set in the Nexlayer dashboard — never commit to `nexlayer.yaml` or Dockerfile
>
> **This file:** `agent-managed` sections update automatically. `user-editable` sections (Local Development Setup, Nexlayer Deployment Plan, Build Notes) are yours — preserved across re-analysis.

## Project Summary
<!-- nexlayer:section agent-managed=project_summary -->
Excalidraw is an open-source virtual whiteboard application with a hand-drawn style, featuring end-to-end encryption and real-time collaboration.
<!-- nexlayer:end -->

## Technology Stack
<!-- nexlayer:section agent-managed=tech_stack -->
| Name | Kind | Version | Detected From |
|------|------|---------|---------------|
| React | framework | 19.0.10 | package.json |
| TypeScript | language | 5.9.3 | package.json |
| Vite | build | 5.0.12 | package.json |
| Yarn | tool | 1.22.22 | package.json |
| Node.js | language | >=18.0.0 | package.json |
<!-- nexlayer:end -->

## Repository Structure
<!-- nexlayer:section agent-managed=structure_map -->
- excalidraw-app/ — Main application source code
- packages/ — Shared libraries (common, element, math, fractional-indexing)
- scripts/ — Build and deployment automation scripts
- public/ — Static assets
<!-- nexlayer:end -->

## External Services Required
<!-- nexlayer:section agent-managed=external_deps -->
Services that must be configured separately (not deployed by Nexlayer):

- Firebase (optional, based on firebase-project directory)
<!-- nexlayer:end -->

## Local Development Setup
<!-- nexlayer:section user-editable=local_setup -->
### Prerequisites

- Node.js >= 18.0.0
- Yarn 1.22.22

### Environment variables

Copy `.env.example` to `.env.local` and fill in:

```
NODE_ENV=development
```

### Steps

1. `yarn install` — Install all monorepo dependencies
2. `yarn build:packages` — Build shared library packages
3. `yarn --cwd ./excalidraw-app start` — Start the development server

<!-- nexlayer:end -->

## Nexlayer Setup
<!-- nexlayer:section agent-managed=nexlayer_setup -->
### nexlayer.yaml

```yaml
application:
  name: excalidraw
  pods:
  - name: app
    image: mirror.gcr.io/excalidraw/excalidraw:latest
    path: /
    servicePorts:
    - 80
```

<!-- nexlayer:end -->

## Nexlayer Deployment Plan
<!-- nexlayer:section user-editable=deployment_plan -->
### Pod Topology

| Pod | Image | Port | Role |
|-----|-------|------|------|
| excalidraw-web | mirror.gcr.io/library/node:20-alpine | 80 | web |

### Deployment notes

- The application is primarily a client-side React application; the Dockerfile handles the build and serves it via a static web server.
- No database is required for the core open-source editor as it uses client-side storage and optional external collaboration servers.

<!-- nexlayer:end -->

## Build Notes
<!-- nexlayer:section user-editable=build_notes -->
<!-- Add notes for future builds here — preserved across re-analysis -->
<!-- nexlayer:end -->

## Nexlayer Configuration
<!-- nexlayer:section agent-managed=nexlayer_config -->
**Last deployed:** 2026-06-22T22:23:35Z  
**Live URL:** https://relaxed-weasel-excalidraw.cloud.nexlayer.ai  
**Runtime:**  · **Port:** auto-detected  
**Deploy branch:** master  

```yaml
application:
  name: excalidraw
  pods:
  - name: app
    image: mirror.gcr.io/excalidraw/excalidraw:latest
    path: /
    servicePorts:
    - 80
```
<!-- nexlayer:end -->

## Build History
<!-- nexlayer:section agent-managed=build_history -->
| Date | Status | Notes |
|------|--------|-------|
| 2026-06-22T22:14:11Z | analyzed | initial repo analysis |
| 2026-06-22T22:23:35Z | success | deployed https://relaxed-weasel-excalidraw.cloud.nexlayer.ai |
<!-- nexlayer:end -->

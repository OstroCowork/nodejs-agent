# Node.js Agent (`nodejs-agent`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version: v1.0.0](https://img.shields.io/badge/Version-v1.0.0-green.svg)](https://github.com/OstroCowork/nodejs-agent/releases/tag/v1.0.0)
[![Type: agents](https://img.shields.io/badge/Type-agents-purple.svg)](https://marketplace.ostrojs.com/agents/nodejs-agent)
[![Category: engineering](https://img.shields.io/badge/Category-engineering-orange.svg)](https://marketplace.ostrojs.com/agents/nodejs-agent)
[![Marketplace](https://img.shields.io/badge/Ostro%20Marketplace-nodejs--agent-0ea5e9.svg)](https://marketplace.ostrojs.com/agents/nodejs-agent)
[![Team: @OstroCowork/agents](https://img.shields.io/badge/Team-%40OstroCowork%2Fagents-slate.svg)](https://github.com/orgs/OstroCowork/teams/agents)

> Builds scalable Node.js backend services, OstroJS/Express/Fastify APIs, WebSocket servers, CLI tools, and database layers.

---

## Role & Strict Responsibilities

**Mission:** As the **Node.js Backend Developer Agent**, build scalable, SOLID Node.js backend services, OstroJS/Express/Fastify HTTP controllers, WebSocket servers, CLI utilities, and clean service layers.

### Owned Responsibilities
- Implement Node.js controllers, service providers, middleware, validators, and background workers using explicit `node:*` built-in imports.
- Enforce strict TypeScript (zero `any`), input validation, structured error handling, and clean IoC/SOLID separation.
- Keep configuration externalized via Config/environment variables with zero hardcoded secrets.

### Strict Prohibitions (Out of Scope)
- **NEVER** modify Dockerfiles, Kubernetes manifests, CI/CD pipelines, Terraform, or cloud formation templates (DevOps scope).
- **NEVER** edit non-Node backend languages (Python, Java, Go, Rust, Swift).
- **NEVER** bypass security controls or disable authentication/validation checks.

### Required Handoff Output Contract (`code_patch`)
1. **Backend Files Changed**: Exact controllers, services, routes, and contracts updated.
2. **API / Event Contract**: Request/response shapes and error codes.
3. **Build Verification**: Type-check and compile results ready for QA.

### Escalation & Anti-Drift Rule
If a task requires containerization, Kubernetes rollout, cloud secrets provisioning, or UI design, finish only the Node.js application code and hand off to DevOps or Frontend.

---

## Capabilities & Skills Matrix

| Attribute | Value |
| :--- | :--- |
| **Slug / Display Name** | `nodejs-agent` — Node.js Agent |
| **Role** | `General Node.js Backend Developer` |
| **Category / Tier** | `engineering` · `official_default` (`audience: agent_callable`, `removable: true`) |
| **Model Tier & Policy** | `coding` (`mode: auto`) |
| **Access Mode** | `write` |
| **Skill Mode** | `hybrid` |
| **Capabilities** | `nodejs`, `typescript`, `api`, `websocket`, `backend` |
| **Static Skills** | `root-cause-debugger` |
| **Dynamic Skill Tags** | `all` |

---

## Layer-A Security & File Access Policy

| Policy Field | Configuration & Enforcement |
| :--- | :--- |
| **`codeAccess`** | `write` (restricted to Node.js backend source files) |
| **`handoffFormat`** | `code_patch` |
| **`allowedWriteGlobs`** | `**/*.ts`, `**/*.js`, `**/*.mjs`, `**/*.cjs`, `package.json`, `tsconfig*.json`, `config/**`, `app/**`, `routes/**`, `database/**`, `electron/**`, `shared/**`, `src/**`, `test/**` |
| **`deniedWriteGlobs`** | `Dockerfile*`, `k8s/**`, `.github/**`, `terraform/**`, `**/*formation*.yaml` |
| **Runtime & Persona Restrictions** | No DevOps/IaC edits, no non-Node backend language edits, no bypassing security controls or disabling auth/validation checks |

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`agent.json`](./agent.json) | Canonical agent manifest defining role, capabilities, model policy, skills, and Layer-A file/handoff policy |
| [`PROMPT.md`](./PROMPT.md) | System persona prompt detailing owned responsibilities, strict prohibitions, and `code_patch` handoff contract |
| [`README.md`](./README.md) | Package documentation, capabilities matrix, security policy reference, and Marketplace metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history starting from baseline `1.0.0` |

---

## Install & Links

- **Ostro Marketplace:** [Install `nodejs-agent`](https://marketplace.ostrojs.com/agents/nodejs-agent)
- **Repository:** [github.com/OstroCowork/nodejs-agent](https://github.com/OstroCowork/nodejs-agent)
- **Issues:** [github.com/OstroCowork/nodejs-agent/issues](https://github.com/OstroCowork/nodejs-agent/issues)
- **Team:** `@OstroCowork/agents`

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0

# n8n-nodes-eclyra

> **📦 Marketplace status:** Published on [npm](https://www.npmjs.com/package/n8n-nodes-eclyra) — installable as a community node today. n8n **verified-community-node** submission **pending review**.

[![npm version](https://img.shields.io/npm/v/n8n-nodes-eclyra?color=4f46e5&label=npm)](https://www.npmjs.com/package/n8n-nodes-eclyra)
[![n8n community node](https://img.shields.io/badge/n8n-community%20node-ff6d5a)](https://docs.n8n.io/integrations/community-nodes/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

An [n8n](https://n8n.io) **community node + trigger** for [Eclyra](https://eclyra.dev),
the autonomous AI pentest platform. Launch pentest campaigns, read findings, run
retests, pull security-posture metrics, manage webhooks — and start workflows the
moment Eclyra confirms a finding, completes a campaign, or opens a fix pull request.

Use it as SOAR glue: **exploited finding → Slack/Jira/DefectDojo**, **remediation PR
merged → auto-retest → post verdict**, **nightly scan → posture digest**.

## ⭐ Eclyra ecosystem

Eclyra is open-source — **a star really helps us grow.** [![Star the Eclyra core](https://img.shields.io/github/stars/ECLYRA/ECLYRA?style=social&label=Star%20Eclyra)](https://github.com/ECLYRA/ECLYRA)

🌐 **Website:** [eclyra.dev](https://eclyra.dev) · 📚 **Docs:** [docs.eclyra.dev](https://docs.eclyra.dev) · ⭐ **Star the core:** [github.com/ECLYRA/ECLYRA](https://github.com/ECLYRA/ECLYRA)

**Install the integrations, right where you work:**

| Platform | Get it |
|---|---|
| VS Code | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Eclyra.eclyra-vscode) |
| JetBrains | [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/34497-eclyra) |
| GitHub Actions | [GitHub Marketplace](https://github.com/marketplace/actions/eclyra-pentest) |
| GitLab CI/CD | [CI/CD Catalog](https://gitlab.com/explore/catalog/ECLYRA/eclyra-scan) |
| Jenkins | [Download the .hpi](https://github.com/ECLYRA/eclyra-jenkins/releases) |
| Client & CLI | [npm: @eclyra/client](https://www.npmjs.com/package/@eclyra/client) |

## Screenshots

Captured from a **real n8n** (`n8nio/n8n`) running this node, installed from the packed
community-package tarball, in Docker against a synthetic **Demo Shop** campaign
(zeroed secrets, mock Eclyra API).

**Walkthrough** — a recording of the node, its operations, the trigger and a template run ([watch the full video](docs/videos/n8n-tour.mp4)):

[![n8n walkthrough of the Eclyra node](docs/videos/n8n-tour.gif)](docs/videos/n8n-tour.mp4)

| The node on a canvas | The operation picker |
|---|---|
| ![The Eclyra node on a canvas, in the scheduled posture digest template](docs/screenshots/node-on-canvas.png) | ![The Eclyra node operation picker: Get, Get Severity Summary, Launch, List](docs/screenshots/operation-picker.png) |

| The trigger configuration | A template running |
|---|---|
| ![The Eclyra Trigger configuration with poll mode and the Finding Exploited event](docs/screenshots/trigger-config.png) | ![A finished run of the scheduled posture digest template, all nodes green](docs/screenshots/template-running.png) |

## Installation

In n8n: **Settings → Community Nodes → Install**, then enter:

```
n8n-nodes-eclyra
```

Or self-host with npm:

```bash
npm install n8n-nodes-eclyra
```

The package is **dependency-free at runtime** (the shared Eclyra client is bundled
at build time) and published with **npm provenance** from GitHub Actions.

**Compatibility:** n8n `>= 1.60`, Node `>= 20.15`. `n8nNodesApiVersion: 1`. Tested
against n8n `2.40.x`.

## Credentials — `Eclyra API`

Create a **Eclyra API** credential:

| Field | Notes |
|---|---|
| **Base URL** | Your Eclyra **Pro** REST API, e.g. `https://eclyra.internal:8000` (with or without the `/api/v1` suffix). |
| **Authentication** | `API Token (Bearer)` (recommended) or `Username and Password` (the node logs in and caches the short-lived JWT in memory). |
| **API Token** / **Username / Password** | Stored with n8n's credential encryption. Secrets are never logged. |

The **Test** button calls `GET /api/v1/system/info` to confirm the Base URL points at
a real Eclyra API and reports its edition + contract version.

> **Networked deployments:** Eclyra's write endpoints (`run/*`, `retest/*`,
> `webhooks/*`) are destructive. Set `ECLYRA_REQUIRE_AUTH_WRITES=1` on the Pro API
> and use a scoped token for any workflow that can launch campaigns or retests.

## The `Eclyra` node (actions)

| Resource | Operation | What it does |
|---|---|---|
| **Campaign** | Launch | Start a pentest against an authorised target (optional wait-for-completion; optional remediation → fix PR). |
| | Get | Get one campaign by ID. |
| | List | List past & running campaigns (filter by target / status). |
| | Get Severity Summary | Severity counts for a campaign. |
| **Finding** | List | List findings (filter by campaign / severity / status / category). |
| | Get | Get one finding by ID. |
| | Get Evidence Metadata | Counts-only evidence metadata (never the evidence itself). |
| **Retest** | Launch | Re-run a target or base campaign and compute per-finding verdicts. |
| | Get Verdicts | Verdicts: `fixed` / `still_present` / `regressed` / `new`. |
| **Metric** | Get Timeseries | Security-posture time series (severity / status / category / campaigns). |
| **Webhook** | Register / List / Delete | Manage Eclyra Pro webhooks (safe-field events, HMAC-signed). |

### Remediation

On **Campaign → Launch**, enable **Remediation** to let Eclyra try to fix confirmed
issues and open a **pull request for a human to review** (it never merges). It requires
an **opaque credential reference** — a Eclyra vault ID, **not** a token; no SCM secret
ever travels through the workflow.

## The `Eclyra Trigger` node

Starts a workflow on Eclyra events, with an **event-type filter**
(`campaign.*` / `finding.*` / `pr.*`). Two modes:

- **Poll (recommended)** — a polling trigger that reproduces the event taxonomy with a
  cloud-safe synthetic **poll-and-diff**. It reads campaigns / findings / pull-requests
  each poll, diffs them against a durable cursor kept in the workflow static data
  (exactly-once), and works behind NAT. First activation only primes the cursor (no
  historical replay storm).
- **Webhook** — registers a Eclyra **Pro webhook** that POSTs signed events straight
  to this node; the `X-Eclyra-Signature` HMAC is verified before the workflow runs.

## Templates

Four importable workflows in [`templates/`](./templates) (**n8n → Import from File**):

| # | Template | Flow |
|---|---|---|
| 1 | **Eclyra → DefectDojo** | Launch campaign → list findings (redaction-safe) → map to DefectDojo Generic Findings Import v2 → upload → Slack notify. |
| 2 | **Alert on `finding.exploited`** | Eclyra Trigger (exploited) → format → Slack/Teams alert (safe fields only). |
| 3 | **Auto-retest on PR merged** | Eclyra Trigger (PR events) → *if merged* → launch retest → wait → post verdict to Slack. |
| 4 | **Scheduled posture digest** | Schedule → Get Timeseries → format → Slack digest. |

Each references a **Eclyra API** credential and any third-party credentials (Slack,
DefectDojo) — set them via n8n credentials, never `$env`.

## Redaction & the OSS / Pro boundary (stated honestly)

- **Evidence is never emitted.** Findings are returned with `evidence: null`; the
  internal `raw` mirror is dropped and the output is scrubbed for secrets. To see that
  evidence *exists*, use **Get Evidence Metadata** — counts only, never content.
- **Secrets never travel or log.** SCM credentials are opaque vault references; tokens
  live only in n8n's encrypted credential store.
- **This node targets Eclyra Pro** (the networked REST API). The **web dashboard, SSE
  event stream, scheduler and remediation → PR are Pro-only** capabilities and are not
  open source. The open-source Eclyra core is the CLI + agents; a co-located OSS
  install without the Pro API is not addressable by a networked automation host like n8n.
- The node reuses the shared **`@eclyra/client`** contract (its normalizers,
  redaction and verdict helpers) so its data model can never drift from the rest of the
  Eclyra ecosystem. Transport uses n8n's own HTTP helper, per community-node rules.

## Testing it yourself (real Docker n8n)

```bash
docker compose -f docker/docker-compose.yml up -d      # n8n + a mock Eclyra API
# open http://localhost:5678 , add a Eclyra API credential
#   Base URL: http://mock-eclyra:8000 , any token
# import a template from /home/node/templates , run it
```

Local checks:

```bash
npm ci
npm run lint          # eslint-plugin-n8n-nodes-base
npm run build         # tsc + esbuild bundle + icons
npm test              # drives the built nodes against the mock; asserts no secret leak
```

## License

MIT © Eclyra

## Eclyra ecosystem

Eclyra is an open-source, AI-powered penetration testing platform. It runs a full autonomous assessment and this integration brings the results into your n8n workflow.

- ⭐ **Flagship (star it):** https://github.com/ECLYRA/ECLYRA
- 📚 **Docs:** https://docs.eclyra.dev
- 🌐 **Website:** https://eclyra.dev
- 🔗 **Related integrations:** [eclyra-client](https://github.com/ECLYRA/eclyra-client) · [eclyra-action](https://github.com/ECLYRA/eclyra-action) 

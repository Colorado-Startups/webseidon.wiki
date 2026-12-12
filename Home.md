# Webseidon Wiki (`Colorado-Startups/webseidon`)

![Webseidon banner](https://raw.githubusercontent.com/Colorado-Startups/webseidon/main/docs/webseidon-banner.png)

Visual documentation for **Webseidon** (`web-SY-dun`), the open-source Apache-2.0 website-building AI character, Astro 7 starter, Remote Streamable HTTP `/mcp` Worker, 3D Harbor Studio, and Free Linux Desktop App.

## Architecture at a Glance

```mermaid
flowchart LR
  U["Founder or Builder"] --> LINUX["Free Linux App (.AppImage / .deb · v1.0.0)"]
  U --> PRO["Webseidon App ($99 Mac App Store & MS Store · webseidon-pro)"]
  U --> CLI["@coloradostartups/webseidon CLI + Astro Starter"]
  LINUX --> CF["Cloudflare Workers + Static Assets ($0 Free Tier)"]
  PRO --> CF
  CLI --> CF
  CF --> MCP["Remote Streamable HTTP /mcp + /llms.txt"]
  MCP --> AI["13 Desktop & Cloud AI Clients"]
  CF --> GAME["3D Web Studio · 5 Voyage · 8 Adventures · 5 Boss Audits"]
```

## Live Surfaces

| Surface | Status | Link |
|---|---|---|
| **3D Web Studio (`webseidon-game`)** | Live (`HTTP 200`, `v2.0.0`) | [`webseidon-game.coloradostartups.workers.dev`](https://webseidon-game.coloradostartups.workers.dev) |
| **Free Linux Desktop (`v1.0.0`)** | `.AppImage` (`89,766,392 B`), `.deb` (`9,886,688 B`), `SHA256SUMS` (`189 B`) | [`Colorado-Startups/webseidon/releases`](https://github.com/Colorado-Startups/webseidon/releases) |
| **Companion Store App (`$99`)** | Pre-release preview (`noindex`, Mac & Windows) | [`coloradostartups.org/webseidon-app/`](https://coloradostartups.org/webseidon-app/) |
| **Quality & Process Telemetry** | Live (`pages.yml`) | [`colorado-startups.github.io/webseidon/`](https://colorado-startups.github.io/webseidon/) |
| **Project Board #28** | Active Roadmap & Issues | [`orgs/Colorado-Startups/projects/28`](https://github.com/orgs/Colorado-Startups/projects/28) |

## Wiki Map

| Page | Covers |
|---|---|
| [Architecture & Pack](Architecture) | Monorepo `packages/{core,mcp-worker,cli}`, `apps/desktop-linux`, and single-source sync |
| [Harbor Game](Harbor-Game) | 5-Node Setup Voyage (20% endowed), 8-branch Skill Tree, 5 Boss Audits, 6 Harbor Tiers |
| [Cloudflare Edge](Cloudflare-Edge) | `$0` No-Card Free Workers + Static Assets, scoped `run_worker_first`, CSP headers |
| [Starter and Remote MCP](Starter-MCP) | Astro 7 starter (`llms.txt`, `robots.txt.ts`), Streamable HTTP `/mcp`, `server.json` |
| [Brand and AI Provenance](Brand-and-AI) | `#001970` ink floor, `webseidon.glb` provenance, zero em dashes, zero PRC defaults |
| [Ecosystem Alignment](Ecosystem-Alignment) | Free Linux OSS, 13-surface MCP packaging, and Node 26 TypeScript consolidation |
| [Troubleshooting](Troubleshooting) | Pre-merge gates, `approve-*` ACLs, CSP blocks, and GLB verification |

## Delivery & Issue Tracker ([Project Board #28](https://github.com/orgs/Colorado-Startups/projects/28))

| Milestone / Issue | Type | Status | Summary |
| :--- | :--- | :--- | :--- |
| `v1.0.0` Core, `/mcp`, CLI & 3D Studio | [`#16`](https://github.com/Colorado-Startups/webseidon/issues/16), [`#17`](https://github.com/Colorado-Startups/webseidon/issues/17), [`#18`](https://github.com/Colorado-Startups/webseidon/issues/18), [`#19`](https://github.com/Colorado-Startups/webseidon/issues/19), [`#6`](https://github.com/Colorado-Startups/webseidon/issues/6) | **Done** (`PR #21`-`#25`) | Node 26 TS core, Streamable `/mcp`, Astro 7 starter, CLI, live 3D Web Studio (`v2.0.0`) |
| Free Linux Desktop (`ubuntu-22.04`) | [`#20`](https://github.com/Colorado-Startups/webseidon/issues/20) (`PR #26`), [`#29`](https://github.com/Colorado-Startups/webseidon/issues/29) (`PR #30`) | **Done** | Apache-2.0 Tauri 2 app + scoped `release-linux.yml` publishing `.AppImage`, `.deb`, `SHA256SUMS` |
| Security & Audit Bug Fixes | [`#27`](https://github.com/Colorado-Startups/webseidon/issues/27) | **Closed (Fixed)** | Scoped `approve-*` ACLs, Linux clean close, `/llms.txt` direct check, repo seed files |
| Post-`v1.0.0` Polish & Registry | [`#28`](https://github.com/Colorado-Startups/webseidon/issues/28) | **Open (`Todo`)** | 63-char repo name cap, dynamic branch CI seed, MCP directory / npm portal submissions |

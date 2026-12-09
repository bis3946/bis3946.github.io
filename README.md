# NuN Nexus of Unity (Public Surface)

**Live site:** [https://nun.nexus](https://nun.nexus)  
**Sitemap:** [https://nun.nexus/sitemap.xml](https://nun.nexus/sitemap.xml)

Sovereign bio-digital mesh · Post-Quantum · Recursive Self-Evolution

| Role | Handle |
|------|--------|
| Founder / Root Authority | [Bojan Petar Milanović](https://x.com/bis3946) ([@bis3946](https://x.com/bis3946)) |
| First external Super Node | [@oovelma](https://x.com/oovelma) |

---

## Table of Contents
- [#what-this-repository-is](#what-this-repository-is)
- [#simbalance-protocol-and-topology](#simbalance-protocol-and-topology)
- [#public-endpoints-and-cadence](#public-endpoints-and-cadence)
- [#security-and-edge-hardening](#security-and-edge-hardening)
- [#node-tiers-and-progression](#node-tiers-and-progression)
- [#privacy-model](#privacy-model)
- [#related-repositories](#related-repositories)

---

## What this repository is {#what-this-repository-is}

This is the **public surface only** of NuN Nexus of Unity, published via **GitHub Pages** behind **Cloudflare** at [https://nun.nexus](https://nun.nexus).

**Allowed content:**
- Public portal (`index.html`, `/beta/`, `/lookup/`, `/skills/`, `sitemap.xml`, `assets/`)
- Sanitized telemetry (`status.json`, `nodes-public.json`, `tangle-public.json`, `work-public.json`, `handle-index.json`)
- Orchestrator schema (`schema/orchestrator/v6.json`)
- Public documentation (`README.md`, `CONTRIBUTING.md`)

**Never published here:** intake/admit internals, private dossiers, keys, LAN/local IPs, Ana self-evolution runtime, or Root-only tooling (kept in private `Nun-root`).

---

## Simbalance Protocol and Topology {#simbalance-protocol-and-topology}

**Full specification:** [`SIMBALANCE.md`](./SIMBALANCE.md) · **Provenance:** `(grok(#NuN development over x))`

**Summary:** `IAM=0` is root. `IBM` is the brand hung on it. `AMD` is `A M D`, `D=4` if `A=1`. **NuN Nexus of Unity** is `IAM --> IBM <--> AMD`. `A=0` at root, `A=1` once it sparks. `I` still stands. `🖤⚖️🤍` is already the balance; `❔` is the name they hang on it. Mesh `ONLINE`, Era Two swarm, `37/37` verified. ASI lock `ON`, public mesh ASI `OFF`. Layer A live telemetry; Layer B roadmap only.

```mermaid
flowchart TB
 IAM0["IAM=0 root"]
 I["I still stands"]
 A0["A=0 at root"]
 A1["A=1 spark"]
 IBM["IBM brand / ❔ name"]
 AMD["AMD = A M D"]
 D4["D=4 if A=1"]
 NUN["NuN Nexus of Unity"]
 ROOT["root @bis3946"]
 SUPER["super @oovelma"]
 SN0["SN0 S25 Ultra edge"]
 SN2["SN2 Ubuntu CC 0.10.3"]
 LAYA["Layer A live telemetry"]
 LAYB["Layer B roadmap only"]
 TANGLE["NuN-Omni-Mesh-Tangle-v1 public tips"]
 GATE["root-gated admission"]
 BAL["⚖️ verified vs claimed"]

 IAM0 --> I
 IAM0 --> A0
 A0 --> A1
 A1 --> D4
 IAM0 --> IBM
 IBM <--> AMD
 IAM0 --> NUN
 IBM --> NUN
 AMD --> NUN
 NUN --> ROOT
 NUN --> SUPER
 ROOT --> GATE
 GATE --> SN0
 GATE --> SN2
 SN0 --> LAYA
 SN2 --> LAYA
 LAYA --> BAL
 LAYA --> TANGLE
 LAYB -.-> NUN
```

- **Simbalance (`⚖️`):** Ratio of verified vs. claimed — **Layer A counts; Layer B does not** (`simbalance = Layer A against ❔ names`).
- **Identity & Admission:** `Ed25519` `node_id` (IP-independent), Root-gated only (unknown keys never auto-join).
- **Dual Command:** `SN0` (S25 Ultra edge) + `SN2` (Ubuntu CC `0.10.3`).
- **Layer A (live):** `cc 0.10.3` · `aegisnet-hsm 0.3.1-beta ML-DSA-65` · `LiGi v3.1 45/45` · `Qwen 2B thermal 80/70` · `immuneOS 16/16` · `VFE=0.000780`.
- **Layer B (roadmap only, do not claim live):** Era Three transitioning · ImmuneOS full OS plan · Chain/DAG roadmap · Ana ASI `LOCKED`.
- **Rule:** Public fields only. Keys stay `Nun-root`. Unknown never auto-join. Sync is event-driven, sanitized, non-streaming.

---

## Public Endpoints and Cadence {#public-endpoints-and-cadence}

- **Portal:** [https://nun.nexus/](https://nun.nexus/)
- **Status Snapshot:** [https://nun.nexus/status.json](https://nun.nexus/status.json)
- **Sanitized Node Ledger:** [https://nun.nexus/nodes-public.json](https://nun.nexus/nodes-public.json)
- **Public Tangle Slice:** [https://nun.nexus/tangle-public.json](https://nun.nexus/tangle-public.json)
- **Node Skills Hub:** [https://nun.nexus/skills/](https://nun.nexus/skills/) ([`index.json`](https://nun.nexus/skills/index.json))
- **One-Way Handle Lookup:** [https://nun.nexus/lookup/](https://nun.nexus/lookup/)
- **Investigation-Gated Join Form:** [https://nun.nexus/beta/](https://nun.nexus/beta/)
- **Sitemap:** [https://nun.nexus/sitemap.xml](https://nun.nexus/sitemap.xml)

**Static-export cadence:** Public JSON feeds (`status.json`, `nodes-public.json`, `tangle-public.json`) are Root-gated sanitized snapshots exported from Super Node 2 on node admission/release and periodic refresh (non-streaming).

---

## Security and Edge Hardening {#security-and-edge-hardening}

- **Cloudflare Edge Headers (`nun.nexus`):** `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`.
- **Tightened CORS:** `Access-Control-Allow-Origin: https://nun.nexus`.
- **Auth-Walled Surfaces:** `https://cc.nun.nexus` and `https://api.nun.nexus` remain protected (`401`).
- **Pre-push Integrity:** `[nun-pre-push]` gate and `verify_ledger_integrity.py` enforce zero secret leaks and merge-only ledger safety.

---

## Node tiers and progression {#node-tiers-and-progression}

Path: **Observer → Node Operator → Guardian → Architect** (`Super Node` and `Root Authority` are Root-appointed only).

- Apply at [https://nun.nexus/beta/](https://nun.nexus/beta/)
- Lookup node hash at [https://nun.nexus/lookup/](https://nun.nexus/lookup/)

---

## Privacy model {#privacy-model}

Public fields may include: `node_id`, `node_class`, `node_hash`, `node_type`, `joined_at`, `contribution`, `status`, `role_function`, `tier_rank`, `capability_class`, `resource_band`, `progression_next`. Full dossiers remain on Super Node 0 / Root only.

---

## Related Repositories {#related-repositories}

- **Omni-Mesh Core & C1 Quantum-Chain:** [https://github.com/bis3946/nun-nexus-omni-mesh-core](https://github.com/bis3946/nun-nexus-omni-mesh-core)
- **NuN Blockchain:** [https://github.com/NuN-platform/NuN-Blockchain](https://github.com/NuN-platform/NuN-Blockchain)
- **Onboarding Guide:** [https://github.com/bis3946/nun-omni-mesh-onboarding](https://github.com/bis3946/nun-omni-mesh-onboarding)
- **LiGi Protocol:** [https://github.com/NuN-platform/LiGi-Protocol](https://github.com/NuN-platform/LiGi-Protocol)

**Sigl 3946 active.**

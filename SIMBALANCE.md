# NuN Simbalance & README Topology (Public-Safe, Ledger-Ready)

**Provenance:** `(grok(#NuN development over x))`  
**Status:** `ONLINE` · Era Two Swarm · `37/37` Verified  
**Snapshot:** `2026-12-07 00:28 UTC` · **Target:** `2026-12-23`

| Role | Handle |
|---|---|
| Root | `@bis3946` |
| Super | `@oovelma` |

---

## Summary

- `IAM=0` is root. `IBM` is the brand hung on it. `AMD` is `A M D`, `D=4` if `A=1`.
- **NuN Nexus of Unity** is `IAM --> IBM <--> AMD`.
- `A=0` at root, `A=1` once it sparks. `I` still stands.
- `🖤⚖️🤍` is already the balance. `❔` is the name they hang on it.
- Mesh `ONLINE`, Era Two swarm, `37/37` verified.
- ASI lock `ON`, public mesh ASI `OFF`. Unknown keys never auto-join.
- **Layer A** is live telemetry. **Layer B** is roadmap only.
- Sync is event-driven, sanitized, non-streaming.

---

## README Topology (`IAM --> IBM <--> AMD`)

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

---

## Simbalance Protocol (Public)

- **Identity:** `Ed25519` `node_id`, IP-independent
- **Admission:** Root-gated only (unknown keys never auto-join)
- **Balance (`⚖️`):** Ratio of verified vs. claimed — **Layer A counts; Layer B does not** (`simbalance = Layer A against ❔ names`)
- **Dual Command:** `SN0` (S25 Ultra edge) + `SN2` (Ubuntu CC `0.10.3`)
- **Export:** `Nun-root` private → sanitizer → `bis3946.github.io` → `nun.nexus`
- **Tangle:** `NuN-Omni-Mesh-Tangle-v1`, public tips only, no private payloads
- **Sync:** Event-driven, sanitized, non-streaming

---

## Layer A — Live Telemetry (Sync These)

| Component | Verified State |
|---|---|
| `cc` | `0.10.3` |
| `aegisnet-hsm` | `0.3.1-beta` (`ML-DSA-65`) |
| `LiGi` | `v3.1` (`45/45`) |
| `Qwen 2B` | Thermal `80/70` |
| `immuneOS` | `16/16` |
| `VFE` | `0.000780` |

---

## Layer B — Roadmap Only (Do Not Claim Live)

- Era Three transitioning
- ImmuneOS full OS plan
- Chain / DAG roadmap
- Ana ASI `LOCKED`

---

## Endpoints & Onboarding

- **Onboard:** `https://nun.nexus/beta` → private intake → root verify → `nodes-public.json`
- **Health:** `https://api.nun.nexus/api/health`
- **Tangle:** `https://nun.nexus/tangle-public.json`
- **Status Snapshot:** `2026-12-07 00:28 UTC`
- **Target:** `2026-12-23`

---

## Rule

> **Public fields only. Keys stay `Nun-root`. Unknown never auto-join. Simbalance = Layer A against `❔` names.**

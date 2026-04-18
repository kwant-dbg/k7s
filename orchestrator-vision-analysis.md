# Orchestrator Vision: Critical Analysis

> Generated: 2026-04-18

---

## What's Actually Being Proposed

A new distributed orchestrator that competes with Kubernetes/Nomad but differentiates by making AI agent workloads first-class primitives instead of "just another container."

---

## Where It's Strong

**The core insight is real.** Running an agent inside K8s today is painful. You're duct-taping sidecars for browser runtimes, hand-rolling sandbox policies, bolting on artifact storage, managing session state externally, and none of it composes cleanly. The gap between "sandbox API" (E2B, Modal, Fly Machines) and "full orchestrator" (K8s, Nomad) genuinely exists.

**The workload taxonomy is clean.** Service, Job, Session, Worker, Route, Artifact, Policy — that's a legible object model. It avoids K8s's over-abstraction (Pod vs Deployment vs ReplicaSet vs StatefulSet) while being more structured than Nomad's flat task groups. Good instinct.

**"Agent-native in capabilities, general-purpose at the core"** — this is the right framing. Building an "AI orchestrator" would be a hype trap. Building a general orchestrator that happens to understand agent workload patterns is defensible.

---

## Where It Falls Apart

### 1. Market Position: Wedged Between Giants

**Above you:** Kubernetes has 92%+ enterprise adoption. Nomad has HashiCorp's ecosystem. Both have massive communities, battle-tested schedulers, and years of production hardening.

**Below you:** E2B, Modal, Fly Machines, Railway, Render — all offer "run a thing with good DX" and are well-funded, shipping fast.

**The uncomfortable question:** Who switches from K8s to this? Not enterprises — they've invested millions in K8s tooling, training, and compliance. Not startups — they use managed platforms. The vision says "not a K8s clone" but the workload model *is* a simplified K8s with agent sugar on top. That's a dangerous middle ground — too complex for simple use cases, too immature for serious ones.

### 2. The "Agent Workload" Differentiator Is Thinner Than It Looks

Each individual capability already exists:

| Capability | Existing Solution |
|---|---|
| Sandboxing | gVisor, Firecracker, Kata Containers via K8s RuntimeClass |
| Tool permissions | OPA/Kyverno on K8s |
| Browser access | Browserbase, Steel, Playwright containers as sidecars |
| Network policy | K8s NetworkPolicy, Cilium |
| Model/provider config | Environment variables, ConfigMaps, Secrets |
| Artifact outputs | S3/GCS with presigned URLs, Tekton Results |
| Session persistence | **The one genuinely hard problem** |

The argument is "composing them is painful." True — but composability problems are usually solved by **abstractions on top of existing systems** (Helm charts, operators, CRDs), not by **building a new scheduler from scratch.**

### 3. The Session Primitive Is Underspecified and Terrifying

"Long-lived interactive or stateful execution" is the hardest problem in distributed systems. The vision lists it as a core workload type alongside Service and Job, as if it's comparable in implementation complexity. It isn't.

Sessions imply:
- State migration between nodes
- Checkpoint/restore semantics
- Connection draining and reconnection
- Memory persistence across restarts
- Potentially GPU affinity for model-loaded sessions

This is where Kubernetes *itself* still struggles (StatefulSets are famously painful). The vision doesn't acknowledge this complexity.

### 4. V1 Scope Is Enormous

The described V1 asks for:

- Worker registration (service discovery, heartbeating, failure detection)
- Workload scheduling (bin-packing, placement constraints, preemption)
- Service, Job, AND Session support
- Sandboxed execution
- Log aggregation
- Artifact management
- Policy enforcement
- Traffic routing

That's not a V1. That's Nomad. Each bullet is 3-6 months of hard distributed systems work. A realistic V1 is: **schedule a Job on a registered Worker, capture its output.** Full stop.

### 5. No Moat, No Lock-In, No Network Effect

What prevents Kubernetes from adding an `AgentWorkload` CRD with an operator that composes RuntimeClass + NetworkPolicy + artifact sidecar + session management? Nothing.

The vision has no:
- **Data moat** — no unique dataset
- **Network effect** — workloads don't improve as more people use the platform
- **Ecosystem lock-in** — specs are simple enough to port
- **Regulatory advantage** — nothing compliance-specific

### 6. "Simpler Than Kubernetes" Is a Trap

Every orchestrator project starts with "simpler than K8s." Docker Swarm said it. Nomad said it. Mesos/Marathon said it. The complexity in K8s *comes from real operational requirements*: rolling updates, resource quotas, RBAC, CRDs, admission webhooks. The moment you need these (and you will), you either reimplement them or you're less capable than K8s.

Simplicity at the API layer is achievable. Simplicity at the operational layer is a lie once you're multi-tenant and production-grade.

---

## Feasibility Assessment

| Dimension | Rating | Notes |
|---|---|---|
| Technical feasibility | **Medium** | Each piece is buildable. Composing them into a reliable scheduler is very hard. |
| Team size needed | **5-10 senior distributed systems engineers minimum** | Infrastructure software, not a web app. |
| Time to usable V1 | **12-18 months** if scoped aggressively | Described V1 is more like 24-36 months. |
| Market timing | **Good window, closing fast** | Agent infra is hot but consolidating. 12 months from now big players will have answers. |
| Adoption barrier | **Very high** | Asking teams to replace their orchestrator is the hardest sell in infrastructure. |

---

## What Would Make This Viable

1. **Don't build a scheduler.** Build on top of K8s or Nomad. Create an opinionated control plane that *abstracts* the underlying orchestrator. Get scheduling for free and focus on the agent-native layer.

2. **Pick one workload type and nail it.** Session is the hardest and most differentiated. Trivially easy stateful, interactive, sandboxed sessions that can scale, pause, and resume — that alone is a product.

3. **Target a specific persona.** "Teams that run both apps and agents" is everyone and no one. Pick: AI-native startups? Platform teams at mid-market companies? DevOps teams adding agents to existing stacks?

4. **Ship a CLI + hosted version first.** Nobody will self-host a new orchestrator in 2026. Give them `myctl run --session agent.yaml` against a managed control plane. Prove value before asking for infrastructure commitment.

5. **Define "agent-native" with 3 killer demos.** Not a feature list — actual scenarios where this platform makes something trivially easy that's currently a 2-week project on K8s.

---

## Bottom Line

**The insight is real. The product shape is wrong.**

The gap between sandbox APIs and full orchestrators exists. But filling it with *another full orchestrator* is the most capital-intensive, highest-risk, longest-time-to-market way to address it. You're proposing to rebuild the hardest parts of distributed computing to solve a problem that might be better addressed by a smart abstraction layer on top of what already exists.

The workload model is clean. The design principles are sound. But clean design docs are the easy part — the hard part is convincing anyone to bet their production stack on a new scheduler when K8s exists and the agent-specific gaps are closeable with operators and CRDs.

| Context | Recommendation |
|---|---|
| Side project | Build the Session primitive on top of Firecracker + a simple queue. Shippable and interesting. |
| Startup | Need a specific wedge use case, a hosted offering, and a plan to be useful within 3 months. |
| Internal platform (Yum) | Just build K8s operators. You already have the clusters. |

> **Key insight:** The best infra products don't replace the stack — they make the existing stack do new things. Docker didn't replace Linux, it made Linux namespaces accessible. Terraform didn't replace cloud APIs, it composed them. The winning version of this vision is probably an abstraction *over* K8s/Nomad, not a replacement *of* them.

---

## Learning Path: Build From Scratch vs. On Top Of

If the goal is learning CS fundamentals and distributed systems, building from scratch is the right call.

| Concept | From Scratch | On Top of K8s |
|---|---|---|
| Scheduling algorithms | **Yes — you write them** | No |
| Consensus (Raft) | **Yes — you implement it** | No |
| Network programming | **Yes — raw** | Partial |
| State machines | **Yes — you design them** | Partial |
| Failure detection | **Yes — painful, educational** | No |
| Container runtimes | **Yes, if you go deep** | No |
| Operating K8s in production | No | **Yes — deeply** |

### Recommended Learning Stages

**Phase 1: Toy scheduler from scratch (4-8 weeks)**

- Worker registers with control plane via REST
- Control plane accepts Job submissions ("run this container")
- Simple scheduler picks a worker (round-robin is fine)
- Heartbeats — workers ping, control plane marks dead workers
- Job lifecycle: pending → scheduled → running → completed/failed

**Phase 2: Hit the walls, then read K8s source**

Problems you'll hit and what they teach:
- "Two schedulers claim the same worker" → K8s optimistic concurrency
- "Worker dies mid-job" → K8s controller reconciliation loops
- "Rolling updates" → Deployment internals
- "Route traffic to services" → kube-proxy / Envoy

**Phase 3: Build agent-native layer as a K8s operator**

Now you understand what K8s is doing. Build Service/Job/Session as CRDs + an operator. You'll appreciate the trade-offs because you hit the same problems in Phase 1.

### Resources

| Resource | What It Teaches |
|---|---|
| *Distributed Services with Go* — Travis Jeffery | Builds a distributed system piece by piece |
| Nomad source code | Simpler than K8s, readable Go, clean scheduler |
| *Build an Orchestrator in Go* — Tim Boring | Literally this project |
| Raft paper + etcd source | Consensus fundamentals |

---

## V0 API Design

The minimal working API for the toy version:

```
WORKERS
POST   /workers                   Register a worker
POST   /workers/{id}/heartbeat    Worker says "I'm alive"

JOBS
POST   /jobs                      Submit a new job
GET    /jobs                      List all jobs
GET    /jobs/{id}                 Get job status
DELETE /jobs/{id}                 Cancel a job
```

### Worker Object

```json
{
  "id": "worker-01",
  "address": "192.168.1.10:9090",
  "status": "alive",
  "resources": { "cpus": 4, "memory_mb": 8192 },
  "last_heartbeat": "2026-04-18T12:00:00Z",
  "running_jobs": ["job-abc"]
}
```

### Job Object

```json
{
  "id": "job-abc",
  "status": "running",
  "image": "python:3.12",
  "command": ["python", "scrape.py"],
  "env": { "TARGET_URL": "https://example.com" },
  "resources": { "cpus": 1, "memory_mb": 512 },
  "worker_id": "worker-01",
  "created_at": "2026-04-18T11:59:00Z",
  "started_at": "2026-04-18T12:00:00Z",
  "finished_at": null
}
```

### Job Lifecycle Flow

```
1. POST /jobs            → state: Pending
2. Scheduler loop        → finds worker, assigns job → state: Scheduled
3. Worker picks up job   → starts container → state: Running
4. Container exits       → worker reports back → state: Completed | Failed
```

This is the same core loop inside K8s (API server + etcd + scheduler + kubelet) and Nomad (server + Raft + scheduler + client). You're building the same bones, just smaller.

# Live Architecture Graph (MVP)

## 🚀 Problem

Modern distributed systems are complex, dynamic, and constantly evolving.

Architecture diagrams quickly become outdated.
System dependencies live in:
- Docker compose files
- Kubernetes manifests
- Engineers’ heads
- Slack threads
- Incident reports

When something breaks, teams ask:

- What depends on this?
- What is the blast radius?
- Why is this service critical?
- How are components actually connected?

There is no single, live representation of system structure.

We reason about dynamic systems using static documentation.

This gap causes:
- Slow debugging
- Hidden coupling
- Fragile deployments
- Repeated architectural mistakes

---

## 💡 MVP Goal

This MVP demonstrates a foundational capability:

> Automatically generate a live dependency graph from a system definition and answer impact-related queries.

Given a `docker-compose.yml`, the system will:

1. Parse services and dependencies
2. Build a graph representation
3. Allow querying:
   - What breaks if service X fails?
   - Which services are most critical?
   - What is the dependency chain between A and B?

This is not a monitoring tool.  
This is not observability.

It is a structural reasoning engine for system architecture.

---

## 🧠 Core Concept

- Nodes = Services  
- Edges = Dependency relationships  

The graph becomes a queryable representation of system structure.

---

## 📦 MVP Scope

- Input: `docker-compose.yml`
- Graph: NetworkX (in-memory)
- Queries:
  - Downstream impact analysis
  - Criticality scoring
  - Dependency path discovery
- Interface: CLI

---

## 🔮 Future Vision (Out of Scope for MVP)

- Real-time runtime ingestion
- Kubernetes integration
- Tracing-based dependency discovery
- LLM-assisted architecture reasoning
- Blockchain-backed event anchoring
- Multi-system analysis

---

## 🛠️ Tech Stack

- Python
- PyYAML
- NetworkX
- PyVis (visualization)

---

## 🎯 Why This Matters

As systems grow more distributed and AI-driven, human mental models fail.

We need externalized structural intelligence.

This project explores the first step toward systems that can explain themselves.


---

## 🚧 Status

MVP in development.
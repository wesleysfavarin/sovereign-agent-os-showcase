<p align="center"><img src="assets/banner.svg" alt="SOVEREIGN AgentOS" width="100%"></p>

# SOVEREIGN AgentOS

## Autonomous Intelligence Operating System

SOVEREIGN AgentOS is a local-first reference architecture for orchestrating specialized AI agents, memory, retrieval, tools, browsers, and models under explicit security and hardware constraints.

> **Architecture showcase, not a claim of general intelligence.** This repository contains public documentation only. Capability labels distinguish what is validated in related engineering work from experimental integrations and planned architecture.

## Principles

Local-first intelligence · model independence · data sovereignty · autonomous execution · persistent missions · security-first governance · evidence-driven engineering · hardware efficiency · privacy by design

## Capability matrix

| Capability | Status | Qualification |
|---|---|---|
| Explicit mission lifecycle and task delegation | **Validated** | Demonstrated in the related Forge orchestration implementation |
| Tool execution with deterministic governance | **Validated** | Related Forge evidence; AgentOS-wide integration not claimed |
| Browser and computer-use adapters | **Experimental** | Adapter boundary defined; environment-specific validation required |
| Local inference with Ollama-class runtimes | **Experimental** | Reference integration pattern, not a universal compatibility claim |
| Persistent memory, RAG, and semantic search | **Experimental** | Architecture defined; benchmark evidence pending |
| Model routing and sequential loading | **Experimental** | Designed for constrained hardware; device-specific results pending |
| Hardware-aware scheduling | **Planned** | Policy and telemetry roadmap |
| Offline mission operation | **Planned** | Depends on local models, tools, and cached knowledge |
| Distributed computing | **Planned** | Future secure node orchestration |
| Forge integration | **Planned** | Architectural convergence roadmap |

## Reference environment

The design targets constrained hardware such as an Intel N95 mini PC with 8 GB RAM. Candidate local components include Ollama, OpenCode-compatible tools, small Qwen coder models, and Nomic Embed Text. These are reference choices, not a statement that every combination is validated or simultaneously resident in memory.

## High-level architecture

<p align="center"><img src="assets/architecture.svg" alt="AgentOS high-level architecture" width="100%"></p>

The control plane separates planning, routing, policy, and observability from model runtimes and tools. The memory plane distinguishes working memory, durable mission state, vector retrieval, and evidence provenance. Resource policy can serialize model loading instead of assuming abundant RAM.

## Documentation

- [Architecture](docs/architecture.md)
- [Capability status](docs/capability-status.md)
- [Roadmap](docs/roadmap.md)
- [Limitations](docs/limitations.md)
- [Security policy](SECURITY.md)
- [Interactive showcase](showcase/index.html)

## Intellectual property

Copyright © Wesley S. Favarin. All rights reserved. No open-source license is granted for private SOVEREIGN technology. See [COPYRIGHT.md](COPYRIGHT.md).

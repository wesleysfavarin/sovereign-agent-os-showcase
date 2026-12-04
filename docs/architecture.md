# Architecture

AgentOS is organized into four planes:

1. **Control plane:** mission planner, delegation, model router, policy engine, and observability.
2. **Intelligence plane:** interchangeable local or remote model adapters with explicit capability metadata.
3. **Memory plane:** working context, durable mission state, semantic retrieval, and evidence provenance.
4. **Execution plane:** browser, computer-use, code, API, and MCP-compatible tools behind permission gates.

For constrained hardware, the scheduler should prefer sequential model loading, bounded context, retrieval over full-history replay, quantized models, and pressure-aware cancellation. No scheduler benchmark is published yet.

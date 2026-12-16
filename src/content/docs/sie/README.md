---
title: "SIE — the Systemic Intelligence Engine"
nav_order: 2
---

# SIE — the Systemic Intelligence Engine

The **Systemic Intelligence Engine (SIE)** is the reference implementation of **[GSM](../gsm/README.md)**: the engine that hosts governed definitions, enforces their lifecycle, evaluates Norms, and executes Mechanisms. It sources definitions from external artifacts, starting with code repositories, through a collaborative blackboard, and grounds language models in its governed context. Domain applications such as **[OIP](../oip/README.md)** are built on top of it.

What Kubernetes is to software infrastructures, the Systemic Intelligence Engine is to governed systems: a small, fixed core of primitives, reconciled continuously, with everything domain-specific expressed as typed definitions on top. Start with **[The mental model](mental-model.md)** for the loop that makes this work.

## Products

- **[Definition Manager](definition-manager/README.md)** — the authoritative API, lifecycle enforcer, and store of every governed GSM Definition; the heart of the engine.
- **[Definition Operator](operator/README.md)** — the GSM Definition runtime, evaluating Norms and executing Mechanisms. *Documentation in construction.*
- **[MCP Server](mcp/README.md)** — the Model Context Protocol server giving AI agents governed SIE context. *Documentation in construction.*
- **[Blackboard Manager](blackboard-manager/README.md)** — the collaborative definition-sourcing service, with sealed blackboards, a byte-stable contribution lifecycle, and an append-only audit ledger; every sourced definition enters the model as an evidence-backed DRAFT contribution, so a human remains the trust boundary. *Documentation in construction.*
- **[Code Sourcer](code-sourcer/README.md)** — sources definitions from code repositories, API contracts, and infrastructure, posting them as contributions to the Blackboard Manager. *Documentation in construction.*
- **[LM](lm/README.md)** — the SIE language model: language models trained on GSM / SIE governed context and tested against the same models given any other context. *Documentation in construction.*
- **[OTel Collector](otel-collector/README.md)** — the shared OpenTelemetry collector receiving the traces and logs of the SIE services. *Documentation in construction.*

## Engine capabilities

The capabilities the engine shares across the SIE products — analytics over the governed model and environmental presets — are catalogued in **[Engine capabilities](roadmap.md)**.

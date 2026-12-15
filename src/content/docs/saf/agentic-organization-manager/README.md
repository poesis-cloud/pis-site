---
title: "SAF Agentic Organization Manager"
nav_order: 5
nav_section: Products
---

# SAF Agentic Organization Manager

The **SAF Agentic Organization Manager** is the one tool that builds, integrates and runs an agentic organization. A builder uses it, and so do the people and the pipelines of a team that runs an organization, and the organization's own agents, when it develops itself. The organization's plugin carries it: whoever installs an organization has its manager.

---

## What it does, phase by phase

| Phase | Commands | What they do |
|---|---|---|
| [Build](../agentic-organization-lifecycle/build/README.md) | [`generate`](../agentic-organization-lifecycle/build/generate.md), [`validate`](../agentic-organization-lifecycle/build/validate.md), [`test`](../agentic-organization-lifecycle/build/test.md), [`package`](../agentic-organization-lifecycle/build/package.md), [`publish`](../agentic-organization-lifecycle/build/publish.md) | Write every constituent of an organization from what defines it, check it against the contracts of the harness, run every workflow end to end on a scripted model, package one plugin, publish it. `saf build` alone validates, tests and packages, on each pull request. |
| [Integrate](../agentic-organization-lifecycle/integrate/README.md) | [`contextualize`](../agentic-organization-lifecycle/integrate/contextualize.md), [`cognify`](../agentic-organization-lifecycle/integrate/cognify.md), [`test`](../agentic-organization-lifecycle/integrate/test.md) | Write your team's tool registry, which binds each context tool to the steps that use it, and its model registry, which rates your intelligence models; try the organization with your tools and your models. |
| [Run](../agentic-organization-lifecycle/run/README.md) | [`workspace`](../agentic-organization-lifecycle/run/workspace.md), [`observe`](../agentic-organization-lifecycle/run/observe.md), [`feedback`](../agentic-organization-lifecycle/run/feedback.md) | Create, join and manage your team's workspace; read what the runs of the whole team did and recover a run that stopped; take what the runs show back to Build. |

Every command takes the same options (`--json`, `--dry-run`, `--yes`) and ends with 0 when it did its job, 1 when it found something to fix, and 2 when it could not run. A person and a pipeline run every command; an agent never runs `workspace` and never writes a registry.

## What it holds

- **To build:** the generators, the patterns and the skeleton of an organization, the import of a published organization as a seed; validation and static analysis; a test kit with a scripted model; the packager, which makes the organization's one plugin, carrying the organization, the harness, the Host Adapter and the manager itself; publication.
- **To integrate:** your team's tool registry and model registry, which lie in its workspace.
- **To run:** the workspace, from its creation to its recovery; the shared logs of the runs, their replay and recovery; publishing the organization again once a change is merged.

## Modules and extensions

Each command of a phase is a module of the manager, served by one command of its command line: `saf build package` is the Package module. Every module can be extended. An extension of a module is a Python library that implements a Python interface the module defines: the module depends on that interface, never on an extension. Each AI assistant, for example, is an extension of Package, which the [Host Adapter](../agentic-harness/README.md#the-host-adapter) provides. The manager is written in object-oriented Python.

## In this section

- **[Features](features.md)**: what the manager does, step by step.

## In the SAF solution

| Product | Role |
|---|---|
| [SAF Agentic Organization](../safe-agentic-organization/README.md) | the ready-made SAFe organization, built with SAF |
| [SAF Agentic Harness](../agentic-harness/README.md) | the engine that resolves, checks and records every step and every write |
| **SAF Agentic Organization Manager** (this product) | the tool that builds, integrates and runs an organization |
| [SAF Host Adapter](../agentic-harness/README.md#the-host-adapter) | adapts SAF to every host, each AI assistant an organization runs in |

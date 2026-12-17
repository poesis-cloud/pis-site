---
title: "SAF Agentic Organization Manager"
nav_order: 5
nav_section: Products
---

# SAF Agentic Organization Manager

The **SAF Agentic Organization Manager** is the one tool that builds, integrates and runs an agentic organization. A builder uses it, and so do the people and the pipelines of a team that runs an organization, and the organization's own agents, when it develops itself. It is a Python package installed on its own: by whoever builds, by the CI, and where agents use it. A team declares it in its tool registry and binds it to the steps that need it, those of autopoiesis for example; agents reach it nowhere else. An organization declares the versions of the manager it works with, and a manager outside them refuses it. Its repository is [`poesis-cloud/saf-agentic-organization-manager`](https://github.com/poesis-cloud/saf-agentic-organization-manager).

---

## What it does, phase by phase

| Phase | Commands | What they do |
|---|---|---|
| [Build](../agentic-organization-lifecycle/build/README.md) | [`generate`](../agentic-organization-lifecycle/build/generate.md), [`validate`](../agentic-organization-lifecycle/build/validate.md), [`test`](../agentic-organization-lifecycle/build/test.md), [`package`](../agentic-organization-lifecycle/build/package.md), [`publish`](../agentic-organization-lifecycle/build/publish.md) | Write every constituent of an organization from what defines it, check it against the contracts of the harness, run every workflow end to end on a scripted model, package one plugin, publish it. `saf build` alone validates, tests and packages, on each pull request. |
| [Integrate](../agentic-organization-lifecycle/integrate/README.md) | [`contextualize`](../agentic-organization-lifecycle/integrate/contextualize.md), [`cognify`](../agentic-organization-lifecycle/integrate/cognify.md), [`test`](../agentic-organization-lifecycle/integrate/test.md) | Write your team's tool registry, which binds each context tool to the steps that use it, and its model registry, which rates your intelligence models; try the organization with your tools and your models. |
| [Run](../agentic-organization-lifecycle/run/README.md) | [`workspace`](../agentic-organization-lifecycle/run/workspace.md), [`observe`](../agentic-organization-lifecycle/run/observe.md), [`feedback`](../agentic-organization-lifecycle/run/feedback.md) | Create, join and manage your team's workspace; read what the runs of the whole team did and recover a run that stopped; take what the runs show back to Build. |

Every command takes the same options (`--json`, `--dry-run`, `--yes`) and ends with 0 when it did its job, 1 when it found something to fix, and 2 when it could not run. A person and a pipeline run every command; an agent never runs `workspace` and never writes a registry.

## What it holds

- **To build:** the generators, the patterns and the skeleton of an organization, the import of a published organization as a seed; validation and static analysis; a test kit with a scripted model; the packager, which makes a plugin for each AI assistant named, carrying the organization, the harness and that assistant's host adapter; publication.
- **To integrate:** your team's tool registry and model registry, which lie in its workspace.
- **To run:** the workspace, from its creation to its recovery; the shared logs of the runs, their replay and recovery; publishing the organization again once a change is merged.

## Modules and extensions

Each command of a phase is a module of the manager, served by one command of its command line: `saf build package` is the Package module. Every module can be extended. An extension of a module is a Python library that implements a Python interface the module defines: the module depends on that interface, never on an extension. Each AI assistant, for example, is a host: its [host adapter](../agentic-harness/README.md#host-adapters) is an extension of the manager, in a repository of its own, used by Package and by the other modules that need the host. The extensions Poesis writes, the host adapters among them, are part of the manager, not products of their own. The manager is written in object-oriented Python.

A command chooses its extensions by flags only, for example `saf build package --host claude-code --host github-copilot`: nothing is declared in advance. A module opens a point of extension only where its use cases show value: today a host (Package, both Tests, Contextualize, Cognify and Workspace), a Git platform (Workspace, GitHub first), a marketplace (Publish, a marketplace in a Git repository first) and rules (Validate, the manager's own analysis first).

## In this section

- **[Features](features.md)**: what the manager does, step by step.

## In the SAF solution

| Product | Role |
|---|---|
| [SAF Agentic Organization](../safe-agentic-organization/README.md) | the ready-made SAFe organization, built with SAF |
| **SAF Agentic Organization Manager** (this product) | the tool that builds, integrates and runs an organization |
| [SAF Agentic Harness](../agentic-harness/README.md) | the engine that resolves, checks and records every step and every write |
| SAF Agent | the native runtime of SAF, a Python host of the Agentic Harness |

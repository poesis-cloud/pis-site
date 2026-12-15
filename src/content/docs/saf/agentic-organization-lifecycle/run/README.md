---
title: "Run"
nav_order: 3
---

# Run an agentic organization

Run the organization on real work, and let it develop itself from what its runs show: your team runs it in its AI assistant, in its workspace, and the run phase has three steps, workspace, observe and feedback. How a run executes, from a request to its human gate, is its use, not its management: [Running workflows](../../usage.md).

> An organization is built, integrated and run with one tool, the organization manager, which the organization's plugin carries.

## 1. Workspace

Create your team's workspace, the Git repositories that hold the organization, its artifacts and your registries; bring your members in, send each run's work at its human gate, and attach the code repositories your agents deliver code to. A person or a pipeline runs it, never an agent. [`saf run workspace`](workspace.md)

## 2. Observe

Read what the runs of the whole team did, understand a refusal, see what a step that did not pass wrote, and recover a run that stopped. [`saf run observe`](observe.md)

## 3. Feedback

What the runs show goes back to [Build](../build/README.md): the organization's own workflows record the pain points and propose a change, two people decide, and your team's plugin is built and published again. The organization develops itself, from the processes you started with, as they were. [`saf run feedback`](feedback.md)

## Options of every command

| Option | What it does |
| --- | --- |
| `--workspace <folder>` | The workspace to work on; by default, the folder you are in. |
| `--json` | Writes the result as JSON, for a pipeline or for an agent. |
| `--dry-run` | Shows what the command would change, as a difference, and changes nothing. |
| `--yes` | Asks nothing: for a pipeline. |

A command ends with 0 when it did its job, 1 when it found something to fix, and 2 when it could not run. Your agents may run observe and feedback, never workspace: an organization that develops itself takes its own changes back to Build with them.

> SAF, the open source Systemic Agentic Framework, ends every workflow at a person's decision: nothing is accepted until a person decides. [Its limits](../../agentic-harness/limitations.md).

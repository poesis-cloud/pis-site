---
title: "SAF Agentic Harness Features"
nav_order: 1
---

# SAF Agentic Harness Features

What the harness does, feature by feature. Where its controls stop is in [Limits](limitations.md).

---

| Feature | What it does |
|---------|--------------|
| Workflow & step resolution | `resolve-step` deduces the workflow instance and its next eligible step from the logs alone; a failed step is resolved again |
| Skill & instruction injection | Workflow instructions and skills injected into the orchestrator session, step instructions and skills into each worker session, when they open |
| LLM resolution | `resolve-step-model` scores the models of your team's model registry against each step's capability weights; the host's adapter binds the profile to the host's model and refuses a registry it cannot bind |
| Condition checks | Preconditions gate the dispatch; delivery and postconditions decide the step outcome; a typed [condition language](conditions.md) checked when the configuration loads |
| Organization contracts | A contract for every kind of constituent of an organization, its agents, skills, instructions, workflows, artifact kinds, access control list and workspace layout, which [Validate](../agentic-organization-lifecycle/build/validate.md) checks; and for your team's tool registry and model registry, which only Integrate writes |
| A workspace of Git repositories | The organization's repository and the other repositories of the workspace, those your agents deliver code to included, all held to the same rules, whose consistency the harness ensures ([Workspace](../agentic-organization-lifecycle/run/workspace.md)); what differs from one to another is the paths of the layout each holds, typed or free; every step produces an artifact there, and conditions read nothing else |
| Tools bound to each step | At each step, the instructions and skills of the tools your team's tool registry binds to it ([Contextualize](../agentic-organization-lifecycle/integrate/contextualize.md)); the agent calls only its own tools, the harness's commands and those tools, every other refused, a program run in the shell included; in a bound tool, the harness checks, reads and undoes nothing |
| Agent write authorization | Every write into the workspace authorized per path and per action, creation, update or deletion, against the access control list |
| Artifact validation | The writes of one tool call validated as one set against JSON Schema contracts; a valid set becomes one commit on the step ref, an invalid one is reverted whole; the workspace branch receives one commit per step |
| Step transactions | Step refs, artifact locks, and promotion of a passing step instance as one commit, by one compare-and-swap ([Write governance](write-governance.md)) |
| Logging | One append-only JSONL log per orchestrator or worker session; one entry per completed function call |
| Shared logs | The logs of every session shared in full, for [Observe](../agentic-organization-lifecycle/run/observe.md) |
| Recovery | `workflow-instance-busy` names the holding orchestrator session and prints the `end-session` command that releases the workflow instance |
| Host adapters | One for each host, an extension of the organization manager in a repository of its own, carried by the organization's plugin for that host, with no file of any AI assistant in the harness: one for GitHub Copilot, for the Copilot CLI, the GitHub Copilot app and VS Code (Session Target: Copilot), one for Claude Code, and one for each other AI assistant |

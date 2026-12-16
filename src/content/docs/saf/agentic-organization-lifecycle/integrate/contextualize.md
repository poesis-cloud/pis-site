---
title: "Contextualize"
nav_order: 1
---

# Contextualize

`saf integrate contextualize` writes your team's tool registry, `tool-registry`: the context tools your team uses, your tracker, your code host, a tool of your AI assistant, a program run in the shell, each bound to the steps that use it, with its instructions and its skills. The organization does not change: it names no tool, not even by its function.

```bash
saf integrate contextualize <command> [options]
```

## What you can do with it

- **Bind a tool to steps.** `saf integrate contextualize add tracker --mcp-server jira --step delivery/plan-sprint --step delivery/review-sprint --instruction ./tools/jira.md --skill jira-search` binds your tracker to two steps of the delivery workflow. A tool is reached one of three ways: an MCP server, by the name your team's AI assistants give it (`--mcp-server`); a tool of the AI assistant itself (`--host-tool`); or a program run in the shell (`--program`).
- **Say how to use it.** A tool comes with its instructions and its skills, which say how to use the tool, never what a step delivers: that stays the organization's. At each step bound to the tool, the harness gives the step's agent these instructions and skills; whether the agent uses the tool there is its own judgment.
- **Keep everything else out.** At a step, an agent calls only its own tools, the harness's commands and the tools the registry binds to that step: the harness refuses any other, a program run in the shell included. An agent gets a tool only at the steps it owns. The organization manager is one of these tools: declare it as a program and bind it to the steps that need it, those of autopoiesis for example.
- **Keep it tidy.** `list`, `edit` and `remove` change the registry only. A binding that does not resolve, a step, an instruction or a skill the registry names and cannot find, is refused.

## Options

| Option | What it does |
| --- | --- |
| `add <tool>` | Writes a tool into the registry under this name, and asks for what the options do not give. |
| `--mcp-server <name>` | The tool is an MCP server, under the name your team's AI assistants give it. |
| `--host-tool <name>` | The tool is a tool of the AI assistant itself. |
| `--program <name>` | The tool is a program run in the shell: the harness lets the shell launch it at the steps bound to it, and no other. |
| `--step <workflow>/<step>` | A step the tool is bound to; repeat it for each step. |
| `--instruction <file>`, `--skill <slug>` | The instructions and skills the agent gets with the tool, at each step bound to it. |
| `--from <file>` | Reads a whole entry from a file. |
| `list`, `edit <tool>`, `remove <tool>` | Read and change the registry. |

## What you get

Your team's tool registry, in your team's [workspace](../run/workspace.md) beside its marker, `.saf/workspace.yaml`, read by the harness as committed. It is your team's, not the organization's: Build never reads it, and neither a generation, nor a later version of the seed, nor an agent writes it.

## Then

[Cognify](cognify.md): rate your intelligence models.

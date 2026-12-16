---
title: "Contextualize"
nav_order: 1
---

# Contextualize

`saf integrate contextualize` sets up the workspace of an organization, the Git repositories of its artifacts, for you and your team. It also registers your context tools, your tracker, your wiki, your code host, for the steps that need them.

```bash
saf integrate contextualize <command> [options]
```

The **workspace** is a set of Git repositories of the organization's own, apart from code: one, or several when the organization needs them. It holds the artifacts of the organization, the organization itself included. Every step delivers an artifact there, and the harness checks every write before it is made.

Your **context tools** are the MCP servers of your environment: a tracker, a wiki, a code host. They stay outside the workspace. Agents read and write in them as they want, and the harness checks, reads and undoes nothing there. A step whose work is in a tool delivers an artifact that records it: a step that opens a pull request delivers a code change that names it. Records in a tool can also be derived from an artifact, and an artifact from records, each by a step.

## What you can do with it

- **Set up the workspace.** `workspace create` makes a Git repository of its own, apart from code, imports the organization as its starting point, and writes the settings that propose the plugin to whoever opens it; `workspace share --remote <url>` pushes it.
- **Check the artifacts on each change.** A pipeline runs the checks of the harness on every artifact of the workspace, on each pull request, and a hook can warn before a commit.
- **Bring your team in.** A member joins from the workspace itself, fork, clone, open, or with `workspace join <url>`; `workspace status` says what is missing, if anything.
- **See where your environment plugs in.** `saf integrate contextualize needs` lists every context need the steps declare, work items, source code, architecture knowledge, and the tool that supplies each, or none yet.
- **Register a tool.** `saf integrate contextualize add backlog --mcp-server atlassian --scope site=acme.atlassian.net --scope project=PAY --needs work-items` registers your tracker for the steps that need work items: the MCP server agents reach it through, the part of it the organization works in, which agents are told, and the needs it supplies. A registration can also come whole from a file, with `--from`.
- **Give a tool its skills and instructions.** The skills and instructions specific to a tool are registered with it: agents receive them at the steps that use the tool, and at no other.
- **Keep it tidy.** `list`, `edit` and `remove` change the registry only; the organization does not change. A registration that does not resolve, a need, a step, a skill, an instruction, is refused.

## Options

| Option | What it does |
| --- | --- |
| `workspace create`, `share`, `join`, `status` | Set up the workspace, share it, join it, check it. |
| `add <slug>` | Registers a tool under this name, and asks for what the options do not give. |
| `--from <file>` | Reads a whole registration from a file. |
| `--mcp-server <name>` | The MCP server agents reach the tool through. |
| `--scope <key>=<value>` | The part of the tool the organization works in: a site, a project, a repository. |
| `--needs <need>` | The context needs the tool supplies. |
| `--skill <slug>`, `--instruction <slug>` | The skills and instructions agents receive with the tool. |
| `--step <workflow>/<step>` | Gives the tool to one step directly: the exception. |
| `list`, `needs`, `edit <slug>`, `remove <slug>` | Read and change the registry. |

## What you get

A workspace your team can join, where every step delivers its artifact; and the registry of your context tools, each with the part of it the organization works in, the needs it supplies, and its skills and instructions.

## Then

[Cognify](cognify.md): rate your intelligence models.

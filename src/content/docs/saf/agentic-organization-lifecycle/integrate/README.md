---
title: "Integrate"
nav_order: 2
---

# Integrate an agentic organization

Fit an organization to your environment before your team runs it, in three commands: the context tools bound to its steps, the intelligence models it uses, and a test. The organization itself does not change: the two registries Integrate writes are your team's, in its [workspace](../run/workspace.md). Your team's members integrate nothing: they run the organization as it was integrated.

> An organization is built, integrated and run with one tool, the organization manager, which the organization's plugin carries.

## 1. Contextualize

Write your team's tool registry: your tracker, your code host, a tool of your AI assistant or a program of the shell, each bound to the steps that use it, with the instructions and skills its agent gets there. Every other tool is refused. [`saf integrate contextualize`](contextualize.md)

## 2. Cognify

Write your team's model registry: the intelligence models you use, rated on the capabilities the harness exposes, by your own judgment. No catalog is imposed. [`saf integrate cognify`](cognify.md)

## 3. Test

Try the organization with your tools and your models before your team runs it. [`saf integrate test`](test.md)

## Options of every command

| Option | What it does |
| --- | --- |
| `--org <folder>` | The organization to work on; by default, the folder you are in. |
| `--json` | Writes the result as JSON, for a pipeline. |
| `--dry-run` | Shows what the command would change, as a difference, and changes nothing. |
| `--yes` | Asks nothing: for a pipeline. |

A command ends with 0 when it did its job, 1 when it found something to fix, and 2 when it could not run. A person or a pipeline runs them: no agent writes the registries.

> SAF, the open source Systemic Agentic Framework, ends every workflow at a person's decision: nothing is accepted until a person decides. [Its limits](../../agentic-harness/limitations.md).

## Then

- [Run it](../run/README.md) on real work.

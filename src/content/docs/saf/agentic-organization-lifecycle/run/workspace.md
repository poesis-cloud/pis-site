---
title: "Workspace"
nav_order: 1
---

# Workspace

`saf run workspace` creates, joins and manages your team's workspace: a set of Git repositories whose consistency the harness ensures. A person or a pipeline runs it, between the steps of a workflow; an agent never does.

```bash
saf run workspace <command> [options]
```

It holds:

- **The organization, in a repository of its own.** When it comes from a seed, that repository is a fork of the seed's, with its history: your team makes the organization its own there, and diverges from it by design.
- **The artifacts of the organization,** what every step produces: every step delivers one commit of its artifacts into the workspace, even when its work is done in a tool. One repository holds them, or several when the organization needs them.
- **Your team's two registries,** the [tool registry](../integrate/contextualize.md) and the [model registry](../integrate/cognify.md), beside the workspace's marker, `.saf/workspace.yaml`.
- **The code your agents deliver,** in repositories declared like any other: every repository of the workspace is held to the same rules. What differs from one to another is the paths of the layout each holds, typed for artifacts or free for files of any form, and one repository may hold both.

Your context tools, your tracker, your code host, your MCP servers, stay outside it: the harness lets an agent call only those bound to its step, and answers for nothing in them.

## What you can do with it

- **Create it.** `saf run workspace create --from <seed>` makes your team's central workspace: the organization's repository as a fork of the seed's, its marker with the version of the organization it expects, the settings that propose the organization's plugin to whoever opens it, a pipeline that runs the checks of the harness on each pull request, and a hook that can warn before a commit.
- **Bring your team in.** Each member has a fork of the central workspace and a copy of it: `saf run workspace join <url>`. `status` says what is missing, if anything.
- **Work run by run.** Each run has a branch of its own, with its pull request to the central workspace; `send` sends the work at each human gate, and `sync` brings in what the central workspace received since.
- **Add a repository.** `saf run workspace add acme/payments-api --free 'src/**' --free 'tests/**' --artifact 'docs/adr/<adr>.md'` declares a repository in the workspace, and creates it if it does not exist yet, with the paths of the layout it holds: agents write freely under `src/` and `tests/`, an architecture decision under `docs/adr/` is an artifact, checked like any other, and every other path, `.github/workflows/` for example, is refused to agents. A repository for the organization's artifacts is added the same way, with the folders of the layout it holds.
- **Recover and migrate.** `locks`, `release <lock>` and `prune` show and free what an interrupted session left in the workspace; `migrate` moves the workspace to the layout of a new version of the organization.

## Options

| Option | What it does |
| --- | --- |
| `create --from <seed>` | Creates the central workspace, the organization's repository forked from the seed's. |
| `join <url>` | Makes your fork of the central workspace, and your copy of it. |
| `send`, `sync` | Sends the work of a run at its human gate; brings in the central workspace. |
| `add <repository>` | Declares a repository in the workspace, and creates it if it does not exist yet. |
| `--free <pattern>`, `--artifact <pattern>` | With `add`, a path agents write freely, a path that holds an artifact; every other path is refused. `*` matches within a segment, `**` only ends a free path, and an artifact path prevails over a free one. |
| `status`, `check` | Say what is missing; run the checks of the harness on the workspace. |
| `locks`, `release <lock>`, `prune`, `migrate` | Free what interrupted sessions hold; move the workspace to a new version of the organization. |

## What you get

A workspace your whole team works in, each run on its branch, its work sent at each human gate; the organization in a repository of its own, and its artifacts, your registries and your code in the repositories of the workspace, all held to the same rules.

## Then

[Observe](observe.md): read what the runs of your team did.

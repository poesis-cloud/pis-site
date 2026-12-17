---
title: "Package"
nav_order: 4
---

# Package

`saf build package` makes one plugin for each AI assistant a `--host` flag names, carrying your organization, the harness and that assistant's host adapter: your users install nothing else to run it.

```bash
saf build package --host <host> [--host <host>…] [options]
```

## What you can do with it

- **Ship one plugin.** It carries your organization, the harness and the assistant's host adapter, at the versions it pins and records in the package.
- **Describe the organization once.** Its manifest holds its name, its version, its license and the versions of the harness and of the manager it accepts; every package comes from that one source.
- **Name the assistants.** `--host github-copilot` builds one package; repeat the flag for several. Nothing in your organization names an assistant. A new assistant changes nothing in your organization.
- **Add a host.** Each AI assistant, a host for the harness, has its own [host adapter](../../agentic-harness/README.md#host-adapters), an extension of the manager in a repository of its own: it extends Package and the other modules that need the host, and provides the host's binding at run time, both from one description of the host. Package takes an extension only once it has passed its conformance kit, and checks that the content of your organization comes out of it unchanged.
- **Trust what you ship.** A version that differs from the manifest's is refused, and the same source gives the same bytes: `--verify` builds again and compares.
- **Try it before you publish.** `--install` installs the package in your own AI assistant.

## Options

| Option | What it does |
| --- | --- |
| `--host <host>` | An AI assistant to build a package for; repeat it for several. |
| `--version <version>` | The version to package; refused when it differs from the manifest. |
| `--output <folder>` | Where the packages go; by default, `dist/`. |
| `--verify` | Builds again and checks that the bytes are the same. |
| `--install` | Installs the package in your own AI assistant. |

## What you get

One package for each AI assistant, with its checksum and the versions it carries.

## Then

[Publish](publish.md) the organization.

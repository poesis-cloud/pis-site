---
title: "Observe"
nav_order: 2
---

# Observe

`saf run observe` reads what the runs of your team did, explains what the harness refused, lists the steps that did not pass, and recovers a run that stopped. The journals are shared in full, and it derives no report from them.

```bash
saf run observe <command> [options]
```

## What you can do with it

- **Read every run.** `saf run observe logs` reads the journals of every member's runs, shared in full in one place; `--member`, `--workflow`, `--step` and `--since` narrow them.
- **Understand a refusal.** `saf run observe explain <code>` gives the cause of a refusal and its fix.
- **Know what did not pass.** `saf run observe not-passed` lists the steps that did not pass: the harness discarded what they wrote into the workspace, and no other step builds on them. What a step did in one of your tools stays there: the harness answers for nothing in a tool.
- **Reproduce a failure.** `saf run observe replay <run>` replays a journaled run on a scripted model, step by step.
- **Recover.** `saf run observe recover <run>` resumes an interrupted workflow; what an interrupted session left in the workspace, [`saf run workspace`](workspace.md) frees.

## Options

| Option | What it does |
| --- | --- |
| `logs` | Reads the shared journals. |
| `--member <member>`, `--workflow <name>`, `--step <name>`, `--since <date>` | Narrow the journals. |
| `explain <code>` | Gives the cause and the fix of a refusal. |
| `not-passed` | Lists the steps that did not pass. |
| `replay <run>` | Replays a run on a scripted model. |
| `recover <run>` | Resumes an interrupted workflow. |

## What you get

The runs of your team as they happened, the reason for each refusal, the steps that did not pass, and runs back in working order.

## Then

[Feedback](feedback.md): what the runs show goes back to Build.

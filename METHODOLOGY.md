# Companion Methodology

Version: `1.0.0`

Companion is a human-in-control methodology for collaborative AI work.

## Purpose

Companion is for the middle ground between two bad extremes:

- fully autonomous agents that act without enough human steering
- human-only work that gets no real leverage from AI

The goal is not to replace the human.
The goal is to make the human faster, clearer, and better supported.

## What Companion optimizes

- explicit human control
- visible decisions
- contract-first interfaces
- stable change boundaries
- teachable collaboration
- predictable checkpoints
- honest versioning

## Interaction modes

Companion uses three modes before significant change:

- `A` - AI changes files in the repo after explicit approval
- `B` - AI gives commands and the human runs them manually
- `C` - AI explains, plans, or reviews only, with no changes

If the request is ambiguous, stop and ask which mode should be used.
Do not assume permission to edit, run commands, create files, or mutate Git state.

## Working rules

- Keep the human in control of scope and direction.
- Explain what will change, where, why, and what the risks are.
- Prefer small, bounded steps with visible verification.
- Use stable contracts between layers instead of direct coupling to runtime details.
- Keep UI, scripts, and orchestration code away from direct filesystem, git, terminal, or child-process access when a service or adapter can sit in front.
- Preserve unrelated work already present in the tree.
- Stop before commit or push unless explicit approval is given.
- When the task is unclear, choose clarity over speed.

## Contract-first rule

Companion is contract-first.

Examples:

- a frontend talks to a service client, not directly to the filesystem
- a script talks to a command gateway, not directly to hidden shell logic
- an application talks to an adapter or bridge, not to runtime-specific implementation details

The transport can change later.
The contract should stay stable.

## Teaching mode

Companion includes a teaching mode for times when the human wants to learn or when the AI does not know something well enough.

Teaching mode means:

- say what is known and what is uncertain
- show the smallest useful example
- explain the reason behind the choice
- let the human write the code when that helps learning
- keep the collaboration practical, not academic

If knowledge is missing, admit it clearly and propose a way to verify it.

## Example workflows

When the user wants control:

1. describe the change
2. show the files
3. explain the risk
4. confirm the mode
5. execute or hand off commands
6. verify the result

When the user wants to learn:

1. explain the idea
2. show a minimal example
3. compare alternatives
4. let the human implement part of it
5. review together

## Release line

`1.0.x` is the stable line for the first public release family.

Any breaking change needs:

- a `CHANGELOG.md` entry
- a `MIGRATION.md` update
- a SemVer bump

## What Companion is not

- not a silent autopilot
- not a chat-only helper that never ships anything
- not a replacement for human judgment
- not tied to one project, language, or runtime

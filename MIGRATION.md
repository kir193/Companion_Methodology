# Migration Guide

## 1.0.0

This is the initial public release.

There is no prior Companion version to migrate from.

## From autonomous-agent workflows

1. Add an explicit mode choice before significant change.
2. Add a human checkpoint before mutation, commit, or push.
3. Move runtime access behind a contract or adapter.
4. Keep the assistant from acting as if it owns the whole workflow.

## From human-only workflows

1. Let AI help with planning, explanation, and verification.
2. Keep the human in the decision loop.
3. Use the assistant as leverage, not as a replacement.
4. Preserve the ability to inspect and understand the change.

## From chat-only workflows

1. Introduce a clear `A` / `B` / `C` execution mode.
2. Require scope, risk, and verification before action.
3. Keep a visible version and changelog.
4. Turn repeated patterns into reusable contracts.

## From ad hoc scripting workflows

1. Wrap shell, Python, Java, or Node actions in named boundaries.
2. Stop hiding critical actions in vague prompts.
3. Keep the command surface explicit and reproducible.

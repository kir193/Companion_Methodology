# Companion_Methodology

Companion is a human-in-control methodology for pair work with AI.

Current version: `1.0.0`

It sits between two extremes:

- autonomous agents that move fast but can drift from intent
- human-only workflows that stay controlled but leave AI leverage unused

Companion keeps the human in charge and lets AI help with:

- planning
- explaining
- implementing
- checking
- teaching

Start here:

- `METHODOLOGY.md`
- `CHANGELOG.md`
- `MIGRATION.md`
- `ROADMAP.md`
- `PUBLIC_OVERVIEW.md`
- `PUBLIC_OVERVIEW_RU.md`
- `AGENTS.md`

## Core loop

1. Choose the interaction mode.
2. Agree on scope and output.
3. Work through contracts, not hidden runtime details.
4. Check the result together.
5. Keep the version history honest.

## Typical command surfaces

PowerShell:

```powershell
npm run dev
npm run build
git status
```

Python:

```powershell
python -m pytest
python -m pip install -r requirements.txt
```

Java:

```powershell
./mvnw test
./gradlew test
```

Node:

```powershell
npm run test
pnpm test
```

# ImpactLens

AI-powered, read-only code change impact analyzer for Claude Code. See what your changes could break before they reach production.

## Install

```
/plugin marketplace add vasanthmarshal/developer-toolbox
/plugin install impact-lens@developer-toolbox
```

## Use

In any git repository with changes:

```
/impact-lens:analyze-impact
```

Optionally pass a base branch, commit range, or focus: `/impact-lens:analyze-impact main`.

## What you get

A structured report with confirmed findings (with file and line evidence), potential risks, assumptions, dependency impact, state/data consistency, API compatibility, concurrency and retry scenarios, and recommended regression tests.

## Safety

- Read-only: no edits, builds, tests, DB queries, or network calls.
- Tools limited to file reads, search, and read-only git.
- Instructed never to open or print `.env` files, keys, or credentials.

See [SECURITY.md](../../SECURITY.md) for details and recommended extra protection.

Language-agnostic: discovers your stack from the repository itself.

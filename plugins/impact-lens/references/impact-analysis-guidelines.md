# ImpactLens analysis guidelines

## What to investigate by project type

| Project type | Investigate |
| --- | --- |
| Node.js | Functions, services, API routes, async operations, promise/error handling |
| React / frontend | Components, hooks, state, props, API consumers, effects |
| Python | Functions, classes, imports, ORM/database operations, decorators |
| Java / Kotlin | Methods, interfaces, services, transactions, DI wiring |
| C / C++ | Functions, class dependencies, pointers, object lifecycles, ABI |
| Go | Functions, interfaces, goroutines, channels, shared state |
| Other | Available source structure, references, and dependencies |

Use the repository's existing conventions, build tools, and test layout.

## Checklist

- Changed signatures, return values, error types, defaults
- Callers and transitive dependents
- Schema, migration, and serialization changes
- Cache keys, invalidation, TTLs
- Config / env-var names (names only; never read values from env files)
- Existing records and in-progress transactions
- Concurrency, idempotency, retries, ordering
- Backward compatibility (old clients, queued messages, stored data)
- Feature flags, rollout, rollback

## Report template

```
# ImpactLens Analysis

Changed files: N | Related files analyzed: N
High: N | Medium: N | Low: N

## Findings
### [High|Medium|Low] <title>  (Confirmed | Potential risk | Assumption)
<what could break and why>
Evidence: path:line
Affected files: ...
Recommendation: ...

## Dependency impact
## State and data consistency
## API compatibility
## Concurrency and retry scenarios
## Recommended regression tests
## Not analyzed / assumptions
```

Sensitive files that changed are listed by path only, never with contents.

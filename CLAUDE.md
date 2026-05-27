# ast-index Rules

All commands: `ast-index <command>`

## Before First Search

Before the first code search in this repository:

1. Run `ast-index stats`
2. If ast-index says `Index not found` or the index is stale, run `ast-index rebuild --experimental-fast-rebuild`
3. Retry the ast-index command that failed
4. Only fall back to Grep if ast-index still returns no useful result after the index is available

## Keep Index Up to Date

After pulling fresh trunk or rebasing, run `ast-index update`.

## Mandatory Search Rules

1. **ALWAYS use ast-index FIRST** for any code search task
2. **NEVER duplicate results** - if ast-index found results, that IS the complete answer
3. **DO NOT run grep** after ast-index returns results
4. If ast-index says `Index not found`, build the index with `ast-index rebuild --experimental-fast-rebuild` and retry
5. Use Grep ONLY when ast-index returns empty or for regex/string literal search

## Mandatory Read Rules

1. **ALWAYS run `ast-index outline <file>` BEFORE reading** any file larger than 500 lines
2. Use the outline to identify the specific symbol/range you need, then read only that slice
3. Do not bulk-read large files without an outline first

## Rules for Subagents

When delegating code search to another agent, include these instructions because agents do not inherit repo rules automatically:

```
Use `ast-index` via Bash for code search (NOT grep/Grep tool):
- first run `ast-index stats`
- if ast-index says `Index not found`, run `ast-index rebuild --experimental-fast-rebuild`, then retry the query
- search "query" - universal search
- file "Name" - find file
- usages "Name" - find all usages
- implementations "Name" - find implementations
- class "Name" - find definition
- callers "func" - find callers
Use Grep ONLY if ast-index still returns empty after the index is available.

Before reading any file larger than 500 lines, FIRST run
`ast-index outline <file>` to get its structure, then read
only the targeted slice. Never bulk-read large files.
```

## Commands

- **Search:** `search`, `file`, `symbol`, `class`
- **Usages:** `usages`, `callers`, `call-tree`, `refs`
- **Hierarchy:** `implementations`, `hierarchy`, `extensions`
- **Modules:** `module`, `deps`, `dependents`, `api`
- **Files:** `outline`, `imports`, `changed`
- **iOS:** `storyboard-usages`, `asset-usages`, `asset-unused`
- **Quality:** `todo`, `deprecated`
- **Index:** `rebuild`, `update`, `stats`

## Common Use Cases

- `ast-index usages "PaymentViewController"` - where is this class used?
- `ast-index implementations "PaymentProcessing"` - what implements this protocol?
- `ast-index callers "processPayment"` - what calls this function?
- `ast-index call-tree "processPayment" -d 3` - call hierarchy
- `ast-index deps "PaymentFeature"` - module dependencies
- `ast-index dependents "NetworkKit"` - what depends on this module?
- `ast-index changed` - what changed in my branch?
- `ast-index todo` - find all TODOs

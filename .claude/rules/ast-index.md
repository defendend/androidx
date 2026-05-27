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
2. **NEVER duplicate results** — if ast-index found results, that IS the complete answer
3. **DO NOT run grep** after ast-index returns results
4. If ast-index says `Index not found`, build the index with `ast-index rebuild --experimental-fast-rebuild` and retry
5. Use Grep tool ONLY when ast-index returns empty or for regex/string literal search

## Mandatory Read Rules

1. **ALWAYS run `ast-index outline <file>` BEFORE `Read`** for any file > 500 lines
2. Use the outline to identify the specific symbol/range you need, then `Read` only that slice with `offset`/`limit`
3. This rule is mandatory — do not bulk-read large files without an outline first

## Rules for Subagents

When spawning any agent for code search, ALWAYS include these instructions in the prompt (agents do not inherit rules):

```
Use `ast-index` via Bash for code search (NOT grep/Grep tool):
- first run `ast-index stats`
- if ast-index says `Index not found`, run `ast-index rebuild --experimental-fast-rebuild`, then retry the query
- search "query" — universal search
- file "Name" — find file
- usages "Name" — find all usages
- implementations "Name" — find implementations
- class "Name" — find definition
- callers "func" — find callers
Use Grep ONLY if ast-index still returns empty after the index is available.

Before using the Read tool on any file > 500 lines, FIRST run
`ast-index outline <file>` to get its structure, then Read
only the targeted slice via offset/limit. Never bulk-read large files.
```

## Commands

- **Search:** `search`, `file`, `symbol`, `class` — find files and symbols by name
- **Usages:** `usages`, `callers`, `call-tree`, `refs` — find where symbols are used
- **Hierarchy:** `implementations`, `hierarchy`, `extensions` — class hierarchy
- **Modules:** `module`, `deps`, `dependents`, `api` — module dependencies
- **Files:** `outline`, `imports`, `changed` — file analysis
- **iOS:** `storyboard-usages`, `asset-usages`, `asset-unused` — storyboard/asset search
- **Quality:** `todo`, `deprecated` — find TODOs and deprecated items
- **Index:** `rebuild`, `update`, `stats` — index management

## Common Use Cases

- `ast-index usages "PaymentViewController"` — where is this class used?
- `ast-index implementations "PaymentProcessing"` — what implements this protocol?
- `ast-index callers "processPayment"` — what calls this function?
- `ast-index call-tree "processPayment" -d 3` — call hierarchy
- `ast-index deps "PaymentFeature"` — module dependencies
- `ast-index dependents "NetworkKit"` — what depends on this module?
- `ast-index changed` — what changed in my branch?
- `ast-index todo` — find all TODOs

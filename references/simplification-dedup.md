# Simplification & Deduplication Patterns

Detect opportunities to reduce lines of code, eliminate duplication, and simplify logic
without changing behavior. Focus on structural waste, not performance.

## 1. Duplicated Function Bodies

**Grep patterns:**
- Functions with identical names but different prefixes: `(collect|update|load|emit|dedupe)(Skills|Prompts|Themes|Extensions|Resources)`
- Near-identical methods: search for method names that follow `verbNoun` pattern in same file

**Detection approach:**
1. Find files >500 lines: `Glob("**/*.ts")` then check line counts
2. In each large file, look for method clusters with similar names
3. Read method bodies and compare structure
4. Flag when 2+ methods share >70% identical code

**Common patterns:**
- `update*FromPaths()` repeated for each resource type
- `dedupe*()` repeated for each collection type
- `collect*()` repeated for each file type
- `emit*()` repeated for each event type
- `set*()` / `get*()` pairs that all follow identical pattern

**Fix**: Generic method with type parameter or callback, thin wrappers for each variant.

## 2. Inline Boilerplate

**Grep patterns:**
```
error instanceof Error \? .*\.message : String\(
new Promise.*resolve.*reject.*signal.*abort
\.filter\(.*type.*===.*text.*\.map\(.*\.text\)\.join
```

**Common patterns:**
- Error message extraction: `error instanceof Error ? error.message : String(error)` (10+ times)
- Abort signal setup: `new Promise((resolve, reject) => { signal.addEventListener("abort", ...) })` (8+ times)
- Content text extraction: `.filter(c => c.type === "text").map(c => c.text).join()` (5+ times)
- Lock acquire/release wrappers: `acquireLock(); try { ... } finally { releaseLock(); }` (3+ times)

**Fix**: Extract to utility function, replace all occurrences.

## 3. Generated/Data Files Checked In

**Grep patterns:**
```
// This file is auto-generated
// Do not edit manually
@generated
.generated.ts
.generated.js
```

**Detection approach:**
1. Find `.generated.*` files
2. Check line counts (anything >1000 lines is suspect)
3. Look for repetitive structure (same shape repeated N times)
4. Check if provider-level defaults could compress the data

**Common patterns:**
- Model registries with 500+ entries, each repeating provider/baseUrl/api fields
- Schema definitions that repeat the same structure
- Route tables with verbose per-route config

**Fix**: Compress to JSON/data file with defaults + deltas, runtime loader expands.

## 4. Symmetric Getter/Setter Pairs

**Grep patterns:**
```
get\w+\(\).*\{.*return this\.\w+Settings
set\w+\(.*\).*\{.*this\.\w+Settings.*=
markModified\(
markProjectModified\(
```

**Detection approach:**
1. Find classes with >20 get*/set* method pairs
2. Check if setters follow identical pattern: set field, mark dirty, save
3. Count how many follow the pattern vs how many have custom logic

**Fix**: Generic `_setSetting(key, value)` helper, reduce each setter to one-liner.

## 5. Duplicate Utility Functions Across Files

**Grep patterns:**
Search for the same function name in multiple files:
```
function toPosixPath
function shortenPath
function sleep\(
function isRetryable
ZERO_USAGE
```

**Detection approach:**
1. Find function/const definitions
2. Group by name
3. Flag when same name appears in 2+ files (likely copy-paste)

**Fix**: Single canonical location, import everywhere else.

## 6. Verbose Switch/If-Else Chains

**Grep patterns:**
```
case ".*":.*\n.*return
case ".*":.*\n.*break
if \(.*===.*\) \{.*\} else if \(.*===.*\)
```

**Detection approach:**
1. Find switch statements with >8 cases
2. Check if all cases follow the same pattern (map input to output)
3. If so, replace with lookup object

**Fix**: Replace with `Record<string, T>` lookup or factory function.

## 7. Repeated Event/Handler Registration

**Grep patterns:**
```
\.on\(".*",
\.addEventListener\("
emit\w+\(.*\) \{
```

**Detection approach:**
1. Find classes with 5+ `emit*()` methods
2. Check if they share the same iteration/try-catch pattern
3. Measure how much code is shared vs unique per method

**Fix**: Generic `invokeHandlers()` with callback for result processing.

## 8. Cross-File Pattern Duplication

**Grep patterns (run across whole codebase):**
```
acquireLock.*Retry
proper-lockfile
\.lock\(
```

**Detection approach:**
1. Find import statements that appear in 3+ files for the same utility
2. Check if each file wraps the import in a local helper
3. Those local helpers are likely duplicated

**Fix**: Shared utility module imported by all consumers.

## Severity Classification

- **CRITICAL**: >200 lines saveable, low risk, clear pattern (e.g., generated files)
- **HIGH**: 50-200 lines saveable, low-medium risk (e.g., function duplication)
- **MEDIUM**: 20-50 lines saveable, medium risk (e.g., boilerplate extraction)
- **LOW**: <20 lines saveable (e.g., single duplicate utility)

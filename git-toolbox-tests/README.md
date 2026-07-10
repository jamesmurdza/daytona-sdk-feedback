# Git Toolbox — error handling scenarios

Common git use cases and how the SDK reports their failures. Most come back as the same generic `500 DaytonaError`, so the only way to tell them apart is by parsing go-git's message string.

## Scenarios

Each test asserts the behavior we **want**, then shows what actually happens today:

| # | What we want | What happens today |
|---|------------------|-----------------|
| 01 | An unreachable host (DNS/TLS/network) surfaces as a typed network error | ❌ Comes back as a generic 500 `DaytonaError`, same as any other error |
| 02 | Pushing a branch that's behind the remote returns a `409` Conflict | ❌ Falls through to a generic 500 instead of 409 |
| 03 | A push blocked by branch protection or a server-side hook is a classified rejection | ❌ Comes back as a generic 500 |
| 04 | Cloning a missing/private repo returns a typed `401` auth error | ✅ Returns a typed `401` auth error (already fixed) |

_Last run: 2026-07-06 · `@daytonaio/sdk` 0.193.0._

Auth and missing-repo errors were classified into 401/404 in May 2026 ([daemon PR #4592](https://github.com/daytonaio/daytona/pull/4592)); nothing else was — including non-fast-forward, which looks like a plain bug.

## Running

```bash
export DAYTONA_API_KEY=...
npm install && npm test          # or: node 02-non-fast-forward.mjs
```

Every scenario runs in a throwaway sandbox that's deleted when it finishes. Requires Node 18+.

## How each scenario is exercised

### 01 — Unreachable host
We clone a host that doesn't resolve, expecting a typed network error rather than a generic 500.
```js
await sandbox.git.clone('https://nonexistent.invalid/x.git', dir)   // want: typed error, not 500
```
→ [`01-network-failure.mjs`](./01-network-failure.mjs)

### 02 — Behind the remote
We push a stale branch to a remote that has already moved ahead, expecting a `409` Conflict.
```js
await sandbox.git.push(`${root}/cloneB`)                            // want: 409 Conflict
```
→ [`02-non-fast-forward.mjs`](./02-non-fast-forward.mjs)

### 03 — Blocked push
We push to a repo whose pre-receive hook rejects it, expecting a classified rejection rather than a generic 500.
```js
await sandbox.git.push(`${root}/hookclone`)                         // want: classified, not 500
```
→ [`03-hook-rejection.mjs`](./03-hook-rejection.mjs)

### 04 — Control (missing repo)
We clone a repo that doesn't exist — this one already works, returning a typed `401`.
```js
await sandbox.git.clone('.../does-not-exist.git', dir)             // gets: typed 401 ✓
```
→ [`04-classified-control.mjs`](./04-classified-control.mjs)

## References

- [Daytona git operations docs](https://www.daytona.io/docs/en/git-operations/)
- [`sandbox-git` — executeCommand-based workaround](https://github.com/jamesmurdza/background-agents/tree/main/packages/sandbox-git)

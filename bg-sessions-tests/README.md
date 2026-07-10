# Background sessions — scenarios

A set of common background-process use cases for the SDK in serverless-style usage — and where each one currently falls short.

## Scenarios

Each test asserts the behavior we **want**, then shows what actually happens today:

| # | What we want | What happens today |
|---|------------------|-----------------|
| 01 | Following a job's logs picks up where it left off after a disconnect (only new output) | ❌ Returns the whole log from the beginning every time |
| 02 | A running background job reports a PID and an accurate status | ❌ Reports no PID and says "finished" while it's still running |
| 03 | `deleteSession` kills everything it started, including detached processes | ❌ Leaves the detached dev-server / DB / browser running |

_Last run: 2026-07-06 · `@daytonaio/sdk` 0.193.0._

## Running

```bash
export DAYTONA_API_KEY=...
npm install && npm test          # or: node 03-deletesession-leaks-daemon.mjs
```

Every scenario runs in a throwaway sandbox that's deleted when it finishes. Requires Node 18+.

## How each scenario is exercised

### 01 — Resume logs
We fetch the same command's logs twice, a few seconds apart. Ideally the second call would return only the new output that appeared in between — but it hands back the entire log from the start again.
```js
const a = await sandbox.process.getSessionCommandLogs(sid, cmdId)
const b = await sandbox.process.getSessionCommandLogs(sid, cmdId)   // want: only the new lines; gets: the whole log again
```
→ [`01-logs-no-resume.mjs`](./01-logs-no-resume.mjs)

### 02 — Is it running?
We start a detached daemon and then ask the session about that command. We'd expect a PID or an accurate status, but there's no PID and it reports `exitCode 0` (i.e. "finished") even though the daemon is still running.
```js
const cmd = await sandbox.process.getSessionCommand(sid, cmdId)     // want: a PID / accurate status
// gets: no pid field, exitCode 0 while the daemon keeps running
```
→ [`02-liveness-unreliable.mjs`](./02-liveness-unreliable.mjs)

### 03 — Cleanup
We delete a session whose command had spawned a detached daemon (using `setsid` + a double-fork). Deleting the session should take the daemon down with it, but the daemon survives.
```js
await sandbox.process.deleteSession(sid)                            // want: the daemon is killed; gets: it keeps running
```
→ [`03-deletesession-leaks-daemon.mjs`](./03-deletesession-leaks-daemon.mjs)

## References

- [Daytona process & session operations docs](https://www.daytona.io/docs/en/process-code-execution/#session-operations)
- [`sandbox-jobs` — executeCommand + cgroups + polling workaround](https://github.com/jamesmurdza/background-agents/tree/main/packages/sandbox-jobs)

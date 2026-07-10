# daytona-sdk-feedback

Scenario tests highlighting areas for improvement in the Daytona SDK.

- [Background sessions](./bg-sessions-tests/README.md) — could be improved by tracking background jobs reliably: resuming logs after a disconnect, reporting an accurate running/finished status, and cleaning up detached processes.
- [Git Toolbox](./git-toolbox-tests/README.md) — could be improved by returning clear, specific errors when a git command fails, instead of the same generic error for every case.

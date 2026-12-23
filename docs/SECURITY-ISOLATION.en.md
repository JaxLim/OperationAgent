# Security isolation: design and evidence

OperationAgent treats the agent worker as untrusted and keeps authority in a separate control plane. This document describes the current Windows x64 implementation and the limits of its evidence. The normative design and acceptance requirements are in [ARCHITECTURE.md](../ARCHITECTURE.md) and [ACCEPTANCE.md](ACCEPTANCE.md).

## Trust boundaries

The Electron main process supervises an Express control plane. Express starts the agent worker and mediates model and tool requests; it owns the application database and credential lifecycle. On Windows, the worker is launched in an AppContainer with a Job Object and communicates through a protected inherited pipe using OWIP/1 framing and JSON-RPC. The worker does not directly access project files, the database, provider credentials or the network. See [ADR-WIN-001](adr/ADR-WIN-001.md) for the design and its failure conditions.

Project reads go through the control plane and a short-lived Read Adapter, with path and sensitive-file checks. This helper uses lightweight restrictions, including the Node permission model and identity checks; it is **not** an AppContainer sandbox for arbitrary malicious code. The read gate and worker isolation gate are separate. Their results cannot be used to qualify file writes or shell execution.

Provider keys are encrypted through Electron `safeStorage`. Initial entry passes plaintext through the renderer, preload, main process and Express; the main process also briefly handles plaintext when encrypting or decrypting. The worker does not receive provider keys. JavaScript and operating-system memory cannot be guaranteed to be completely cleared.

## What has been verified

| Capability | Evidence and scope |
| --- | --- |
| Windows x64 worker isolation | SEC-W01 passed on a disposable CI runner; the [recorded evidence](evidence/m1/win32-x64/) and [status](../build/agent-status.json) identify the run and source commit. |
| Windows x64 read-only agent | The isolated runtime passed on a disposable CI runner with a local model stand-in. See [runtime evidence](evidence/m2/win32-x64/) and the [execution log](EXECUTION.md). Real provider account workflows remain unverified. |
| Windows P3a sandbox fixture | An experimental branch fixture demonstrated selected write, ACL, loopback and process cleanup checks; the fixture is not part of this branch. SEC-23 as a whole did **not** pass: MSYS Bash failed during initialization. See [ADR-SANDBOX-001](https://github.com/JaxLim/OperationAgent/blob/e53613a/docs/adr/ADR-SANDBOX-001.md) and its linked runner. |
| macOS and Linux | SEC-W01 and the isolated agent runtime are recorded as NOT_RUN; Windows results do not establish support on those platforms. |

These are historical results for the referenced builds and environments, not an independent security certification or proof against every attack. Check the linked records and current CI for changes.

## Capability gates and remaining work

The installed Windows application supports the read-only workflow. File writes and shell commands remain disabled until the required platform-specific P3a and P3b gates pass; there is no intended fallback to an unrestricted process. Git read-only tools require their own SEC-22 gate. Approvals and the MCP host are not yet implemented. The Windows installer is unsigned.

The design does not claim that a compromised control plane, a hostile process with equivalent local user privileges, or all possible race conditions are contained by the Read Adapter. Availability, OS-level dumps and external provider behavior also have limits. Consult the architecture, acceptance criteria and execution log for the precise scope and outstanding tests.

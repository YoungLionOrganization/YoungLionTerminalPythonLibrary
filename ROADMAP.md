# YoungLionTerminalPythonLibrary · roadmap

## Proposed delivery order

Use the linked checks to identify gaps first. If the current implementation already passes, record the evidence and skip the change. These proposals carry no release commitment.

1. Define a stream-capability matrix for Windows and redirected output. [Checks 1.1 and 1.2](ARCHITECTURE.md#L15-L27)
2. Make worker shutdown deterministic on all exit paths. [Checks 2.1 and 2.2](ARCHITECTURE.md#L29-L41)
3. Make CI propagate test failures once the stream suite is collected. [Checks 3.1 and 3.2](ARCHITECTURE.md#L43-L55)

## Verification plan

Baseline `5e2477355e`. Read the [architecture preamble](ARCHITECTURE.md#system-boundary) and [agent rules](AGENTS.md). These proposed checks track evidence separately from feature delivery. Existing release plans and policies retain their priority.

Start with 1.1. Use its baseline for downstream comparisons. Within each group establish the normal case before the edge case. Record revision, environment, path, input and observed result beside each completed leaf. Keep partial work open and add child IDs without renumbering. Recheck parents after every change.

- [ ] 1.0 Capability detection — [contract](ARCHITECTURE.md#L15-L19)
  - [ ] 1.1 Capture styled output with a terminal-capable stream. [Evidence criteria](ARCHITECTURE.md#L21-L23)
  - [ ] 1.2 Redirect output to a plain stream and check for unwanted escape codes. [Evidence criteria](ARCHITECTURE.md#L25-L27)

- [ ] 2.0 Progress lifecycle — [contract](ARCHITECTURE.md#L29-L33)
  - [ ] 2.1 Complete a finite iterable and check the final count and line ending. [Evidence criteria](ARCHITECTURE.md#L35-L37)
  - [ ] 2.2 Interrupt progress and verify updates stop and the stream remains usable. [Evidence criteria](ARCHITECTURE.md#L39-L41)

- [ ] 3.0 Package coexistence — [contract](ARCHITECTURE.md#L43-L47)
  - [ ] 3.1 Install both packages and import terminal helpers alongside YoungLion. [Evidence criteria](ARCHITECTURE.md#L49-L51)
  - [ ] 3.2 Repeat in a fresh minimum-version environment outside the checkout to expose missing files. [Evidence criteria](ARCHITECTURE.md#L53-L55)

# YoungLionTerminalPythonLibrary · architecture

Inspected [5e2477355e](https://github.com/YoungLionOrganization/YoungLionTerminalPythonLibrary/commit/5e2477355e180101f06f6214edbb19a365a29efb) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

The terminal package shares the YoungLion namespace. Its exports expose display helpers and progress primitives to Python applications. Output capability belongs to the stream.

**Local references** — [pyproject.toml](pyproject.toml), [.github/workflows/ci.yml](.github/workflows/ci.yml).

**Verification entry point** — Build with python -m build and exercise the installed package using captured streams. Run pytest directly and report missing tests.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. Capability detection

[src/YoungLion/terminal/ansi.py](src/YoungLion/terminal/ansi.py)

ANSI detection and Windows VT handling live here independently of DataModel.

### 1.1 Baseline

Capture styled output with a terminal-capable stream.

### 1.2 Boundary case

Redirect output to a plain stream and check for unwanted escape codes.

## 2. Progress lifecycle

[src/YoungLion/terminal/loader.py](src/YoungLion/terminal/loader.py)

Progress output can outlive an iteration if the worker is left running.

### 2.1 Baseline

Complete a finite iterable and check the final count and line ending.

### 2.2 Boundary case

Interrupt progress and verify updates stop and the stream remains usable.

## 3. Package coexistence

[pyproject.toml](pyproject.toml) · [src/YoungLion/terminal/__init__.py](src/YoungLion/terminal/__init__.py)

The terminal distribution depends on the base package sharing its import root.

### 3.1 Baseline

Install both packages and import terminal helpers alongside YoungLion.

### 3.2 Boundary case

Repeat in a fresh minimum-version environment outside the checkout to expose missing files.

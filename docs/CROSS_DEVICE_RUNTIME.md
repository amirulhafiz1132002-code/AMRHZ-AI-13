# AMRHZ Cross-Device Runtime Strategy v0.1

**State:** LOCKED  
**Checkpoint:** 2026-10-06

## Principle

> **Build portable infrastructure on Android, but reserve heavyweight model execution for environments that genuinely support it.**

AMRHZ development must not become dependent on one physical device.

## Architecture

```
AMRHZ CORE
    ↓
Environment Detection
    ↓
Capability Verification
    ↓
Select Supported Runtime
    ↓
Execute
    ↓
Verify
    ↓
Report REAL STATE
```

## Runtime roles

### Android / Termux

Android is a valid AMRHZ runtime node for:

- environment detection
- repository inspection
- capability reporting
- lightweight tests
- portable tooling
- documentation and protocol verification
- any runtime component that the environment genuinely supports

Android is **not** required to execute the heavyweight model stack when its dependency/runtime constraints prevent that.

### PC / full development environment

The PC is the intended environment for:

- full Transformers runtime
- model loading
- inference smoke tests
- heavier model development
- later AMRHZ transformation work

This boundary can change only through new evidence and an explicit architecture decision.

### Repository

The repository is the common source of truth for:

- code
- tests
- protocols
- architecture
- documented state
- provenance

## Android evidence history

### Earlier checkpoint — 2026-10-06

The earlier environment check recorded PyTorch availability while Transformers and Tokenizers were unavailable and the source build was blocked. That result is retained as historical evidence, not as the current dependency status.

### Updated checkpoint — 2026-12-04

The project owner reports a successful Termux dependency-build and interactive-agent launch milestone:

- OS: Android / Termux
- Architecture: aarch64
- Python: 3.14.10
- `tokenizers`: 0.22.2; native Android wheel build reported successful for `android_33_arm64_v8a`
- `transformers`: 4.57.6 reported available
- `huggingface-hub`: 0.36.2 reported available
- Android API-level build configuration: `ANDROID_API_LEVEL`
- Cargo target: `aarch64-linux-android`
- Agent entry point: `amrhz.py`, reported preflight PASS and interactive mode prompt READY

Detailed record: [Android / Termux Runtime Checkpoint — 2026-12-04](ANDROID_TERMUX_RUNTIME_CHECKPOINT_2026-12-04.md).

### Interpretation and remaining boundary

The reported result supersedes the earlier **dependency unavailable / source build blocked** status for this Termux setup. It demonstrates meaningful progress beyond the previous Android boundary.

It does **not yet** independently establish a clean-clone reproduction, successful model loading, real generation/inference, or full AutoPilot execution. Model inference remains **NOT VERIFIED** until a controlled smoke test produces inspectable output. The overall system must not be marked VERIFIED or LIVE on the basis of dependency installation or an interactive menu alone.

## Cross-device contract

The same verification protocol should run wherever practical:

```
DEVICE
  ↓
DETECT
  ↓
CAPABILITY
  ↓
SUPPORTED EXECUTION
  ↓
VERIFY
  ↓
REAL STATE
```

A device reports what it can actually do.

It does not inherit another device's status.

## State rule

```
ANDROID
  ↓
PARTIAL / ENVIRONMENT-BLOCKED

PC
  ↓
READY only after dependencies are verified

MODEL
  ↓
VERIFIED only after real inference evidence exists

SYSTEM
  ↓
LIVE only after integrated runtime evidence exists
```

## Next implementation

**AMRHZ Portable Runtime Layer v0.1**

Acceptance should remain evidence-based and incremental:

1. detect runtime environment
2. report capabilities
3. identify supported execution path
4. run the applicable lightweight verification
5. report explicit state
6. preserve the same protocol for PC verification

---

**Locked:** 2026-10-06  
**Strategy:** Portable infrastructure + environment-honest execution  
**Core rule:** Evidence > claim

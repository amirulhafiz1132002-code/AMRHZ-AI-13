# AMRHZ-AI-13 — Android / Termux Runtime Checkpoint

**Checkpoint date:** 2026-12-04  
**Environment:** Android / Termux / aarch64  
**Python:** 3.14.10  
**Checkpoint state:** DEVELOPMENT / PARTIAL — Android dependency and interactive-agent launch milestone reported successful

## 1. Summary

The project owner reports that AMRHZ-AI-13 was launched locally from Termux after resolving the Android/Rust build blockers affecting the `tokenizers` dependency. The reported launch command is:

```bash
cd ~/AMRHZ-AI-13
python amrhz.py
```

The reported preflight checks passed for Python, the interactive agent entry point, brain data, model-runtime source detection, memory-data structure, and intent selection. The interactive agent displayed its mode selection prompt:

- `1` — `autopilot`
- `2` — `simple`
- `3` — `with_feedback`

This checkpoint records the successful local environment preparation and reported interactive-agent launch. It does not by itself certify a successful model load, text-generation/inference result, sustained autonomous loop, or integrated production runtime.

## 2. Dependency/build issue resolved

The reported blockers and workarounds were:

### Android API-level detection

Build error:

```text
Failed to determine Android API level. Please set the ANDROID_API_LEVEL environment variable.
```

Reported environment configuration:

```bash
export ANDROID_API_LEVEL=$(getprop ro.build.version.sdk)
```

### Rust standard-library target

Build error:

```text
crate 'std' required to be available in rlib format, but was not found in this form.
```

Reported resolution:

- Install the Rust standard-library target `rust-std-aarch64-linux-android`.
- Set the Cargo build target:

```bash
export CARGO_BUILD_TARGET=aarch64-linux-android
```

### Reported package results

| Component | Reported version / result |
|---|---|
| Python | 3.14.10 |
| `tokenizers` | 0.22.2; native Android wheel build reported successful |
| Wheel target | `android_33_arm64_v8a.whl` |
| `transformers` | 4.57.6 |
| `huggingface-hub` | 0.36.2 |

These are recorded from the project owner's 2026-12-04 technical report. Exact installed-package state and wheel artifact hashes should be captured in a reproducibility log during the next device-side verification.

## 3. Reported preflight results

| Check | Reported result |
|---|---|
| Python version requirement (`>=3.10`) | PASS |
| Interactive agent entry point (`amrhz.py`) | PASS |
| Brain data (`brain_v2.csv`) | PASS |
| Model-runtime source detection | PASS |
| Memory data: 3 rows and required columns | PASS |
| Intent selection | PASS |
| Interactive agent mode prompt | READY |

## 4. Quick start

The project owner's reported launch procedure is:

```bash
cd ~/AMRHZ-AI-13
python amrhz.py
```

Stop the interactive process with `Ctrl+C`.

The environment variables used during the native dependency build may need to be set again when rebuilding packages in a fresh Termux session. They are build configuration, not a guarantee that every future package installation will use the same toolchain.

## 5. Evidence and verification boundary

Evidence basis:

1. Project-owner technical report dated 2026-12-04.
2. Screen recording supplied for the Termux troubleshooting session. The recording shows Termux package/toolchain activity; the written report supplies the final preflight and launch results.

Verification still required before upgrading the model/runtime maturity state:

- Capture `python --version` and installed package versions from the target Termux environment.
- Confirm the exact tracked/untracked status and source of `amrhz.py`; the entry point must be reconciled with the GitHub repository tree before claiming a clean-clone reproduction.
- Run a real model load and one controlled generation/inference smoke test.
- Record model identifier/file, runtime backend, device, command, output, exit status, and relevant logs.
- Run the applicable regression tests and retain their output.
- Verify the interactive modes individually; a displayed menu alone does not prove each mode's execution.

## 6. State decision

**Confirmed by the supplied report:** Android dependency-build blocker addressed; Termux preflight reported PASS; interactive agent launch reported successful.

**Not yet established by this checkpoint:** independently reproduced clean-clone launch, successful model inference/generation, complete AutoPilot operation, or production/LIVE status.

The overall project remains **DEVELOPMENT / PARTIAL** until the next verification gates produce inspectable evidence.

---

**Recorded:** 2026-12-04  
**Project:** AMRHZ-AI-13  
**Platform milestone:** Android / Termux / aarch64

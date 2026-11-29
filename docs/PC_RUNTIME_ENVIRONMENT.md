# PC Runtime Environment

**Owner:** AMRHZ-AI-13  
**Hardware source of truth:** AP1-BUILD-HUB  
**State:** PLANNED — this is an integration contract, not evidence that a PC is installed or verified.

## Responsibility boundary

AP1-BUILD-HUB records physical components, procurement, compatibility, assembly, and PC setup evidence. AMRHZ-AI-13 consumes verified environment facts and owns runtime capability detection, dependency compatibility, model loading, inference, and runtime verification.

## Existing capability detector limitation

The current `runtime/capabilities.py` checks whether selected Python modules can be found (including PyTorch, Transformers, and Tokenizers). This is a package-presence signal only. It does not establish CPU/GPU/RAM/storage/driver readiness, binary compatibility, successful imports, model integrity/loading, inference success, performance, or stability.

## PC onboarding stages

1. DISCOVERED — PC identified; OS and architecture reported.
2. ENVIRONMENT_CAPTURED — hardware, drivers, runtimes, and storage recorded with evidence.
3. DEPENDENCIES_PLANNED — required versions and platform constraints reconciled; no installation implied.
4. DEPENDENCIES_INSTALLED — approved installation completed and exact versions captured.
5. IMPORTS_VERIFIED — required modules import in the target environment.
6. MODEL_LOAD_VERIFIED — selected model loads with recorded revision and environment.
7. INFERENCE_VERIFIED — bounded smoke test completes; output and exit status recorded.
8. INTEGRATION_VERIFIED — PC runtime is reachable through the intended AMRHZ workflow and its security boundary is tested.

Every stage requires its own evidence. Later stages must not be inferred from earlier ones.

## Model baseline

The existing project baseline identifies `HuggingFaceTB/SmolLM2-135M-Instruct`. Recheck model revision, cache state, dependency versions, and PC compatibility at onboarding. Historical phone results are not PC evidence.

## Handoff contract

Consume from AP1-BUILD-HUB: inventory/component IDs, OS/architecture, hardware facts, driver/runtime versions, evidence references, and limitations.

Return to AP1-BUILD-HUB: runtime checkpoint ID/date, dependency manifest or lock reference, test command/result, model identifier/revision, explicit state, and limitations.

Never copy secrets or credentials into either repository. Keep device-specific configuration local or in an approved secret manager.

## Approval boundary

Read-only detection and documentation do not authorize package installation, driver/firmware changes, model downloads, service exposure, or network configuration. Those operations require separate approval for the exact target and scope.

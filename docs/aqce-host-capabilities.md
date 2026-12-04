# AQCE host capability boundary

LKM may consume the shared LKF/AQCE host-capability contract to display whether the current machine has suitable CPU/GPU resources for a **local simulator**. It must not become a quantum provider client or interpret host hardware as a QPU.

## Separation of concerns

- LKF owns kernel build/configuration and validated host capability discovery.
- LKM may present host-side compatibility and package recommendations.
- UAAPI owns the provider-neutral quantum API and adapter contract.
- FSA owns lifecycle/orchestration and delegates authorization to #1011.
- Remote QPU/annealer capability is provider-side evidence, not kernel metadata.

LKM must not store provider credentials, submit jobs, estimate unverified costs, install simulator runtimes automatically, or modify kernel settings as a side effect of AQCE discovery.

## Initial status

This is a design contract only. No live hardware probing, package installation, kernel build/install, module loading, remote provider call or host mutation is enabled.

# Research & Experimental Specification: Chronos-HIL: Physics-Guided Cross-Layer Fuzzing and Deterministic TSN Failover for Zonal Automotive Gateways under Active Exploitation

- **Artifact / Task ID:** `paper-chronos-hil`
- **Target Venues:** IEEE S&P / NDSS / IEEE RTSS / IEEE TCPS
- **Aligned Research Objective:** `chronos-hil` (Chronos-HIL: Physics-Guided Cross-Layer Fuzzing & Deterministic TSN Failover) — Priority `P1` (alignment score `1.0`)
- **Hardware / Execution Target:** `teensy41-pmu`
- **Aligned Gemini Skills:** `debugging-and-error-recovery`, `lauren-poteto-rules`, `performance-optimization`, `security-audit`, `source-driven-development`, `tdd`
- **Target NotebookLM:** `NB-01` | **Pipeline:** V2 `T1` (fast empirical validation) → auto-promote `T2` (locked-spec publication hardening + Pass 3 zero-history audit)
- **Matched Domain Keywords:** `hil`, `hardware-in-the-loop`, `fuzzing`, `teensy`, `pmu`, `tsn`, `dos`, `physics-guided`

## 1. Research Questions & Pre-Registered Falsification Conditions

- **RQ1 (Effectiveness & Correctness):** Does the proposed mechanism empirically validate: *Physics-guided cross-layer HIL fuzzing (Teensy 4.1 FlexCAN3 + PMU) discovers >= 2x more control-invariant violations than coverage-only fuzzing while dynamic TSN failover keeps safety-frame p99.9 latency bounded under active DoS.*?
- **RQ2 (Real-Time Overhead & Tail Latency):** What are the cycle/latency (`p50`, `p95`, `p99`, `p99.9`, `max/WCET`) and memory/CPU costs relative to the unmitigated baseline?
- **RQ3 (Adversarial & Fault Resilience):** Does the mechanism fail closed under seeded fault injection, malformed inputs, and domain-specific threat probes?

| ID | Pre-Registered Falsification Condition (Experiment FAILS if observed) | Measurement Artifact |
| :--- | :--- | :--- |
| F1 | Physics-guided fuzzer finds <= 1.2x control-invariant faults vs random/coverage-only baseline in equal time budget | `results.json` + `raw_samples.csv` |
| F2 | TSN GCL failover reconfiguration exceeds 5.0 ms (p99) or drops >= 1 ASIL-D frame during volumetric DoS | `results.json` + `raw_samples.csv` |
| F3 | Teensy 4.1 DWT_CYCCNT injection timing jitter exceeds 50 us | `results.json` + `raw_samples.csv` |

## 2. Experimental Protocol, Baselines & Statistical Rigor (Q1 / A* Standard)
- **Controlled Comparison:** Run both an unmitigated **Baseline** and the proposed **Treatment** under identical fixed RNG seeds (`SEED=42`), input corpora, and CPU/memory caps.
- **Warmup & Sample Size:** Discard `>= 50` warmup iterations before recording. Collect `N >= 100` samples in `V2 T1` (`VERIFY_MODE=t1`) and `N >= 1000` samples (or `>= 30` macro fault-injection trials) in `V2 T2` (`VERIFY_MODE=t2`).
- **Required Quantiles & Statistics:** Report `mean`, `std`, `p50` (median), `iqr`, `p95`, `p99`, `p99_9`, `max_wcet`, and `95%` bootstrap confidence interval + non-parametric effect size (Cliff's delta or Mann-Whitney U `p`-value).
- **Mandatory Artifact Outputs:** Every run must emit machine-readable `results.json` and per-iteration `raw_samples.csv` alongside `REPORT.md` (ACM Artifacts Evaluated — Functional & Reusable standard).

## 3. Teensy 4.1 PMU / DWT Hardware-in-the-Loop (HIL) Protocol
- **Target MCU:** NXP i.MX RT1062 (ARM Cortex-M7 @ **600 MHz**, `1.667 ns/cycle`, 512 KB zero-wait-state ITCM/DTCM + 512 KB OCRAM, 8 MB QSPI Flash, ARMv7-M MPU 16 regions, FlexCAN3 CAN-FD, 10/100 Ethernet with IEEE 1588 PTP).
- **Cycle & PMU Counter Instrumentation (Bare-Metal C/C++ Firmware under `firmware/teensy41/`):**
  - Enable `CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;` and `DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk | DWT_CTRL_CPIEVTENA_Msk | DWT_CTRL_EXCEVTENA_Msk | DWT_CTRL_LSUEVTENA_Msk | DWT_CTRL_FOLDEVTENA_Msk;`.
  - Record per-trial `ARM_DWT_CYCCNT` deltas (guarding 32-bit wraparound via unsigned subtraction), plus `DWT_CPICNT`, `DWT_EXCCNT`, `DWT_LSUCNT`, and `DWT_FOLDCNT` to separate pure compute cycles from interrupt/bus stalls.
  - Place critical hot paths in `FASTRUN` (ITCM) and static buffers in `DTCM` (`DMAMEM` only for explicit DMA/FlexCAN rings) to eliminate Flash cache jitter.
  - Measure static binary footprint via `arm-none-eabi-size` (`.text`, `.rodata`, `.data`, `.bss`, ITCM/DTCM utilization) and runtime stack high-water mark.
  - Emit newline-delimited JSON frames over USB-CDC (`HIL_DEVICE=/dev/cu.usbmodem*`) containing `trial_id`, `cycles`, `latency_ns`, `cpi_stalls`, `exc_cycles`, `lsu_stalls`, `fold_count`, `status`.
- **Dual-Mode Provenance Rule (Zero Fabrication):**
  - When `HIL_DEVICE` is attached, `verify.sh` collects real hardware telemetry tagged `execution_mode = "TEENSY41-PMU-MEASURED"`.
  - Inside ephemeral Docker CI (no physical USB MCU), `verify.sh` builds/validates the C/C++ firmware (syntax/cross-compile if toolchain available) AND runs the bit-exact host/QEMU benchmark harness tagged `execution_mode = "DOCKER-EMULATED"` — **never** fabricating or mislabeling host timings as silicon measurements.

## 4. Module Boundaries & Implementation Scope
- Keep core algorithm, baseline comparator, fault-injection/defect-seeding generator, and statistical evaluator in cleanly separated modules (`codebase-design`).
- Expose a single non-interactive entrypoint (`run_experiment.sh` or `main.py --experiment --mode t1|t2 --seed 42 --out results.json --csv raw_samples.csv`).
- For Teensy 4.1 targets, keep firmware under `firmware/teensy41/` (with DWT/PMU header + PlatformIO/Makefile config) and host serial collector + reference evaluator under `src/`.

## 5. Model-Driven Trustworthiness & Security Invariants (R1–R6)
- **Execution Sandbox:** Ephemeral Docker sandbox (`--cpus=2 --memory=2g --pids-limit=256 --security-opt=no-new-privileges`).
- **R1 Provenance & Lineage:** Every `results.json` record must stamp `spec_id`, `git_commit`, `seed`, `execution_mode`, `timestamp_utc`, and explicit transformation/approximation loss flags if any.
- **R2 Executable Quality Gates:** Schema/SHACL/contract checks run at ingress; any failed gate blocks promotion with a stored validation report.
- **R3 Drift & Fidelity Bounds:** Quantitative fidelity/error/latency metrics are evaluated against explicit thresholds; any breach triggers failure/downgrade.
- **R5 Bounded Agency:** Never auto-push (`git push` forbidden), never touch external cloud APIs from inside experiment code, and keep safety-critical transitions gated on empirical evidence.
- **R6 Security by Design (`security-audit`):** Strict input validation, zero host secret access, zero unsafe `eval`/shell injection, and explicit adversarial negative test cases.

## 6. Live Acceptance Criteria (`verify.sh`)
1. Baseline vs treatment experiment runs deterministically with fixed RNG seed and emits `results.json` + `raw_samples.csv`.
2. Statistical summary reports `n`, `mean`, `std`, `p50`, `iqr`, `p95`, `p99`, `p99_9`, `max_wcet`, and `ci95` / effect size.
3. Every pre-registered falsification check in `results.json['falsification_checks']` evaluates `falsified == false`.
4. Negative / adversarial fault-injection probes fail closed (non-zero rejection, zero secret/memory leakage).

## 7. Threats to Validity (Required in `REPORT.md`)
Every `REPORT.md` must explicitly document:
- **Construct Validity:** How proxy metrics (e.g., emulated timing vs Teensy 4.1 silicon `DWT_CYCCNT`, or synthetic fault traces vs production ECU bus loads) relate to real-world safety/security claims.
- **Internal Validity:** Warmup stabilization, OS scheduling jitter / interrupt masking, RNG seed sensitivity, and confounds between baseline and treatment.
- **External Validity:** Generalizability across MCU families, Linux kernels, bus bitrates, or infrastructure domains.
- **Conclusion Validity:** Sample size `N`, non-parametric significance (`p`-value / bootstrap CI), and explicit discussion of any falsification threshold approached or triggered.

## 8. V2 `T1` -> `T2` Promotion Contract
- **V2 `T1` (`VERIFY_MODE=t1`, `N >= 100`):** Proves feasibility and validates the hypothesis empirically in ephemeral Docker (`verify.sh` exits `0`).
- **Automatic `T2` Promotion (`VERIFY_MODE=t2`, `N >= 1000`):** Locks this confirmed `SPEC.md`, hardens implementation & edge-case coverage, executes full publication-scale statistical runs, and completes a zero-history Pass 3 security & reproducibility audit.

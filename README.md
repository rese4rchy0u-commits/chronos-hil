# Chronos-HIL: Physics-Guided Cross-Layer Fuzzing & Deterministic TSN Failover (`chronos-hil`)

Flagship research, experiment, and product repository orchestrated externally by `agent-ops`.

- **Objective:** `chronos-hil`
- **Target Venues:** IEEE S&P / NDSS / IEEE RTSS / ACM TCPS
- **Hardware Target:** `teensy41-pmu`
- **Default Compute Target:** `ubuntu-lab`

## Structure
- `repo_manifest.yaml` — Declarative contract read by `agent-ops` (`merge_gate.py`, `deliverables.py`).
- `specs/` — Approved `SPEC.md`, `tasks.json` DAGs, and locked `falsification_rules.json`.
- `src/` — Product & core mechanism implementation.
- `experiments/` — `harness.yaml`, `hil_requirements.yaml`, SOTA baselines, adaptive adversary probes, and ablations.
- `firmware/teensy41/` — Bare-metal ARM Cortex-M7 DWT/PMU firmware (for Teensy 4.1 HIL targets).
- `tests/` — Unit/integration suites (`tests/locked/` is immutable to worker branches).
- `paper/` — LaTeX manuscript importing `paper/generated/metrics_macros.tex` compiled strictly from `results.json`.

## Hardware-in-the-Loop (HIL) Setup (`L3-TEENSY41-PMU` + CAN-FD + TSN)

`chronos-hil` validates **physics-guided cross-layer CAN-FD fuzzing (`<= 50 us` injection jitter)** and **deterministic IEEE 802.1Qbv TSN Gate Control List failover (`< 5.0 ms` p99, 0 ASIL-D frame drops)** under volumetric DoS.

### Required & Optional Bench Hardware
| Component | Requirement | Purpose |
| :--- | :--- | :--- |
| **Teensy 4.1** (FlexCAN3 + 10/100 PTP Ethernet + DWT/PMU) + Micro-USB cable | **Required** | Cycle-exact (`1.667 ns`) fault injection & bus-off recovery telemetry over `/dev/ttyACM*` |
| **CAN-FD Transceiver** (`TCAN1042` / `MCP2518FD` breakout) + **2× 120 Ω** terminators | **Required** | Physical ISO 11898-1 CAN-FD bus (500 kbps arb / 2–5 Mbps data) |
| **USB-to-CAN-FD Host Adapter** (Peak PCAN-USB FD / CANable 2.0 / 2nd Teensy) -> `can0` | **Required** | Host-side SocketCAN fuzzer oracle & `candump` ground-truth logger on `ubuntu-lab` |
| **Wired Ethernet Link + PTP NIC** (`enp46s0` or Intel I210/I225-V with `/dev/ptp*`) + Teensy 4.1 MagJack Kit | **Required** | Linux `tc taprio` IEEE 802.1Qbv GCL reconfiguration & hardware PTP timestamping |
| Saleae Logic Pro 8/16 (or oscilloscope) | Optional | Independent physical bus timing & arbitration-collision verification |

### Wiring & Bus Bring-Up on `ubuntu-lab`
1. **CAN-FD Bus:** Wire Teensy 4.1 `Pin 31 (CTX3)` / `Pin 30 (CRX3)` -> `TCAN1042` -> twisted pair (`CANH`/`CANL` with `120 Ω` at both ends) -> USB-CAN-FD adapter on `ubuntu-lab`.
2. **TSN Ethernet:** Connect Cat6 cable between `ubuntu-lab` wired NIC (`enp46s0` or I210/I225-V) and Teensy 4.1 Ethernet MagJack / TSN switch.
3. **Bring up interfaces on `ubuntu-lab`:**
```bash
ssh ubuntu-lab '
  sudo ip link set can0 down 2>/dev/null || true
  sudo ip link set can0 up type can bitrate 500000 dbitrate 2000000 fd on
  sudo modprobe sch_taprio
  ip -br link show can0 enp46s0 && ls -la /dev/ptp*
'
```

### Host Setup on `ubuntu-lab` (Teensy 4.1 Toolchain & Permissions)
```bash
ssh ubuntu-lab '
  sudo apt-get update && sudo apt-get install -y \
    gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi \
    libusb-dev git make gcc pipx can-utils iproute2 python3-serial
  pipx install platformio
  git clone https://github.com/PaulStoffregen/teensy_loader_cli /tmp/teensy_loader_cli || true
  make -C /tmp/teensy_loader_cli && sudo install -m 755 /tmp/teensy_loader_cli/teensy_loader_cli /usr/local/bin/
  curl -fsSL https://www.pjrc.com/teensy/00-teensy.rules | sudo tee /etc/udev/rules.d/00-teensy.rules >/dev/null
  sudo udevadm control --reload-rules && sudo udevadm trigger
  sudo usermod -aG dialout,plugdev $USER
'
```
*(Re-open SSH or reboot `ubuntu-lab` after `usermod` so the `dialout` group takes effect.)*

### Preflight, Execution & Missing-Setup Diagnostics
Run deterministic HIL preflight from `agent-ops` before dispatching silicon measurements:
```bash
./scripts/agentops.sh cli hil preflight --repo chronos-hil
./scripts/agentops.sh cli hil run --repo chronos-hil --trials 1000
```

- **Logs:** Every preflight check appends structured entries to `agent-ops/logs/hil_preflight.log` and writes `hil-preflight.json` + `hil-preflight.log` inside the run artifact directory.
- **Missing Setup Behavior (Fail-Closed, Zero Fabrication):** If any required check fails, `hil preflight` / `hil run` logs `[HIL-PREFLIGHT] [MISSING][REQUIRED] <check_id>` with detected host state and copy-paste remediation commands, and exits **`11` (`AWAITING_HIL_SETUP`)** without fabricating `L3-TEENSY41-PMU` silicon numbers.

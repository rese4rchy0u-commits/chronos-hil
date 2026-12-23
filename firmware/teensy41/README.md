# Teensy 4.1 Bare-Metal DWT/PMU Firmware (`chronos-hil`)

Place `platformio.ini` (`board = teensy41`) or `Makefile` plus ARM Cortex-M7 C/C++ sources here.

## Required DWT/PMU Instrumentation
- Enable `CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;` and `DWT->CTRL` cycle/CPI/EXC/LSU/FOLD counters.
- Place hot paths in `FASTRUN` (ITCM) and static buffers in `DTCM`.
- Emit newline-delimited JSON frames over USB-CDC (`115200` baud) with keys:
  `{"arm":"treatment","seed":101,"trial_id":0,"is_warmup":0,"cycles":1234,"latency_ns":2057.1,"cpi_stalls":0,"exc_cycles":0,"lsu_stalls":0,"fold_count":0,"status":"ok"}`.

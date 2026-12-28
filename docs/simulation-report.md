# Simulation Report — Digital Controller (Simulated)

**Project:** SWYNEX VLSI Design Internship — Digital Controller (Simulated)  
**Deliverable:** Task 4 — *Document timing and results*  
**Signoff Status:** **Functional documentation only — NO physical signoff performed**  
**Data Classification:** Fictional, synthetic practice inputs only (no PII or credentials)

---

## 1. End-to-End Project Summary (Tasks 1–4)

| Stage | Repository | Core Outcome |
| :--- | :--- | :--- |
| **Task 1: Specify logic** | `SWYNEX-Specify-logic` | Derived `output = (~reset) & enable & input_a & input_b` (only `T08` asserts `1`); 11/11 checks PASS |
| **Task 2: Write Verilog** | `SWYNEX-Write-Verilog` | Implemented synthesizable Verilog-2001 synchronous module (`digital_controller.v`) + comb reference; 12/12 checks PASS |
| **Task 3: Simulate testbench** | `SWYNEX-Simulate-testbench` | Built 24-vector self-checking testbench (`tb_digital_controller.v`), behavioral VCD, trace & comparison CSV; 24/24 vectors PASS |
| **Task 4: Document timing & results** | `SWYNEX-Document-timing-and-results` | Annotated waveforms, explicit symbolic timing assumptions, consolidated results, limitations (this report) |

---

## 2. Annotated Waveform Analysis

![Annotated Functional Waveform](../outputs/waveform-annotated.svg)

Using the nominal `10 ns` functional testbench period (`100 MHz` **for stimulus spacing only, not a timing signoff target**), the 12-cycle trace verifies every operating mode:

| Cycles | Time (ns) | Inputs (`rst, en, a, b`) | `q` (`prev → next`) | Observation |
| :---: | :---: | :---: | :---: | :--- |
| `C0` | `0–10` | `1, 0, 0, 0` | `X → 0` | Power-up synchronous active-high reset clears unknown `X` to `0` |
| `C1` | `10–20` | `1, 1, 1, 1` | `0 → 0` | Reset priority overrides `enable=1` and both high inputs (`T16`) |
| `C2–C3` | `20–40` | `0, 0, x, x` | `0 → 0` | Reset released while disabled; `enable=0` drives `0` (no hold) |
| `C4–C5` | `40–60` | `0, 1, 1/0, 0/1` | `0 → 0` | Single high input keeps AND output low (`T06`, `T07`) |
| `C6` | `60–70` | `0, 1, 1, 1` | `0 → 1` | Only asserting minterm (`T08`); registered output updates on `posedge clk` |
| `C7` | `70–80` | `1, 1, 1, 1` | `1 → 0` | Active-high reset override clears asserted output cleanly |
| `C8` | `80–90` | `0, 1, 1, 1` | `0 → 1` | Re-asserts cleanly after reset de-assertion |
| `C9` | `90–100` | `0, 0, 1, 1` | `1 → 0` | Dropping `enable` clears `output_q` synchronously (not a hold register) |
| `C10–C11` | `100–120` | `0, 1, 1, 1→0` | `0 → 1 → 0` | Back-to-back toggle transitions match combinational expectation |

---

## 3. Timing Assumptions & Symbolic Timing Budget (No Physical Signoff)

![Conceptual Single-Cycle Timing Budget](../outputs/timing-budget-diagram.svg)

No cell library, PDK, FPGA target, or static timing analyzer (STA) was executed. Therefore, physical timing parameters are recorded **symbolically as `TBD`** (never fabricated):

```text
Setup constraint:  T_clk >= t_cq + t_comb + t_su + t_skew
Hold constraint:   t_cq(min) + t_comb(min) >= t_h + t_skew
```

*(Full machine-readable table: [`outputs/timing-assumptions.csv`](../outputs/timing-assumptions.csv).)*

- **Clock domain:** Single rising-edge global clock (`posedge clk`); no CDC or gated clocks.
- **Clock period:** `10 ns` (`100 MHz`) used purely as a nominal simulation spacing, **not** an achieved `F_max`.
- **Clock skew/jitter:** Idealized `0 ns` in functional modeling; actual uncertainty (`t_skew`) requires CTS / STA.
- **Reset timing:** Synchronous active-high reset avoids async recovery/removal metastability, requiring at least 2 active clock edges for deterministic power-up reset.
- **Output latency:** Registered `output_q` adds 1 cycle of latency for glitch immunity; combinational `output_y` yields 0-cycle latency (both agree with steady-state `practice-data.csv`).

---

## 4. Consolidated Validation Results

See [`outputs/validation-results.csv`](../outputs/validation-results.csv) and [`outputs/report-validation-log.txt`](../outputs/report-validation-log.txt) for exact observed outputs:

- **T01 (Normal input — `T08`):** expected `OUTPUT=1`, observed `OUTPUT=1` (`PASS`)
- **T02 (Missing/empty input — synthetic `S01`):** blank `input_b` → expected `REJECT_MISSING`, observed `REJECT_MISSING` (`PASS`)
- **T03 (Constraint violation — synthetic `S02`):** `input_a=2` → expected `REJECT_DOMAIN`, observed `REJECT_DOMAIN` (`PASS`)
- **T04–T09 (Extended edge cases):** reset priority, `enable=0` clear, `X`, `-1`, blank `case_id`, duplicate `case_id` (`6/6 PASS`)
- **T10 (Exhaustive 16-row truth table):** `MISMATCHES=0` (`PASS`)
- **T11 (Annotated waveform & budget SVGs):** `2/2` generated over `12/12` cycles (`PASS`)
- **T12 (Signoff honesty & simulator check):** physical timing explicitly `TBD`, `iverilog/vvp NOT_INSTALLED` reported transparently (`PASS`)

---

## 5. Limitations & Path to Physical Signoff

1. **No physical signoff:** Zero synthesis, place-and-route, parasitic extraction, PVT corners (SS/TT/FF), power, area, DRC/LVS, or STA signoff performed.
2. **Native HDL simulator absence:** `iverilog`/`vvp` was not installed in the local run environment; run `tb/tb_digital_controller.v` from Task 3 in Icarus Verilog, Verilator, ModelSim, or EDA Playground to generate native gate-level/RTL VCDs.
3. **Next engineering steps (if targeting silicon/FPGA):** Define SDC constraints (`create_clock`, `set_input_delay`, `set_output_delay`), synthesize (e.g., Yosys/Vivado), run OpenSTA / vendor STA across corners, verify reset synchronizer if switched to async reset, and execute power/area signoff.

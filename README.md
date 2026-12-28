# SWYNEX Task 4 — Document Timing and Results (Digital Controller, Simulated)

Final documentation deliverable for the simulated **Digital Controller** project (**Task 4: Document timing and results**), synthesizing outputs from Tasks 1–3 **without fabricating physical signoff metrics**.  
All supplied and added inputs are **synthetic practice data only** (no PII or credentials).

## Annotated Waveform

![Annotated Functional Waveform](outputs/waveform-annotated.svg)

## Conceptual Timing Budget (No Physical Signoff)

![Conceptual Timing Budget](outputs/timing-budget-diagram.svg)

## Primary Deliverable

- **Simulation Report:** [`docs/simulation-report.md`](docs/simulation-report.md) — covers Tasks 1–4 progression, annotated 12-cycle analysis, symbolic timing equations (`T_clk >= t_cq + t_comb + t_su + t_skew`), consolidated `12/12 PASS` validation results, limitations, and path to real signoff.

## Repository Structure

| Path | Description |
| :--- | :--- |
| `docs/simulation-report.md` | Complete simulation & timing-assumptions report (primary deliverable) |
| `docs/workflow.md` | Original-to-output workflow across Tasks 1–4 |
| `scripts/generate_report_artifacts.py` | Python 3 stdlib script verifying inputs and regenerating all SVGs/CSVs |
| `data/original/` | Unmodified supplied CSVs (`practice-data.csv`, `data-dictionary.csv`, `validation-template.csv`) |
| `data/synthetic/validation-cases-synthetic.csv` | Clearly labeled synthetic edge-case inputs (`T01`–`T09`) |
| `outputs/waveform-annotated.svg` | Annotated 12-cycle waveform highlighting reset, assert, override & clear |
| `outputs/timing-budget-diagram.svg` | Symbolic single-cycle setup/hold timing diagram |
| `outputs/timing-assumptions.csv` | Structured assumptions table (physical delays honestly marked `TBD`) |
| `outputs/validation-results.csv` | Validation table matching `validation-template.csv` schema (`T01`–`T12`) |
| `outputs/report-validation-log.txt` | Complete plain-text run evidence log |

## Reproduce

```bash
python scripts/generate_report_artifacts.py
```

## Related Repositories

- Task 1 (`Specify logic`): https://github.com/Kavilash-26/SWYNEX-Specify-logic
- Task 2 (`Write Verilog`): https://github.com/Kavilash-26/SWYNEX-Write-Verilog
- Task 3 (`Simulate testbench`): https://github.com/Kavilash-26/SWYNEX-Simulate-testbench

## Limitations

No synthesis, STA, PVT corners, parasitic extraction, power/area estimates, or physical signoff were performed. Native `iverilog`/`vvp` availability is logged honestly in `outputs/report-validation-log.txt`.

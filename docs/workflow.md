# Original-to-Output Workflow (Task 4: Document timing and results)

```text
Supplied CSVs (data/original/ — unmodified) + Synthetic Edge Cases (data/synthetic/)
  + Verified artifacts carried from Tasks 1-3:
      • Task 1: Boolean spec & clock/reset assumptions
      • Task 2: Synthesizable Verilog-2001 RTL
      • Task 3: 24-vector self-checking testbench & 12-cycle trace
          │
          ▼
scripts/generate_report_artifacts.py  (Python 3 stdlib only)
          │
          ▼
docs/simulation-report.md               (Primary deliverable: complete report)
outputs/
  ├── waveform-annotated.svg            (12-cycle annotated waveform diagram)
  ├── timing-budget-diagram.svg         (Conceptual setup/hold path diagram)
  ├── timing-assumptions.csv            (Structured assumptions; physical = TBD)
  ├── validation-results.csv            (T01-T03 required + T04-T12 extended)
  └── report-validation-log.txt         (Plain-text execution & honesty log)
```

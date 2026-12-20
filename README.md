# SWYNEX-Simulate-testbench
# SWYNEX Task 3: Simulate Testbench — Digital Controller

**Intern ID:** SWX-2026-008990  
**Internship:** VLSI Design Internship  
**Curriculum:** Curriculum V2 / Task 03  
**Project:** Digital Controller (Simulated Project)  
**Task:** Simulate testbench

---

## 1. Overview
This repository contains the testbench simulation, original input datasets, validation evidence, and documentation for **Task 3: Simulate testbench** of the SWYNEX VLSI Design Internship. It builds on the baseline digital controller design from Task 2 to simulate testbench cases and compare expected versus observed outputs.

---

## 2. Tools & Environment
- **Language:** Verilog HDL
- **Simulator / Waveform Viewer:** *(e.g., Icarus Verilog `iverilog` + GTKWave / ModelSim / EDA Playground)*
- **Environment:** Local / sandbox environment (no real accounts or production systems accessed)

---

## 3. Repository Structure & Files
```text
SWYNEX-Simulate-testbench/
├── README.md                  # Project overview, setup, steps, validation & limitations
├── rtl/
│   └── digital_controller.v   # Baseline Verilog module (from Task 2)
├── tb/
│   └── tb_digital_controller.v # Self-checking testbench
├── data/
│   ├── practice-data.csv      # Original unmodified input (16 records, 6 fields)
│   ├── data-dictionary.csv    # Documentation of field names and units
│   └── validation-template.csv # Completed validation log (expected vs. observed)
└── evidence/
    ├── sim_log.txt            # Console output from the simulation
    └── waveform.png           # Readable screenshot of the simulation waveform


    
  Input Fields (practice-data.csv)case_idresetenableinput_ainput_bexpected_output(All original inputs are kept unmodified in data/practice-data.csv; working outputs are stored separately.)
  
  4. How to ReproduceClone this repository:
  Bashgit clone [https://github.com/](https://github.com/)<your-username>/SWYNEX-Simulate-testbench.git
cd SWYNEX-Simulate-testbench
Compile the RTL and testbench:Bashiverilog -o sim.out rtl/digital_controller.v tb/tb_digital_controller.v
Run the simulation:Bashvvp sim.out
View the waveform (if VCD dump is enabled):Bashgtkwave dump.vcd

5. Original-to-Output WorkflowStarted from the Task 2 baseline Verilog module (rtl/digital_controller.v).Loaded the supplied 16-record synthetic practice dataset (data/practice-data.csv) and reviewed field definitions in data/data-dictionary.csv.Created tb/tb_digital_controller.v to apply test stimuli and compare observed outputs against expected_output.Executed normal, missing/empty-input, and constraint-violation test cases.Recorded results and evidence in data/validation-template.csv, evidence/sim_log.txt, and evidence/waveform.png.

6. Validation SummaryCase TypeCase IDExpected ResultObserved ResultStatusEvidenceNormal case(e.g., TC01)(fill)(fill)PASS / FAILevidence/sim_log.txtEmpty / missing-input case(e.g., TC02)(fill)(fill)PASS / FAILevidence/sim_log.txtConstraint-violation case(e.g., TC03)(fill)(fill)PASS / FAILevidence/sim_log.txt(

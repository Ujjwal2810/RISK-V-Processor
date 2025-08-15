# RISC-V Pipelined Processor (Verilog)

## Overview
This project implements a **5-stage pipelined RISC-V processor** in Verilog HDL with forwarding, hazard detection, and pipeline registers. The design follows the RV32I base integer instruction set and is intended for simulation and educational purposes.

The processor supports:
- Instruction Fetch (IF)
- Instruction Decode (ID)
- Execute (EX)
- Memory Access (MEM)
- Write Back (WB)

Hazard handling is implemented to ensure correct program execution without unnecessary stalls, and forwarding paths are used to improve performance.

---

## Features
- **RISC-V RV32I instruction set** support.
- **5-stage pipeline** architecture.
- **Forwarding unit** to resolve data hazards.
- **Hazard detection unit** to insert stalls when needed.
- **Pipeline registers** between each stage (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`).
- **ALU operations** supporting arithmetic, logical, shift, and comparison instructions.
- **Instruction & data memory modules**.
- **Simulation testbench** for verification.

---

## Pipeline Stages
1. **IF (Instruction Fetch)**  
   Fetches the next instruction from instruction memory using the Program Counter (PC).

2. **ID (Instruction Decode)**  
   Decodes the instruction, reads source registers, and generates control signals.

3. **EX (Execute)**  
   Performs ALU operations, calculates branch targets, and determines branch decisions.

4. **MEM (Memory Access)**  
   Reads from or writes to data memory for load/store instructions.

5. **WB (Write Back)**  
   Writes results back to the register file.

---

## Simulation
1. **Using Icarus Verilog**
   ```bash
   iverilog -o processor.vvp *.v
   vvp processor.vvp

2. **Viewing Waveforms**

```bash
gtkwave dump.vcd
```

---

## Block Diagram

![RISC-V Pipeline Diagram](CircuitDiagramme.png)

---

## Future Improvements

- Implement branch prediction.
- Add more RISC-V extensions (e.g., M for multiplication/division).
- Integrate with FPGA board for hardware testing.

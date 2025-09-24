# VHDL Processor Datapath

A single-cycle processor datapath designed and implemented in **VHDL** as part of the *Circuit Design* module at the University of York.  

The design includes:
- **ALU** – arithmetic and logic operations with overflow/zero flags  
- **Register Bank** – 8 general-purpose registers with synchronous write  
- **Program Counter** – increment and branch logic  
- **Instruction Register** – instruction fetch + decode  
- **RAM Interface** – external memory access  

---

## Results
- Fully functional datapath synthesised and simulated using Xilinx Vivado.  
- Awarded **77% (First Class)** in assessment.  
- Example synthesis results: ~500 LUTs, ~250 FFs, max clock ~50 MHz.  

---

## Repository structure
- **src/** – core VHDL modules (ALU, register bank, PC, IR, top level)  
- **testbench/** – testbenches for functional verification  
- **reports/** – synthesis and timing summaries from Vivado  
- **docs/** – datapath block diagram, instruction set notes  

---

## Example
![Datapath Block Diagram](docs/datapath_diagram.png)

---

## Tools
- **Language:** VHDL  
- **Software:** Xilinx Vivado  
- **Target FPGA:** Xilinx Artix-7 (Basys3 board)  

---

## Author
Arman Babol – University of York, 2024  

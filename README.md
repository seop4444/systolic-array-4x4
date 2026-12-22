# 4×4 Systolic Array (Verilog)

A simple 4×4 output-stationary systolic array implemented in Verilog.

This project is for practicing RTL design and understanding how data moves between processing elements in a systolic array.

## Design

- 4×4 array with 16 processing elements (PEs)
- Signed 8-bit inputs and 32-bit accumulators
- Each PE performs multiplication and accumulation
- Input A moves horizontally, and input B moves vertically
- Reset, enable, and accumulator clear signals

## Files

| File | Description |
|------|-------------|
| pe_os.v | Processing element |
| systolic_array_4x4.v | 4×4 array |
| tb_pe_os.v | PE testbench |
| tb_systolic_array_4x4.v | Array testbench |

## Verification

I used Vivado simulation to test the PE and the 4×4 array.

- PE: multiplication, accumulation, and accumulator reset
- Array: initial test using the output of PE(3,3)

The testbench currently checks only PE(3,3). Verification of all 16 outputs and complete matrix multiplication is still in progress.


## Synthesis (Vivado 2025.1)

The 4×4 array was synthesized with Xilinx Vivado 2025.1 to check its logic resource usage.

**Target device:** Xilinx Artix-7 (`xc7a75tfgg484-1`, school lab kit)

### Resource Utilization

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Slice LUTs | 1,474 | 47,200 | 3.12% |
| Slice Registers (FFs) | 704 | 94,400 | 0.75% |
| DSP | 0 | 180 | 0.00% |
| Block RAM | 0 | 105 | 0.00% |

### Notes

- All 16 PEs are included in the synthesized design.
- The INT8 multiply-accumulate logic was mapped to LUTs and carry chains (320 CARRY4 cells); no DSP or Block RAM was used.
- The array is synthesized as a standalone top module, so all 16 32-bit accumulator outputs (512 bits) and 68 input bits appear as device pins (580 I/O, more than the 285 available). This is a property of the test top level, not of the array logic.
- Placement, routing, and timing analysis have not been performed yet.

### Next Steps

- Verify all 16 outputs against a Python reference for full matrix multiplication
- Add a top-level wrapper that reads results sequentially (output multiplexing/serialization) to fit the device I/O
- Run implementation and timing analysis

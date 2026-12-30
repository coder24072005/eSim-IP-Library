# Configurable Clock Divider (cfgclkdiv)

## Description

The Configurable Clock Divider is a reusable digital IP module developed using Verilog HDL. It divides the input clock frequency according to a programmable division value.

The module uses an 8-bit counter and a comparison mechanism to toggle the output clock after the selected number of input clock cycles.

## Features

- Programmable clock division.
- 8-bit division control input.
- Synchronous active-high reset.
- Output remains LOW when the division value is zero.
- Designed using synthesizable Verilog HDL.

## Input and Output Ports

| Port | Direction | Width | Description |
|---|---|---|---|
| clk | Input | 1 bit | Input clock |
| rst | Input | 1 bit | Synchronous active-high reset |
| div_value | Input | 8 bits | Programmable division value |
| out | Output | 1 bit | Divided clock output |

## Functional Description

The counter increments on every positive edge of the input clock. When the counter reaches `div_value - 1`, it resets to zero and toggles the output. Therefore, the output clock period is twice the programmed division value multiplied by the input clock period.

For a zero division value, the counter and output are held at zero.

## Simulation and Verification

The design is verified using a Verilog testbench with Icarus Verilog. Test cases include:

- Division value of 2.
- Division value of 4.
- Division value of 8.
- Division value of 0.
- Synchronous reset operation.

## Files

- `Verilog/`: Verilog design and testbench files.
- `eSim/`: eSim test circuit project files.

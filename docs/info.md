## How it works

This project implements an 8-bit configurable exact and approximate multiplier with a 32-bit multiply-accumulate (MAC) unit.

The design accepts two 8-bit operands, A and B. The mode input selects either exact multiplication or approximate multiplication.

The approximate multiplier rounds the exact product to the nearest multiple of 16.

The MAC unit accumulates the selected multiplication result when enabled. The accumulator can also be reset.

## How to test

The design can be tested using the Tiny Tapeout Cocotb testbench.

The tests cover:
- Exact multiplication
- Approximate multiplication
- MAC accumulation in exact mode
- MAC accumulation in approximate mode
- Accumulator reset
- Output selection and byte selection

## External hardware

No external hardware is required. The design can be controlled and its outputs observed using the Tiny Tapeout input and output pins.

# Configurable Exact and Approximate Multiplier with Multiply-Accumulate (MAC)

**Tiny Tapeout submission, SKY130 130nm, SKY-26e shuttle**

- [Read the full project documentation](docs/info.md)
- [View the project repository](https://github.com/vaishnavipatil5/customizable-exact-approximate-multiplier-mac)

## What is this?

This project implements a compact **8-bit configurable exact and approximate multiplier with a 32-bit Multiply-Accumulate (MAC) unit**.

Unlike conventional multiplication, which produces an exact product of two input operands, this design supports both exact and approximate multiplication modes. The user can select the required operating mode through the input control signals.

In exact mode, the design produces the mathematically correct multiplication result. In approximate mode, the product is rounded to the nearest multiple of 16 to demonstrate reduced-precision multiplication.

The MAC unit accumulates the selected multiplication results into a 32-bit accumulator, supporting repeated multiply-accumulate operations.

The complete design was implemented through the **Tiny Tapeout SKY130 digital ASIC flow**, generating a final GDSII layout suitable for submission.

## Design summary

- **Architecture:** 8-bit configurable multiplier with MAC
- **Function:** Exact and approximate multiplication with accumulation
- **Operand width:** 8 bits
- **Product width:** 16 bits
- **Accumulator width:** 32 bits
- **Multiplication modes:** Exact and approximate
- **Approximation:** Rounding to the nearest multiple of 16
- **Accumulation:** 32-bit multiply-accumulate operation
- **Output:** Product and accumulator selection
- **Output width:** 8 bits
- **Byte selection:** 16-bit product and 32-bit accumulator
- **HDL:** Verilog
- **Technology:** SKY130 130nm
- **Target:** Tiny Tapeout SKY-26e
- **Top module:** `tt_um_vaishnavipatil5_configurable_multiplier_mac`
- **Implementation:** RTL-to-GDSII
- **Verification:** RTL simulation and gate-level simulation passed

## How does it work?

The multiplier accepts two 8-bit input operands, A and B.

In exact multiplication mode, the two operands are multiplied to produce an exact 16-bit product.

In approximate multiplication mode, the exact product is rounded to the nearest multiple of 16, producing an approximate multiplication result.

The mode selection input determines whether the exact or approximate multiplication result is selected.

The MAC unit receives the selected product and adds it to the 32-bit accumulator whenever the accumulation enable signal is activated.

The accumulator can be reset independently, allowing a new accumulation operation to begin.

The output selection logic allows either the multiplication product or the accumulated result to be observed. Since the output interface is 8 bits wide, byte selection is used to access different portions of the 16-bit product or 32-bit accumulator.

Thus, the overall architecture combines:

**Exact Multiplication + Approximate Multiplication + Mode Selection + Multiply-Accumulate Operation + Output Selection**

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that makes it easier and more affordable to manufacture small digital and analog designs on real silicon.

To learn more, visit:

https://tinytapeout.com/

## Project Team

This project was executed by:

Afra Feroz, Vaishnavi Patil, and Dr. Ramavenkateshwaran

Department of Electronics and Communication Engineering (ECE), RV College of Engineering (RVCE), Bengaluru.

## Resources

- [Tiny Tapeout](https://tinytapeout.com/)
- [Tiny Tapeout FAQ](https://tinytapeout.com/faq/)
- [Digital Design Lessons](https://tinytapeout.com/digital_design/)
- [Build Your Design Locally](https://www.tinytapeout.com/guides/local-hardening/)

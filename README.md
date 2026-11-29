Configurable Exact and Approximate Multiplier with Multiply-Accumulate (MAC)

Tiny Tapeout submission, SKY130 130nm, SKY-26e shuttle

- "Read the full project documentation" (docs/info.md)
- "View the project repository" (https://github.com/vaishnavipatil5/customizable-exact-approximate-multiplier-mac)

What is this?

This project implements an 8-bit configurable exact and approximate multiplier with a 32-bit Multiply-Accumulate (MAC) unit.

A multiplier performs multiplication of two binary operands to generate a product. The proposed design supports both exact and approximate multiplication, allowing the user to select the required operating mode.

In exact mode, the design produces the mathematically correct multiplication result. In approximate mode, the product is rounded to the nearest multiple of 16 to demonstrate reduced-precision multiplication.

The MAC unit accumulates the selected multiplication results into a 32-bit accumulator, supporting repeated multiply-accumulate operations.

The complete design was implemented through the Tiny Tapeout SKY130 digital ASIC flow, generating a final GDSII layout suitable for shuttle submission.

Design summary

- Architecture: 8-bit configurable multiplier with MAC
- Function: Exact and approximate multiplication with accumulation
- Operand width: 8 bits
- Product width: 16 bits
- Accumulator width: 32 bits
- Multiplication modes: Exact and approximate
- Approximation: Rounding to the nearest multiple of 16
- Accumulation: 32-bit multiply-accumulate operation
- Output: Product or accumulator selection
- Output interface: 8-bit output with byte selection
- HDL: Verilog
- Technology: SKY130 130nm
- Target: Tiny Tapeout SKY-26e
- Top module: "tt_um_vaishnavipatil5_configurable_multiplier_mac"
- Implementation: RTL-to-GDSII
- Verification: RTL simulation and gate-level simulation

How does it work?

The design accepts two 8-bit input operands, A and B.

In exact multiplication mode, the operands are multiplied to produce an exact 16-bit product.

In approximate multiplication mode, the exact product is rounded to the nearest multiple of 16. This provides a simple approximate multiplication implementation.

The mode selection input determines which multiplication result is selected.

The MAC unit receives the selected product and adds it to the 32-bit accumulator whenever the accumulation enable signal is activated.

The accumulator can be reset independently, and the output selection logic allows either the multiplication product or accumulated result to be observed.

Since the output interface is 8 bits wide, byte selection is used to access different portions of the 16-bit product or 32-bit accumulator.

Thus, the overall architecture combines:

Exact Multiplier + Approximate Multiplier + Mode Selection + 32-bit Accumulator + Output Selection

What is Tiny Tapeout?

Tiny Tapeout is an educational project that makes it easier and more affordable to manufacture small digital and analog designs on real silicon.

To learn more, visit:

https://tinytapeout.com/

Project Team

This project was executed by
Afra Feroz, Vaishnavi Patil, and Dr. Ramavenkateshwaran 
RV College of Engineering (RVCE), Bengaluru

Resources

- "Tiny Tapeout" (https://tinytapeout.com/)
- "Tiny Tapeout FAQ" (https://tinytapeout.com/faq/)
- "Digital Design Lessons" (https://tinytapeout.com/digital_design/)
- "Build Your Design Locally" (https://www.tinytapeout.com/guides/local-hardening/)

<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a two-input AND gate. Input A is connected to `ui[0]`, input B is connected to `ui[1]`, and the result is driven on `uo[0]` (`OUTPUT`). The output is high (logic 1) only when both A and B are high; otherwise, the output is low (logic 0).

| A (`ui[0]`) | B (`ui[1]`) | OUTPUT (`uo[0]`) |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## How to test

Apply logic levels to inputs A and B, then observe OUTPUT. Test all four input combinations shown in the truth table. OUTPUT should remain low for the first three combinations and become high only when both A and B are high. No clock signal is required because the circuit is combinational.

## External hardware

No special external hardware is required. Two logic-level input sources and an LED or logic analyzer can be used to drive the inputs and observe OUTPUT.

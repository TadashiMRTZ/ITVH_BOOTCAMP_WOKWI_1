<!---
This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This combinational digital circuit takes 8 binary inputs (`IN0` to `IN7`) from a DIP switch and drives 8 outputs (`OUT0` to `OUT7`) connected to a 7-segment display. The first four inputs (`IN0`–`IN3`) pass through NOT gates (inverters), so their corresponding segments (`OUT0`–`OUT3`) turn off when the switch is ON and turn on when the switch is OFF. The remaining four inputs (`IN4`–`IN7`) are wired directly as pass-through signals to `OUT4`–`OUT7`.

## How to test

Toggle the 8 input DIP switches (`IN0`–`IN7`) and observe the 7-segment display:
- Flipping switches `IN0` to `IN3` turns OFF their corresponding output segments (`OUT0`–`OUT3`) because of the NOT gates.
- Flipping switches `IN4` to `IN7` turns ON their corresponding output segments (`OUT4`–`OUT7`) directly.

## External hardware

Uses the onboard 8-bit DIP switch for inputs and the onboard 7-segment display for outputs.

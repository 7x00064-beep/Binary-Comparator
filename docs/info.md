<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

his project is a 4-bit digital magnitude comparator designed using basic logic gates (AND, OR, and NOT). 
The circuit takes two 4-bit binary numbers ($A_3A_2A_1A_0$ and $B_3B_2B_1B_0$) from the 8 input pins (`ui_in[7:0]`). First, it compares each corresponding bit pair using XOR/XNOR logic blocks to check for bit-by-bit equality. Then, cascading combinational logic evaluates the bits from the most significant bit (MSB) to the least significant bit (LSB) to determine the relationship between the two numbers ($A > B$, $A < B$, or $A = B$). Finally, the result is routed to the output pins (`uo_out`) to drive the 7-segment display, visually indicating the comparison outcome.

## How to test

1. **Start Simulation:** Click the green play button (▶) in Wokwi to start the simulation.
2. **Set Inputs:** Use the 8-position DIP switch connected to the input pins (`ui_in`) to enter two 4-bit binary numbers:
   * Switches 1–4 represent the first 4-bit number ($A$).
   * Switches 5–8 represent the second 4-bit number ($B$).
3. **Advance Clock (if needed):** Toggle the clock or press the "Step" button to propagate signals if clocked registers are active, or press the `RESET` button to clear the state.
4. **Observe Output:** Look at the 7-segment display connected to the output pins (`uo_out`). Change the input switch combinations to verify that the display updates to reflect whether $A$ is greater than, less than, or equal to $B$.

## External hardware

No external hardware is required beyond the standard Tiny Tapeout demo board components (DIP switches for inputs and the onboard 7-segment LED display for outputs).

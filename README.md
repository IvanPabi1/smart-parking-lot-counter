# Smart Parking Lot Counter

Final project for Intro to Digital Systems (CENG 142), built in a team of two.

A 4-bit digital counter that tracks cars in a parking lot. It stops at zero and at a preset maximum, and lights a LED when the lot is full.

## Features
- Up and Down inputs for cars entering and leaving
- Adjustable maximum (4-bit, up to 15)
- Overflow and underflow prevention
- "Full" LED
- Current count shown on a 16-segment display

## How it works
A 74LS193 up/down counter holds the count and changes on a rising edge of its UP or DOWN input.

- **Full check:** XOR gates compare each count bit (Q) with the maximum (M), and OR gates combine the results:
  `O = (QD ⊕ MD) + (QC ⊕ MC) + (QB ⊕ MB) + (QA ⊕ MA)`
  `O` is 0 when the count equals the maximum. This blocks the Up input and turns on the Full LED.
- **Empty check:** `U = QD + QC + QB + QA`
  `U` is 0 when the count is 0, which blocks the Down input.
- **Display:** an ATF22V10 programmed as a decoder drives the display.

## Simulation
Count = 2, Max = 2 (full):

![Full lot](Images/logisim_full.png)

Count = 0, Max = 8:

![Empty lot](Images/logisim_empty.png)

The counter in Logisim is a custom block that behaves like the 74LS193.

## Wiring
![Wiring diagram](Images/wiring_diagram.png)

![Display pin mapping](Images/display_pinout.png)

## Hardware and tools
- 74LS193 counter, 74LS86 (XOR), 74LS32 (OR), 74LS08 (AND), 74LS04 (NOT)
- ATF22V10 decoder and LTP-587G 16-segment display
- Digilent board, Digilent WaveForms, Logisim 2.7.1

| Signal | DIO pins |
|---|---|
| Maximum (MD to MA) | 0-3 |
| Up | 4 |
| Down | 5 |

## Limitation
The full check only detects when the count *equals* the maximum. If the maximum is lowered below the current count, counting up is not blocked. A magnitude comparator would fix this.

## Files
- `project_implementation.circ`: Logisim circuit
- `Images/`: simulation, wiring diagram and display pin mapping
- `Documentation/`: full project report

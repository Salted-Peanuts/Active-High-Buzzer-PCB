# Active-High Buzzer PCB

A through-hole active buzzer module controlled by one microcontroller GPIO pin. Set the signal pin HIGH for a steady tone, or LOW for silence.

I designed this module after finding that some off-the-shelf buzzers switched on when I pulled the signal LOW. I wanted a board I could hand solder that would sound when the signal went HIGH.

**Build status** — I’ve assembled and tested the v1.0 PCB. It works as designed.

![Gerber preview of the bare PCB, showing the component side on the left and the rear silkscreen on the right](images/pcb-preview.png)

## Wiring

With the component side facing you and the header at the bottom, the pads read **V · S · G** from left to right.

| Header marking | J1 pin | Connect to |
| --- | --- | --- |
| V | 3 | 3.3 V or 5 V supply, matched to the buzzer fitted. |
| S | 2 | Microcontroller GPIO. HIGH turns the buzzer on. |
| G | 1 | Common ground with the microcontroller. |

I tested the prototype circuit at both **3.3 V and 5 V**. If you plan to run a nominal 5 V buzzer at 3.3 V, check that its rated operating range includes 3.3 V.

## Hardware

The 22 × 32 mm, two-layer board uses six through-hole parts. The M3 entry in the PCBWay parts export is a 3.2 mm mounting hole connected to ground.

| Ref | Part | Role |
| --- | --- | --- |
| BZ1 | Polarised active buzzer, 12 mm body, 7.6 mm pin spacing | Generates its own tone from DC |
| Q1 | BC337, TO-92 | Switches the buzzer on the ground side |
| R1 | 680 Ω, mounted vertically | Limits current into the transistor base |
| R2 | 10 kΩ, mounted vertically | Pulls the base low while the GPIO is floating |
| D1 | 1N4004, DO-41 | Flyback diode across the buzzer, band towards V |
| J1 | 1 × 3 pin header, 2.54 mm pitch | Power, signal and ground |

[Download the v1.0 fabrication ZIP](fabrication/buzzer-cust.kicad_pcb.zip) for the Gerbers, drill files and PCBWay manufacturing exports.

## Arduino IDE

No additional libraries are required. The active buzzer generates its own tone. Configure the GPIO connected to **S** as an `OUTPUT` with `pinMode()`, then use `digitalWrite()` to set it `HIGH` for sound or `LOW` for silence.

## Licence

Hardware design © 2026 Salted-Peanuts. Licensed under [CERN-OHL-S-2.0](LICENSE).

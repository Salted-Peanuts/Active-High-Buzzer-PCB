# Active-High Buzzer PCB

A three-wire active buzzer module for Arduino, ESP32 and other microcontrollers. One GPIO controls the sound. Set it HIGH for a steady tone or LOW for silence.

I designed this module after finding that some off-the-shelf buzzers switched on when I pulled the signal LOW. I wanted a board I could hand solder that would sound when the signal went HIGH.

**Build status** — I’ve assembled and tested the v1.0 PCB. It works as designed.

| Assembled v1.0 module | Installed with one M3 screw |
| --- | --- |
| ![Blue buzzer PCB with a BC337 driver and right-angle header](images/assembled.webp) | ![Buzzer mounted in an enclosure with the three-wire cable connected](images/installed.webp) |

## Wiring

With the component side facing you and the header at the bottom, the pads read **V · S · G** from left to right.

| Header marking | J1 pin | Connect to |
| --- | --- | --- |
| V | 3 | 3.3 V or 5 V supply, matched to the buzzer fitted. |
| S | 2 | Microcontroller GPIO. HIGH turns the buzzer on. |
| G | 1 | Common ground with the microcontroller. |

I tested the prototype circuit at both **3.3 V and 5 V**. If you plan to run a nominal 5 V buzzer at 3.3 V, check that its rated operating range includes 3.3 V.

## Hardware

The 22 × 32 mm, two-layer board uses six through-hole parts. The central 3.2 mm mounting hole takes an M3 screw and is connected to ground. I fitted a right-angle header so the cable runs parallel to the board.

| Ref | Part | Role |
| --- | --- | --- |
| BZ1 | Polarised active buzzer, 12 mm body, 7.6 mm pin spacing | Generates its own tone from DC |
| Q1 | BC337, TO-92 | Switches the buzzer on the ground side |
| R1 | 680 Ω, mounted vertically | Limits current into the transistor base |
| R2 | 10 kΩ, mounted vertically | Pulls the base low while the GPIO is floating |
| D1 | 1N4004, DO-41 | Flyback diode across the buzzer, band towards V |
| J1 | 1 × 3 pin header, 2.54 mm pitch | Power, signal and ground |

## Assembly

| Component side | Back of the board |
| --- | --- |
| ![Bare PCB showing buzzer polarity, diode stripe and V S G pin order](images/front.webp) | ![Rear silkscreen showing the voltage range and active-high trigger](images/back.webp) |

Match the buzzer’s positive lead to **+** and the band on D1 to the stripe on the PCB. Check the BC337 pinout before soldering. When I fitted it backwards on the prototype, the buzzer still worked but was much quieter.

[View the Gerber preview](images/pcb-preview.png) or [download the v1.0 fabrication ZIP](fabrication/buzzer-cust.kicad_pcb.zip) for the Gerbers, drill files and PCBWay manufacturing exports.

## Arduino IDE

No additional libraries are required. The active buzzer generates its own tone. Configure the GPIO connected to **S** as an `OUTPUT` with `pinMode()`, then use `digitalWrite()` to set it `HIGH` for sound or `LOW` for silence.

## Licence

Hardware design © 2026 Salted-Peanuts. Licensed under [CERN-OHL-S-2.0](LICENSE).

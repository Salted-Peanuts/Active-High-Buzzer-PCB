# Active-High Buzzer PCB

A through-hole active buzzer module controlled by one microcontroller GPIO pin. Set the signal pin HIGH for a steady tone, or LOW for silence.

I built it for my [Arduino Nano ESP32 KOTH Timer](https://github.com/Salted-Peanuts/KOTH-Timer) after getting frustrated with inconsistent store-bought buzzer modules. 

The prototype circuit is tested and working. I'm waiting on the first v1.0 PCBs and will add photos once I've assembled one.

![Gerber preview of the bare PCB, showing the component side on the left and the rear silkscreen on the right](images/pcb-preview.png)

## Wiring

With the component side facing you and the header at the bottom, the pads read **V · S · G** from left to right.

| Header marking | J1 pin | Connect to |
| --- | --- | --- |
| V | 3 | Buzzer supply. I used both 3.3 V and 5 v on the prototype (ensure you're using an appropriate buzzer for the voltage). |
| S | 2 | Microcontroller GPIO. HIGH turns the buzzer on. |
| G | 1 | Common ground with the microcontroller. |

The PCB is marked **3.3 V – 5 V**. Choose the supply to suit the buzzer you fit. A 5v buzzer component can be installed and used at 3.3v. 

## Hardware

The 22 × 32 mm, two-layer board uses through-hole parts and has one 3.2 mm mounting hole for an M3 screw.

| Ref | Part | Role |
| --- | --- | --- |
| BZ1 | Polarised active buzzer, 12 mm body, 7.6 mm pin spacing | Generates its own tone from DC |
| Q1 | BC337, TO-92 | Switches the buzzer on the ground side |
| R1 | 680 Ω | Limits current into the transistor base |
| R2 | 10 kΩ | Pulls the base low while the GPIO is floating |
| D1 | 1N4004, DO-41 | Flyback diode across the buzzer, band towards V |
| J1 | 1 × 3 pin header, 2.54 mm pitch | Power, signal and ground |

[Download the v1.0 fabrication ZIP](fabrication/buzzer-cust.kicad_pcb.zip) for the Gerbers, drill files and PCBWay manufacturing exports.

## Arduino IDE

No additional libraries are required. The active buzzer generates its own tone. Configure the GPIO connected to **S** as an `OUTPUT` with `pinMode()`, then use `digitalWrite()` to set it `HIGH` for sound or `LOW` for silence.

## Licence

Hardware design © 2026 Salted-Peanuts. Licensed under [CERN-OHL-S-2.0](LICENSE).

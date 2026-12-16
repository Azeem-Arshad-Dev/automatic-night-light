# Automatic Night Light

A dark-activated LED switch made from an LDR and two BC547 transistors wired as a Darlington pair. A white LED turns on when the room gets dark and off again when the light comes back. There is no microcontroller and no code.

This was our project for Electronic Devices & Applications (4th semester, University of Lahore), submitted to Ms. Kinzah Noor in December 2026.

## How it works

The circuit runs from a 9 V battery and has four parts.

1. **Light sensor.** The LDR sits at the bottom of a voltage divider. R1 (10 k) and the 100 k preset VR1 form the top half. Their junction is point A, which feeds the base of Q1. In light the LDR is about 1 to 5 k and pulls point A down to 0.1 to 0.3 V. In the dark its resistance rises to tens or hundreds of k, so point A rises.
2. **Switch.** Q1's emitter drives Q2's base, so the two BC547s act as one transistor with a gain of roughly 40,000. Both base-emitter junctions need about 1.2 V together. Below that the pair is in cutoff and the LED is off. Above it the pair turns on, the collector node drops to about 0.7 V and the LED lights. Point A then stays near 1.3 V.
3. **Delay.** C1 (100 µF) sits across the LDR. It has to charge before point A can rise, so the LED waits about 0.9 s (VR1 in the middle) after it gets dark. Short shadows and the 100 Hz flicker of mains lamps don't reach the transistors. When light returns, C1 empties in about 0.03 s and the LED goes off almost at once.
4. **Output and power.** The LED and R2 (330 Ω) run from the + rail into the collectors, which keeps the LED at about 13 mA. The battery feeds the rail through switch S1 and a 1N4007 diode (D1), which blocks current if the battery is clipped on backwards. The rail sits at about 8.3 V.

VR1 sets how dark it has to get. The LED turns on when the LDR goes above about 0.17 × (R1 + VR1): 1.8 k with VR1 at zero, 10.4 k with it in the middle and 19.1 k at maximum.

The circuit draws about 13.4 mA with the LED on and 0.14 mA in daylight. That gives roughly 35 hours of light from an alkaline 9 V battery.

## Components

| # | Part | Qty |
|---|------|-----|
| 1 | LDR, 5 mm (e.g. GL5528) | 1 |
| 2 | BC547 NPN transistor (Q1, Q2) | 2 |
| 3 | Resistor 10 k, 1/4 W (R1) | 1 |
| 4 | Preset potentiometer 100 k (VR1) | 1 |
| 5 | Electrolytic capacitor 100 µF, 16 V (C1) | 1 |
| 6 | Resistor 330 Ω, 1/4 W (R2) | 1 |
| 7 | White LED, 5 mm (LED1) | 1 |
| 8 | Diode 1N4007 (D1) | 1 |
| 9 | 9 V battery and snap connector (B1) | 1 |
| 10 | SPST slide switch (S1, final build) | 1 |
| 11 | Half-size breadboard and jumper wires | 1 set |

## Files

```
docs/
  Automatic_Night_Light_Documentation.pdf   project report: circuit diagram, working principle,
                                            design calculations, simulation results, testing plan
  Wiring_Details.pdf                        hole-by-hole breadboard assembly guide with a picture per step,
                                            safety checks, calibration, troubleshooting, veroboard notes
```

## Building and testing it

Follow `docs/Wiring_Details.pdf`. It places every part by breadboard hole (Q1 in e10 to e12, Q2 in e15 to e17, point A on row 11, and so on) and builds the circuit in six steps. Keep the battery unclipped until the safety checks in Section 7 pass.

Once it is powered:

1. In normal room light the LED stays off.
2. Cover the LDR with a finger. The LED should come on within about 2 s and go off as soon as you uncover it.
3. Darken the room to the level you want and turn VR1 slowly until the LED just comes on.

Expected readings with a multimeter: about 8.3 V on the + rail, about 1.3 V at point A when dark, and about 4.4 V across R2 when the LED is on (4.4 V / 330 Ω ≈ 13 mA).

## Simulation

The design was simulated in ngspice with a BC547B model, a 1N4007 model and a white LED model, with the LDR replaced by a swept or switched resistor. The results are in Section 9 of the report: the LED goes from off to full brightness over a change of about 17% in LDR resistance, and changing the transistor gain from 110 to 800 moves the switching point by only about 5%. The netlist itself is not in this repo.

## Group members

| Name | SAP ID |
|------|--------|
| Azeem | 70180312 |
| Abubakar Bin Kaleem | 70180889 |

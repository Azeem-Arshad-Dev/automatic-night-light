# Automatic Night Light

A dark-activated LED switch made from an LDR and two BC547 transistors wired as a Darlington pair. A white LED turns on when the room gets dark and off again when the light comes back. There is no microcontroller and no code.

This was our project for Electronic Devices & Applications (4th semester, University of Lahore), submitted to Ms. Kinzah Noor in December 2026. The final circuit is soldered on veroboard. We prototyped it on a breadboard first, and that documentation is kept in `docs/` as it was.

## How it works

The circuit runs from a 9 V battery and has four parts.

1. **Light sensor.** The LDR sits at the bottom of a voltage divider. R1 (10 k) and VR1, a 10 k potentiometer (B10K), form the top half. Their junction is point A, which feeds the base of Q1. In light the LDR is about 1 to 5 k and pulls point A down to about 0.5 V. In the dark its resistance rises to tens or hundreds of k, so point A rises.
2. **Switch.** Q1's emitter drives Q2's base, so the two BC547s act as one transistor with a gain of roughly 40,000. Both base-emitter junctions need about 1.2 V together. Below that the pair is in cutoff and the LED is off. Above it the pair turns on, the collector node drops to about 0.7 V and the LED lights. Point A then stays near 1.4 V.
3. **Delay.** C1 (100 µF) sits across the LDR. It has to charge before point A can rise, so the LED waits about 0.1 s after it gets dark, and the 100 Hz flicker of mains lamps doesn't reach the transistors. When light returns the LED goes off within about 0.04 s.
4. **Output and power.** The LED and R2 (330 Ω) run from the + rail into the collectors, which keeps the LED at about 13 mA. The battery feeds the rail through switch S1 and a 1N4007 diode (D1), which blocks current if the battery is clipped on backwards. The rail sits at about 8.3 V.

VR1 sets how dark it has to get. The LED turns on when the LDR goes above about 0.17 × (R1 + VR1): 1.7 k with VR1 at zero, 2.6 k in the middle and 3.5 k at maximum. With a 10 k pot that is a dim room rather than full darkness. A 100 k pot would push it up to about 19 k.

The circuit draws about 13.6 mA with the LED on and 0.5 mA in daylight. That gives roughly 37 hours of light from an alkaline 9 V battery.

## Components

| # | Part | Qty |
|---|------|-----|
| 1 | LDR, 5 mm (e.g. GL5528) | 1 |
| 2 | BC547 NPN transistor (Q1, Q2) | 2 |
| 3 | Resistor 10 k, 1/4 W (R1) | 1 |
| 4 | Potentiometer 10 k linear, B10K (VR1) | 1 |
| 5 | Electrolytic capacitor 100 µF, 16 V (C1) | 1 |
| 6 | Resistor 330 Ω, 1/4 W (R2) | 1 |
| 7 | White LED, 5 mm (LED1) | 1 |
| 8 | Diode 1N4007 (D1) | 1 |
| 9 | 9 V battery and snap connector (B1) | 1 |
| 10 | SPST slide switch (S1) | 1 |
| 11 | Veroboard (dot pattern), hook-up wire, solder | 1 set |

## Files

```
docs/
  veroboard/                                   final build (current)
    Automatic_Night_Light_Documentation_Veroboard.pdf
                                               project report: circuit diagram, board layout, working principle,
                                               design calculations, simulation results, testing plan
    Wiring_Details_Veroboard.pdf               hole-by-hole veroboard guide: part placement, all 14 wires on the
                                               back, a picture per step, safety checks, calibration, troubleshooting
  Automatic_Night_Light_Documentation.pdf      breadboard prototype report (100 k preset), kept as it was
  Wiring_Details.pdf                           breadboard prototype wiring guide, kept as it was
```

## Building and testing it

Follow `docs/veroboard/Wiring_Details_Veroboard.pdf`. Each hole is named by row letter and column number (Q1 in d17 to d19, Q2 in d24 to d26, point A at C1's + pad d21, and so on). Every pad on the board is separate, so the parts go on the front and 14 insulated wires join the pads on the back. The guide builds it in six steps: three for placing parts and three for wiring. Keep the battery unclipped until the safety checks in Section 7 pass.

Once it is powered:

1. In normal room light the LED stays off.
2. Cover the LDR with a finger. The LED should come on almost at once and go off as soon as you uncover it.
3. Dim the room to the level you want and turn VR1 until the LED just comes on.

Expected readings with a multimeter: about 8.3 V on the + rail, about 1.4 V at point A when dark, and about 4.4 V across R2 when the LED is on (4.4 V / 330 Ω ≈ 13 mA).

## Simulation

The design was simulated in ngspice with a BC547B model, a 1N4007 model and a white LED model, with the LDR replaced by a swept or switched resistor. For the veroboard build it was rerun with the 10 k pot. The results are in Section 9 of the veroboard report. The LED goes from off to full brightness over a change of about 15% in LDR resistance, and changing the transistor gain from 110 to 800 moves the switching point by less than 5%. The netlist itself is not in this repo.

## Group members

| Name | SAP ID |
|------|--------|
| Azeem | 70180312 |
| Abubakar Bin Kaleem | 70180889 |

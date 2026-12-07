# 01: Parts and motor checks

*December 2026*

![Parts flat-lay](../images/01-parts.jpg)

Most of the parts for the first actuator have arrived. On the mat: the WK8110 stator and rotor, an MKS ODrive Mini V1.0, an MT6701 encoder board, a 6815 bearing for the output and 6804s for the motor, M3 heat-set inserts and screws, XT60 connectors and an e-stop. There's more that didn't fit in the photo, and I'll add it to the parts list as it gets used.

## The motor

The 8110 is frameless, so it arrives as two loose pieces: the stator (the copper coils) and the rotor (the ring of magnets). No housing, no bearings, no shaft. I have to design all of that myself, but it also means the gearbox can be printed into the same parts instead of bolted on.

Before designing anything around it I wanted to know the motor was actually fine.

## Insulation

I put one probe on each phase wire and the other on the stator iron. All three read open (the meter just shows "1"), so none of the windings are shorted to the core.

## Phase resistance

Datasheet says 2.29 Ω line to line. My meter read 0.3 Ω with the probes touching each other, so I took that off each reading:

| Pair | Meter | Minus 0.3 Ω |
|---|---|---|
| A-B | ~3.5 Ω | ~3.2 Ω |
| B-C | ~3.8-4.0 Ω | ~3.6 Ω |
| A-C | ~2.8 Ω | ~2.5 Ω |

These are higher than the datasheet and not very even. The numbers kept jumping and never settled, which I think is mostly my cheap meter and how hard I was pressing the probes onto the leads. At a few ohms that matters a lot. Nothing reads zero or open, so there's no short and no broken winding. The ODrive measures phase resistance during calibration, and I'll trust that number over mine.

## Next

Fit tests. Small rings and plates printed in three sizes each, to find the right fit for the bearings, the stator hub, the rotor cup and the heat-set inserts before I print the real housing.

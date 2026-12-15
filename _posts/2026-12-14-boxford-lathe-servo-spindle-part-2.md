---
title: "Servo spindle for my Boxford TCL 240 CNC lathe, part 2: machined pulley, speed scaling, reverse and an alarm input gotcha"
date: 2026-12-14 21:00:00 +1100
description: >-
  Part 2 of the Delta ASDA-E3 servo spindle conversion on my Boxford TCL 240:
  the machined one-piece SPZ pulley, direction and speed scaling, auto tune,
  servo-on and reverse straight from the Masso's spindle optos with no relays,
  and wiring the drive alarm to the Masso's Spindle Motor Alarm with a pull-up.
categories: [project-notes]
tags: [cnc, lathe, servo, delta-asda, masso]
image: /assets/images/posts/boxford-lathe-servo-spindle-part-2/drive-layout-front.jpg
---

The servo spindle on my Boxford TCL 240 is now fully commissioned. The
machined pulley fitted first time, the Masso's S word matches spindle rpm,
M3/M4/M5 switch the servo on, reverse it and turn it off with no relays, and
the drive's alarm output trips the Masso's Spindle Motor Alarm. That last one
took a pull-up resistor: my first wiring either couldn't see a fault or
blocked homing.

[Part 1](/2026/11/22/boxford-lathe-servo-spindle-part-1/) covers the parts,
mounting, 0-10 V control and the pulley design.

![Front of the drive: the new aluminium servo pulley on the swinging plate, belted to the spindle pulley; the old stepped motor pulley sits unused top left](/assets/images/posts/boxford-lathe-servo-spindle-part-2/drive-layout-front.jpg)

## The machined pulley

I had the pulley from part 1 machined by JLCCNC in 6061, with the
±0.05 mm tolerance, threads cut, a 2D drawing for the bore and keyway, and no
finish. It slid onto the 19 mm shaft with the key engaged and no fettling.

As fitted:

- two M6 cup-point set screws, one over the key and one at 90°
- Gates XPZ 950 belt on the 115 mm spindle pulley

![Side view along the panel: the pulley hub with a set screw, the plate's button-head screws, and the belt running in line](/assets/images/posts/boxford-lathe-servo-spindle-part-2/pulley-side-view.jpg)

The belt line matched the 3D-printed test fit, and the final belt alignment
is done.

## Direction

With the belt on, M3 ran the spindle backwards. The fix is on the drive, not
the wiring. In `P1.001`, the Z digit inverts the command direction:

| Parameter | Before | After |
|---|---|---|
| `P1.001` | `0x0002` | `0x0102` (speed mode, analog command, direction inverted) |

Power cycle after changing it.

## Speed scaling

The drive's `P1.040` sets the motor rpm at 10 V. To make the Masso's S word
read spindle rpm, `P1.040` has to be the motor speed that gives the Masso's
max spindle speed (3200).

I started from the nominal pulley ratio and set `P1.040 = 4270`. S1500 then
read 1381 on the spindle encoder, so the real ratio is a bit lower than the
pitch diameters suggest. Scaling by 1500 / 1381:

| Parameter | Value | Why |
|---|---|---|
| `P1.040` | about `4640` | Motor rpm at 10 V = 3200 spindle rpm |
| `P1.055` | `5000` | Speed limit, a little above `P1.040` |
| Masso spindle max | 3200 | Unchanged |

Results: S1500 reads 1500, S2000 reads 2002, and S2300 reads 2301.

![Masso spindle panel: requested 2300 rpm, actual 2301 rpm, direction CW](/assets/images/posts/boxford-lathe-servo-spindle-part-2/masso-s2300-reads-2301.jpg)

So the motor turns about 1.45 times spindle speed. The servo's rated torque
holds up to 3000 motor rpm, which is about 2070 spindle rpm, and that covers
most of my usual 1000 to 2500 rpm range.

`P1.111`, the overspeed alarm, is still at its default of 8250 rpm. I may drop
it to about 5500 so it sits closer to `P1.055`.

## Auto tune

The default gains assume a light load. With the belt, spindle and chuck on, I
ran ASDA-Soft's auto tune with the drive as the command source, the collet
chuck fitted, about two motor turns of travel and an estimation speed of
500 rpm (`P2.105` set to 7).

| Parameter | Before | After |
|---|---|---|
| `P1.037` inertia ratio | 2 | 53.3 |
| `P2.031` stiffness | 19 | 13 |
| `P2.000` position gain | 35 | 14 |
| `P2.002` position feedforward | 50 | 0 |
| `P2.004` speed gain | 500 | 56 |
| `P2.006` speed integral | 100 | 9 |
| `P2.025` / `P2.049` | 1 | 0.8 |

It didn't need any notch filters. The inertia ratio is the big one: the
spindle and chuck reflected through the belt are over 50 times the rotor
inertia. After the tune it runs really well. If it sags
under a heavy cut, I'll raise `P2.031` a step.

## Servo on and reverse with no relays

In part 1 the servo was on whenever the drive had power (`P2.010 = 0x0001`),
and I'd planned relays for servo-on and reverse. In the end I didn't need any.

In Analogue spindle mode, the Masso G3's two spindle optocouplers follow
M3/M4/M5: the CW opto turns on with M3 and the CCW opto with M4. They're NPN
open-collector outputs, and the E3's digital inputs are sinking: an input
turns on when its pin is pulled to the 0 V of the 24 V I/O supply (about
3 mA). So the optos can drive the inputs directly:

- **CW opto** (Masso pin 5 collector, pin 4 emitter) pulls CN1 9 (DI1, SON)
  to 0 V on M3.
- **CCW opto** (pin 7 collector, pin 6 emitter) pulls CN1 10 (DI2, CMDINV) to
  0 V on M4.
- A **1N4004** from Masso pin 5 (anode) to pin 7 (cathode) means M4 also pulls
  SON low, so the servo comes on in reverse too. The diode blocks the other
  way, so M3 doesn't trigger CMDINV.
- The Mean Well HDR-15-24 feeds +24 V to COM+ (CN1 11). Its 0 V goes to the
  opto emitters and doesn't join Masso GND; the optos isolate the two.

![Wiring diagram: Masso CW opto to CN1 9 (SON), CCW opto to CN1 10 (CMDINV), a 1N4004 from Masso pin 5 to pin 7, Mean Well +24 V to CN1 11 and its 0 V to both opto emitters; below it, the alarm wiring with a 1.5 kΩ pull-up from Masso Input 15 to +12 V](/assets/images/posts/boxford-lathe-servo-spindle-part-2/spindle-wiring-reverse-son-alarm.svg)

Drive parameters:

| Parameter | Value | What it does |
|---|---|---|
| `P2.010` | `0x0101` | DI1 = SON, normally open |
| `P2.011` | `0x0106` | DI2 = CMDINV (reverse the analog speed command), normally open |

Power cycle after changing them. Set `P2.010` only after pin 9 is wired: with
`0x0001` the input is normally closed, so wiring it first means M3 turns the
servo **off**.

The pin order matters. Masso's docs don't spell out collector and emitter for
the spindle optos, but their Delta MS300 VFD example shows 5 = CW, 7 = CCW and
4/6 = common, and that's what worked.

Result: M3 runs forward, M4 runs reverse, and M5 turns the servo off. The
trade-off is that M5 now lets the spindle coast to a stop rather than ramping
down under power, and the chuck turns freely by hand when it's stopped.

## The alarm input gotcha

The E3's ALRM output (CN1 27/28) is closed when the drive is healthy and opens
on a fault. That's the drive's default (`P2.022 = 0x0007`), and I wanted to
keep it: a broken wire or a drive with no power should also show as a fault.

### First attempt: no pull-up

ALRM+ to Masso Input 15, ALRM- to Masso GND. The input read Low with the drive
healthy, but lifting the wire changed nothing. The Masso input has no pull-up,
so an open contact also reads Low, and it could never see a fault.

### Second attempt: inverted input, blocked homing

I moved the contact onto the Masso's +12 V (CN1 28 to +12 V, CN1 27 to
Input 15), so healthy read High and a fault read Low, and set Input 15 to
**Spindle Motor Alarm**, inverted. The spindle ran fine, but pressing Home did
nothing and raised "Spindle Motor Alarm". Cycling the E-stop didn't clear it,
and the drive showed no fault. With Input 15 unassigned, homing worked, so
the alarm input setup was the problem.

### The fix: a pull-up resistor, not inverted

Masso support explained that the Spindle Motor Alarm triggers on a Low to High
change, and recommended a pull-up instead of an inverted input:

| From | To |
|---|---|
| CN1 28 ALRM+ | Masso Input 15 |
| CN1 27 ALRM- | Masso GND |
| 1.5 kΩ 0.5 W resistor | Masso Input 15 to Masso +12 V |

With the drive healthy, the closed ALRM contact holds Input 15 Low. On a fault,
or if a wire comes off, the contact opens and the resistor pulls the input
High. Input 15 is set to **Spindle Motor Alarm**, not inverted, and the drive
stays at its default.

The bottom of the wiring diagram in the previous section shows it.

![The Masso G3's input terminals with a small resistor bridging Input 15 and the +12 V power terminal](/assets/images/posts/boxford-lathe-servo-spindle-part-2/masso-input15-pullup.jpg)

The machine now homes and runs normally, and pulling the ALRM wire trips the
Spindle Motor Alarm as it should.

## Next: part 3

Still to do: a parameter backup
from ASDA-Soft, and the first real cuts. Part 3 will cover cutting results:
how the servo holds speed under load compared with the old induction motor
and VFD, and whether the gains from auto tune need touching.

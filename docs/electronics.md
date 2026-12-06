# Electronics

The power line from the power station to the servo boards, and the USB connections to the MacBook.
Parts and shops: [bom.md](bom.md).

## Wiring diagram

![Wiring: the wheel line, the arm line and the USB connections](wiring.svg)

The wheels and the arm each have their own 12 V line from their own USB-C port of the power station. Both servo
boards and both cameras connect to the MacBook by USB.

## Power
The servos and boards are rated for at most 12.6 V. The power station's USB-C ports offer only 5/9/15/20/28 V (no
12 V, so a 12 V PD trigger cable gets nothing). Its car socket passes the battery voltage through (measured 13.4 V on a full charge, 2026-11-20) and isn't used. XLeRobot's
documented C300 + "12 V" cable setup has the same gap, so don't copy it. Each servo line is:
USB-C port → 20 V PD trigger cable → fixed 12 V regulator → 5 A fuse → power switch → one servo board.
- Phase 1: one line for the wheel board, and the Mac on another port. Phase 2: one line per arm board. The C300X DC
  has three USB-C ports that give 20 V at 5 A (C1 100 W, C2 and C3 140 W) plus a 15 W one (checked 2026-10-27 against
  a measured review); it weighs 2.88 kg and is 195 × 122 × 122 mm.
- The regulator is a fixed 12 V Pololu D36V50F12 (4.5 A, with over-current and thermal protection), not an
  adjustable module: an adjustable one's trimmer can be knocked above 12.6 V, which damages the servos. Check its
  output with a multimeter once before connecting a board.
- **Stop:** the power switch cuts the servos. In wheel mode the servos keep turning at the last commanded speed if
  the script or the Mac dies, so the driving code also stops the wheels when no command has arrived for 0.2 s.
- Bench work before the base drives runs on the rig's existing 12 V supply.
- **Protection matched to the weakest part.** The board is rated for at most 5 A
  ([Waveshare FAQ](https://docs.waveshare.com/Bus_Servo_Adapter_A/FAQ)). Two servos stalling draw 5.4 A, more than
  that. Protection has three layers:
  1. **Servo current limits.** Set each servo's protection current and maximum torque registers so that the limits
     of all servos on one board add up to less than 5 A. `configs/stack3d.yaml` already does this for the gripper.
     These are firmware overload protection with a delay, not a fast hard cap, so stall one servo on the bench and
     measure the current and the time to cut-out before relying on them.
  2. **A 5 A fuse** per line, to protect the wiring against a short circuit. A fuse is too slow to protect against an
     overload, which is why the limits come first.
  3. **No more servos on a board than its measured draw allows.** Log each line's current while driving (Phase 1)
     and while the arms work (Phase 2).
- The power available per port is unclear: Anker's pages give 20 V at 3 A (60 W) or at 5 A (100 W). Measure it.

## Building the power line

Soldered in stages and measured after each (on the bench the Mac charger stands in for the power station).

| Step | Page |
|---|---|
| 12 | [the whole line](build/step_12.png) |
| 12a–12e | [12a](build/step_12a.png), [12b](build/step_12b.png), [12c](build/step_12c.png), [12d](build/step_12d.png), [12e](build/step_12e.png) |
| 13 | [electronics on the cart](build/step_13.png) |

**No barrel connectors.** The build steps cut the barrel plug off the Adafruit PD cable and solder its two leads
straight to the regulator's VIN and GND (the cable is coaxial: measured 2026-11-16, the inner wire is + at 20 V and the outer strands are −), and the
regulator's output goes by 1.5 mm² wire (the user's is white for +, blue for −) into the servo board's screw terminal
([Waveshare](https://www.waveshare.com/bus-servo-adapter-a.htm)). If you'd rather keep the plug,
[SP-Elektroniikka](https://www.spelektroniikka.fi) has a
[2.1/5.5 mm socket with screw terminals](https://www.spelektroniikka.fi/p17630-dc-liitin-vastake-21mm-55mm-ruuviliitoksella-fi.html), €0.80.

## Bench test and first drive

**Bench test, 2026-11-17** (`scripts/servo.py`, Mac charger as the 20 V source, jumper on B): 12.0 V at both
servos; left wheel ID 1, right wheel renumbered to ID 2. A positive speed turns the right wheel forward and the left one
backward (they are mirrored), so `drive` sends the left one the negative speed; both wheels turned forward together.
The servos report their encoder position in wheel mode. Step 15's checks the same day: the shafts turn evenly by
hand; both protection currents read back at the factory 2015 mA (4.0 A together, under the board's 5 A); switching off
while driving stops both wheels and they stay still when it is switched back on; killing the script stops them (stop
sent at once, script gone in 0.32 s, both read speed 0 and an unchanged position). A hard crash or a pulled USB cable
can't send the stop: the power switch is the stop then.
Odometry calibrated 2026-11-20: a 2.00 m straight drive read 1.99 m (wheel radius 48 mm kept); three turns on the
spot read +1164 and -1163 deg, so the effective track is 0.340 m (`yari/servo.py`). The tyre middles measure 358 mm
apart, 42 mm wider than first drawn, so the model's wheel modules and plates moved 21 mm out each.
First drive 2026-11-20 on the Anker C300X DC (12.0 V at both servos) with `scripts/drive.py`: keyboard driving
while watching the C922, which opened as camera 0.

**Before the first drive:**
- The regulator's output reads 12 V (done on the bench), and the power switch cuts the servos.
- The 0.2 s command timeout stops the wheels when the driving script is killed.
- The servo current limits are set and read back.
- The 5 A fuse is in place.
- The power station's USB-C port stays on with only the idle servos (2 × 0.2 A) as load for 30 minutes. Its manual
  promises auto-off only after 2 h with the outputs switched off, but the no-load threshold isn't documented.

## Arm power lines

Each arm board gets its own power line and the same three-layer protection: current limits on 6 servos summing below 5 A.

Per arm board: 20 V PD cable + 12 V regulator + 5 A fuse + its own switch. Ordered 2026-11-20: Adafruit PD cable (Eckstein) and a Mean Well DDR-60G-12 (TME; 9–36 V in, 12 V 5 A out, screw terminals, output adjustable 9–13.2 V: check 12.0 V and tape the trimmer; Pololu now 63.10 € at Eckstein). Until it arrives the arm shares the wheel line. Built and working 2026-11-30, without fuse and switch for now (the stop is the USB-C plug): PD inner → 5 (+Vin), braid → 6 (−Vin), white 1.5 mm² from 3 (+Vo), blue from 1 (−Vo) (DDR-60 datasheet); 3 mm slotted screwdriver, 6 mm strip, 4.4 lb·in; mount upright only, input at the bottom (installation manual); suggested input fuse T10A.

**Ports:** three servo lines plus the Mac need four high-power USB-C ports, more than the C300X DC has, so either
the wheels share a line with one arm (if the measured draw allows) or the Mac runs on its own battery. Decide from the
Phase 1 current logs.

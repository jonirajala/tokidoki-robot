# Cart and drive base

An IKEA RÅSKOG cart with two driven wheels and a fixed head camera on a mast. Parts and shops: [bom.md](bom.md).
Power and wiring: [electronics.md](electronics.md).

![The underside: wheel modules, plates and the front angle](../images/bottom.jpg)

The underside as built: the two wheel modules (wheel, U-channel, coupler, servo), the four plates and the front angle.

The middle basket is left out to save weight. The sim model and the build pages still draw all three:

![The sim model of the base](../images/robot.png)

## Rules
- **Everything must be easy to replicate in the simulator.** Only hinge joints, casters and rigid parts. No omni or
  mecanum wheels, no soft parts, no lift yet. Every part is weighed and measured, and the MJCF is written from those
  numbers before the part is trusted. A part is chosen because it works physically, then modelled. It is not picked
  because it looks easy in MJCF.
- **No 3D printer.** Use bought parts, metal stock and hand tools only. A part that truly needs printing goes to a
  print service ([tulostan.fi](https://tulostan.fi/)) or a library printer
  ([Oodi](https://oodihelsinki.fi/en/services/urban-workshop/), €1.50 per booking).
- One phase at a time, each with one go/no-go gate.

## Requirements (Phase 1)
These are targets. Each one is checked on the real robot, not assumed.
- Mass: ≤ 15 kg in Phase 1 (cart, Mac, power station, base parts) and ≤ 20 kg in Phase 2. Weigh to confirm.
- Speed: ≥ 0.15 m/s sustained at full weight. The servo's no-load maximum is 45 RPM, which is 0.23 m/s on a
  ~100 mm wheel; it is less under load.
- Acceleration: ≥ 0.3 m/s².
- Floor: the one test floor. Thresholds and seams up to a height we measure on that floor (to fill in).
- Running time: ≥ 1 h of driving on one charge.
- Slow motion: smooth driving and turning in place at ≤ 0.05 m/s, with no stick-slip.

**Torque budget (estimate, to be checked):** at 15 kg, rolling resistance of 0.03–0.05 gives 4.5–7.5 N, and
accelerating at 0.3 m/s² adds 4.5 N. That is 9–12 N in total, or 0.25–0.3 N·m per wheel on a 0.05 m radius. The
STS3215 is rated at 10 kg·cm (≈ 0.98 N·m) continuous and stalls at 30 kg·cm, so the margin is about 2.5–3× on a
flat floor. The rolling resistance is assumed, not measured. Seams and turning in place (scrub) can use up the margin.
**Check:** a 10 min loaded run with starts, stops, slow driving and turns in place, logging servo load and
temperature.

## The base: cart, wheels, camera

**Layout:** the two back casters are replaced by two drive wheels. The two front IKEA swivel casters stay. In MJCF a
swivel caster is two hinges: a free vertical swivel and the wheel, with the measured offset between them. The C922
sits on an aluminium mast, the MacBook rides on the cart and the power station on the bottom shelf, so the weight
stays low.

**Wheel modules.** The goal is that the wheel does not hang on the servo's output bearing. Each wheel module is
built from goBILDA parts: the wheel bolts to a hub on an 8 mm REX shaft, the shaft turns in two flanged bearings set
in the two walls of a goBILDA U-channel, and a clamping coupler joins the shaft to the servo's 25T spline. Both
modules bolt to **one rigid aluminium crossmember**, which is fixed to the cart's legs at two points per side so it
cannot rotate on the round legs. This gives both wheels the same reference. In MJCF it is still one hinge per wheel,
and goBILDA publishes STEP files for the geometry.

**The cart as delivered.** The RÅSKOG sold now (405.821.81, manual AA-2475409-4) is IKEA's 2023 revision: mesh basket
floors, solid walls, two posts at each short end, and a bent tube loop as the base with the four casters screwed into
threaded sockets at its corners. **Measured 2026-10-27:** the loop is 25 mm tube, its top is 110 mm above the floor
with the casters on, and the bottom basket's floor is 20 mm above that. Nothing on top of a rail may stand taller
than 20 mm, so only bolt heads go up there.

**Mount as built (build steps below).** The rails' underside is at 85 mm, above the channel's top (72 mm), so the
whole mount hangs *under* the rails. The crossmember is a 30×30 angle run under the two side rails with its flange
about 230–260 mm from the back rail's outer face, leg pointing down at its front edge. Tried on the cart 2026-11-02:
the side rails curve at the drive end and only run straight and 444 apart from about 105 mm forward, and an angle
there leaves no room for the wheel between it and the end bar, so the angle sits further forward on the straight part, bolted down through each rail (head on the rail, nyloc under the leg). Per side, two
50×5 aluminium plates (280 mm) run under the back rail, with two washers between rail and plate, and under the
angle's flange, bolted down through both, so each side is held at two points and can't rotate. The U-channel hangs
6 mm under the outer plate and the servo's angle bracket 15 mm under the inner plate, on M4 nuts and washers with the
bolt heads inside the channel and under the bracket and nylocs on top of the plate; those few washers are also the
leveling. Only snug on the tube bolts: the thin tube dents. All bolts are M4 in 4.5 mm holes. The positions in
`yari/envs/mobile` (channels at ±112 mm, wheels at ±158 mm, the axle about 70 mm ahead of the back rail's centreline) are still estimates
from the RÅSKOG drawing except where marked measured. The outside width across the side rails, the front angle's
444 mm, was measured 2026-10-28 at 444 ± 2 mm.

**Servo mount.** The ST3215 (45.22 × 24.72 × 35 mm, output axis 10.11 mm from one end) has its only mounting holes
on the output face: four 1.6 mm pilot holes for its own self-tapping screws, on the body side of the shaft, 18.41 and
42.86 mm from the shaft end and 20.5 mm apart (Waveshare drawing SCS215; no side holes). So each servo screws by that
face to the upright leg of a 70 mm piece of the 30×30×2 angle, lying flat and pointing forward, which leaves 35 mm of
ground clearance (hanging down it would leave 13 mm). The leg has a 16 mm hole for the coupler's nose, 12.5 mm from
the back end and 14.4 mm up from its edge, and the four screw holes drilled 2.5 mm (slack) at 20.8 and 45.25 mm from
the back end, 4.15 and 24.65 mm up, laid out from the servo drawing after centring the servo with the coupler through
the hole and tracing its outline (the pilots are blind, so they can't be marked through). The bracket's other leg,
trimmed to 15 mm wide, folds outboard over the coupler, not over the servo: over the servo there is only 1.2 mm under
the leg and the hanging bolts' heads need 3. It bolts up to the inner wheel plate through two 4.5 × 10 slots 8 mm
from the fold, at 26.5 and 50.5 mm from the back end, which keeps the bolt heads clear of the coupler's clamp screw
as it turns and the front nyloc short of the front angle's leg; tightened last while the wheel is turned by hand.
The right bracket is the mirror image (measure from the other end). The leg's underside is 13.6 mm from the shaft
axis, so before ripping it measure the coupler's largest radius from its bore: under 13 mm is fine, else notch the
leg's free edge 10 mm either side of the hole centre. The plate holes that set all this are measured from the axle
line, which is marked on the outer plate by holding the wheel module 5 mm clear of the end bar's curved corner
(nominally 87 mm from the plate's back end): outer plate, channel bolts at 36 mm behind and 12 mm ahead of the axle
line, 12 mm either side of the centreline; inner plate, bracket bolts at 14 and 38 mm ahead of it, 19 mm from the
centreline toward the cart's outside. The rail and angle bolts land at about 17 and 250 mm and are drilled in place.
The model keeps the cart's coordinates and puts the axle at x = 5 mm (`AXLE_X`, nominal, 2026-11-02). Changed 2026-10-29 from a 5 mm servo plate plus
a 35 mm bracket: the servo's 7 mm screws need a 2 mm plate.


## Build steps

IKEA-style pages, drawn from the sim model (`scripts/show_build.py` in yari). The power switch goes in the top
basket's back wall: it needs a 25.2 mm hole, made with the step drill. The same drill makes the servo brackets'
16 mm holes. Steps 12–13 (wiring) are in [electronics.md](electronics.md).

| Step | Page |
|---|---|
| 0 | [parts](build/step_00.png) |
| 1 | [cart](build/step_01.png) |
| 2 | [cut list](build/step_02.png) |
| 2b | [the servo brackets from the angle offcut](build/step_02b.png) |
| 3–6 | wheel module: [3](build/step_03.png), [4](build/step_04.png), [5](build/step_05.png), [6](build/step_06.png) |
| 7 | [plates](build/step_07.png) |
| 8–9 | mount: [8](build/step_08.png), [9](build/step_09.png) |
| 10 | [level](build/step_10.png) |
| 11 | [mast](build/step_11.png) |
| 14 | [load](build/step_14.png) |
| 15 | [checks before the first drive](build/step_15.png) |

## Shaft stack

Shaft stack along the axis, servo side first:
**servo → 4001 coupler (clamped) → shim → bearing | channel wall … channel wall | bearing → shim → 1313 hub
(clamped) → wheel.**
- **Retention:** the coupler and the hub are the two stops. Each clamps the shaft and bears, through a shim, on the
  inner race of its bearing, so nothing rubs the outer race and the shaft can't slide. Shims (8 × 11 mm, 0.25 and
  1 mm) set the axial play to near zero. No collars are needed. **The Steplab shim packs were not in the delivery (2026-10-29)** and the 1611 bearings are a drop-in fit in the
  channel, so they need the axial push to stay seated; the shims are cut from a drinks can instead (0.1 mm, 8.5 mm
  hole, ~11 mm outside, four per side). Neither clamp sits on a shoulder, so the stack is set by position, not by
  shim count, the way goBILDA's own Strafer manual does it (one end stopped, one shim at the bearing, "slide the hub
  all the way in and tighten its pinch bolts"): the shaft is bottomed in the coupler (12.5 mm) and the coupler clamped,
  then the hub is slid on by hand until the stack is snug and clamped there. The e-clip is not the hub's stop: it sits
  4 mm from the shaft's end, and 92 mm from clip to plain end minus hub 20, channel with flanges 50, shims ~1 and
  coupler bore 12.5 leaves ~9 mm, so the clip ends up ~9 mm past the hub inside the wheel's open bore. Hub against the
  clip would leave only ~4 mm of shaft in the coupler.
- **Shaft:** the 96 mm 2106 shaft, e-clip left on at the wheel end (it sits inside the wheel's open bore and never
  has to pass through anything; the plain end goes into the coupler). From goBILDA's schematics (checked
  2026-10-27): the channel is 48 mm across with 2.5 mm walls and its two 14 mm holes 24 mm apart, so the axle is
  24 mm from one end of the channel; each bearing is 5 mm long with a Ø15 × 1 mm flange; the coupler is 17 mm long
  with a 12.5 mm shaft bore and a 3.4 mm spline socket; the hub is 20 mm long with a 2 mm arm plate and a 4 mm,
  Ø32 shoulder. The stack is 12.5 + 1 + 50 + 1 + 20 = 84.5 mm, so the 96 mm shaft protrudes about 11 mm into the
  wheel's bore, roughly 3 mm proud of the wheel's outer face. Check it once with the parts in hand before tightening.
- **Wheel to hub:** the Rhino wheel is 32 mm wide with an 8 mm web, 16 mm from one face and 8 mm from the other. The
  hub goes on the 16 mm side with its shoulder in the web's Ø32 bore. Four M4×12 socket-head screws go through the
  web's Ø4 holes into the hub's tapped 16 mm pattern (8 mm deep). The hub's 32 mm pattern is through-holes and
  would need nuts; the 16 mm pattern doesn't. Not M4×40: it would pass the hub and hit the channel.
- **Servo alignment, done by hand:** the channel lines up the two bearings, but the STS3215's mount is our own
  plate, and the 4001 is a rigid coupler. Any offset between servo and shaft bends the servo's output and makes the
  shaft bind. Mount the servo bracket on slots, tighten it while turning the shaft by hand, and check the shaft still
  turns smoothly over a full turn. "The servo carries no weight" holds only if this passes.
- The 4001 coupler's spline socket is 25T, 3.4 mm deep, retained by the servo's own horn screw through the coupler's
  centre hole; check that it fits the STS3215's 25T spline (5.9 mm). If it doesn't, a print-service coupler is the
  fallback.
- Shim the crossmember so the drive wheels and the IKEA casters stand at the same height.

## Fallback wheel module (Finnish / EU parts)

**Fallback if the goBILDA set can't be had in the EU: Finnish / EU parts.** Same layout and the same MJCF (one hinge
per wheel): servo → coupler → 8 mm shaft in two bearings → wheel. The difference is that these parts are not made to
fit each other, so two things are handled by hand:
- **Wheel centring:** the flange coupler's 16 mm boss sits in the wheel's bore, opened up to 16 mm with a step drill,
  which follows the existing bore. The boss centres the wheel, and four M4 bolts through the wheel carry the torque.
- **Servo-to-shaft alignment:** the KFL08 bearings are self-aligning, and the servo mounts on slotted holes. Run the
  wheel slowly, let the servo settle onto the shaft's axis, then tighten. The KFL08's grub screws also hold the shaft
  in place along its length, so no collars are needed.

| Part (per robot) | Qty | Where | Price |
|---|---|---|---|
| KFL08 flanged bearing unit, 8 mm, self-aligning | 4 | 🇫🇮 [Fyndiq, 2-pack](https://fyndiq.fi/tuote/2-kpl-laakeri-laakeri-sinkkiseos-ja-teras-8mm-kfl08-itseohjautuva-laipallinen-laakeri-laakeri-ruostumattomat-tyynylohko-laakeri-b579b44075a94579/) €12.92, or [Fruugo, 6-pack](https://www.fruugo.fi/6kpl-kfl08-laippalaakeri-tyynylohkolaakeri-8mm-sinkkiseoksesta-valmistettu-sisapallo-tyynylohkoyksikon-kuulalaakeri-3d-tulostimelle/p-172939033-369885353?language=fi) €25.95 + shipping | ~€26 |
| 8 mm shaft. Sintosen's is hardened (HRC 58–60), so a hacksaw won't cut it: ask them to cut 2 × ~100 mm, use an angle-grinder cut-off disc, or use soft 8 mm round steel bar from a hardware store instead | 1 | 🇫🇮 [Sintosen, 200 mm](https://kauppa.sintosen.com/product/623/lineaari-akseli-8mm) €9.95 | ~€10 |
| Rigid flange coupler, 8 mm bore (16 mm boss, 32 mm flange, M4): one joins the servo horn to the shaft, one joins the shaft to the wheel | 4 | 🇫🇮 [Fruugo](https://www.fruugo.fi/8mm-laippa-kytkenta-teras-jaykka-laippa-kytkenta-moottorin-ohjain-akselin-akselin-laakeri-asennus/p-77894391-159525831?language=fi) €14.95, or [Grandado](https://fi.grandado.com/products/jaykka-laippakytkin-jonka-sisahalkaisija-on-3mm-4mm-5mm-6mm-7mm-8mm-10mm-11mm-12mm-moottorin-ohjausakselia?variant=UHJvZHVjdFZhcmlhbnQ6MjgxODE3ODg4) | ~€15–60 (check the pack size) |
| Metal 25T (Futaba-type) disc servo horn. Drill it to the coupler's flange holes, using the flange as a template | 2 + 1 spare | eBay.de / Amazon.de, search "25T aluminium servo disc horn" (no link checked). 🇫🇮 [Hobbylinna](https://www.hobbylinna.fi/en/category/servo-horns/1060800) has 25T alu arms, not discs | ~€5–10 each |
| Rubber wheel, ~100–125 mm, with a flat hub face to bolt the flange to | 2 | 🇫🇮 [Esska, rubber 125 mm](https://www.esska-fi.com/shop/Kumipyora-laitteiden-pyorille-liukulaakerilla-pyora-%C3%98-50-125-mm-kantavuus-40-100-kg--952955001865-20570), or [Hammer, solid rubber wheels](https://www.hammer.fi/pienrautatavara-ja-materiaalit/huonekalupyorat-ja-renkaat/umpikumipyorat/c/14103/) | ~€10–15 each |
| M4 bolts and nyloc nuts, step drill | 1 set | 🇫🇮 Biltema / Motonet | ~€15 |

The KFL08s and the servo bolt to the same aluminium crossmember as in the goBILDA layout. The shaft, wheel and coupler
dimensions are measured with calipers for the MJCF, because there's no CAD for them.

## Head camera

A Logitech C922. Its field
of view and pose on the mast are fitted separately once mounted. It is held by its 1/4" tripod thread (on the
underside of the clip): a 40 mm offcut of the angle is bolted to the mast's front face at the top with one M4, its
flat leg forms a shelf with a 6.5 mm hole, and the camera screw goes up through it into the clip. The clip's own
hinge sets the ~40° downward tilt. The monitor clip alone would sit on the angle's 2 mm edge and wobble.

## Arms

One SO-101 arm (3D-printed, bought as a kit) is on the cart now; the plan is two. The arms are clamped to the cart's top shelf. Nothing in the base changes.

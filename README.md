# tokidoki-robot

Hardware documentation for a home robot you can build yourself: an IKEA RÅSKOG cart with two driven wheels, a head
camera on a mast and SO-101 arms (one now, two planned). The base needs no 3D printing: it is bought parts, aluminium stock and
hand tools. The arm is the 3D-printed SO-101, bought as a kit.

The idea is based on [XLeRobot](https://github.com/Vector-Wangel/XLeRobot), a dual-arm mobile home robot. The base costs about €530–650.

<p>
  <img src="images/front.jpg" width="32%" alt="Front">
  <img src="images/side.jpg" width="32%" alt="Side">
  <img src="images/bottom.jpg" width="32%" alt="Underside: the wheel modules and their mount">
</p>

Front, side, and the underside with the two wheel modules and their mount.

## What the robot consists of

- **Cart:** IKEA RÅSKOG, built with only the top and bottom baskets; the middle one is left out to save weight. Its
  two back casters are replaced by two drive wheels; the two front casters stay.
- **Drive:** two Waveshare ST3215 bus servos, each turning a 96 mm wheel on its own shaft and bearings (goBILDA parts).
- **Power:** an Anker power station → USB-C 20 V → 12 V regulator → servo board, one such line for the wheels (with a
  5 A fuse and a switch) and one for the arm.
- **Computer:** a MacBook riding on the cart, connected to the servo board and camera by USB.
- **Camera:** a Logitech C922 on an aluminium mast.
- **Arms:** one SO-101 arm (3D-printed, bought as a kit) now, a second planned, clamped to the top shelf.

## How to build it

1. Buy the parts: [docs/bom.md](docs/bom.md) lists every part and tool, with shops and prices.
2. Build the base: [docs/cart.md](docs/cart.md) explains the wheel modules and the mount, with the
   [step-by-step build pages](docs/build/).
3. Wire it: [docs/electronics.md](docs/electronics.md) has the wiring diagram, the power line and the checks before
   the first drive.

The docs are the notes of one build, so they include dates, what was measured and what was changed along the way.
"Phase 1" means the base and "Phase 2" the arms. The software lives in a separate repo (yari); file paths like
`scripts/...` and `yari/...` point there.

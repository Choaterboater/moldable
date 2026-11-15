# Otto Robot

Find **Classic Otto**, **Rounded Otto** and **Cat-ear Otto** in the gallery, or type
“otto robot”, “make me a dancing robot” or “lego otto”. The model category is Robots.
Use the **Show** buttons to pick Assembled, Head, Back cover, Body, Leg L, Leg R, Foot L, Foot R or Print plate. Otto opens on Assembled, a look-only view of the whole robot (STL download is disabled there); every part sits on its real interface: feet on the ground, legs between the foot brackets, hip horns just under the body floor, head dropped 3 mm into the body (its rear rests on the body rim) and the cover flush at the rear. The Front/Back/Side/Top buttons in the viewer jump to fixed angles.
Use **Paint** to pick Whole robot, Head, Back cover, Body, Legs or Feet, then click a color swatch. Each Paint button shows a dot in that part's current color, which tells it apart from the Show buttons of the same name; the Assembled view and single-part views show each part in its own color. Colors are preview only (not saved with designs or links); choose one filament color per part in the slicer.

## Prototype status

This build follows Otto V9's look and proportions but is not a verified V9 or V13 replacement. Original STEP/Fusion downloads
were blocked, and the purchased components have not been measured here. Shape
changes preserve the coded core, **not a guarantee of purchased-hardware fit**.
In particular shield mounting, sensor retention, horn/servo axes and assembly
interfaces need comparison with the original CAD and hardware before full prints.
See [dimensions and acceptance record](../reference/otto-fit.md).

## Hardware target

HNX Type-C Nano with soldered headers; ZC Nano I/O shield; four ASKY MG90S 180°
servos; HC-SR04; 0.96-inch I2C OLED; 5 V passive buzzer; four AA NiMH rechargeables in a
two-layer 4×AA holder (LAMPVPATH, Amazon B01CVJC8I4) and a KCD11 mini rocker switch
(AUXBC, Amazon B0H9YNMTHZ). The purchased-product
links are recorded in the fit record without assuming their contents.

## Exterior settings

Head: cube, rounded, bevel or dome. Corners: 0–12 mm. Shell growth:
0–10 mm (head and body wider by that much on each side, head taller by that much; nothing grows front to back, and walls get thicker). Ears: none, round, cat or bear. Antenna: 0–30 mm. Hats: none,
cap, top hat or helmet. Mouth: classic nose hole (default), OLED window, or grille. Every mouth uses the same 62 mm tall head: the electronics need that room. Feet: classic, boot or
wide stable. These do not change component positions. Core interfaces are not sliders.

## Print the small fit tests first

Use the fit-test buttons under Print & export on an Otto result: each downloads a
ready-to-slice STL built with your current clearance. Slice it in Bambu Studio. They are small
sample pockets/openings, sometimes called **coupons**, not the printer's corners.

1. Servo pocket: insert the actual MG90S by hand; it should be snug without force.
2. Face mounts: a strip of the face with both eye holes and the screen window. Press the
   HC-SR04 in from behind: the eyes should press in snugly (not forced) and poke out about
   5 mm. Then snap the OLED in, glass against the window, bottom edge on the two stops: hook one side edge under its guide first, then press the other side down.
3. Type-C opening: check the actual cable boot, then verify insertion with the Nano
   in the shield on the back cover. The cable now enters through the **top of the
   head**. The opening sample alone cannot verify port position.
4. Battery bay: the loaded 4×AA holder should drop into the tray without force. The tray
   matches the gap between the hip servos.

5. Shield clips: the top of the back cover with both side clips. Your shield should snap
   in between them, its two top corner holes over the two pegs, without force. It should
   rest on the peg shoulders and the two edge ledges, with the metal pin tails on the back
   clear of the plastic. It should take a firm press to snap in and not lift off by itself.

Fit clearance starts at **0.25 mm per side**. It is the extra room around hardware,
not printer bed clearance. Adjust in **0.05 mm** steps within **0.1–0.5 mm** and
record each outcome. The final default is not validated until all four checks pass.

## H2C and print settings

Select the actual nozzle mode in Settings → Printer. Official printable W×D×H:

| Mode | mm |
|---|---|
| Single left | 325×320×320 |
| Single right | 305×320×325 |
| Dual | 300×320×320 |

Source: https://bambulab.com/en/h2c/specs . Do not substitute the combined
330×320×320 two-nozzle volume. Existing saved printer choices are preserved.
New sessions default to H2C dual. Plate checks include height and do not silently
rotate a laid-out plate. Oversize Otto plates show “Otto plate exceeds the selected
printer volume — print parts one at a time.”

Start slicing at **0.2 mm layers, 3 walls, 15% infill, no supports**. Head prints
face-down (eyes and screen on the bed) with its underside and rear open; the back cover prints outside-face down; body prints floor-down, legs top-down, feet sole-down. Decorations are
flat-backed extensions in the same printable part, not separately colored pieces.
The analytic 45° check excludes bed-contact faces; real support-free acceptance
still requires actual slicing and prints. Keep the generated orientation.

## Electronics layout

All of this is coded from reference sizes, not measured parts. See the fit record.

- **Nano + I/O shield** (your blue shield, measured 53.2 × 54.8 mm): it stands upright on
  the back cover, Nano and plugs facing the face, the DC jack and USB-C edge at the top.
  Line its two top corner holes up with the two pegs on the cover and press it between the
  two side clips until its edges snap past them. It rests on the peg shoulders and two edge
  ledges, so the metal pin tails on the back stay clear of the plastic. No screws. The
  Nano's USB-C points up and the cable plugs in through a slot in the head top. The
  shield's bottom edge reaches about 2 mm into the body, about 6 mm above the battery holder.
- **HC-SR04:** press it in from behind, eyes into the eye holes, until it rests on the four
  corner pads between the two short side guides. The snug eye holes hold it, like official
  Otto; add a dot of hot glue on a guide if you want it permanent. The eyes stick out about
  5 mm. No screws: the mounting holes aren't used. Its plugs hang straight down behind the OLED.
- **OLED (OLED mouth):** mount it **upside down** (pin header at the bottom) so its plugs
  pass under the HC-SR04 plugs. Press it in glass-first: the glass sits against the inside
  of the face, the bottom edge on two small stops, and the side edges snap past two guides.
  No screws. Rotate the display 180° in the sketch, for example `U8G2_R2` (U8g2) or
  `display.setRotation(2)` (Adafruit SSD1306).
- **Wiring:** Dupont jumpers to the shield. HC-SR04 Trig D8, Echo D9 (Otto examples);
  OLED SDA A4, SCL A5; both to 5 V and GND. Check the OLED's VCC/GND labels: some swap them.
- **Buzzer:** press it sound-side down into the ring on the body floor, front left; four
  small ribs grip it. It sounds through a floor hole.
- **Batteries:** the 4×AA holder sits flat between the hip servos, leads toward the back;
  two posts behind it stop it sliding. The shield's lower edge sits about 6 mm above it. Add a
  hook-and-loop dot underneath if it rattles. To change batteries, pull the head straight up: it unclips from the body (two clicks, one each side).
- **Power wiring:** holder red → rocker switch → shield **5 V**; holder black → shield **GND**
  (two solder joints at the switch; the switch snaps into the floor hole at the front right).
  Use any spare G/V pin pair if the V pins are the 5 V rail: check with only USB connected,
  where a meter should read about 5 V between V and G. If the shield has a servo-power jumper, set it to 5 V.
  - **NiMH only.** Four fresh alkaline AAs give about 6.4 V, too much for the Nano's 5 V rail.
  - Switch the batteries off before plugging in USB-C to upload.
- **Ankle servos:** feed the plug first, up through the opening in the leg top (and the
  window in the body floor above it), then slide the servo up into the leg from the bottom
  with its cable lying over its top end. One of the servo's own ear screws goes through
  the top ear into a seat in the leg; reach it with a small screwdriver through the hole
  in the back of the leg.
- **Feet:** with the horn on the ankle servo, hold the leg forward against the front
  bracket and push it down into the foot: the knob on the back of the leg slides down
  the notch in the rear bracket and snaps into its hole. It is a firm snap, like the
  official foot; ease the rear bracket back with a thumb if it will not go. Then the horn
  screw from the front. There is no screw at the back.
- **Optional arm screws:** a small screw (about 2 mm, short: 5.5 mm of thread or less in
  the foot, a head no wider than 4.4 mm in the leg top) through the slot in the leg's top
  plate and through the slot in the foot's front bracket into a hole of the horn's arm.
  These are extra screws, not from the servo bags.
- **Hip servos:** screwed to the floor posts through their ears. Put both ear screws in
  before anything else goes into the body, straight down with a long, thin Phillips
  screwdriver (about 3 mm shaft, 75 mm or longer). The leg top then sits 0.5 mm under
  the body.
- **Order:** screw the shield to the cover; plug the sensor, OLED, buzzer, servo and
  battery leads into it; slide the cover into the head; then push the head straight down into the body until both sides click. To open it again, pull the head straight up
  out of the body first: the shield's lower edge sits behind the body's rear wall.

## Assembly and calibration

After dimensional review and all four fit checks, print each default part and
record its support-free result separately. Compare head/body mating, servo shaft
axes, horn seating, board access and wire routing with the original V13 CAD/manual
before attaching hardware. The prototype currently cannot certify those interfaces.
Do not infer articulation or walking from watertight meshes.

- Original CAD/manual starting point: https://www.printables.com/model/31955
- Original Otto design links: https://www.ottodiy.com/design
- Arduino library: https://github.com/OttoDIY/OttoDIYLib (Arduino Library Manager: `OttoDIYLib`).
- Calibration: https://github.com/OttoDIY/OttoDIYCalibration ; current library also
  documents its `Otto_CalibrationWalk` example.

Once mechanical and electrical review is complete, center/calibrate servos before
securing horns following those upstream instructions. Power validation and powered
walking trials are explicitly deferred, not reported as passed here.

## Exports and credits

STL contains the same single-color geometry with an Otto DIY / CC-BY-SA-4.0 credit
header. SCAD downloads are standalone, carry full attribution/license links and
retain the fixed-core design. This checkout has no 3MF exporter; adding multi-color
3MF is not part of this build. Keep attribution and source with shared geometry.
See [library licensing](../../cad/libraries/otto/README.md).

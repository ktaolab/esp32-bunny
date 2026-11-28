# Standing bunny (no motors): ESP32-S3 + 0.96" OLED face + slim Qi puck

Build: `~/tools/cadenv/bin/python make_standing.py`. The STLs go to `stl/`, and every build re-runs the fit checks.
Render: `~/bin/blender -b -P render/standing.py -- standing render/standing_front.png full`

## Print (in standing/)
| part | notes |
|---|---|
| torso | print upright on its flat bottom |
| head | print upright on its flat bottom (the neck socket) |
| arm_L/R, leg_L/R, ear_L/R | 5 walls, 30% gyroid; arms and ears have round turning plugs, legs D-shaped fixed plugs |
| oled_clamp, board_cap | small parts that hold the screen and the board |
| puck_cup, puck_lid_column | 80 × 8.5 mm Qi base; the lid prints flat with the post pointing up |

## Assemble
1. **Base (80 × 8.5 mm), no battery:**
   - Qi receiver: Acxico module. Lay the coil copper-side DOWN in its 42 × 30 mm frame, trim the ferrite sheet to the frame and lay
     it on top. Put the little board in the pocket beside it.
   - Board's red (+5V) → 1N5819 diode (stripe toward the ESP32) → up the hollow post → ESP32 **5V** (via the Y-jumper with the OLED).
     Black (GND) → up the post → ESP32 **GND** (J3).
   - Stick a MagSafe steel ring (≈45/55 mm, 0.5 mm) into the recess under the base, so a MagSafe/Qi2 charger snaps on centred.
   - Screw the lid on with 3 M2 screws.
   - Runs while it's on the Qi pad, or from a USB-C cable in the socket on its bottom (which also uploads code).
2. **Torso:** push it onto the column.
3. **ESP32:** USB end DOWN, component side FRONT, pins BACK. Lower it through the neck until its bottom corners sit on the
   shelves behind the front lips. Slide the U-shaped board clip (`board_cap`) down: its two legs go into the sockets at the top of the neck ring and its slot grips the antenna tab.
4. **OLED (no soldering):** mount it the normal way up, with the yellow strip and the header at the top. Bend its straight pins
   up about 15°, so the plugs run level once the face is tilted. Seat it glass-first against the face bezel and fix `oled_clamp`
   with 2 M2×6 screws. Push 4 female jumpers on. They run straight back over the top of the ESP32, then the wires drop down
   behind the ESP32's pins, through the neck, to the USB-end pins: SDA→GPIO13, SCL→GPIO14, VCC→5V (via a 1-to-2 Y jumper),
   GND→GND. No rotation needed in code. Rows 0–15 of the screen are yellow: use them for a status bar (battery, heart, Wi-Fi).
5. **Head:** lower it onto the neck collar so the three lugs drop into the notches, then twist 20° to lock (plug the OLED jumpers in first).
6. **Arms and ears** have round plugs: push them in snug and they turn and hold their pose by friction (0.15 mm fit).
   **Legs** have D-shaped plugs (flat side up) and stay put; add a drop of super glue if they're loose.

USB-C: plug a 90° USB-C male→female "L" adapter (flat body, male plug sticking out of the flat face, ~25 × 13 × 7.5 mm)
into the ESP32's native-USB port before the board goes in. It lies along the floor pointing BACKWARD; its socket sits in a short
tunnel in the bunny's bottom (back). Use a normal straight USB-C cable for power + flashing. The pocket assumes the port is 5.5 mm toward the bunny's
left of the board centre (`USB_PORT_Y`); measure yours.
BOOT: one pin-hole in the chest (a paperclip presses the ESP32's BOOT button, about 28 mm up from the USB end).
RST is up inside the head and has no hole: to reset, unplug and replug the USB-C cable.
Board: dual-USB-C ESP32-S3-N16R8 clone, PCB 57 x 28 mm, 63.3 mm with the antenna tab (seller drawing). The top clip
(`board_cap`) slides down the two posts and grips that antenna tab.

## ESP32 pin map (only the 7 pins at the USB end can take jumpers)
ESP32 faces forward (parts toward the face), USB end down. J1 is on the bunny's RIGHT, J3 on its LEFT.
Pin 22 is the one nearest the USB ports.

| pin | J1 (bunny's right) | use | J3 (bunny's left) | use |
|---|---|---|---|---|
| 16 | GPIO10 | spare (ADC-capable) | GPIO48 | drives the onboard RGB LED on most boards; leave free |
| 17 | GPIO11 | spare | GPIO47 | spare |
| 18 | GPIO12 | spare | GPIO21 | spare |
| 19 | GPIO13 | OLED SDA (Wire) | GPIO20 | USB D+ (don't use) |
| 20 | GPIO14 | OLED SCL (Wire) | GPIO19 | USB D- (don't use) |
| 21 | 5V | Y-jumper: Qi 5V in (through the diode) + OLED VCC | GND | Qi GND |
| 22 | GND | OLED GND | GND | spare |

```cpp
Wire.begin(13, 14);       // OLED
```

6-inch (150 mm) jumpers are enough: OLED run ~85 mm, base → ESP32 ~70 mm.

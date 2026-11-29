# How to assemble the bunny

## What you need
**Printed parts:** body (torso), head, base cup, base lid (with the post), board clip (U-shaped), OLED clamp (2 halves),
2 arms, 2 legs, 2 ears.

**Electronics:**
- ESP32-S3-N16R8 board (dual USB-C)
- 0.96" OLED, yellow/blue, I2C, 4 pins
- Acxico Qi receiver (coil, board and ferrite sheet)
- Silkland 90° USB-C adapter (the flat "L" one)
- 1 × 1N5819 diode
- 6-inch female-to-female jumper wires
- MagSafe steel ring sticker (optional)

**Hardware:**
- 5 × M2 × 6 mm self-tapping screws (2 for the OLED clamp, 3 for the base lid)
- small pliers
- soldering iron, or heat-shrink / tape for 2 joints
- super glue (optional, for the legs)

**Before you start:** check every printed hole and plug is clean. Pick off any support bits and brim edges.

---

## 1. Base (Qi charging)
1. Lay the **Qi coil copper-side DOWN** in the rectangular frame in the base cup.
2. Trim the black **ferrite sheet** with scissors to fit the frame, and lay it **on top** of the coil.
3. Put the little **Qi board** in the pocket beside the coil. Its 2 thin coil wires are already soldered; leave them alone.
4. **Red wire (+5V):** solder or twist the **1N5819 diode** onto it, with the **stripe end away from the Qi board**. Then add
   a jumper wire to the stripe end, and cover the joint with heat-shrink or tape.
5. **Black wire (GND):** join it to another jumper wire, and cover that joint too.
6. Feed both jumper wires **up through the hollow post** in the base lid, from underneath.
7. Put the lid on and fix it with **3 × M2 × 6 screws**.
8. Optional: stick the **MagSafe ring** into the round recess under the base.

## 2. Body onto the base
9. Pull the 2 wires out of the top of the post, then **push the body down onto the post**. The wires come up inside the
   body.

## 3. Get the ESP32 ready, outside the body (much easier than inside)
10. Plug the **USB-C L-adapter** into the ESP32's USB-C port **nearer the bunny's left**: with the parts facing you and the
    USB end down, that's the right-hand port. Its flat body should point toward the pin side (the back).
11. Plug the jumpers onto the **bottom 6 pins** (the USB end). Pin 22 is the one nearest the USB ports.
    - Qi **red (via the diode)** → **5V** (J1 pin 21), through a **Y-jumper**. The other leg of the Y is for the OLED's VCC.
    - Qi **black** → **GND** (J3 pin 21).
    - 3 more jumpers for the OLED, **free ends for now**: one on **GPIO13** (J1 pin 19), one on **GPIO14** (J1 pin 20) and one on
      **GND** (J1 pin 22).

## 4. ESP32 into the body
12. Hold the board **USB end down, parts facing the front (the face side), pins toward the back**.
13. Put a **small dab of hot glue or super glue** on the floor of the adapter's saddle, the U-shaped trough at the bottom of
    the body. Then lower the board through the neck. The **L-adapter drops into the saddle**, with its closed end against the
    stop wall, and its socket lines up with the **tunnel in the bunny's bottom**. The board's bottom corners sit on 2 small
    shelves, held front and back. The saddle takes the push when you plug a cable in, so the ESP32's USB port isn't strained.
14. Slide the **U-shaped board clip** down. Its 2 legs go into the sockets at the top of the neck ring, and its slot grips the
    ESP32's **antenna tab**.
15. Let the 4 OLED jumper ends (GPIO13, GPIO14, GND and the spare Y leg = 5V) hang out of the neck.

## 5. Screen into the head
16. Bend the OLED's **4 header pins up about 15°** with pliers, so they angle up slightly.
17. Push the OLED into the head from below, **glass first, yellow strip and pins at the top**, against the window frame.
18. Fit the **2 OLED clamp halves** behind it and screw each down with **1 × M2 × 6**. Snug, not tight, or the glass can crack.
19. Plug the 4 jumpers onto the OLED pins:

| OLED pin | jumper from the ESP32 |
|---|---|
| VCC | Y-jumper leg (5V) |
| GND | GND |
| SCL | GPIO14 |
| SDA | GPIO13 |

## 6. Head on
20. Tuck the spare wire into the back of the head.
21. Lower the head onto the neck so the **3 lugs drop into the 3 notches**, then **twist 20° to lock**.

## 7. Arms, legs and ears
22. **Legs:** the plugs are D-shaped. Turn them **flat side up** and push them in. Add a drop of super glue if loose.
23. **Arms:** round plugs. Push them in snug. They turn and hold their pose.
24. **Ears:** round plugs into the 2 holes on top of the head. Turn them to set the fold.

## 8. Power and code
- **Power:** set it on the Qi pad (a magnetic one snaps on), **or** plug a USB-C cable into the socket at the **back of its
  bottom**. The USB-C socket also uploads code.
- **BOOT:** the small hole in the chest. Push a paperclip in gently to press the BOOT button, only needed if an upload
  fails.
- **Reset:** unplug and replug the power. There's no reset hole.
- **Code:**

```cpp
#include <Wire.h>
Wire.begin(13, 14);   // OLED on SDA = GPIO13, SCL = GPIO14 (I2C address usually 0x3C)
// Use the U8g2 or Adafruit_SSD1306 library. No screen rotation needed.
// The top 16 rows of the screen are yellow: use them for a status bar.
```

## Pin map (only the 7 pins nearest the USB end take jumpers)
ESP32 faces the front, USB end down. J1 is on the bunny's **right**, J3 on its **left**.

| pin | J1 (right) | use | J3 (left) | use |
|---|---|---|---|---|
| 19 | GPIO13 | OLED SDA | GPIO20 | USB data, don't use |
| 20 | GPIO14 | OLED SCL | GPIO19 | USB data, don't use |
| 21 | 5V | Y-jumper: Qi 5V (through the diode) + OLED VCC | GND | Qi GND |
| 22 | GND | OLED GND | GND | spare |
| 16–18 | GPIO10, 11, 12 | spare | GPIO48 (RGB LED), 47, 21 | spare |

# iPazzPort A6

Mini keyboard, touchpad and learning TV remote. Works over IR (TV), 2.4G dongle (RF) and Bluetooth (BT).

Source: [official manual (PDF)](iPazzPort-A6-user-manual.pdf). † = not in it.

## Keys

| Press | Does |
|---|---|
| `TV` / `RF` / `BT` | Switch output: TV, dongle, Bluetooth |
| Hold `Fn`+`TV` | Learn TV remote keys |
| Hold `Fn`+`Power` | Wipe learned keys, restore factory IR codes (LED flashes fast) |
| Hold `Fn`+`RF` / `BT` | Pair dongle / Bluetooth |
| `Fn`+`/` | Backlight on/off |
| `Fn`+`Space` | Cursor speed |
| `Fn`+blue label | Blue function (F1-F12, PgUp, PrtSc...) |
| `Mic` | Voice input (Google Voice Assistant), over RF or BT |

<img src="images/fn-combos.png" width="600" alt="Fn combos">

## Learn TV keys

<img src="images/ir-learning.png" width="700" alt="Learning steps">

1. Hold `Fn`+`TV` until the LED flashes slowly.
2. Point the TV remote at the A6's top edge†, close up†. Press the remote key. Yellow LED solid = captured.
3. Press the A6 key to store it on. Slow flashing = saved.
4. Repeat 2 and 3 for more keys. Press `TV` to exit.

To use the keys, press `TV` first (red LED). No pairing needed.

**Only the green keys can learn** (`Power`†):

<img src="images/ir-keys.png" width="600" alt="Learnable keys in green">

**Not learning?** The remote must be infrared and use the NEC protocol†.

## Pair

The dongle is paired at the factory and stored in the battery compartment†. To pair again:

1. Hold `Fn`+`RF` or `Fn`+`BT`. Release when the LED blinks fast.
2. RF: plug in the dongle and keep the A6 close. BT: pick **A6** on the host.
3. Indicator off = connected. It gives up after 60 s.

## Reference

<details>
<summary>Layout</summary>

<img src="images/overview.png" width="600" alt="Layout">

1 arrows, OK · 2 Home · 3 media, volume · 4 output keys · 5 colour keys · 6 LEDs: TV, RF, BT, charging†, A (function unknown) · 7 multi-touch touchpad · 8 Power · 9 Mic · 10/11 left/right click† · 12 Fn · 13 backlight

</details>

<details>
<summary>LEDs and power</summary>

| LED | Meaning |
|---|---|
| TV (red) / RF / BT solid | Active output |
| Yellow slow blink | Not connected |
| Yellow off | Connected (lights on key press) |
| 3 slow flashes on key press | Battery low |
| Infrared LED solid on charger | Charging. Off = full |

- Charging: USB-C, about 2 h.
- Sleep: after 30 s unconnected, 10 min idle. Any key wakes it.
- Backlight: off after 30 s idle. Any key brings it back.

</details>

<details>
<summary>Specs</summary>

| | |
|---|---|
| Size, weight | 146 × 96 × 15 mm, about 115 g |
| Keys | 82 |
| Range, transmit power | up to 10 m, +5 dB max |
| Battery | BL-5B, 3.7 V, > 300 mAh |
| Charging | USB-C, < 200 mA |
| Draw | sleep 10-15 µA (max 30), IR 15-30 mA, RF/BT 10-25 mA, backlight 35-95 mA |
| Voice | 8 kHz |
| Listed OS | Windows 2000/XP/Vista/7/CE, Android, Linux (Debian 3.1, Red Hat 9.0, Ubuntu 8.10, Fedora 7.0) |
| Listed devices | Android TV box, Android smart TV, projector, IPTV, set-top box, mini PC |

</details>

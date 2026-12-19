# Hold mode support — fork notes (lgm3d/esphome-balboa-spa)

This fork adds **Hold mode** (the "pause pumps for filter service" function) to
brianfeucht's `esphome-balboa-spa` component: detection, a minutes-remaining
countdown, and enter/exit commands. Everything below was tested on real hardware
on 2026-12-19. The base is upstream commit `3c19b21` (component v2.36).

## Test setup

| | |
|---|---|
| Spa pack | Balboa **WRBP20B** (BP20 family), ratings-plate part 56711-04 |
| Gateway | M5Stack Atom Lite + Atomic RS485 Base, plugged into the pack's open 4-pin bus header (J34), RX=GPIO22, TX=GPIO19, 115200 8N1 |
| Topside | Original panel on J35 (Y-splitter to main + remote panel) — kept working the whole time |
| Firmware | ESPHome 2026.12.1, `esp-idf` framework |
| Equipment | 2 jet pumps (2-speed), circulation pump, lights (see "Lights" below) |

## Protocol findings

All offsets are **payload** offsets in the `FF AF 13` Status Update. In the
component's `input_queue`, payload byte N is `input_queue[N + 5]`.

| What | Where | Verified behaviour |
|---|---|---|
| Spa state | payload byte 0 (`input_queue[5]`) | `0x00` running, **`0x05` Hold**. Flipped to `0x05` within ~1 s of pressing Hold on the topside, and back to `0x00` on exit. |
| Hold timer | payload byte 7 (`input_queue[12]`) | While in Hold, **minutes remaining**: read 60 on entry and counted 59, 58, … once per minute. Outside Hold it is something else (sensor A temp), so only trust it when spa state is `0x05`. |
| Enter/exit Hold | Toggle Item `0x3C` (`7E 07 <id> BF 11 3C 00 <crc> 7E`) | **Toggles** Hold: sends the spa into Hold when running, and **cleanly exits** Hold when holding. |
| "Normal Operation" | Toggle Item `0x01` | **Do not use this to exit Hold.** When sent while holding, the pack dropped out of Hold and **immediately re-entered it** (state `05 → 00 → 05` in the same second), every time (3 of 3 tries). Following it with `0x3C` did not help. Plain `0x3C` exits cleanly. |

Sample log from the detection patch (INFO level):

```
[12:40:36][I][BalboaSpa.component]: Spa/state: spa_state=0x05 hold_timer_byte=60
[12:41:36][I][BalboaSpa.component]: Spa/state: spa_state=0x05 hold_timer_byte=59
[12:42:36][I][BalboaSpa.component]: Spa/state: spa_state=0x05 hold_timer_byte=58
[12:43:24][I][BalboaSpa.component]: Spa/state: spa_state=0x00 hold_timer_byte=58
```

Hold behaves the way Balboa documents it: pumps are disabled for service, it
times out after about an hour, and it can be ended early.

## Code changes (about 30 lines)

* `spa_state.h` — adds `spa_state` and `hold_timer` to `SpaState`.
* `balboaspa.cpp` `decodeState()` — stores payload bytes 0 and 7 (with a
  length guard) and logs a line at INFO whenever either changes.
* `balboaspa.h/.cpp` — adds `toggle_hold()` (toggle item `0x3C`) and
  `normal_operation()` (toggle item `0x01`; kept for experiments, **not** used
  for Hold — see above).

No new ESPHome platforms were added; the YAML below uses `template` entities
that call into the component through `id(spa)`.

## YAML

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/lgm3d/esphome-balboa-spa
      ref: main            # or pin a commit hash

balboa_spa:
  id: spa
  spa_temp_scale: F

binary_sensor:
  - platform: template
    name: "Spa Hold"
    lambda: return id(spa).get_current_state()->spa_state == 0x05;

sensor:
  - platform: template
    name: "Spa Hold Minutes Remaining"
    unit_of_measurement: min
    accuracy_decimals: 0
    update_interval: 15s
    lambda: |-
      auto *s = id(spa).get_current_state();
      return s->spa_state == 0x05 ? (float) s->hold_timer : 0.0f;

button:
  # Enter Hold only if not already holding, so this can never toggle Hold off.
  - platform: template
    name: "Spa Enter Hold"
    on_press:
      - if:
          condition:
            lambda: return id(spa).get_current_state()->spa_state != 0x05;
          then:
            - lambda: id(spa).toggle_hold();
  # Exit Hold only if holding. Plain 0x3C toggle (do NOT send 0x01 first).
  - platform: template
    name: "Spa Exit Hold"
    on_press:
      - if:
          condition:
            lambda: return id(spa).get_current_state()->spa_state == 0x05;
          then:
            - lambda: id(spa).toggle_hold();
```

On the very first try, the Enter command only took effect after a topside
button had been pressed; later plain `0x3C` presses worked on their own. If
Enter Hold is ignored on your pack, press any topside button and try again.

## Other notes from this install

* **Lights:** this tub has two lights wired to one circuit. Toggle `0x11`
  (Light 1) switches both; configure only `light:` and drop `light2:`.
* **Jets (2-speed):** the `fan` platform works (Off/Low/High). We raised
  `discard_updates` from the default 20 to 40 (about 12 s at ~3.3 status
  messages/s) so the entity doesn't bounce back while the pump changes speed.
* **Home Assistant extras we built on top:** a "filter last checked"
  `input_datetime` stamped by an automation when `Spa Hold` turns on, and an
  alert if Hold is on while it's below freezing outside or for more than 65
  minutes (it's unconfirmed whether the pack's freeze protection runs during
  Hold).

## Cautions

* These codes are reverse-engineered, not from Balboa. Test on your own pack
  while you can see the topside panel.
* Balboa's warranty excludes unauthorized alterations. This gateway only plugs
  into an existing bus header (no cutting or soldering), so it can be removed
  before a service visit.
* Don't set `client_id`; let the pack assign the channel (see upstream README).

## Credits

* Component: [brianfeucht/esphome-balboa-spa](https://github.com/brianfeucht/esphome-balboa-spa)
* Protocol reference: [ccutrer/balboa_worldwide_app wiki](https://github.com/ccutrer/balboa_worldwide_app/wiki)
* Gateway hardware and pinout: [shomanjk/esp32_balboa_spa](https://github.com/shomanjk/esp32_balboa_spa)

# Cartographer3D on a Plus 4 running FreeDi (mainline Klipper)

> [!IMPORTANT]
> This page is for a Plus 4 that runs [FreeDi](https://github.com/Phil1988/FreeDi) with mainline Klipper,
> **not** QIDI's stock firmware. On stock 1.7.x firmware, follow the [stock Cartographer guide](./README.md).
> You need SSH access and some Klipper experience. Keep a hand near the power switch the first time you home.

On FreeDi, none of the stock-firmware workarounds are needed: there is no Python upgrade, no `probe.py`
patch and no `.so` replacement. FreeDi's image ships a recent Python and mainline Klipper, so the new
[cartographer3d-plugin](https://github.com/Cartographer3D/cartographer3d-plugin) installs as it would on any
Klipper printer. What's left is Plus 4-specific config: the Z endstop, `z_tilt`, the mesh and the macros.

## Tested with

| Part | Version |
|---|---|
| FreeDi | v2.10 (Armbian 24.11.1, kernel 6.6.62, Python 3.11.2) |
| Klipper | v0.14.0 |
| Cartographer | V3 USB, firmware 6.1.0 |
| cartographer3d-plugin | 1.11.0 (with scipy 1.17.1) |

## Hardware

The mounting is the same as on stock firmware; see [Hardware](./README.md#hardware) in the stock guide for
tested mounts, the coil height and the USB routing. Note your coil's X/Y offset from the nozzle. On the
printer this page was tested on, it is `x 0, y -19`.

## 1. Back up

```bash
cd ~/printer_data/config
tar czf ~/config-pre-carto-$(date +%F).tgz .
```

## 2. Update the probe firmware

This page was tested with firmware 6.1.0. Saved models belong to a firmware version, so update the
firmware before you calibrate. Flash it the way the [Cartographer docs](https://docs.cartographer3d.com/)
describe for your probe (files in
[Cartographer3D/cartographer_firmware](https://github.com/Cartographer3D/cartographer_firmware)). The test
printer was flashed over USB with Katapult: stop Klipper, put the probe in its bootloader, then flash
`CartographerV3_6.1.0_USB_full_8kib_offset.bin` with `~/katapult/scripts/flashtool.py`. If you aren't sure
which file fits your probe, use Cartographer's own instructions.

The probe's USB serial changes after the update. Read the new one with:

```bash
ls /dev/serial/by-id/
```

## 3. Install the plugin

Follow the install steps in the [Cartographer docs](https://docs.cartographer3d.com/). FreeDi uses the
default paths, `~/klipper` and `~/klippy-env`. The plugin's `scripts/install.sh` takes them as
`--klipper ~/klipper --klippy-env ~/klippy-env`. The docs also give a Moonraker `update_manager` block, so updates show
up in Mainsail. It wasn't added on the test printer. Do **not** copy `[scanner]` sections or saved models from an older
Cartographer setup: models belong to a firmware version and the new plugin uses different sections.

## 4. Klipper config

### `printer.cfg`

- Comment out `[probe]` (QIDI's stock probe, mounted 25 mm beside the nozzle). Cartographer registers
  itself as the probe.
- Comment out `[auto_z_offset]` (QIDI's nozzle-contact Z offset). Touch replaces it. FreeDi 2.10's `auto_z_offset.py` also fails to load
  on Klipper v0.14: it uses `probe.ProbeSessionHelper`, which Klipper renamed. That's
  [FreeDi #541](https://github.com/Phil1988/FreeDi/issues/541), reported on a Q1 Pro, with the same cause.
- In `[stepper_z]`, keep `endstop_pin: probe:z_virtual_endstop` and set:

  ```ini
  homing_retract_dist: 0   # the plugin refuses to start with anything else
  ```

- `z_tilt`: the `z_positions` are where the two lead screws are, so they don't depend on the probe. Keep
  FreeDi's values. The probe `points` change so the coil stays on the bed, and `horizontal_move_z` is
  lowered from FreeDi's 10 to 5:

  ```ini
  [z_tilt]
  z_positions:
      -17.5,138.5
      335.7,138.5
  points:
      50,171
      255,171
  speed: 150
  horizontal_move_z: 5
  retries: 5
  retry_tolerance: 0.013
  ```

- `screws_tilt_adjust` (`LEVEL_BED`): FreeDi's screw positions put QIDI's probe, not the nozzle, over
  the screws, so they must move by the change in probe offset. For a coil at `x 0, y -19` that's +25 in
  X and +20.3 in Y:

  ```ini
  screw1: 25,40.3
  screw2: 285,40.3
  screw3: 285,300.3
  screw4: 25,300.3
  ```

  This is worked out from Klipper's definition of the screw positions and wasn't tested on the test
  printer, which still has FreeDi's values. Check the first probe point lands over the screw.
- `bed_mesh`: replace FreeDi's section with this one. The area is in probe coordinates, so adjust
  `mesh_min`/`mesh_max` for your offsets. The other values are the ones used on the test printer, not
  requirements:

  ```ini
  [bed_mesh]
  speed: 200
  horizontal_move_z: 3
  mesh_min: 22,22
  mesh_max: 283,283
  probe_count: 25,25
  algorithm: bicubic
  bicubic_tension: 0.3
  mesh_pps: 2,2
  zero_reference_position: 150,150
  adaptive_margin: 5
  fade_start: 2
  fade_end: 10
  fade_target: 0
  split_delta_z: 0.01
  move_check_distance: 4
  ```

### `cartographer.cfg`

Create it next to `printer.cfg` and add `[include cartographer.cfg]` after `[include macros.cfg]`:

```ini
[mcu cartographer]
serial: /dev/serial/by-id/usb-Cartographer_...-if00   # yours, from step 2
restart_method: command

[cartographer]
mcu: cartographer
x_offset: 0        # yours
y_offset: -19      # yours
verbose: no

[cartographer scan]
mesh_runs: 2

[cartographer touch]
# plugin defaults

[temperature_sensor Cartographer_MCU]
sensor_type: temperature_mcu
sensor_mcu: cartographer
min_temp: 5
max_temp: 105

[axis_twist_compensation]
# Filled in by CARTOGRAPHER_AXIS_TWIST_COMPENSATION; the command needs this section
```

- Don't add an `[adxl345]` for the Cartographer. FreeDi already uses the toolhead accelerometer.
- No `[safe_z_home]`: FreeDi's `G28` already homes Z near the bed centre.

## 5. Macros

Cartographer touch refuses to run when the nozzle temperature **or its target** is above 150 °C. This
helper turns the heater off and cools the nozzle first, only when needed:

```ini
[gcode_macro _CARTO_TOUCH_READY]
description: Cool the nozzle below 145C if needed; Cartographer touch refuses above 150C
gcode:
    {% if printer.extruder.temperature > 145 or printer.extruder.target > 145 %}
        M118 Cooling nozzle below 145C for Cartographer touch
        M104 S0
        M106 S255
        TEMPERATURE_WAIT SENSOR=extruder MAXIMUM=145
        M106 S0
    {% endif %}
```

In FreeDi's `macros.cfg`:

- **`G29`**: level, mesh, then set Z by touch. Keep FreeDi's chamber-heater lines (the
  `{% set temp = ... %}` line, `M141 S0`, the 15 s pause, and `M141 S{temp}` at the end). Between them, the body becomes:

  ```
  {% if printer.toolhead.homed_axes|length < 3 %}
    G28
  {% endif %}
  BED_MESH_CLEAR
  Z_TILT_ADJUST
  G28 Z
  BED_MESH_CALIBRATE ADAPTIVE=1 ADAPTIVE_MARGIN=5
  _CARTO_TOUCH_READY
  CARTOGRAPHER_TOUCH_HOME
  ```

- **`PRINT_START`**: FreeDi's meshes directly rather than calling `G29`. Add two lines after its heat-soak
  `G28 Z`, before the mesh:

  ```
  Z_TILT_ADJUST
  G28 Z
  ```

  Then add two lines after the mesh and before `PRIME_NOZZLE`:

  ```
  _CARTO_TOUCH_READY
  CARTOGRAPHER_TOUCH_HOME
  ```

  FreeDi heats the nozzle in `PRIME_NOZZLE`, so touch normally runs with a cool nozzle.

  > [!WARNING]
  > Touch presses the nozzle onto the bed, so the nozzle must be clean: Cartographer's docs say so too. In
  > FreeDi's order, touch runs before `PRIME_NOZZLE` wipes the nozzle, so a blob left from the last print
  > ends up between the nozzle and the bed. Clean the nozzle before printing, or add a cold wipe before
  > touch.

  > [!NOTE]
  > These `PRINT_START` edits weren't tested in a real print. The test printer runs its own print-start
  > macro, which purges and wipes in a chute, then calls the `G29` above.
- **`CALIBRATE_Z_OFFSET`**: it uses `PROBE_CALIBRATE`, which goes away with `[probe]`. Replace the body
  with:

  ```
  _CARTO_TOUCH_READY
  G28
  Z_TILT_ADJUST
  G28 Z
  CARTOGRAPHER_TOUCH_CALIBRATE
  ```

  Then run `SAVE_CONFIG`.

  > [!WARNING]
  > FreeDi's screen runs its Z-offset calibration with `PROBE_CALIBRATE`, which the plugin doesn't
  > provide, so it fails with `Unknown command`. Use this macro from the console instead. The screen can
  > also start `BED_MESH_CALIBRATE` directly, which skips `Z_TILT_ADJUST` and the touch home.

## 6. Calibrate

Restart Klipper. It should start cleanly, and the `CARTOGRAPHER_` commands should exist. Then:

1. `G28 X Y`, then `CARTOGRAPHER_SCAN_CALIBRATE` (paper test), then `SAVE_CONFIG`. Do this with the
   nozzle **cold**. On the test printer, a hot calibration came out about 0.2 mm off.
2. `G28`, `Z_TILT_ADJUST`, `G28 Z`, then `CARTOGRAPHER_TOUCH_CALIBRATE`, then `SAVE_CONFIG`. Keep a hand on
   the power switch.
3. Optional, from the Cartographer docs: backlash, `CARTOGRAPHER_AXIS_TWIST_COMPENSATION`, temperature
   calibration.
4. Print a first layer and fine-tune with babysteps. To keep the result, run `Z_OFFSET_APPLY_PROBE`, then
   `SAVE_CONFIG`.

On the test printer, `Z_TILT_ADJUST` went from 0.028 mm to 0.0006 mm in one round. After the last touch
calibration, `PROBE_ACCURACY` gave a range of 0.008 to 0.009 mm.

## Notes

- **Re-run touch calibration after oiling or any Z work.** After the rods and lead screws were oiled
  ([how](../../lube-rods-screws/README.md)), the touches scattered between 0.1 and 1.1 mm. Re-running `CARTOGRAPHER_TOUCH_CALIBRATE` fixed it: the threshold went
  from 1243 to 1504.
- The test printer replaced FreeDi's `G28` with its own homing macro. Results with FreeDi's stock `G28`
  may differ slightly; for example, it homes Z at a different Y.
- After `G28 Z`, the log shows a line like `probe at 153.500,153.500 is z=421.5`. That's normal: Klipper
  probes Z from a temporary start height and subtracts it afterwards.
- `RESTART` doesn't reload Python code. After updating the plugin, run `sudo systemctl restart klipper`.
- Before homing, FreeDi's stock `G28` moves the X motor with a `FORCE_MOVE`, which has no limit checks and moves the
  head diagonally on the Plus 4's CoreXY. A head near the right or back edge can crash; on the test
  printer it hit the back. This isn't specific to Cartographer,
  but take care when testing homing.

## Credits

- [Cartographer3D](https://cartographer3d.com/): the probe, the
  [cartographer3d-plugin](https://github.com/Cartographer3D/cartographer3d-plugin), its firmware and the
  [docs](https://docs.cartographer3d.com/) this setup follows.
- [FreeDi](https://github.com/Phil1988/FreeDi) by Phil1988 and contributors, and the
  [FreeDi wiki](https://freedi-wiki.github.io/): the Plus 4 image, its config and macros, which this page
  changes.
- The [stock Cartographer guide](./README.md) on this wiki, by spooknik, wazzup77, Carlos Gomez,
  calebchongc and others: the hardware section, the mounts linked there, and the `z_tilt` points and mesh
  area, which come from its values for stew675's mount.
- The mount designers listed in that guide: stew675, Vega D and Spooknik.
- [Klipper](https://www.klipper3d.org/) and [Katapult](https://github.com/Arksine/katapult).

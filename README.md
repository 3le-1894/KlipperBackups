# ARTEMIS · PrusaWire

Operational printer configuration from ARTEMIS, captured December 8, 2026.
The active config is in `printer_data/config`. It includes the calibrated
bed mesh, input shapers, native XY skew profile, startup macros, KAMP purge
settings, commissioning flags, and Mainsail theme.

## Restore

Use the config on ARTEMIS or verify the board aliases, MCU paths, probe offsets,
and motion limits before using it on another printer. Review Moonraker's
`[authorization]` section and restore the intended local access entries.
Machine-specific network client entries are kept in the private local snapshot.

The config expects these components.

| Component | Source revision |
| --- | --- |
| [Kalico](https://github.com/KalicoCrew/kalico) | `122c70c8c04bed1c97f316b76650bdfdc192b7ab` |
| [Moonraker](https://github.com/Arksine/moonraker) | `6a4006717457dd2162eace93324608e6878d5dbb` |
| [Mainsail Config](https://github.com/mainsail-crew/mainsail-config) | `ff3869a621db17ce3ef660adbbd3fa321995ac42` |
| [KAMP](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging) | `997838cb36447d697da780aedf74d97dc1763e1e` |
| [ShakeTune](https://github.com/Frix-x/klippain-shaketune) | `354ee4be6db218715239f7b9411c2c37fdea23dd` |
| [TMC AutoTune](https://github.com/andrewmcgr/klipper_tmc_autotune) | `72cb8e01393c571de828aa7124d9abb881a72b35` |
| [Klipper-Backup](https://github.com/Staubgeborener/Klipper-Backup) | `c6c8811e8f40a5b124a8c70f7a0797978bbc735b` |

Restore the custom Kalico extras separately (`sensorless_calibration.py` and
`xy_skew_calibration.py`), along with the `gcode_shell_command` extra needed
by the backup macro. The snapshot includes file copies of the installed
KAMP and Mainsail config links. The Inter font license is in `.theme`.

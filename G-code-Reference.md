# G-code Reference

A comprehensive G-code command reference organized by firmware, with color-coded categories for quick visual scanning.

---

## Color Legend

### Firmware Sections

![Standard G-code](https://img.shields.io/badge/Standard_G--code-6c757d?style=for-the-badge) ![Bambu Lab](https://img.shields.io/badge/Bambu_Lab-1a73e8?style=for-the-badge) ![Klipper](https://img.shields.io/badge/Klipper-2e7d32?style=for-the-badge) ![Marlin](https://img.shields.io/badge/Marlin-e65100?style=for-the-badge) ![RepRapFirmware](https://img.shields.io/badge/RepRapFirmware-7b1fa2?style=for-the-badge)

### Categories

![Movement](https://img.shields.io/badge/Movement-e3f2fd?style=flat-square&labelColor=e3f2fd) ![Temperature](https://img.shields.io/badge/Temperature-fce4ec?style=flat-square&labelColor=fce4ec) ![Fans & Cooling](https://img.shields.io/badge/Fans_&_Cooling-e0f7fa?style=flat-square&labelColor=e0f7fa) ![Probing & Leveling](https://img.shields.io/badge/Probing_&_Leveling-f3e5f5?style=flat-square&labelColor=f3e5f5) ![Stepper & Motion](https://img.shields.io/badge/Stepper_&_Motion-e8eaf6?style=flat-square&labelColor=e8eaf6) ![Calibration](https://img.shields.io/badge/Calibration-fff3e0?style=flat-square&labelColor=fff3e0) ![Filament & Extrusion](https://img.shields.io/badge/Filament_&_Extrusion-e8f5e9?style=flat-square&labelColor=e8f5e9) ![System & Info](https://img.shields.io/badge/System_&_Info-f5f5f5?style=flat-square&labelColor=f5f5f5) ![Camera & Lidar](https://img.shields.io/badge/Camera_&_Lidar-ede7f6?style=flat-square&labelColor=ede7f6) ![AMS & Tool Changer](https://img.shields.io/badge/AMS_&_Tool_Changer-e1f5fe?style=flat-square&labelColor=e1f5fe) ![Conditional Logic](https://img.shields.io/badge/Conditional_Logic-fff8e1?style=flat-square&labelColor=fff8e1) ![Hardware & I/O](https://img.shields.io/badge/Hardware_&_I/O-fafafa?style=flat-square&labelColor=fafafa)

---

## ![Standard G-code](https://img.shields.io/badge/Standard_G--code-6c757d?style=for-the-badge)

Universal commands supported across most 3D printer firmwares.

### ![Movement](https://img.shields.io/badge/Movement-e3f2fd?style=flat-square&labelColor=e3f2fd)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `G0` | Rapid Move | `X Y Z F` | Fast travel move without extrusion |
| `G1` | Linear Move | `X Y Z E F` | Controlled move with optional extrusion — the main printing command |
| `G2` | Clockwise Arc | `X Y I J E F` | Arc move clockwise. I/J = offset to arc center |
| `G3` | Counter-Clockwise Arc | `X Y I J E F` | Arc move counter-clockwise |
| `G4` | Dwell (Pause) | `P S` | Pause for P milliseconds or S seconds without moving |
| `G5` | Bezier Spline | `X Y I J P Q E F` | Cubic Bezier curve move for smooth paths |
| `G10` | Firmware Retract | `S` | Retract filament using firmware-configured length/speed |
| `G11` | Firmware Recover | — | Push filament back after G10 retraction |
| `G12` | Nozzle Clean | `P S T` | Run nozzle cleaning pattern (stroke, zig-zag, circular) |
| `G17` | Set XY Plane | — | Select XY plane for arc commands (used before spiral lifts) |
| `G20` | Set Units to Inches | — | Switch coordinate interpretation to inches |
| `G21` | Set Units to Millimeters | — | Switch coordinate interpretation to millimeters (default) |
| `G27` | Park Toolhead | `P` | Move nozzle to predefined park position |
| `G28` | Home Axes | `X Y Z` | Move to home position using endstops. No params = home all |
| `G90` | Absolute Positioning | — | Coordinates are measured from bed origin (default) |
| `G91` | Relative Positioning | — | Coordinates are distances from current position |
| `G92` | Set Position | `X Y Z E` | Define current position without moving. `G92 E0` resets extruder |

### ![Temperature](https://img.shields.io/badge/Temperature-fce4ec?style=flat-square&labelColor=fce4ec)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M104` | Set Hotend Temp | `S T` | Start heating nozzle, don't wait. S=temp C, T=extruder index |
| `M105` | Report Temperatures | — | Request current temperatures of all heaters |
| `M109` | Wait for Hotend Temp | `S R T` | Set hotend temp and wait. S=heat only, R=exact temp |
| `M140` | Set Bed Temp | `S` | Start heating bed, don't wait |
| `M141` | Set Chamber Temp | `S` | Set heated chamber temperature, don't wait |
| `M190` | Wait for Bed Temp | `S R` | Set bed temp and wait. S=heat only, R=exact |
| `M191` | Wait for Chamber Temp | `S R` | Set chamber temp and wait |

### ![Fans & Cooling](https://img.shields.io/badge/Fans_&_Cooling-e0f7fa?style=flat-square&labelColor=e0f7fa)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M106` | Set Fan Speed | `S P` | Set part cooling fan speed (0-255). P=fan index |
| `M107` | Fan Off | — | Turn off part cooling fan (same as M106 S0) |

### ![Filament & Extrusion](https://img.shields.io/badge/Filament_&_Extrusion-e8f5e9?style=flat-square&labelColor=e8f5e9)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M82` | Absolute Extrusion | — | E values are total filament since last G92 E0 |
| `M83` | Relative Extrusion | — | E values are amount per move (no running total) |
| `M200` | Set Filament Diameter | `D T` | Set filament diameter for volumetric extrusion |
| `M207` | Set Retract Length | `S F Z` | Configure firmware retraction length, speed, and Z lift |
| `M208` | Set Recover Length | `S F` | Configure firmware retraction recovery length and speed |
| `M412` | Filament Runout | `S` | Enable/disable filament runout sensor |
| `M600` | Filament Change | `X Y Z E L` | Retract, park, wait for filament swap, reload, resume |
| `M702` | Unload Filament | `T U` | Unload filament from extruder |
| `M900` | Linear Advance | `K` | Set pressure advance K-factor for extrusion compensation |

### ![Probing & Leveling](https://img.shields.io/badge/Probing_&_Leveling-f3e5f5?style=flat-square&labelColor=f3e5f5)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `G29` | Auto Bed Leveling | — | Probe bed to create compensation mesh. Home (G28) first |
| `G30` | Single Z-Probe | `X Y` | Probe one point, report Z height |
| `G33` | Delta Auto Calibration | `C V` | Calibrate delta geometry (delta printers only) |
| `G34` | Z Stepper Alignment | `I T A` | Align multiple Z steppers by probing near each motor |
| `G35` | Tramming Assistant | `S` | Probe bed screws, report how much to turn each knob |
| `G38.2` | Probe Toward Target | `X Y Z F` | Move toward target, stop on probe trigger (error if no trigger) |
| `G38.3` | Probe Toward (No Error) | `X Y Z F` | Move toward target, stop on trigger (no error if missed) |
| `M48` | Probe Repeatability Test | `P` | Probe same spot repeatedly, report standard deviation |
| `M420` | Bed Leveling State | `S Z` | Enable/disable bed leveling. Z=fade height |
| `M421` | Set Mesh Point | `I J Z` | Manually set a mesh bed leveling point value |

### ![Stepper & Motion](https://img.shields.io/badge/Stepper_&_Motion-e8eaf6?style=flat-square&labelColor=e8eaf6)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M17` | Enable Steppers | `X Y Z E` | Power on stepper motors (locked in place) |
| `M18` | Disable Steppers | `S` | Power off steppers (alias for M84). S=idle timeout |
| `M84` | Disable Steppers | `S` | Power off stepper motors (axes can move freely) |
| `M92` | Set Steps Per Unit | `X Y Z E` | Calibrate steps/mm for each axis |
| `M201` | Set Max Acceleration | `X Y Z E` | Set maximum acceleration per axis |
| `M203` | Set Max Feedrate | `X Y Z E` | Set maximum speed per axis (mm/s) |
| `M204` | Set Acceleration | `P T S R` | P=print, T=travel, S=legacy accel (mm/s2) |
| `M205` | Set Jerk/Junction | `X Y Z E J` | Set jerk limits or junction deviation |
| `M206` | Set Home Offset | `X Y Z` | Offset the home position for each axis |
| `M211` | Software Endstops | `S` | Enable/disable software endstop limits |
| `M220` | Set Speed Factor | `S` | Override print speed as percentage (S100=normal) |
| `M221` | Set Flow Factor | `S T` | Override extrusion flow as percentage (S100=normal) |
| `M290` | Babystepping | `Z` | Adjust Z offset in real-time during printing |
| `M350` | Set Microstepping | `X Y Z E` | Set microstepping mode for each axis |
| `M906` | Set Motor Current | `X Y Z E` | Set stepper driver current (mA) per axis |

### ![System & Info](https://img.shields.io/badge/System_&_Info-f5f5f5?style=flat-square&labelColor=f5f5f5)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M0` | Unconditional Stop | `S` | Pause and wait for user. S=timeout seconds |
| `M25` | Pause SD Print | — | Pause print running from SD card |
| `M73` | Set Print Progress | `P R` | Set progress percentage and remaining time |
| `M80` | ATX Power On | — | Turn on ATX power supply |
| `M81` | ATX Power Off | — | Turn off ATX power supply |
| `M85` | Inactivity Shutdown | `S` | Set idle timeout before steppers disable |
| `M112` | Emergency Stop | — | Immediately halt all motion and heaters |
| `M114` | Get Current Position | — | Report current X/Y/Z/E coordinates |
| `M115` | Firmware Info | — | Report firmware name, version, capabilities |
| `M119` | Endstop Status | — | Report state of all endstop switches |
| `M155` | Auto-Report Temps | `S` | Auto-report temperatures every S seconds |
| `M226` | Pause (RRF) / Pin Wait | — | RRF: pause print. Marlin: wait for pin state |
| `M400` | Wait for Moves | — | Wait until all buffered moves finish executing |
| `M500` | Save Settings | — | Save current settings to EEPROM/flash |
| `M501` | Load Settings | — | Load previously saved settings from EEPROM |
| `M503` | Report Settings | — | Print all current firmware settings to console |
| `M862` | Printer Model Check | `P Q` | Verify printer model/nozzle diameter matches G-code |
| `M911` | Power Loss Recovery | — | Resume print after power failure |

### ![Hardware & I/O](https://img.shields.io/badge/Hardware_&_I/O-fafafa?style=flat-square&labelColor=fafafa)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M42` | Switch I/O Pin | `P S` | Set pin P to value S (0-255) |
| `M125` | Park Head | `X Y Z` | Park nozzle at specified position |
| `M280` | Set Servo Position | `P S` | Move servo P to angle S (0-180) |
| `M355` | Case Light | `S P` | Control case LED. S=on/off, P=brightness |

---

## ![Bambu Lab](https://img.shields.io/badge/Bambu_Lab-1a73e8?style=for-the-badge)

Proprietary commands used by Bambu Lab printers (X1C, P1S, H2, H2D, H2C, A1, A1 mini). Reverse-engineered from Bambu Studio slicer output. See [bambu-gcode-reference.md](../docs/bambu-gcode-reference.md) for full details with examples and confidence tags.

### ![AMS & Tool Changer](https://img.shields.io/badge/AMS_&_Filament_Management-e1f5fe?style=flat-square&labelColor=e1f5fe)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M620 S` | Begin AMS Filament Select | `S A` | Open AMS filament change block. S=slot (0-3, 255=unload) |
| `M620 M` | Enable AMS Remap | — | Allow AMS slot remapping when a spool runs out |
| `M620.1` | Flush Extrusion Params | `E F T` | Set flush speed and temperature for filament purge |
| `M620.3` | Tangle Detection | `W` | Enable/disable filament tangle detection on AMS |
| `M620.6` | Air Print Detection | `I W` | Enable AMS air printing detection per extruder |
| `M620.10` | Flush Sequence Control | `A F L H T P S R` | Configure multi-phase purge tower flush. A=phase (0=pre, 1=post) |
| `M620.11` | Retraction When Cut | `S I E F P K O T H D R L` | Configure cutter-assisted retraction during filament changes |
| `M620.14` | Wipe Tower Center | `X Y` | Set wipe/purge tower center position [H2C/H2D] |
| `M620.15` | Flush Temp Params | `P C` | Set pre-flush and cool-down temperatures [H2C] |
| `M621` | End AMS Filament Select | `S A` | Close AMS filament change block (paired with M620) |
| `M624` | Start Printing Object | base64 label | Begin G-code for a specific object (exclude object feature) |
| `M625` | Stop Printing Object | — | End G-code for object started by M624 |
| `M628` | Begin Flush Sequence | `S` | Start filament purge monitoring. S=mode (0=standard, 1=cut) |
| `M629` | End Flush Sequence | `S` | End filament purge sequence (paired with M628) |
| `M630` | Filament Sensor Reset | `S P` | Reset filament runout sensor to known state |
| `M632` | Begin Nozzle Change | `S M N` | Open nozzle change block for dual-nozzle [H2C] |
| `M633` | End Nozzle Change | — | Close nozzle change block (paired with M632) [H2C] |
| `SYNC` | Flush Timing Sync | `T` | Synchronize flush timing. T=delay seconds [H2C] |

### ![AMS & Tool Changer](https://img.shields.io/badge/Tool_Changer_(H2C/H2D)-e1f5fe?style=flat-square&labelColor=e1f5fe)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M640 S` | Begin Tool Operation | — | Start tool change sequence |
| `M640.1 R` | Retract Tool | — | Retract current tool from dock |
| `M640.1 S` | Select Tool | — | Select new tool |
| `M640.2` | Tool Release | `R` | Release tool (R0=hold, R1=release) |
| `M640.4` | Tool Dock | — | Return tool to dock position |
| `M640.7` | Tool Lock/Unlock | `L U` | Lock (L) or unlock (U) tool in place |
| `M640.8` | Select by Index | `T A` | Select tool by AMS index |
| `M641` | End Tool Operation | — | Finalize tool change (paired with M640) |
| `M1009` | Z-Homing Sensor Enable | `Q L` | Activate/deactivate multi-head Z-homing sensor [H2C/H2D] |
| `M1012.5` | Toolhead Offset Record | `N R` | Record toolhead offset. N=nozzle index [H2D] |
| `M1012.7` | Toolhead Offset (Wipe) | — | Record toolhead offset after wipe check [H2C] |
| `M1012.8` | Position Cal Data | — | Record Z/position calibration data [H2C] |
| `M1012.9` | Secondary Cal Data | — | Record per-nozzle calibration data [H2C] |
| `M1026` | Begin Data Recording | — | Start calibration data recording session [H2C/H2D] |
| `G383` | Toolhead Offset Cal | `O U L` | Calibrate toolhead XY offset [H2C/H2D] |
| `G383.3` | Offset Cal Sub-Step | `U L` | Sub-step of toolhead offset calibration |
| `G383.7` | Offset Cal Check | `U J` | Post-wipe offset calibration verification |
| `G387` | Safe Y Travel | `Y J F` | Y-axis move with collision avoidance. J=enable [H2C] |

### ![Conditional Logic](https://img.shields.io/badge/Conditional_Logic-fff8e1?style=flat-square&labelColor=fff8e1)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M622 S` | If Flag Equals | `S` | If flag value matches S, execute block |
| `M622 J` | If Judge Result | `J` | If last judge_flag result matches (0=false, 1=true, 2=full cal) |
| `M622.1` | Set Default Flag | `S` | Default flag for older firmware backward compatibility |
| `M623` | End Conditional | — | Close conditional block opened by M622 |

### ![System & Info](https://img.shields.io/badge/System_&_Display-f5f5f5?style=flat-square&labelColor=f5f5f5)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M73` (ext) | Print Progress | `P R L E` | Extended: L=layer number, E=extruder time remaining |
| `M73.2` | Reset Time Estimate | `R` | Reset remaining time magnitude (R1.0=normal) |
| `M201.2` | Reset Accel Magnitude | `K` | Reset acceleration scaling (K1.0=normal) |
| `M400 U1` | Bambu Pause | — | Show pause dialog on touchscreen with audio alert |
| `M991` | Layer Change Notify | `S P` | Notify system of layer change. P=layer number |
| `M1002` | System Control | string args | Multiplex: UI state, flags, filament type, speed level |
| `M1003` | Power Loss Recovery | `S` | Enable/disable power loss recovery [H2C/H2D] |
| `M1006` | Sound/Buzzer | `S A B L ...` | Play melodies — startup sounds, completion chimes |
| `M1007` | Unknown Enable/Disable | `S` | Purpose not yet determined — toggled during filament changes |

### ![Camera & Lidar](https://img.shields.io/badge/Camera_&_Lidar-ede7f6?style=flat-square&labelColor=ede7f6)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M960` | Laser/LED Control | `S P` | S=device (1/2=laser, 5=logo, 10=fan LED), P=on/off |
| `M970` | Lidar Calibration Scan | `Q A B C H K M O` | Build plate scan via lidar/visual sensor [X1C/A1] |
| `M970.2` | Vibration Scan | `Q K W Z` | Resonance frequency scan for input shaping [H2C/H2D] |
| `M970.3` | Edge Detection Scan | `Q A K O` | Edge/object detection scan |
| `M971` | Camera Capture | `S C O` | Capture camera frame (timelapse) |
| `M9711` | Timelapse Extended | `M E U V Z S C O T` | Capture with position data [H2C/H2D] |
| `M972` | Safety Detection Scan | `S P T C` | Safety checks: nozzle type, plate detect, collision [H2C/H2D] |
| `M974` | Process Scan Results | `Q S P` | Apply results from M970/M970.3 scan |
| `M993` | Nozzle Cam Detection | `A B C` | Control nozzle camera detection (0=off, 1=on) [H2 series] |
| `M1004` | External Camera | `S P` | Trigger external camera shutter for timelapse |

### ![Calibration](https://img.shields.io/badge/Calibration_&_Compensation-fff3e0?style=flat-square&labelColor=fff3e0)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M900` (ext) | Pressure Advance | `K L M` | Bambu variant: L=lookahead distance, M=multiplier |
| `M901` | PA Configuration | `D` | Pressure advance operating mode [H2 series] |
| `M975` | Vibration Suppression | `S` | Enable/disable input shaping / resonance compensation |
| `M981` | Spaghetti Detector | `S P` | Enable/disable print failure detection [H2C/H2D] |
| `M982.2` | Cog Noise Reduction | `S` | Enable/disable stepper motor noise compensation |
| `M983` | Extrusion Cal | `F A H` | Run dynamic extrusion compensation calibration |
| `M983.1` | Extrusion Cal Mode | `M` | Set extrusion calibration mode [H2 series] |
| `M983.3` | Dynamic Extrusion Comp | `F A R` | Configure dynamic compensation [H2 series] |
| `M983.4` | Deformation Comp | `S` | Enable/disable print deformation compensation [H2] |
| `M984` | Apply Extrusion Comp | `A E S F H` | Apply measured extrusion compensation values |
| `M9833` | Extrusion Comp (Tool) | `F A` | Re-calibrate compensation after tool change |
| `M1015.3` | TPU Clog Detection | `S` | Enable TPU-specific clog detection (mutually exclusive with M1015.4) |
| `M1015.4` | Air Print Detection | `S K H` | Detect air printing for rigid filaments (PLA, PETG) |

### ![Movement](https://img.shields.io/badge/Extended_Motion-e3f2fd?style=flat-square&labelColor=e3f2fd)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `G28.14` | Pre-Extrude Z Cal | `R D` | Calibrate Z position before first extrusion [H2] |
| `G28.140` | Extended Z Cal | `D S` | Extended Z calibration for tool changer [H2C] |
| `G29.1` | Z Offset for Bed Type | `Z` | Apply Z offset per build plate type (e.g. -0.02 for textured PEI) |
| `G29.2` | Enable/Disable ABL | `S` | Turn auto bed leveling mesh on or off |
| `G29.7` | Position Compensation | `S` | Enable additional positional accuracy for ABL [H2] |
| `G29.9` | Leveling Data Record | — | Record leveling calibration data [H2] |
| `G29.20` | ABL Mode Selection | `A` | Select ABL probing mode (A3 or A4) [H2] |
| `G29.99` | Final Leveling Step | — | Finalize all leveling compensation data [H2] |
| `G39` | Nozzle Clog Scan | `S X Y` | Scan for nozzle clogging or filament buildup |
| `G39.1` | Clog Detection Cal | — | Calibrate nozzle clog detection position [H2] |
| `G39.3` | Mass Exceed Detection | `S` | Scan for excess material buildup (spaghetti) |
| `G39.4` | Build Plate Detection | — | Verify build plate presence and type |
| `G150` | Wipe Position | `T` | Move to wipe station. T=temperature [H2 series] |
| `G150.1` | Wipe Mouth Move | `F` | Wipe movement at station [H2 series] |
| `G150.2` | Wipe Variant | — | Alternate wipe position [H2 series] |
| `G150.3` | Safe Position Return | `F` | Return to safe position after wipe [H2 series] |
| `G380` | Z Move with Endstop | `S Z F` | Z move with endstop control. S=mode (2=up, 3=down) |
| `G392` | Toggle Clog Detection | `S` | Enable/disable nozzle clog detection system |

### ![Fans & Cooling](https://img.shields.io/badge/Chamber_&_Cooling-e0f7fa?style=flat-square&labelColor=e0f7fa)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M142` | Chamber Auto-Cooling | `P R S T U V W O L` | Configure chamber cooling PID. Enclosed printers only |
| `M145` | Airduct Mode | `P` | P=0 cooling mode, P=1 heating mode [H2 series] |
| `M481` | Cutter Position Comp | `S` | Toggle filament cutter position compensation [H2 series] |
| `M562` | Extruder Selection | `P E B` | Map physical extruder positions to indices [H2S] |
| `M710` | MC Fan Control | `A S` | Control main controller board cooling fan [P1S] |

---

## ![Klipper](https://img.shields.io/badge/Klipper-2e7d32?style=for-the-badge)

Klipper uses macro-based commands defined in `printer.cfg`. These are not traditional G/M codes but are commonly used.

### ![System & Info](https://img.shields.io/badge/Common_Macros-e8f5e9?style=flat-square&labelColor=e8f5e9)

| Command | Name | Description |
|---|---|---|
| `PAUSE` | Pause Print | Pause with configured park position and retraction. Requires `[pause_resume]` |
| `RESUME` | Resume Print | Resume after PAUSE with configured prime and return |
| `CANCEL_PRINT` | Cancel Print | Cancel current print job |
| `BED_MESH_CALIBRATE` | Bed Mesh | Probe bed and create leveling mesh (Klipper's G29 equivalent) |
| `PROBE_ACCURACY` | Probe Test | Test Z-probe repeatability (Klipper's M48 equivalent) |
| `Z_TILT_ADJUST` | Z Tilt | Align multiple Z motors (Klipper's G34 equivalent) |
| `DELTA_CALIBRATE` | Delta Cal | Calibrate delta geometry (Klipper's G33 equivalent) |
| `QUAD_GANTRY_LEVEL` | QGL | Level a quad-gantry (Voron-style) by probing 4 corners |
| `SAVE_CONFIG` | Save Config | Save calibration results to printer.cfg (Klipper's M500 equivalent) |
| `FIRMWARE_RESTART` | Firmware Restart | Restart Klipper MCU firmware without full reboot |
| `SET_RETRACTION` | Set Retraction | Configure firmware retraction params at runtime |
| `SET_PRESSURE_ADVANCE` | Set PA | Set pressure advance factor. `ADVANCE=0.05 SMOOTH_TIME=0.04` |
| `SET_VELOCITY_LIMIT` | Velocity Limits | Override max velocity, accel, and jerk at runtime |
| `INPUT_SHAPER_CALIBRATE` | Input Shaper Cal | Run accelerometer-based input shaper calibration |
| `PID_CALIBRATE` | PID Tune | Run PID autotune. `HEATER=extruder TARGET=200` |

---

## ![Marlin](https://img.shields.io/badge/Marlin-e65100?style=for-the-badge)

Marlin-specific commands that extend standard G-code with additional features.

### ![Calibration](https://img.shields.io/badge/Calibration_&_Tuning-fff3e0?style=flat-square&labelColor=fff3e0)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M301` | Set Hotend PID | `P I D` | Set PID tuning values for hotend temperature control |
| `M303` | PID Autotune | `S E C` | Run PID autotune. S=target temp, E=heater, C=cycles |
| `M304` | Set Bed PID | `P I D` | Set PID tuning values for heated bed |
| `M851` | Z Probe Offset | `X Y Z` | Set probe-to-nozzle offset for auto bed leveling |
| `M871` | Probe Temp Comp | `V I` | Set probe temperature compensation table values |

### ![Stepper & Motion](https://img.shields.io/badge/Motion_&_Features-e8eaf6?style=flat-square&labelColor=e8eaf6)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M569` | Stepper Driver Config | `S` | Set stepper driver stepping mode (StealthChop/SpreadCycle) |
| `M593` | Input Shaping | `F D` | Configure input shaper. F=frequency, D=damping |
| `M603` | Filament Change Config | `L U` | Set load/unload lengths for M600 filament change |
| `M710` | Controller Fan | `S I A D` | Configure controller cooling fan speed and behavior |
| `M913` | Set Hybrid Threshold | `X Y Z E` | Set StealthChop/SpreadCycle switchover speed per axis |
| `M914` | Sensorless Homing | `X Y Z` | Set StallGuard sensitivity for sensorless homing |

---

## ![RepRapFirmware](https://img.shields.io/badge/RepRapFirmware-7b1fa2?style=for-the-badge)

RepRapFirmware (RRF/Duet) commands that differ from or extend standard G-code.

### ![System & Info](https://img.shields.io/badge/System_&_Configuration-f3e5f5?style=flat-square&labelColor=f3e5f5)

| Command | Name | Key Parameters | Description |
|---|---|---|---|
| `M226` | Pause Print | — | Primary pause command in RRF. Runs `pause.g` macro |
| `M291` | Display Message | `P S R T` | Show message on LCD/web. S=title, R=response type, T=timeout |
| `M550` | Set Machine Name | `P` | Set printer name shown in web interface |
| `M552` | Network Config | `S P` | Enable/disable networking. S=enable, P=IP address |
| `M557` | Probe Grid | `X Y S P` | Define bed probing grid area and spacing for G29 |
| `M558` | Probe Config | `P H F T` | Configure Z probe type, dive height, speed, and trigger |
| `M574` | Endstop Config | `X Y Z S P` | Configure endstop type and position per axis |
| `M584` | Driver Mapping | `X Y Z E` | Map stepper drivers to axes |
| `M587` | Add WiFi Network | `S P` | Store WiFi credentials. S=SSID, P=password |

### Macro Files (RRF Convention)

RRF uses macro files (`.g` scripts on the SD card) instead of inline commands for many operations:

| Macro File | When It Runs |
|---|---|
| `homeall.g` | When `G28` is called with no axis parameters |
| `homex.g` / `homey.g` / `homez.g` | When `G28 X`, `G28 Y`, or `G28 Z` is called |
| `bed.g` | When `G29` is called (defines probe points) |
| `pause.g` | When `M226` or DWC pause is triggered |
| `resume.g` | When print is resumed after pause |
| `stop.g` | When `M0` is called or print ends |
| `filament-change.g` | When `M600` is called |
| `config-override.g` | Loaded by `M501`, saved by `M500` |

---

## Quick Reference: Pause Commands by Firmware

| Firmware | Primary Pause | Alt Pause | Filament Change |
|---|---|---|---|
| **Bambu Lab** | `M400 U1` | `M600` | `M1020` (AMS) |
| **Klipper** | `PAUSE` | `M600` (macro) | `M600` (macro) |
| **Marlin** | `M0` | `M600`, `M25` | `M600` |
| **RepRapFirmware** | `M226` | `M600`, `M0` | `M600` |

---

← [Reference](Reference) | [Analysis Theory](Analysis-Theory) →

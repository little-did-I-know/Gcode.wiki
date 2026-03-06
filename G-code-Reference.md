# G-code Reference

A comprehensive G-code command reference organized by firmware, with color-coded categories for quick visual scanning.

---

## Color Legend

### Firmware Sections

<table>
<tr>
<td style="background:#6c757d;color:white;padding:4px 12px;font-weight:bold">Standard G-code</td>
<td style="background:#1a73e8;color:white;padding:4px 12px;font-weight:bold">Bambu Lab</td>
<td style="background:#2e7d32;color:white;padding:4px 12px;font-weight:bold">Klipper</td>
<td style="background:#e65100;color:white;padding:4px 12px;font-weight:bold">Marlin</td>
<td style="background:#7b1fa2;color:white;padding:4px 12px;font-weight:bold">RepRapFirmware</td>
</tr>
</table>

### Categories

<table>
<tr>
<td style="background:#e3f2fd;padding:4px 12px">Movement</td>
<td style="background:#fce4ec;padding:4px 12px">Temperature</td>
<td style="background:#e0f7fa;padding:4px 12px">Fans & Cooling</td>
<td style="background:#f3e5f5;padding:4px 12px">Probing & Leveling</td>
<td style="background:#e8eaf6;padding:4px 12px">Stepper & Motion</td>
<td style="background:#fff3e0;padding:4px 12px">Calibration</td>
</tr>
<tr>
<td style="background:#e8f5e9;padding:4px 12px">Filament & Extrusion</td>
<td style="background:#f5f5f5;padding:4px 12px">System & Info</td>
<td style="background:#ede7f6;padding:4px 12px">Camera & Lidar</td>
<td style="background:#e1f5fe;padding:4px 12px">AMS & Tool Changer</td>
<td style="background:#fff8e1;padding:4px 12px">Conditional Logic</td>
<td style="background:#fafafa;padding:4px 12px">Hardware & I/O</td>
</tr>
</table>

---

## <span style="background:#6c757d;color:white;padding:4px 12px;font-weight:bold">Standard G-code</span>

Universal commands supported across most 3D printer firmwares.

### Movement
<table>
<tr style="background:#e3f2fd"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>G0</code></td><td>Rapid Move</td><td><code>X Y Z F</code></td><td>Fast travel move without extrusion</td></tr>
<tr><td><code>G1</code></td><td>Linear Move</td><td><code>X Y Z E F</code></td><td>Controlled move with optional extrusion — the main printing command</td></tr>
<tr><td><code>G2</code></td><td>Clockwise Arc</td><td><code>X Y I J E F</code></td><td>Arc move clockwise. I/J = offset to arc center</td></tr>
<tr><td><code>G3</code></td><td>Counter-Clockwise Arc</td><td><code>X Y I J E F</code></td><td>Arc move counter-clockwise</td></tr>
<tr><td><code>G4</code></td><td>Dwell (Pause)</td><td><code>P S</code></td><td>Pause for P milliseconds or S seconds without moving</td></tr>
<tr><td><code>G5</code></td><td>Bézier Spline</td><td><code>X Y I J P Q E F</code></td><td>Cubic Bézier curve move for smooth paths</td></tr>
<tr><td><code>G10</code></td><td>Firmware Retract</td><td><code>S</code></td><td>Retract filament using firmware-configured length/speed</td></tr>
<tr><td><code>G11</code></td><td>Firmware Recover</td><td>—</td><td>Push filament back after G10 retraction</td></tr>
<tr><td><code>G12</code></td><td>Nozzle Clean</td><td><code>P S T</code></td><td>Run nozzle cleaning pattern (stroke, zig-zag, circular)</td></tr>
<tr><td><code>G17</code></td><td>Set XY Plane</td><td>—</td><td>Select XY plane for arc commands (used before spiral lifts)</td></tr>
<tr><td><code>G20</code></td><td>Set Units to Inches</td><td>—</td><td>Switch coordinate interpretation to inches</td></tr>
<tr><td><code>G21</code></td><td>Set Units to Millimeters</td><td>—</td><td>Switch coordinate interpretation to millimeters (default)</td></tr>
<tr><td><code>G27</code></td><td>Park Toolhead</td><td><code>P</code></td><td>Move nozzle to predefined park position</td></tr>
<tr><td><code>G28</code></td><td>Home Axes</td><td><code>X Y Z</code></td><td>Move to home position using endstops. No params = home all</td></tr>
<tr><td><code>G90</code></td><td>Absolute Positioning</td><td>—</td><td>Coordinates are measured from bed origin (default)</td></tr>
<tr><td><code>G91</code></td><td>Relative Positioning</td><td>—</td><td>Coordinates are distances from current position</td></tr>
<tr><td><code>G92</code></td><td>Set Position</td><td><code>X Y Z E</code></td><td>Define current position without moving. <code>G92 E0</code> resets extruder</td></tr>
</table>

### Temperature
<table>
<tr style="background:#fce4ec"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M104</code></td><td>Set Hotend Temp</td><td><code>S T</code></td><td>Start heating nozzle, don't wait. S=temp °C, T=extruder index</td></tr>
<tr><td><code>M105</code></td><td>Report Temperatures</td><td>—</td><td>Request current temperatures of all heaters</td></tr>
<tr><td><code>M106</code></td><td>Set Fan Speed</td><td><code>S P</code></td><td>Set part cooling fan speed (0-255). P=fan index</td></tr>
<tr><td><code>M107</code></td><td>Fan Off</td><td>—</td><td>Turn off part cooling fan (same as M106 S0)</td></tr>
<tr><td><code>M109</code></td><td>Wait for Hotend Temp</td><td><code>S R T</code></td><td>Set hotend temp and wait. S=heat only, R=exact temp</td></tr>
<tr><td><code>M140</code></td><td>Set Bed Temp</td><td><code>S</code></td><td>Start heating bed, don't wait</td></tr>
<tr><td><code>M141</code></td><td>Set Chamber Temp</td><td><code>S</code></td><td>Set heated chamber temperature, don't wait</td></tr>
<tr><td><code>M190</code></td><td>Wait for Bed Temp</td><td><code>S R</code></td><td>Set bed temp and wait. S=heat only, R=exact</td></tr>
<tr><td><code>M191</code></td><td>Wait for Chamber Temp</td><td><code>S R</code></td><td>Set chamber temp and wait</td></tr>
</table>

### Filament & Extrusion
<table>
<tr style="background:#e8f5e9"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M82</code></td><td>Absolute Extrusion</td><td>—</td><td>E values are total filament since last G92 E0</td></tr>
<tr><td><code>M83</code></td><td>Relative Extrusion</td><td>—</td><td>E values are amount per move (no running total)</td></tr>
<tr><td><code>M200</code></td><td>Set Filament Diameter</td><td><code>D T</code></td><td>Set filament diameter for volumetric extrusion</td></tr>
<tr><td><code>M207</code></td><td>Set Retract Length</td><td><code>S F Z</code></td><td>Configure firmware retraction length, speed, and Z lift</td></tr>
<tr><td><code>M208</code></td><td>Set Recover Length</td><td><code>S F</code></td><td>Configure firmware retraction recovery length and speed</td></tr>
<tr><td><code>M412</code></td><td>Filament Runout</td><td><code>S</code></td><td>Enable/disable filament runout sensor</td></tr>
<tr><td><code>M600</code></td><td>Filament Change</td><td><code>X Y Z E L</code></td><td>Retract, park, wait for filament swap, reload, resume</td></tr>
<tr><td><code>M702</code></td><td>Unload Filament</td><td><code>T U</code></td><td>Unload filament from extruder</td></tr>
<tr><td><code>M900</code></td><td>Linear Advance</td><td><code>K</code></td><td>Set pressure advance K-factor for extrusion compensation</td></tr>
</table>

### Probing & Leveling
<table>
<tr style="background:#f3e5f5"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>G29</code></td><td>Auto Bed Leveling</td><td>—</td><td>Probe bed to create compensation mesh. Home (G28) first</td></tr>
<tr><td><code>G30</code></td><td>Single Z-Probe</td><td><code>X Y</code></td><td>Probe one point, report Z height</td></tr>
<tr><td><code>G33</code></td><td>Delta Auto Calibration</td><td><code>C V</code></td><td>Calibrate delta geometry (delta printers only)</td></tr>
<tr><td><code>G34</code></td><td>Z Stepper Alignment</td><td><code>I T A</code></td><td>Align multiple Z steppers by probing near each motor</td></tr>
<tr><td><code>G35</code></td><td>Tramming Assistant</td><td><code>S</code></td><td>Probe bed screws, report how much to turn each knob</td></tr>
<tr><td><code>G38.2</code></td><td>Probe Toward Target</td><td><code>X Y Z F</code></td><td>Move toward target, stop on probe trigger (error if no trigger)</td></tr>
<tr><td><code>G38.3</code></td><td>Probe Toward (No Error)</td><td><code>X Y Z F</code></td><td>Move toward target, stop on trigger (no error if missed)</td></tr>
<tr><td><code>M48</code></td><td>Probe Repeatability Test</td><td><code>P</code></td><td>Probe same spot repeatedly, report standard deviation</td></tr>
<tr><td><code>M420</code></td><td>Bed Leveling State</td><td><code>S Z</code></td><td>Enable/disable bed leveling. Z=fade height</td></tr>
<tr><td><code>M421</code></td><td>Set Mesh Point</td><td><code>I J Z</code></td><td>Manually set a mesh bed leveling point value</td></tr>
</table>

### Stepper & Motion
<table>
<tr style="background:#e8eaf6"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M17</code></td><td>Enable Steppers</td><td><code>X Y Z E</code></td><td>Power on stepper motors (locked in place)</td></tr>
<tr><td><code>M18</code></td><td>Disable Steppers</td><td><code>S</code></td><td>Power off steppers (alias for M84). S=idle timeout</td></tr>
<tr><td><code>M84</code></td><td>Disable Steppers</td><td><code>S</code></td><td>Power off stepper motors (axes can move freely)</td></tr>
<tr><td><code>M92</code></td><td>Set Steps Per Unit</td><td><code>X Y Z E</code></td><td>Calibrate steps/mm for each axis</td></tr>
<tr><td><code>M201</code></td><td>Set Max Acceleration</td><td><code>X Y Z E</code></td><td>Set maximum acceleration per axis</td></tr>
<tr><td><code>M203</code></td><td>Set Max Feedrate</td><td><code>X Y Z E</code></td><td>Set maximum speed per axis (mm/s)</td></tr>
<tr><td><code>M204</code></td><td>Set Acceleration</td><td><code>P T S R</code></td><td>P=print, T=travel, S=legacy accel (mm/s²)</td></tr>
<tr><td><code>M205</code></td><td>Set Jerk/Junction</td><td><code>X Y Z E J</code></td><td>Set jerk limits or junction deviation</td></tr>
<tr><td><code>M206</code></td><td>Set Home Offset</td><td><code>X Y Z</code></td><td>Offset the home position for each axis</td></tr>
<tr><td><code>M211</code></td><td>Software Endstops</td><td><code>S</code></td><td>Enable/disable software endstop limits</td></tr>
<tr><td><code>M220</code></td><td>Set Speed Factor</td><td><code>S</code></td><td>Override print speed as percentage (S100=normal)</td></tr>
<tr><td><code>M221</code></td><td>Set Flow Factor</td><td><code>S T</code></td><td>Override extrusion flow as percentage (S100=normal)</td></tr>
<tr><td><code>M290</code></td><td>Babystepping</td><td><code>Z</code></td><td>Adjust Z offset in real-time during printing</td></tr>
<tr><td><code>M350</code></td><td>Set Microstepping</td><td><code>X Y Z E</code></td><td>Set microstepping mode for each axis</td></tr>
<tr><td><code>M906</code></td><td>Set Motor Current</td><td><code>X Y Z E</code></td><td>Set stepper driver current (mA) per axis</td></tr>
</table>

### System & Info
<table>
<tr style="background:#f5f5f5"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M0</code></td><td>Unconditional Stop</td><td><code>S</code></td><td>Pause and wait for user. S=timeout seconds</td></tr>
<tr><td><code>M25</code></td><td>Pause SD Print</td><td>—</td><td>Pause print running from SD card</td></tr>
<tr><td><code>M73</code></td><td>Set Print Progress</td><td><code>P R</code></td><td>Set progress percentage and remaining time</td></tr>
<tr><td><code>M80</code></td><td>ATX Power On</td><td>—</td><td>Turn on ATX power supply</td></tr>
<tr><td><code>M81</code></td><td>ATX Power Off</td><td>—</td><td>Turn off ATX power supply</td></tr>
<tr><td><code>M85</code></td><td>Inactivity Shutdown</td><td><code>S</code></td><td>Set idle timeout before steppers disable</td></tr>
<tr><td><code>M112</code></td><td>Emergency Stop</td><td>—</td><td>Immediately halt all motion and heaters</td></tr>
<tr><td><code>M114</code></td><td>Get Current Position</td><td>—</td><td>Report current X/Y/Z/E coordinates</td></tr>
<tr><td><code>M115</code></td><td>Firmware Info</td><td>—</td><td>Report firmware name, version, capabilities</td></tr>
<tr><td><code>M119</code></td><td>Endstop Status</td><td>—</td><td>Report state of all endstop switches</td></tr>
<tr><td><code>M155</code></td><td>Auto-Report Temps</td><td><code>S</code></td><td>Auto-report temperatures every S seconds</td></tr>
<tr><td><code>M226</code></td><td>Pause (RRF) / Pin Wait</td><td>—</td><td>RRF: pause print. Marlin: wait for pin state</td></tr>
<tr><td><code>M400</code></td><td>Wait for Moves</td><td>—</td><td>Wait until all buffered moves finish executing</td></tr>
<tr><td><code>M500</code></td><td>Save Settings</td><td>—</td><td>Save current settings to EEPROM/flash</td></tr>
<tr><td><code>M501</code></td><td>Load Settings</td><td>—</td><td>Load previously saved settings from EEPROM</td></tr>
<tr><td><code>M503</code></td><td>Report Settings</td><td>—</td><td>Print all current firmware settings to console</td></tr>
<tr><td><code>M862</code></td><td>Printer Model Check</td><td><code>P Q</code></td><td>Verify printer model/nozzle diameter matches G-code</td></tr>
<tr><td><code>M911</code></td><td>Power Loss Recovery</td><td>—</td><td>Resume print after power failure</td></tr>
</table>

### Hardware & I/O
<table>
<tr style="background:#fafafa"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M42</code></td><td>Switch I/O Pin</td><td><code>P S</code></td><td>Set pin P to value S (0-255)</td></tr>
<tr><td><code>M125</code></td><td>Park Head</td><td><code>X Y Z</code></td><td>Park nozzle at specified position</td></tr>
<tr><td><code>M280</code></td><td>Set Servo Position</td><td><code>P S</code></td><td>Move servo P to angle S (0-180°)</td></tr>
<tr><td><code>M355</code></td><td>Case Light</td><td><code>S P</code></td><td>Control case LED. S=on/off, P=brightness</td></tr>
</table>

---

## <span style="background:#1a73e8;color:white;padding:4px 12px;font-weight:bold">Bambu Lab Extensions</span>

Proprietary commands used by Bambu Lab printers (X1C, P1S, H2, H2D, H2C, A1, A1 mini). Reverse-engineered from Bambu Studio slicer output. See [bambu-gcode-reference.md](../docs/bambu-gcode-reference.md) for full details with examples and confidence tags.

### AMS & Filament Management
<table>
<tr style="background:#e1f5fe"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M620 S</code></td><td>Begin AMS Filament Select</td><td><code>S A</code></td><td>Open AMS filament change block. S=slot (0-3, 255=unload)</td></tr>
<tr><td><code>M620 M</code></td><td>Enable AMS Remap</td><td>—</td><td>Allow AMS slot remapping when a spool runs out</td></tr>
<tr><td><code>M620.1</code></td><td>Flush Extrusion Params</td><td><code>E F T</code></td><td>Set flush speed and temperature for filament purge</td></tr>
<tr><td><code>M620.3</code></td><td>Tangle Detection</td><td><code>W</code></td><td>Enable/disable filament tangle detection on AMS</td></tr>
<tr><td><code>M620.6</code></td><td>Air Print Detection</td><td><code>I W</code></td><td>Enable AMS air printing detection per extruder</td></tr>
<tr><td><code>M620.10</code></td><td>Flush Sequence Control</td><td><code>A F L H T P S R</code></td><td>Configure multi-phase purge tower flush. A=phase (0=pre, 1=post)</td></tr>
<tr><td><code>M620.11</code></td><td>Retraction When Cut</td><td><code>S I E F P K O T H D R L</code></td><td>Configure cutter-assisted retraction during filament changes</td></tr>
<tr><td><code>M620.14</code></td><td>Wipe Tower Center</td><td><code>X Y</code></td><td>Set wipe/purge tower center position [H2C/H2D]</td></tr>
<tr><td><code>M620.15</code></td><td>Flush Temp Params</td><td><code>P C</code></td><td>Set pre-flush and cool-down temperatures [H2C]</td></tr>
<tr><td><code>M621</code></td><td>End AMS Filament Select</td><td><code>S A</code></td><td>Close AMS filament change block (paired with M620)</td></tr>
<tr><td><code>M624</code></td><td>Start Printing Object</td><td>base64 label</td><td>Begin G-code for a specific object (exclude object feature)</td></tr>
<tr><td><code>M625</code></td><td>Stop Printing Object</td><td>—</td><td>End G-code for object started by M624</td></tr>
<tr><td><code>M628</code></td><td>Begin Flush Sequence</td><td><code>S</code></td><td>Start filament purge monitoring. S=mode (0=standard, 1=cut)</td></tr>
<tr><td><code>M629</code></td><td>End Flush Sequence</td><td><code>S</code></td><td>End filament purge sequence (paired with M628)</td></tr>
<tr><td><code>M630</code></td><td>Filament Sensor Reset</td><td><code>S P</code></td><td>Reset filament runout sensor to known state</td></tr>
<tr><td><code>M632</code></td><td>Begin Nozzle Change</td><td><code>S M N</code></td><td>Open nozzle change block for dual-nozzle [H2C]</td></tr>
<tr><td><code>M633</code></td><td>End Nozzle Change</td><td>—</td><td>Close nozzle change block (paired with M632) [H2C]</td></tr>
<tr><td><code>SYNC</code></td><td>Flush Timing Sync</td><td><code>T</code></td><td>Synchronize flush timing. T=delay seconds [H2C]</td></tr>
</table>

### Tool Changer (H2C/H2D)
<table>
<tr style="background:#e1f5fe"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M640 S</code></td><td>Begin Tool Operation</td><td>—</td><td>Start tool change sequence</td></tr>
<tr><td><code>M640.1 R</code></td><td>Retract Tool</td><td>—</td><td>Retract current tool from dock</td></tr>
<tr><td><code>M640.1 S</code></td><td>Select Tool</td><td>—</td><td>Select new tool</td></tr>
<tr><td><code>M640.2</code></td><td>Tool Release</td><td><code>R</code></td><td>Release tool (R0=hold, R1=release)</td></tr>
<tr><td><code>M640.4</code></td><td>Tool Dock</td><td>—</td><td>Return tool to dock position</td></tr>
<tr><td><code>M640.7</code></td><td>Tool Lock/Unlock</td><td><code>L U</code></td><td>Lock (L) or unlock (U) tool in place</td></tr>
<tr><td><code>M640.8</code></td><td>Select by Index</td><td><code>T A</code></td><td>Select tool by AMS index</td></tr>
<tr><td><code>M641</code></td><td>End Tool Operation</td><td>—</td><td>Finalize tool change (paired with M640)</td></tr>
<tr><td><code>M1009</code></td><td>Z-Homing Sensor Enable</td><td><code>Q L</code></td><td>Activate/deactivate multi-head Z-homing sensor [H2C/H2D]</td></tr>
<tr><td><code>M1012.5</code></td><td>Toolhead Offset Record</td><td><code>N R</code></td><td>Record toolhead offset. N=nozzle index [H2D]</td></tr>
<tr><td><code>M1012.7</code></td><td>Toolhead Offset (Wipe)</td><td>—</td><td>Record toolhead offset after wipe check [H2C]</td></tr>
<tr><td><code>M1012.8</code></td><td>Position Cal Data</td><td>—</td><td>Record Z/position calibration data [H2C]</td></tr>
<tr><td><code>M1012.9</code></td><td>Secondary Cal Data</td><td>—</td><td>Record per-nozzle calibration data [H2C]</td></tr>
<tr><td><code>M1026</code></td><td>Begin Data Recording</td><td>—</td><td>Start calibration data recording session [H2C/H2D]</td></tr>
<tr><td><code>G383</code></td><td>Toolhead Offset Cal</td><td><code>O U L</code></td><td>Calibrate toolhead XY offset [H2C/H2D]</td></tr>
<tr><td><code>G383.3</code></td><td>Offset Cal Sub-Step</td><td><code>U L</code></td><td>Sub-step of toolhead offset calibration</td></tr>
<tr><td><code>G383.7</code></td><td>Offset Cal Check</td><td><code>U J</code></td><td>Post-wipe offset calibration verification</td></tr>
<tr><td><code>G387</code></td><td>Safe Y Travel</td><td><code>Y J F</code></td><td>Y-axis move with collision avoidance. J=enable [H2C]</td></tr>
</table>

### Conditional Logic
<table>
<tr style="background:#fff8e1"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M622 S</code></td><td>If Flag Equals</td><td><code>S</code></td><td>If flag value matches S, execute block</td></tr>
<tr><td><code>M622 J</code></td><td>If Judge Result</td><td><code>J</code></td><td>If last judge_flag result matches (0=false, 1=true, 2=full cal)</td></tr>
<tr><td><code>M622.1</code></td><td>Set Default Flag</td><td><code>S</code></td><td>Default flag for older firmware backward compatibility</td></tr>
<tr><td><code>M623</code></td><td>End Conditional</td><td>—</td><td>Close conditional block opened by M622</td></tr>
</table>

### System & Display
<table>
<tr style="background:#f5f5f5"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M73</code> (ext)</td><td>Print Progress</td><td><code>P R L E</code></td><td>Extended: L=layer number, E=extruder time remaining</td></tr>
<tr><td><code>M73.2</code></td><td>Reset Time Estimate</td><td><code>R</code></td><td>Reset remaining time magnitude (R1.0=normal)</td></tr>
<tr><td><code>M201.2</code></td><td>Reset Accel Magnitude</td><td><code>K</code></td><td>Reset acceleration scaling (K1.0=normal)</td></tr>
<tr><td><code>M400 U1</code></td><td>Bambu Pause</td><td>—</td><td>Show pause dialog on touchscreen with audio alert</td></tr>
<tr><td><code>M991</code></td><td>Layer Change Notify</td><td><code>S P</code></td><td>Notify system of layer change. P=layer number</td></tr>
<tr><td><code>M1002</code></td><td>System Control</td><td>string args</td><td>Multiplex: UI state, flags, filament type, speed level</td></tr>
<tr><td><code>M1003</code></td><td>Power Loss Recovery</td><td><code>S</code></td><td>Enable/disable power loss recovery [H2C/H2D]</td></tr>
<tr><td><code>M1006</code></td><td>Sound/Buzzer</td><td><code>S A B L ...</code></td><td>Play melodies — startup sounds, completion chimes</td></tr>
<tr><td><code>M1007</code></td><td>Unknown Enable/Disable</td><td><code>S</code></td><td>Purpose not yet determined — toggled during filament changes</td></tr>
</table>

### Camera & Lidar
<table>
<tr style="background:#ede7f6"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M960</code></td><td>Laser/LED Control</td><td><code>S P</code></td><td>S=device (1/2=laser, 5=logo, 10=fan LED), P=on/off</td></tr>
<tr><td><code>M970</code></td><td>Lidar Calibration Scan</td><td><code>Q A B C H K M O</code></td><td>Build plate scan via lidar/visual sensor [X1C/A1]</td></tr>
<tr><td><code>M970.2</code></td><td>Vibration Scan</td><td><code>Q K W Z</code></td><td>Resonance frequency scan for input shaping [H2C/H2D]</td></tr>
<tr><td><code>M970.3</code></td><td>Edge Detection Scan</td><td><code>Q A K O</code></td><td>Edge/object detection scan</td></tr>
<tr><td><code>M971</code></td><td>Camera Capture</td><td><code>S C O</code></td><td>Capture camera frame (timelapse)</td></tr>
<tr><td><code>M9711</code></td><td>Timelapse Extended</td><td><code>M E U V Z S C O T</code></td><td>Capture with position data [H2C/H2D]</td></tr>
<tr><td><code>M972</code></td><td>Safety Detection Scan</td><td><code>S P T C</code></td><td>Safety checks: nozzle type, plate detect, collision [H2C/H2D]</td></tr>
<tr><td><code>M974</code></td><td>Process Scan Results</td><td><code>Q S P</code></td><td>Apply results from M970/M970.3 scan</td></tr>
<tr><td><code>M993</code></td><td>Nozzle Cam Detection</td><td><code>A B C</code></td><td>Control nozzle camera detection (0=off, 1=on) [H2 series]</td></tr>
<tr><td><code>M1004</code></td><td>External Camera</td><td><code>S P</code></td><td>Trigger external camera shutter for timelapse</td></tr>
</table>

### Calibration & Compensation
<table>
<tr style="background:#fff3e0"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M900</code> (ext)</td><td>Pressure Advance</td><td><code>K L M</code></td><td>Bambu variant: L=lookahead distance, M=multiplier</td></tr>
<tr><td><code>M901</code></td><td>PA Configuration</td><td><code>D</code></td><td>Pressure advance operating mode [H2 series]</td></tr>
<tr><td><code>M975</code></td><td>Vibration Suppression</td><td><code>S</code></td><td>Enable/disable input shaping / resonance compensation</td></tr>
<tr><td><code>M981</code></td><td>Spaghetti Detector</td><td><code>S P</code></td><td>Enable/disable print failure detection [H2C/H2D]</td></tr>
<tr><td><code>M982.2</code></td><td>Cog Noise Reduction</td><td><code>S</code></td><td>Enable/disable stepper motor noise compensation</td></tr>
<tr><td><code>M983</code></td><td>Extrusion Cal</td><td><code>F A H</code></td><td>Run dynamic extrusion compensation calibration</td></tr>
<tr><td><code>M983.1</code></td><td>Extrusion Cal Mode</td><td><code>M</code></td><td>Set extrusion calibration mode [H2 series]</td></tr>
<tr><td><code>M983.3</code></td><td>Dynamic Extrusion Comp</td><td><code>F A R</code></td><td>Configure dynamic compensation [H2 series]</td></tr>
<tr><td><code>M983.4</code></td><td>Deformation Comp</td><td><code>S</code></td><td>Enable/disable print deformation compensation [H2]</td></tr>
<tr><td><code>M984</code></td><td>Apply Extrusion Comp</td><td><code>A E S F H</code></td><td>Apply measured extrusion compensation values</td></tr>
<tr><td><code>M9833</code></td><td>Extrusion Comp (Tool)</td><td><code>F A</code></td><td>Re-calibrate compensation after tool change</td></tr>
<tr><td><code>M1015.3</code></td><td>TPU Clog Detection</td><td><code>S</code></td><td>Enable TPU-specific clog detection (mutually exclusive with M1015.4)</td></tr>
<tr><td><code>M1015.4</code></td><td>Air Print Detection</td><td><code>S K H</code></td><td>Detect air printing for rigid filaments (PLA, PETG)</td></tr>
</table>

### Extended Motion
<table>
<tr style="background:#e3f2fd"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>G28.14</code></td><td>Pre-Extrude Z Cal</td><td><code>R D</code></td><td>Calibrate Z position before first extrusion [H2]</td></tr>
<tr><td><code>G28.140</code></td><td>Extended Z Cal</td><td><code>D S</code></td><td>Extended Z calibration for tool changer [H2C]</td></tr>
<tr><td><code>G29.1</code></td><td>Z Offset for Bed Type</td><td><code>Z</code></td><td>Apply Z offset per build plate type (e.g. -0.02 for textured PEI)</td></tr>
<tr><td><code>G29.2</code></td><td>Enable/Disable ABL</td><td><code>S</code></td><td>Turn auto bed leveling mesh on or off</td></tr>
<tr><td><code>G29.7</code></td><td>Position Compensation</td><td><code>S</code></td><td>Enable additional positional accuracy for ABL [H2]</td></tr>
<tr><td><code>G29.9</code></td><td>Leveling Data Record</td><td>—</td><td>Record leveling calibration data [H2]</td></tr>
<tr><td><code>G29.20</code></td><td>ABL Mode Selection</td><td><code>A</code></td><td>Select ABL probing mode (A3 or A4) [H2]</td></tr>
<tr><td><code>G29.99</code></td><td>Final Leveling Step</td><td>—</td><td>Finalize all leveling compensation data [H2]</td></tr>
<tr><td><code>G39</code></td><td>Nozzle Clog Scan</td><td><code>S X Y</code></td><td>Scan for nozzle clogging or filament buildup</td></tr>
<tr><td><code>G39.1</code></td><td>Clog Detection Cal</td><td>—</td><td>Calibrate nozzle clog detection position [H2]</td></tr>
<tr><td><code>G39.3</code></td><td>Mass Exceed Detection</td><td><code>S</code></td><td>Scan for excess material buildup (spaghetti)</td></tr>
<tr><td><code>G39.4</code></td><td>Build Plate Detection</td><td>—</td><td>Verify build plate presence and type</td></tr>
<tr><td><code>G150</code></td><td>Wipe Position</td><td><code>T</code></td><td>Move to wipe station. T=temperature [H2 series]</td></tr>
<tr><td><code>G150.1</code></td><td>Wipe Mouth Move</td><td><code>F</code></td><td>Wipe movement at station [H2 series]</td></tr>
<tr><td><code>G150.2</code></td><td>Wipe Variant</td><td>—</td><td>Alternate wipe position [H2 series]</td></tr>
<tr><td><code>G150.3</code></td><td>Safe Position Return</td><td><code>F</code></td><td>Return to safe position after wipe [H2 series]</td></tr>
<tr><td><code>G380</code></td><td>Z Move with Endstop</td><td><code>S Z F</code></td><td>Z move with endstop control. S=mode (2=up, 3=down)</td></tr>
<tr><td><code>G392</code></td><td>Toggle Clog Detection</td><td><code>S</code></td><td>Enable/disable nozzle clog detection system</td></tr>
</table>

### Chamber & Cooling
<table>
<tr style="background:#e0f7fa"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M142</code></td><td>Chamber Auto-Cooling</td><td><code>P R S T U V W O L</code></td><td>Configure chamber cooling PID. Enclosed printers only</td></tr>
<tr><td><code>M145</code></td><td>Airduct Mode</td><td><code>P</code></td><td>P=0 cooling mode, P=1 heating mode [H2 series]</td></tr>
<tr><td><code>M481</code></td><td>Cutter Position Comp</td><td><code>S</code></td><td>Toggle filament cutter position compensation [H2 series]</td></tr>
<tr><td><code>M562</code></td><td>Extruder Selection</td><td><code>P E B</code></td><td>Map physical extruder positions to indices [H2S]</td></tr>
<tr><td><code>M710</code></td><td>MC Fan Control</td><td><code>A S</code></td><td>Control main controller board cooling fan [P1S]</td></tr>
</table>

---

## <span style="background:#2e7d32;color:white;padding:4px 12px;font-weight:bold">Klipper Extensions</span>

Klipper uses macro-based commands defined in `printer.cfg`. These are not traditional G/M codes but are commonly used.

### Common Macros
<table>
<tr style="background:#e8f5e9"><th>Command</th><th>Name</th><th>Description</th></tr>
<tr><td><code>PAUSE</code></td><td>Pause Print</td><td>Pause with configured park position and retraction. Requires <code>[pause_resume]</code></td></tr>
<tr><td><code>RESUME</code></td><td>Resume Print</td><td>Resume after PAUSE with configured prime and return</td></tr>
<tr><td><code>CANCEL_PRINT</code></td><td>Cancel Print</td><td>Cancel current print job</td></tr>
<tr><td><code>BED_MESH_CALIBRATE</code></td><td>Bed Mesh</td><td>Probe bed and create leveling mesh (Klipper's G29 equivalent)</td></tr>
<tr><td><code>PROBE_ACCURACY</code></td><td>Probe Test</td><td>Test Z-probe repeatability (Klipper's M48 equivalent)</td></tr>
<tr><td><code>Z_TILT_ADJUST</code></td><td>Z Tilt</td><td>Align multiple Z motors (Klipper's G34 equivalent)</td></tr>
<tr><td><code>DELTA_CALIBRATE</code></td><td>Delta Cal</td><td>Calibrate delta geometry (Klipper's G33 equivalent)</td></tr>
<tr><td><code>QUAD_GANTRY_LEVEL</code></td><td>QGL</td><td>Level a quad-gantry (Voron-style) by probing 4 corners</td></tr>
<tr><td><code>SAVE_CONFIG</code></td><td>Save Config</td><td>Save calibration results to printer.cfg (Klipper's M500 equivalent)</td></tr>
<tr><td><code>FIRMWARE_RESTART</code></td><td>Firmware Restart</td><td>Restart Klipper MCU firmware without full reboot</td></tr>
<tr><td><code>SET_RETRACTION</code></td><td>Set Retraction</td><td>Configure firmware retraction params at runtime</td></tr>
<tr><td><code>SET_PRESSURE_ADVANCE</code></td><td>Set PA</td><td>Set pressure advance factor. <code>ADVANCE=0.05 SMOOTH_TIME=0.04</code></td></tr>
<tr><td><code>SET_VELOCITY_LIMIT</code></td><td>Velocity Limits</td><td>Override max velocity, accel, and jerk at runtime</td></tr>
<tr><td><code>INPUT_SHAPER_CALIBRATE</code></td><td>Input Shaper Cal</td><td>Run accelerometer-based input shaper calibration</td></tr>
<tr><td><code>PID_CALIBRATE</code></td><td>PID Tune</td><td>Run PID autotune. <code>HEATER=extruder TARGET=200</code></td></tr>
</table>

---

## <span style="background:#e65100;color:white;padding:4px 12px;font-weight:bold">Marlin Extensions</span>

Marlin-specific commands that extend standard G-code with additional features.

### Calibration & Tuning
<table>
<tr style="background:#fff3e0"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M301</code></td><td>Set Hotend PID</td><td><code>P I D</code></td><td>Set PID tuning values for hotend temperature control</td></tr>
<tr><td><code>M303</code></td><td>PID Autotune</td><td><code>S E C</code></td><td>Run PID autotune. S=target temp, E=heater, C=cycles</td></tr>
<tr><td><code>M304</code></td><td>Set Bed PID</td><td><code>P I D</code></td><td>Set PID tuning values for heated bed</td></tr>
<tr><td><code>M851</code></td><td>Z Probe Offset</td><td><code>X Y Z</code></td><td>Set probe-to-nozzle offset for auto bed leveling</td></tr>
<tr><td><code>M871</code></td><td>Probe Temp Comp</td><td><code>V I</code></td><td>Set probe temperature compensation table values</td></tr>
</table>

### Motion & Features
<table>
<tr style="background:#e8eaf6"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M569</code></td><td>Stepper Driver Config</td><td><code>S</code></td><td>Set stepper driver stepping mode (StealthChop/SpreadCycle)</td></tr>
<tr><td><code>M593</code></td><td>Input Shaping</td><td><code>F D</code></td><td>Configure input shaper. F=frequency, D=damping</td></tr>
<tr><td><code>M603</code></td><td>Filament Change Config</td><td><code>L U</code></td><td>Set load/unload lengths for M600 filament change</td></tr>
<tr><td><code>M710</code></td><td>Controller Fan</td><td><code>S I A D</code></td><td>Configure controller cooling fan speed and behavior</td></tr>
<tr><td><code>M913</code></td><td>Set Hybrid Threshold</td><td><code>X Y Z E</code></td><td>Set StealthChop/SpreadCycle switchover speed per axis</td></tr>
<tr><td><code>M914</code></td><td>Sensorless Homing</td><td><code>X Y Z</code></td><td>Set StallGuard sensitivity for sensorless homing</td></tr>
</table>

---

## <span style="background:#7b1fa2;color:white;padding:4px 12px;font-weight:bold">RepRapFirmware Extensions</span>

RepRapFirmware (RRF/Duet) commands that differ from or extend standard G-code.

### System & Configuration
<table>
<tr style="background:#f3e5f5"><th>Command</th><th>Name</th><th>Key Parameters</th><th>Description</th></tr>
<tr><td><code>M226</code></td><td>Pause Print</td><td>—</td><td>Primary pause command in RRF. Runs <code>pause.g</code> macro</td></tr>
<tr><td><code>M291</code></td><td>Display Message</td><td><code>P S R T</code></td><td>Show message on LCD/web. S=title, R=response type, T=timeout</td></tr>
<tr><td><code>M550</code></td><td>Set Machine Name</td><td><code>P</code></td><td>Set printer name shown in web interface</td></tr>
<tr><td><code>M552</code></td><td>Network Config</td><td><code>S P</code></td><td>Enable/disable networking. S=enable, P=IP address</td></tr>
<tr><td><code>M557</code></td><td>Probe Grid</td><td><code>X Y S P</code></td><td>Define bed probing grid area and spacing for G29</td></tr>
<tr><td><code>M558</code></td><td>Probe Config</td><td><code>P H F T</code></td><td>Configure Z probe type, dive height, speed, and trigger</td></tr>
<tr><td><code>M574</code></td><td>Endstop Config</td><td><code>X Y Z S P</code></td><td>Configure endstop type and position per axis</td></tr>
<tr><td><code>M584</code></td><td>Driver Mapping</td><td><code>X Y Z E</code></td><td>Map stepper drivers to axes</td></tr>
<tr><td><code>M587</code></td><td>Add WiFi Network</td><td><code>S P</code></td><td>Store WiFi credentials. S=SSID, P=password</td></tr>
</table>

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

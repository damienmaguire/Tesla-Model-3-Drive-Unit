# M3DU oil pump LIN Description File (M3DU_OilPump.ldf)

Ian · ISN Analysis Node, 24 Dec 2026 (Europe/Dublin). Built for Damien's open-source M3DU / EV conversion work, from his own OEM drive-unit firmware.
No diagnostic services, NAD or security-access content.

Labels: **[C]** confirmed in OEM firmware · **[I]** inferred · **[H]** hypothesis · **[U]** undetermined · **[X]** from open-source code or the public Model 3 DBC, not OEM firmware.

Files:
- `M3DU_OilPump.ldf`: the LDF.
- `validate.py`: parser check (ldfparser 0.26.0 in `.venv`).
- `validation_result.txt`: output of that check.

Sources: `/workspace/m3du_fw/FINDINGS.md` (§6, §14), `lin_scan/LIN_ADDRESS_SCAN.md`, `lin_scan/arm/ARM_LIN_DECODE.md`, `lin_diag/M3DU_OILPUMP_DIAGNOSIS.md`, `lin_diag/OILPUMP_0x31_0x32_DECODE.md`, `lin_diag/PR2_REVIEW.md`, `fred/FRED_M3DU.md`, the 0x2A parser and CAN 0x395 packer listings (`ian_m3du_oilpump_strategy/dir_2a_clean.c`, `fred/scratch/lin2.txt`, `lin_diag/oilpump_decode_work/f099e82.txt`), and `ian_m3du_oilpump_strategy/M3DU_OILPUMP_CONTROL_STRATEGY.md`.

## 1. Summary
The drive inverter (DIR) is the LIN master and the oil pump is the one slave. The bus runs at 19200 baud, 8N1 [C]. There are five application frames, all 8 bytes [C], plus the two standard LIN diagnostic frames [C]. The same IDs, lengths and command layout appear in all 290 C28x DIR/DIF images and all 8 Arm PMR_73 images in the package [C].

| Frame | ID | PID | Publisher | Length | Content |
|---|---|---|---|---|---|
| PumpCmd | 0x0A | 0xCA | master | 8 [C] | d0 temperature + 40 °C (0xFF = SNA), d1 flow command 0.06 LPM/bit, d2–d7 = 0 [C] |
| PumpStatus | 0x2A | 0x6A | pump | 8 [C] | state/flags, flow actual, pressures, oil temp, 2nd temperature |
| PumpTelemetry1 | 0x30 | 0xF0 | pump | 8 [C] | supply voltage, phase current, rpm (13-bit), 4 flags in d7 |
| PumpTelemetry2 | 0x31 | 0xB1 | pump | 8 [C] | phase voltage, lead angle, four temperatures, two unknown channels |
| PumpFaults | 0x32 | 0x32 | pump | 8 [C] | 28 status/fault bits in d0–d3 bit 3 |
| MasterReq | 0x3C | 0x3C | master | 8 [C] | standard LIN diagnostic request, payload not decoded (out of scope) |
| SlaveResp | 0x3D | 0x7D | pump | 8 [C] | standard LIN diagnostic response, payload not decoded |

Checksum: every application frame uses the enhanced checksum [C] (DIR checksum routine FUN_000b3406). LDF has no field for checksum type, so this is only recorded here.

## 2. Signals
Bit positions are counted from the start of the frame, little-endian (bit 0 = d0 bit 0).

### 0x0A PumpCmd
| Signal | Bits | Encoding | Label |
|---|---|---|---|
| OilTempCmd | 0–7 | °C = raw − 40; 0xFF = not available. Which temperature is sent is [U]. | [C] |
| FlowCmd | 8–15 | LPM = raw × 0.06. OEM floor 0.9 LPM (15), prime 3.0 LPM (50), ceiling 9.0 LPM (150). | [C] |
| CmdReserved_B2…B7 | 16–63 | always 0 | [C] |

### 0x2A PumpStatus
| Signal | Bits | Encoding | Label |
|---|---|---|---|
| PumpState | 0–2 | 7 = SNA; names 0 standby, 1 enable, 2 cold startup, 6 faulted | bits [C], names [X] |
| PumpStatusBit3 | 3 | one trigger of the OEM pump-fault event 0x95; meaning [U] | [C] |
| PumpTempQF | 4 | copied and sent on CAN 0x395 byte 0 bit 3 | bit [C], "fluid temp QF" name [X] |
| PumpStatus_d0_Hi | 5–7 | not read by OEM | [C] |
| FlowActual | 8–15 | raw × 0.002 pu; 0.06 LPM/bit (1 pu = 30 LPM); 0xFF = SNA | scaling [C], LPM [I] |
| PressEst | 16–23 | raw × 0.005714 pu; sent to CAN 0x395 byte 5; 2 kPa/bit | scaling [C], kPa/name [X] |
| OilTemp | 24–31 | °C = raw − 40; sent to CAN 0x395 byte 3 | [C] |
| Pump_2A_B4 | 32–39 | raw × 0.004 pu, stored; meaning [U] | [C]/[U] |
| PumpTemp2 | 40–47 | °C = raw − 40; forwarded to CAN 0x3D5; which temperature [U] | [C] |
| Press_2A_B6, Press_2A_B7 | 48–63 | same scaling as d2; used in the OEM pressure-model check | scaling [C], "pressure" [I] |

All 0x2A bytes except d0 use 0xFF = SNA [C].

### 0x30 PumpTelemetry1
| Signal | Bits | Encoding | Label |
|---|---|---|---|
| PumpSupplyVoltage | 0–7 | V = raw × 0.1 | value [C], name [I] |
| PumpPhaseCurrent | 8–15 | passed unchanged to CAN 0x395 byte 4; 0.1 A/bit | pass-through [C], A/name [X] |
| Pump_30_B2 | 16–23 | not read by OEM | [C] |
| Pump_30_B3 | 24–31 | raw × 0.004 pu, stored, no reader found; meaning [U] | [C]/[U] |
| PumpSpeed | 32–44 | rpm = raw; 0x1FFF = SNA | [C] |
| Pump_30_B5_Hi | 45–47 | masked off by OEM; meaning [U] | [C] |
| Pump_30_B6 | 48–55 | raw × 1/254 pu, stored, no reader found; meaning [U] | [C]/[U] |
| Pump_30_B7_Flag0…3 | 56–59 | copied to RAM flags, no reader found; meaning [U] | [C] |
| Pump_30_B7_Hi | 60–63 | not read by OEM | [C] |

### 0x31 PumpTelemetry2
| Signal | Bits | Encoding | Label |
|---|---|---|---|
| PumpPhaseVoltage | 0–7 | passed unchanged to CAN 0x7D5 mux 46 byte 2; 0.1 V/bit | pass-through [C], V/name [X] |
| Pump_31_B1 | 8–15 | raw × 1/150 pu; meaning [U] | [C]/[U] |
| PumpLeadAngle | 16–23 | packed to CAN 0x395 lead-angle nibble, ≈0.1125 °/bit | arithmetic [C], name [X] |
| PumpTemp_31_B3…B6 | 24–55 | °C = raw − 40; which temperatures [U] | [C] |
| Pump_31_B7 | 56–63 | raw × 1/3000 pu; meaning [U] | [C]/[U] |

All 0x31 bytes use 0xFF = SNA [C]. 0x31 has no timeout supervision in the OEM [C].

### 0x32 PumpFaults
Pump32_Slot01…Slot28 are single bits at bits 0–27 (slot = 8 × byte + bit + 1). Each is copied to its own OEM alert slot and logged; the firmware has no names for them, so meanings are [U] [C]. Slots 9 and 10 (d1 bits 0–1) are also logged in event 0x95 [C]. Pump32_B3_Hi (bits 28–31) and Pump32_B4…B7 (bits 32–63) are not read by the OEM [C]. There is no SNA test on 0x32 [C].

Signals whose physical meaning is unknown are left as raw values with no encoding.

## 3. Schedules
Slot lengths in ticks are [C]. The tick length is **not confirmed**: 10 ms per tick is [I], from the Arm task framework, not a timer register. So every delay in ms is [I]. An earlier estimate of about 2–3 ms per tick was withdrawn.

| Schedule | Slots (ticks) | Delays in LDF | Notes |
|---|---|---|---|
| Run_Schedule_B | 0x0A, 0x2A, 0x32, 0x30, 0x31 (2 each) | 20 ms each, 100 ms cycle | default after init [C]; in every image [C] |
| Schedule_A_G1_only | 0x0A (2), 0x2A (2), 0x32 (6) | 20, 20, 60 ms | only older M3/MY VDC C28x builds [C]; "startup" role [H] |
| Diagnostic_Schedule | MasterReq (2), SlaveResp (2) | 20 ms each | selected while a diagnostic request is pending [C] |
| Null/silent | empty slot list | not in file | empty list [C]; "LIN off" [I]. Left out because the ldfparser grammar requires at least one entry in a schedule table. |

The master time base in `Nodes` is 10 ms [I] (the walker period). The 0.1 ms jitter is a placeholder; the real value is [U].

## 4. Conflicts and corrections
- **Command length.** FINDINGS §6 and the open-source M3_DU stack describe 0x0A as length 2 [X]. The later OEM decode shows the 0x0A descriptor length is 8 and the OEM sends 8 data bytes plus checksum [C]. The LDF uses 8.
- **Command byte 0.** The open-source stack sends `{0xFF, speed}` or `{0x11, speed}` [X]. The OEM sends temperature + 40 in d0 and flow in d1 [C]. The LDF follows the OEM.
- **Schedule.** The open-source stack polls 0x0A, 0x2A, 0x30 on a 100 ms loop [X]. The OEM run schedule is 0x0A, 0x2A, 0x32, 0x30, 0x31 [C].
- **Stale note.** LIN_ADDRESS_SCAN.md ends with "Not found: any LIN diagnostic/NAD frame", but its own table records the later correction that 0x3C/0x3D are present in every image [C]. The LDF includes them.
- **RAM label.** OILPUMP_0x31_0x32_DECODE.md calls RAM 0x11916 "0x2A d3". The 0x2A parser writes d5 (word 2 high byte) to 0x11916 and d3 to 0x11912 [C, checked in lin2.txt]. So CAN 0x3D5 byte 3 carries 0x2A d5, the second temperature. The LDF follows the parser.

## 5. Parser result
ldfparser 0.26.0 parses `M3DU_OilPump.ldf` with **no errors and no warnings**. It reads 5 frames, 2 diagnostic frames, 3 schedule tables and 72 signals. Every frame's signals cover all 64 bits with no gaps or overlaps. Spot decodes: FlowCmd 150 = 9.0 LPM, OilTempCmd 100 = 60 °C, OilTemp 255 = "not available", PumpSpeed 0x1FFF = "not available".

Two grammar points needed a choice:
- **Empty Node_attributes and language version 1.3.** LDF 2.0 and later require a Node_attributes block with a `configured_NAD` for each slave, and the pump NAD is unknown [U]. A placeholder NAD was not invented. With `LIN_language_version = "1.3"` and an empty `Node_attributes { }`, ldfparser accepts the file while `LIN_protocol_version` stays "2.1". Tools that strictly enforce LDF 2.x node attributes may ask for a NAD.
- **Empty schedule table.** The null schedule cannot be written as an empty table (see §3).

## 6. Before this goes into the repo
- The schedule delays (20 ms / 60 ms) and the 10 ms master time base rest on an inferred 10 ms tick. If a LIN capture on the bench shows a different slot spacing, only the delay numbers change.
- Several names and units come from the public DBC or the open-source stack, not from the pump: pressure 2 kPa/bit, phase current 0.1 A, phase voltage, lead angle, pump state names. They are marked [X] in the LDF comments.
- The pump NAD, product ID and diagnostic payload layout are unknown and deliberately left out.
- Nothing has been checked against a real pump on the wire; all of this is from static firmware analysis.
- Suggested repo location: next to `Oil_Pump_Control_Strategy/`, for example `Oil_Pump_LIN/` or inside that folder. That is for Damien to choose.

# M3DU oil pump control strategy (OEM), from owned firmware

Written 24 Dec 2026. Source material in /workspace/m3du_fw was only read, not changed.
Labels: [C] confirmed in code or calibration, [I] inferred, [H] hypothesis, [U] undetermined.
Addresses are C28x word addresses. Flow is in per-unit where 1.0 pu = 30 LPM, so the LIN flow byte = pu x 500 (0.06 LPM/bit).

## Images used
- CPU1 (PMR, vehicle side, demand map): `fred/pmr/pmr13068.bin` = PMR_30-91-2 M3 Single VDC. Compared by byte search with PMR 30-92-2 (13091, 13092), PMR 32-67-2 M3 (13294) and PMR 32-67-2 MY (13295).
- CPU2 (DIR, motor side, LIN pump link): `fred/scratch/m3dir.bin` = DIR_32-67-2 M3 Single VDC (bundle 13276).
- Newer 52/53/54-xx C28x and Arm PMR_73 behaviour is taken from the earlier notes `FINDINGS.md` section 14 and `lin_scan/arm/ARM_LIN_DECODE.md`; it was not re-decompiled here.

## 1. Who decides what
- [C] CPU1 `FUN_0008b801` prepares the inputs and calls `FUN_00092879`; `FUN_0008c8a0` builds the flow contributors. CPU1 writes two demand words into the shared memory:
  - `0x3FFCC` = main flow demand. Capped at 0.18 pu = 5.4 LPM.
  - `0x3FFCA` = secondary flow-like demand. Capped at 0.60 pu = 18 LPM.
- [C] CPU2 copies them (`FUN_00099f50`): `0x3FFCC` -> `0x1168A`, `0x3FFCA` -> `0x11688`.
- [C] Only `0x1168A` feeds the pump command chain `FUN_000a3e09`, whose output `0x11698` is packed by the LIN 0x0A transmit handler `FUN_00099e82` (also reported on CAN 0x395).
- [C] `0x3FFCA` is packed into CAN transmit 0x5D7 (`FUN_000a5399`, descriptor at 0xB8092) together with two temperature-request words `0x3FFC6`/`0x3FFC8`. So the secondary word looks like a reported/cooling request, not the pump command. [I]
- [C] Both CPU1 functions run every 10 counts of a counter (`FUN_000987d3`). The absolute period is [U] (10 ms or 100 ms are both plausible).

## 2. When the pump runs
Enable gates on CPU1 [C code]:
- Main demand `0x3FFCC` is forced to 0 unless (flag word `0x3FBD8` bit 7 or bit 8) OR CPU1 flag `0x1A5BA` bit 0 is set.
- Secondary `0x3FFCA` is forced to 0 unless bit 7 OR `0x1A5BA` bit 0.
- Bit 8 is cleared on every pass by the CPU2 telemetry packer `FUN_0008ebd7`, and no other writer exists, so bit 8 is always 0 in this build. [C]
- Bit 7 is set when `0x123B0 == 2`. `0x123B0` is a 2-bit field (bits 12-13 of a received message word) written by `FUN_000ac1e0`, which checks CAN id 0x241. Meaning of the field is [U]; it acts like a request from the vehicle. [H]
- `0x1A5BA` bit 0 is set by `FUN_00097310` from state word `0x3F840` and a helper. It looks like a drive/power state, but that is [I].

What "0 demand" means on the pump side [C]:
- CPU2 `FUN_000a3e09` takes the demand if > 0, else 0, then applies floors:
  - minimum floor 0.03 pu = 0.9 LPM while a counter `0x12931` is below 6000;
  - then 0.10 pu = 3.0 LPM for 100 ticks, and the counter restarts (prime pulse);
  - counter starts at 5850 at init, so the first prime pulse comes after 150 ticks [C value / I timing].
- So when the enable gates are off, the pump is not stopped: it is commanded to the 0.9 LPM minimum, with the periodic 3.0 LPM prime pulse. [C chain / I that the pump keeps turning at minimum]
- If `0x1169F` bit 1 is set, the chain does not update the command (it holds the last value) and runs a retry counter (limit 2). Bit 1 is set by `FUN_000b4fcf`, which is only called from `FUN_000b0b0d` with a request type of 2 or 3; type 3 computes a value from an input parameter. This looks like an external/override request, not a pump-not-ready flag. [C structure / I meaning] The earlier note calling it "pump-not-ready" is not supported by these callers.
- Special modes: if mode `0x12910` == 5 the floor is 0.12 pu = 3.6 LPM; if == 6 the floor is 0.18 pu = 5.4 LPM. [C]
  - Mode machine `FUN_0008a7c7` enters these modes only when oil temperature is between 0 and 0.4 pu (0 to 60 degC at 150 degC/pu), measured flow is above thresholds (0.016 pu = 0.48 LPM, 0.09 pu = 2.7 LPM, 0.16 pu = 4.8 LPM at different steps), and two sensor values scaled by 9.81 give a combined magnitude above 3.61 (or 3.24 with hysteresis). Those sensors look like accelerometers. [C thresholds / I meaning]
  - What modes 5 and 6 are for (for example a self-check or a movement-related purge) is [U].
- Final CPU2 stage: slew limit +/-0.015 pu = +/-0.45 LPM per tick, clamp 0 to 0.30 pu = 9.0 LPM, result in `0x11698`. [C]
- Sleep / LIN off: an empty LIN schedule exists and clears the pump-responding flag (earlier notes). Its effect on flow demand was not traced. [U]

## 3. How the demanded flow is computed (CPU1)
Inputs (packed by CPU2 `FUN_0008ebd7`) [C stores; meanings partly I]:
- speed `0x3FBA2` (x 21197.668 rpm)
- torque-like `0x3FBA4` (x 800)
- oil temperature from pump status `0x3FBA6` (if invalid, 100 degC is substituted)
- measured pump flow `0x3FBA8`
- temperatures `0x3FBB0`, `0x3FBB2`, `0x3FBB4`, stator estimate `0x3FBB6`, `0x3FBB8`, `0x3FBC0`, `0x3FBC2`
- current `0x3FBC6`
- `0x3FBC8`

Load index [C from listing 0x8b8a2-0x8b8ba]:
- If flag bit 2 is set (inverter state `0x115A2` == 4), y = |torque| / Tsel, where Tsel = `0x3FBB2` when speed x torque > 0, else `0x3FBB4`. Otherwise y = 0.
- The chosen Tsel is written to the stack but never read; only the sign test uses it. [C]

Heat/loss estimates [C structure, I meaning]:
- Three bicubic polynomials in x = |speed| rpm and y (helper `FUN_00097eb1`, coefficients in flash):
  - P1 at `0xA3D64`: output is tiny (~3e-7). It is multiplied by 50000, by (RMS current)^2 and by 2e-5 to give `0x19E0C`. [I] copper-loss-like correction.
  - P2 at `0xA3D78` -> `0x19E0E`.
  - P3 at `0xA3D8C` -> max(0, .) -> `0x19E6A` = value x 50000.
- `0x19E0C` is scaled by a temperature correction (T x 200 - 60) x 0.0039 + 1 using `0x3FFB0`, then added to `0x19E0E`. The sum is filtered into `0x19E06`/`0x19E40`.
- A large inline polynomial in speed, torque, temperature and `0x3FBC8` gives `0x19E10`, filtered into `0x19E0A`/`0x19E42`.
- The filters use coefficients in RAM at 0x2E6/0x2E8/0x2EA (and 0x226.. for another filter). That RAM is not initialised in the image and no writer was found, so the filter time constants are [U].
- Sample values: see `poly_tables.txt`.

Cooling-margin index [C from listing 0x8c8a0-0x8c98a]:
- Normal mode (bit 7 clear): target1 = 0.40 (constant table `0xA4472`), target2 = 0.525 (constant table `0xA446A`). If these are 150 degC/pu they are 60 degC and 78.75 degC. [I units]
- Special mode (bit 7 set): target1 = 0.01 + 5.66 x filtered_loss1 + 0.75 x Tsel_temp; target2 = 0.01 + 67.9 x filtered_loss2 + 0.75 x Tsel_temp. [C factors]
- index1 `0x19E70` = 0.004 x (target1 - 0.75 x selected temperature `0x19E4C`) / filtered_loss1, clamped to 0.02264 .. 0.06989.
- index2 `0x19E7E` = 0.004 x (target2 - 0.75 x selected temperature) / filtered_loss2, clamped to 0.2715 .. 0.7370.
- Small index = large flow. So flow rises when the estimated losses are large, and when the temperature is close to (or above) the target. When cold or lightly loaded the index saturates at the top and flow is at the table minimum. See `margin_tables.txt`.

Flow lookup tables (linear interpolation, helper `FUN_0009993c`) [C values]:

| index1 | 0xA40D0 -> secondary | 0xA4100 -> main |
|---|---|---|
| 0.02264 | 0.30 pu = 9.0 LPM | 0.30 = 9.0 LPM |
| 0.02450 | 0.12 = 3.6 | 0.12 = 3.6 |
| 0.02680 | 0.06 = 1.8 | 0.062 = 1.86 |
| 0.03380 | 0.04 = 1.2 | 0.028 = 0.84 |
| 0.05530 | 0.02 = 0.6 | 0.010 = 0.30 |
| 0.06989 | 0.02 = 0.6 | 0.006 = 0.18 |

| index2 | 0xA40B8 -> secondary | 0xA40E8 -> main |
|---|---|---|
| 0.2715 | 9.0 LPM | 9.0 LPM |
| 0.2885 | 3.6 | 3.6 |
| 0.3253 | 2.4 | 1.44 |
| 0.7029 | 1.2 | 0.42 |
| 0.7244 | 0.66 | 0.18 |
| 0.7370 | 0.48 | 0.12 |

- In special mode (bit 7), the main contributor from `0xA4100` is raised to at least 0.18 pu = 5.4 LPM. [C]

Current-based contributor [C table, I that input is RMS current]:
- Tables `0xA42E2` (torque >= 0) and `0xA42EE` (torque < 0) are identical: 0.02 pu = 0.6 LPM up to 0.05556, rising to 0.30 pu = 9.0 LPM at 0.36389.
- Input `0x19E4A` = `0x3FBC6` x 0.7071. If `0x3FBC6` is peak current per unit (base 1800 A), the breakpoints are 100 A and 655 A RMS.
- Values (655 A version): 0-100 A: 0.6 LPM; 200 A: 2.1; 300 A: 3.6; 400 A: 5.1; 500 A: 6.7; >=655 A: 9.0.
- Falling values are held: a lower lookup result is only accepted after it has stayed lower for 100 passes (counter `0x19E00`). Rising values are taken at once. [C]
- If bit 8 were set this contributor would be 0, but bit 8 is always 0 (see above).

Temperature-based contributor [C table]:
- `0xA447A`: selected temperature 0.53333 -> 0.02 pu (0.6 LPM), 0.80 -> 0.30 pu (9.0 LPM). At 150 degC/pu that is 80 degC -> 0.6 LPM and 120 degC -> 9.0 LPM. [I units] Added to the secondary `0x3FFCA` only.

Allowed-flow ramp [C structure, I interpretation]:
- `0x19E62`/`0x19E64` are ramp values (helper `FUN_0000b9e8`) and each lookup output is limited to MIN(ramp, lookup). So the ramp caps the lookup contributors.
- Ramp target is 1.0 pu (no limit) when the selected temperature is above the temperature request `0x3FFC8`; otherwise 0.12 pu = 3.6 LPM in normal mode, or 0 when bit 8 (never).
- Hysteresis: the "above" state sets `0x19EAC` bit 0 and clears only when temperature + 2 degC (0.01333 pu) < request.
- Step per pass: normal 0.12 pu (3.6 LPM) both ways; bit 8 path up 0, down 0.06 pu; bit 7 path 0.18 pu; when above request, up step 1.0 (immediate) and down step 0.18.

Combination [C]:
- Secondary `0x3FFCA` = MAX(0.6 LPM, lookup 0xA40D0, lookup 0xA40B8, current table, temperature table), then enable gate, then cap 18 LPM.
- Main `0x3FFCC` = MAX(0.6 LPM, lookup 0xA4100, lookup 0xA40E8, `0x19E8E`), then enable gate, then cap 0.18 pu = 5.4 LPM.
- So in this build the demand handed to the pump is at most 5.4 LPM from CPU1. The 9.0 LPM ceiling on CPU2 is only reachable if something raises the floor (mode 6 reaches 5.4). Whether 9.0 LPM is ever commanded in normal driving in this build is [U].

Temperature request words [C code, I meaning]:
- `0x3FFC8`: if bit 7 or 8: selected temperature + 0.10 pu (15 degC). Else if enable flag clear: 0.46667 (70 degC). Else if `0x19EAC` bit 1: 0.12 (18 degC). Else computed from margins against 140 degC and 70 degC references, with limits.
- `0x3FFC6`: from targets and filtered losses, clamped.
- Both are sent on CAN 0x5D7. [C]

## 4. Faults and limp behaviour
- [C] Pump fault monitor `FUN_00086c37` logs events 0x95 (pump fault) and 0x99 (0x32 fault bits) and does not write the command `0x11698`.
- [C] On the pump fault path it writes `0x116A8` = 0x0609D495 = 0.377 pu. `0x116A8` is initialised to 1.0 and is read as one of several MIN limits in `FUN_000993c8`. That function looks like a torque/limit calculation, so a pump fault may reduce a drive limit rather than change pump flow. [I]
- [C] Flow plausibility `FUN_000a277d`: when the command is > 0, oil >= 8 degC and flow feedback is valid, it integrates (0.6 LPM - measured flow); if the integral passes 0.009 for 250 counts it sets `0x12941` bit 3. It only feeds monitoring.
- [C] Measured flow fed to CPU1 (`0x1169A`): 0 if feedback invalid; 0 if `0x12941` bit 2; 0.9 LPM if bit 4 clear. CPU1 uses it in the thermal model (`FUN_0008c0cd`), not as a direct command override. [I]
- [C] Invalid oil temperature is replaced by 100 degC in the demand map.
- [C] `FUN_000a3baa` compares measured flow with the command and sets a status bit (`FUN_000b62ff(5)`) after 50 passes; no write to the command.
- Overall: no path was found that forces the pump to maximum or stops it on a pump fault. The command chain keeps its floors. [I] absence, not proof.
- Over-temperature: the demand rises with temperature through the margin index and the 80-120 degC table, up to the caps. [C structure]

## 5. Variants
- [C] Polynomials P1-P3, flow tables `0xA40B8`-`0xA4116` and temperature/speed constant tables are byte-identical in PMR 30-91-2, 30-92-2 (x2), 32-67-2 M3 and 32-67-2 MY.
- [C] Current table differs: PMR 30-92-2 (13091 and 13092) reaches 9.0 LPM at 0.48889 instead of 0.36389, i.e. 880 A instead of 655 A if the input is RMS current. 30-91-2, 32-67-2 M3 and MY use 0.36389. (Both copies of each table change.)
- [C, earlier notes] Newer 52/53/54-xx C28x DIRs and Arm PMR_73 add a speed curve (0 -> 1.59 -> 3.6 LPM, [I] about 4000/9313/10000 rpm) and a speed x load polynomial giving 1.2-9.0 LPM with slew up 0.12 / down 0.03 LPM per tick. Same LIN command chain otherwise.

## 6. Useful for an open-source M3DU controller (observed OEM behaviour)
- Keep a minimum of about 0.9 LPM whenever the pump link is running, and add a periodic prime pulse of 3.0 LPM (100 ticks every 6000 ticks). [C]
- Normal demand is computed from estimated heat (speed, torque, current, temperature) against a temperature target, not from a single speed curve. More heat or higher temperature gives more flow; cold and light load give the minimum. [C structure / I meaning]
- Current alone raises flow from 0.6 LPM above ~100 A to 9 LPM at ~655 A (880 A on 30-92), with a 100-pass hold before reducing. [C table / I units]
- CPU1 caps the main demand at 5.4 LPM; CPU2 caps the command at 9.0 LPM and slews +/-0.45 LPM per tick. [C]
- The open-source controller commanding full flow (byte 255) above 45 degC asks for more than the OEM does in this build. [I, from earlier comparison]

## 7. Still undetermined
- Absolute tick period of the CPU1 demand functions and CPU2 chain (so prime timing in seconds is [U]).
- Filter coefficients (RAM 0x2E6.. etc.) and so the filtering time constants.
- Meaning of flag bit 7 source (2-bit field from CAN 0x241) and of CPU1 enable `0x1A5BA` bit 0.
- Physical identity of several inputs (`0x3FBB4`, `0x3FBC8`, `0x3FBD0`) and exact units of the loss estimates.
- Purpose of modes 5 and 6.
- Behaviour at sleep / LIN-off.
- Whether pump faults change flow at all (no path found).

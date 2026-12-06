# Tesla Model 3 Drive Unit – Reverse-Engineering Findings (2026-12-06)

**Date:** Sunday 6 December 2026 (Europe/Dublin)
**Prepared by:** Ian (analysis agent), for Damien Maguire
**Scope:** Reverse-engineering of owned Tesla Model 3 drive-unit firmware to support the open-source BMW EV conversion; evidence-labelled.

> Read-only analysis of plaintext firmware images from owned hardware. This document contains **findings only**: no immobiliser / pairing / seed-key material, no unlock or signature-bypass material, and no decryption of protected data. Nothing here has been flashed to, or transmitted on, any vehicle. Where a section lists "recommendations" they are suggestions for Damien to review – **none has been applied to any repository.**

---

## Methodology & evidence labels

Analysis was done by disassembling the plaintext C28x (TI F28377D class) drive-inverter images and the newer Arm images in Ghidra, then tracing loads to their consumers, cross-checking between images, and (for the oil pump) comparing against the open-source board firmware.

| Label | Meaning |
|-------|---------|
| **[C]** | Confirmed – read directly from code, a data table, or register values (a load *and* its consumer where applicable). |
| **[I]** | Inferred – supported by evidence but a link is missing (for example a unit, a clock frequency, or a field meaning). |
| **[H]** | Hypothesis – plausible, not proven; or literature only. |
| **[M]** | Simulation / model result. *(No [M] results are used in this document.)* |
| **[L]** | Generic literature / patent-level knowledge. *(No [L] results are used in this document.)* |

Several labels are compound, e.g. "[C] load / [I] meaning" = the value and where it is used are confirmed, but what it physically represents is inferred. Labels are copied from the working notes and have not been upgraded.

Naming: **DIR** = rear drive-inverter image (C28x, runs on CPU2 of the F28377D). **PMR** = the companion vehicle-side image (C28x CPU1 in older builds; Arm Cortex-R5F in the newest builds).

---

## Corrections & withdrawals (read this first)

Several early readings were wrong and are withdrawn. The corrected values are in the sections below.

| Earlier claim | Status | Why |
|---------------|--------|-----|
| Ld = 0.314 mH, Lq = 1.57 mH, λ = 0.073 Wb, pole-pairs int @0x12E0C, resolver pp = 4 @0x12E0E | **WITHDRAWN [C]** | They came from reading a **compressed** calibration block as if it were raw. See §1.1. |
| Gear ratio float 9.04105 | **WITHDRAWN [C]** | It was a false float from reading unswapped bytes; after correct byte order it is not there. The 9.0 values near 0x15B70 are breakpoints of a 2-point ramp, not a gear ratio. |
| IPC word 0x3FFC0 is the shaper's "primary torque demand" input | **DOWNGRADED to [H]** | Its only consumers are a compare/status block and a signal packer. The shaper's actual input is a different word (§2.3). |
| A PMR function (FUN_93a22) is CAN TX-PDU registration | **CORRECTED [C]** | It is GPIO pin-mux configuration. TX IDs/DLCs live in descriptor tables (§5). |
| "CAN TX IDs are not in a table" | **CORRECTED [C]** | They are, as 4-word {function, ID, DLC} descriptor records. |
| "15.3 LPM hard maximum" oil-pump flow | **CORRECTED [C]** | 15.3 LPM is just the byte range (255 × 0.06). The effective ceiling is 9.0 LPM. |
| LIN diagnostic frames 0x3C/0x3D absent from DIR images | **CORRECTED [C]** | An early scan filter missed them; they are in every image, identical. |
| A `MOVB XAR0,#0x6A` in one function = LIN PID write | **DOWNGRADED** | The 0x6A is a struct field offset, not proof of a LIN PID. |
| Earlier 2–3 ms LIN tick estimate | **WITHDRAWN** | Replaced by ~20 ms per frame / ~100 ms cycle ([I], §3.3). |

---

## 1. Motor & FOC parameters (DIR image)

Image family examined for the rear unit: **M3 Single, PM228, 600 A, 367 Nm** (nameplate from the image's own label **[C]**). The Model Y single-motor image was used as a cross-check.

### 1.1 Compressed-calibration correction (honest account) [C]

The motor/control calibration island is **LZSS-compressed** and is expanded into RAM at start-up by the standard TI copy table. The correct copy table is at **0xB6E0E** (header: record size 6, 7 records; each record is {load address, run address, size}):

| Record | Type | Load → Run | Length | Contents |
|--------|------|------------|--------|----------|
| 0 | RAW | 0x80800 → 0x8000 | 0xE02 words | CLA program image |
| 1 | LZSS | 0xB86E0 → 0x12C62 | 0x40D6 words | **motor/control calibration island** |
| 2–6 | LZSS | to RAM code areas (0x9300, 0xA48A, 0xAF88, 0x122, 0x9200) | – | RAM-resident code |

Proof [C]: the handler word is 1 at every load, and the LZSS stream for record 1 ends exactly one word before the next record's load address.

The earlier analysis read this island as raw data. **Every value taken from RAM addresses 0x12Cxx–0x16Dxx in the earlier passes was therefore a misread of the compressed stream** (the "0x0010" words were LZSS control words). What 0x12D80… really holds is a table of first-order low-pass-filter coefficients {b, b, a} (b = (1−a)/2), and 0x12E00… is the same table in IQ28. The numbers 0.000314, etc. are **filter coefficients, not inductances**. The corrected analysis project materialises the copy table properly. Flash code from the older import is fine; only RAM *initial values* were affected.

### 1.2 Results after correction

| Parameter | Value | Label | Evidence (load → consumer) |
|-----------|-------|-------|----------------------------|
| Pole pairs | **3** | **[C]** | Float 3.0 @GS 0x15240 loaded @0xA23C8 (FUN_000A2369) with the 1.5 (=3/2) dq-power factor, and @0x845DA (FUN_0008422E). Electrical-speed constant 0.31416·rpm (= 2π·3/60, 0x3EA0D97C) @0x84260. Same in MY image (shifted to 0x15206). |
| Stator resistance Rs @25 °C | **5.302 mΩ** (float 0.005302 @0x15242) | **[C]** | Loaded @0x84252 (FUN_0008422E). Used as R = 0.005302·(1 + 0.003929·(T−25)); T from an IQ word @0x117D2 scaled ×200 (°C). Copper tempco ≈ 0.00393/°C. |
| Old Rs 4.7748 mΩ | ≈ same Rs at ~0 °C (5.302·(1−0.00393·25) ≈ 4.78) | **[I]** | Explains the earlier value as a cold-temperature figure. |
| Flux – nominal / clamp | **0.13 Wb** (IQ28 0x02147AE1 @0x15244) | **[C]** load / **[I]** meaning | FUN_0000A075: if rpm (0x11A3A) ≤ 2000 return 0.13; otherwise a back-EMF flux estimate (V·s/rad) clamped to [0, 0.13]. So 0.13 Wb = assumed low-speed flux and the upper clamp of the estimator. Same in MY. |
| Flux-dependent tables | 31 points, grid x = 0.01…0.16 step 0.005; **60 °C table @0x14E5A: 0.3610 → 0.5501; 150 °C table @0x14E1C: 0.3196 → 0.5182** | **[C]** structure / **[H]** physical units | Indexed by (x−0.01)·200 in FUN_0000AF3D; blended with weight w = T/90 − 2/3 in FUN_000A2369 (lower when hot, consistent with magnet tempco ≈ −0.064 %/°C). Tables are byte-identical M3 vs MY **[C]**. |
| PM-only flux as a single scalar | not present as such | **[I]** | Use 0.13 Wb as a starting value. |
| Field weakening / MTPA | flux-indexed, voltage-limited FW (not rpm-indexed) | **[I]** | A separate 2-D Id/Iq MTPA map with a proven consumer was **not isolated** (open). |
| PWM – nominal | **9.5 kHz** (9500.27 Hz, TBPRD 5263 / 0x148F) | **[C]** | Init constant 0x46147124 @0xB1B42 → 0x12122; phase PWM = EPWM5/6/7, up-down count (FUN_000A481F, TBCTL 0xC006/0xC036); TBPRD = 5×10⁷ / f_req (FUN_00009ABA). |
| PWM – runtime range | **5.0–18.0 kHz**, 100 Hz per step (ratio clamped 0.5263…1.8947) | **[C]** | FUN_00009DC1; 17 000 Hz threshold. |
| Current-loop rate | **19.0 kHz** (2 × f_pwm; 19000.5 Hz) | **[C]** | 0x46947124 and 1/19000 (0x385CBF08). |
| TBCLK | 100 MHz | **[C]** (5×10⁷ design constant) / **[I]** (SYSCLK = 200 MHz) | EPWMCLK = SYSCLK/2. |
| Dead-time | 100 TBCLK ≈ **1.0 µs** | **[I]** | DBRED/DBFED = 0x64. |
| Duty clamp | 0.02853 … 0.9715 (≈ 3 µs minimum pulse) | **[I]** | 0x12124 / 0x12126 init values. |
| Resolver excitation | EPWM2: 10 kHz, 50 % square | **[I]** | Up-count, TBPRD 9999. |
| ADC sampling trigger | EPWM3: 80 kHz | **[I]** | Up-count, TBPRD 1249. |
| Speed limit | **21 197.67** normal / **4000** limp (bit1 of 0x11598) / temperature-derated 26.10·(T−60) floored at 4000 | **[C]** load / **[H]** unit | FUN_0008422E @0x8452B, compared against 0x11A38 → flag bit 2 of 0x11A1E. The unit of 0x11A38 is not proven (its neighbour 0x11A3A is rpm), so "21 198 rpm" is a hypothesis; not a clean "max rpm" calibration. |

### 1.3 Not proven – needs bench measurement

| Item | Status |
|------|--------|
| **Ld / Lq** | **Not proven.** No genuine inductance scalars found after correction. Candidates only: 0.00262 @0x15248 (×3.6 in FUN_000986EE) **[H]**; a clamp [1e-5, 1e-3] @0x1524A/C on a computed ratio in FUN_0008422E, plausibly an on-line inductance-estimate clamp 10 µH–1 mH **[H]**. **Measure Ld/Lq on the bench; do not use 0.314 / 1.57 mH.** |
| **Resolver pole pairs / offset (syncofs) / direction** | **Not proven.** The old pp = 4 was a misread. No offset or direction scalar tied to the angle math was found. Needs bench measurement. |
| **Gear ratio** | **Withdrawn / not recovered as a code-referenced constant** (see corrections). Use the vehicle ratio of ~9:1 (public DBC commentary also says "9/1 gearing") – external, **[H]**. Needs measurement. |
| MTPA map | Not isolated (open). |

### 1.4 M3 vs MY image [C]
In the MY image the calibration island is shifted by −0x3A words and it has its own copy table (at 0xBD30C). Matching values: pole pairs 3, Rs 5.302 mΩ, flux 0.13 Wb, 0.00262, the 1e-5/1e-3 clamp, 4200, 1256637; flux tables byte-identical.

### 1.5 Suggested starting values for M3DU (proposals, not applied)
pole_pairs **3**; Rs **5.3 mΩ @25 °C** with copper tempco; flux **0.13 Wb** to start; switching frequency **9.5 kHz** (OEM varies it 5–18 kHz); current loop **19 kHz**; dead-time ~1 µs **[I]**; **measure Ld/Lq**; gear ~9:1 from vehicle data.

---

## 2. Torque shaper (DIR, CPU2)

### 2.1 Rate limiter FUN_000997f0 [C]
Called from FUN_0008264c (@0x829CC, a large FPU "drivability" function, itself reached from the shaper task FUN_00091df8). Classic slew idiom: clamp the delta to ±limit, then add to the previous state:

```
NEGF32 R3, limit
MAXF32 delta, -limit
MINF32 delta, +limit
ADDF32 state, delta, state_prev
```

A mode flag (value 3) selects the limit set:

| Mode | Limit A | Limit B | Label |
|------|---------|---------|-------|
| Normal (mode ≠ 3) | **±1000** | **±1500** | **[C]** immediates (0x447A…, 0x44BB8000) |
| Fast (mode == 3) | **±10000** | **±15000** | **[C]** immediates (0x461C4000, 0x466A6000) |

Also in the function **[C]**: a second branch scales the input by ~1.4 (0x3FB33333) before the same clamp; later it multiplies by **4.0 or 5.0** (candidate drive/regen asymmetry **[I]**), then by **0.02** (0x3CA3D70A) into an accumulating state clamped with MAXF32/MINF32 against pointer-fed bounds; default blend weight **0.4** when mode ≠ 3.

**Units: [I]** best fit is **Nm/s**; the alternative "Nm per tick" is **[H]** (weaker, since 0.02 is used as an explicit multiplier). The scale of the value being clamped was not proven to be Nm.

### 2.2 Update rate: 50 Hz / 20 ms, dt = 0.02 s – [I, strong]
- The shaper task FUN_00091df8 has no static caller. It is referenced only by a 22-bit pointer at RAM 0x15948, which is slot **+8** of component struct **0x15940**; that struct is one of **80 "component" structs** listed in a flash pointer table at 0xB7886 **[C]**.
- Five group dispatchers walk that table and each call one slot per component. The **10 ms group dispatcher FUN_a4ed1** toggles bit 0 of word 0x127F8 on each call and runs slot +8 on one phase and slot +6 on the other. So slot +8 (the shaper) runs on **every other call = 20 ms = 50 Hz** **[C structure]**.
- Group nominal constants of **200 k / 2 M / 20 M / 200 M** ticks of CPU Timer0 (free-running 32-bit, PRD = 0xFFFFFFFF, no prescale) are exactly **1 / 10 / 100 / 1000 ms at 200 MHz** (at 100 MHz they would be 2/20/200/2000 ms, which are not round) **[C]** register values / **[I]** absolute Hz.
- Three independent coincidences agree: the 1:10:100:1000 dispatcher ratio, the ×2 phase alternation, and the shaper's own ×0.02 step.
- **Not upgraded to [C]** because two links are missing: (i) the hardware/ISR event that actually invokes the group dispatchers was not found (likely via the generic ISR wrapper and a vector-indexed handler table, not unwound); (ii) SYSCLK = 200 MHz is inferred, not read from PLL registers.

### 2.3 Shaper input – correction [C] / [H]
- The shaper's input word is **0x10DD4**, written by the torque-request mode/state machine **FUN_000882e3**; FUN_00091df8 passes it as the first word of the argument block to FUN_0008264c → FUN_000997f0 **[C]**.
- FUN_000882e3's demand sources are: constant 0 (idle), word 0x1139A (an interpolated limit/lookup output of FUN_000a46c3), word 0x10E0E (output of a clamped PI-style regulator FUN_0009bd3a, error = 0x10E4A − 0x11106), and a gain-scaled path (0x10E40 × 0x1139A) **[C]** code reads / **[I]** roles.
- **Correction:** IPC word **0x3FFC0** (RAM mirror 0x116DC) was earlier called the "primary torque demand". Its mirror has only two consumers – FUN_0008a192 (interpolation/compare that sets status bits in 0x117EC) and FUN_0009afc8 (packs six IPC-mirrored values into 8-bit scaled fields in a CAN-style byte buffer). So 0x3FFC0 is a monitored/reported quantity; **"primary demand" is downgraded to [H].**
- Other IPC torque-related facts **[C]**: the vehicle-side (PMR) publisher clamps torque to **[−40.0, +250.0]** before encoding (axle-Nm class); fixed-point full-scale is 150 Nm ≡ 2²⁸ on the 0x3FFC0 family and 200 Nm ≡ 2²⁸ on the 0x3FFB0 family; the 0x3FFB0/0x3FFE4 words feed a limit map and a torque-plausibility check (range −40…+250 Nm against a ×150 copy).
- **Open item:** the real PMR → DIR demand path into FUN_000882e3 is not closed.

### 2.4 Speed-scheduled damping stage FUN_0000ac83 [C]/[I]
Called from FUN_0000b291. Clamps a signal to **[5000, 20000]** (0x459C4000 / 0x469C4000, an rpm-band-shaped window) and evaluates piecewise helpers at breakpoints **200, 100, 50, 10, 5** (0x4348, 0x42C8, 0x4248, 0x4120, 0x40A0) **[C]**. **[I]** it is a speed-scheduled gain/damping table (anti-jerk style, more damping at low speed); the stored gain vectors behind the call were not fully read out.

### 2.5 Related items
| Evidence | Label |
|----------|-------|
| FUN_000901f0 compares against 1.79 and uses −0.8 / −0.15 with MAXF32 | **[C]** immediates / **[H]** anti-jerk meaning |
| PMR flash calibration island ~0x9B96C holds 50, 10000, 10, 150, 10000, 20, 0.5, 0.3, 1500 … 17400; the same 10000 and 1500 appear as DIR immediates | **[C]** data present / **[I]** shared calibration intent |
| Soft factors 0.01 (0x3C23D70A) inside FUN_0008264c; soft-shape 0.01 / 0.2 / ±0.002 on the PMR side | **[C]** math / **[H]** role (not proven as lash fill or slew) |
| Dedicated lash / backlash take-up table, zero-cross hold, explicit creep-torque constant | **not found** ([C] absence) |

### 2.6 Suggested ideas for ZombieVerter / M3DU (proposals, not applied)
- Dual-mode slew: `T_cmd = T_cmd + sat(T_req − T_cmd, ±slew·dt)` with normal ±1500 (and/or ±1000) and fast ±10000 (and/or ±15000), run at ~50 Hz (dt = 0.02 s) – valid only if the Nm/s interpretation holds **[I]**; confirm on the road.
- Expose drive-vs-regen and normal-vs-fast slews separately.
- Speed-scheduled damping with breakpoints near 5 / 10 / 50 / 100 / 200.
- Treat lash/creep as design choices, since no OEM block was found.

---

## 3. Oil-pump LIN protocol

### 3.1 Protocol [C]
The OEM firmware runs a **bit-banged SCI-A LIN master, 19200 baud 8N1** (LIN peripheral clock 50 MHz). The checksum routine (FUN_000b3406) tests bit 1 of each frame descriptor's type word: clear → classic checksum, set → enhanced (seeded with the PID). All five pump frame descriptors have bit 1 set, so **every OEM pump frame, command included, uses the enhanced checksum [C]**.

| Frame ID | Protected ID | Direction | Length | Role |
|----------|--------------|-----------|--------|------|
| **0x0A** | **0xCA** | TX (master publishes) | 8 | **pump command** |
| 0x2A | 0x6A | RX | 8 | pump status / temperatures |
| 0x30 | 0xF0 | RX | 8 | pump telemetry |
| 0x31 | 0xB1 | RX | 8 | pump telemetry |
| 0x32 | 0x32 | RX | 8 | pump fault/status bit-field |
| 0x3C / 0x3D | 0x3C / 0x7D | LIN diagnostic master-request / slave-response | 8 | present in all images, identical (payloads only described structurally; not decoded) |

**Command frame (0x0A), 8 data bytes [C]:** `data[0]` = oil temperature °C + 40 (0xFF = SNA / invalid); `data[1]` = flow request, **0.06 LPM per bit** (1.0 pu = 30 LPM; byte = pu × 500, rounded, clamped 0…255); `data[2..7]` = 0. The OEM puts 8 data bytes + checksum on the wire (descriptor length 8). `data[0]` is temperature+40 on the normal path and 0xFF only on the invalid-source branch.

**Pump → master field layout** (from the parser decode; scalings **[C]**, physical meanings **[I]**): 0x2A – d0 state/flag bits, d1 ×0.002 pu (flow actual **[I]**), d2/d6/d7 pressure-like (×2 kPa), d3 and d5 = temperature + 40, d4 ×0.004 pu; 0x30 – d0 ×0.1 V, d4|d5<<8 = rpm (raw), d7 bits 0–3 status flags; 0x31 – extra temperatures / scaled channels; 0x32 – fault/status bit-field (bytes 0–3 at least).

### 3.2 Command chain limits [C]
- Floor **0.9 LPM** (0.03 pu, byte 15).
- **Prime pulse:** a counter runs to **6000** ticks; then **3.0 LPM** (0.1 pu) is forced for **100** ticks, and repeats ([I] 10 s every 10 min if the task is 100 ms).
- Mode 5 floor **3.6 LPM**; mode 6 floor **5.4 LPM**.
- Final slew **±0.45 LPM per tick** (0.015 pu).
- **Effective ceiling 0.3 pu = 9.0 LPM (byte 150)**, on both C28x and Arm. The byte value 255 (15.3 LPM) is only the field range. (Correction – see top.)
- A "pump-not-ready" gate (pump status bit 1 set) holds the command with a small retry counter (limit 2).
- Normal-demand cap seen on the CPU1 side: 5.4 LPM (byte 90) **[C]** (figure carried from the earlier decode; not re-derived in the oil-pump comparison).

### 3.3 Schedules [C], tick period [I]
- **Run schedule ("B"):** 0x0A → 0x2A → 0x32 → 0x30 → 0x31, 2 ticks each, 10 ticks per cycle.
- **Diagnostic schedule:** 0x3C → 0x3D, 2 ticks each. A **null/silent** schedule (empty slot list) also exists ([C] structure / [I] meaning "LIN off").
- A 3-slot startup schedule ("A": 0x0A/0x2A/0x32 = 2/2/6 ticks) exists **only in older M3/MY VDC C28x builds**; it is absent from the newer "Unit" family and from the Arm images.
- **[I]** On the Arm the LIN walker runs at 10 ms → **~20 ms per frame, ~100 ms per cycle** (inferred from the scheduler's nominal periods, not a timer-register read).

### 3.4 Scan across the whole package – "same command, different address?" [C]
Damien's hypothesis that newer drive units use the same oil-pump commands with a different address was tested and is **not supported** by anything in the package:
- **290 C28x DIR/DIF images** (250 rear, 40 front) and **8 newest Arm `PMR_73-238/239-0` images** (Bayberry / GoldenSnitch, Unit AWD, ± E41) all contain the same frame table: IDs 0x0A, 0x2A, 0x30, 0x31, 0x32 (PIDs 0xCA, 0x6A, 0xF0, 0xB1, 0x32). No alternate ID set exists anywhere.
- The TX handler has the same skeleton and the same scaling constants in all 290 C28x images (0x1F4000 = ×500 flow byte; 0x96000 with a 0x51<<11 offset = temperature byte +40 °C; clamp 0xFFFFF). Differences are relocated addresses, stack-frame sizes, and internal signal-table index arguments (not LIN IDs, **[I]**).
- Table row order differs between generations (older VDC builds vs the "Unit" family and Arm) – ordering only, not addresses.
- Not scanned/no LIN table found: 5 C28x CPU1 (PMR) images, 10 PM_PCBA gate-driver images, 24 `PM_*` Arm VCRIGHT images (pattern scan only, **[I]** for the Arm ones).
- **Caveat [I]:** a different pump, or pump-vendor-side behaviour (the pump's own response, LIN version/checksum or hardware), would not show up in the drive-unit image.

### 3.5 Newest Arm image (PMR_73) – what is new [C]
- **Plaintext check [C]:** no 1 KB block in any code or data segment exceeds 7.8 bits/byte of entropy (encrypted data would be ~7.98) and the code disassembles into coherent functions. The only opaque item is the 64-byte signature trailer, which was left alone.
- **Same** frame table, 8-byte command layout and scaling, floor, prime pulse, mode floors, ±0.45 LPM/tick slew, 9.0 LPM ceiling, run schedule and diagnostic schedule. No new frames, payload bytes, modes or address.
- **New = how much flow is requested (upstream of the LIN bytes):**
  1. **Speed-dependent flow curve** – 3-point table, breakpoints 0.18871 / 0.43932 / 0.47175 pu → 0 / 0.0531 / 0.12 pu = **0 → 1.59 → 3.6 LPM** **[C]** table; **[I]** axis (if X is motor speed per-unit on a 21 197.7 rpm base, breakpoints ≈ **4000 / 9313 / 10000 rpm**).
  2. **Speed × load polynomial** – coefficients **[C]**, physical meaning **[H]**: with N = X × 21197.7 (rpm **[I]**) and T = second input × 800 (torque Nm or current A **[H]**), used only when both are positive:
     `value = −1.6053 + 1.50881e-4·N + 0.0246797·T − 1.03405e-7·N·T − 1.95046e-5·T²`, clamped to 2…15 and divided by 50 → 0.04–0.30 pu = **1.2–9.0 LPM**; then an asymmetric slew **up 0.004 / down 0.001 pu per tick (0.12 / 0.03 LPM per tick)**, bounded 0…0.3 pu. **[H]** it looks like a motor loss/heat estimate (flow scales with heat).
  3. These steps, plus the prime/floor/mode-floor/slew/cap steps, are byte-identical across all 8 Arm images.
- The polynomial coefficients are present in **all 67 C28x DIR images of the 52-/53-/54-xx part-number families** and in **none of the 23–33-xx families** (which includes the 32-67-2 unit). The 3-point speed table appears verbatim in 15 C28x DIRs. So this is a **newer motor-family thermal model, not an Arm-only change**.
- On the Arm the demand model and LIN command chain sit in one function on one core (no CPU1→CPU2 IPC hop).
- RX parsers for 0x2A/0x30/0x31/0x32 use the same scalings and SNA defaults as the C28x versions (constants matched **[C]**; field-by-field equivalence **[I]** for 0x30/0x31).

### 3.6 Conclusion
**[C] for the code facts / [H] for the interpretation:** newer drive units demand *more flow* (extra speed curve and speed×load polynomial) – they do **not** use a different LIN command, payload layout, or address.

---

## 4. Oil-pump code diagnosis – open-source board firmware vs OEM

**Code examined:** `davefiddes/stm32-sine`, default branch **`M3_DU`** (HEAD d83491c, 2026-03-28) **[C]**. Universal-Inverter `M3_DU` has byte-identical oil-pump files; its `BMW_PHEV` branch has the same LIN frame code plus a new `pumpmode` switch. Per the commit notes, every version was tested only against an "oil pump simulator", never recorded against a real pump **[C]**.

The LIN code has gone through three generations (OI-forum users may be running any of them):

| Gen | Commits / dates | Sends |
|-----|-----------------|-------|
| G1 | 1433679 (2025-08-24) → 5c0b77c (2025-08-31) | 2 data bytes `{0x11, pumpspeed}` every 20 ms; reads 0x2A and 0x30 once per 320 ms each; `pumpspeed` default **255** |
| G2 | 41dce84 (2025-09-12) … 7942961 (2025-12-09) | 2 data bytes `{0xFF, pumpspeed}` every 100 ms; 0x2A/0x30 read each cycle; `pumpspeed` default **255** |
| G3 (current) | 1265eca (2025-12-12) + ffa7e57 (2026-03-27) | 2 data bytes `{0xFF, tempControllerSpeed}`; speed ramps to **255** at oil ≥ `tmpoilhigh` (default 45 °C) |

### 4.1 Checksum and framing are correct [C]
`LinBus::Request` builds sync 0x55, PID = parity(ID) (0x0A → 0xCA ✔) and the checksum seeded with the PID – i.e. **enhanced**, matching the OEM. The receive-side validation uses the same enhanced checksum, and the pump's replies pass it (rpm/temperature decode), so the pump speaks enhanced. A 20 000-random-frame test showed the board's checksum is bit-for-bit the OEM algorithm. PID parity is correct. **Checksum type is not the cause. [C]**
(Low-importance nit **[I]**: the STM32 break is 10 bits vs nominal 13; slaves that answer evidently accept it.)

### 4.2 Symptom 1 – pump at full speed, ignores the speed command
- **[C] Root cause (current M3_DU):** the board commands the maximum itself. `oiltempcontroller.cpp:86-88` returns `MaxPumpSpeed = 255` when oil temperature ≥ `tmpoilhigh` (default 45 °C, `param_prj.h`), and the ramp (`:98`) reaches 255 at that point. A running unit's oil is normally above 45 °C, so the board sends byte 255 = **15.3 LPM – 1.7× the OEM 9.0 LPM ceiling and 2.8× the OEM 5.4 LPM normal cap**. `pumpspeed` only matters below the 25–45 °C window, hence "changing it does nothing". The same happens if the pump returns 0xFF (SNA) for temperature: `teslam3oilpump.cpp:143-144` turns 0xFF into 215 °C → 255. (The pump's physical response to a >max byte is **[I]**.)
- **[C] Builds before 12 Dec 2025 (G1/G2):** the raw `pumpspeed` parameter defaults to **255** (`param_prj.h:81`), so the command is byte 255 permanently out of the box. User-entered values are raw bytes at 0.06 LPM/bit (100 = 6 LPM; 160+ already exceeds the OEM cap), so a wide range of settings can look identical.
- **[H] Secondary – 2-byte command frame vs OEM 8 bytes** (code fact **[C]**: `SpeedRequestLen = 2`, `:46,124`; OEM descriptor length 8). A LIN 2.x slave may treat a frame that ends after 2 data bytes + checksum as truncated and ignore it, leaving the pump in a default/fail-safe (full-flow) state while its replies still work. Needs a real-pump test.
- **[H] `data[0]` always 0xFF** (code fact **[C]**, `:125`; OEM sends temp+40 on the normal path). If the pump uses temperature for viscosity compensation or validity-gates the command on it, SNA could mean "ignore". (A commit note says the original firmware "always" sends 0xFF; that conflicts with the OEM decode, where both paths exist – an OEM bus capture would settle it.)
- **Ruled out [C]:** classic-vs-enhanced checksum; PID parity; hidden enable/mode byte (OEM sends `data[2..7]` = 0); cycle time (the board's 100 ms cycle matches the OEM 10-tick cycle; its 10 ms slot spacing is shorter than OEM ~20 ms but longer than one 8-byte frame, ≈ 6.4 ms – not a likely cause **[I]**).

### 4.3 Symptom 2 – only some feedback decodes [C]
Only **two of the four** pump status frames are requested (0x2A and 0x30; schedule: tick 0 = 0x0A, tick 1 = request 0x2A, tick 2 = request 0x30, ticks 3–9 idle). **0x31 and 0x32 are never requested.** Of the two requested, only five bytes are decoded (0x2A d2, d3; 0x30 d0, d4, d5). That is why rpm and oil temperature (plus voltage/pressure) appear and nothing else does. Never requested: 0x31 and 0x32 (the pump's fault/limp bit-field). Requested but ignored: 0x2A d0 (state bits), **d1 (flow actual – the field that shows whether the pump obeys)**, d4, d5, d6, d7; 0x30 d1, d3, d6, d7 (status flags). Consequence: the user cannot see *why* the pump is at full speed. If it is in a limp state because it rejected the 2-byte command, the 0x32 bit-field would say so **[H]**. Meanings of unread bytes are **[I]**.

### 4.4 Recommendations – **NOT applied; for Damien to review**
1. **Send the OEM-shaped 8-byte frame:** `SpeedRequestLen = 8`; `d[0] = (oil temp valid) ? clamp(tmpoil+40, 0, 0xFE) : 0xFF; d[1] = flowByte; d[2..7] = 0`. (`LinBus::Request` already accepts up to 8 bytes.)
2. **Re-scale to the OEM envelope:** treat `pumpspeed`/`pumpspeedidle` as 0.06 LPM/bit; hard-clamp the byte at **150 (9.0 LPM)**; use a controller ceiling of ~**90 (5.4 LPM)**; OEM-like defaults idle 15 (0.9 LPM floor), run 50–90; move the 45 °C `tmpoilhigh` knee so the ramp does not saturate at ordinary operating temperature.
3. **Guard SNA:** ignore `d3 == 0xFF` in the status parser so it cannot drive the controller to maximum.
4. **Poll all four status frames in the OEM order/spacing:** tick 0 = 0x0A, 2 = 0x2A, 4 = 0x32, 6 = 0x30, 8 = 0x31 (20 ms slots). Decode at least 0x2A d1 (flow actual), 0x32 fault bits and 0x30 d7 flags, and raise `ERR_OILPUMPFAULT` on a 0x32 pump fault.
5. *(Optional, OEM behaviour)* ±0.45 LPM per tick slew and a 3.0 LPM prime pulse – not needed for the reported symptoms.
6. **Do not change the checksum or PID code** – already correct.

**Quickest discriminating bench test (owned pump, on Damien's own bench only – nothing on a car):** change only item 1 (8 bytes, real temperature byte, `pumpspeed` ≤ 90). If the pump now follows the command, the 2-byte/`data[0]` hypotheses are confirmed; if it still pins at maximum, log 0x32 (item 4) to read the pump's own fault flags. A receive-only logic-analyser capture of the OEM master↔pump bus would settle it definitively.

Other observations: `BMW_PHEV`'s `pumpmode` Off sends speed 0, whereas the OEM floor is 0.9 LPM and the OEM never commands 0 – whether the pump stops or fails safe to full at 0 is untested **[H]**.

---

## 5. CAN map & TX IDs

### 5.1 Controllers [C]/[I]
The F2837xD has **two DCAN modules: DCAN-A at 0x48000 and DCAN-B at 0x4A000 [C]**. The bit-timing registers decode to prescaler 25, 16 TQ per bit (1 + 13 + 2), SJW 2 TQ, 87.5 % sample point, clocked from SYSCLK – giving **500 kbit/s** on both **[I]** (SYSCLK = 200 MHz is inferred because the app image does not set the PLL). All IDs are standard 11-bit.

### 5.2 RX anchors on the vehicle-side image [C]
**0x108 (DIR_torque)** and **0x257 (DIspeed)** are present in the vehicle-side image's DCAN-B receive acceptance filter [C] (IDs confirmed; payload math not decoded here). **[I] direction caveat:** IDs 0x108/0x118/0x119/0x256/0x257/0x054/0x745 also appear in the DIR descriptor table (whose callbacks are pack functions) – so treat 0x108/0x257 as "DIR-produced and PMR-consumed" until the CPU2→CPU1 CAN queue is walked. Other receive-filter entries (many named from the public DBC) exist but are not enumerated here.

### 5.3 TX path [C]
The generic CAN write function **FUN_0009b7a8** (PMR) is called as (AL = mailbox/handle, AH = CAN ID, XAR4 = data pointer, XAR5 = DLC). It calls the router **FUN_94989**, which calls **FUN_9bb19**: it writes **ID<<18 into IFxARB** with MsgVal|Dir (OR 0xA000), the DLC into IFxMCTL and four data words into IFxDATA. Callers obtain ID and DLC from **descriptor tables of 4-word records {pack/callback function (22-bit pointer, 2 words), CAN ID, DLC}**; several records may share one ID (multiplexed frames / one callback per signal group). (Correction: a PMR function previously thought to register TX PDUs is GPIO pin-mux configuration.)

### 5.4 Confirmed TX IDs (from firmware descriptor tables) [C]

| ID | DLC | Notes | Layout label |
|----|-----|-------|--------------|
| **0x395** (oilPump) | 8 | pack FUN_99e82 | **[C]** – 10 signals, bit positions identical to the public DBC (state at bit 0 length 3, TQF at bit 3 length 1, lead-angle at bit 4 length 4, 8-bit fields at bits 8…56) |
| **0x266** | 8 | pack FUN_9d701 | **[C]** – 11-bit field at bit 0 (RearPower), 8-bit fields, 9-bit field (RearPowerLimit); identical to DBC |
| **0x5D5** | **3** | pack FUN_a0e13 (3 byte-inserts) | ID, DLC **[C]**; layout partial **[C]** (3 signals: ph1/ph2/ph3); remainder **[I]** |
| **0x5D7** (thermal) | **5** | pack FUN_a5399 | ID **[C]**; layout **[I]** |
| **0x1D6** (limits) | **8** | pack fn 0x92309 not recovered in the DIR project | ID **[C]**; layout **[I]** |
| **0x315** | 8 | five descriptors (multiplexed / split groups) | ID **[C]**; per-function layouts not decoded **[I]** |
| **0x1D8** (torque request) | 8 | in the PMR image, sent by CPU1, fn 93f57 | ID/DLC **[C]**; layout **[I]** |

Descriptor-table locations (DIR): 0xB8072…0xB80B6 (18 records), 0xB7C2C…0xB7C40, 0xB7FE2…0xB8016 (0x335 ×13), 0xB8532…0xB853E, 0xB82AC…0xB82E8. PMR: 0xA4482…0xA4492, 0xA45A0…0xA45AC.

### 5.5 The public Model 3 DBC is NOT authoritative for this firmware [C]
Descriptor DLCs that differ from the public DBC (descriptor record vs DBC DLC):

| ID | Firmware descriptor | Public DBC |
|----|---------------------|------------|
| 0x1D6 | 8 | 5 |
| 0x5D7 | 5 | 4 |
| 0x5D5 | 3 | 5 |
| 0x126 | 5 | 7 |
| 0x2B6 | 3 | 2 |
| 0x3B6 | 8 | 4 |
| 0x3FE | 8 | 5 |
| 0x336 | 3 | 4 |

(For 0x5D5 the firmware sends only the three phase temperatures – the DBC appears to be from a different generation. Direction of the entries other than the confirmed TX IDs above was not individually verified.) Where firmware and DBC disagree, trust the firmware.

Out of scope: service/engineering-type multiplexed IDs were located in the tables but **deliberately not analysed** (no service-channel work).

---

## 6. Container & toolchain (brief)

- Images are a **lithium-signed, CRC-formatted `.bhx` container**: a short header followed by segment data; a signature/hash trailer is present and was **not** touched. Segment data starts at file offset 0x20 **[C]**. DIR images load at word address 0x80800; the PMR images at 0x88000 **[C]** (an earlier import at the wrong base was invalidated).
- **TI F28377D / C28x:** each 16-bit word is stored byte-swapped relative to fetch order and must be swapped before disassembly **[C]**. DIR/DIF images are **plaintext C28x** (dense C28x opcodes, entropy ≈ 7.0 bits/byte, ~2550 functions recovered, FPU-heavy FOC code) **[C]**.
- The newest **PMR_73** images are **Arm** (TI AM263x-class Cortex-R5F, Thumb-2 + single-precision VFP) **[I]**, multi-segment, also plaintext apart from the signature trailer **[C]**.
- Tooling: Ghidra 12.2 with a community TMS320C28x SLEIGH module (WIP – critical decodes cross-checked) and Arm Thumb. Analysis was done on plaintext images from **owned hardware**; encrypted blobs encountered were left alone.
- Versions differ in code **and** calibration (a 600 A vs 800 A DIR share ≈ 95 % of the first ~60 KB then diverge), so findings are tied to the specific image family named above **[C]**.

---

## Open items (not resolved this session)
- Ld / Lq, resolver pp / offset / direction, true gear ratio, separate MTPA map – **bench measurement needed**.
- Shaper: hardware event that invokes the 10 ms group dispatcher, and SYSCLK = 200 MHz from the PLL registers (would take 50 Hz from [I] to [C]); Nm/s unit; the PMR → DIR torque-demand path into FUN_000882e3.
- 0x1D6 and 0x315 payload layouts; the 0x1D6 pack function.
- Oil pump: real-pump bench test of the 8-byte frame; OEM bus capture to settle the `data[0]` question; physical meaning of the Arm polynomial inputs.

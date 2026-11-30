## How it works

A pseudo-differential ring-oscillator delta-sigma ADC.
- **Rings:** two identical 15-stage current-starved ring oscillators, tuned by Vin+ (`ua[0]`) and Vin- (`ua[1]`).
- **Front end:** the sampled ring phases are subtracted (mod 30) and differentiated once, which gives a first-order
  noise-shaped code.
- **Decimation:** a sinc2 decimator (/64) turns it into 781.25 kS/s samples.
- **Correction:** one shared adder flattens the sinc droop (taps -3/16, 1+3/8, -3/16, shifts only). It then removes
  the rings' curvature with a fixed cubic correction y + (2^-5 - 2^-7) y^3, plus a small even-order trim set from the
  pins. The cube comes from a shift-add multiply on the same adder. There is no multiplier and no calibration loop.

**Analog block (`ring_pair_tt`, 123.55 x 20.59 um, custom layout):**
- **Each ring:**
  - bias mirror: 8 x NMOS 0.42/0.5 on the input, into 8 x PMOS 0.84/0.5;
  - 15 symmetric current-starved stages (starve P 0.84/0.5 and N 0.42/0.5; inverter P 0.84/0.15, N 0.42/0.15), so
    rising and falling edges get equal current;
  - non-inverting two-inverter tap buffers.
- **Layout:** folded stage order, so every stage sees the same load. Every transistor has its own guard ring. A thin
  TinyTapeout wrapper adds met3 power rails.
- **Ring isolation:** ring P's tap wires leave through the macro's top edge, so no ring-P wire crosses ring N. A
  grounded met3 shield separates ring P's input line from ring N's bias line. A met4 routing obstruction covers the
  macro, so no tile wiring crosses the rings. Extracted ring-P to ring-N coupling inside the macro is about 0.1 fF.

**Simulated (post-layout rings with routed tap loads, tt 27 C, 1.8 V, 50 MHz clock):**
- **Rings:** about 51 MHz at 1.05 V and 57 MHz at about 1.09 V; about 140 MHz/V near 1.1 V; about 0.3 mA for both
  rings.
- **Full scale:** about +-27.6 mV per input.
- **Ring-to-ring coupling:** ring P pulls ring N's frequency by under 1 kHz (transient simulation, extracted
  layout). The rings do not injection-lock with an ideal or 5-ohm supply; only a very weak 20-ohm shared supply makes
  them lock near zero input. The built-in offset between the rings is about 0.05 MHz (about 0.4 mV).
- **Ring-to-ring mismatch (device Monte Carlo):** sigma about 0.5 % in ring frequency; a few mV of input-referred
  offset per chip.
- **SNDR at -1 dBFS:**
  - Behavioural model (independent rings, no noise): about 73.5 dB with the correction on, about 66 dB bypassed.
  - With the extracted SH1 ring curves and the measured ring pulling (no device noise): about 71 dB on, about 66-67 dB
    bypassed. A transistor-level run through the gate-level netlist gave about 69.6 dB with correction on
    (preliminary, 37 % of the words).
  - Expected on silicon: about 48 dB over the full band, about 53 dB in a 20 kHz band. The input transistors' 1/f
    and thermal noise sets this (estimate, +-3 dB).
- The layout-extracted gate-level netlist is bit-exact with the model.

**Process, temperature and supply:**
- Re-set the common mode per chip; the 57 MHz point moves with process and temperature.
- At the slow corner (ss / 85 C / 1.62 V) the rings run short of headroom: the 57 MHz point is out of reach, so set
  Vcm for about 45-50 MHz. Expect about 47-60 dB there without device noise.
- The fixed cubic coefficient suits typical and slow silicon. On fast silicon or away from 1.8 V, bypassing the
  correction is better.
- Gain changes by about 1.1-1.4 % per 10 mV of VDD.
- Digital timing: 50 MHz has a large margin on typical silicon. On slow silicon at 1.60 V, use about 42-47 MHz.

## Pins

| Pin | Function |
|---|---|
| ua[0], ua[1] | Vin+, Vin- (analog). DC level of both = common mode Vcm, about 1.09 V (set per chip, see below) |
| ui[4:0] | even-order trim term 1: {enable, sign, offset[2:0]}, term = p2 >> (4 + offset). Must be driven (no pull-ups) |
| uio[4:0] | even-order trim term 2 (same format), inputs. Must be driven |
| ui[5] | 1 = bypass the correction |
| ui[7:6] | mode: 00 ADC word, 01 ring-P phase (0..29 on uo[4:0]), 10 ramp test pattern, 11 raw difference code (6-bit two's complement on uo[5:0]) |
| uo[7:0] | data byte |
| uio[5] | byte select: 0 = high byte, 1 = low byte (32 clocks each) |
| uio[6] | frame: toggles once per new sample |
| uio[7] | saturation flag for the current sample |

Nominal trim (tt, Vcm about 1.09 V): term 1 = 0b11110, term 2 = 0b11111. Re-trim per chip on the bench.

## How to test

1. **Readout:** clock 50 MHz. Set mode 10; the 16-bit word must count up once per frame. Ignore the first frame
   after reset.
2. **Ring alive:** mode 01 at the full 50 MHz clock, both inputs at about 1.10 V. The ring-P phase on uo[4:0] drifts
   by a steady number of steps per clock (rings above 50 MHz). A slow clock samples the ring at random points, so
   the phase then looks random.
3. **Common mode:** bias both inputs at the same DC level Vcm, starting from about 1.10 V.
   - In mode 01 at the full 50 MHz clock, the phase stands still when the rings run at exactly 50 MHz. The drift
     rate shows the offset: 1 step per clock = 50 MHz / 30.
   - Set Vcm so the rings run about 10-20 % above the clock (best correction).
   - Keep them below 1.5x the clock (75 MHz).
4. **Transfer curve:** mode 11 with DC inputs; the average raw code tracks Vin+ - Vin-. Measure the per-chip
   offset (a few mV from device mismatch) and calibrate it out.
5. **Noise floor:** short ua[0] and ua[1] together at Vcm and capture in mode 00. The spectrum shows this chip's
   noise floor.
6. **SNDR:** mode 00. Apply a low-distortion differential sine around Vcm, up to about +-27 mV per input. Capture the
   words (high byte after each frame edge, low byte after byte select rises) and compute SNDR with an FFT.
   - Up to about +-55 mV per input the output clips with the sat flag.
   - Above about 63-68 mV per input it wraps around without the flag.
7. **Trim:** sweep the two trim terms for the best SNDR, then toggle ui[5] to compare correction on/off. Keep the
   better setting for that chip: correction on for typical and slow silicon, bypass for fast silicon or supplies
   away from 1.8 V.

## External hardware

- **Signal source:** a low-distortion differential sine source (THD better than about -80 dB, e.g. an audio DAC with
  a passive filter).
- **Common mode:** an adjustable DC common mode of about 0.9-1.4 V (the source's DC offset, or a buffered divider
  from a clean reference).
- **Capture:** a capture path for about 1.6 MB/s.
  - On the RP2040 demo board, capture bursts into RAM: USB full speed sustains only about 1 MB/s.
  - Or use a logic analyser.

## Credits

We gratefully acknowledge the Center of Excellence (CoE) in Integrated Circuits and Systems (ICAS) and the
Department of Electronics and Communication Engineering (ECE) for providing the necessary resources and guidance.
Special thanks to Dr. H V Ravish Aradhya (HoD - ECE), Dr. K R Usha Rani (Associate Dean - PG),Dr Shylashree N, Dr. K. S. Geetha
(Vice Principal) and Dr. K. N. Subramanya (Principal) for their constant encouragement and support in facilitating
this Tiny Tapeout SKY26E submission.

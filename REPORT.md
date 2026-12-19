# Beamforming Before Decoding: Two-Antenna ADS-B Reception on an Alveo U55C

IE497 independent study · December 2026 · **Draft**

---

## Summary

This project built an ADS-B decoder that **combines two antennas before decoding** ("beamforming") on an AMD Alveo U55C FPGA
card, designed as MATLAB code and turned into Verilog with HDL Coder, and measured how many more aircraft messages beamforming
recovers from real recordings.

**Approach.** The card adds antenna 2 to antenna 1 at four fixed phase shifts (0°, 90°, 180°, 270°: these need no multipliers,
only swapping and negating I and Q) and decodes all four "beams" in parallel, each at six guesses of the message start time.
A message counts if any decoder passes its 24-bit checksum (CRC). The same chip also decodes **without** beamforming, by adding
the two antennas' signal strengths ("simple sum"), at the same six start times. One run therefore gives both counts, on
exactly the same bursts: 30 decoders in all.

**Results.**

| | |
|---|---|
| Card vs software model | **identical**, record for record (19,611 of 19,611 on a full 104 s recording) |
| Speed | 300 MHz, one sample per clock = **125× real time** |
| Whole Dec 9 morning, first card design (113 recordings, 3.3 h) | **2,187,598 → 2,501,531 messages = +14.4%** (+11.4% to +17.0% per recording) |
| Where the gain is | weakest signals about **+25%** (strongest +7%); aircraft on the ground +17.6% (one aircraft behind echoes: 4 → 122 messages) |
| Second card design: + 1-bit error correction | **identical** to software (3,837 of 3,837 records, 20 s). Whole morning: baseline 2,495,381 → beamforming 2,762,283 = **+10.7%** (+8.5% to +12.5% per recording); beamforming with correction gets +26.3% more messages than the first design's baseline |

**What we learned.** Coherent combining helps mostly where signals are weak and where echoes corrupt one antenna, and it costs
very little in hardware (the final design uses 1.9% of the chip's logic). The comparison with a mature software decoder showed
that the limits of our decoder are elsewhere: the burst detector, which handles one burst at a time, and the lack of error
correction. The second of these is now fixed in the design. Adaptive beamforming (MVDR) did not beat fixed steering; a quick
software test after the build points to amplitude-weighted beams as the cheapest next gain (section 7).

## Credits

- Prof. David Lariviere: project direction, the recordings, access to the lab servers and the U55C cards.
- Manavi Chaudhry (manavic2): discussion of adaptive complex weighting and soft bit repair, and her parallel AoA project on
  the same recordings (sections 7 and 9).
- FlightAware's **dump1090-fa**: reference decoder (section 6). **pyModeS**: message decoding in the Python reference.
- AI assistance: Claude (Anthropic), through Claude Code, was used throughout the project: writing and debugging the Python,
  MATLAB, Verilog and HLS code and the server scripts, running and analyzing the software experiments, keeping the diary, and
  drafting this report from the diary, READMEs and result files. Numbers in the report were checked against those files, and
  the report was also fact-checked with Google Gemini. The author directed the work, ran the builds and card tests, and
  reviewed the results.
- Tools: MATLAB R2026b with HDL Coder and Fixed-Point Designer; AMD Vivado/Vitis HLS 2024.1 (laptop), Vitis 2024.2 and XRT 2.19
  (lab servers).

---

## 1. Background

### 1.1 ADS-B in one page

Aircraft broadcast their identity, position and velocity about twice a second on **1090 MHz** (wavelength 27.5 cm). These
broadcasts are Mode S "extended squitter" messages:

- **Preamble** (8 µs): four 0.5 µs pulses at 0, 1.0, 3.5 and 4.5 µs. Receivers use it to find the start of a message.
- **112 data bits**, one per microsecond, sent by **pulse-position modulation** (PPM): a pulse in the first half of the
  microsecond means 1, in the second half means 0. The whole message lasts 120 µs.
- **Fields:** downlink format (5 bits; 17 or 18 for ADS-B), capability (3), the aircraft's 24-bit ICAO address, a 56-bit
  payload, and a **24-bit CRC** (generator polynomial 0xFFF409). A message whose CRC remainder is zero is accepted.
- **Payload type code:** 1–4 identification, **5–8 surface position (aircraft on the ground)**, 9–18 and 20–22 airborne
  position, 19 velocity.

The information is in the *envelope* (pulse or no pulse). The carrier phase is not used for decoding. It still matters here,
because two antennas can only be added coherently if their phases are lined up.

### 1.2 The recordings

- A two-channel **Pluto+** software radio recorded both antennas together: SC16Q11 format (16-bit I and Q holding 12-bit
  values, −2048 to +2047), **2.4 million samples per second** per antenna, one file per antenna.
- The **Dec 9 session**: 113 recordings of 104.2 s each (250 million samples, about 1 GB per antenna), about 3.3 hours
  starting at 08:20 and about 210 GiB in all, kept on the lab's NFS share. Ten of them (every 12th) were copied to a laptop for development.
- Antennas: indoors, in a building with many feet of concrete above and below. Antenna 2 is by a window facing south-west,
  antenna 1 on a desk shelf; they are several meters apart (section 1.3).
  Being indoors among walls and windows is a likely reason echoes matter here (section 4.6).
- 2.4 samples per bit means the sample grid and the bit grid don't line up: the pattern repeats every 12 samples (= 5 bits),
  and a message can start anywhere between two samples. The decoder must guess the start to a fraction of a sample (section 2.2).

### 1.3 What two antennas give us

- **The channels are coherent.** Antenna 1 and antenna 2 line up at zero lag with correlation about 0.92, and drift only a
  few degrees (~2.7°) within one message (`analysis/explore/coherence_check`).
- **Each channel's own phase drifts** about 170–200° over one message, because every transponder's carrier is slightly off
  frequency. The drift is the same on both antennas, so it **cancels in rx1·conj(rx2)**: for aircraft A313BF the phase
  difference stays at −89° ± 5° through the message (`analysis/explore/phase_cancel`).
- **The antennas are several meters apart, not half a wavelength.** Each aircraft's phase difference forms a smooth track
  that wraps through 360° every 8–15 s as it flies. With half-wavelength spacing it could not wrap at all. A fixed ground
  transmitter (ABB5BF) stays flat at about 110°, so the hardware is stable. Consequence: an angle of arrival from one message is
  ambiguous (one candidate per 360°), and a steered beam would have many grating lobes.
- The amplitude difference between the antennas reaches about 10 dB and depends on direction.

### 1.4 Adding strengths vs adding signals: why beamforming can help

Write the wanted signal at the two antennas as x₁ = a₁e^{jφ₁}s + n₁ and x₂ = a₂e^{jφ₂}s + n₂, with independent noise of
power σ² on each antenna.

**Signal strength of one antenna.** The exact strength |x| = √(I² + Q²) needs squares and a square root. The first design used
|I| + |Q|, which is cheap but varies by up to 41% with the carrier phase (from 1 to √2 times the true value), and the phase
rotates during a message. The final design uses **max(|I|,|Q|) + 3/8·min(|I|,|Q|)**, built from shifts and adds; it stays
within −2.8% to +6.8% of the true value (section 3.4, addendum 2).

**Baseline: add the strengths**, S(x₁) + S(x₂). No phase is needed. But each strength is a magnitude, so the noise of both
antennas adds up too, even in samples with no signal, and anything that corrupts one antenna (an echo) stays in the sum.

**Beamforming: add the signals, then take the strength**, S(x₁ + e^{jθ}x₂). If θ matches the phase difference φ₁ − φ₂:

- the signal amplitudes add (a₁ + a₂) while the noise *powers* add (2σ²), so the SNR is (a₁ + a₂)²/2σ². For equal amplitudes
  that is **twice one antenna (+3 dB)**;
- with a phase error Δ the amplitude becomes |a₁ + a₂e^{jΔ}|; for equal amplitudes, 2a·cos(Δ/2).

The phase difference changes from aircraft to aircraft and over time (section 1.3), so the design does not measure it. It tries
**four fixed shifts, θ = 0°, 90°, 180°, 270°**, and keeps whichever decodes. One of them is always within 45° of the true
phase, so the loss against perfect alignment is at most 20·log₁₀cos 22.5° = **0.69 dB** (0.22 dB on average). Multiplying by
j, −1 or −j only swaps and negates I and Q, so the four beams need **no multipliers**.

**Unequal amplitudes.** Adding with equal weights beats the stronger antenna alone only while the weaker one is within about
7.7 dB ((1 + r)²/2 > 1 needs r = a₂/a₁ > √2 − 1). Weighting by amplitude ("maximum-ratio combining", MRC) gives a₁² + a₂²,
never worse than the better antenna. With imbalances up to 10 dB this matters, and it shows in the data: "either antenna
alone" sometimes decodes a message that every beam misses (sections 4.4 and 5).

### 1.5 Multipath: echoes

Signals also arrive by reflection (buildings, the ground), later and from another direction: x_k = h_k s(t) + g_k s(t − τ).
Combining with a weight w gives (h₁ + w·h₂)·s(t) + (g₁ + w·g₂)·s(t − τ). The direct path and the echo reach the two antennas
with **different** phase differences, so some w keeps the direct signal and shrinks the echo. **Adding strengths cannot do
this:** the echo energy is in each antenna's strength and stays in their sum.

For PPM an echo is especially harmful. With a delay near 4.5 µs (4½ bits), the echo of a pulse lands in the *opposite* half
of a later bit, so it looks like the wrong bit value. Section 4.6 shows an aircraft where exactly this happens.

---

## 2. Software experiments → the design choice

All experiments used the ten laptop recordings, usually 20 s windows. When settings were chosen, they were **chosen on some
recordings and scored on others**.

### 2.1 A reference decoder, and a bug that a hardware model found

- `analysis/decoder/decode_pair.py`: a Python decoder (burst detection, PPM demodulation with a fine start-time search, CRC,
  pyModeS for the fields).
- An early MATLAB model of the hardware (section 3.2) found **2.7× more** CRC-valid messages than this "reference" (1,768 vs 656
  in 20 s). The cause: both detectors assumed the longest silence inside a message was 2 µs, but there is a **3 µs gap** between
  the end of the preamble (5 µs) and the first data pulse (8 µs), i.e. 7.2 samples. The Python reference split bursts there and
  lost about half of all messages; the MATLAB model's limit (8 samples) was only just long enough.
- Fix: a 5 µs (12-sample) gap limit. The Python reference went from **3,658 to 11,623 messages** (54 → 92 aircraft) on the
  first recording.
- Lesson recorded in the diary: check protocol timing against the specification, not memory.

### 2.2 Start times ("lanes")

The hardware detector opens a burst when the strength crosses a threshold. The true start of the message lies within about
−1.1 to +0.5 samples of that trigger (plus a small group about 2.4 samples earlier, where the detector triggered on the second
preamble pulse). Any guess within about 0.7 samples of the truth decodes. Each guess becomes a **lane**: a small decoder running
on the live stream with a fixed offset.

20 s of the first recording, after the gap fix (`matlab/results/lane_experiment_20s_q0.csv`):

| Lanes (evenly spaced over −1.1…+0.5) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 4 + the same 4 shifted −2.4 |
|---|---|---|---|---|---|---|---|---|---|
| Messages, % of a dense 61-lane search | 55.6 | 72.7 | 84.7 | 87.2 | 88.4 | 89.4 | 89.7 | 89.9 | **95.3** |

Even spacing levels off near 90%. The missing messages are weak ones where the detector fired on the second preamble pulse,
so a second set of lanes 2.4 samples earlier recovers them. The first design therefore used 8 lanes (4 + 4); the final one
uses 6 re-picked start times, one of them at −3.1 (section 2.4). The diary already noted that the remaining weak messages
would be better recovered by smarter demodulation, such as 1-bit error correction, than by more lanes; section 3.5 added it.

### 2.3 First beamforming test

`analysis/explore/beamforming`: 4 recordings × 20 s, threshold 4×, the same bursts and decoder for every method, compared with
the simple sum (13,625 messages):

| Method | Gain |
|---|---|
| Measured phase (from the burst itself) | +4.4% |
| Measured phase + amplitude weights | +6.9% |
| 2 / **4** / 8 / 16 fixed shifts | +3.0% / **+10.2%** / +12.5% / +13.7% |
| 3 of 8 shifts nearest the measured phase | +9.5% |
| **Control:** 8 simple sums with different antenna weights, no phase | +7.9% |
| 8 shifts + 8 weights | +15.4% |

- Fixed shifts beat measuring the phase.
- **The control matters:** extra decoding attempts alone, with no phase at all, gave +7.9%. Part of any "beamforming" gain is just
  more tries, which is why section 2.5 compares at equal tries.
- The gain is mostly in weak messages (weakest quarter about +17–21% with 8 shifts, strongest about +5–6%).
- False decodes: **0 in 543,000 attempts** on time-reversed bursts.

### 2.4 Hardware-style sweep: threshold, strength formula, start times, beams

`analysis/explore/hw_sweep` re-implements the FPGA's exact integer logic in Python (detector, strength, lanes). It matches the
MATLAB model on 2,006 of 2,007 records. Findings:

- **Threshold:** lowering it from 6× to 3× the median strength gave **+51%** messages on its own (measured with |I| + |Q|).
  Gains flatten at 3×, where the detector is busy only about 18–22% of the time, so noise triggers are not a problem.
  **Chosen: 3×.**
- **Strength formula:** max + 3/8·min, **+4.3%** over |I| + |Q| (addendum 2).
- **Start times:** re-picked on 3 recordings: −0.3, −0.7, 0.1, 0.9, −0.9, −3.1 samples from the trigger.

How the design got from the first version to the final one (4 recordings × 20 s that were used in no earlier choice):

| Step | Messages | |
|---|---|---|
| First design: \|I\|+\|Q\|, threshold 6×, simple sum, 8 original start times | 8,729 | |
| Threshold 3× and max + 3/8·min | 14,469 | +65.8% |
| 4 beams × 6 re-picked start times (24 decoders) | **16,787** | +16.0% on top; **+92%** in total |

**The full sweep** (same 4 recordings, all at 3× with max + 3/8·min), relative to the baseline built into the final design
(simple sum with the design's six start times, 14,598 messages). These rows also cover designs bigger than the one built
(section 9):

| Combining | Start times | Decoders | Messages | vs baseline |
|---|---|---|---|---|
| Simple sum | original 4 | 4 | 14,078 | −3.6% |
| Simple sum | original 8 | 8 | 14,469 | −0.9% |
| Simple sum | its own best 6 | 6 | 14,580 | −0.1% |
| **Simple sum** | **design's 6 (built-in baseline)** | **6** | **14,598** | **baseline** |
| Simple sum | best 8 | 8 | 15,146 | +3.8% |
| 4 beams | best 3 | 12 | 15,647 | +7.2% |
| 4 beams | original 4 | 16 | 16,095 | +10.3% |
| **4 beams** | **best 6 (built)** | **24** | **16,787** | **+15.0%** |
| 4 beams | original 8 | 32 | 16,609 | +13.8% |
| 4 beams | best 8 | 32 | 17,255 | +18.2% |
| 8 beams (every 45°) | original 4 | 32 | 16,714 | +14.5% |
| 8 beams | best 6 | 48 | 17,448 | +19.5% |
| 8 beams | best 8 | 64 | 17,866 | +22.4% |
| 8 beams | 16 | 128 | 18,256 | +25.1% |
| 8 beams | 66 | 528 | 18,360 | +25.8% |

The simple sum does as well with the design's six start times as with its own best six (14,598 vs 14,580), so sharing the
start times does not handicap the baseline.

**Why 4 beams × 6 start times was built:** the 90° shifts are free (no multipliers), and the gains flatten beyond about 32–64
decoders. 45° shifts need a multiplication by 0.707.

### 2.5 Is the comparison fair?

Beamforming gets 24 decoding attempts per burst (4 beams × 6 start times) and the built-in baseline 6. Section 2.3 showed that
extra attempts alone help. So the baseline was also given more attempts:

| | Baseline | Beamforming | Gain |
|---|---|---|---|
| 6 start times each (baseline: its own best 6) | 14,580 | 16,787 | +15.1% |
| **Same number of attempts: baseline gets 24 start times** | 15,632 | 16,787 | **+7.4%** |
| All 66 start times each | 15,656 | 17,745 | +13.3% |

The baseline stops improving at about 15,650 however many attempts it gets, so attempts cannot replace beamforming. But at an
equal number of decoders the gain is about half the headline number. **Both numbers are reported.**

### 2.6 The design that was built

- Detector on the simple sum; threshold = ⌊3 × median strength⌋ of the recording, set by the host.
- Strength = max + 3/8·min.
- **30 decoders** = (4 beams + the simple sum) × 6 start times.
- A message counts if any decoder passes the CRC. Each record carries a 30-bit **pass mask** (which decoders passed), so baseline
  and beamforming counts come from the same run and the same bursts.

---

## 3. Hardware design

### 3.1 Tool flow

```mermaid
flowchart LR
    A["MATLAB model<br/>(integer, one sample per call)"] -->|HDL Coder| B["Verilog core"]
    B --> C["xsim test benches<br/>Vivado place & route<br/>(laptop, 2024.1)"]
    B --> D["Verilog shell + HLS reader/writer<br/>packaged as kernels (.xo)"]
    D -->|"v++ link (hft06, Vitis 2024.2)"| E["xclbin"]
    E -->|"pyxrt host (hft03, XRT 2.19)"| F["U55C card"]
```

- The design is a **MATLAB function called once per sample**. Its persistent variables are the hardware registers. HDL Coder
  (MATLAB-to-Verilog, no Simulink) turns it into Verilog.
- The U55C is not in HDL Coder's board list, so HDL Coder only generates the Verilog. Timing and size come from our own Vivado
  scripts on the U55C part (`xcu55c-fsvh2892-2L-e`).
- **Everything is an integer**, so software and hardware can be compared **bit-exactly**, not approximately. Inputs are 12-bit
  integers, and every lane boundary falls on a multiple of 0.1 sample, so the half-bit weights are whole tenths of a sample
  (0–10) that repeat every 12 samples: a 12-entry table per lane (`matlab/lane_rom.m`), built at compile time.
- Simulating the sample loop in MATLAB is slow (about 7 µs per sample in floating point, about 110 µs in the integer model).
  Compiled to MEX (`beamform_block.m`), 20 s of data takes seconds for the simple version and about 11 minutes for the
  pipelined one.

### 3.2 The first design (no beamforming)

`matlab/original/`. Phase engine → full streaming decoder: detector, 8 lanes, bit-serial CRC, phase sums. The integer model
matched the floating-point model exactly (527 of 527 records, all fields). HDL Coder generated about 2,400 lines of Verilog on
the first try, and the test bench passed in xsim.

It met timing only at **100 MHz** (28k LUTs, 40 DSPs). The critical path did everything in one clock: magnitude → DSP weight
multiply → half-bit energy add → compare → indexed write into a 112-bit register (33 logic levels). That pointed to the fixes
used in the final design: pipeline registers, shift-and-add instead of DSP multiplies, a shift register instead of an
indexed write, and finishing each bit one clock later.

### 3.3 The 30-decoder core

`matlab/beamform/adsb_beamform_hdl.m` (readable, not pipelined) and `adsb_beamform_pipe.m` (pipelined, becomes hardware).
**The two are always changed together and checked against each other.**

**Per sample:**

1. The four beams: x₁ + x₂, x₁ + j·x₂, x₁ − x₂, x₁ − j·x₂ (adds and subtracts of I and Q).
2. Strength S = 8·max + 3·min (= 8 × (max + 3/8·min), integer) for the four beams and for each antenna. Group 5 = S(x₁) + S(x₂).
3. Detector: a sample is a "hit" if S(x₁) + S(x₂) > threshold. A burst opens on a hit, closes after 13 quiet samples in a row
   (more than 12 samples = 5 µs), and is decided after 290 samples (≈ 121 µs, one full message).
4. Each of the 30 decoders (5 groups × 6 lanes) adds weight × strength into the first-half or second-half energy of its current
   bit. **Bit = first half > second half**, kept as one running difference D = first − second.
5. Bits shift into a 112-bit register and through a bit-serial CRC.
6. End of burst: a decoder passes if its downlink format is 17 or 18 and its CRC remainder is 0. The record reports the first
   passing decoder (lane order, then group order), the message, the 30-bit pass mask, and the sums Σ rx1·conj(rx2), Σ|rx1|²,
   Σ|rx2|² over the burst's hit samples (phase and power).

**Pipeline: 16 stages, one sample per clock** (17 with the error correction of section 3.5). The stages are written last to
first, so each stage reads what the previous stage stored on the previous clock:

| Stage | Work | Stage | Work |
|---|---|---|---|
| 1 | four beams (add/sub) | 9 | weight × strength (30 decoders × 2) |
| 2 | abs, max/min; phase products | 10 | first-half minus second-half part of this sample |
| 3 | strength 8·max + 3·min; product sums | 11 | running difference D (feedback: one add) |
| 4 | simple sum for the detector | 12 | bit = D > 0 |
| 5 | threshold compare | 13 | CRC and message shift register (feedback) |
| 6 | burst control (feedback); phase sums | 14 | pass flags; remainder vs the 1-bit table |
| 7 | table lookup: half-bit index and weights per lane | 14b | fixable flag and bit position |
| 8 | per-lane flags: weights, bit boundaries | 15–16 | pick the reported decoder; output record (flip a corrected bit) |

Wherever a result feeds back into the next clock (burst control, the running differences, the CRC, the phase sums), the loop
is one simple operation. That is why the design reaches 300 MHz while the first design, with about a third of the decoders,
did not.
Fixed-point types are sized so nothing can overflow (strength ≤ 45,056: 16 bits; half-bit energy ≤ 540,672: 20 bits).

### 3.4 Signal strength: max + 3/8·min

"Alpha max plus beta min" estimates √(I² + Q²) as α·max(|I|,|Q|) + β·min(|I|,|Q|). Strengths are only ever compared, never
used as absolute values, so only the ratio β/α matters. A sweep of β/α from 0 to 1 (addendum 2) found 3/8 best:
**+4.3% messages** over |I| + |Q| when used in both decoder and detector, within 0.2 points of the exact magnitude (+4.5%).
In hardware it is 8·max + 2·min + min: shifts and adds, no multiplier. MathWorks' own HDL ADS-B example uses max + 0.4·min,
which agrees.

### 3.5 1-bit error correction (added after section 6)

The comparison with dump1090 (section 6) showed that our decoder discarded messages with a single wrong bit. The fix uses a
property of the CRC:

- **The CRC is linear.** If a valid message c arrives with an error pattern e, the remainder is rem(c ⊕ e) = rem(e). A single
  wrong bit at position i therefore always leaves the same remainder syn(i).
- All 112 values syn(i) are different and nonzero, so a match names the wrong bit. `matlab/syn_rom.m` computes them at compile
  time with the decoders' own shift register.
- **Hardware:** stage 14 compares every decoder's remainder with the 107 entries for positions 6–112 (the 5 downlink-format bits
  are never changed). Stage 14b turns a match into the bit position. Stage 15 reports the first exact pass, or if there is none,
  the first fixable decoder. Stage 16 flips that bit. Records gain a **fix mask** (which decoders were fixable) and a
  **fixed** flag.
- **Cost:** 3,210 comparators in parallel (107 entries × 30 decoders), so 14.0k → 24.9k LUTs (1.08% → 1.91% of the chip).
  A shared checker serving one decoder per clock would need about 1k LUTs but a small scheduler. Chip space is not the
  constraint, so the simpler parallel version was built.
- **False corrections:** a garbled message passes the DF check (17 or 18) with probability 2/32 and then matches one of the 107
  remainders with probability 107/2²⁴ ≈ 6×10⁻⁶: about 4×10⁻⁷ per decoder per burst. With 30 decoders and roughly
  40,000–50,000 bursts per recording, that is about 0.5 false
  corrections per recording at most (fewer in practice, since the 30 decoders of one burst are strongly correlated).
  Measured: 99.6% of corrected messages come from aircraft also decoded without correction.

### 3.6 The card kernel

```mermaid
flowchart LR
    H1["HBM 0–3: antenna 1 file"] --> R
    H2["HBM 4–7: antenna 2 file"] --> R
    R["adsb_read (HLS)<br/>header + one sample pair per clock"] -->|"64-bit stream"| S["adsb_core_axis (Verilog)<br/>shell + 30-decoder core"]
    S -->|"512-bit records"| W["adsb_write (HLS)"]
    W --> H3["HBM 8: records + summary"]
```

- **adsb_read** (C++, Vitis HLS) reads both raw files from HBM (512-bit words = 16 complex samples) and sends a header (the
  threshold) followed by one sample pair per clock.
- **adsb_core_axis** (Verilog) wraps the generated core: it resets the core for each run, **pauses** it whenever input is missing
  or the output FIFO (16 deep) is filling, flushes 32 zero samples at the end, and packs records into 512-bit beats. It has no
  control registers, so XRT does not list it as a compute unit.
- **adsb_write** (C++, HLS) stores the records. Word 0 of the output is a summary: samples processed, messages found, messages
  stored.
- **Record (64 bytes):** onset sample; lane, group and pulse count; the 112-bit message; Σ rx1·conj(rx2) (two int64); powers of
  rx1 and rx2; pass mask; fix mask; fixed flag; type.
- Kernel clock 300 MHz; reader and writer were estimated at about 411 MHz by HLS.

### 3.7 Host program

`host/adsb_host.py` (Python + pyxrt), per recording:

1. Memory-map both files and compute the threshold exactly: the median comes from a histogram of the integer strengths, so a
   1 GB file never has to fit in memory.
2. Copy both files to HBM, start the writer and then the reader, wait, read the records back.
3. Write a CSV (onset, lane, group, message, pass and fix masks, phase, base/beam flags).
4. `--check` compares every record with the software model's CSV (`analysis/baseline_vs_beamforming/compare.py`): onset,
   lane, group, message, pulse count, pass and fix masks, fixed flag and the baseline/beamforming flags. It prints IDENTICAL or
   DIFFERENT. (The phase and power sums are not in that CSV; the xsim test compares them against MATLAB.)

### 3.8 Verification chain

| Check | Compared | Result |
|---|---|---|
| Python FPGA model vs MATLAB (first design) | records | 2,006 of 2,007 |
| MATLAB simple vs Python (24 decoders) | burst, winning decoder, bits | 3,427 / 3,427 |
| MATLAB pipelined vs simple | every field | identical |
| HDL Coder test bench (generated Verilog in xsim) | every output | passed |
| 30 decoders: both MATLAB versions vs Python | burst, winning decoder, message, pass mask | 3,466 / 3,466 |
| HLS reader and writer | C simulation, RTL co-simulation | pass |
| Shell + core in xsim, 3 recordings back to back, random input gaps and output stalls | every record field vs MATLAB | 15 + 6 + 15, identical |
| Place & route, shell + core, 300 MHz | timing | met |
| Hardware-emulation build (hw_emu), lab server | builds with the platform | success (4 min) |
| **Card vs software, recording 084120** | every field except the phase/power sums | **3,449 / 3,449 (20 s); 19,611 / 19,611 (full)** |
| With 1-bit correction: both MATLAB versions vs `compare.py` | onset, lane, group, message (corrected bits), pulse count, pass and fix masks, fixed flag | 3,789 / 3,789 (323 corrected) |
| With correction: shell + core in xsim | every field | 60 + 2 + 16 = 78, identical (7 corrected) |
| With correction: place & route at 300 MHz | timing | met |
| **With correction: card vs software, recording 084120, 20 s** | same, incl. fix mask and corrected bits | **3,837 / 3,837** |

### 3.9 Size and timing

| Version | Scope | Clock | Slack | LUTs | Registers | DSPs |
|---|---|---|---|---|---|---|
| First design, 8 decoders | core | 100 MHz | +0.06 ns | 28k (2.15%) | 2k | 40 |
| First design | core | 300 MHz | −6.5 ns (fails) | | | |
| 24 decoders | core | 300 MHz | +0.495 ns (~350 MHz possible) | 11.6k (0.89%) | 8.7k | 8 |
| 24 decoders | shell + core | 300 MHz | +0.53 ns | 12.2k (0.94%) | | 8 |
| **30 decoders (on the card)** | shell + core | 300 MHz | +0.215 ns | 14.0k (1.08%) | | 8 |
| 30 decoders | full card build | 300 MHz | met; tools estimate 318.5 MHz | | | |
| 30 + 1-bit correction | shell + core | 300 MHz | +0.14 ns | 24.9k (1.91%) | 15.2k | 8 |

- The beamforming design is **smaller and three times faster** than the first design, despite having 3–4 times as many
  decoders: pipelining, no DSP multiplies in the decoders, one running difference per decoder instead of two accumulators, a
  shift register for the bits, exact-size types. (The design has exactly 8 full multipliers, for the phase and power sums.)
- The worst paths in the corrected version are wiring of the reset and enable signals, which now reach twice as much logic.
  If the full build ever missed 300 MHz, Vitis lowers the kernel clock automatically and the build still works.

### 3.10 Building on the lab servers

- **hft06 (build):** `server/run.sh hw` runs `kernel/build_server.sh`: HLS builds the reader and writer, Vivado packages the
  shell + core, `v++ --link` builds the card image (xclbin). Hardware emulation took 4 minutes; the card build **40 minutes**,
  300 MHz met, 47 MB xclbin. The only critical warnings came from AMD's platform, none from our kernels.
- **hft03 (card):** XRT 2.19; the card's shell (`xilinx_u55c_gen3x16_xdma_base_3`) matches the build platform
  (`xilinx_u55c_gen3x16_xdma_3_202210_1`). The cards are shared: before loading our image we check that nobody else's is
  in use (`xrt-smi examine`).

---

## 4. Hardware results

### 4.1 The card gives exactly the software's answer

Recording 084120, card output compared with the software model record by record (every field except the phase and power sums):

| Run | Threshold | Baseline | Beamforming | Gain | Records identical | Card time | Copy to card |
|---|---|---|---|---|---|---|---|
| first 20 s | 1467 | 2,955 | 3,407 | +15.3% | 3,449 / 3,449 | 0.160 s | 0.38 s |
| full 104.2 s | 1461 | 16,762 | 19,385 | +15.6% | 19,611 / 19,611 | 0.834 s | 1.92 s |

### 4.2 Speed

- **125× real time:** one sample pair per clock at 300 MHz, against 2.4 million per second recorded: a 104 s recording takes
  0.83 s on the card.
- Copying a recording to the card takes longer than processing it. For the whole morning, the host's pass over the files
  (threshold, read over NFS at about 160 MB/s) dominated: about 15–20 s per 104 s recording, of which about 3 s on the card
  side. 113 recordings × 15–20 s ≈ 30–40 minutes for 3.3 hours of recordings.

### 4.3 The whole morning

All 113 recordings of Dec 9 (about 3.3 h), on the card:

| | Aircraft-recordings | Baseline | Beamforming | Gain |
|---|---|---|---|---|
| **All** | 19,334 | 2,187,598 | **2,501,531** | **+14.4%** |
| Airborne | 13,817 | 1,936,767 | 2,206,430 | +13.9% |
| On the ground (sent any surface position) | 5,517 | 250,831 | 295,101 | +17.6% |

Per recording: +11.4% (worst) to +17.0% (best), median +14.3%. The ten laptop recordings gave the same +14.4% in software, so the
development subset was representative.

### 4.4 Where the gain comes from

**Weak signals.** Ten laptop recordings, messages split into quarters by measured signal power:

| | Weakest quarter | 2nd | 3rd | Strongest quarter |
|---|---|---|---|---|
| Airborne | 41,268 → 51,552 (**+24.9%**) | +13.9% | +11.1% | 45,134 → 48,374 (+7.2%) |
| On the ground | 1,565 → 2,499 (+59.7%) | +13.8% | +27.8% | 6,507 → 7,036 (+8.1%) |

**Nearly every aircraft gains** (whole morning): beamforming finds more messages for 17,824 of the 19,334 aircraft-recordings,
the same number for 1,249, fewer for 261. The ten aircraft with the largest gains give only 0.3% of all extra messages. Even
without the 2,328 aircraft-recordings where beamforming at least doubles the count, the gain is +13.7%.

So the gain is mostly the ordinary coherent-combining SNR gain on weak signals, spread over the whole sky. Echoes (section 4.6)
are a real effect but a small share.

**Other facts** (ten laptop recordings):

- Beamforming finds 30,188 messages the baseline misses and misses 2,460 that it finds; using both gives +15.7%.
- More messages per aircraft, not many more aircraft: 981 vs 970 (counted per recording).
- The gain is about the same for every phase difference between the antennas (+14% to +16%), as expected from 4 evenly spaced
  beams.
- For context, each antenna alone: 154,485 and 118,754; either one: 202,095. Beamforming is +8.8% over "either antenna".
- Airborne position messages: +13.9%.

### 4.5 Are the extra messages real?

- They pass a 24-bit CRC. The expected number of false passes over all bursts is well under one per recording, and 0 of 543,000
  attempts on time-reversed data passed (section 2.3).
- 99.2% of the extra messages come from aircraft that the baseline also decoded in the same recording.
- There is no independent ground truth (no reference receiver log for the same morning), so the CRC and this consistency are the
  evidence (section 8).

### 4.6 Example: an aircraft on the ground behind echoes

Aircraft **A53DB2** in recording 094350: **0 messages with the baseline, 78 with beamforming.** Antenna 1 alone decodes 59,
antenna 2 alone 0.

![A53DB2: bit scores with the baseline and with the 90° beam](analysis/baseline_vs_beamforming/example_A53DB2.png)

*One A53DB2 message. Each dot shows how clearly a bit was read (below 0 = read wrong). Adding strengths reads 3 of 112 bits
wrong and the CRC rejects the message; shifting antenna 2 by 90° before adding reads all 112 correctly.*

What is going on:

- **It is on the ground.** 58 of its 92 messages in this recording are surface positions (type code 7), spread from 2.5 s to 95 s.
  Earlier, while airborne, the baseline decoded it normally (259 messages in 082030, 397 in 092300).
- **Antenna 2 receives mostly echoes.** The antennas barely match at zero delay (complex correlation 0.14; 0.92 for other
  strong aircraft). Antenna 2 best matches a copy of antenna 1 about 4.5–5.4 µs later, roughly 1.4 km of extra path. On antenna
  2 the gaps between pulses are brighter than the pulses (127 vs 95). On antenna 1 the echoes are about as strong as the direct
  signal; for other aircraft they are 7–13 dB weaker.
- **Why the baseline fails:** an echo delayed by about 4.5 µs puts each pulse into the opposite half of a later bit (section 1.5).
  Adding strengths keeps that energy.
- **Why beamforming works:** a fitted three-path model (direct, short echo, long echo) puts the long echo at about **−5 dB**
  relative to the direct signal with the 90° beam, against about **+2 dB** with the 0° beam. The model explains only about
  60% of the signal energy, so these numbers are approximate.
- The same aircraft shows up again on the ground in recording 094022 of the whole-morning run: 4 messages with the baseline,
  122 with beamforming.

### 4.7 With 1-bit error correction

Software estimate (section 6.4), ten laptop recordings: baseline 192,110 → 219,327 (+14.2%), beamforming 219,838 → 242,955
(+10.5%). Expected on recording 084120, first 20 s: 3,395 / 3,810 messages with correction (2,955 / 3,407 without).
On the card (new build, recording 084120, first 20 s): **3,837 of 3,837 records identical** to the software model, every
compared field including the fix mask and the corrected bits. Correction adds 388 records (bursts where no decoder passed exactly but
one was fixable). Messages: baseline 2,955 → 3,395, beamforming 3,407 → 3,810; the beamforming gain becomes +12.2% instead of
+15.3%, as the estimate predicted (correction helps the baseline more).

**Whole morning on the card** (all 113 recordings, second design):

| | Baseline | Beamforming | Gain |
|---|---|---|---|
| First design (no correction) | 2,187,598 | 2,501,531 | +14.4% (+11.4% to +17.0% per recording) |
| Second design (1-bit correction) | 2,495,381 (+14.1%) | 2,762,283 (+10.4%) | **+10.7%** (+8.5% to +12.5% per recording) |

- Correction adds 307,783 messages to the baseline and 260,752 to beamforming. The software estimate on ten recordings
  (+14.2%, +10.5%, gain +10.8%) holds for the whole morning.
- Beamforming with correction gets 26.3% more messages than the first design's baseline.

---

## 5. MVDR: trying adaptive beamforming

### 5.1 Why

Four fixed beams are a crude form of beamforming. An adaptive beamformer computes the best weights for each burst. The
classic one, **MVDR** (minimum variance distortionless response), keeps the wanted direction at unit gain and minimizes
everything else, so in principle it can also **cancel an echo or a second aircraft**. The A53DB2 echo looked like an ideal test
case.

### 5.2 Method (software only)

`analysis/baseline_vs_beamforming/mvdr.py`. Per burst, with x = [rx1, rx2]:

- **Steering vector a:** the main eigenvector of the 2×2 covariance of the preamble samples (first 15 samples). The preamble is
  known to belong to the wanted message, so its direction is the one to keep.
- **R:** the 2×2 covariance over the whole 290-sample burst, plus diagonal loading (a small multiple of the burst power added to
  the diagonal).
- **MVDR weights:** w = R⁻¹a / (aᴴR⁻¹a); output y = wᴴx.
- **Controls:** MRC, w = a (steering without R: amplitude and phase); equal gain, w = phase of a only.
- Then exactly the card's decoding: strength, the same 6 start times, CRC, on the same bursts.

### 5.3 Results

**Loading sweep** (20 s of 094350; the card's 30 decoders get 4,684 messages here):

| Loading | 0.001 | 0.01 | 0.1 | 0.3 | 1 | 3 | MRC (no R) |
|---|---|---|---|---|---|---|---|
| MVDR alone | 1,959 | 2,525 | 4,018 | 4,354 | 4,476 | 4,499 | 4,504 |

With little loading MVDR decodes less than half as much as plain steering. With more loading it simply turns into MRC.
Loading 0.1 was used below.

**Ten full recordings** (the card's 30 decoders: 222,298 messages, baseline or beamforming):

| | Messages | vs card |
|---|---|---|
| MVDR alone (6 decoders) | 187,651 | below even the baseline (192,110) |
| Equal gain alone (phase only) | 202,216 | |
| MRC alone (6) | 213,296 | |
| Card + MRC (36 decoders) | 229,627 | +3.3% |
| Card + MVDR (36) | 229,620 | +3.3% |
| Card + MRC + MVDR (42) | 233,730 | +5.1% |

- MVDR adds no more than steering without R. Part of what either adds is simply another attempt on borderline bursts (36
  decoders instead of 30).
- MRC beats phase-only weights by 5.5%: amplitude matters, as expected from antenna imbalances up to 10 dB (section 1.4).
- **A53DB2:** MVDR decodes 4 of its 78 messages; MRC 75 (and card + MRC adds 11).
- **Overlapping messages** (two different valid messages in one burst): **1** in 17 minutes.
- **Low antenna correlation** (< 0.5, strong echo or a second signal): 20% of all detected bursts but only 7% of decoded ones.
  There the extra methods help most (+17%).

### 5.4 Why it didn't help, and what it pointed to

1. **It cancels part of the wanted signal.** The steering vector comes from only 15 noisy samples, and the wanted signal is
   itself inside R. MVDR then treats the mismatch as interference and partly nulls the message. Loading reduces this, at the
   price of turning MVDR into plain steering.
2. **An echo is a copy of the message.** MVDR nulls the echo, but the echo is coherent with the direct signal, so the null removes
   message energy too. This is the textbook failure of MVDR with coherent interference, and why it got only 4 of A53DB2's 78
   messages. (This "signal cancellation" is a known property of adaptive arrays: B. Widrow et al., "Signal cancellation
   phenomena in adaptive antennas: causes and cures", IEEE Transactions on Antennas and Propagation, 1982.)
3. **There was almost nothing to separate.** One overlap in 17 minutes is not a property of the sky: **our detector handles one
   burst at a time**, aligned to the first message, so a second message starting inside an open burst never gets its own decode.

Point 3 suggested that **the limit is not the combining, it is detection and decoding.** Section 6 tests that.

---

## 6. dump1090 as a reference → two fixes

### 6.1 Setup

`analysis/reference_decoder/`. **dump1090-fa** (FlightAware's open-source decoder, built from source without radio drivers;
default 2.4 MSPS demodulator) was run on six IQ streams per recording:

- antenna 1, antenna 2, and the four beams (x₁ + jᵏx₂)/2 written as SC16 files (`streams.py`);
- DF17/18 messages counted from its timestamped output; the same message in two streams (same content within 20 samples) counts
  once (`union.py`);
- error correction off (`--no-fix`) and on (`--fix`, 1-bit); 3 full recordings (084120, 094350, 104620).

### 6.2 Beamforming helps a good decoder too

| dump1090-fa, 3 full recordings | No correction | 1-bit correction |
|---|---|---|
| Either antenna (union of the two: the baseline) | 83,219 | 98,523 |
| 4 beams | 91,885 (**+10.4%**) | 106,968 (+8.6%) |
| All 6 streams | 100,330 (+20.6%) | 116,321 (+18.1%) |

Per recording, 4 beams vs either antenna: +9.1% to +12.0%. So the gain is not an artifact of a weak baseline decoder.

### 6.3 Our decoder is the weak link

| Same 3 recordings | Messages |
|---|---|
| Ours: baseline (simple sum) | 60,356 |
| Ours: either antenna alone | 63,474 |
| Ours: the card (baseline or beamforming) | 69,673 |
| dump1090, antenna 1 only, no correction | 62,672 |
| dump1090, all 6 streams, no correction | 100,330 (+44% over our card) |
| dump1090, all 6 streams, 1-bit correction | 116,321 (+67%) |

**Why** (20 s of 084120; dump1090's antenna-1 messages matched to our bursts by timestamp):

| dump1090's message | Share |
|---|---|
| We decoded the same burst | 78% |
| Our detector opened the burst, but decoding failed | 4% |
| **Our detector never opened a burst** | **18%**; half of these start while it is busy with another burst (busy 21% of the time) |

The bit decisions are the same idea in both (pulse vs gap at several fractional timings; dump1090 tries 5 phases, we try 6
start times). The differences: dump1090 checks for a preamble at **every** sample instead of locking onto one burst, and it can
correct a wrong bit.

### 6.4 Estimating two fixes in software first

A hardware change costs a design change, re-verification and a build. So both candidate fixes were first added to the software
model of the card (`analysis/reference_decoder/estimate_features.py`; its "now" row reproduces the card exactly):

- **A, 1-bit error correction:** the CRC-remainder lookup of section 3.5, on all 30 decoders (baseline included).
- **B, second burst context:** a preamble check (4 pulses above the threshold and louder than the quiet slots) at each threshold
  crossing **inside** an open burst; if the second context is free, decode those 290 samples too, and drop messages the first
  context already has.

| Ten full recordings | Baseline | Beamforming | Beamforming vs baseline |
|---|---|---|---|
| Now (= the card) | 192,110 | 219,838 | +14.4% |
| + A | 219,327 (+14.2%) | **242,955 (+10.5%)** | +10.8% |
| + B | 199,663 (+3.9%) | 228,821 (+4.1%) | +14.6% |
| + A + B | 228,075 (+18.7%) | 252,932 (+15.1%) | +10.9% |

- The extra messages are real: 99.6% of A's and 100% of B's come from aircraft also decoded without them.
- The preamble check's strictness barely matters (pulses 1.5×, 2× or 3× louder than the quiet slots).
- **A helps the baseline more than beamforming**, because the four beams already rescue some of the same bursts. With A, the
  beamforming gain is about +11% instead of +14%. Both are reported.

**Decision:** build A. It only touches the end of the burst; the verified streaming part is unchanged. B (+4%) needs a
redesign of the streaming part (a second set of 30 decoders and a scheduler) and goes to future work.

### 6.5 Building A

Described in section 3.5; checks in section 3.8; card result in section 4.7 (identical to software). Alternatives considered:

- Let the card only beamform and send the streams to dump1090 on the CPU (the "N streams" idea, section 9). Easy, but at 2.4 MSPS
  the beam sums are trivial for a CPU, so the FPGA would add little.
- Copy dump1090's per-sample preamble search: that is feature B in another form.

---

## 7. Amplitude weights: ideas from a parallel AoA project

### 7.1 The project

Manavi Chaudhry's repository [SDR-AOA](https://github.com/manavi2005/SDR-AOA) (folder `ie497_adsb_aoa/`) works on the same lab
recordings with a software chain (dump1090 for decoding, Python for the rest) and focuses on angle of arrival. Its reported
results, from its README and experiment log (not re-checked here, except the amplitude idea in 7.2):

- **Antenna geometry from the aircraft themselves:** fitting measured phase to the decoded positions puts antenna 2 about
  3.9 ft east and 10.3 ft south of antenna 1 (about 12 wavelengths), within ~0.3 ft of a hand measurement, and the fit holds
  on a recording 6 days later. This matches what we saw: phase tracks that wrap every 8–15 s (section 1.3).
- **Bearing:** once the 12-wavelength ambiguity is resolved with the decoded ADS-B position, the measured bearing is within
  0.34° of the true one (median, about 2,200 messages). Without the decoded position (blind direction finding) it fails at
  this spacing with two antennas.
- **Spoofing detection:** a likelihood-ratio test of the measured phase against the phase the claimed track predicts
  separates real aircraft from a simulated fixed-location spoofer with AUC 0.97 (simulation).
- **Collision separation:** the two antennas often see an aircraft at quite different strengths (median ratio 0.39), so a
  weight that matches amplitude as well as phase nulls an interfering aircraft far better than a phase-only weight (+16 dB
  median). Scanning 40 amplitude × phase weights recovered 1.56× as many collision-masked messages as 8 phase-only weights
  (15 s, dump1090).
- **Negative results:** subtracting a decoded message's ideal waveform cancels only ~0.9 dB at 2.4 MSPS (pulses are 1.2
  samples long), and a third, separately clocked receiver can't be phase-locked to the pair.

### 7.2 Quick test: amplitude weights on the card's beams

Both projects found that amplitude matters (here, MRC beat phase-only weights by 5.5%, section 5.3), yet the card's four
beams have equal weights. A weight ρ = 2ᵏ is just a shift, so amplitude-weighted beams y = x₁ + ρ·jᵏ·x₂ need no multipliers.
`analysis/explore/amp_weights/` runs the card's exact logic (detector, max + 3/8·min, the design's 6 start times) with
ρ ∈ {1/4, 1/2, 1, 2, 4} × 4 phases, each antenna alone, and the simple sum, on the same 4 scoring recordings × 20 s as the
sweep in section 2.4. Its ρ = 1 beams reproduce the sweep's 16,787 exactly, and recording 084120 matches the card (3,407).

| Beams | Decoders | Messages | vs baseline |
|---|---|---|---|
| Simple sum (built-in baseline) | 6 | 14,598 | baseline |
| 4 phase-only beams | 24 | 16,787 | +15.0% |
| **Card: 4 beams + simple sum** | **30** | **16,981** | **+16.3%** |
| 4 beams + each antenna alone | 36 | 17,722 | +21.4% |
| 8 phase-only beams (every 45°), from section 2.4 | 48 | 17,448 | +19.5% |
| 4 phases × ρ {1/2, 1, 2} | 72 | 18,337 | +25.6% |
| 4 phases × ρ {1/4, 1/2, 1, 2, 4} | 120 | 18,750 | +28.4% |
| 8 phase-only beams × 66 start times, from section 2.4 | 528 | 18,360 | +25.8% |

- **Amplitude beats more phases.** 72 decoders with amplitude weights do as well as 528 phase-only decoders. At 48
  decoders, the best 8 beams from the amplitude set give 18,024 against 17,448 for 8 phases (chosen greedily on the same
  recordings, so slightly optimistic).
- **The cheapest step is decoding each antenna alone:** +12 decoders, +4.4% over the card (16,981 → 17,722). The core already
  computes both antennas' strengths for the simple sum, so it needs no new arithmetic.
- These are also more decoding attempts, but attempts alone can't explain it: the simple sum stops at about 15,650 however
  many start times it gets (section 2.5).
- Not done: full recordings, choosing ρ on separate recordings, the 1-bit correction on top, hardware timing.

**A caveat about the baseline.** The simple sum ignores amplitude, and with antennas this unequal that costs it: picking the
better antenna alone gets 15,188 messages, more than the simple sum's 14,598. A receiver with no beamforming that decodes the
simple sum *and* each antenna alone (18 decoders) gets 16,368, +12.1% over the simple sum. Against that stronger baseline,
the 4 phase-only beams add only +2.6%, the card's beams together with the sum and both antennas +8.8%, and the
amplitude-weighted beams +12% to +13%. So the part of the gain that comes from combining the antennas coherently is about
+9% to +13%, in line with dump1090's +10.4% for the four beams over either antenna (section 6.2). The stronger baseline also
has fewer decoders (18 against 24–42), so some of the remaining difference is still extra attempts. The rest of this report
keeps the simple sum as the baseline, because that is what the card measures.

### 7.3 What it means for this project

- **The next hardware step changes.** Decoding each antenna alone is the cheapest gain left: two more decoder groups (12
  decoders, a 42-bit pass mask), no new arithmetic, +4.4% over the card. Power-of-two amplitude weights come next, as shifts.
  Both beat the second burst context (+4%), more phase shifts and MRC (section 9).
- **It explains the MVDR result.** MRC beat phase-only weights and MVDR turned into MRC as loading grew (section 5): what the
  card's beams lack is amplitude, not adaptivity. Fixed power-of-two weights likely capture most of what MRC adds, without
  estimating anything per burst.
- **The card is halfway to spoofing detection.** Every record already carries the phase sums, at 125× real time. With the
  antenna geometry solved from aircraft positions and the likelihood-ratio test from Manavi's project, the card's output
  could check that each message's measured direction matches its claimed position (addendum 1, A1.2). The 12-wavelength
  ambiguity means this needs the decoded position; it cannot find directions blind.
- **Collision separation needs detection first.** Separating overlapping messages helps only if the detector finds the second
  one, and ours handles one burst at a time (section 6.3). The order is a second burst context, then an amplitude-matched
  null. Subtracting a decoded message's waveform is not worth trying in hardware at 2.4 MSPS (7.1).

---

## 8. Limitations

- **One morning, one site, one antenna pair.** All numbers come from Dec 9 at one location with one antenna geometry. Other
  days, sites, antenna spacings and traffic levels may differ.
- **No independent ground truth.** Messages are counted as real when they pass the 24-bit CRC; the evidence that the extra ones
  are real is consistency (they come from aircraft decoded otherwise), not a reference log.
- **The baseline is our own decoder.** It is weaker than dump1090. The fairest statements are +7.4% at equal decoding attempts
  and +10.4% for dump1090 with 4 beams vs either antenna.
- **The detector handles one burst at a time** and misses overlapping messages (about 18% of dump1090's messages never got a
  burst from us).
- **Offline, not streaming.** The card processes recordings from its memory. The threshold uses the median of the whole recording,
  computed by the host beforehand; a live receiver would need a running estimate. The host's file handling, not the card, set the
  overall speed.
- **The radio clips:** samples reach −2048 and +2047, the 12-bit limits, so some strong signals are clipped.
- **The echo analysis of A53DB2 is a fitted model** that explains only about 60% of the signal energy.
- **The 1-bit correction was checked record by record against software on 20 s only** (identical); the whole-morning
  run with correction was not compared record by record.

---

## 9. Future work

- **Amplitude-weighted beams** (section 7.2): first each antenna alone (12 more decoders, no new arithmetic, +4.4% over the
  card), then ρ ∈ {1/2, 2} (72 decoders in all, +25.6% vs +16.3% now). Shifts only; the strength values grow by a bit or two.
  Confirm on full recordings and with the 1-bit correction first. This likely covers most of what MRC would add.
- **B, second burst context** (estimated +4%), then **separating overlaps**: with a second context, MVDR finally has something
  to do. Estimate R from the samples *before* the second preamble, where only the first message is present. That gives an
  interference-plus-noise covariance, so MVDR would null the first message without cancelling the second. Manavi's
  result (section 7.1) says such a null must match amplitude as well as phase (+16 dB over phase-only).
- **More beams.** The sweep (section 2.4) predicts about +22% at 8 beams × 8 start times (64 decoders; 72 with the simple sum).
  With 8 start times the baseline also improves (15,146), so beamforming's own gain would be about +18%. The current design uses
  1.9% of the chip; the risks are timing at 300 MHz and the ×0.707 multiplications for the 45° beams. Needs 72-bit pass and
  fix masks (a wider record) and new checks.
- **MRC as a fifth beam** (+3.3% on top of the card): estimate the weights from the first 15 samples of each burst (the 2×2
  sums use the same products the core already computes for the phase), delay the stream by 15 samples, and add one more
  combining path with 6 decoders. Needs complex multipliers (DSPs) and a fixed-point 2×2 eigenvector.
- **Ideas from the discussion with Manavi:**
  - a weight-quantization sweep: our 4 beams are 2-bit phase-only weights; how much do 3-bit phases or 2–4 amplitude levels add?
  - **soft bit repair:** the running difference D at each bit decision is a free confidence value. The ADS-B standard
    already describes this (RTCA DO-260A, Appendix I): mark low-confidence bits and try flipping only those. Its
    "conservative" technique corrects messages with at most 12 low-confidence bits spanning no more than 24 bits
    (summarized in [US 8,063,816](https://patents.google.com/patent/US8063816)).
- **N streams to a software decoder** (the prof's idea): the card beamforms and sends N streams to dump1090/readsb. Section 6.2
  shows the benefit (+10% for dump1090). Sending them over the network would need the U55C's network stack.
- **Tracking-aided decoding** (the prof's suggestion): follow each aircraft's carrier frequency offset and phase between messages
  and use it to decode weak messages.
- **On the radio itself** (the prof's suggestion for the next iteration): the lab's radios are upgraded Pluto variants with a Zynq-7020 FPGA (the
  original Pluto has a 7010), and a
  MATLAB-generated HDL block can be dropped into the radio's design. With stock firmware the radio streams only about 50 MB/s
  (upgraded variants 80–100 MB/s), which limits two-channel capture. Beamforming on the radio's FPGA in real time would cut
  the data rate and allow the ADC's full 61 MSPS. Alternatively, buffer 16–32 GB on a host and burst it to the card at full
  PCIe speed.
- **Higher sample rates and other radios:** 4 or 12 MSPS captures (12 MSPS is a whole multiple of both 4 and 2.4), or a
  LimeSDR (if it has two receive channels).
- **Angle of arrival and spoofing detection:** the records already carry the phase sums. With the receiver location and antenna
  geometry, an aircraft's reported positions predict its phase track, and a mismatch would flag a spoofed position. Manavi's
  project (section 7.1) has the missing pieces in software: the antenna geometry solved from aircraft positions and a
  likelihood-ratio test (AUC 0.97 in simulation). Running that test on the card's per-message phase sums would give a
  real-time integrity check. Relevant to
  the GNSS-interference incidents in addendum 1 (A1.2).
- **Storage:** in a quick test on part of one recording (scratch script, not in the repo), a simple block bit-width packing
  compressed the IQ 2.13× (plain 12-bit packing 1.33×; zstd 1.64×; byte-shuffle + zstd 1.89×; entropy bound 2.27×). It is
  fast and FPGA-friendly, and decompressing on the CPU needs no card rebuild.
- Validation on other days and at other sites.

---

## Addendum 1. Aviation incidents, December 2024 – December 2026

Compiled on 18–19 December 2026 from web sources: investigators' own documents where they could be read (NTSB, Kazakhstan's
interim statement), otherwise major news outlets. Each entry links its sources. Most investigations are still open, and
preliminary findings can change. Death tolls are as reported by the sources linked.

ADS-B only works if three things work: the aircraft (or vehicle) transmits, its satellite position (GNSS, e.g. GPS) is
right, and the ground system that receives and distributes the data is up. The incidents below include failures of all
three. The end of the addendum says what they mean for this project.

**Overview.** The events are grouped by what failed:

- **A1.1 Transponders, ADS-B and collision alerts:** the midair collision at Reagan National (Jan 2025), false TCAS alerts
  at Reagan National (Mar 2025), and the LaGuardia collision with a fire truck (Mar 2026).
- **A1.2 Satellite navigation (GNSS) interference:** the medevac crash in New Mexico during military GPS jamming (May 2026),
  Azerbaijan Airlines 8243 (Dec 2024), and GNSS interference in Europe.
- **A1.3 Air traffic control outages:** Newark approach control (Apr–May 2025), the shutdown flight cuts (Nov 2025), the
  Northeast fiber cut (Sep 2026), the nationwide ground stop (Nov 2026), and the LAX radar outage (Dec 2026).
- **A1.4 Other major accidents** of the period, in one table, from Jeju Air 2216 (Dec 2024) to the Amazon Air freighter at
  Miami (Sep 2026).
- **A1.5** says what they mean for this project.

### A1.1 Transponders, ADS-B and collision alerts

**Midair collision at Reagan National, Washington DC, 29 January 2025: 67 killed.** American Eagle Flight 5342, a regional
jet landing at Reagan National, collided at night over the Potomac River with an Army UH-60L Black Hawk (call sign PAT25).
All 64 people on the airplane and the 3 helicopter crew died.

- **NTSB findings** (board meeting 27 Jan 2026; 74 findings, 50 recommendations): the FAA's helicopter route design near the
  airport "failed to provide procedural separation between helicopters and fixed-wing aircraft". The investigation also cited
  reliance on visual separation and the use of separate radio frequencies for helicopters and airplanes, and found that
  "neither aircraft was equipped with collision avoidance technology capable of providing effective alerts in the
  low-altitude environment where the accident occurred."
  ([NTSB press release](https://www.ntsb.gov/news/press-releases/pages/nr20260127.aspx))
- **ADS-B** (NTSB board presentation): "PAT25 was not transmitting ADS-B Out during accident flight, but had active
  transponder." The helicopter had no history of transmitting ADS-B Out, and 7 other UH-60Ls of the same battalion had not
  transmitted it since 2023: an "incorrect transponder setting" was the cause, and the unit was unaware of the problem on all
  8 helicopters, since its procedures did not require a recurring check. Its procedures also told crews not to broadcast
  ADS-B Out on missions (an FAA exemption for sensitive missions), sending only the Mode 3/A/C squawk code and altitude.
  The missing ADS-B Out was "not a factor for altitude information received by ATC".
  ([NTSB presentation](https://www.ntsb.gov/investigations/Documents/6_Helicopter%20Operations%20Presentation.pdf))
- **ADS-B In:** a collision avoidance system that used ADS-B In "could have provided the crew of flight 5342 with the first
  alert regarding the helicopter 59 seconds before collision" ([NTSB](https://www.ntsb.gov/news/press-releases/pages/nr20260127.aspx)).
- **Follow-up law:** Congress passed the **ROTOR Act** in December 2026 (Senate unanimously, then the House 413–9 on 16 Dec).
  It requires ADS-B In by the end of 2031 on aircraft that must carry ADS-B Out, and narrows the military exemption from
  ADS-B Out. As of 18 Dec 2026 it awaits the President's signature.
  ([AVweb](https://avweb.com/aviation-news/congress-passes-rotor-act/),
  [General Aviation News](https://generalaviationnews.com/2026/12/18/congress-sends-rotor-act-to-president-with-ga-ads-b-in-path/),
  [Fox News](https://www.foxnews.com/politics/house-overwhelmingly-sends-aviation-safety-bill-trumps-desk-9-lawmakers-voting-no))

**False TCAS alerts at Reagan National, 1 March 2025.** TCAS is the airborne collision-avoidance system; it interrogates
other aircraft's transponders on 1030 MHz and receives their replies on 1090 MHz, the channel ADS-B uses. At least 12 crews
inbound to Reagan National reported apparent false TCAS alerts, and three flights went around
([CBS News](https://www.cbsnews.com/news/dc-airport-false-collision-alerts/)). At a Senate hearing on 27 March 2025, Senator
Ted Cruz said the alerts were caused by Secret Service and Navy testing of counter-drone technology near the airport, on the
same spectrum band as TCAS, and that the FAA had warned the agencies against using it; FAA officials agreed with his account
([Flying](https://www.flyingmag.com/false-alerts-dca-cause/),
[AP](https://www.yahoo.com/news/secret-navy-counter-drone-technology-152318431.html)). The Secret Service said it did no
drone-system testing in the capital region on 1 March
([Flying](https://www.flyingmag.com/secret-service-denies-involvement-in-false-tcas-alerts/)).

**Air Canada Express 8646 hits a fire truck at LaGuardia, New York, 22 March 2026: 2 killed.** A Jazz Aviation CRJ900 from
Montreal with 76 people aboard was landing on runway 4 at night when it struck a Port Authority fire truck that the tower
had cleared to cross the runway on the way to an unrelated emergency. Both pilots died; 39 people were injured.

- **NTSB preliminary report** (April 2026): the truck had no transponder, so the tower's surface surveillance system (ASDE-X)
  could not reliably determine its position; the system did not predict the conflict and gave no audible or visual alert
  ([AP/PBS](https://www.pbs.org/newshour/nation/2-laguardia-controllers-were-fired-for-leaving-early-on-night-jet-struck-truck-memo-shows)).
  ASDE-X showed two radar targets at the intersection instead of the seven response vehicles
  ([AeroTime](https://www.aerotime.aero/articles/la-guardia-crash-air-canada-fire-truk-ntsb-report)). The truck crew heard
  the controller's "stop, stop, stop" but did not realize it was meant for them
  ([CBC](https://www.cbc.ca/news/world/ntsb-laguardia-crash-preliminary-report-fire-truck-stop-stop-stop-9.7175074)).
- **Controllers:** a DOT inspector general memo made public on 16 Dec 2026 said two controllers who had left the tower before
  the end of their shifts that night were fired
  ([AP/PBS](https://www.pbs.org/newshour/nation/2-laguardia-controllers-were-fired-for-leaving-early-on-night-jet-struck-truck-memo-shows));
  on 18 Dec the controllers' union said they received 30-day suspensions instead
  ([Flying](https://flyingmag.com/controllers-suspended-not-fired-following-fatal-laguardia-collision)).
  More: [Wikipedia](https://en.wikipedia.org/wiki/Air_Canada_Express_Flight_8646).

### A1.2 Satellite navigation (GNSS) interference

An ADS-B position report is whatever the aircraft's GNSS receiver says. Jamming takes the position away; spoofing makes
the aircraft broadcast a false one.

**Medevac crash in the Capitan Mountains, New Mexico, 14 May 2026: 4 killed.** A Trans Aero MedEvac Beechcraft King Air
was flying at night from Roswell to Ruidoso to pick up a patient; the two pilots and two medical crew died
([Stars and Stripes](https://www.stripes.com/theaters/us/2026-08-05/ntsb-medevac-crash-gps-jamming-22466131.html),
[IEEE Spectrum](https://spectrum.ieee.org/gps-crash-probe)).

- **NTSB preliminary report**, as reported: shortly after takeoff a pilot told air traffic control they had lost GPS, and
  three other crews also reported problems. A controller asked the military at nearby White Sands Missile Range to halt its
  GPS interference testing; it paused for a few minutes and resumed after the controller reported that the plane had a
  visual fix on its destination. The aircraft crashed about 5 minutes later
  ([IEEE Spectrum](https://spectrum.ieee.org/gps-crash-probe)). The crew had been told before the flight that the military
  would be testing GPS jamming in the area
  ([The National](https://www.thenationalnews.com/future/technology/2026/08/06/gnss-jamming-gps-jamming-us-military/)).
- **ADS-B:** at takeoff the aircraft's ADS-B reported position and altitude every 2–3 seconds; in range of the jamming,
  only about once a minute ([IEEE Spectrum](https://spectrum.ieee.org/gps-crash-probe)).
- **Cause:** not determined. An NTSB spokesperson said it would be "premature to characterize the significance of GPS
  jamming" ([IEEE Spectrum](https://spectrum.ieee.org/gps-crash-probe),
  [AVweb](https://avweb.com/aviation-news/military-gps-jamming-medevac-crash/)). Some outlets state the causal link more
  strongly than the NTSB does.

**Azerbaijan Airlines 8243, Grozny → Aktau, 25 December 2024: 38 of 67 killed.** An Embraer 190 flying from Baku to
Grozny. Near Grozny it "was exposed to GPS jamming and spoofing": its ADS-B carried no GPS data from 08:25 to 08:37
(Azerbaijan time) and wrong positions from 08:37 to 08:40
([Flightradar24](https://www.flightradar24.com/blog/flight-tracking-news/major-incident/azerbaijan-airlines-e190-crashes-near-aktau/)).
The aircraft was damaged, flew across the Caspian Sea and crashed near Aktau, Kazakhstan. On 9 October 2025 President
Putin said Russian air defenses were to blame
([AP/PBS](https://www.pbs.org/newshour/world/putin-says-russian-air-defenses-were-to-blame-for-azerbaijani-jets-crash-last-year-killing-38)).
Kazakhstan's interim statement (25 Dec 2025) attributes the damage to striking elements of a warhead whose origin could not
be established; the final report is pending
([Xinhua](https://english.news.cn/asiapacific/20251226/dd0c16fe10f444ab87a407532d1a062b/c.html)).

**GNSS interference in Europe.** Lithuania's aviation regulator logged 169 pilot reports of GPS jamming in January 2026 and
118 in February ([LRT](https://www.lrt.lt/en/news-in-english/19/2862230/gps-jamming-incidents-reported-by-pilots-continue-in-lithuania-regulator-says)).
On 31 August 2025 the European Commission confirmed that GPS jamming affected the plane carrying its president, Ursula von
der Leyen, on approach to Plovdiv, Bulgaria; Bulgarian authorities suspected Russia, and the plane landed safely
([Al Jazeera](https://www.aljazeera.com/news/2025/9/1/russia-suspected-of-jamming-navigation-on-eu-leaders-plane-above-bulgaria)).
The widely repeated detail that it landed "using paper maps" was disputed
([Meduza](https://meduza.io/en/feature/2025/09/03/ursula-s-paper-trail)).

### A1.3 Air traffic control outages

**Newark approach control, 28 April 2025 (and 9 May 2025).** Controllers at the Philadelphia approach facility (TRACON), which
took over Newark's airspace in 2024, lost radar and radio contact with the aircraft they were handling for nearly 90 seconds
([Bloomberg via Fortune](https://fortune.com/article/newark-radar-failure-left-air-traffic-controllers-blind-for-90-seconds/)).
CNN reported that the radar feed is processed at an FAA facility on Long Island and sent to Philadelphia over copper
telecommunication lines ([CNN via Yahoo](https://www.yahoo.com/news/inside-multi-day-meltdown-newark-050050308.html)). A
second outage of about 90 seconds followed on 9 May 2025
([Flying](https://www.flyingmag.com/newark-airport-suffers-another-90-second-radar-outage/)). Several controllers took trauma
leave, and United cut 35 daily round trips at Newark.

**Shutdown flight cuts, November 2025.** During the government shutdown that began on 1 October 2025, with controllers
working unpaid, the FAA ordered up to 10% traffic reductions at 40 high-volume airports from 7 November, citing fatigue and
staffing ([NPR](https://www.npr.org/2025/11/07/nx-s1-5601586/flight-cuts-government-shutdown),
[Axios](https://www.axios.com/2025/11/05/flights-delays-airports-cancellations-faa)).

**Northeast, 21 September 2026.** The Philadelphia TRACON lost its primary communications circuit; when controllers switched
to the backup, they found its fiber-optic cable had been cut (FAA Administrator Bryan Bedford). Transportation Secretary Sean
Duffy first blamed an Amtrak crew. Amtrak said it happened on NJ Transit property with an NJ Transit contractor; NJ Transit
said a construction crew on one of its projects between New Brunswick and North Brunswick cut the cable; Verizon, which owns
it, said contractors dug it up. Newark, Philadelphia and Teterboro had ground stops and delays spread to JFK and LaGuardia;
Newark alone had 282 cancellations
([Fox Business](https://www.foxbusiness.com/economy/faa-grounds-flights-major-northeast-airports-fiber-line-cut),
[Newsweek](https://www.newsweek.com/hundreds-of-flights-impacted-at-major-us-airports-over-equipment-failure-12469404)).

**Nationwide ground stop, 13 November 2026.** Telecommunication failures hit radio frequencies and radar feeds at 17 of the
22 en-route control centers (first reported as all) and at several approach facilities. The FAA stopped all flights
nationwide from about 3:54 p.m. Eastern for about four and a half hours: nearly 8,000 cancellations and more than 10,000
delays. Secretary Duffy said a newly installed router at a radio site in El Dorado, Arkansas began flooding the network with
connection attempts and overloaded older routers, and that a second router in Amarillo, Texas also contributed; the new
routers were part of the contractor's copper-to-fiber conversion. As of 17 November the root cause had not been determined
([Wikipedia](https://en.wikipedia.org/wiki/2026_FAA_nationwide_ground_stop),
[CNN](https://www.cnn.com/2026/11/13/us/live-news/flights-ground-stop-faa)).

**Los Angeles, 18 December 2026.** A partial radar outage made the FAA stop flights to LAX on Friday evening, from 6:11 to
7:29 p.m. local time according to FAA advisories. The FAA said the equipment appeared to be working but was still being
tested and that another ground stop was possible. Early reports did not say how many flights were affected
([ABC7](https://abc7.com/post/lax-ground-stop-partial-radar-outage-prompts-faa-issue-los-angeles-international-airport/20177229/),
[Reuters via U.S. News](https://www.usnews.com/news/top-news/articles/2026-12-18/faa-imposes-ground-stop-at-los-angeles-airport-over-radar-outage)).

### A1.4 Other major accidents

| Date | Flight, aircraft | Where | Killed | What is known | Sources |
|---|---|---|---|---|---|
| 29 Dec 2024 | Jeju Air 2216, Boeing 737-800 | Muan, South Korea | 179 of 181 | Bird strike, belly landing, hit a concrete embankment beyond the runway end. Interim findings, reported but not published, say the crew shut down the less damaged engine; families reject this. A government-commissioned study found the deaths might have been avoided without the concrete structure. Final report not yet published | [Bloomberg](https://www.bloomberg.com/news/articles/2025-01-27/south-korea-s-preliminary-jeju-air-crash-report-focuses-on-bird-strike), [AeroTime](https://www.aerotime.aero/articles/victims-families-block-report-citing-wrong-engine-shutdown-in-jeju-air-crash), [SCMP](https://www.scmp.com/news/asia/east-asia/article/3339343/jeju-air-crash-man-made-179-deaths-may-have-been-avoided-report-finds) |
| 31 Jan 2025 | Med Jets air ambulance, Learjet 55 | Philadelphia | 7 (6 aboard, 1 on the ground) | Crashed into a neighborhood shortly after takeoff | [PBS](https://www.pbs.org/newshour/nation/medical-transport-plane-crashes-in-philadelphia-neighborhood-killing-all-6-aboard), [Yahoo](https://www.yahoo.com/news/philadelphia-mayor-confirms-7-dead-160600137.html) |
| 6 Feb 2025 | Bering Air 445, Cessna 208B | Near Nome, Alaska | 10 | Disappeared from radar before arrival; wreckage found 34 miles from Nome | [Khaleej Times](https://www.khaleejtimes.com/business/aviation/deadly-aviation-incidents-2025-air-india-plane-crash) |
| 17 Feb 2025 | Delta Connection 4819, CRJ900 | Toronto | 0 of 80 (21 to hospital) | Flipped onto its roof on landing | [NPR](https://www.npr.org/2025/02/18/nx-s1-5300158/a-delta-air-lines-jet-flipped-over-while-landing-in-toronto-all-80-aboard-survived) |
| 12 Jun 2025 | Air India 171, Boeing 787-8 | Ahmedabad, India | 260 (241 of 242 aboard, 19 on the ground) | Preliminary report: both engines' fuel control switches moved from RUN to CUTOFF about a second apart, just after liftoff. Final report overdue; India's Supreme Court ordered it filed under seal (Dec 2026) | [NBC](https://www.nbcnews.com/world/asia/fuel-switches-cut-air-india-plane-crashed-preliminary-report-says-rcna218208), [Air Journal](https://www.air-journal.fr/en/2026-12-17-air-india-flight-171-crash-indias-supreme-court-demands-that-the-aaibs-final-report-be-submitted-in-a-sealed-envelope-before-any-publication-5282024.html) |
| 24 Jul 2025 | Angara Airlines, An-24 | Near Tynda, Russia | 48 | Crashed on approach | [TASS](https://tass.com/world/2067229) |
| 4 Nov 2025 | UPS 2976, MD-11F | Louisville, Kentucky | 14–15 (3 crew, 11–12 on the ground; sources differ) | Left engine and pylon separated on takeoff; fatigue cracks in the pylon's rear mount. MD-11s were grounded (FAA emergency directive) | [NTSB](https://www.ntsb.gov/investigations/Pages/DCA26MA024.aspx), [FreightWaves](https://www.freightwaves.com/news/ntsb-links-fatigue-cracks-to-fatal-crash-of-ups-cargo-jet) |
| 27 Feb 2026 | Bolivian Air Force C-130 carrying banknotes | El Alto, Bolivia | at least 20 (later reports higher) | Left the runway in a hailstorm onto a road and hit vehicles | [Al Jazeera](https://www.aljazeera.com/news/2026/2/28/bolivian-military-plane-carrying-banknotes-crashes-near-capital-killing-20) |
| 23 Mar 2026 | Colombian Air Force C-130H | Puerto Leguízamo, Colombia | at least 66 | Crashed shortly after takeoff; no sign of an attack | [NPR](https://www.npr.org/2026/03/24/g-s1-114924/at-least-66-killed-in-military-plane-crash-in-colombia-head-of-armed-forces-says) |
| 6 Sep 2026 | Amazon Air Boeing 767-300 freighter (operated by 21 Air) | Miami | 5, all on the ground | Overran the runway landing from San Juan and hit a van carrying a cleaning crew; the pilots were among 5 injured. Cause under investigation | [NBC Miami](https://www.nbcmiami.com/news/local/video-appears-to-show-crashed-amazon-plane-on-runway-at-mia/3855448/), [CNN](https://www.cnn.com/2026/09/07/us/amazon-cargo-plane-crash-how) |

### A1.5 What this means for this project

- **A receiver cannot see a silent transmitter.** PAT25 sent no ADS-B for years because of a transponder setting, and the
  LaGuardia truck had no transponder at all. No receiver, ours included, would have received a position from either.
- **A valid CRC is not a true position.** Spoofed or jammed aircraft still send messages that pass the CRC: Azerbaijan 8243
  broadcast wrong positions, and the King Air's position reports thinned to about one a minute. Two antennas give a direction
  for every message (each record carries the phase sums), which could be checked against the position the message reports
  (section 9).
- **Shared channel.** TCAS replies and ADS-B share 1090 MHz, so anything that disturbs that band, like the transmissions
  blamed for the DC alerts, affects both.
- **Ground surveillance is the hardest case.** The LaGuardia collision happened on the airport surface, where echoes are
  worst. That is where beamforming helped most here: +17.6% messages from aircraft on the ground, and 0 → 78 messages for
  A53DB2 (section 4.6).
- **More reliance on ADS-B.** If the ROTOR Act becomes law, aircraft that must transmit ADS-B will also have to receive it
  by 2031, so more of the traffic picture will come from the 1090 MHz link this project decodes.

## Addendum 2. Alpha max beta min: full table

Messages relative to |I| + |Q| (check recordings, 20 s each, 3× threshold, 4 beams, 6 start times):

| β/α | Decoder only | Decoder + detector |
|---|---|---|
| 1 (= \|I\| + \|Q\|) | baseline | baseline |
| 0 (max only) | +0.1% | −0.4% |
| 1/4 | +2.6% | +3.5% |
| **3/8 (chosen)** | **+3.3%** | **+4.3%** |
| 1/2 | +3.0% | +4.0% |
| 5/8 | +2.7% | +3.7% |
| 3/4 | +2.2% | +2.9% |
| Exact √(I² + Q²) | +3.3% | +4.5% |

- Only the ratio matters, because strengths are only compared.
- The textbook pair α = 0.96043, β = 0.39782 (ratio 0.414) was not tested; it would need a DSP or about 3 adders against 1 for
  3/8, for at most about 0.2 points.
- Fallback if timing were tight: 1/2 (one adder less), −0.3 points.

## Addendum 3. Other experiments

| Experiment | Question | Finding |
|---|---|---|
| `explore/one_message` | Decode one message by hand | Preamble → bits → CRC works on A313BF (DF17); one channel's phase drifts ~200° per message |
| `explore/coherence_check` | Are the two channels in step? | Zero lag, correlation ~0.92 |
| `explore/phase_cancel` | Is the phase *difference* steady? | Yes: −89° ± 5° for A313BF vs ~170° drift per channel |
| `analysis/decoder` | Python reference decoder (pyModeS) | After the gap fix: 11,623 messages, 92 aircraft, 2,955 positions on recording 1; about 50 s per 104 s recording |
| Phase engine (`matlab/early_experiments`) | Can the FPGA measure each message's phase? | 99.4% of messages matched, median phase error 0.67° (after adding a 5 µs gap close and a minimum length) |
| Lane experiment | How many start times? | Even spacing levels off near 90% of a dense 61-lane search; 4 + 4 shifted lanes reach 95% (section 2.2) |
| Preamble qualifier in the detector | Does requiring preamble pulses help? | No: ≥3 pulses 85.7%, ≥2 94.1%, off 94.0% → removed |
| MathWorks HDL ADS-B example | Reuse it? | No: built for 4 MSPS (ours is 2.4) and one antenna stream; its max + 0.4·min supports our formula; 251 MHz on a Zynq for a much simpler design |
| First hardware-style sweep with \|I\|+\|Q\| | Superseded by the 3/8 sweep | Threshold 6× → 3× alone +51%; 4 beams × 6 re-picked start times +76% |
| Compression test (part of one recording) | Can recordings be stored smaller and decoded quickly? | Block bit-width 2.13× (section 9) |

## Addendum 4. Repository structure

```
REPORT.md, DIARY.md (dated log)
analysis/
  explore/                  experiments, one folder each, README = why / found / how to run
    coherence_check/  one_message/  phase_cancel/
    beamforming/            first beamforming test
    hw_sweep/               the FPGA's logic in Python: threshold × beams × start times
    alpha_max_beta_min/     strength formula
    a53db2_echo/            why the baseline misses A53DB2 (echoes)
    amp_weights/            amplitude-weighted beams (section 7.2)
  decoder/                  Python reference decoder (pyModeS)
  plots/                    plots from decoder CSVs
  baseline_vs_beamforming/  compare.py (software model of the card), report.py, gain_breakdown.py,
                            mvdr.py + mvdr_report.py, example.py (A53DB2 figure)
  reference_decoder/        dump1090 runs (streams.py, union.py, run.sh), estimate_features.py
  results/                  outputs (not in git)
matlab/
  beamform/                 the design: simple + pipelined versions, run / check / Verilog generation scripts
  original/                 first design (no beamforming)
  early_experiments/        phase engine etc.
  lane_rom.m, syn_rom.m, read_iq.m   shared tables and reader
  codegen/, results/        generated Verilog, MATLAB outputs (not in git: contain raw IQ)
kernel/                     card kernel: HLS reader/writer, Verilog shell, copy of the generated core,
                            packaging, link config, server build script, test benches (tb/)
host/                       adsb_host.py (pyxrt)
server/                     build and log-collection scripts for the lab servers
vivado/                     out-of-context place-and-route scripts
```

Raw recordings, generated Verilog with test vectors (they contain raw IQ), build outputs and result CSVs are not in git.

## Addendum 5. How to reproduce

**Data:** the Dec 9 session folder on the lab NFS share (`/mnt/14tbhft09_rfcap/20261209T082030.830621876`), or the Box copy.
File names are `sessionStart_chunkStart_chunkEnd_rxN.dat`.

**Software model of the card, baseline vs beamforming** (one recording ≈ 1 minute):

```bash
ls adsb/dec09/*_rx1.dat | xargs -P 3 -I{} python3 analysis/baseline_vs_beamforming/compare.py analysis/results/baseline_vs_beamforming {}
python3 analysis/baseline_vs_beamforming/report.py analysis/results/baseline_vs_beamforming
python3 analysis/baseline_vs_beamforming/gain_breakdown.py analysis/results/baseline_vs_beamforming
```

**MVDR, dump1090, feature estimates:**

```bash
python3 analysis/baseline_vs_beamforming/mvdr.py OUT RX1.dat [SECONDS];  python3 analysis/baseline_vs_beamforming/mvdr_report.py OUT
git clone https://github.com/flightaware/dump1090 && make -C dump1090 RTLSDR=no BLADERF=no HACKRF=no LIMESDR=no SOAPYSDR=no
analysis/reference_decoder/run.sh dump1090/dump1090 RX1.dat WORK_DIR [SECONDS]     # needs ~6 GB in WORK_DIR per full recording
python3 analysis/reference_decoder/estimate_features.py OUT RX1.dat [SECONDS]
```

**MATLAB checks and Verilog** (MATLAB on Windows, called from WSL; see `matlab/beamform/README.md`):

```bash
M="/mnt/c/Program Files/MATLAB/R2026b/bin/matlab.exe"
D="cd('<Windows path to the repo>\matlab\beamform')"
"$M" -batch "$D; run_beamform_hdl"                 # simple version, 20 s of 082030
"$M" -batch "$D; PIPE = true; run_beamform_hdl"    # pipelined version (~11 min)
python3 analysis/baseline_vs_beamforming/compare.py analysis/results/fix_check adsb/dec09/*_20261209T082030.*_rx1.dat 20
python3 matlab/beamform/check_vs_compare.py matlab/results/beamform_pipe_20s.csv analysis/results/fix_check/082030.csv
"$M" -batch "$D; gen_beamform_hdl"                 # Verilog; then copy it to kernel/adsb_beamform_pipe.v
```

**Card build and run** (`server/README.md`):

```bash
# build server, inside tmux
cd <your clone> && git pull && ./server/run.sh hw          # ~40 min; progress: cat build/hw/STATUS
# card server
source /opt/xilinx/xrt/setup.sh && xrt-smi examine -r dynamic-regions      # card free?
python3 host/adsb_host.py adsb_hw.xclbin OUT_DIR RX1.dat [RX1.dat ...] [--seconds S] [--check SOFTWARE_CSV_DIR]
```

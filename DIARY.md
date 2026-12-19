# Diary

## 2026-12-11
- Read prof's instructions. Project = HDL Coder beamforming on U55C using ADS-B IQ. MJPEG = side task (unclear).
- Learned: beamforming here is receive-side; ADS-B positions give ground truth.
- Beast log is Nov 19 → can't be ground truth for Dec 8/9 IQ.
- rclone set up (remote `box:`). Downloaded 10 Dec 9 pairs (every 12th chunk) → `adsb/dec09/`.
- Drafted message to prof (scope, antenna geometry, U55C access, data transfer, deadline).
- ⚠ WSL disk is backed by C: (~93 GB free); `df` shows 895 GB, which is wrong. Don't bulk download.

## 2026-12-13
- Went through HDL Coder getting-started material. U55C part is not in the Workflow Advisor list → use a nearby part for estimates.
- `hdlset_param` is Simulink-only; for MATLAB functions use `coder.config('hdl')`.
- TODO: check whether MATLAB-to-HLS supports Vitis HLS.

## 2026-12-14
- Coherence check (`analysis/explore/coherence_check/coherence_check.py`): rx1/rx2 are coherent. 0 lag, ρ≈0.92, ~2.7° in-burst drift.
- Created ARCHITECTURE.md and DIARY.md.
- Next: Python decoder (pyModeS) → per-aircraft phase → calibration.
- Reminder: did prof reply? Need receiver location + antenna geometry for step 4.
- Hand-decoded one ADS-B msg (`analysis/explore/one_message/one_message.py` → `one_message.png`): ICAO A313BF, DF17 TC11, CRC ok. Demod = preamble + 1st-vs-2nd half per µs.
- Note: single-channel phase drifts (~200°/msg, Tx freq offset) → only rx1·conj(rx2) is meaningful.
- `analysis/explore/phase_cancel/phase_cancel.py` → `phase_cancel.png`: per-channel drift ~170°/msg, rx1·conj(rx2) flat at −89° ±5° for A313BF. Cancellation confirmed.
- Installed pyModeS 3.7 (v3 API: `pyModeS.decode` / `PipeDecoder`; v2 `pms.adsb.*` is gone).
- `analysis/decoder/decode_pair.py`: chunk → CSV (ICAO, alt, lat/lon, phase, rho, SNR). Chunk 1: 29.8k bursts → 3,636 DF17 from 53 aircraft, 908 with position, ~50 s runtime.
- ⚠ Finding: per-aircraft phase forms smooth tracks wrapping 360° every 8–15 s (A313BF ≈ 8 wraps/104 s) → **antenna baseline is several meters, not λ/2**. Wide-baseline interferometer: AoA is ambiguous, resolve with tracking + ADS-B positions. Stationary source ABB5BF flat at ~110° → hardware stable.
- Ask prof: were the antennas meters apart?
- Reorganized analysis/ into explore/ decoder/ plots/ results/, each with a README. Deleted test_10s.csv (subset of chunk01).
- Fixed decode_pair.py bugs from review: stray `"samp le"` KeyError (typo appeared after the chunk01 run), useless diff-dedup removed, block-edge dead zone (pre-roll), crash on zero decodes. Documented: overlapping replies, raw phase. Regenerated chunk01.csv.

## 2026-12-14 (hardware path)
- MATLAB R2026b (Windows) callable from WSL in batch mode. Toolboxes: HDL Coder, Fixed-Point Designer, MATLAB Coder, Simulink. **No** DSP/DSP HDL/Signal/Phased/Stats toolboxes. Vivado + Vitis HLS 2024.1 in C:\Xilinx.
- HW scope decision (proposed): FPGA = streaming phase engine (burst gate + Σ rx1·conj(rx2)); demod/CRC/position stay on host. Stage 2 = demod+CRC on chip, Stage 3 = CORDIC atan2.
- `matlab/early_experiments/phase_engine.m` (float, HDL-style). v1 matched 76%: single noise samples opened windows. +preamble qualifier → 85%. +gap close (3.3 µs) and min length 60 µs → **99.4% matched, median phase err 0.67°**.
- Reminder: MATLAB sample loop ≈ 7 µs/sample (5 s of data ≈ 80 s).
- Next: fixed-point types → HDL Coder codegen → Vivado synth estimate (nearby VU+ part).

## 2026-12-14 (lane experiment)
**Why the experiment, in brief:**
- Samples (every 0.417 µs) don't line up with bits (every 1 µs), and a message can start anywhere between two samples.
- To read the bits, the decoder must guess *where* the message starts, to a fraction of a sample. A wrong guess → wrong bits → CRC fails.
- Python tries 41 guesses per burst. In hardware, each guess = one "lane" (small demod + CRC running on the live stream).
- Measured: real starts fall within about −0.7…+1.0 samples of the burst onset, and any guess within about 0.7 samples of the truth works.
- So a few lanes should be enough. **Experiment: decode with 1, 2, 3 … 8 lanes and count how many golden messages survive. Pick the smallest number that keeps about 99%.**
- Uses the hardware-style detector onsets and |I|+|Q| magnitude (what the FPGA will actually use), not Python's.
- Also: widened the Python search to −3…+2 samples (10 messages hit the old +1 edge) and regenerated the golden CSV.
- Golden regenerated with the wider search: 3,658 msgs (+22), 54 aircraft.
- 20 s HW-style detector run: 98.6% golden matched, phase median 0.66°.
- **Surprise:** MATLAB lane decoding finds about 2.7× more CRC-valid DF17 than Python golden (1,768 vs 656 in 20 s; 63 vs 33 aircraft; no duplicates). Python likely merges back-to-back messages into one burst and decodes only the first. → **Golden is incomplete; fix the Python segmentation.** Until then, measure against "dense" (61-lane) decodes.
- Lane placement must be measured relative to the *HW* onset: valid starts at −1.1…+0.5 samples (Python onset differs by ~0.5). Plus a small group ~2.4 earlier (triggered on preamble pulse 2).
- **Lane results (% of dense decodes):** 1→58, 2→78, 3→90, **4→93**, 5→94, **6→95**, 8→95. Plateau ~95%. The remaining ~5% need many tries (weak messages). Better fixed by smarter demod (e.g. 1-bit error correction) than by more lanes.
- Proposed: 6 lanes spanning −1.1…+0.5 (cheap). Revisit after error correction.
- **Bug found (both detectors):** I'd assumed the longest silence in a message was 2 µs. Actually there's a **3 µs gap between preamble end (5 µs) and first data pulse (8 µs)** = 7.2 samples. Python split bursts at > 7 samples → about half of all messages lost (preamble split off, start search never reached back). MATLAB GAP_MAX = 8 was borderline.
  - Fix: gap limit 5 µs (12 samples) in both. Python golden chunk 1: **3,658 → 11,623 msgs, 54 → 92 aircraft, 914 → 2,955 positions.**
  - Merging back-to-back messages was NOT the cause (only 5% of bursts > 130 µs).
  - ⚠ `results/chunk01.png` / `chunk01_detail.png` predate the fix (stale). Regenerate.
  - Lesson: check protocol timing assumptions against the spec, not memory.
- MATLAB GAP_MAX 8 → 12 too. Detector vs new golden (2,211 msgs/20 s): qualifier ≥3 → 85.7%, ≥2 → 94.1%, **off → 94.0%** → qualifier removed (default 0). Remaining misses are weak (SNR ~16 dB vs 23.5).
- Lane experiment (qualifier off): even spacing plateaus at ~90% of dense; **4 lanes + same 4 shifted −2.4 samples → 95%** (weak msgs trigger on preamble pulse 2). **Decision: 8 lanes (4+4).** HW-style decode recovers 88.6% of golden, + finds ~90 golden misses.
- Possible later gains: tune the threshold, 1-bit error correction.
- Rewrote ARCHITECTURE.md: signal facts, design-decision table, end-to-end flow, prof Q2 (beamforming = interferometric AoA?).
- `matlab/original/adsb_pipeline.m`: full streaming float pipeline (detector, 8 lanes, bit-serial CRC, phase). No delay line needed (lanes only read data bits, from 8 µs on). Works first run. 5 s: 527 records, 86.8% golden, +20 extra, phase 0.47° median.
- Next: lane weights → ROM (mod-12 pattern), fixed point, test vectors.
- Pipeline 20 s: 2,007 records, 87.3% of golden (1,931/2,211) + 76 not in golden; phase median 0.46°, p95 2.5°. All 2,007 match lane_experiment 4+4 (2,048; the 41 difference is from the different detector window).

## 2026-12-14 (integer / HDL-ready model)
- Insight: everything can be exact integers. Inputs are 12-bit ints, and all lane boundaries are multiples of 0.1 sample, so half-bit weights are integer tenths 0–10. The pattern repeats every 12 samples (= 10 half-bits) → per-lane 12-entry ROM (`matlab/lane_rom.m`, via `coder.const`).
- `matlab/original/adsb_pipeline_hdl.m`: integer version with ROM lanes, p/q counters (r mod 12, r div 12) instead of division. Bit widths documented in the header (trim later).
- Bugs on the way: (1) CRC poly typed as decimal from memory → 0xFFF009 → zero records. Fixed (16774153 = 0xFFF409). (2) Test script: `[uint32, int64, ...]` concatenation casts to uint32 → negative accumulators became 0. Model fine.
- Float model is the *inexact* one at 15 exact-boundary cases (1.2 not exact in binary) → the integer model is now the reference.
- 5 s: 527/527 records identical (onset, lane, message bits). Accumulator recheck pending.
- MATLAB runs the integer model ~4× slower than float (~110 µs/sample). Use short windows for test vectors.
- Rerun: 527/527 identical incl. all accumulators → **integer model = float model exactly** (except the 15 float boundary cases, none hit here).
- HDL Coder (`matlab/original/gen_hdl.m`, `tb_adsb_pipeline_hdl.m`): Verilog generated first try, 0 errors (5 warnings: per-lane state kept in registers, not RAM, which is intended). 2,449-line `adsb_pipeline_hdl.v` + self-checking TB.
- ⚠ The TB vector files contain raw IQ → added `matlab/codegen/` to .gitignore.
- **Vivado xsim (2024.1, Windows copy at C:\Users\andyk\ie497_sim): TEST COMPLETED (PASSED)**, 120k cycles / 50 ms / 9 msgs, bit-exact vs MATLAB. (113 $fclose warnings at TB end are cosmetic.)
- Synth (U55C part, OOC): 27.8k LUTs (2.1%), 2k FF, 40 DSP, 0 BRAM. Single-stage core ≈ 100 MHz (WNS −6.5 ns at 300 MHz). 300 MHz = U55C platform default, not a requirement → throughput target added to open questions.
- P&R at 100 MHz on U55C: **timing met** (WNS +0.06 ns, crit path 9.9 ns, 33 logic levels). 28k LUT (2.15%), 2k FF, 40 DSP. Critical path: L1 magnitude → DSP weight multiply → half-bit energy add → eA>eB compare → indexed write into 112-bit bits reg, all in one cycle. Pipelining ideas: register m / weighted product, constant-weight shift-add instead of DSP, shift register instead of indexed bit write, finalize one cycle late.

## 2026-12-15 (how to build: MATLAB → Verilog → sim → P&R)
Ran from WSL; the tools themselves rrn on Windows

**1. MATLAB → Verilog + test bench** (runs `gen_hdl.m`; output in `matlab/codegen/adsb_pipeline_hdl/hdlsrc/`)
```bash
cd /mnt/c/Users && "/mnt/c/Program Files/MATLAB/R2026b/bin/matlab.exe" -batch \
  "cd('\\\\wsl.localhost\\Ubuntu-20.04\\home\\andyk\\IE497\\matlab\\original'); gen_hdl"
```

**2. Simulate in xsim** (copied to C: first). Pass = `TEST COMPLETED (PASSED)`; ignore the `$fclose` warnings.
```bash
HDL=/home/andyk/IE497/matlab/codegen/adsb_pipeline_hdl/hdlsrc
mkdir -p /mnt/c/Users/andyk/ie497_sim && cp -r $HDL/. /mnt/c/Users/andyk/ie497_sim/
cd /mnt/c/Users/andyk/ie497_sim && cmd.exe /c "cd /d C:\\Users\\andyk\\ie497_sim && C:\\Xilinx\\Vivado\\2024.1\\bin\\xvlog.bat adsb_pipeline_hdl.v adsb_pipeline_hdl_tb.v && C:\\Xilinx\\Vivado\\2024.1\\bin\\xelab.bat -debug off adsb_pipeline_hdl_tb -s sim && C:\\Xilinx\\Vivado\\2024.1\\bin\\xsim.bat sim -R"
grep -E "PASSED|FAILED" xsim.log
```

**3. Synth + place & route** (~25 min). Met timing if `WNS` ≥ 0. Reports: `util_impl.rpt`, `timing_impl.rpt`, `paths_impl.rpt`.
```bash
HDL=/home/andyk/IE497/matlab/codegen/adsb_pipeline_hdl/hdlsrc
mkdir -p /mnt/c/Users/andyk/ie497_synth && cp $HDL/adsb_pipeline_hdl.v /home/andyk/IE497/vivado/synth.tcl /mnt/c/Users/andyk/ie497_synth/
cd /mnt/c/Users/andyk/ie497_synth && cmd.exe /c "cd /d C:\\Users\\andyk\\ie497_synth && C:\\Xilinx\\Vivado\\2024.1\\bin\\vivado.bat -mode batch -nojournal -log vivado.log -source synth.tcl"
grep "^WNS" vivado.log
```
Script: `vivado/synth.tcl`. Clock target is `-period` in ns (10.0 = 100 MHz, 3.333 = 300 MHz).

## 2026-12-15 (beamforming before decoding)
- Prof: U55Cs in hft01/02/03/05, hft06 likely for compiling (access to be enabled). Wants beamforming *before* decode (not just AoA) + a look at successive interference cancellation (SIC). Antennas are all monopoles. "Run experiments to see what's possible."
- `analysis/explore/beamforming/beamform_experiment.py` (Python only): 4 recordings × 20 s, same bursts and decoder for every method. Messages vs simple sum |rx1|+|rx2| (13,625 at threshold 4×):
  - Measured phase +4.4%, measured phase + weights +6.9%
  - Superset of fixed shifts: 2 → +3.0%, **4 → +10.2%**, 8 → +12.5%, 16 → +13.7%. 8 + simple sum → +12.8%
  - Hybrid (3 of the 8 shifts nearest the measured phase) +9.5%
  - ⚠ Control: 8 simple sums with different rx1:rx2 weights, **no phase** → +7.9%. So much of the gain could come from extra tries, not phase. 8 shifts + 8 weights → +15.4%.
- Gain is mostly in weak messages (weakest quarter about +17–21% with 8 shifts, strongest about +5–6%).
- False decodes: 0 in 543k attempts on time-reversed bursts.
- **Threshold matters more:** 6× → 4× alone = +36–41% messages (2 recordings). Host-set register, but retest in the MATLAB model (more noise triggers, one burst at a time).
- Limits: 51 start offsets here vs 8 HW lanes; bursts still detected on the simple sum.
- Next: lower thresholds, HW-like lanes, then overlap/SIC.
- **HW-style sweep** (`analysis/explore/hw_sweep/hw_sweep.py` + `hw_sweep_report.py`): FPGA's own detector, L1 and integer lanes in Python. Validated: 2,006 of MATLAB's 2,007 records (20 s, 6×), none extra. Threshold × combining × start times; 3 recordings to choose, 3 to check (20 s each, all Dec 9).
  - Gains below are on the 3 check recordings vs the current design (6×, simple sum, 4+4 lanes = 6,860 msgs).
  - Threshold 6× → 3×, nothing else changed: **+51%**. Gains flatten at ~3×; 2.5× is no better for the simple sum.
  - 3×, simple sum, 4 lanes (4 decoders): +48%. The shifted −2.4 lanes add little → drop them.
  - **3×, 4 shifts × 4 lanes (16 decoders): +69%** ← proposed. 3×, 8 shifts × 4 lanes (32): +76%. 4 shifts × 8 lanes (32): +74%.
  - 90° shifts need no multipliers (swap/negate I and Q); 45° shifts do.
  - At 3× the detector is busy ~18–22% of the time (vs ~8–11% at 6×), so noise triggers aren't a problem here.
  - Next: add to the MATLAB model, check it against this sweep, regenerate Verilog, re-run timing. Then overlap/SIC.
- **Re-picked start times** beat the original 4+4: at 3×, 4 shifts, |I|+|Q|: 3 lanes +63%, 4 original +69%, **6 re-picked (−0.3 −0.7 0.1 0.9 −3.1 −0.9) +76%**, 8 original +74%.
- **Signal strength formula** (`analysis/explore/alpha_max_beta_min/alpha_max_beta_min_test.py`): max + r·min, r = 0…1, vs exact. Only r = β/α matters (strengths are only compared). Check recordings, 3×, 4 shifts, 6 re-picked lanes, used in decoder + detector:
  - Messages relative to today's |I|+|Q|:

    | β/α | Decoder only | Decoder + detector |
    |---|---|---|
    | 1 (today's \|I\| + \|Q\|) | baseline | baseline |
    | 0 (max only) | +0.1% | −0.4% |
    | 1/4 | +2.6% | +3.5% |
    | **3/8** | **+3.3%** | **+4.3%** |
    | 1/2 | +3.0% | +4.0% |
    | 5/8 | +2.7% | +3.7% |
    | 3/4 | +2.2% | +2.9% |
    | Exact | +3.3% | +4.5% |

  - **DECIDED: strength = max + 3/8·min from here on, in decoder and detector.** Built as max + min/4 + min/8 (no multiplier). Fallback if timing is tight: 1/2 (one adder less).
  - The textbook α = 0.96043, β = 0.39782 has ratio 0.4142 (not tested). One DSP, or ~3 adders in logic vs 1 for 3/8; at most ~0.2 points left to gain vs exact.
  - Proposed design now: 3×, 4 shifts, 6 lanes, max + 3/8·min = 24 decoders, +83% over the current design (choosing recordings +73%).
- Reorganized `analysis/explore/`: one folder per experiment, each with a README (why, found, how to run). `hw_mag_sweep.py` → `alpha_max_beta_min/alpha_max_beta_min_test.py`.
- **DECIDED: threshold = 3×.**
- **Final sweep, all with max + 3/8·min at 3×** (supersedes the |I|+|Q| sweep numbers above). Scored on 4 recordings used in no earlier sweep; start times picked on 3 others:

  | Combining | Start times | Decoders | Messages | vs baseline |
  |---|---|---|---|---|
  | Simple sum | original 8 | 8 | 14,469 | baseline |
  | Simple sum | original 4 | 4 | 14,078 | −2.7% |
  | Simple sum | best 6 | 6 | 14,580 | +0.8% |
  | Simple sum | best 8 | 8 | 15,146 | +4.7% |
  | 4 shifts | best 3 | 12 | 15,647 | +8.1% |
  | 4 shifts | original 4 | 16 | 16,095 | +11.2% |
  | **4 shifts** | **best 6** | **24** | **16,787** | **+16.0%** |
  | 4 shifts | original 8 | 32 | 16,609 | +14.8% |
  | 4 shifts | best 8 | 32 | 17,255 | +19.3% |
  | 8 shifts | original 4 | 32 | 16,714 | +15.5% |
  | 8 shifts | best 6 | 48 | 17,448 | +20.6% |
  | 8 shifts | best 8 | 64 | 17,866 | +23.5% |

  - Total vs the original design (|I|+|Q|, 6×, simple sum, 8 start times): 8,729 → 16,787 = **+92%** (+75% to +122% per recording). Of that, 8,729 → 14,469 is threshold + strength formula.
  - Best six start times with 3/8: −0.3 −0.7 0.1 0.9 −0.9 −3.1 (same six as before).
  - Proposed: 4 shifts × 6 start times (24 decoders). To confirm, then MATLAB. Still one morning of data only: check on Dec 8.

## 2026-12-15 (MATLAB built-in modules)
- **MathWorks HDL ADS-B receiver: looked at it, not using it.** ([page](https://www.mathworks.com/help/hdlcoder/ug/airplane-tracking-with-adsb-captured-data-hdl.html))
  - Built for 4 MHz (exactly 4 samples/bit). Ours is 2.4 MHz (2.4/bit), so data would need 5/3 resampling, which adds no information and cuts FPGA throughput to 60%.
  - Single I/Q stream and one timing estimate; no antenna combining described. That's the part we need.
  - Not worth running as a comparison either: lots of setup (Communications Toolbox, Simulink model, threshold tuning) and unfair at 2.4 MHz. Better baselines: Python reference decoder and our original design.
  - Useful takeaways: its strength formula is max + 0.4·min (backs up our 3/8); pipelined, it reaches 251 MHz on a Zynq (1,655 LUTs, but a much simpler design).
- **Beamforming modules: none needed for the main decoder.** 4 fixed shifts are just swap/negate I and Q.
- **MVDR plan: for overlapping messages only.** ([page](https://www.mathworks.com/help/dsphdl/ug/fixed-point-hdl-optimized-mvdr-beamformer.html))
  - MVDR = listen towards one signal while cancelling another. With no interferer it reduces to "measured phase + weights", already tested: +6.9% vs +10.2% for 4 fixed shifts.
  - It needs the phase/amplitude difference between antennas, not a compass bearing. We can measure that from the burst, but only after it starts (so it needs a short buffer).
  - Two antennas can cancel one interferer.
  - Steps: (1) Python overlap experiment: measure the strong message's phase, cancel it, try to decode the weak one; made-up overlaps first, then the real ones (bursts in 092300 and 112800 that gave 2 different messages). Compare with SIC (rebuild and subtract) and a no-removal control. (2) Only if it helps: look at the MathWorks MVDR block for hardware, or run it on the host for suspected overlaps.
- Order: build the pipelined 24-decoder version first, then the overlap experiment.
- Prof: will try a 4 MHz capture; also interested in much higher rates, possibly from a LimeSDR (need to know: 2 receive channels?). 12 MHz is handy: divides evenly into 4 and 2.4. Open question to prof: deliverable = beamforming gains only, or also spoofing detection (needs receiver location; antenna spacing/orientation helps)?

## 2026-12-16 (pipelined beamforming core: meets 300 MHz)
- `matlab/beamform/adsb_beamform_hdl.m`: 24 decoders (4 shifts × 6 start times), max + 3/8·min, no pipelining. 20 s: **3,427/3,427 records identical to the Python sweep** (burst, winning decoder, bits). `run_beamform_hdl.m` (compiled MEX, seconds instead of hours) + `check_beamform.py`.
- `matlab/beamform/adsb_beamform_pipe.m`: same design in 16 pipeline stages, one sample per clock. All 3,427 records identical in every field. Also leaner: one running difference per decoder, shift register for bits, exact-size fixed-point types.
- Verilog (`gen_beamform_hdl.m`, 5 ms test bench with 7 messages): **xsim PASSED**. ⚠ All 7 were won by the 0° shift; add a test window where other shifts win.
- Place & route on the U55C part (`vivado/synth_beamform.tcl -tclargs PERIOD_NS`, ~16 min each), core only:

  | | Original (8 decoders) | Beamforming (24 decoders) |
  |---|---|---|
  | 100 MHz | met, +0.06 ns slack | met, +4.10 ns |
  | 300 MHz | failed, −6.5 ns | **met, +0.495 ns** (~350 MHz possible) |
  | LUTs | 28k (2.15%) | **11.6k (0.89%)** |
  | Registers / DSPs | 2k / 40 | 8.7k / 8 |

- 300 MHz = 125× real time at 2.4 MSPS for one core. Slowest path now: weight × strength (stage 9), mostly wiring.
- Not covered yet: I/O paths and the wrapper (HBM, AXI) aren't in these numbers; nothing run on a card.
- Next: test window with other shifts, then 32 decoders or the wrapper; overlap experiment.
- Reorganized `matlab/`: `beamform/` (current design), `original/` (first design, the baseline), `early_experiments/`. Shared `read_iq.m` and `lane_rom.m`, `results/` and `codegen/` stay at the top. See `matlab/README.md` for how to run and build.
- **Wrapper (`kernel/`, see its README):** HLS reader + Verilog shell around the core + HLS writer. 512-bit records with spare fields, so core changes shouldn't touch it.
  - Reader/writer: C and RTL co-simulation pass, one sample pair per clock, ~411 MHz estimated. They build to `.xo` on Windows.
  - Shell + core in xsim on real data: 3 recordings back to back (14 + 6 + 14 messages), with random input gaps and output stalls: every record field matches MATLAB. All 4 shifts win at least one message (closes the earlier test gap).
  - P&R of shell + core at 300 MHz: **met, +0.53 ns**, 12.2k LUTs (0.94%), 8 DSPs.
  - ⚠ Pieces tested separately, not yet as one system with HBM.
- After the `matlab/` move: both designs regenerate identical Verilog, and the 20 s beamforming run gives identical records.
- Next: package the shell as `.xo`, host program, then link + hardware emulation on the lab server (needs access, Vitis/XRT version, platform name).

## 2026-12-16 (final design, baseline vs beamforming numbers, ready for the server)
- **Project goal (confirmed): how many more messages does beamforming get?**
- **Final design: 30 decoders** = 4 shifts × 6 start times + simple sum × the same 6. One run gives baseline and beamforming on the same bursts; each record has a `pass` mask. Both MATLAB versions match Python: 3,466/3,466 records, every field.
- Baseline start times checked: its own best six give 14,580 vs 14,598 with ours, so ours are fair.
- **Result, 10 full recordings (17.4 min), software: 192,110 → 219,838 messages = +14.4%** (+12.5% to +17.0%); weakest quarter +26%. Details and examples: `analysis/baseline_vs_beamforming/README.md`.
  - ⚠ Beamforming gets 24 tries, the baseline 6. With 24 tries each: **+7.4%**. With all 66 start times each: +13.3%, and the baseline can't improve further. Report both.
  - Open: aircraft A53DB2 (094350): 78 messages vs 0 for the baseline. Not explained.
- Build and host: `kernel/package_core.tcl`, `link.cfg`, `build_server.sh`; `host/adsb_host.py` (`--check` compares with the software csv files).
- Hardware checks of the 30-decoder design:
  - xsim of shell + core with random pauses, 3 recordings (15 + 6 + 15 messages): every field matches MATLAB, including the pass mask.
  - P&R of shell + core at 300 MHz: **met, +0.215 ns** (24 decoders: +0.53), 14.0k LUTs (1.08%), 8 DSPs. Less margin for the full card build; a lower clock is fine if it misses.
  - `adsb_core_axis.xo` packaged, so all three `.xo` files build on Windows.
  - Host: threshold and record parsing tested (on simulated hardware output); pyxrt calls untested.

### Server checklist (confirm with prof)
**Build machine (hft06)**
- [ ] My account works on it; can I use `tmux` for jobs of several hours?
- [x] Vitis **2024.2** (use this) and 2025.1 installed: `source /tools/Xilinx/Vitis/2024.2/settings64.sh`. Commands not run yet. We used 2024.1. (`vitis_hls` is deprecated there; a newer version may need `vitis-run --mode hls --tcl`.)
- [ ] Licence works for the U55C (`v++` fails late without it)
- [x] U55C platform folder: `xilinx_u55c_gen3x16_xdma_3_202210_1` (in `/opt/xilinx/platforms`)
- [x] XRT folder present (`source /opt/xilinx/xrt/setup.sh`); `pyxrt` not checked
- [ ] ~100 GB free disk for builds

**Card machines (hft01/02/03/05)**
- [ ] Account, and permission to use the card (`xbutil examine` lists it). How is it shared or booked?
- [ ] XRT version, compatible with the Vitis version on hft06
- [ ] U55C **deployment** platform on the card, matching `xilinx_u55c_gen3x16_xdma_3_202210_1` (`xbutil examine`)
- [ ] Python 3 that can `import pyxrt, numpy, pandas` (pyxrt only works with the Python version XRT was built for)
- [ ] 8 GB or more free memory

**Both**
- [ ] Shared storage for the recordings (over 200 GB) visible from the card machines. Are they already there?
- [ ] `git` access to GitHub, or copy the repo with `scp`

**We bring:** the generated Verilog (`matlab/codegen/adsb_beamform_pipe/hdlsrc/adsb_beamform_pipe.v`, not in git) and the software csv files for `--check`. MATLAB is not needed on the server.

**Quick test on arrival:** `v++ --version; vitis_hls -version; platforminfo -l; xbutil examine; python3 -c "import pyxrt, numpy, pandas"`

**Order:** `build_server.sh hw_emu PLATFORM` → host with `--seconds 0.05` → `build_server.sh hw PLATFORM` → one recording with `--check` → all 10 → all 3 hours.

### Future plan: more decoders (after the 30-decoder version matches software on the card)
- Candidate: **72 decoders** = (8 shifts, every 45°, + simple sum) × 8 start times. Chip space is not the limit (24 decoders + shell: <1%); timing at 300 MHz is the risk.
- Sweep (4 recordings × 20 s), messages vs the current baseline (simple sum, our 6 start times: 14,598):

  | Beamforming decoders | Shifts × start times | Messages | |
  |---|---|---|---|
  | 24 (now) | 4 × 6 | 16,787 | +15.0% |
  | 32 | 4 × 8 | 17,255 | +18.2% |
  | **64** | **8 × 8** | **17,866** | **+22.4%** |
  | 128 | 8 × 16 | 18,256 | +25.1% |
  | 528 | 8 × 66 | 18,360 | +25.8% |

- With 8 start times the baseline also improves (15,146), so the beamforming gain itself would be about +18%.
- Needs: ×0.707 for the 45° shifts, a 72-bit pass mask (record has room), redo of the checks and the card build.

## 2026-12-17/18 (first builds on the lab servers)
- **hft06 (build):** repo at `~/ADSB_beamForming`. `server/run.sh` in tmux session `build`.
  - `hw_emu`: SUCCESS, 4 min. Only critical warning: `sim_clk_gen` file mismatch inside AMD's platform IP (harmless).
  - **`hw`: SUCCESS, 40 min, 300 MHz met** (tools estimate the kernel clock could reach 318.5 MHz; HBM clock 450 MHz). `adsb_hw.xclbin` = 47 MB. Critical warnings are all from the platform (HDPR-5 relaxed by its own scripts, `my_rm`, DPA-102 profiling, BD 41-238 IRQ label), none from our kernels.
  - Logs: `~/ADSB_beamForming/server_logs/` (collected by `server/collect.sh`, not committed).
- **hft03 (card):** Ubuntu 22.04, 24 cores, 32 GB, XRT 2.19 (2025.1; `xbutil` is now `xrt-smi`). U55C ready, shell `xilinx_u55c_gen3x16_xdma_base_3`, matches the build. Python has `pyxrt` and `numpy`; `pandas` to install with `pip --user`. Another user is sometimes logged in: check before loading a bitstream.
  - Home disk: 27 GB free only. `/downloads` (NFS, 262 GB free, 85% full, shared by others) has no recordings; asking prof before using it.
- **Moving files:** `xclbin` copied hft06 → hft03 with `scp` to hft03 by IP address (the name `hft03` doesn't resolve from hft06). SSH key `~/.ssh/id_ed25519` on hft06, trusted on hft03. Never push build outputs to git.
- **Recordings on hft03:** own rclone (`~/bin/rclone`, own Box login, not the laptop's token, since Box rotates it). `~/adsb/dec09/`: 084120 pair (+ the 083936 pair).
- **Card check on hft03 (2026-12-18): card == software, IDENTICAL.**
  - Before loading: another user's xclbin (`bitnet_u55c`) was on the card, idle, no processes of theirs → loaded ours. `xrt-smi examine -r dynamic-regions` shows `read_1`, `write_1` (the core has no control registers, so it isn't listed).
  - Installed with `pip --user`: pandas, pyModeS 2.22 (laptop has 3.7; doesn't matter, counts and fields come from our code).
  - Recording 084120 (the `_20261209T084120.*_20261209T0843*_rx1.dat` file; the plain `*084120*` pattern also matches the chunk before):

    | Run | Threshold | Baseline | Beamforming | Gain | Check | Card time |
    |---|---|---|---|---|---|---|
    | first 20 s | 1467 | 2,955 | 3,407 | +15.3% | 3,449/3,449 identical | 0.160 s (copy 0.38 s) |
    | full 104.2 s | 1461 | 16,762 | 19,385 | +15.6% | 19,611/19,611 identical | 0.834 s (copy 1.92 s) |

  - Card speed: 125× real time = one sample per clock at 300 MHz. The copy to the card takes longer than the processing.
- **Next:** more recordings on the card (storage location pending prof; home has 27 GB) → then the 72-decoder plan.

## 2026-12-18 (why the baseline misses A53DB2)
- A53DB2 in 094350 (78 beamforming, 0 baseline) is **on the ground**: 58 of 92 messages are surface position (type 7), 2.5–95 s. Earlier, airborne, the baseline was fine (082030: 259, 092300: 397).
- **Cause: echoes.** Antenna 2 barely matches antenna 1 at zero delay (complex correlation 0.14; other strong aircraft 0.92). It best matches a copy ~4.5–5.4 µs late (~1.4 km extra path): mostly reflections, little direct signal. Its gaps are brighter than its pulses (127 vs 95). Antenna 1: echoes about as strong as direct (others: 7–13 dB weaker).
- Baseline adds strengths, so the echo energy stays in. Beamforming adds signals with phase, so the echo can cancel: with the 90° shift the long echo is −5 dB vs direct, against +2 dB with 0° (fitted model, approximate; it explains only ~60% of the signal energy).
- → Natural first real test case for the MVDR step (aim a null at the echo). Scripts in the scratchpad (`a53/xc.py`, `echo.py`), not in the repo yet.

## 2026-12-18 (plan to finish: software only, then the report)
Hardware is done (card == software). Prof's deliverable: a long report (physics, hardware, experiments, iterations, recent aviation incidents, fact-checked). Repo move to prof's server: later, not urgent.
1. **Whole Dec 9 morning on the card** (`/mnt/14tbhft09_rfcap/20261209T082030.830621876`, ~100 chunks, 209 GB, ~160 MB/s from NFS): running on hft03. No full software rerun (card == software already proven). Per chunk ~15–20 s, mostly the untimed threshold pass reading 2 GB from NFS; the card part is ~3 s. Output: headline table (baseline, beamforming, gain, per chunk spread).
2. **Where the gain comes from**: classify each aircraft per chunk as ground (any surface position message, type 5–8) or airborne; gain for each, and vs signal strength. Is A53DB2 the general pattern? Script in `analysis/baseline_vs_beamforming/`, develop on the 10 laptop chunks, run on hft03 for all ~100 (paste the summary; csvs stay there). Also: how many bursts show a strong echo (antenna correlation at zero delay low).
3. **MVDR, software only**: per burst, 2×2 covariance R over the burst; desired direction a from the known preamble (4 pulses, first 8 µs); w = R⁻¹a / (aᴴR⁻¹a); combine, then the same strength + 6 start times + CRC as the card.
   - Control: same steering without R (measured phase only; earlier +6.9% vs +10.2% for fixed shifts).
   - Test sets: A53DB2 (92 bursts); ground aircraft from item 2; bursts nobody decodes; real overlaps (092300, 112800); 20 s of a few chunks for the overall count.
   - Report: messages from MVDR alone, and **extra on top of the 4 fixed shifts** (union). If it adds, sketch the hardware cost (burst buffer, 2×2 inverse, complex multiplies); no build.
4. **Reference decoder**: dump1090-fa (`--ifile`, `--iformat SC16Q11`, 2.4 MSPS) on rx1 and rx2 of a few chunks, DF17/18 only, error correction on and off. Shows our baseline is reasonable.
5. **Report** from the diary: physics (PPM, multipath, coherent vs strength sum), MATLAB → HDL Coder → Vitis/XRT flow, design iterations and checks, results (1–4), A53DB2 figure with a signal panel, compression note (block bit-width 2.1×), N-streams note, future work (72 decoders, tracking-aided decoding, on-radio Zynq 7020 / 61 MSPS, burst buffering, passive radar). Incidents section: draft, every item marked to verify against sources.
- Order: 2 → 3 on the laptop while 1 finishes; 4; then 5.

## 2026-12-18 (item 2: where the gain comes from)
`analysis/baseline_vs_beamforming/gain_breakdown.py RESULTS_DIR`: needs only hex/base/beam, so it also runs on the card csvs. Ground = aircraft sent any surface position (TC 5–8) in that recording.
10 laptop recordings:

| | Aircraft-recordings | Baseline | Beamforming | Gain |
|---|---|---|---|---|
| All | 1,698 | 192,110 | 219,838 | +14.4% |
| Airborne | 1,223 | 171,632 | 195,725 | +14.0% |
| Ground | 475 | 20,478 | 24,113 | +17.8% |

- Spread over nearly all aircraft: 1,569 gain, 103 equal, 26 lose. Top 10 give 2.7% of the extra; A53DB2 0.3%. Without the 209 that at least double: still +13.8%.
- By strength: airborne +24.9% weakest quarter → +7.2% strongest. So the gain is mostly ordinary coherent SNR gain on weak signals; ground echoes (A53DB2) are real but a small share.
- On hft03 after the batch: `python3 analysis/baseline_vs_beamforming/gain_breakdown.py ~/hw_dec09` (no strength table there: card csvs have no snr).

## 2026-12-18 (item 3: MVDR, software only)
`analysis/baseline_vs_beamforming/mvdr.py OUT RX1 [S]` + `mvdr_report.py OUT`. Same bursts, threshold, strength, 6 start times, CRC as the card. Per burst: a = main eigenvector of the 2×2 covariance of preamble samples 0–14; R over the 290-sample burst; mvdr w = R⁻¹a/(aᴴR⁻¹a); controls mrc (w = a) and equal gain (phase of a only).
- Diagonal loading sweep (20 s of 094350): 0.001 → mvdr alone 1,959 (self-cancellation: noisy a, signal inside R); 0.1 → 4,018; 3 → 4,499 ≈ mrc 4,504. Used 0.1.
- 10 full recordings (card = baseline or beamforming, 30 decoders = 222,298):

| | Messages | vs card |
|---|---|---|
| MVDR alone (6 decoders) | 187,651 | below the baseline (192,110) |
| MRC alone (6) | 213,296 | |
| Card + MRC (36) | 229,627 | +3.3% |
| Card + MVDR (36) | 229,620 | +3.3% |
| Card + MRC + MVDR (42) | 233,730 | +5.1% |

- MVDR adds no more than plain steering without R. 3,896 messages only MVDR gets (1.8%; none of card, MRC, equal gain; 4,103 if only vs card + MRC); part of that is just another try on marginal bursts.
- A53DB2: MVDR 4 of 78 (it nulls the echo, which is the same signal → cancels itself); MRC 75, and card + MRC adds 11.
- Real overlaps (2 different valid messages in one burst): 1 in 17 min. The detector opens one burst at a time, so overlap separation has nothing to work on here.
- Low antenna correlation (< 0.5) is 20% of detected bursts but 7% of decoded; there the extra methods help most (+17%).
- Hardware view: MRC is the cheap one (3 MACs over 15 preamble samples, closed-form 2×2 eigenvector, one more combine path = 6 decoders, 15-sample delay). MVDR needs the whole burst buffered before combining, for the same gain → not worth it. Goes in future work with the 72-decoder idea.

## 2026-12-18 (item 1 done: whole Dec 9 morning on the card, hft03)
113 chunks (~3.3 h, 08:20–11:36), csvs in `~/hw_dec09` on hft03 (not in git, ~regenerable).

| | Baseline | Beamforming | Gain |
|---|---|---|---|
| **All 113 chunks** | 2,187,598 | **2,501,531** | **+14.4%** (per chunk +11.4% min, +14.3% median, +17.0% max) |
| Airborne (13,817 aircraft-chunks) | 1,936,767 | 2,206,430 | +13.9% |
| Ground (5,517) | 250,831 | 295,101 | +17.6% |

- Same as the 10 laptop chunks (+14.4%, ground +17.8%). Gain spread over aircraft: 17,824 gain, 1,249 equal, 261 lose; top 10 give 0.3% of the extra; without the 2,328 that at least double, +13.7%.
- A53DB2 again on the ground in chunk 094022: baseline 4, beamforming 122.

## 2026-12-18 (item 4: dump1090-fa as a reference decoder)
dump1090-fa (github flightaware/dump1090 HEAD 465e063, built without SDR drivers, default 2.4 MSPS demod) on 6 streams per recording: rx1, rx2 and the 4 shifted sums (u1 + jᵏu2)/2 written as SC16. Counted DF17/18 from `--mlat` (timestamps); same message in 2 streams = same hex within 20 samples. `analysis/reference_decoder/` (`run.sh BINARY RX1 WORK [S]`). 3 full recordings (084120, 094350, 104620):

| | No correction | 1-bit correction |
|---|---|---|
| dump1090, either antenna (baseline) | 83,219 | 98,523 |
| dump1090, 4 shifted sums | 91,885 (+10.4%) | 106,968 (+8.6%) |
| dump1090, all 6 streams | 100,330 (+20.6%) | 116,321 (+18.1%) |
| Ours: baseline / either antenna / card (base or beam) | 60,356 / 63,474 / 69,673 | (no correction) |

- **Beamforming helps a good decoder too**: +10% over dump1090 on either antenna (per recording +9.1 to +12.0%).
- **Our decoder is the weak link**: dump1090 on one antenna (rx1, 62,672) ≈ our 2-antenna baseline; on 6 streams it gets +44% over our card (+67% with 1-bit correction).
- Why (20 s of 084120, matched by timestamp): of dump1090's rx1 messages we decode 78%; burst opened but not decoded 4%; **no burst opened 18%** (half start while our detector is busy with another burst; busy 21% of the time). Bit decisions are the same idea (5 phases vs our 6 start times); dump1090 looks for a preamble at every sample.
- Options to bring into hardware (plan): A) 1-bit correction at the end of the burst (shared syndrome checker, ~1k LUTs, nothing in the streaming path changes); B) preamble check + second burst context (2×30 decoders, redesign of the streaming part, days); C) card beamforms only → N streams → dump1090 on the CPU (easy, but the sums are trivial for a CPU at 2.4 MSPS). Next: software estimate of A and B before touching the design.

## 2026-12-18 (software estimate: dump1090 ideas added to our design)
`analysis/reference_decoder/estimate_features.py OUT RX1 [S]`: the card's exact Python model ("now" = the card's numbers) plus
A) 1-bit correction: CRC remainder matches a single-bit error at bits 5–111 (DF excluded) → flip; all 30 decoders.
B) second burst context: rising edge with a preamble check (4 pulses > threshold and > 2× mean quiet slot) inside an open burst, second context free → decode those 290 samples too; drop messages the first context has (same hex within 300 samples). Preamble strictness 1.5/2/3× barely matters.
10 full recordings:

| | Baseline | Beamforming | Beamforming vs baseline |
|---|---|---|---|
| Now (= card) | 192,110 | 219,838 | +14.4% |
| + A | 219,327 (+14.2%) | **242,955 (+10.5%)** | +10.8% |
| + B | 199,663 (+3.9%) | 228,821 (+4.1%) | +14.6% |
| + A + B | 228,075 (+18.7%) | 252,932 (+15.1%) | +10.9% |

- Real: 99.6% of the A-only messages and 100% of B's are from aircraft also decoded without them.
- A helps the baseline more than beamforming (the 4 shifts already rescue some of the same bursts), so the beamforming gain drops to ~+11%. Report both.
- B opens a second context ~half as often as the first (preamble check passes on parts of the ongoing message); harmless, it is only busy.
- Decision: A is worth building (end of burst only, ~1k LUTs, streaming part untouched). B: future work (streaming redesign, +4%).
- Manavi (adaptive complex weights, soft bit repair): her amplitude+phase weights = our MRC (+5.5% over phase-only, +3.3% on top of the card). Ideas to test later in software: weight quantization sweep (our 4 shifts = 2-bit phase-only weights), soft bit repair with confidence flags from eA−eB (Lincoln Lab conservative method), null toward the known interferer in B's second context.

## 2026-12-18 (feature A built: 1-bit error correction in the card design)
- `matlab/syn_rom.m`: remainder of one wrong bit per position (compile-time table). Both designs: at burst end, a decoder with DF 17/18 and remainder = syn(6..112) is fixable (`rec_fix` mask); no exact pass → report the first fixable one with the bit flipped (`rec_fixed`). Pipelined: stage 14 compares (107 × 30 comparators), new stage 14b ORs to the position, 15 picks, 16 flips. 17 stages.
- `compare.py` now does the same (columns fix, fixed, base_fix, beam_fix; base/beam stay exact-only). Rows with an exact pass: identical to the committed version (20 s of 084120). Counts = the estimate.
- Checks (20 s of 082030, threshold 1416): **simple MATLAB design = compare.py, 3,789/3,789 records identical (323 corrected); pipelined = the same, identical** (11 min to simulate). Generated Verilog in the shell (xsim, 3 runs, random pauses): 78/78 records, every field (7 corrected). `matlab/beamform/check_vs_compare.py`.
- P&R shell + core at 300 MHz: **met, +0.14 ns** (30 decoders without correction: +0.215 ns), **24.9k LUTs (1.9%; without correction 14.0k, 1.08%)**, 15.2k registers, 8 DSPs. Worst paths: reset/enable fan-out wiring. The +10.9k LUTs are the 3,210 parallel 24-bit comparators (a shared serial checker would be ~1k, but chip space isn't the limit).
- Wrapper: record words 13 = fix mask, 14 = fixed. Host: new columns, `--check` compares them too; parse/check tested offline with a buffer built from compare.py's csv.
- Next: build on hft06 (`server/run.sh hw`), card == software on hft03 (084120), then the whole morning again.

## 2026-12-18 (report draft)
- `REPORT.md` drafted from the diary, READMEs and result files, following `report_plan.md`. Feature A card result marked [pending].
- Fact-check pass: every number traced to the diary, a README or a result csv. Fixed: A53DB2 echo levels (−5 / +2 dB, as fitted), data size (~210 GiB), a few wordings. Two research links (sections 5, 8) couldn't be verified → replaced (Widrow 1982 on signal cancellation; DO-260A Appendix I via US 8,063,816).
- Addendum 1, incidents Dec 2024 – Dec 2026: each item checked against sources and linked (NTSB documents where readable). Prof's list mapped item by item; corrections: no fine at LaGuardia (two controllers fired or suspended, Dec 2026); New Mexico was GPS jamming, not spoofed collision alerts; the Miami Amazon plane hit a van; who cut the Northeast fiber is disputed (Amtrak vs NJ Transit contractor).
- NTSB slides: the DCA Black Hawk had sent no ADS-B Out ever (incorrect transponder setting, 8 helicopters, unit unaware).
- **Feature A on the card (hft03, new build from hft06): card == software, IDENTICAL**, 3,837/3,837 records (084120, 20 s). Base 2,955 → 3,395, beam 3,407 → 3,810 with correction (gain +15.3% → +12.2%), exactly as `compare.py` predicted. Had to wait: another user's chatbot demo (`bonsai_hbm`) was running on the card.
- Cleanup: A53DB2 scripts → `analysis/explore/a53db2_echo/` (reproduces correlation 0.14 vs 0.92, best lag 5.4 µs); README for `analysis/reference_decoder/`; deleted `ARCHITECTURE.md` (stale AoA framing; `REPORT.md` replaces it) and `report_plan.md`.
- Gemini fact-check of `REPORT.md`, followed up: fixed the lane table (had pre-gap-fix numbers; now 55.6…89.9% even, 95.3% for 4+4, from `lane_experiment_20s_q0.csv`), "every field" for the card check (phase/power sums aren't compared there; xsim compares them), false-fix arithmetic (×30 decoders explicit), antennas (indoors, not monopoles), Pluto wording (upgraded variants have the 7020), UPS toll 14–15, Bolivia toll. Not changed: the US 8,063,816 citation (its text does quote DO-260A's conservative technique; Gemini's claim was wrong). Stale docs fixed: kernel/server/matlab READMEs; `mvdr_report.py` runs on Python 3.8 again.
- Manavi's SDR-AOA repo (same recordings, AoA focus): self-calibrated baseline ~12λ, 0.34° bearing once de-aliased with ADS-B, spoof GLRT AUC 0.97 (sim), amplitude+phase null +16 dB over phase-only. Tested the amplitude idea on our card logic (`analysis/explore/amp_weights/`, 4 scoring recordings × 20 s, ρ = 1 reproduces 16,787): card 16,981 (+16.3%); + each antenna alone 17,722 (+21.4%, no new arithmetic); 4 phases × ρ {1/2,1,2} 18,337 (+25.6%, = 528 phase-only decoders); × ρ {1/4…4} 18,750 (+28.4%). → REPORT section 7 + future work.
- Stronger non-beamforming baseline (sum + each antenna alone, 18 decoders): 16,368 (+12.1% over sum; better antenna alone 15,188 > sum 14,598). Against it: 4 beams +2.6%, card beams + sum + antennas +8.8%, ρ {1/2,1,2} +12–13% → coherent part of the gain ≈ +9–13% (matches dump1090 +10.4%). Kept as a caveat in REPORT section 7 (+ 7.3 implications, future work reordered); section 2 and the headline unchanged.
- Whole Dec 9 morning on the card with 1-bit correction (113 recordings): baseline 2,495,381 (+14.1% vs no correction), beamforming 2,762,283 (+10.4%), gain +10.7% (was +14.4%). Matches the 10-recording software estimate (+14.2%, +10.5%, +10.8%). Beam+correction vs the first design's baseline: +26.3%. Filled into REPORT summary + 4.7.
- Per recording with correction: gain +8.5% to +12.5% (113 recordings; was +11.4% to +17.0%).
- Added LAX ground stop (18 Dec 2026, partial radar outage, 6:11–7:29 p.m.) to REPORT Addendum A1.3.

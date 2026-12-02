# Part 2: differential video processing

Run from the repository root:

```powershell
python Part2/run_video.py --regress --waves
```

`python Part2/run_video.py --prepare-only` only prepares the data. Put the updated `X0.txt`–`X3.txt` from [Canvas](https://canvas.ucsd.edu/courses/79115/assignments/1200550) in `differential_input_batch_updated/` at the repository root; the configuration is in `cases/teacher.json`.

The inputs are the four unsigned frames of the 2026-11-23 course update; the earlier signed data is rejected. W is the trained Part 1 weight set (layer `features[27]`). Every output is the **raw integer convolution before ReLU**, without the model scale.

Results: [results/RESULTS.md](results/RESULTS.md) (per-frame error, ΔXi range, passes and work cycles).

| File | Role |
|---|---|
| `run_video.py` | Reads the CHW frames, prepares unsigned nibbles and signed deltas, computes the golden independently, compiles and runs the simulation, and checks the SRAM dumps |
| `cases/teacher.json` | Dimensions, paths, W source and chunk size |
| `tb/video_tb.v` | Drives SRAM, L0, PEs, OFIFO and SFU; execution and reconstruction happen in the RTL |
| `rtl/` | Extended Part 1 datapath: signed/unsigned mode, a pipeline flush that keeps the weights, and 32-bit partial sums |
| `tests/rtl_units_tb.v` | MAC, PE weight-hold and SFU unit tests |
| `tests/test_vectors.py` | Independent integer, packing and invalid-input checks |

`build/teacher_updated/summary.json` holds the per-frame error, input statistics, cycles, weight-load log and source hashes. `conventional_frame0..3.txt` and `differential_frame0..3.txt` are the actual SRAM outputs. Stage 90 in `cycles.csv` is checking overhead and is not counted in the work cycles. `video_tb.vcd` can be navigated by method, `kernel_index`, `pass_index` and `phase`.

W is loaded once per kernel position. The conventional method then runs eight passes and the differential method five, and the weights stay in the PEs across all passes and spatial chunks. A 3×3 convolution has nine kernel positions, so the layer takes 72 conventional and 45 differential passes, not 8 and 5.

Walkthrough (in Chinese): [walkthrough.md](walkthrough.md). Cycle comparison: [figure](results/cycle_comparison.png). Timing and power: [Step 5](../Step5/README.md).

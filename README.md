# The Spatial Computer — interactive docs

Interactive tutorials and a technical report on **distance-aware models of computation**: companions to
[*"The spatial computer: A model for energy-efficient parallel computation"*](https://arxiv.org/abs/2205.04934)
(Gianinazzi, Ben-Nun, Besta, Ashkboos, Baumann, Luczynski, Hoefler — ETH Zürich) and to Bill Dally's CACM 2022
argument that models of computation must price data movement by physical distance.

Every doc is a single self-contained HTML file — simulators with ◀ ▶ steppers, live energy/depth meters, and exact
costs computed for every instance shown. No build, no dependencies; they work offline.

**Browse online:** https://yaroslavvb.github.io/spatial-computer/

## Suggested path

| # | Doc | What's inside |
|---|-----|---------------|
| 1 | [The Spatial Computer — Interactive Tutorial](https://yaroslavvb.github.io/spatial-computer/spatial-computer-tutorial.html) | The paper's model from scratch: energy = Manhattan distance, depth, wire-depth. 4 simulators: message playground, recursive-quadrant broadcast (8×8 square vs 64×1 line), Z-order parallel scan, Cannon's matmul with a live C = A·B check. |
| 1b | [Slides edition](https://yaroslavvb.github.io/spatial-computer/spatial-computer-slides.html) | The same material as a step-through deck (→ / ← keys). |
| 2 | [PRAM vs Distance — Interactive Tutorial](https://yaroslavvb.github.io/spatial-computer/pram-tutorial.html) | The classical backdrop: PRAM tree-sum, EREW/CREW/CRCW conflict lab, Hillis–Steele scan, pointer jumping, O(1) CRCW max — then Dally's model with the [simplified-dally-model](https://github.com/cybertronai/simplified-dally-model) worked example priced live (15 vs 30 by placement), and a capstone summing the same 16 numbers under PRAM / Dally / spatial. 7 simulators. |
| 3 | [Depth, Wire-Depth & Energy under the Simplified Dally Model](https://yaroslavvb.github.io/spatial-computer/dally-spatial-report.html) | Technical report: E/W/D/D<sub>w</sub> of the spatial-computer algorithms (broadcast, reduce, scan, rank selection, sorting, cubic & Strassen matmul, FFT) re-derived under the single-core Dally model, against the paper's parallel bounds — with derivation sketches. |
| 4 | [The paper (PDF)](paper.pdf) | Gianinazzi et al., arXiv 2205.04934 — the source of every bound quoted above. |

## Viewing locally

Open any `.html` file in a browser — each one is fully self-contained (inline CSS/JS, light & dark theme aware).

## Sources

- L. Gianinazzi, T. Ben-Nun, M. Besta, S. Ashkboos, Y. Baumann, P. Luczynski, T. Hoefler.
  ["The spatial computer: A model for energy-efficient parallel computation."](https://arxiv.org/abs/2205.04934) arXiv:2205.04934, 2023.
- W. J. Dally. ["On the Model of Computation: Point."](https://cacm.acm.org/opinion/on-the-model-of-computation-point/)
  CACM 65(9), Sept 2022 — with U. Vishkin's Counterpoint.
- [`simplified-dally-model`](https://github.com/cybertronai/simplified-dally-model) — single-core distillation of
  Dally's model: memory cell *i* at Manhattan distance ⌈√i⌉, reads priced by distance, writes and arithmetic free.
- S. Fortune, J. Wyllie. "Parallelism in Random Access Machines." STOC 1978.

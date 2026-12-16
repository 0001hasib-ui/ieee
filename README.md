# IEEE Papers from Thesis

This repository holds IEEE-formatted papers generated from the thesis
*Image and Sensor Data Integration with Mahalanobis Distance for AI-Enabled Food Freshness and Safety Detection*
(Daffodil International University).

## Contents

| File | Description |
| --- | --- |
| `main.tex`, `main.pdf` | Full thesis converted to IEEE journal layout (all chapters) |
| `sage_litchi.tex`, `sage_litchi.pdf` | Condensed SAGE-style IEEE journal paper (5 pages, 2 columns) |
| `sage_litchi.docx` | Same condensed paper as an IEEE 2-column Word document |
| `imgs/` | Figures used by both papers |

## Condensed paper (SAGE style)

`sage_litchi.pdf` / `sage_litchi.docx` follow the structure of a standard IEEE journal
paper: Abstract, Index Terms, I. Introduction, II. Related Work, III. Dataset and
Methodology (with 6 equations and Table I), IV. Experimental Setup, V. Results
(Tables II–V, Figs. 1–4), VI. Discussion, VII. Limitations and Threats to Validity,
VIII. Conclusion and Future Work, and 37 IEEE-style numbered references.

Headline results: 98.7% three-class accuracy, MAE 3.38 index points, 96.0% masking
recall with zero false alerts, and a 357.9 KB int8 fusion head with identical decisions.

Recompile the LaTeX version with any IEEEtran-capable toolchain, e.g.:

```bash
tectonic sage_litchi.tex
```

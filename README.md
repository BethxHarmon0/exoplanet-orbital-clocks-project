# Exoplanet dynamics and orbital clocks — Checkpoint 1

Numerical Analysis (third-year physics), project 01. Authors: Hamza Göksu Barlak, Zeynep Karaaslan.
Code version **v0.1.0**, dated snapshot **2026-12-01** (first progress checkpoint, 2 December 2026).

**Question.** How do a perturber's mass and its distance from the 2:1 period ratio affect the departure from perfectly periodic conjunctions? A star with two coplanar planets is integrated (velocity Verlet, with RK4 and DOP853 as references); the observable is the RMS residual $\sigma_{\delta t}$ of the inner planet's line-of-sight crossing times about a fitted linear ephemeris.

> Status: first checkpoint. Results are preliminary (see the report, Secs. 6–7); uncertainties are limited to step-size studies.

## Layout

| Folder | Content |
|--------|---------|
| `code/orbital_clocks/` | Python package: `model` (equations, initial conditions, diagnostics), `integrators` (velocity Verlet, RK4, DOP853), `events` (crossing times), `analysis` (ephemeris fit, modulation, orbital elements, `run_case`), `theory` (first-order TTV theory) |
| `code/tests/` | 15 automated tests (`pytest`) |
| `code/scripts/` | `01` pilot + baseline, `02` reliability checks, `03` distance scans, `04` figures, `05` LaTeX macros/tables, `06` resonant angle, `07` dated snapshot and submission packaging, `run_all.py` (runs `01`–`06`) |
| `results/` | Compact data behind every figure and table (CSV, NPZ) and the settings/environment of each run (JSON) |
| `figures/` | Figures for the report (`report/`) and the slides (`slides/`), PDF and PNG |
| `report/` | `First_Progress_Report.tex` and PDF; `generated/` holds the numbers and tables written by `05_make_tables.py`; `links.tex` holds the repository/board URLs |
| `slides/` | `First_Progress_Presentation.tex` and PDF (15 slides + 5 backup slides) |
| `management/` | Task-board cards, journal template, speaker notes, submission checklist |
| `submission/` | Files to hand in (PDFs, dated source snapshot, SHA-256 sums) |

The dated source snapshot `source_snapshot_2026-12-01.zip` contains `code/`, `results/`, `figures/`, `requirements.txt`, `README.md` and `.gitignore`; the sources of the report and slides are in the repository.

## Run

Requires Python ≥ 3.10 (tested with 3.12.10, NumPy 2.5.5, SciPy 1.18.1, Matplotlib 3.11.2, pytest 9.2.0).

```
pip install -r requirements.txt
python -m pytest code/tests                      # 15 tests, about 30 s
python code/scripts/01_pilot_baseline.py         # smallest example: 20-period pilot and the 200-period baseline
python code/scripts/run_all.py                   # everything below, about 5 min
```

`run_all.py` regenerates all results, tables and figures in this order: baseline, reliability checks, study A (seven distances at $m_2=10^{-4}M$), exploratory finer samples, mass-study feasibility runs, resonant angle, LaTeX macros and tables, figures.
A single scan at other parameters: `python code/scripts/03_scan_distance.py --m2 1e-5 --a2 1.58 1.62 1.66 --steps 1600 --tag mass_study`.

The calculations are deterministic (no random numbers). A complete re-run reproduces every file in `results/` and `report/generated/` identically, except wall-clock `runtime_s` columns and timestamps.

## Build the PDFs

A LaTeX distribution with `pdflatex` (MiKTeX or TeX Live) is required; the packages used are `newtx`, `siunitx`, `tcolorbox`, `tikz`, `algorithm`, `microtype`, `hyperref` and the standard AMS packages.

```
report\build.bat      # three pdflatex passes -> report\First_Progress_Report.pdf
slides\build.bat      # two pdflatex passes   -> slides\First_Progress_Presentation.pdf
```

All numbers quoted in the text, tables and slides are macros written by `05_make_tables.py` from the stored results, so the documents follow the data. Before submitting, replace the two placeholders in `report/links.tex` (`\repourl`, `\boardurl`) and check the red markers in the report and slides.

## Package the submission

```
python code/scripts/07_make_snapshot.py             # dated snapshot zip in submission/, SHA-256 written into report/links.tex
report\build.bat  &  slides\build.bat               # rebuild the PDFs (they quote the snapshot name and hash)
python code/scripts/07_make_snapshot.py --collect   # copy both PDFs to submission/, write SHA256SUMS.txt, list open red markers
```

The snapshot is deterministic: the same files always give the same SHA-256. Rebuild it only if code, results or figures change.

## Physical set-up in one paragraph

Units $G=M=a_1=1$ (so $P_1\simeq2\pi$). Planet 1: $m_1=10^{-5}M$, $e_1=0.02$; planet 2: $m_2=10^{-4}M$ (baseline), $e_2=0.03$, $a_2=1.54,1.56,\dots,1.66$. Both start at periapsis, with periapsis directions $\pi/3$ apart; barycentric frame. An *event* is planet 1 crossing the $+x$ ray from the star; $N=200$ events, linear ephemeris by least squares. Velocity Verlet with $h=P_1/400$ (prescribed start) and $P_1/1600$ (refined); references: RK4 and DOP853 ($\mathrm{rtol}=10^{-13}$).

## References

Y. Lithwick, J. Xie, Y. Wu, ApJ **761**, 122 (2012), arXiv:1207.4192 (first-order transit-timing variations near a 2:1 resonance); further references are listed in the report.

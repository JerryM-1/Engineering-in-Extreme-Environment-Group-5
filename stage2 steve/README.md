# stage2 steve

[Download stage2 steve.zip](./stage2%20steve.zip) (1.28 MB).

Extract the ZIP to get the `stage2 steve` project folder. It contains:

- Abaqus CAE, INP, ODB and DAT files for all 12 length/mesh cases, plus the original model and postprocessing scripts.
- James's original ANSYS APDL input and result CSV.
- Combined frequency and mesh-convergence tables, and three selected figures.
- A portable result-rebuilding script and a short README with settings, run instructions and contributions.

The ZIP contains 50 files. No report or presentation is included.

From the extracted folder, `python rebuild_results.py` regenerates the tables using Python 3.10+ without extra packages. The README explains licensed Abaqus/ANSYS reruns and optional plotting dependencies.

Archive integrity and a table rebuild after extraction to another location were checked. The commercial solvers were not rerun during packaging. Steve's Abaqus automation and this package were prepared with ChatGPT assistance; James's APDL input and CSV are unchanged.

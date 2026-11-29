# stage2 steve

## Steve's Stage 2 contribution

- Built liquid-filled cantilever models in Abaqus/CAE for lengths of 4, 10 and 20 m, using planar B23 Euler-Bernoulli beam elements.
- Applied a fixed root and free tip, with LNG represented as distributed nonstructural mass.
- Completed 12 modal analyses using 10, 20, 40 and 80 elements for each length to assess mesh convergence.
- Identified the first six bending frequencies and mode shapes for each length, excluding axial modes.
- Compared the Abaqus frequencies and mode shapes with the analytical Euler-Bernoulli solution.
- Organised the Abaqus model database, input decks, native results, scripts and selected outputs for reproducibility.

[Download stage2 steve.zip](./stage2%20steve.zip) (1.21 MB, 48 files). The archive contains only Steve's Abaqus models, scripts, results, analytical verification tables/figures and short run instructions. Extract it and follow its README for viewing the results and rerunning the models.

The Abaqus automation and package preparation were assisted by ChatGPT. The updated archive was checked by extracting it to another location and rebuilding its tables and figures; the Abaqus solver was not rerun during packaging.

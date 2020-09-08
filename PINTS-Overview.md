# Overview

PINTS (**P**rior **In**formation **T**emplate**s**) is a program used to generate simulated semi-LASER 1 H-MRS prior information templates (basis sets). With PINTS program, you can:

* Create simulated basis sets using preloaded semi-LASER and LASER sequences at 3T, 7T, and 9.4T field strengths.
* Add pre-defined empirical macromolecule models to your basis sets.
* Visualize the simulated basis sets.
* Define relationships between shifts, amplitudes, and phases on the simulated basis sets and generate FITMAN compatible constraint files (*.cst).
* Based on the defined constraints, generate FITMAN compatible guess files (*.ges).

# Layout
PINTS is organized in a tabbed format. The tabs represent the steps you need to complete to generate a simulated basis set. 

<p align="center">
<img src="images/pints/layout.png" alt="PINTS Layout" width="800">
</p>

Instructions for each tab are given below:

* [Simulate](../wiki/PINTS-Simulate-Tab)
* [Load Experiment](../wiki/PINTS-Load-Experiment-Tab)
* [Edit Metabolites](../wiki/PINTS-Edit-Metabolites-Tab)
* [Plot Metabolites](../wiki/PINTS-Plot-Metabolites-Tab)
* Export Basis Set (_This tab is no longer maintained and will be removed in a future release._)
* [Generate Constraint File](../wiki/PINTS-Generate-.cst-File-Tab)
* [Generate Guess File](../wiki/PINTS-Generate-.ges-File-Tab)
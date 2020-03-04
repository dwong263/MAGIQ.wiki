This tab runs simulations of pre-loaded pulse sequences at varying field strengths. Some pulse sequence parameters can be modified. The results of the simulations can be used by PINTS to produce simulated basis sets used for fitting spectra collected using 1H-MRS.

## Simulation Options
<img src="images/pints_simulate_simoptions.png" alt="PINTS Simulation Options" width="500">

A brief description of each option is provided below.
* **Field Strength:** Simulations can be run for 7T, 3T, and 9.4T field strengths.
* **Dwell Time:** The time between sample points for a time domain signal.
* **Acquisition Time:** The time taken to acquire the time domain signal.
* **Echo Time:** The time from the start of the pulse sequence to the center of the recorded echo.
* **PPM Range:** The frequency range to be simulated.

### Macromolecules
You can add an empirically measured macromolecule model to the results of the simulation by selecting the "_Include macromolecules in the simulation._" option. Note that macromolecules in real life have a shorter T<sub>2</sub> than metabolites, so if you are using a long echo-time, it would not make physical sense to include a macromolecule model in your basis set.

Two models are included with PINTS:

**If you selected the 3T field strength**, the model detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/26800478) will be included. In this paper, an experimentally acquired macromolecule baseline was collected using an inversion recovery sequence (TI = 750 ms) at 3T. The macromolecule baseline is shown below (Figure 2 in the paper):
![3T Macromolcule Baseline](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5215417/bin/MRM-77-34-g002.jpg)

**If you selected the 7T or 9.4T field strength**, the model detailed in [this paper](https://onlinelibrary.wiley.com/doi/full/10.1002/nbm.4002) will be included. In this paper, an experimentally acquired macromolecule baseline was collected using an inversion recovery sequence

_more to come ..._

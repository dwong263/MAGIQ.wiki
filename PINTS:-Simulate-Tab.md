# Overview
This tab runs simulations of pre-loaded pulse sequences at varying field strengths. Some pulse sequence parameters can be modified. The results of the simulations can be used by PINTS to produce simulated basis sets used for fitting spectra collected using 1H-MRS.

# Simulation Options
<p align="center">
<img src="images/pints_simulate_simoptions.png" alt="PINTS Simulation Options" width="500">
</p>

A brief description of each option is provided below.
* **Field Strength:** Simulations can be run for 7T, 3T, and 9.4T field strengths.
* **Dwell Time:** The time between sample points for a time domain signal.
* **Acquisition Time:** The time taken to acquire the time domain signal.
* **Echo Time:** The time from the start of the pulse sequence to the center of the recorded echo.
* **PPM Range:** The frequency range to be simulated.

## Macromolecules
You can add an empirically measured macromolecule model to the results of the simulation by selecting the "_Include macromolecules in the simulation._" option. Note that macromolecules in real life have a shorter T<sub>2</sub> than metabolites, so if you are using a long echo-time, it would not make physical sense to include a macromolecule model in your basis set.

Two macromolecule models are included with PINTS:

1. **If you selected the 3T field strength**, the model detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/26800478) will be included. In this paper, an experimentally acquired macromolecule baseline was collected using an inversion recovery sequence (TI = 750 ms) at 3T. The macromolecule baseline is shown below (Figure 2 in the paper):

<p align="center">
<img alt="3T Macromolcule Baseline" src="https://onlinelibrary.wiley.com/cms/asset/924d3613-e38f-47f1-a88f-3fd0593b9d37/mrm26103-fig-0002-m.jpg" width="300">
</p>

2. **If you selected the 7T or 9.4T field strength**, the model detailed in [this paper](https://onlinelibrary.wiley.com/doi/full/10.1002/nbm.4002) will be included. In this paper, an experimentally acquired macromolecule baseline was collected using an inversion recovery sequence at 7T detailed [here](https://onlinelibrary.wiley.com/doi/10.1002/mrm.25380). The macromolecule baseline is shown below (Figure 1 in the paper):

<p align="center">
<img alt="7T Macromolecule Baseline" src="https://onlinelibrary.wiley.com/cms/asset/90e4fd40-cd7d-4173-a532-b263b46ba7d7/nbm4002-fig-0001-m.jpg" width="500">
</p>

# Pulse Sequences
Currently, you can run either one of two pre-loaded semi-LASER sequences or a LASER sequence:
* If "7 T (297.2 MHz)" is selected in the _Simulation Options_ panel, the semi-LASER sequence is identical to the one loaded on the 7T MRI at the Centre for Functional and Metabolic Mapping at Western University (London, ON). 
* If "3 T (123.3 MHz)" is selected in the _Simulation Options_ panel, the semi-LASER sequence is identical to the one loaded on the 7T MRI at the Centre for Functional and Metabolic Mapping at Western University (London, ON), but use different pulse shapes. The pulse shapes used when "3 T (123.3 MHz)" is selected are the same as those used for the semi-LASER sequence loaded on the combined PET/3T MRI system at St. Joseph's Health Care (London, ON).
* The LASER sequence is identical to the one loaded on the old Varian 9.4T MRI.

_Notes: 
* There are plans to add the semi-LASER sequence on the new Bruker 9.4T MRI.
* The simulations assume a perfectly homogenous B<sub>0</sub> field and do not account for gradient effects._

## semi-LASER Sequence
The semi-LASER sequence consists of an asymmetric 90-degree SLR-optimized sinc excitation pulse with two pairs of adiabatic refocussing pulses and is described in detail in [this paper](https://onlinelibrary.wiley.com/doi/full/10.1002/mrm.22708) and is shown below (Figure 1 in the paper). _Note that the VAPOR and OVS portion of the sequence is not simulated in PINTS._

<p align="center">
<img src="https://onlinelibrary.wiley.com/cms/asset/c37fff9f-56be-4533-81ed-004d0afd5be8/mfig001.jpg" width="800">
</p>

### Pulse Shapes (7T)
If the "7 T (297.2 MHz)" option is selected, the following pulse shapes are used:
<p align="center">
<img src="images/pints_simulate_90EXCITE_0.004sec.png" width="300">
<img src="images/pints_simulate_180AFP_0.008sec.png" width="300">
</p>
The 90-degree excitation pulse is shown on the left and the adiabatic full passage pulse is shown on the right. From top to bottom the real and imaginary parts of the pulse, the amplitude modulation function, and the frequency modulation function are shown, respectively.

### Pulse Shapes (3T)
If the "3 T (123.3 MHz)" option is selected, the following pulse shapes are used:
<p align="center">
<img src="images/pints_simulate_90EXCITE_0.00896sec.png" width="300">
<img src="images/pints_simulate_180AFP_0.00896sec.png" width="300">
</p>
The 90-degree excitation pulse is shown on the left and the adiabatic full passage pulse is shown on the right. From top to bottom the real and imaginary parts of the pulse, the amplitude modulation function, and the frequency modulation function are shown, respectively.

### Sequence Options
The semi-LASER sequence has several options that can be adjusted:
* **90 Degree SLR Pulse Length:** The length of the 90-degree excitation pulse in microseconds.
* **90 Degree SLR Fudge Factor:** _Option is deprecated, do not change._
* **180 Degree AFP Pulse Length:** The length of the adiabatic full passage pulse in microseconds.

### Automatic Sequence Calibration

## LASER Sequence
### Pulse Shapes
### Sequence Options
### Automatic Sequence Calibration

# Binning Options
A binning process is used after the simulations are complete to remove degenerate peaks from the output. PINTS uses [the PyGamma Library](https://scion.duhs.duke.edu/vespa/gamma/wiki/PyGamma) as a back end to do the simulations and the transition tables calculated by the GAMMA density matrix simulations frequently contain a large number of transitions caused by degenerate splittings and other processes.

At the conclusion of each simulation run a routine is called to extract lines from the transition table. These lines are then normalized using a closed form calculation based on the number of spins. To reduce the number of lines required for display, multiple lines are blended by binning them together based on their PPM locations and phases. The following parameters can be used to customize these procedures:

<p align="center">
<img src="images/pints_simulate_binningparams.png" width="400">
</p>

* **Peak Search Range, Low/High (PPM):** the range in PPM that is searched for lines from the metabolite simulation.
* **Peak Blending Tolerance (PPM and Degrees):** the width of the bins (+/- in PPM and +/- in Phase Degrees) that are used to blend the lines in the simulation. Lines that are included in the same bin are summed using complex addition based on Amplitude and Phase.

# Running the Simulation
This is easy! Hit the "Confirm Simulation Parameters" button. Some information about the simulation you are about to run will appear in the "Simulation Console." This is your opportunity to tweak any simulation parameters if you wanted. Once you are happy with the options you have, hit the "Run Simulation" button. The program will simulate up to 4 metabolites in parallel.

# Simulation Results

_more to come ..._

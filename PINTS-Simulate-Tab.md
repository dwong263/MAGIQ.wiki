# Overview
This tab runs simulations of pre-loaded pulse sequences at varying field strengths. Some pulse sequence parameters can be modified. The results of the simulations can be used by PINTS to produce simulated basis sets used for fitting spectra collected using <sup>1</sup>H-MRS.

# Table of Contents
* [Simulation Options](#simulation-options)
  * [Macromolecules](#macromolecules)
  * [Pulse Sequences](#pulse-sequences)
    * [semi-LASER (Siemens 3T/7T)](#semi-laser-siemens-3t7t)
      * [Pulse Shapes (7T)](#pulse-shapes-7t)
      * [Pulse Shapes (3T)](#pulse-shapes-3t)
    * [semi-LASER (Bruker 9.4T)](#semi-laser-bruker-94t)
    * [LASER (Varian 9.4T)](#laser-varian-94t)
* [Pulse Sequences and Calibration Parameters](#pulse-sequence-and-calibration-parameters)
  * [semi-LASER (Siemens 3T/7T)](#semi-laser-siemens-3t7t-1)
    * [Automatic Sequence Calibration](#automatic-sequence-calibration)
  * [semi-LASER (Bruker 9.4T)](#semi-laser-bruker-94t)
    * [Automatic Sequence Calibration](#automatic-sequence-calibration-1)
    * [Glu/Gln Editing Pulse Parameters](#glugln-editing-pulse-parameters)
  * [LASER (Varian 9.4T)](#laser-varian-94t)
    * [Automatic Sequence Calibration](#automatic-sequence-calibration-2)
* [Binning Options](#binning-options)
* [Running the Simulation](#running-the-simulation)
* [Simulation Results](#simulation-results)

# Simulation Options
<p align="center">
<img src="images/pints/simulate_simoptions.png" alt="PINTS Simulation Options">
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

## Pulse Sequences
Currently, you can run simulations using three different sequences. Two are semi-LASER sequences, and one is a LASER sequence. Note that the simulations assume a perfectly homogeneous B<sub>0</sub> field and only simulate the RF pulses (does not account for gradient effects).

### semi-LASER (Siemens 3T/7T)
This is the semi-LASER sequence implemented on the 3T and 7T MRI machines at the Centre for Functional and Metabolic Mapping (CFMM) at the Robarts Research Institute (London, ON, Canada) and on the 3T MRI machines at St. Joseph's Health Care (London, ON, Canada).

In general, the semi-LASER sequence consists of an asymmetric 90-degree SLR-optimized sinc excitation pulse with two pairs of adiabatic refocussing pulses. The sequence is described in detail in [this paper](https://onlinelibrary.wiley.com/doi/full/10.1002/mrm.22708) and is shown below (Figure 1 in the paper). _Note that the VAPOR and OVS portion of the sequence is not simulated in PINTS._

<p align="center">
<img src="https://onlinelibrary.wiley.com/cms/asset/c37fff9f-56be-4533-81ed-004d0afd5be8/mfig001.jpg" width="800">
</p>

Note that, for this sequence, different pulse shapes are used depending on the field strength selected.

#### Pulse Shapes (7T)
If the "7 T (297.2 MHz)" option is selected, the following pulse shapes are used:
<p align="center">
<img src="images/pints/simulate_siemens_90EXCITE_0.004sec.png" width="400">
<img src="images/pints/simulate_siemens_180AFP_0.008sec.png" width="400">
</p>

The 90-degree excitation pulse is shown on the left and the adiabatic full passage pulse is shown on the right. From top to bottom the real and imaginary parts of the pulse, the amplitude modulation function, and the frequency modulation function are shown, respectively.

These pulses are identical to the ones used on the 7T head-only MRI system at CFMM.

#### Pulse Shapes (3T)
If the "3 T (123.3 MHz)" option is selected, the following pulse shapes are used:
<p align="center">
<img src="images/pints/simulate_siemens_90EXCITE_0.00896sec.png" width="400">
<img src="images/pints/simulate_siemens_180AFP_0.00896sec.png" width="400">
</p>

The 90-degree excitation pulse is shown on the left and the adiabatic full passage pulse is shown on the right. From top to bottom the real and imaginary parts of the pulse, the amplitude modulation function, and the frequency modulation function are shown, respectively.

These pulses are identical to the ones used on the 3T hybrid PET/MRI system at St. Joseph's Health Care.

### semi-LASER (Bruker 9.4T)
This is the semi-LASER sequence implemented on the 9.4T Bruker MRI machine at CFMM. The sequence is similar to the Siemens semi-LASER sequence. There is a 90-degree excitation pulse that is preceded by VAPOR / OVS and proceeded by two pairs of full-passage adiabatic refocusing pulses. _Note that the VAPOR and OVS portion of the sequence is not simulated in PINTS. Gradients are also not simulated._

The sequence is shown below.
<p align="center">
<img src="images/pints/simulate_slaser_bruker.png" width="900">
</p>

However, there are three major differences. The first is that the timings of the pulses are different. The delay between pulses are defined by two parameters: TE1 and TE2. The second is an editing pulse for glutamate and glutamine can be inserted in this sequence. 

The third is that the pulse shapes for this sequence is different than the Siemens sequence. The following pulse shapes are used:
<p align="center">
<img src="images/pints/simulate_bruker_90EXCITE_0.003sec.png" width="400">
<img src="images/pints/simulate_bruker_180AFP_0.02sec.png" width="400">
</p>

The 90-degree excitation pulse is shown on the left and the adiabatic full passage pulse is shown on the right. From top to bottom the real and imaginary parts of the pulse, the amplitude modulation function, and the frequency modulation function are shown, respectively.

### LASER (Varian 9.4T)
This is the LASER sequence implemented on the _(no longer available)_ 9.4T Varian MRI machine at CFMM. The sequence consists of one adiabatic half-passage pulse and six pairs of adiabatic full-passage pulses. _Note that gradients are not simulated._ The sequence is shown below and is described in more detail [in this paper](https://www.sciencedirect.com/science/article/pii/S1090780701923407).
<p align="center">
<img src="images/pints/simulate_laserseq.png" width="800">
</p>

Here are the pulse shapes used for this sequence:
<p align="center">
<img src="images/pints/simulate_90AHP_0.002sec.png" width="400">
<img src="images/pints/simulate_180AFP_0.001sec.png" width="400">
</p>

The adiabatic half passage pulse is shown on the left and the adiabatic full passage pulse is shown on the right. From top to bottom the real and imaginary parts of the pulse, the amplitude modulation function, and the frequency modulation function are shown, respectively.

# Pulse Sequence and Calibration Parameters
## semi-LASER (Siemens 3T/7T)
You can adjust the simulation sequence parameters for the "semi-LASER (3T/7T)" sequence in the "semi-LASER (Siemens 3T/7T)" tab.

<p align="center">
<img src="images/pints/simulate_siemens_params.png">
</p>


There are several pulse sequence parameter that can be adjusted:
* **90 Degree SLR Pulse Length:** The length of the 90-degree excitation pulse in microseconds.
* **90 Degree SLR Fudge Factor:** _Option is deprecated, do not change._
* **180 Degree AFP Pulse Length:** The length of the adiabatic full passage pulse in microseconds.
* **RF Offset:** This is equivalent to the centre frequency used on the scanner. This is typically the frequency of water (4.7 ppm).

### Automatic Sequence Calibration
PINTS will automatically calibrate the semi-LASER pulse strengths to ensure a proper 90-degree excitation occurs and that the adiabatic full passage pulses are of sufficient strength that they are operating in the adiabatic domain. Because the exact scanner environment is not replicated in the simulation, the pulse amplitudes that PINTS comes up with may not necessarily match the ones used on the scanner. 

The semi-LASER sequence has several calibration parameters that can be adjusted:
* **90 Degree SLR Pulse Amplitudes (Minimum/Maximum):** This sets the range of 90-degree pulse strengths that the program will calibrate over.
* **180 Degree AFP Pulse Amplitudes (Minimum/Maximum):** This sets the range of adiabatic full passage pulse strengths that the program will calibrate over.
* **Calibration Metabolite:** The amplitude of this metabolite will be measured for to calibrate the pulses.

The calibration occurs as follows:
1. The sequence is run with an ideal 90 degree pulse while stepping up the pulse strength of the 180 degree AFP pulse. The amplitude of the calibration metabolite is recorded after each iteration of the pulse sequence is run.
2. The calibration metabolite amplitude vs. the AFP pulse strength is plotted and a sigmoid function is fitted to the curve (green = initial guess, red = final fit). Using the fitted function, an AFP pulse strength from the adiabatic region is chosen.
3. Using the calibrated AFP pulse strength, the sequence is run while stepping up the pulse strength of the 90-degree excitation pulse. Again, the amplitude of the calibration metabolite is recorded after each iteration of the pulse sequence is run.

<p align="center">
<img src="images/pints/simulate_siemens_180calibrate.png" width="400">
</p>

4. The calibration metabolite amplitude vs. the 90-degree excitation pulse strength is plotted and a sine function is fitted to the curve (green = initial guess, red = final fit). Using the fitted function, the 90-degree excitation pulse strength is chosen to be the strength at which the peak of sinusoid occurs.

<p align="center">
<img src="images/pints/simulate_siemens_90calibrate.png" width="400">
</p>

## semi-LASER (Bruker 9.4T)
Unlike the "semi-LASER (Siemens 3T/7T)" sequence, for the "semi-LASER (Bruker 9.4T)" sequence, the parameters are automatically populated when you load a dataset acquired using this sequence from the Bruker scanner.

<p align="center">
<img src="images/pints/simulate_bruker_params.png">
</p>

Load a dataset by using the browse button. Select the folder containing all the data from the acquisition. This folder should contain files such as `acqp`, `fid`, `method,` and others.

<p align="center">
<img src="images/pints/simulate_bruker_file.png" width="600">
</p>

Then hit the load button. You'll notice that all the fields are populated with the appropriate parameters. Most parameters are unadjustable, but there are a some parameters that you can adjust:

* **RF Offset:** This is equivalent to the centre frequency used on the scanner. This is typically the frequency of water (4.7 ppm).
* **DigShift:** This is the number of sample points that the scanner requires to ramp up the acquisition gradient. You can adjust this value to indirectly add or subtract first-order phase in the simulated spectra. _However, note that this is not typically something you'd want to do when generating a prior information template to fit an acquistion._

You can also adjust the calibration parameters and the editing pulse parameters.

### Automatic Sequence Calibration
Like with the "semi-LASER Siemens (3T/7T)" sequence, PINTS will automatically calibrate the semi-LASER pulse strengths to ensure a proper 90-degree excitation occurs and that the adiabatic full passage pulses are of sufficient strength that they are operating in the adiabatic domain. More details about the calibration parameters that you can adjust and how the automatic sequence calibration works is given [above](#automatic-sequence-calibration). Examples of the adiabatic full passage calibration and the excitation pulse calibration for the "semi-LASER (Bruker 9.4T) sequence" is given below.

<p align="center">
<img src="images/pints/simulate_bruker_180calibrate.png" width="400">
<img src="images/pints/simulate_bruker_90calibrate.png" width="400">
</p>

### Glu/Gln Editing Pulse Parameters
_(Addition of the glutamate/glutamine editing pulse to this sequence is coming in the next update of the software)_

## LASER (Varian 9.4T)
The LASER sequence has several pulse sequence parameters that can be adjusted in the "LASER (Varian 9.4T)" tab:
* **AHP Pulse Length:** The length of the adiabatic half passage pulse in microseconds.
* **AFP Pulse Length:** The length of the adiabatic full passage pulse in microseconds.
* **RF Offset:** This is equivalent to the centre frequency used on the scanner. This is typically the frequency of water (4.7 ppm).

<p align="center">
<img src="images/pints/simulate_varian_params.png">
</p>

### Automatic Sequence Calibration
PINTS will automatically calibrate the semi-LASER pulse strengths to ensure a proper 90-degree excitation occurs and that the adiabatic full passage pulses are of sufficient strength that they are operating in the adiabatic domain. Because the exact scanner environment is not replicated in the simulation, the pulse amplitudes that PINTS comes up with may not necessarily match the ones used on the scanner. 

The semi-LASER sequence has several calibration parameters that can be adjusted:
* **90 Degree SLR Pulse Amplitudes (Minimum/Maximum):** This sets the range of 90-degree pulse strengths that the program will calibrate over.
* **180 Degree AFP Pulse Amplitudes (Minimum/Maximum):** This sets the range of adiabatic full passage pulse strengths that the program will calibrate over.
* **Calibration Metabolite:** The amplitude of this metabolite will be measured for to calibrate the pulses.

The calibration occurs as follows:
1. The sequence is run with an ideal 90 degree pulse while stepping up the pulse strength of the 180 degree AFP pulse. The amplitude of the calibration metabolite is recorded after each iteration of the pulse sequence is run.
2. The calibration metabolite amplitude vs. the AFP pulse strength is plotted and a sigmoid function is fitted to the curve (green = initial guess, red = final fit). Using the fitted function, an AFP pulse strength from the adiabatic region is chosen.
3. Using the calibrated AFP pulse strength, the sequence is run while stepping up the pulse strength of the adiabatic half passage pulse. Again, the amplitude of the calibration metabolite is recorded after each iteration of the pulse sequence is run.

<p align="center">
<img src="images/pints/simulate_varian_180calibrate.png" width="400">
</p>

4. The calibration metabolite amplitude vs. the adiabatic half passage pulse strength is plotted and a sigmoid function is fitted to the curve (green = initial guess, red = final fit). Using the fitted function, an AHP pulse strength from the adiabatic region is chosen.

<p align="center">
<img src="images/pints/simulate_varian_90calibrate.png" width="400">
</p>

# Binning Options
A binning process is used after the simulations are complete to remove degenerate peaks from the output. PINTS uses [the PyGamma Library](https://scion.duhs.duke.edu/vespa/gamma/wiki/PyGamma) as a back end to do the simulations and the transition tables calculated by the GAMMA density matrix simulations frequently contain a large number of transitions caused by degenerate splittings and other processes.

At the conclusion of each simulation run a routine is called to extract lines from the transition table. These lines are then normalized using a closed form calculation based on the number of spins. To reduce the number of lines required for display, multiple lines are blended by binning them together based on their PPM locations and phases. The following parameters can be used to customize these procedures:

<p align="center">
<img src="images/pints/simulate_binningparams.png" width="400">
</p>

* **Peak Search Range, Low/High (PPM):** the range in PPM that is searched for lines from the metabolite simulation.
* **Peak Blending Tolerance (PPM and Degrees):** the width of the bins (+/- in PPM and +/- in Phase Degrees) that are used to blend the lines in the simulation. Lines that are included in the same bin are summed using complex addition based on Amplitude and Phase.

# Running the Simulation
This is easy! Hit the "Confirm Simulation Parameters" button. Some information about the simulation you are about to run will appear in the "Simulation Console." This is your opportunity to tweak any simulation parameters if you want. Once you are happy with the options you have, hit the "Run Simulation" button. The program will simulate up to 4 metabolites in parallel.

# Simulation Results
Simulation results are automatically saved to the `pints/experiments/<pulse sequence>_<date>_<time stamp>_TE<echo-time>_<b0>T` folder. In this folder you will find:
* Two `*.png` files that show your pulse shapes.
* Two `*.pdf` files that show your calibration results.
* `console.txt` which contains the Simulation Console output.
* `<sequence>_sim_results.txt` which contains the results of the simulation. This file can be loaded back into PINTS and be used to generate a FITMAN compatible `*.cst` and `*.ges` files.
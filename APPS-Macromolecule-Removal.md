# Overview
This tab allows you to perform macromolecule removal. During an interleaved acquisition, both a full spectrum containing all metabolites and macromolecules, as well as a macromolecule spectrum are acquired. The macromolecule spectrum must be subtracted from the full spectrum prior to quantification of metabolite signals.

# Load in the `.dat` Files
To perform macromolecule removal, you must first load in the `*.dat` files for the full spectrum and the macromolecule spectrum. Ensure any residual water signal has been removed from these spectra. Use the first two panels to load in these files. For each file, hit the **Browse** button to select the file, and hit the **Confirm** button to load the file.

<p align="center">
<img src="images/apps/mmrm_load.png">
</p>

Once the files are loaded, they will be plotted in the right panel.

<p align="center">
<img src="images/apps/mmrm_plotorig.png">
</p>

# Set the HSVD Parameters
The next step is to specify the Hankel singular value decomposition (HSVD) parameters. APPS uses HSVD to model the macromolecule signal to produce a noiseless version of the macromolecule spectrum. This noiseless version of the macromolecule spectrum is subtracted from the full spectrum to produce the metabolite only spectrum.

The parameters of the HSVD that you can adjust are as follows:

* **Number of Points:** The number of initial points along the FID to use in forming the Hankel Matrix
* **Hankel Matrix Row/Col Ratio:** The ratio of the number of rows to the number of columns of the Hankel Matrix
* **Signal Related Singular Values:** The number of Lorentzian peaks in the model

# Run the Macromolecule Removal

Hit the **Run Macromolecule Removal** button to perform the macromolecule removal. The removal is performed as follows:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?S_\text{MMR} = S_\text{Full} - 1.3\times\frac{A_\text{Full}}{A_\text{MM}}\times S_\text{HSVD}" />
</p>

where <img src="https://latex.codecogs.com/svg.latex?S_\text{MMR}" /> is the macromolecule removed (metabolite only) signal, <img src="https://latex.codecogs.com/svg.latex?S_\text{Full}" /> is the metabolite + macromolecule (full) signal, <img src="https://latex.codecogs.com/svg.latex?S_\text{HSVD}" /> is the HSVD model of the macromolecule signal, <img src="https://latex.codecogs.com/svg.latex?A_\text{Full}" /> is the scaling factor for the full signal, and <img src="https://latex.codecogs.com/svg.latex?A_\text{MM}" /> is the scaling factor fo the macromolecule signal. 

After running the macromolecule removal, two pieces of information will be displayed on the application. 

First, the HSVD model is plotted along with the data and the residual. The macromolecule removed spectrum is also plotted. With these visualizations, you can qualitatively assess how well you picked your HSVD parameters, and how much of the residual water signal was successfully removed. If you are unhappy with the result, you can change the HSVD parameters, hit **Run Macromolecule Removal** again, and see the new results.

<p align="center">
<img src="images/apps/mmrm_plotresult.png">
</p>

# Saving the Results
Please note that these results are not saved to file until you hit the **Save Macromolecule Removal Result** button. Once you hit the button, a couple files will be saved:
* A `.dat` file with the suffix `_hsvd`. This file contains the HSVD model of the macromolecule signal.
* A `sup.dat` file. This file contains the metabolite only signal.
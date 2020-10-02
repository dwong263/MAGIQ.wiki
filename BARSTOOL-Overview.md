# Overview

BARSTOOL is a program used to quantify metabolites measured *in-vivo*. With this program, you can:

* calculate metabolite ratios
* calculate metabolite Cramér-Ráo lower bounds
* calculate metabolite concentrations
* perform brain extraction and gray matter/ white matter / CSF segmentation via a graphical interface to FSL BET and FAST commands
* save results to a Microsoft Excel readable file

# Layout
BARSTOOL is organized in a tabbed layout format. Each tab corresponds to a step in the process of producing absolute metabolite quantifications.

<p align="center">
<img src="images/barstool/layout.png">
</p>

* The [Amplitudes and CRLBs Tab](../wiki/BARSTOOL-Amplitudes-and-CRLBs) allows you to produce a comma-separated values (`*.csv`) file containing amplitudes and Cramér-Ráo lower bounds for each component of the fitted model. Read more about Cramér-Ráo lower bounds [here](../wiki/Cramér-Ráo-Lower-Bounds).
* The [Brain Extraction Tab](../wiki/BARSTOOL-Brain-Extraction) allows you to skull-strip your reference anatomical images. The [Brain Segmentation Tab](../wiki/BARSTOOL-Brain-Segmentation) allows you to segment the gray matter (GM), white matter (WM), and cerebrospinal fluid (CSF) areas in your skull-stripped reference anatomical images, producing GM, WM, and CSF masks. 
* The [Set Parameters Tab](../wiki/BARSTOOL-Set-Parameters) allows you to define the various parameters (e.g. T<sub>1</sub> and T<sub>2</sub> relaxation rates for the metabolites, or the relative proton densities of water in GM, WM, CSF as compared to that of pure water) required for absolute metabolite quantification. 
* Finally, the [Quantify Metabolites Tab](../wiki/BARSTOOL-Quantify-Metabolites) allows you to produce a `*.csv` file containing the estimated metabolite concentrations in mM. Read more about how the metabolite concentrations are estimated [here](../wiki/Absolute-Metabolite-Quantification-Using-an-Internal-Water-Reference).

On the right hand side of the user interface is a "Console Output" panel, which displays important messages and information from ***all*** tabs.
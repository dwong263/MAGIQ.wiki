Absolute metabolite concentrations of a metabolite can be calculated by using an internal water reference. This internal water reference is the unsuppressed water signal collected at the same time as the water-suppressed spectra. Instead of using a ratio of each metabolite signal over the signal of a reference metabolite (e.g. creatine), a ratio over the signal of water is used. This is advantageous because the water signal from brain tissue is consistent between individuals, whereas a reference *in vivo* metabolite signal can vary between individuals because its concentration varies.

Using an internal reference to determine metabolite concentration can be written as follows:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?[M] = \frac{\hat{S}_m}{\hat{S}_W}[W]"/>
<br><i>Equation 1</i>
</p>

where
* <img src="https://latex.codecogs.com/svg.latex?[M]="> concentration of the metabolite
* <img src="https://latex.codecogs.com/svg.latex?[W]="> concentration of pure water (55.14 M)
* <img src="https://latex.codecogs.com/svg.latex?\hat{S}_W="> corrected water signal
* <img src="https://latex.codecogs.com/svg.latex?\hat{S}_m="> corrected metabolite signal

As Equation 1 shows, the measured water signal is mapped to the known concentration of pure water, This mapping is then used to determine what concentration the measured metabolite signal represents. The measured water and metabolite signals are not used directly; they are first corrected for a variety of factors. (*It is important to note that spectroscopic voxel volume is not considered in the present discussion, as it is assumed the unsuppressed water signal and the water-suppressed spectra are measured using the same spectroscopic voxel. If this is not the case, voxel volume would have to be considered.*)

# Corrections for T<sub>1</sub> and T<sub>2</sub> Relaxation
The most important of these corrections is the correction for <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation. The objective of the <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation correction is to determine what the measured signal would be if there was no relaxation. Relaxation of the transverse magnetization is described by the following equation:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?M_{xy} = M_0 \left(1-e^{-TR/T_1}\right)\left(e^{-TE/T_2}\right)">
<br><i>Equation 2</i>
</p>

where <img src="https://latex.codecogs.com/svg.latex?M_{xy}"> is the measured signal, and <img src="https://latex.codecogs.com/svg.latex?M_0"> is the signal before <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation begins.

Equation 2 describes relaxation in a single tissue compartment. However, in the ontext of *in-vivo* brain metabolite quantification, the GM, WM, and CSF compartments must be considered:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}&space;M_{xy}&space;=&space;&&space;~&space;M_{0,GM}&space;\left(1-e^{-TR/T_{1,&space;GM}}\right)\left(e^{-TE/T_{2,&space;GM}}\right)&space;\nonumber&space;\\&space;&&space;&plus;&space;M_{0,WM}&space;\left(1-e^{-TR/T_{1,&space;WM}}\right)\left(e^{-TE/T_{2,&space;WM}}\right)&space;\\&space;&&space;&plus;&space;M_{0,CSF}&space;\left(1-e^{-TR/T_{1,&space;CSF}}\right)\left(e^{-TE/T_{2,&space;CSF}}\right)&space;\nonumber&space;\end{align*}" title="\begin{align*} M_{xy} = & ~ M_{0,GM} \left(1-e^{-TR/T_{1, GM}}\right)\left(e^{-TE/T_{2, GM}}\right) \nonumber \\ & + M_{0,WM} \left(1-e^{-TR/T_{1, WM}}\right)\left(e^{-TE/T_{2, WM}}\right) \\ & + M_{0,CSF} \left(1-e^{-TR/T_{1, CSF}}\right)\left(e^{-TE/T_{2, CSF}}\right) \nonumber \end{align*}" />
<br><i>Equation 3</i>
</p>

<img src="https://latex.codecogs.com/svg.latex?M_{0,GM}">, <img src="https://latex.codecogs.com/svg.latex?M_{0,WM}">, and <img src="https://latex.codecogs.com/svg.latex?M_{0,CSF}"> may be expressed in terms of <img src="https://latex.codecogs.com/svg.latex?M_0">. Considering only the GM compartment for the moment, 

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?M_{0,GM} = f_{GM} \alpha_{GM} M_0">
</p>

where <img src="https://latex.codecogs.com/svg.latex?f_{GM}"> is the volume fraction of GM in the spectroscopic voxel, and <img src="https://latex.codecogs.com/svg.latex?\alpha_{GM}"> is the relative proton density in GM.

To explain why <img src="https://latex.codecogs.com/svg.latex?M_{0,GM} = f_{GM} \alpha_{GM} M_0">, it is important to remember that <img src="https://latex.codecogs.com/svg.latex?M_0"> is proportional to the total number of protons in the spectroscopic voxel. Since proton density is the number of protons in a volume, multiplying the volume fraction by the relative proton density allows us to determine the fraction of the total number of protons contributed by the GM. This fraction can then be used to properly attribute the proportion of <img src="https://latex.codecogs.com/svg.latex?M_0"> to GM. Using the same reasoning,

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}&space;M_{0,GM}&space;&=&space;f_{WM}&space;\alpha_{WM}&space;M_0&space;\\&space;M_{0,CSF}&space;&=&space;f_{CSF}&space;\alpha_{CSF}&space;M_0&space;\end{align*}" title="\begin{align*} M_{0,GM} &= f_{WM} \alpha_{WM} M_0 \\ M_{0,CSF} &= f_{CSF} \alpha_{CSF} M_0 \end{align*}" />
</p>

where <img src="https://latex.codecogs.com/svg.latex?f_{WM}"> is the volume fraction of WM in the spectroscopic voxel, <img src="https://latex.codecogs.com/svg.latex?f_{CSF}"> is the volume fraction of CSF in the spectroscopic voxel, <img src="https://latex.codecogs.com/svg.latex?\alpha_{WM}"> is the relative proton density in WM, and <img src="https://latex.codecogs.com/svg.latex?\alpha_{CSF}"> is the relative proton density in CSF.

Thus, Equation 3 may be rewritten as:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}&space;M_{xy}&space;=&space;&&space;~&space;f_{GM}&space;\alpha_{GM}&space;M_0&space;\left(1-e^{-TR/T_{1,&space;GM}}\right)\left(e^{-TE/T_{2,&space;GM}}\right)&space;\nonumber&space;\\&space;&&space;&plus;&space;f_{WM}&space;\alpha_{WM}&space;M_0&space;\left(1-e^{-TR/T_{1,&space;WM}}\right)\left(e^{-TE/T_{2,&space;WM}}\right)&space;\\&space;&&space;&plus;&space;f_{CSF}&space;\alpha_{CSF}&space;M_0&space;\left(1-e^{-TR/T_{1,&space;CSF}}\right)\left(e^{-TE/T_{2,&space;CSF}}\right)&space;\nonumber&space;\end{align*}" title="\begin{align*} M_{xy} = & ~ f_{GM} \alpha_{GM} M_0 \left(1-e^{-TR/T_{1, GM}}\right)\left(e^{-TE/T_{2, GM}}\right) \nonumber \\ & + f_{WM} \alpha_{WM} M_0 \left(1-e^{-TR/T_{1, WM}}\right)\left(e^{-TE/T_{2, WM}}\right) \\ & + f_{CSF} \alpha_{CSF} M_0 \left(1-e^{-TR/T_{1, CSF}}\right)\left(e^{-TE/T_{2, CSF}}\right) \nonumber \end{align*}" />
<br><i>Equation 4</i>
</p>

Since the objective of the <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation correction is to determine the signal without <img src="https://latex.codecogs.com/svg.latex?T_1"> or <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation, applying a correction for <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> is the same as solving for <img src="https://latex.codecogs.com/svg.latex?M_0">. Solving Equation 4 for <img src="https://latex.codecogs.com/svg.latex?M_0"> results in:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?M_0 = \frac{M_{xy}}{f_{GM} \alpha_{GM} R_{GM} + f_{WM} \alpha_{WM} R_{WM} + f_{CSF} \alpha_{CSF}  R_{CSF}}">
<br><i>Equation 5</i>
</p>

where

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}&space;R_{GM}&space;&=&space;\left(1-e^{-TR/T_{1,&space;GM}}\right)\left(e^{-TE/T_{2,&space;GM}}\right)&space;\\&space;R_{WM}&space;&=&space;\left(1-e^{-TR/T_{1,&space;WM}}\right)\left(e^{-TE/T_{2,&space;WM}}\right)&space;\\&space;R_{CSF}&space;&=&space;\left(1-e^{-TR/T_{1,&space;CSF}}\right)\left(e^{-TE/T_{2,&space;CSF}}\right)&space;\\&space;\end{align*}" title="\begin{align*} R_{GM} &= \left(1-e^{-TR/T_{1, GM}}\right)\left(e^{-TE/T_{2, GM}}\right) \\ R_{WM} &= \left(1-e^{-TR/T_{1, WM}}\right)\left(e^{-TE/T_{2, WM}}\right) \\ R_{CSF} &= \left(1-e^{-TR/T_{1, CSF}}\right)\left(e^{-TE/T_{2, CSF}}\right) \\ \end{align*}" />
</p>

## T<sub>1</sub> and T<sub>2</sub> Correction for the Measured Water Signal (<img src="https://latex.codecogs.com/svg.latex?S_W">)

Equation 4 may be applied directly to correct the measured water signal for <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}&space;\hat{S}_W&space;=&space;\frac{S_W}{f_{GM}&space;\alpha_{GM}^{W}&space;R_{GM}^{W}&space;&plus;&space;f_{WM}&space;\alpha_{WM}^{W}&space;R_{WM}^{W}&space;&plus;&space;f_{CSF}&space;\alpha_{CSF}^{W}&space;R_{CSF}^{W}}&space;\label{eq:relax_corr_water}&space;\end{align}" title="\begin{align} \hat{S}_W = \frac{S_W}{f_{GM} \alpha_{GM}^{W} R_{GM}^{W} + f_{WM} \alpha_{WM}^{W} R_{WM}^{W} + f_{CSF} \alpha_{CSF}^{W} R_{CSF}^{W}} \label{eq:relax_corr_water} \end{align*}" />
<br><i>Equation 6</i>
</p>

where
* <img src="https://latex.codecogs.com/svg.latex?\alpha_{GM}^{W}"> = 0.82 = the relative proton desnity of water in GM as compared to that of pure water
* <img src="https://latex.codecogs.com/svg.latex?\alpha_{WM}^{W}"> = 0.73 = the relative proton density of water in WM as compared to that of pure water
* <img src="https://latex.codecogs.com/svg.latex?\alpha_{CSF}^{W}"> = 1.00 = the relative proton density of water in CSF as compared to that of pure water

and <img src="https://latex.codecogs.com/svg.latex?R_{GM}^{W}">, <img src="https://latex.codecogs.com/svg.latex?R_{WM}^{W}">, and <img src="https://latex.codecogs.com/svg.latex?R_{CSF}^{W}"> are the corresponding relaxation terms of Equation 4 using the tissue specific <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation rates of water. <img src="https://latex.codecogs.com/svg.latex?S_W = A_W">, the amplitude of the fitted water peak.

## T<sub>1</sub> and T<sub>2</sub> Correction for the Measured Metabolite Signal (<img src="https://latex.codecogs.com/svg.latex?S_m">)

Unlike the measured water signal, Equation 4 cannot be directly applied to correct the measured metabolite signal because of a couple of reasons. First, it is assumed that the CSF contribution to the metabolite signal is negligible because there are little to no metabolites in the CSF. No part of the metabolite signal should be attributed to the CSF compartment and any metabolite signal should be equally attributed to the WM and GM compartment. Secondly, the relative proton density in GM, WM, and CSF for metabolites are not known. Because of this, <img src="https://latex.codecogs.com/svg.latex?\alpha_{GM}">, <img src="https://latex.codecogs.com/svg.latex?\alpha_{WM}">, and <img src="https://latex.codecogs.com/svg.latex?\alpha_{CSF}"> are assumed to be 1.00 for metabolites. The equation to correct the measured metabolite signal for <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> is then:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}&space;\hat{S}_m&space;=&space;\frac{S_m}{\frac{f_{GM}}{f_{GM}&plus;f_{WM}}&space;R_{GM}^{m}&space;&plus;&space;\frac{f_{WM}}{f_{GM}&plus;f_{WM}}&space;R_{WM}^{m}}&space;\label{eq:relax_corr_metab}&space;\end{align*}" title="\begin{align*} \hat{S}_m = \frac{S_m}{\frac{f_{GM}}{f_{GM}+f_{WM}} R_{GM}^{m} + \frac{f_{WM}}{f_{GM}+f_{WM}} R_{WM}^{m}} \label{eq:relax_corr_metab} \end{align*}" />
<br><i>Equation 7</i>
</p>

where <img src="https://latex.codecogs.com/svg.latex?R_{GM}^{m}"> and <img src="https://latex.codecogs.com/svg.latex?R_{WM}^{m}"> are the corresponding relaxation terms of Equation 4 using the tissue specific <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation rates of metabolite <i>m</i>. <img src="https://latex.codecogs.com/svg.latex?S_m = \sum_k^K A_k^m">, the sum of the amplitudes of the metabolite as determined by the fitted prior-knowledge model.

# Corrections for Number of Averages (N<sub>avg</sub>), Number of MRS-visible <sup>1</sup>H Nuclei (<img src="https://latex.codecogs.com/svg.latex?\rho">), and Gain/Scaling Factors (G)

In addition to corrections for <img src="https://latex.codecogs.com/svg.latex?T_1"> and <img src="https://latex.codecogs.com/svg.latex?T_2"> relaxation, the following corrections are applied to the measured water and metabolite signals:
1. A correction for the number of averages used to acquire the water signal
2. A correction for the number of MRS-visible <sup>1</sup>H nuclei in the water molecule
3. Corrections for any gain and scaling factors applied by the scanner and during post-processing

These corrections are applied as follows:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}\hat{S}_W = \frac{S_W}{N_\text{avg}^{W} ~ \rho^W ~ G^W}\end{align*}" />
<br><i>Equation 8</i>
</p>

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}\hat{S}_m = \frac{S_m}{N_\text{avg}^{m} ~ \rho^m ~ G^m}\end{align*}" />
<br><i>Equation 9</i>
</p>

# Summary of Corrections for the Measured Water Signal
Combining Equations 6 and 8, the final equation for the corrected water signal is:
<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}\hat{S}_W = \frac{A_W}{N_\text{avg}^W ~ \rho^W ~ G^W \left(f_{GM} \alpha_{GM}^{W} R_{GM}^{W} + f_{WM} \alpha_{WM}^{W} R_{WM}^{W} + f_{CSF} \alpha_{CSF}^{W}  R_{CSF}^{W}\right)}\end{align*}" />
<br><i>Equation 10</i>
</p>

# Summary of Corrections for the Measured Metabolite Signal
Combining Equations 7 and 9, the final equation for the corrected metabolite signal is:
<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}\hat{S}_m = \frac{\sum_k^K A_k^m}{N_\text{avg}^{m} ~ \rho^m ~ G^m \left(\frac{f_{GM}}{f_{GM}+f_{WM}} R_{GM}^{m} + \frac{f_{WM}}{f_{GM}+f_{WM}}  R_{WM}^{m}\right)}\end{align*}" />
<br><i>Equation 11</i>
</p>

# Metabolite Quantification Equations
## Voxel Concentration
The equation to calculate the concentration of a metabolite with respect to the entire of the spectroscopic voxel volume is obtained by substituting Equations 10 and 11 into Equation 1:
<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}
  [M]_\text{voxel} = & ~ \left(\frac{\sum_k^K A_k^m}{N_\text{avg}^{m} ~ \rho^m ~ G^m \left(\frac{f_{GM}}{f_{GM}+f_{WM}} R_{GM}^{m} + \frac{f_{WM}}{f_{GM}+f_{WM}}  R_{WM}^{m}\right)}\right) \nonumber \\
        & \times \left(\frac{A_W}{N_\text{avg}^W ~ \rho^W ~ G^W \left(f_{GM} \alpha_{GM}^{W} R_{GM}^{W} + f_{WM} \alpha_{WM}^{W} R_{WM}^{W} + f_{CSF} \alpha_{CSF}^{W}  R_{CSF}^{W}\right)}\right)^{-1} \\
        & \times 55.14 \text{ M} \nonumber
\end{align*}" />
<br><i>Equation 12</i>
</p>

Equation 12 may be simplified into:
<p align="center">
<img src="images/misc/absquant_eq13.png" width="600"/>
<br><i>Equation 13</i>
</p>

## Tissue Concentration
With Equation 13, a metabolite concentration with respect to the entire volume of the
spectroscopic voxel was found. To determine the concentration of the metabolite in brain
tissue alone, the dilution equation can be applied:
<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}
  c_\text{tissue} V_\text{tissue} &= c_\text{voxel} V_\text{voxel} \\
  c_\text{tissue} &= c_\text{voxel} \frac{V_\text{voxel}}{V_\text{tissue}} \\
  c_\text{tissue} &= c_\text{voxel} \frac{1}{f_{GM} + f_{WM}}
\end{align*}" />
</p>

Thus, the metabolite concentration in brain tissue is:
<p align="center">
<img src="images/misc/absquant_eq14.png" width="600"/>
<br><i>Equation 14</i>
</p>

Equation 14 can be simplified by multiplying the dilution volume correction
through the relaxation correction term for the metabolite signal:
<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\begin{align*}[M]_\text{tissue} = & ~ \left(\frac{\sum_k^K A_k^m}{A_W}\right) \times \left(\frac{f_{GM} \alpha_{GM}^{W} R_{GM}^{W} + f_{WM} \alpha_{WM}^{W} R_{WM}^{W} + f_{CSF} \alpha_{CSF}^{W}  R_{CSF}^{W}}{{f_{GM}} R_{GM}^{m} + {f_{WM}}  R_{WM}^{m}}\right) \nonumber \\
        & \times \left(\frac{N_\text{avg}^{W}}{N_\text{avg}^{m}} \times \frac{\rho^W}{\rho^m} \times \frac{G^W}{G^m}\right) \times \left(55.14 \text{ M}\right)
\end{align*}" />
<br><i>Equation 15</i>
</p>